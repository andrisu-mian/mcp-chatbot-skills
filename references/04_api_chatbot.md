# Référence : FastAPI Chatbot & Interface

## `chatbot/interface/api.py`

```python
from fastapi import FastAPI, HTTPException, Depends
from fastapi.middleware.cors import CORSMiddleware
from contextlib import asynccontextmanager
from pydantic import BaseModel, Field
from loguru import logger
from mcp_orchestrator.client import MCPOrchestrator
from shared.config import get_settings

# ---- Lifespan (connexions au démarrage) ----

orchestrator: MCPOrchestrator | None = None

@asynccontextmanager
async def lifespan(app: FastAPI):
    global orchestrator
    settings = get_settings()
    orchestrator = MCPOrchestrator(settings)
    await orchestrator.connect_all_servers()
    logger.info("🚀 Chatbot API prêt")
    yield
    await orchestrator.close()
    logger.info("👋 Chatbot API arrêté")

# ---- Application ----

app = FastAPI(
    title="E-Commerce Chatbot MCP",
    description="Chatbot IA multi-sources via MCP (PostgreSQL + MongoDB + BigQuery)",
    version="1.0.0",
    lifespan=lifespan
)

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_methods=["*"],
    allow_headers=["*"]
)

# ---- Schemas ----

class MessageRequest(BaseModel):
    message: str = Field(..., description="Message de l'utilisateur", min_length=1, max_length=2000)
    session_id: str | None = Field(None, description="ID de session pour le contexte conversationnel")
    history: list[dict] = Field(default=[], description="Historique de conversation [{'role': 'user'|'assistant', 'content': '...'}]")

class MessageResponse(BaseModel):
    response: str
    session_id: str | None
    tool_calls_made: int = 0

# ---- Endpoints ----

@app.post("/chat", response_model=MessageResponse)
async def chat(request: MessageRequest):
    """Envoie un message au chatbot et reçoit une réponse."""
    if not orchestrator:
        raise HTTPException(503, "Orchestrateur non initialisé")
    
    try:
        result = await orchestrator.chat(
            user_message=request.message,
            conversation_history=request.history
        )
        return MessageResponse(
            response=result.message,
            session_id=request.session_id,
            tool_calls_made=result.tool_calls_made
        )
    except Exception as e:
        logger.error(f"Chat error: {e}")
        raise HTTPException(500, f"Erreur interne: {str(e)}")

@app.get("/health")
async def health():
    """Vérifie que le service et les connexions MCP sont opérationnels."""
    if not orchestrator:
        return {"status": "initializing"}
    return {
        "status": "healthy",
        "servers_connected": list(orchestrator._sessions.keys()),
        "tools_loaded": len(orchestrator._tools_cache or [])
    }

@app.get("/tools")
async def list_tools():
    """Liste tous les tools MCP disponibles."""
    if not orchestrator:
        raise HTTPException(503, "Non initialisé")
    tools = await orchestrator._get_all_tools()
    return {
        "total": len(tools),
        "by_server": {
            server: [t["name"] for t in tools if t["_server"] == server]
            for server in ["context", "memory", "decision"]
        }
    }
```

## `chatbot/main.py`

```python
import uvicorn
from shared.config import get_settings
from shared.logging import setup_logging

def main():
    setup_logging()
    settings = get_settings()
    
    uvicorn.run(
        "chatbot.interface.api:app",
        host="0.0.0.0",
        port=settings.CHATBOT_PORT,
        reload=settings.DEBUG,
        log_level="info"
    )

if __name__ == "__main__":
    main()
```

## `chatbot/interface/cli.py`

```python
import asyncio
from rich.console import Console
from rich.panel import Panel
from rich.prompt import Prompt
from mcp_orchestrator.client import MCPOrchestrator
from shared.config import get_settings
from shared.logging import setup_logging

console = Console()

async def run_cli():
    setup_logging()
    settings = get_settings()
    
    console.print(Panel.fit(
        "🛍️  [bold cyan]E-Commerce Chatbot MCP[/bold cyan]\n"
        "[dim]Tapez 'exit' pour quitter, 'clear' pour effacer l'historique[/dim]",
        border_style="cyan"
    ))
    
    orchestrator = MCPOrchestrator(settings)
    await orchestrator.connect_all_servers()
    
    history = []
    
    try:
        while True:
            user_input = Prompt.ask("\n[bold green]Vous[/bold green]")
            
            if user_input.lower() == "exit":
                console.print("[yellow]Au revoir ![/yellow]")
                break
            
            if user_input.lower() == "clear":
                history = []
                console.print("[dim]Historique effacé[/dim]")
                continue
            
            with console.status("[bold blue]Recherche en cours...[/bold blue]"):
                result = await orchestrator.chat(user_input, history)
            
            console.print(Panel(
                result.message,
                title=f"[bold blue]Assistant[/bold blue] [dim]({result.tool_calls_made} tools)[/dim]",
                border_style="blue"
            ))
            
            # Mise à jour historique
            history.append({"role": "user", "content": user_input})
            history.append({"role": "assistant", "content": result.message})
            
            # Garder seulement les 10 derniers échanges
            if len(history) > 20:
                history = history[-20:]
    
    finally:
        await orchestrator.close()

def main():
    asyncio.run(run_cli())

if __name__ == "__main__":
    main()
```
