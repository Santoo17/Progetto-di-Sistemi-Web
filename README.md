# SHOP — Progetto di Sistemi Web (UNIFE, A.A. 2025/2026)

Applicazione e-commerce composta da:

- **`backend/`** — API REST Ruby on Rails con database PostgreSQL;
- **`frontend/`** — Single Page Application in Angular che usa API del backend.

Per i dettagli su modelli, flusso di acquisto e funzionalità avanzate: [ARCHITETTURA.md](ARCHITETTURA.md).

## 1. Prerequisiti software

| Componente | Versione |
|---|---|---|
| Ruby | 3.4.9 |
| Rails | 8.1.4.1 |
| Bundler | ≥ 2.5 |
| PostgreSQL | >= 18, sviluppato con 18.3 |
| Node.js | ≥ 24  sviluppato con 24.19.0 |
| npm | ≥ 10 | sviluppato con 11.17.0 |
| Angular / Angular CLI | 21.2 |
| Docker | version 29.4.0 | 
| Docker compose| version v5.5.1 |


## 2. Configurazione del database

```bash
cd backend
bundle install
```

Il database PostgreSQL deve essere raggiungibile con le credenziali indicate in `config/database.yml`.

Creare lo schema ed eseguire le migrazioni:

```bash
bin/rails db:create
bin/rails db:migrate
```

### Seeding iniziale

```bash
bin/rails db:seed
```

Il seed popola il catalogo prodotti e crea gli utenti di prova:

| Ruolo | Email | Password |
|---|---|---|
| Admin | `admin@shoprails.it` | password123 |
| Cliente | `cliente@example.com` | password123 |

| Prodotto | Prezzo | tags |
|---|---|---|
| Taglia erba elettrico | 39.00 | "Casa", "Giardino" |
| Scarpa da trekking | 89.00 | "Abbigliamento", "Sport" |



## 3. Avvio manuale del backend

```bash
cd backend
bin/rails server
```

L'API ascolta su `http://localhost:3000` (modificabile con la variabile `PORT`).
CORS è abilitato per l'origine del frontend tramite `rack-cors`.

### Test

```bash
cd backend
bundle exec rspec
```

## 4. Avvio manuake del frontend

```bash
cd frontend
npm install
ng serve
```

L'applicazione è servita su `http://localhost:4200`. L'URL del backend è fornito ai servizi tramite il token di injection `API_URL`.

##5  Avvio con Dockercompose
Backend e frontend posso essere avviati simultaneamente tramite il file docker-compose.yaml

### Prerequisiti
- Porte `3000` e `4200` libere sul computer

### Configurazione

Dalla radice del repository, creare il file delle variabili d'ambiente a partire dall'esempio e compilare i valori:

```bash
cp .env.example .env
```

### Avvio

```bash
docker compose up --build -d
```

Vengono avviati tre servizi:

| Servizio | Descrizione | Indirizzo |
|---|---|---|
| `db` | PostgreSQL 16 | rete interna di Docker |
| `backend` | Rails API | http://localhost:3000 |
| `frontend` | Angular servito da nginx | http://localhost:4200 |


### Utilizzo

- Applicazione: http://localhost:4200


### Comandi utili

```bash
docker compose logs -f backend   # log in tempo reale
docker compose stop              # ferma i servizi, mantiene i dati
docker compose down              # rimuove i container, mantiene il database
docker compose down -v           # rimuove anche il volume: database azzerato
docker compose up --build -d     # ricostruisce le immagini dopo una modifica al codice
docker compose ps                # verificare lo stato dei servizi
```

## 6. Struttura del repository

```
.
├── backend/          # Rails API (modelli, controller, migrazioni, spec)
├── frontend/         # Angular (core, shared, features)
├── docker-compose.yaml
├── README.md
└── ARCHITETTURA.md
```