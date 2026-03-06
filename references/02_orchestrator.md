# Référence : MCP Client Orchestrateur

## `mcp_orchestrator/client.py`

```python
import asyncio
from anthropic import AsyncAnthropic
from mcp import ClientSession, StdioServerParameters
from mcp.client.sse import sse_client
from loguru import logger
from .router import QueryRouter
from .response_aggregator import ResponseAggregator
from shared.models.chat import ChatMessage, ChatResponse

class MCPOrchestrator:
    """
    Orchestre les appels aux 3 serveurs MCP via le LLM Claude.
    Le LLM décide automatiquement quels tools appeler grâce au tool_use.
    """
    
    def __init__(self, settings):
        self.settings = settings
        self.anthropic = AsyncAnthropic(api_key=settings.ANTHROPIC_API_KEY)
        self.router = QueryRouter()
        self.aggregator = ResponseAggregator()
        self._sessions: dict[str, ClientSession] = {}
        self._tools_cache: list[dict] | None = None

    async def connect_all_servers(self):
        """Établit les connexions SSE vers les 3 serveurs MCP."""
        servers = {
            "context": self.settings.CONTEXT_SERVER_URL,
            "memory": self.settings.MEMORY_SERVER_URL,
            "decision": self.settings.DECISION_SERVER_URL,
        }
        for name, url in servers.items():
            try:
                transport = await sse_client(url).__aenter__()
                session = await ClientSession(*transport).__aenter__()
                await session.initialize()
                self._sessions[name] = session
                logger.info(f"✅ Connecté au serveur MCP '{name}' sur {url}")
            except Exception as e:
                logger.error(f"❌ Impossible de connecter '{name}': {e}")
                raise

    async def _get_all_tools(self) -> list[dict]:
        """Récupère et met en cache tous les tools de tous les serveurs."""
        if self._tools_cache:
            return self._tools_cache
        
        all_tools = []
        for server_name, session in self._sessions.items():
            tools_result = await session.list_tools()
            for tool in tools_result.tools:
                # Préfixer le nom du tool avec le serveur source
                tool_def = {
                    "name": f"{server_name}__{tool.name}",
                    "description": tool.description,
                    "input_schema": tool.inputSchema,
                    "_server": server_name,  # metadata interne
                    "_original_name": tool.name
                }
                all_tools.append(tool_def)
        
        self._tools_cache = all_tools
        logger.debug(f"📦 {len(all_tools)} tools chargés depuis {len(self._sessions)} serveurs")
        return all_tools

    async def chat(self, user_message: str, conversation_history: list[dict] = None) -> ChatResponse:
        """
        Point d'entrée principal du chatbot.
        
        Workflow :
        1. Envoyer le message + historique à Claude avec tous les tools disponibles
        2. Claude décide quels tools appeler (tool_use)
        3. Exécuter les tool_calls sur les bons serveurs MCP
        4. Renvoyer les résultats à Claude pour la réponse finale
        """
        history = conversation_history or []
        tools = await self._get_all_tools()
        
        # Format des tools pour l'API Anthropic
        anthropic_tools = [
            {
                "name": t["name"],
                "description": t["description"],
                "input_schema": t["input_schema"]
            }
            for t in tools
        ]
        
        messages = history + [{"role": "user", "content": user_message}]
        
        # Boucle agentic : répéter jusqu'à ce que Claude ne demande plus de tools
        while True:
            response = await self.anthropic.messages.create(
                model="claude-sonnet-4-20250514",
                max_tokens=2048,
                system=self._build_system_prompt(),
                messages=messages,
                tools=anthropic_tools
            )
            
            # Si Claude a fini de raisonner
            if response.stop_reason == "end_turn":
                final_text = "".join(
                    block.text for block in response.content 
                    if hasattr(block, "text")
                )
                return ChatResponse(
                    message=final_text,
                    tool_calls_made=self._count_tool_calls(messages)
                )
            
            # Si Claude veut appeler des tools
            if response.stop_reason == "tool_use":
                messages.append({"role": "assistant", "content": response.content})
                
                # Exécuter tous les tool_calls en parallèle
                tool_results = await self._execute_tool_calls(response.content, tools)
                messages.append({"role": "user", "content": tool_results})
                continue
            
            break
        
        return ChatResponse(message="Désolé, je n'ai pas pu traiter votre demande.")

    async def _execute_tool_calls(self, content_blocks: list, tools: list) -> list:
        """Exécute les tool_use blocks en les routant vers le bon serveur MCP."""
        tool_use_blocks = [b for b in content_blocks if b.type == "tool_use"]
        
        # Construire un mapping name -> tool metadata
        tool_map = {t["name"]: t for t in tools}
        
        # Exécuter en parallèle
        tasks = [
            self._call_mcp_tool(block, tool_map)
            for block in tool_use_blocks
        ]
        results = await asyncio.gather(*tasks, return_exceptions=True)
        
        # Formater pour l'API Anthropic
        return [
            {
                "type": "tool_result",
                "tool_use_id": block.id,
                "content": str(result) if not isinstance(result, Exception) else f"Erreur: {result}"
            }
            for block, result in zip(tool_use_blocks, results)
        ]

    async def _call_mcp_tool(self, tool_use_block, tool_map: dict) -> str:
        """Route un tool_use vers le bon serveur MCP et retourne le résultat."""
        tool_meta = tool_map.get(tool_use_block.name)
        if not tool_meta:
            return f"Tool inconnu: {tool_use_block.name}"
        
        server_name = tool_meta["_server"]
        original_name = tool_meta["_original_name"]
        session = self._sessions.get(server_name)
        
        if not session:
            return f"Serveur MCP '{server_name}' non connecté"
        
        try:
            result = await session.call_tool(original_name, tool_use_block.input)
            return result.content[0].text if result.content else "{}"
        except Exception as e:
            logger.error(f"Tool call {original_name} sur {server_name}: {e}")
            return f"Erreur lors de l'appel: {str(e)}"

    def _build_system_prompt(self) -> str:
        return """
Tu es un assistant e-commerce expert. Tu aides les clients et les équipes internes
à obtenir des informations sur les commandes, les produits et les performances business.

Tu as accès à trois types de données via des tools :
- **context__*** : Données transactionnelles temps réel (commandes, clients, transactions)
- **memory__*** : Catalogue produits, spécifications, avis clients
- **decision__*** : Analyses, prévisions, KPIs business

Règles :
1. Toujours utiliser les tools pour obtenir des données réelles — ne jamais inventer
2. Si plusieurs sources sont pertinentes, appele-les en parallèle
3. Répondre en français, de manière concise et structurée
4. En cas d'erreur d'un tool, signaler l'indisponibilité et proposer une alternative
"""

    def _count_tool_calls(self, messages: list) -> int:
        count = 0
        for msg in messages:
            if isinstance(msg.get("content"), list):
                count += sum(1 for b in msg["content"] if isinstance(b, dict) and b.get("type") == "tool_use")
        return count

    async def close(self):
        for session in self._sessions.values():
            await session.__aexit__(None, None, None)
```

---

## `mcp_orchestrator/router.py`

```python
from enum import Enum

class DataLayer(str, Enum):
    CONTEXT = "context"    # PostgreSQL - questions opérationnelles
    MEMORY = "memory"      # MongoDB - catalogue / connaissances
    DECISION = "decision"  # BigQuery - analytique / stratégique
    MULTI = "multi"        # Nécessite plusieurs couches

# Mots-clés pour le pre-routing (optimisation optionnelle)
ROUTING_KEYWORDS = {
    DataLayer.CONTEXT: [
        "commande", "livraison", "tracking", "client", "transaction",
        "facture", "remboursement", "statut", "où est", "dépensé"
    ],
    DataLayer.MEMORY: [
        "produit", "caractéristiques", "spécification", "avis", "stock",
        "disponible", "description", "photo", "couleur", "taille", "marque"
    ],
    DataLayer.DECISION: [
        "prévision", "tendance", "rentable", "performance", "kpi",
        "analyse", "chiffre", "rapport", "croissance", "prochaine mois"
    ]
}

class QueryRouter:
    """Pre-routeur optionnel pour optimiser les appels (non bloquant)."""
    
    def suggest_layers(self, query: str) -> list[DataLayer]:
        """Suggère les couches de données pertinentes pour une query."""
        query_lower = query.lower()
        suggested = []
        
        for layer, keywords in ROUTING_KEYWORDS.items():
            if any(kw in query_lower for kw in keywords):
                suggested.append(layer)
        
        return suggested if suggested else [DataLayer.MULTI]
```

---

## `mcp_orchestrator/response_aggregator.py`

```python
from pydantic import BaseModel

class AggregatedContext(BaseModel):
    context_data: dict | None = None
    memory_data: dict | None = None
    decision_data: dict | None = None
    errors: list[str] = []

class ResponseAggregator:
    """Agrège et formate les résultats de plusieurs tool calls."""
    
    def format_for_display(self, tool_results: list[dict]) -> str:
        """Formate les résultats pour un affichage lisible."""
        lines = []
        for result in tool_results:
            if result.get("found"):
                lines.append(f"✅ {result}")
            else:
                lines.append(f"⚠️ {result.get('error', 'Données indisponibles')}")
        return "\n".join(lines)
```
