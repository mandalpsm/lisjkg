# Knowledge Graph Stack

Full-stack **Geospatial Semantic Knowledge Graph (GSKG)** explorer for LIS research, with in-app **Graph Workspace** for:

| Tool | Role |
|------|------|
| **Neo4j Desktop** | Property graph (Cypher) via Neo4j Browser + HTTP Query API |
| **GraphDB Desktop** | RDF / SPARQL knowledge graph via Workbench |
| **InfraNodus** | Text-network exploration (cloud app) |

The browser UI is a single offline-capable HTML application. A small **Node.js proxy** serves it and forwards Neo4j / GraphDB calls so local Desktop databases work without CORS failures.

```
knowledge-graph-stack/
├── README.md                 ← this file
├── package.json
├── .env.example
├── public/
│   └── index.html            ← explorer + Graph Workspace (large)
└── server/
    ├── index.js              ← Express static + API
    ├── healthcheck.js
    └── routes/
        ├── neo4j.js          ← POST /api/neo4j/query
        └── graphdb.js        ← POST /api/graphdb/query|statements
```

---

## Requirements

- **Node.js 18+**
- **Neo4j Desktop** (optional) with a started DBMS (HTTP often on port **7474**)
- **GraphDB Desktop / GraphDB Free** (optional), Workbench on **7200**, repository e.g. **`library`**
- Modern browser (Chrome / Edge / Firefox)

InfraNodus needs network access to `https://infranodus.com` (account may be required).

---

## Quick start

```bash
cd knowledge-graph-stack
cp .env.example .env
# edit .env — set NEO4J_PASSWORD and any GraphDB credentials

npm install
npm start
```

Open:

**http://127.0.0.1:8000/**

You should see the Academic Research Explorer. Use **⬡ Graph Workspace** in the toolbar.

### Health check

```bash
curl -s http://127.0.0.1:8000/api/health
npm run check
```

---

## Graph Workspace (inside the app)

| Tab | Embeds | Side tools |
|-----|--------|------------|
| **GraphDB Desktop** | `http://localhost:7200` Workbench | SPARQL, visualize, push Turtle from search |
| **Neo4j Desktop** | `http://localhost:7474/browser/` | Cypher, visualize, download Cypher import |
| **InfraNodus** | `https://infranodus.com/app` | Fill text from search results, copy, pop-out |

**Detect local** probes GraphDB (`/rest/repositories`) and Neo4j HTTP.  
**Pop-out ↗** opens the tool in a normal tab if the iframe is blocked (`X-Frame-Options` / cookies).

> **Important:** Neo4j *Desktop* and GraphDB *Desktop* are native apps. This stack embeds their **web UIs** (Browser / Workbench) and APIs. The native shells themselves cannot run inside HTML.

---

## Connection modes

### 1. Backend proxy (recommended when using `npm start`)

In **Graph Workspace → Settings** (or Graph Store modal):

- Mode: **Backend proxy → databases**
- Neo4j proxy: `/api/neo4j/query`
- GraphDB proxy: `/api/graphdb/query`

Credentials stay on the server (`.env`) or can be sent per request from the Settings form.

### 2. Direct browser → Desktop

Works only if the database allows CORS from your origin. Prefer proxy mode for local Desktop setups.

---

## API reference

| Method | Path | Purpose |
|--------|------|---------|
| `GET` | `/api/health` | Service + configured bases |
| `GET` | `/api/neo4j/ping` | Cypher `RETURN 1` |
| `POST` | `/api/neo4j/query` | Body: `{ "query": "MATCH ..." }` |
| `GET` | `/api/graphdb/ping` | Count triples |
| `GET` | `/api/graphdb/repositories` | List GraphDB repos |
| `POST` | `/api/graphdb/query` | Body: `{ "query": "SELECT ..." }` |
| `POST` | `/api/graphdb/statements` | Body: `{ "turtle": "@prefix ..." }` |

Example Cypher via proxy:

```bash
curl -s http://127.0.0.1:8000/api/neo4j/query \
  -H 'Content-Type: application/json' \
  -d '{"query":"RETURN 1 AS ok"}'
```

Example SPARQL:

```bash
curl -s http://127.0.0.1:8000/api/graphdb/query \
  -H 'Content-Type: application/json' \
  -d '{"query":"SELECT * WHERE { ?s ?p ?o } LIMIT 5"}'
```

---

## Typical workflows

### Build a GraphDB knowledge graph from search results

1. Start GraphDB Desktop; create repository **`library`**.
2. `npm start` → open the app → run a **search**.
3. **Graph Workspace → GraphDB Desktop → Detect local**.
4. **Push search → DB** (or Settings → Build Graph Data → Push / download `.ttl`).
5. Explore in the Workbench frame or **Side tools → SPARQL → Visualize graph**.

### Use Neo4j Desktop

1. Neo4j Desktop → start a DBMS → set password in `.env` as `NEO4J_PASSWORD`.
2. Graph Workspace → **Neo4j Desktop** tab → Detect.
3. **Push search → DB** downloads a `.cypher` import script; run it in Neo4j Browser.
4. Or use **Side tools** to run Cypher live and visualize.

### InfraNodus

1. Open **InfraNodus** tab (or Pop-out if login fails in the iframe).
2. **Side tools → Fill from search results → Copy text** → paste into InfraNodus.

---

## Environment variables

See `.env.example`:

| Variable | Default | Meaning |
|----------|---------|---------|
| `PORT` | `8000` | HTTP port |
| `HOST` | `127.0.0.1` | Bind address |
| `NEO4J_BASE` | `http://localhost:7474` | Neo4j HTTP |
| `NEO4J_DATABASE` | `neo4j` | DB name |
| `NEO4J_USER` / `NEO4J_PASSWORD` | `neo4j` / _(empty)_ | Basic auth |
| `GRAPHDB_BASE` | `http://localhost:7200` | GraphDB |
| `GRAPHDB_REPOSITORY` | `library` | Repo id |
| `GRAPHDB_USER` / `GRAPHDB_PASSWORD` | _(empty)_ | Optional auth |

Never commit a real `.env` file.

---

## Security notes

- Bind to `127.0.0.1` for local Desktop use.
- Do not expose this proxy to the public internet with database passwords in `.env` unless you add real authentication and HTTPS.
- Production deployments should put Neo4j/GraphDB behind a private network and authenticated API gateway.

---

## Troubleshooting

| Symptom | What to try |
|---------|-------------|
| Blank GraphDB / Neo4j iframe | Start Desktop apps; open Workbench/Browser once in a normal tab; use **Pop-out ↗** |
| `CORS` / failed Test in UI | Use **Backend proxy** mode and `npm start` |
| Neo4j `401` | Set `NEO4J_PASSWORD` in `.env` to the Desktop DBMS password |
| GraphDB push fails | Create repo `library`; check `/api/graphdb/ping`; or download `.ttl` and import in Workbench |
| InfraNodus login loop in iframe | **Pop-out ↗** — cloud apps often block third-party cookies in iframes |
| Port in use | Change `PORT` in `.env` |

---

## Development

```bash
npm run dev    # Node --watch restart on server changes
```

Frontend is a single static `public/index.html` (large, dataset inlined). Server changes do not require rebuilding the HTML.

Optional: point `public/index.html` at an updated explorer build by replacing that file.

---

## License / data

This stack wires open tooling (Neo4j, GraphDB, InfraNodus) to a research explorer UI. Respect each vendor’s license and your institution’s rules for bibliographic data.
