# Référence : MCP Servers (FastMCP)

## Dépendances
```toml
fastmcp = ">=2.0"
mcp = ">=1.0"
```

---

## 🟥 Context Server (PostgreSQL) — `mcp_servers/context_server/server.py`

```python
from fastmcp import FastMCP
from loguru import logger
from .db.connection import get_db_session
from .tools import orders, customers, transactions

mcp = FastMCP(
    name="mcp-context-server",
    instructions="""
    Serveur MCP pour les données transactionnelles en temps réel.
    Répond aux questions opérationnelles : commandes, clients, transactions financières.
    """
)

# Enregistrement des tools
mcp.include_tools(orders.router)
mcp.include_tools(customers.router)
mcp.include_tools(transactions.router)

if __name__ == "__main__":
    import os
    transport = os.getenv("MCP_TRANSPORT", "sse")
    port = int(os.getenv("CONTEXT_SERVER_PORT", 8001))
    
    if transport == "sse":
        mcp.run(transport="sse", host="0.0.0.0", port=port)
    else:
        mcp.run(transport="stdio")
```

## Tools — `mcp_servers/context_server/tools/orders.py`

```python
from fastmcp import FastMCP
from pydantic import BaseModel, Field
from loguru import logger
from ..db.connection import get_db_session

router = FastMCP("orders-tools")

class OrderResponse(BaseModel):
    order_id: str
    customer_id: str
    status: str
    total_amount: float
    items: list[dict]
    created_at: str

@router.tool()
async def get_order(
    order_id: str = Field(description="L'identifiant unique de la commande (ex: ORD-12345)")
) -> dict:
    """Récupère les détails complets d'une commande par son ID."""
    async with get_db_session() as session:
        try:
            result = await session.execute(
                "SELECT * FROM orders WHERE order_id = $1", order_id
            )
            row = result.fetchone()
            if not row:
                return {"found": False, "error": f"Commande {order_id} introuvable"}
            return {"found": True, "data": dict(row)}
        except Exception as e:
            logger.error(f"get_order({order_id}): {e}")
            return {"found": False, "error": str(e)}

@router.tool()
async def track_order(
    order_id: str = Field(description="ID de la commande à tracker"),
    customer_email: str = Field(description="Email du client pour vérification", default=None)
) -> dict:
    """Suit l'état de livraison d'une commande."""
    async with get_db_session() as session:
        try:
            query = """
                SELECT o.order_id, o.status, o.shipping_status, 
                       o.tracking_number, o.estimated_delivery,
                       c.email
                FROM orders o
                JOIN customers c ON o.customer_id = c.customer_id
                WHERE o.order_id = $1
            """
            result = await session.execute(query, order_id)
            row = result.fetchone()
            if not row:
                return {"found": False, "error": "Commande introuvable"}
            data = dict(row)
            if customer_email and data["email"] != customer_email:
                return {"found": False, "error": "Email ne correspond pas à cette commande"}
            return {"found": True, "tracking": data}
        except Exception as e:
            logger.error(f"track_order error: {e}")
            return {"found": False, "error": str(e)}

@router.tool()
async def get_customer_orders(
    customer_id: str = Field(description="ID du client"),
    limit: int = Field(description="Nombre max de commandes à retourner", default=10)
) -> dict:
    """Récupère l'historique des commandes d'un client."""
    async with get_db_session() as session:
        try:
            result = await session.execute(
                "SELECT * FROM orders WHERE customer_id = $1 ORDER BY created_at DESC LIMIT $2",
                customer_id, limit
            )
            rows = result.fetchall()
            return {"found": True, "orders": [dict(r) for r in rows], "count": len(rows)}
        except Exception as e:
            return {"found": False, "error": str(e)}
```

## Tools — `mcp_servers/context_server/tools/customers.py`

```python
from fastmcp import FastMCP
from pydantic import Field
from ..db.connection import get_db_session

router = FastMCP("customers-tools")

@router.tool()
async def get_customer_profile(
    customer_id: str = Field(description="ID unique du client")
) -> dict:
    """Récupère le profil complet d'un client : infos perso, adresses, préférences."""
    async with get_db_session() as session:
        try:
            result = await session.execute(
                "SELECT * FROM customers WHERE customer_id = $1", customer_id
            )
            row = result.fetchone()
            if not row:
                return {"found": False, "error": f"Client {customer_id} introuvable"}
            return {"found": True, "profile": dict(row)}
        except Exception as e:
            return {"found": False, "error": str(e)}

@router.tool()
async def get_customer_spending(
    customer_id: str = Field(description="ID du client"),
    period_days: int = Field(description="Période en jours (ex: 30, 90, 365)", default=30)
) -> dict:
    """Calcule le total des dépenses d'un client sur une période donnée."""
    async with get_db_session() as session:
        try:
            result = await session.execute("""
                SELECT 
                    SUM(total_amount) as total_spent,
                    COUNT(*) as order_count,
                    AVG(total_amount) as avg_order_value
                FROM orders 
                WHERE customer_id = $1 
                  AND created_at >= NOW() - INTERVAL '$2 days'
                  AND status != 'cancelled'
            """, customer_id, period_days)
            row = result.fetchone()
            return {"found": True, "spending": dict(row), "period_days": period_days}
        except Exception as e:
            return {"found": False, "error": str(e)}
```

---

## 🟦 Memory Server (MongoDB) — `mcp_servers/memory_server/server.py`

```python
from fastmcp import FastMCP
from .tools import products, reviews, inventory

mcp = FastMCP(
    name="mcp-memory-server",
    instructions="""
    Base de connaissances produits. Répond aux questions sur le catalogue,
    les spécifications techniques, les avis clients et les stocks.
    """
)

mcp.include_tools(products.router)
mcp.include_tools(reviews.router)
mcp.include_tools(inventory.router)

if __name__ == "__main__":
    import os
    port = int(os.getenv("MEMORY_SERVER_PORT", 8002))
    mcp.run(transport="sse", host="0.0.0.0", port=port)
```

## Tools — `mcp_servers/memory_server/tools/products.py`

```python
from fastmcp import FastMCP
from pydantic import Field
from ..db.connection import get_products_collection

router = FastMCP("products-tools")

@router.tool()
async def search_products(
    query: str = Field(description="Texte de recherche (nom, catégorie, marque)"),
    limit: int = Field(description="Nombre max de résultats", default=5)
) -> dict:
    """Recherche des produits dans le catalogue par texte libre."""
    collection = await get_products_collection()
    try:
        cursor = collection.find(
            {"$text": {"$search": query}},
            {"score": {"$meta": "textScore"}}
        ).sort([("score", {"$meta": "textScore"})]).limit(limit)
        
        products = await cursor.to_list(length=limit)
        # Convertir ObjectId en string
        for p in products:
            p["_id"] = str(p["_id"])
        
        return {"found": True, "products": products, "count": len(products)}
    except Exception as e:
        return {"found": False, "error": str(e)}

@router.tool()
async def get_product_specs(
    product_id: str = Field(description="ID du produit"),
    include_variants: bool = Field(description="Inclure les variantes (couleurs, tailles)", default=False)
) -> dict:
    """Récupère les spécifications techniques complètes d'un produit."""
    collection = await get_products_collection()
    try:
        from bson import ObjectId
        product = await collection.find_one({"_id": ObjectId(product_id)})
        if not product:
            return {"found": False, "error": f"Produit {product_id} introuvable"}
        product["_id"] = str(product["_id"])
        if not include_variants:
            product.pop("variants", None)
        return {"found": True, "product": product}
    except Exception as e:
        return {"found": False, "error": str(e)}

@router.tool()
async def get_similar_products(
    product_id: str = Field(description="ID du produit de référence"),
    limit: int = Field(description="Nombre de produits similaires", default=4)
) -> dict:
    """Trouve des produits similaires basé sur la catégorie et les tags."""
    collection = await get_products_collection()
    try:
        from bson import ObjectId
        ref = await collection.find_one({"_id": ObjectId(product_id)}, {"category": 1, "tags": 1})
        if not ref:
            return {"found": False, "error": "Produit de référence introuvable"}
        
        cursor = collection.find(
            {
                "_id": {"$ne": ObjectId(product_id)},
                "$or": [
                    {"category": ref.get("category")},
                    {"tags": {"$in": ref.get("tags", [])}}
                ]
            }
        ).limit(limit)
        
        similars = await cursor.to_list(length=limit)
        for p in similars:
            p["_id"] = str(p["_id"])
        
        return {"found": True, "similar_products": similars}
    except Exception as e:
        return {"found": False, "error": str(e)}
```

## Tools — `mcp_servers/memory_server/tools/reviews.py`

```python
from fastmcp import FastMCP
from pydantic import Field
from ..db.connection import get_reviews_collection

router = FastMCP("reviews-tools")

@router.tool()
async def get_product_reviews(
    product_id: str = Field(description="ID du produit"),
    min_rating: int = Field(description="Note minimale (1-5)", default=1),
    limit: int = Field(description="Nombre max d'avis", default=10)
) -> dict:
    """Récupère les avis clients d'un produit, avec filtrage par note."""
    collection = await get_reviews_collection()
    try:
        cursor = collection.find(
            {"product_id": product_id, "rating": {"$gte": min_rating}},
            sort=[("helpful_votes", -1)]
        ).limit(limit)
        reviews = await cursor.to_list(length=limit)
        for r in reviews:
            r["_id"] = str(r["_id"])
        
        # Calcul de la note moyenne
        avg_rating = sum(r["rating"] for r in reviews) / len(reviews) if reviews else 0
        
        return {
            "found": True,
            "reviews": reviews,
            "count": len(reviews),
            "average_rating": round(avg_rating, 2)
        }
    except Exception as e:
        return {"found": False, "error": str(e)}

@router.tool()
async def get_review_sentiment_summary(
    product_id: str = Field(description="ID du produit")
) -> dict:
    """Agrège les sentiments des avis : points positifs et négatifs récurrents."""
    collection = await get_reviews_collection()
    try:
        pipeline = [
            {"$match": {"product_id": product_id}},
            {"$group": {
                "_id": None,
                "avg_rating": {"$avg": "$rating"},
                "total_reviews": {"$sum": 1},
                "five_stars": {"$sum": {"$cond": [{"$eq": ["$rating", 5]}, 1, 0]}},
                "one_stars": {"$sum": {"$cond": [{"$eq": ["$rating", 1]}, 1, 0]}},
                "positive_tags": {"$push": "$positive_aspects"},
                "negative_tags": {"$push": "$negative_aspects"}
            }}
        ]
        result = await collection.aggregate(pipeline).to_list(1)
        if not result:
            return {"found": False, "error": "Aucun avis trouvé"}
        return {"found": True, "sentiment": result[0]}
    except Exception as e:
        return {"found": False, "error": str(e)}
```

---

## 🟩 Decision Server (BigQuery) — `mcp_servers/decision_server/server.py`

```python
from fastmcp import FastMCP
from .tools import forecasting, trends, kpis

mcp = FastMCP(
    name="mcp-decision-server",
    instructions="""
    Moteur d'aide à la décision stratégique. Répond aux questions analytiques :
    prévisions de ventes, tendances, rentabilité, KPIs globaux.
    """
)

mcp.include_tools(forecasting.router)
mcp.include_tools(trends.router)
mcp.include_tools(kpis.router)

if __name__ == "__main__":
    import os
    port = int(os.getenv("DECISION_SERVER_PORT", 8003))
    mcp.run(transport="sse", host="0.0.0.0", port=port)
```

## Tools — `mcp_servers/decision_server/tools/forecasting.py`

```python
from fastmcp import FastMCP
from pydantic import Field
from ..db.connection import get_bigquery_client

router = FastMCP("forecasting-tools")

@router.tool()
async def get_sales_forecast(
    category: str = Field(description="Catégorie de produit (ex: 'smartphones', 'laptops')"),
    horizon_days: int = Field(description="Horizon de prévision en jours (ex: 30, 90)", default=30)
) -> dict:
    """Prédit les ventes futures d'une catégorie sur un horizon donné."""
    client = get_bigquery_client()
    try:
        query = f"""
            SELECT 
                forecast_date,
                predicted_sales,
                lower_bound,
                upper_bound,
                confidence_level
            FROM `{client.project}.analytics.sales_forecasts`
            WHERE category = @category
              AND forecast_date BETWEEN CURRENT_DATE() 
                  AND DATE_ADD(CURRENT_DATE(), INTERVAL @horizon DAY)
            ORDER BY forecast_date
        """
        job_config = bigquery.QueryJobConfig(
            query_parameters=[
                bigquery.ScalarQueryParameter("category", "STRING", category),
                bigquery.ScalarQueryParameter("horizon", "INT64", horizon_days),
            ]
        )
        results = client.query(query, job_config=job_config).result()
        rows = [dict(row) for row in results]
        return {"found": True, "forecast": rows, "category": category, "horizon_days": horizon_days}
    except Exception as e:
        return {"found": False, "error": str(e)}

@router.tool()
async def get_top_performing_categories(
    period: str = Field(description="Période : 'last_week', 'last_month', 'last_quarter'", default="last_month"),
    limit: int = Field(description="Nombre de catégories à retourner", default=5)
) -> dict:
    """Identifie les catégories les plus rentables sur une période."""
    client = get_bigquery_client()
    try:
        period_map = {"last_week": 7, "last_month": 30, "last_quarter": 90}
        days = period_map.get(period, 30)
        
        query = f"""
            SELECT 
                category,
                SUM(revenue) as total_revenue,
                SUM(profit) as total_profit,
                ROUND(SUM(profit) / SUM(revenue) * 100, 2) as profit_margin_pct,
                COUNT(DISTINCT order_id) as order_count
            FROM `{client.project}.analytics.sales_summary`
            WHERE order_date >= DATE_SUB(CURRENT_DATE(), INTERVAL {days} DAY)
            GROUP BY category
            ORDER BY total_profit DESC
            LIMIT {limit}
        """
        results = client.query(query).result()
        rows = [dict(row) for row in results]
        return {"found": True, "top_categories": rows, "period": period}
    except Exception as e:
        return {"found": False, "error": str(e)}
```
