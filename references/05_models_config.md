# Référence : Models Pydantic, Config & pyproject.toml

## `shared/config.py`

```python
from functools import lru_cache
from pydantic_settings import BaseSettings, SettingsConfigDict
from pydantic import Field

class Settings(BaseSettings):
    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
        case_sensitive=False
    )
    
    # ---- LLM ----
    ANTHROPIC_API_KEY: str
    
    # ---- Chatbot ----
    CHATBOT_PORT: int = 8000
    DEBUG: bool = False
    
    # ---- MCP Servers URLs ----
    CONTEXT_SERVER_URL: str = "http://localhost:8001/sse"
    MEMORY_SERVER_URL: str = "http://localhost:8002/sse"
    DECISION_SERVER_URL: str = "http://localhost:8003/sse"
    
    # ---- PostgreSQL ----
    POSTGRES_HOST: str = "localhost"
    POSTGRES_PORT: int = 5432
    POSTGRES_DB: str = "ecommerce_context"
    POSTGRES_USER: str = "postgres"
    POSTGRES_PASSWORD: str
    DB_ECHO: bool = False
    
    @property
    def POSTGRES_URL(self) -> str:
        return f"postgresql+asyncpg://{self.POSTGRES_USER}:{self.POSTGRES_PASSWORD}@{self.POSTGRES_HOST}:{self.POSTGRES_PORT}/{self.POSTGRES_DB}"
    
    # ---- MongoDB ----
    MONGODB_URL: str = "mongodb://localhost:27017"
    MONGODB_DB_NAME: str = "ecommerce_memory"
    
    # ---- BigQuery ----
    BIGQUERY_PROJECT_ID: str
    GOOGLE_APPLICATION_CREDENTIALS: str | None = None

@lru_cache(maxsize=1)
def get_settings() -> Settings:
    return Settings()
```

## `.env` (template)

```dotenv
# LLM
ANTHROPIC_API_KEY=sk-ant-...

# MCP Servers (en local)
CONTEXT_SERVER_URL=http://localhost:8001/sse
MEMORY_SERVER_URL=http://localhost:8002/sse
DECISION_SERVER_URL=http://localhost:8003/sse

# PostgreSQL
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_DB=ecommerce_context
POSTGRES_USER=postgres
POSTGRES_PASSWORD=your_password_here
DB_ECHO=false

# MongoDB
MONGODB_URL=mongodb://localhost:27017
MONGODB_DB_NAME=ecommerce_memory

# BigQuery
BIGQUERY_PROJECT_ID=your-gcp-project-id
GOOGLE_APPLICATION_CREDENTIALS=/path/to/service-account.json

# App
DEBUG=false
CHATBOT_PORT=8000
```

---

## `shared/models/chat.py`

```python
from pydantic import BaseModel, Field
from datetime import datetime

class ChatMessage(BaseModel):
    role: str = Field(..., pattern="^(user|assistant)$")
    content: str
    timestamp: datetime = Field(default_factory=datetime.utcnow)

class ChatResponse(BaseModel):
    message: str
    tool_calls_made: int = 0
    latency_ms: float | None = None

class ChatSession(BaseModel):
    session_id: str
    history: list[ChatMessage] = []
    created_at: datetime = Field(default_factory=datetime.utcnow)
    
    def add_message(self, role: str, content: str):
        self.history.append(ChatMessage(role=role, content=content))
    
    def to_anthropic_format(self) -> list[dict]:
        return [{"role": m.role, "content": m.content} for m in self.history]
```

## `shared/logging.py`

```python
import sys
from loguru import logger

def setup_logging(level: str = "INFO"):
    logger.remove()
    logger.add(
        sys.stdout,
        format="<green>{time:YYYY-MM-DD HH:mm:ss}</green> | <level>{level: <8}</level> | <cyan>{name}</cyan>:<cyan>{line}</cyan> - <level>{message}</level>",
        level=level,
        colorize=True
    )
    logger.add(
        "logs/app.log",
        rotation="10 MB",
        retention="7 days",
        level="DEBUG"
    )
```

## `shared/exceptions.py`

```python
class MCPConnectionError(Exception):
    """Impossible de se connecter à un serveur MCP."""
    pass

class MCPToolError(Exception):
    """Erreur lors de l'exécution d'un tool MCP."""
    pass

class DatabaseError(Exception):
    """Erreur de base de données."""
    pass

class ProductNotFoundError(Exception):
    """Produit introuvable dans le catalogue."""
    pass

class OrderNotFoundError(Exception):
    """Commande introuvable."""
    pass
```

---

## `pyproject.toml`

```toml
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[project]
name = "ecommerce-chatbot-mcp"
version = "1.0.0"
description = "Chatbot e-commerce avec architecture MCP multi-bases"
requires-python = ">=3.11"

dependencies = [
    # MCP Core
    "fastmcp>=2.0",
    "mcp>=1.0",
    "anthropic>=0.40",
    
    # API
    "fastapi>=0.115",
    "uvicorn[standard]>=0.32",
    "httpx>=0.28",
    "sse-starlette>=2.1",
    
    # PostgreSQL
    "sqlalchemy[asyncio]>=2.0",
    "asyncpg>=0.30",
    "alembic>=1.14",
    
    # MongoDB
    "motor>=3.6",
    "beanie>=1.27",
    
    # BigQuery
    "google-cloud-bigquery>=3.27",
    "google-cloud-bigquery-storage>=2.27",
    "db-dtypes>=1.3",
    "pandas>=2.2",
    
    # Config & Validation
    "pydantic>=2.10",
    "pydantic-settings>=2.7",
    "python-dotenv>=1.0",
    
    # Logging & Resilience
    "loguru>=0.7",
    "tenacity>=9.0",
    
    # CLI
    "rich>=13.9",
]

[project.optional-dependencies]
dev = [
    "pytest>=8.3",
    "pytest-asyncio>=0.24",
    "pytest-cov>=6.0",
    "testcontainers[postgresql,mongodb]>=4.9",
    "httpx>=0.28",  # TestClient
    "ruff>=0.8",
    "mypy>=1.13",
]

[project.scripts]
chatbot = "chatbot.main:main"
chatbot-cli = "chatbot.interface.cli:main"
context-server = "mcp_servers.context_server.server:main"
memory-server = "mcp_servers.memory_server.server:main"
decision-server = "mcp_servers.decision_server.server:main"

[tool.pytest.ini_options]
asyncio_mode = "auto"
testpaths = ["tests"]

[tool.ruff]
line-length = 100
target-version = "py311"
```
