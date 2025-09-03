# BolleFlow Backend

Backend MVP per BolleFlow: gestione utenti, autenticazione, risultati, upload file, integrazione Gemini.  
Realizzato in TypeScript, Express, Prisma, PostgreSQL, Bull (job queue) e Multer (upload file).

---

## 🚀 Prerequisiti

- **Node.js** (consigliato v18+)
- **npm** o **yarn**
- **PostgreSQL** (database relazionale)
- **Redis** (solo se usi Bull per job queue)
- **Chiave API Gemini** (solo se usi l’integrazione Gemini)
- **Git** (consigliato per versionamento)
- **Editor di codice** (es. VSCode)

---

## 📦 Installazione

1. **Clona la repository**  
   ```bash
   git clone https://github.com/albererinofigo-droid/backend-bolleflow.git
   cd backend-bolleflow
   ```

2. **Installa le dipendenze**  
   ```bash
   npm install
   # oppure
   yarn install
   ```

3. **Configura il file `.env`**  
   Copia `.env.example` in `.env` e inserisci i valori corretti:
   ```
   DATABASE_URL=postgresql://user:password@localhost:5432/bolleflow
   JWT_SECRET=una-chiave-segreta
   GEMINI_API_KEY=la-tua-chiave-gemini
   REDIS_URL=redis://localhost:6379
   CORS_ORIGIN=http://localhost:3000
   ```

4. **Prepara il database**  
   - Crea un database vuoto in PostgreSQL (es. `bolleflow`)
   - Esegui le migrazioni Prisma:
     ```bash
     npx prisma migrate dev
     npx prisma generate
     ```

---

## 🎯 Avvio

- **Avvia il server backend**
  ```bash
  npm run dev
  # oppure
  yarn dev
  ```

- **Verifica che sia attivo**
  Vai su [http://localhost:3000/api/health](http://localhost:3000/api/health)

---

## 🔑 Funzionalità principali

- **Autenticazione JWT**: login/registrazione utenti, ruoli.
- **Gestione utenti**: visualizza dati utente.
- **CRUD risultati**: crea, visualizza, modifica, cancella risultati.
- **Upload file**: carica e scarica file (protezione via JWT).
- **Gemini API**: estrazione dati tramite chiamata a Gemini (richiede chiave API).
- **Job queue**: gestione task asincroni via Bull/Redis.
- **Health check**: endpoint di test server.

---

## 📚 Struttura file

```
src/
  app.ts
  server.ts
  routes/
  controllers/
  middleware/
  services/
  types/
  jobs/
prisma/
  schema.prisma
uploads/
.env.example
package.json
```

---

## 🛠️ Collegamento al frontend

- Configura nel frontend l’URL delle API:  
  `http://localhost:3000/api`
- Gestisci il JWT nel frontend per tutte le chiamate protette.
- Usa le route API per:
  - Autenticazione: `/api/auth/login`, `/api/auth/register`
  - Utente: `/api/users/me`
  - Risultati: `/api/results`, `/api/results/:id`
  - File: `/api/files`
  - Gemini: `/api/gemini/extract`

---

## 🤝 Suggerimenti

- Usa [Postman](https://www.postman.com/) o [Insomnia](https://insomnia.rest/) per testare le API senza frontend.
- Proteggi le chiavi `.env`: **non committarle mai su repository pubbliche**.
- Per ogni bug o miglioria, apri una issue su GitHub.

---

## 📄 Licenza

MIT

---

