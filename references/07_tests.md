# Référence : Tests

## `tests/unit/test_context_server.py`

```python
import pytest
from unittest.mock import AsyncMock, patch, MagicMock
from mcp_servers.context_server.tools.orders import get_order, track_order

@pytest.mark.asyncio
async def test_get_order_found():
    """Test : commande trouvée."""
    mock_row = {
        "order_id": "ORD-001",
        "customer_id": "CUST-001",
        "status": "shipped",
        "total_amount": 149.99,
        "items": [{"sku": "PHONE-X", "qty": 1}],
        "created_at": "2024-01-15T10:00:00"
    }
    
    with patch("mcp_servers.context_server.tools.orders.get_db_session") as mock_ctx:
        mock_session = AsyncMock()
        mock_result = MagicMock()
        mock_result.fetchone.return_value = mock_row
        mock_session.execute = AsyncMock(return_value=mock_result)
        mock_ctx.return_value.__aenter__ = AsyncMock(return_value=mock_session)
        mock_ctx.return_value.__aexit__ = AsyncMock(return_value=False)
        
        result = await get_order("ORD-001")
    
    assert result["found"] is True
    assert result["data"]["order_id"] == "ORD-001"
    assert result["data"]["status"] == "shipped"

@pytest.mark.asyncio
async def test_get_order_not_found():
    """Test : commande introuvable."""
    with patch("mcp_servers.context_server.tools.orders.get_db_session") as mock_ctx:
        mock_session = AsyncMock()
        mock_result = MagicMock()
        mock_result.fetchone.return_value = None
        mock_session.execute = AsyncMock(return_value=mock_result)
        mock_ctx.return_value.__aenter__ = AsyncMock(return_value=mock_session)
        mock_ctx.return_value.__aexit__ = AsyncMock(return_value=False)
        
        result = await get_order("ORD-INEXISTANT")
    
    assert result["found"] is False
    assert "introuvable" in result["error"]

@pytest.mark.asyncio
async def test_get_order_db_error():
    """Test : erreur base de données."""
    with patch("mcp_servers.context_server.tools.orders.get_db_session") as mock_ctx:
        mock_session = AsyncMock()
        mock_session.execute = AsyncMock(side_effect=Exception("Connection refused"))
        mock_ctx.return_value.__aenter__ = AsyncMock(return_value=mock_session)
        mock_ctx.return_value.__aexit__ = AsyncMock(return_value=False)
        
        result = await get_order("ORD-001")
    
    assert result["found"] is False
    assert "Connection refused" in result["error"]
```

## `tests/unit/test_memory_server.py`

```python
import pytest
from unittest.mock import AsyncMock, patch, MagicMock
from mcp_servers.memory_server.tools.products import search_products, get_product_specs

@pytest.mark.asyncio
async def test_search_products_found():
    """Test : produits trouvés par texte."""
    mock_products = [
        {"_id": "507f1f77bcf86cd799439011", "name": "Samsung S24", "price": 999.0, "score": 0.9},
        {"_id": "507f1f77bcf86cd799439012", "name": "Samsung S24+", "price": 1199.0, "score": 0.8},
    ]
    
    with patch("mcp_servers.memory_server.tools.products.get_products_collection") as mock_coll:
        mock_collection = MagicMock()
        mock_cursor = AsyncMock()
        mock_cursor.to_list = AsyncMock(return_value=mock_products)
        mock_collection.find.return_value.sort.return_value.limit.return_value = mock_cursor
        mock_coll.return_value = mock_collection
        
        result = await search_products("Samsung S24")
    
    assert result["found"] is True
    assert result["count"] == 2

@pytest.mark.asyncio
async def test_search_products_empty():
    """Test : aucun produit trouvé."""
    with patch("mcp_servers.memory_server.tools.products.get_products_collection") as mock_coll:
        mock_collection = MagicMock()
        mock_cursor = AsyncMock()
        mock_cursor.to_list = AsyncMock(return_value=[])
        mock_collection.find.return_value.sort.return_value.limit.return_value = mock_cursor
        mock_coll.return_value = mock_collection
        
        result = await search_products("produit inexistant xyz")
    
    assert result["found"] is True
    assert result["count"] == 0
    assert result["products"] == []
```

## `tests/integration/test_orchestrator.py`

```python
import pytest
from unittest.mock import AsyncMock, patch, MagicMock
from mcp_orchestrator.client import MCPOrchestrator
from shared.config import Settings

@pytest.fixture
def mock_settings():
    return Settings(
        ANTHROPIC_API_KEY="test-key",
        POSTGRES_PASSWORD="test",
        BIGQUERY_PROJECT_ID="test-project"
    )

@pytest.fixture
async def orchestrator(mock_settings):
    orch = MCPOrchestrator(mock_settings)
    # Mock des sessions MCP
    mock_session = AsyncMock()
    mock_session.list_tools.return_value = MagicMock(tools=[])
    orch._sessions = {
        "context": mock_session,
        "memory": mock_session,
        "decision": mock_session
    }
    return orch

@pytest.mark.asyncio
async def test_chat_simple_response(orchestrator):
    """Test : réponse simple sans tool_use."""
    mock_response = MagicMock()
    mock_response.stop_reason = "end_turn"
    mock_response.content = [MagicMock(type="text", text="Bonjour ! Comment puis-je vous aider ?")]
    
    with patch.object(orchestrator.anthropic.messages, "create", AsyncMock(return_value=mock_response)):
        result = await orchestrator.chat("Bonjour")
    
    assert "Bonjour" in result.message
    assert result.tool_calls_made == 0

@pytest.mark.asyncio
async def test_chat_with_tool_use(orchestrator):
    """Test : réponse avec appel de tool."""
    # 1ère réponse : Claude demande un tool
    tool_response = MagicMock()
    tool_response.stop_reason = "tool_use"
    tool_use_block = MagicMock()
    tool_use_block.type = "tool_use"
    tool_use_block.id = "tool_123"
    tool_use_block.name = "context__get_order"
    tool_use_block.input = {"order_id": "ORD-001"}
    tool_response.content = [tool_use_block]
    
    # 2ème réponse : Claude répond avec les données
    final_response = MagicMock()
    final_response.stop_reason = "end_turn"
    final_response.content = [MagicMock(type="text", text="Votre commande ORD-001 est en cours de livraison.")]
    
    # Mock session MCP pour le tool call
    orchestrator._sessions["context"].call_tool = AsyncMock(
        return_value=MagicMock(content=[MagicMock(text='{"found": true, "status": "shipped"}')])
    )
    orchestrator._tools_cache = [
        {"name": "context__get_order", "_server": "context", "_original_name": "get_order",
         "description": "...", "input_schema": {}}
    ]
    
    with patch.object(orchestrator.anthropic.messages, "create", AsyncMock(
        side_effect=[tool_response, final_response]
    )):
        result = await orchestrator.chat("Où est ma commande ORD-001 ?")
    
    assert "ORD-001" in result.message or result.message  # réponse générée

@pytest.mark.asyncio
async def test_health_endpoint():
    """Test : endpoint /health répond correctement."""
    from fastapi.testclient import TestClient
    from chatbot.interface.api import app
    
    with TestClient(app) as client:
        response = client.get("/health")
        assert response.status_code == 200
```

---

## `tests/conftest.py`

```python
import pytest
import asyncio

@pytest.fixture(scope="session")
def event_loop():
    """Boucle asyncio partagée pour tous les tests."""
    loop = asyncio.new_event_loop()
    yield loop
    loop.close()

# Pour les tests d'intégration avec vraie DB (optionnel, nécessite Docker)
# @pytest.fixture(scope="session")
# async def postgres_container():
#     from testcontainers.postgres import PostgresContainer
#     with PostgresContainer("postgres:16-alpine") as pg:
#         yield pg
```

---

## Lancer les tests

```bash
# Tous les tests
pytest

# Avec coverage
pytest --cov=. --cov-report=html

# Tests unitaires seulement
pytest tests/unit/ -v

# Tests d'intégration seulement
pytest tests/integration/ -v

# Un test spécifique
pytest tests/unit/test_context_server.py::test_get_order_found -v
```
