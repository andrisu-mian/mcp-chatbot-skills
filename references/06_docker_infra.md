# Référence : Docker & Infrastructure

## `infrastructure/docker/docker-compose.yml`

```yaml
version: "3.9"

services:
  # ─── Bases de données ───────────────────────────────────────

  postgres:
    image: postgres:16-alpine
    container_name: mcp_postgres
    environment:
      POSTGRES_DB: ecommerce_context
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./init/postgres_schema.sql:/docker-entrypoint-initdb.d/01_schema.sql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5

  mongodb:
    image: mongo:7.0
    container_name: mcp_mongodb
    environment:
      MONGO_INITDB_DATABASE: ecommerce_memory
    ports:
      - "27017:27017"
    volumes:
      - mongodb_data:/data/db
    healthcheck:
      test: ["CMD", "mongosh", "--eval", "db.adminCommand('ping')"]
      interval: 10s
      timeout: 5s
      retries: 5

  # ─── MCP Serveurs ────────────────────────────────────────────

  context-server:
    build:
      context: ../..
      dockerfile: infrastructure/docker/Dockerfile.context
    container_name: mcp_context
    ports:
      - "8001:8001"
    environment:
      MCP_TRANSPORT: sse
      CONTEXT_SERVER_PORT: 8001
      POSTGRES_HOST: postgres
      POSTGRES_PORT: 5432
      POSTGRES_DB: ecommerce_context
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    depends_on:
      postgres:
        condition: service_healthy
    restart: unless-stopped

  memory-server:
    build:
      context: ../..
      dockerfile: infrastructure/docker/Dockerfile.memory
    container_name: mcp_memory
    ports:
      - "8002:8002"
    environment:
      MCP_TRANSPORT: sse
      MEMORY_SERVER_PORT: 8002
      MONGODB_URL: mongodb://mongodb:27017
      MONGODB_DB_NAME: ecommerce_memory
    depends_on:
      mongodb:
        condition: service_healthy
    restart: unless-stopped

  decision-server:
    build:
      context: ../..
      dockerfile: infrastructure/docker/Dockerfile.decision
    container_name: mcp_decision
    ports:
      - "8003:8003"
    environment:
      MCP_TRANSPORT: sse
      DECISION_SERVER_PORT: 8003
      BIGQUERY_PROJECT_ID: ${BIGQUERY_PROJECT_ID}
    volumes:
      - ${GOOGLE_APPLICATION_CREDENTIALS}:/app/credentials.json:ro
    environment:
      GOOGLE_APPLICATION_CREDENTIALS: /app/credentials.json
    restart: unless-stopped

  # ─── Chatbot API ─────────────────────────────────────────────

  chatbot:
    build:
      context: ../..
      dockerfile: infrastructure/docker/Dockerfile.chatbot
    container_name: mcp_chatbot
    ports:
      - "8000:8000"
    environment:
      ANTHROPIC_API_KEY: ${ANTHROPIC_API_KEY}
      CONTEXT_SERVER_URL: http://context-server:8001/sse
      MEMORY_SERVER_URL: http://memory-server:8002/sse
      DECISION_SERVER_URL: http://decision-server:8003/sse
      CHATBOT_PORT: 8000
    depends_on:
      - context-server
      - memory-server
      - decision-server
    restart: unless-stopped

volumes:
  postgres_data:
  mongodb_data:
```

---

## `infrastructure/docker/Dockerfile.chatbot`

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY pyproject.toml .
RUN pip install --no-cache-dir -e ".[dev]"

COPY chatbot/ ./chatbot/
COPY mcp_orchestrator/ ./mcp_orchestrator/
COPY shared/ ./shared/

EXPOSE 8000
CMD ["chatbot"]
```

## `infrastructure/docker/Dockerfile.context`

```dockerfile
FROM python:3.11-slim

WORKDIR /app

RUN apt-get update && apt-get install -y libpq-dev gcc && rm -rf /var/lib/apt/lists/*

COPY pyproject.toml .
RUN pip install --no-cache-dir fastmcp mcp sqlalchemy asyncpg alembic pydantic pydantic-settings loguru

COPY mcp_servers/context_server/ ./mcp_servers/context_server/
COPY shared/ ./shared/

EXPOSE 8001
CMD ["python", "-m", "mcp_servers.context_server.server"]
```

## `infrastructure/docker/Dockerfile.memory`

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY pyproject.toml .
RUN pip install --no-cache-dir fastmcp mcp motor beanie pydantic pydantic-settings loguru

COPY mcp_servers/memory_server/ ./mcp_servers/memory_server/
COPY shared/ ./shared/

EXPOSE 8002
CMD ["python", "-m", "mcp_servers.memory_server.server"]
```

## `infrastructure/docker/Dockerfile.decision`

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY pyproject.toml .
RUN pip install --no-cache-dir fastmcp mcp google-cloud-bigquery pandas db-dtypes pydantic pydantic-settings loguru

COPY mcp_servers/decision_server/ ./mcp_servers/decision_server/
COPY shared/ ./shared/

EXPOSE 8003
CMD ["python", "-m", "mcp_servers.decision_server.server"]
```

---

## Commandes utiles

```bash
# Démarrer tout l'environnement
docker compose -f infrastructure/docker/docker-compose.yml up -d

# Voir les logs de tous les serveurs MCP
docker compose logs -f context-server memory-server decision-server

# Reconstruire après changement de code
docker compose build chatbot && docker compose up -d chatbot

# Arrêter et nettoyer
docker compose down -v

# Tester le chatbot
curl -X POST http://localhost:8000/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "Où est ma commande ORD-12345 ?"}'

# Vérifier le health
curl http://localhost:8000/health
```
