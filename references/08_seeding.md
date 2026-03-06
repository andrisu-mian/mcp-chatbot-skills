# Référence : Scripts de Seed des Bases de Données

## `scripts/seed_postgres.py`

```python
#!/usr/bin/env python3
"""Seed la base PostgreSQL avec des données e-commerce de test."""

import asyncio
import uuid
from datetime import datetime, timedelta
import random
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession
from sqlalchemy.orm import sessionmaker
from mcp_servers.context_server.db.models import Base, Customer, Order, Transaction, OrderStatus
from shared.config import get_settings

SAMPLE_CUSTOMERS = [
    {"customer_id": "CUST-001", "email": "jean.dupont@email.fr", "full_name": "Jean Dupont",
     "phone": "+33612345678", "address": {"street": "12 rue de la Paix", "city": "Paris", "zip": "75001"}},
    {"customer_id": "CUST-002", "email": "marie.martin@email.fr", "full_name": "Marie Martin",
     "phone": "+33698765432", "address": {"street": "5 avenue Foch", "city": "Lyon", "zip": "69001"}},
    {"customer_id": "CUST-003", "email": "pierre.bernard@email.fr", "full_name": "Pierre Bernard",
     "phone": "+33745678901", "address": {"street": "23 bd Haussman", "city": "Bordeaux", "zip": "33000"}},
]

SAMPLE_ORDERS = [
    {
        "order_id": "ORD-2024-001",
        "customer_id": "CUST-001",
        "status": OrderStatus.DELIVERED,
        "total_amount": 999.00,
        "items": [{"sku": "SAMSUNG-S24", "name": "Samsung Galaxy S24", "qty": 1, "price": 999.00}],
        "tracking_number": "FR123456789",
        "estimated_delivery": datetime.now() - timedelta(days=2)
    },
    {
        "order_id": "ORD-2024-002",
        "customer_id": "CUST-002",
        "status": OrderStatus.SHIPPED,
        "total_amount": 1349.00,
        "items": [
            {"sku": "MACBOOK-AIR", "name": "MacBook Air M3", "qty": 1, "price": 1299.00},
            {"sku": "CASE-MBA", "name": "Housse MacBook", "qty": 1, "price": 50.00}
        ],
        "tracking_number": "FR987654321",
        "estimated_delivery": datetime.now() + timedelta(days=1)
    },
    {
        "order_id": "ORD-2024-003",
        "customer_id": "CUST-001",
        "status": OrderStatus.PENDING,
        "total_amount": 79.99,
        "items": [{"sku": "HEADPHONES-JBL", "name": "JBL Tune 670NC", "qty": 1, "price": 79.99}],
        "tracking_number": None,
        "estimated_delivery": datetime.now() + timedelta(days=5)
    },
]

async def seed_postgres():
    settings = get_settings()
    engine = create_async_engine(settings.POSTGRES_URL, echo=True)
    
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    
    async_session = sessionmaker(engine, class_=AsyncSession)
    
    async with async_session() as session:
        # Clients
        for c_data in SAMPLE_CUSTOMERS:
            customer = Customer(**c_data)
            session.add(customer)
        await session.flush()
        
        # Commandes
        for o_data in SAMPLE_ORDERS:
            order = Order(
                shipping_address={"city": "Paris"},
                **o_data
            )
            session.add(order)
        await session.flush()
        
        # Transactions
        for order in SAMPLE_ORDERS:
            if order["status"] != OrderStatus.PENDING:
                tx = Transaction(
                    transaction_id=f"TX-{order['order_id']}",
                    order_id=order["order_id"],
                    amount=order["total_amount"],
                    currency="EUR",
                    payment_method="card",
                    status="completed"
                )
                session.add(tx)
        
        await session.commit()
    
    print(f"✅ PostgreSQL seedé : {len(SAMPLE_CUSTOMERS)} clients, {len(SAMPLE_ORDERS)} commandes")
    await engine.dispose()

if __name__ == "__main__":
    asyncio.run(seed_postgres())
```

---

## `scripts/seed_mongodb.py`

```python
#!/usr/bin/env python3
"""Seed MongoDB avec le catalogue produits, avis et stocks."""

import asyncio
from motor.motor_asyncio import AsyncIOMotorClient
from shared.config import get_settings

SAMPLE_PRODUCTS = [
    {
        "name": "Samsung Galaxy S24",
        "brand": "Samsung",
        "category": "smartphones",
        "description": "Smartphone flagship Samsung avec IA intégrée, écran Dynamic AMOLED 6.2\", processeur Exynos 2400.",
        "price": 999.00,
        "currency": "EUR",
        "specifications": {
            "display": "6.2\" Dynamic AMOLED 2X, 120Hz",
            "processor": "Exynos 2400",
            "ram": "8GB",
            "storage": ["128GB", "256GB"],
            "camera": "50MP + 12MP + 10MP",
            "battery": "4000mAh",
            "os": "Android 14 + One UI 6.1"
        },
        "tags": ["samsung", "android", "5G", "IA", "flagship"],
        "variants": [
            {"color": "Phantom Black", "storage": "128GB", "sku": "S24-BLK-128"},
            {"color": "Marble Gray", "storage": "256GB", "sku": "S24-GRY-256"},
        ],
        "is_active": True
    },
    {
        "name": "MacBook Air M3",
        "brand": "Apple",
        "category": "laptops",
        "description": "Laptop ultra-fin Apple avec puce M3, autonomie exceptionnelle de 18h.",
        "price": 1299.00,
        "currency": "EUR",
        "specifications": {
            "display": "13.6\" Liquid Retina",
            "processor": "Apple M3 (8 coeurs CPU, 10 coeurs GPU)",
            "ram": "8GB unified memory",
            "storage": ["256GB SSD", "512GB SSD"],
            "battery": "52.6Wh, 18h autonomie",
            "weight": "1.24kg",
            "os": "macOS Sonoma"
        },
        "tags": ["apple", "macbook", "m3", "ultrabook", "macos"],
        "variants": [
            {"color": "Midnight", "storage": "256GB", "sku": "MBA-M3-MID-256"},
            {"color": "Starlight", "storage": "512GB", "sku": "MBA-M3-STR-512"},
        ],
        "is_active": True
    },
    {
        "name": "JBL Tune 670NC",
        "brand": "JBL",
        "category": "audio",
        "description": "Casque sans fil avec réduction de bruit active, autonomie 50h.",
        "price": 79.99,
        "currency": "EUR",
        "specifications": {
            "type": "Over-ear",
            "connectivity": "Bluetooth 5.3",
            "anc": "Oui - Adaptive Noise Cancelling",
            "battery": "50h (ANC off) / 38h (ANC on)",
            "charging": "USB-C, 5min = 3h",
            "driver": "40mm"
        },
        "tags": ["jbl", "casque", "bluetooth", "anc", "audio"],
        "variants": [
            {"color": "Black", "sku": "JBL-670NC-BLK"},
            {"color": "White", "sku": "JBL-670NC-WHT"},
            {"color": "Blue", "sku": "JBL-670NC-BLU"},
        ],
        "is_active": True
    }
]

SAMPLE_REVIEWS = [
    {
        "product_id": None,  # Sera rempli dynamiquement
        "product_name": "Samsung Galaxy S24",  # Helper pour le mapping
        "customer_id": "CUST-002",
        "rating": 5,
        "title": "Excellent smartphone !",
        "body": "Très satisfait de ce Samsung S24. L'IA photo est bluffante, l'écran est magnifique.",
        "positive_aspects": ["qualité photo", "performance IA", "écran"],
        "negative_aspects": ["prix élevé"],
        "helpful_votes": 12,
        "verified_purchase": True
    },
    {
        "product_id": None,
        "product_name": "MacBook Air M3",
        "customer_id": "CUST-003",
        "rating": 5,
        "title": "Le meilleur laptop du marché",
        "body": "Autonomie incroyable, silence absolu (pas de ventilateur), performance exceptionnelle.",
        "positive_aspects": ["autonomie", "silence", "légèreté", "performance"],
        "negative_aspects": ["RAM non évolutive", "peu de ports"],
        "helpful_votes": 28,
        "verified_purchase": True
    }
]

SAMPLE_INVENTORY = [
    {"product_name": "Samsung Galaxy S24", "quantity_available": 45, "warehouse_location": "WH-PARIS-A12"},
    {"product_name": "MacBook Air M3", "quantity_available": 23, "warehouse_location": "WH-LYON-B05"},
    {"product_name": "JBL Tune 670NC", "quantity_available": 120, "warehouse_location": "WH-PARIS-C08"},
]

async def seed_mongodb():
    settings = get_settings()
    client = AsyncIOMotorClient(settings.MONGODB_URL)
    db = client[settings.MONGODB_DB_NAME]
    
    # Nettoyage
    await db.products.drop()
    await db.reviews.drop()
    await db.inventory.drop()
    
    # Index texte pour la recherche
    await db.products.create_index([("name", "text"), ("description", "text"), ("tags", "text")])
    await db.products.create_index("category")
    await db.reviews.create_index("product_id")
    await db.inventory.create_index("product_id", unique=True)
    
    # Insertion produits
    result = await db.products.insert_many(SAMPLE_PRODUCTS)
    product_ids = {p["name"]: str(oid) for p, oid in zip(SAMPLE_PRODUCTS, result.inserted_ids)}
    
    # Insertion avis avec les vrais IDs
    for review in SAMPLE_REVIEWS:
        review["product_id"] = product_ids.get(review.pop("product_name", ""))
    await db.reviews.insert_many(SAMPLE_REVIEWS)
    
    # Insertion inventory
    for inv in SAMPLE_INVENTORY:
        inv["product_id"] = product_ids.get(inv.pop("product_name", ""))
    await db.inventory.insert_many(SAMPLE_INVENTORY)
    
    print(f"✅ MongoDB seedé : {len(SAMPLE_PRODUCTS)} produits, {len(SAMPLE_REVIEWS)} avis, {len(SAMPLE_INVENTORY)} stocks")
    client.close()

if __name__ == "__main__":
    asyncio.run(seed_mongodb())
```

---

## `scripts/init_bigquery.py`

```python
#!/usr/bin/env python3
"""Crée les tables BigQuery et insère des données analytiques de test."""

from google.cloud import bigquery
from shared.config import get_settings

SALES_SUMMARY_SCHEMA = [
    bigquery.SchemaField("order_id", "STRING"),
    bigquery.SchemaField("order_date", "DATE"),
    bigquery.SchemaField("category", "STRING"),
    bigquery.SchemaField("product_name", "STRING"),
    bigquery.SchemaField("revenue", "FLOAT64"),
    bigquery.SchemaField("cost", "FLOAT64"),
    bigquery.SchemaField("profit", "FLOAT64"),
    bigquery.SchemaField("quantity_sold", "INT64"),
]

def init_bigquery():
    settings = get_settings()
    client = bigquery.Client(project=settings.BIGQUERY_PROJECT_ID)
    dataset_id = f"{settings.BIGQUERY_PROJECT_ID}.analytics"
    
    # Créer le dataset
    try:
        dataset = bigquery.Dataset(dataset_id)
        dataset.location = "EU"
        client.create_dataset(dataset, exists_ok=True)
        print(f"✅ Dataset '{dataset_id}' prêt")
    except Exception as e:
        print(f"Dataset déjà existant ou erreur : {e}")
    
    # Créer la table sales_summary
    table_id = f"{dataset_id}.sales_summary"
    table = bigquery.Table(table_id, schema=SALES_SUMMARY_SCHEMA)
    table.time_partitioning = bigquery.TimePartitioning(field="order_date")
    client.create_table(table, exists_ok=True)
    print(f"✅ Table '{table_id}' créée")
    
    # Insérer des données de test
    rows = [
        {"order_id": "ORD-2024-001", "order_date": "2024-01-15", "category": "smartphones",
         "product_name": "Samsung Galaxy S24", "revenue": 999.0, "cost": 650.0, "profit": 349.0, "quantity_sold": 1},
        {"order_id": "ORD-2024-002", "order_date": "2024-01-20", "category": "laptops",
         "product_name": "MacBook Air M3", "revenue": 1299.0, "cost": 900.0, "profit": 399.0, "quantity_sold": 1},
    ]
    
    errors = client.insert_rows_json(table, rows)
    if errors:
        print(f"Erreurs d'insertion : {errors}")
    else:
        print(f"✅ {len(rows)} lignes insérées dans sales_summary")

if __name__ == "__main__":
    init_bigquery()
```

---

## Ordre d'exécution

```bash
# 1. Démarrer les bases de données
docker compose up -d postgres mongodb

# 2. Seed PostgreSQL
python scripts/seed_postgres.py

# 3. Seed MongoDB
python scripts/seed_mongodb.py

# 4. Init BigQuery (nécessite GCP configuré)
python scripts/init_bigquery.py

# 5. Démarrer les serveurs MCP
python -m mcp_servers.context_server.server &
python -m mcp_servers.memory_server.server &
python -m mcp_servers.decision_server.server &

# 6. Démarrer le chatbot
chatbot

# 7. Tester
curl -X POST http://localhost:8000/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "Où est la commande ORD-2024-002 ?"}'
```
