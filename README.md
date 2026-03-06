# E-Commerce MCP Chatbot

Bienvenue dans le projet **E-Commerce Chatbot** basé sur l'architecture MCP (Model Context Protocol).

---

## 🤖 Instructions Pédagogiques pour l'Agent Antigravity (IA)

Ce projet est encadré par des règles d'architecture et de conception strictes. **En tant qu'agent Antigravity, vous devez lire et appliquer les directives suivantes avant toute modification de code.**

### 1. Consulter le Skill et les Références
La documentation source de vérité pour la génération de code de ce projet se trouve dans le fichier [`SKILL.md`](./SKILL.md) et le dossier [`references/`](./references/). 
Selon le composant sur lequel vous intervenez, vous devez **impérativement lire le fichier de référence associé** avant de proposer ou écrire du code :
- `references/01_mcp_servers.md` : Serveurs MCP (Context/PostgreSQL, Memory/MongoDB, Decision/BigQuery) avec FastMCP.
- `references/02_orchestrator.md` : Client MCP orchestrateur et routeur.
- `references/03_databases.md` : Connexions aux bases de données asynchrones (PG, Mongo, BQ).
- `references/04_api_chatbot.md` : Implémentation de l'interface FastAPI et CLI.
- `references/05_models_config.md` : Modèles Pydantic v2, configurations `.env` et `pyproject.toml`.
- `references/06_docker_infra.md` : Infrastructure Docker et Docker Compose.
- `references/07_tests.md` : Stratégies et exemples de tests unitaires/intégration.
- `references/08_seeding.md` : Scripts d'initialisation des bases de données.

### 2. Règles Fondamentales de Développement
Votre code généré ou modifié doit respecter ces contraintes absolues :
- **Tout asynchrone (`async/await`)** : Les handlers FastMCP et requêtes BDD ne doivent jamais bloquer la boucle d'événements.
- **Séparation des canaux (Transport MCP)** : En développement local utilisez `stdio` ; en production/Docker prévoyez un transport `sse`.
- **Typage fort (Pydantic v2)** : Utilisez `BaseModel` avec le validateur `model_validator` et décrivez systématiquement les champs via `Field(description="...")` pour que le LLM puisse bien exploiter les tools.
- **Patterns de Tools Sécurisés** : Encapsulez toujours le code d'un outil MCP (`@mcp.tool()`) dans un `try/expect` robuste. Vos outputs doivent toujours informer sur le succès ou l'échec pour garder l'orchestrateur au courant :
  `return {"data": result, "found": True}` ou `return {"error": str(e), "found": False}`.
- **Configuration** : Ne stockez _aucun_ secret en dur. Basez-vous exclusivement sur `pydantic-settings` et les variables d'environnement (`.env`).

### 3. Architecture Technique Cible
Gardez cette Topologie de ports et de services en tête pour vos modifications :
- FastAPI (Chatbot REST API) - **Port 8000**
- MCP Context Server (PostgreSQL) - **Port 8001**
- MCP Memory Server (MongoDB) - **Port 8002**
- MCP Decision Server (BigQuery) - **Port 8003**

### 4. Workflow Idéal de l'Agent
1. Identifier la requête de l'utilisateur.
2. **Lire** le(s) fichier(s) de `references/` pertinents au scope.
3. **Générer** le code en certifiant le respect strict du pattern (Async + Pydantic v2 + Gestion d'erreur locale).
4. **Vérifier** et **Proposer** la complétion des fichiers adjacents manquants (ex: ajout du type Pydantic lié, écriture du test, etc.).
