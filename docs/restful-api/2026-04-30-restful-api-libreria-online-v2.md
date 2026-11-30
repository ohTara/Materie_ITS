# RESTful API — libreriaOnlineV2 (Node.js + Express + SQLite)

**Cartella:** `RESTFul_API/libreriaOnlineV2/` · commit 02/04, 15/04/2026 (get/put clienti e libri).

---

## Architettura

```
server.js              → entry point, Express + body-parser, connessione SQLite, init DB
libriRouters.js        → router `/api/v2/libri` (CRUD completo)
database/
  script_libri.js      → query SQL (CREATE, SELECT*, INSERT, UPDATE, DELETE) + costanti
  libreria.db          → file SQLite (non versionato in produzione, qui presente per test)
package.json           → Express 5, body-parser, sqlite3, nodemon (ES modules: "type": "module")
```

**Separazione responsabilità**: server (avvio, middleware), router (endpoint HTTP), database (query SQL, schema).

---

## Endpoint API (`/api/v2/libri`)

| Metodo | Path | Descrizione | Request Body | Response |
|---|---|---|---|---|
| `GET` | `/` | Elenco tutti i libri | — | `Libro[]` |
| `GET` | `/:id` | Dettaglio libro per ID | — | `Libro` / 404 |
| `GET` | `/search?titolo=` | Filtro per titolo (LIKE case-insensitive) | — | `Libro[]` |
| `POST` | `/libri` | Crea nuovo libro | `{ titolo, autore, editore, genere?, numero_pagine? }` | `201 { id, ... }` |
| `PUT` | `/libri/:id` | Aggiorna libro completo | `{ titolo, autore, editore, genere?, numero_pagine? }` | `{ message }` / 404 |
| `DELETE` | `/libri/:id` | Elimina libro | — | `{ message }` / 404 |

> **Nota**: il router usa `libriRouter.get('/:id', ...)` per il dettaglio e `GET /` per elenco; il filtro per titolo andrebbe aggiunto come route separata (es. `/search`).

---

## Schema Database (`libri`)

```sql
CREATE TABLE IF NOT EXISTS libri (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    titolo TEXT NOT NULL,
    autore TEXT NOT NULL,
    editore TEXT NOT NULL,
    genere TEXT,
    numero_pagine INTEGER
);
```

Query parametrizzate (nessuna concatenazione stringhe → **SQL injection prevention**):
- `SELECT_BY_ID`: `WHERE id = ?`
- `SELECT_BY_TITOLO`: `WHERE LOWER(titolo) LIKE '%' || LOWER(?) || '%'`
- `INSERT_LIBRO`: 5 placeholder `?`
- `UPDATE_LIBRO`: 6 placeholder `?`
- `DELETE_LIBRO`: `WHERE id = ?`

---

## Avvio

```bash
cd RESTFul_API/libreriaOnlineV2
npm install
npm start          # nodemon server.js (riavvio auto su modifiche)
# Server su http://localhost:3000
```

Test rapido:
```bash
curl -X POST http://localhost:3000/api/v2/libri/libri \
  -H "Content-Type: application/json" \
  -d '{"titolo": "Il Signore degli Anelli", "autore": "J.R.R. Tolkien", "editore": "Bompiani", "genere": "Fantasy", "numero_pagine": 1200}'

curl http://localhost:3000/api/v2/libri/libri/1
curl http://localhost:3000/api/v2/libri/libri
```

---

## Differenze rispetto a `libreriaOnline` (V1)

| Aspetto | V1 (`libreriaOnline`) | V2 (`libreriaOnlineV2`) |
|---|---|---|
| Storage | File JSON (`model/catalogo.js`, `model/clientiFile.js`) | **SQLite** (`sqlite3`, `database/libreria.db`) |
| Router | Unico file, tutto in `server.js` | **Separato** `libriRouters.js` (modulare) |
| Schema | Solo `titolo`, `autore` | `titolo`, `autore`, `editore`, `genere`, `numero_pagine` |
| Init DB | Manuale / file-based | `script_libri.js` → `CREATE TABLE IF NOT EXISTS` all'avvio |
| Clienti | Sì (`/api/v1/clienti`) | **No** (solo libri in V2) |
| Moduli ES | No (CommonJS `require`) | **Sì** (`"type": "module"`, `import`/`export`) |

---

## Concetti chiave dimostrati

1. **RESTful resource-oriented URLs**: `/api/v2/libri` = collezione, `/:id` = risorsa singola.
2. **HTTP methods = azioni**: GET (read), POST (create), PUT (replace), DELETE (remove).
3. **Status codes**: 200 OK, 201 Created, 404 Not Found, 500 Internal Server Error.
4. **JSON request/response**: `body-parser.json()` + `res.json()`.
5. **Parametrizzazione SQL**: `db.run(query, [params])` → previene injection, gestisce escaping.
6. **Separazione livelli**: `server.js` (bootstrap) → `libriRouters.js` (routing) → `script_libri.js` (data access).
7. **ES Modules**: `import`/`export` invece di `require`/`module.exports` (Node 18+).
8. **Auto-init DB**: `db.exec(CREATE_LIBRI_TABLE)` all'avvio → idempotente, zero config manuale.

---

## Estensioni possibili (ToDo)

- [ ] Aggiungere route `GET /search?titolo=` per filtro (attualmente manca nel router).
- [ ] Aggiungere CRUD per `clienti` (come in V1).
- [ ] Aggiungere validazione input (es. `express-validator` o Zod).
- [ ] Aggiungere paginazione (`LIMIT`, `OFFSET`) su `GET /`.
- [ ] Aggiungere autenticazione (JWT) e autorizzazione per `PUT`/`DELETE`/`POST`.
- [ ] Migrare a TypeScript per type safety su request/response.
- [ ] Aggiungere test automatizzati (Jest + Supertest).
- [ ] Dockerizzare: `Dockerfile` + `docker-compose.yml` con volume per `libreria.db`.
- [ ] Deploy su Cloud Run / Azure Container Apps / Fly.io.

---

## Domande di richiamo

1. Perché usare query parametrizzate (`?`) invece di template string per le query SQL?
2. Qual è la differenza semantica tra `PUT` e `PATCH` in REST? Quale usa questo router?
3. Cosa succede se due richieste concorrenti fanno `INSERT` nello stesso momento su SQLite?
4. Perché separare il router in un file dedicato invece di tenere tutto in `server.js`?
5. In `libriRouters.js`, la route `GET /:id` è definita prima di `POST /libri`. Perché l'ordine importa in Express?

<details><summary>Risposte</summary>

1. **Sicurezza (SQL injection)**: i parametri vengono escapati dal driver. Con template string un input `'; DROP TABLE libri; --` cancellerebbe la tabella.
2. `PUT` = sostituzione completa della risorsa (il client invia **tutti** i campi). `PATCH` = modifica parziale (solo campi inviati). Qui si usa `PUT` con tutti i campi obbligatori.
3. SQLite usa **file locking**: il secondo `INSERT` attende che il primo finisca (serializzazione). In produzione con concorrenza alta si usa PostgreSQL/MySQL con connection pooling.
4. **Separazione responsabilità** (Single Responsibility Principle): router testabile in isolamento, `server.js` pulito, facile aggiungere versioning (`/api/v3/...`) senza toccare il bootstrap.
5. Express matcha le route **in ordine di definizione**. `GET /:id` cattura qualsiasi stringa dopo `/`, quindi `POST /libri` non verrebbe mai raggiunto se definita dopo. Soluzione: definire route statiche (`/libri`) prima di quelle parametriche (`/:id`), o usare `router.route('/libri').get(...).post(...)`.
</details>