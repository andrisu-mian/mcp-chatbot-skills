# Référence : Connexions Bases de Données

## 🟥 PostgreSQL — `mcp_servers/context_server/db/connection.py`

```python
from contextlib import asynccontextmanager
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession, async_sessionmaker
from loguru import logger
from shared.config import get_settings

_engine = None
_session_factory = None

def get_engine():
    global _engine
    if _engine is None:
        settings = get_settings()
        _engine = create_async_engine(
            settings.POSTGRES_URL,
            pool_size=10,
            max_overflow=20,
            pool_pre_ping=True,
            pool_recycle=3600,
            echo=settings.DB_ECHO
        )
    return _engine

def get_session_factory():
    global _session_factory
    if _session_factory is None:
        _session_factory = async_sessionmaker(
            get_engine(),
            class_=AsyncSession,
            expire_on_commit=False
        )
    return _session_factory

@asynccontextmanager
async def get_db_session():
    """Context manager pour une session DB avec gestion automatique des transactions."""
    session_factory = get_session_factory()
    async with session_factory() as session:
        try:
            yield session
            await session.commit()
        except Exception:
            await session.rollback()
            raise
        finally:
            await session.close()
```

## `mcp_servers/context_server/db/models.py`

```python
from datetime import datetime
from sqlalchemy import String, Float, DateTime, ForeignKey, JSON, Enum as SAEnum
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column, relationship
import enum

class Base(DeclarativeBase):
    pass

class OrderStatus(str, enum.Enum):
    PENDING = "pending"
    CONFIRMED = "confirmed"
    SHIPPED = "shipped"
    DELIVERED = "delivered"
    CANCELLED = "cancelled"
    REFUNDED = "refunded"

class Customer(Base):
    __tablename__ = "customers"
    
    customer_id: Mapped[str] = mapped_column(String, primary_key=True)
    email: Mapped[str] = mapped_column(String, unique=True, nullable=False)
    full_name: Mapped[str] = mapped_column(String, nullable=False)
    phone: Mapped[str | None] = mapped_column(String)
    address: Mapped[dict | None] = mapped_column(JSON)
    created_at: Mapped[datetime] = mapped_column(DateTime, default=datetime.utcnow)
    
    orders: Mapped[list["Order"]] = relationship(back_populates="customer")

class Order(Base):
    __tablename__ = "orders"
    
    order_id: Mapped[str] = mapped_column(String, primary_key=True)
    customer_id: Mapped[str] = mapped_column(ForeignKey("customers.customer_id"))
    status: Mapped[OrderStatus] = mapped_column(SAEnum(OrderStatus), default=OrderStatus.PENDING)
    total_amount: Mapped[float] = mapped_column(Float, nullable=False)
    items: Mapped[list] = mapped_column(JSON, default=list)
    shipping_address: Mapped[dict] = mapped_column(JSON)
    tracking_number: Mapped[str | None] = mapped_column(String)
    estimated_delivery: Mapped[datetime | None] = mapped_column(DateTime)
    created_at: Mapped[datetime] = mapped_column(DateTime, default=datetime.utcnow)
    
    customer: Mapped["Customer"] = relationship(back_populates="orders")
    transactions: Mapped[list["Transaction"]] = relationship(back_populates="order")

class Transaction(Base):
    __tablename__ = "transactions"
    
    transaction_id: Mapped[str] = mapped_column(String, primary_key=True)
    order_id: Mapped[str] = mapped_column(ForeignKey("orders.order_id"))
    amount: Mapped[float] = mapped_column(Float)
    currency: Mapped[str] = mapped_column(String, default="EUR")
    payment_method: Mapped[str] = mapped_column(String)
    status: Mapped[str] = mapped_column(String)
    created_at: Mapped[datetime] = mapped_column(DateTime, default=datetime.utcnow)
    
    order: Mapped["Order"] = relationship(back_populates="transactions")
```

---

## 🟦 MongoDB — `mcp_servers/memory_server/db/connection.py`

```python
from motor.motor_asyncio import AsyncIOMotorClient, AsyncIOMotorDatabase
from beanie import init_beanie
from loguru import logger
from shared.config import get_settings

_client: AsyncIOMotorClient | None = None
_database: AsyncIOMotorDatabase | None = None

async def init_mongodb():
    """Initialise la connexion MongoDB et Beanie ODM."""
    global _client, _database
    settings = get_settings()
    
    _client = AsyncIOMotorClient(
        settings.MONGODB_URL,
        maxPoolSize=20,
        minPoolSize=5,
        serverSelectionTimeoutMS=5000
    )
    _database = _client[settings.MONGODB_DB_NAME]
    
    # Initialiser Beanie avec les modèles de documents
    from .documents import Product, Review, InventoryItem
    await init_beanie(database=_database, document_models=[Product, Review, InventoryItem])
    logger.info(f"✅ MongoDB connecté : {settings.MONGODB_DB_NAME}")

async def get_products_collection():
    if _database is None:
        await init_mongodb()
    return _database["products"]

async def get_reviews_collection():
    if _database is None:
        await init_mongodb()
    return _database["reviews"]

async def get_inventory_collection():
    if _database is None:
        await init_mongodb()
    return _database["inventory"]

async def close_mongodb():
    if _client:
        _client.close()
```

## `mcp_servers/memory_server/db/documents.py` (Beanie ODM)

```python
from datetime import datetime
from typing import Optional
from beanie import Document, Indexed
from pydantic import Field

class Product(Document):
    """Modèle Beanie pour les produits MongoDB."""
    
    name: Indexed(str)
    brand: str
    category: Indexed(str)
    description: str
    price: float
    currency: str = "EUR"
    images: list[str] = []
    specifications: dict = {}
    tags: list[str] = []
    variants: list[dict] = []  # couleurs, tailles, etc.
    is_active: bool = True
    created_at: datetime = Field(default_factory=datetime.utcnow)
    
    class Settings:
        name = "products"
        indexes = [
            [("name", "text"), ("description", "text"), ("tags", "text")],  # Text search
        ]

class Review(Document):
    """Avis clients."""
    
    product_id: Indexed(str)
    customer_id: str
    rating: int  # 1-5
    title: str
    body: str
    positive_aspects: list[str] = []
    negative_aspects: list[str] = []
    helpful_votes: int = 0
    verified_purchase: bool = False
    created_at: datetime = Field(default_factory=datetime.utcnow)
    
    class Settings:
        name = "reviews"

class InventoryItem(Document):
    """Stock produit."""
    
    product_id: Indexed(str, unique=True)
    quantity_available: int
    quantity_reserved: int = 0
    warehouse_location: str
    last_restock_date: Optional[datetime] = None
    
    @property
    def quantity_sellable(self) -> int:
        return self.quantity_available - self.quantity_reserved
    
    class Settings:
        name = "inventory"
```

---

## 🟩 BigQuery — `mcp_servers/decision_server/db/connection.py`

```python
from google.cloud import bigquery
from google.oauth2 import service_account
from loguru import logger
from functools import lru_cache
from shared.config import get_settings

@lru_cache(maxsize=1)
def get_bigquery_client() -> bigquery.Client:
    """Singleton BigQuery client avec authentification."""
    settings = get_settings()
    
    if settings.GOOGLE_APPLICATION_CREDENTIALS:
        credentials = service_account.Credentials.from_service_account_file(
            settings.GOOGLE_APPLICATION_CREDENTIALS,
            scopes=["https://www.googleapis.com/auth/bigquery.readonly"]
        )
        client = bigquery.Client(
            project=settings.BIGQUERY_PROJECT_ID,
            credentials=credentials
        )
    else:
        # ADC (Application Default Credentials) - pour GCP natif
        client = bigquery.Client(project=settings.BIGQUERY_PROJECT_ID)
    
    logger.info(f"✅ BigQuery client initialisé : projet {settings.BIGQUERY_PROJECT_ID}")
    return client

async def run_query_async(query: str, parameters: list = None) -> list[dict]:
    """Exécute une requête BigQuery de manière async via asyncio executor."""
    import asyncio
    loop = asyncio.get_event_loop()
    return await loop.run_in_executor(None, _run_query_sync, query, parameters)

def _run_query_sync(query: str, parameters: list = None) -> list[dict]:
    client = get_bigquery_client()
    job_config = bigquery.QueryJobConfig(query_parameters=parameters or [])
    results = client.query(query, job_config=job_config).result()
    return [dict(row) for row in results]
```
