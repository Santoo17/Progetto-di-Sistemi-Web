# Architettura

## Panoramica

Il sistema è diviso in due parti che comunicano via HTTP/JSON:

- **Backend** (Rails API + PostgreSQL): espone le risorse REST, gestisce autenticazione, carrello e ordini.
- **Frontend** (Angular): SPA che mostra catalogo, carrello e ordini e chiama le API del backend.

```mermaid
flowchart LR
    B[Browser] --> F[Frontend Angular]
    F -- "HTTP/JSON + token" --> A[Rails API]
    A --> D[(PostgreSQL)]
```

## Modelli del dominio

```mermaid
erDiagram
    USER ||--o| CART : possiede
    USER ||--o{ ORDER : effettua
    CART ||--o{ CART_ITEM : contiene
    PRODUCT ||--o{ CART_ITEM : "è in"
    ORDER ||--o{ ORDER_ITEM : contiene
    PRODUCT ||--o{ ORDER_ITEM : "è in"
```

| Modello | Descrizione | Campi principali |
|---|---|---|
| **User** | Utente registrato. Password cifrata con `bcrypt` (`has_secure_password`). | `name`, `email` (univoca), `password_digest`, `role` (`user` / `admin`) |
| **Product** | Articolo del catalogo, con immagine allegata tramite Active Storage. | `title`, `description`, `price`, `tags` (array), `image` |
| **Cart** | Carrello persistente, uno solo per utente. | `user_id` (univoco) |
| **CartItem** | Riga del carrello, un prodotto compare una sola volta per carrello. | `cart_id`, `product_id`, `quantity`, `unit_price` |
| **Order** | Ordine creato al checkout a partire dal carrello. | `user_id`, `shipping_address`, `city`, `postal_code`, `total`, `status` |
| **OrderItem** | Riga dell'ordine: copia di prodotto, quantità e prezzo al momento dell'acquisto, così lo storico non cambia se il prezzo del prodotto viene modificato. | `order_id`, `product_id`, `quantity`, `unit_price` |

Lo `status` di un ordine è un enum con valori: `pending`, `paid`, `shipped`, `completed`, `cancelled`.
Un prodotto presente in almeno un ordine non può essere eliminato (`restrict_with_error`); eliminando un utente vengono eliminati carrello e ordini.

## Endpoint principali

| Risorsa | Endpoint |
|---|---|
| Autenticazione | `POST /auth/register`, `POST /auth/login`, `POST /auth/logout`, `GET /auth/me` |
| Prodotti | `GET /products`, `GET /products/:id`, `POST /products`, `PATCH /products/:id`, `DELETE /products/:id` |
| Carrello | `GET /cart`, `POST /cart/items`, `PATCH /cart/items/:id`, `DELETE /cart/items/:id` |
| Ordini | `POST /orders`, `GET /orders`, `GET /orders/:id`, `PATCH /orders/:id/status` |



## Flusso login → carrello → checkout → ordine

```mermaid
sequenceDiagram
    participant U as Utente
    participant F as Angular
    participant A as Rails API
    U->>F: email + password
    F->>A: POST /auth/login
    A-->>F: token
    Note over F: il token viene salvato e aggiunto<br/>a ogni richiesta dall'interceptor
    U->>F: aggiunge un prodotto
    F->>A: POST /cart/items
    A-->>F: carrello aggiornato
    U->>F: indirizzo di spedizione e conferma
    F->>A: POST /orders
    A->>A: crea Order + OrderItem, svuota il carrello
    A-->>F: ordine creato
    F-->>U: elenco ordini
```

1. **Login.** Il frontend invia le credenziali a `/auth/login`; il backend le verifica e restituisce un token. L'`AuthService` lo conserva e un interceptor lo aggiunge a ogni richiesta. Le rotte che richiedono autenticazione sono protette da guard.
2. **Carrello.** Aggiunte, modifiche di quantità e rimozioni sono salvate sul backend (carrello persistente) non solo nel browser.
3. **Checkout.** L'utente inserisce indirizzo, città e CAP. Il backend legge il carrello dell'utente autenticato e crea l'`Order` con i relativi `OrderItem`, poi svuota il carrello.
4. **Ordine.** L'utente vede i propri ordini in `/orders`, lo stato di un ordine viene aggiornato dall'admin con `PATCH /orders/:id/status`.

## Funzionalità avanzate implementate

- **Area Admin per prodotti** 
○ Sezione protetta per creare, modificare, cancellare prodotti.
○ Protezione con ruolo admin lato backend e guard lato Angular.
- **Storico ordini avanzato**
○ Pagina “I miei ordini” con filtri per data/stato/totale.
○ Dettaglio ordine con tutte le informazioni (prodotti, quantità, prezzi, indirizzo, data).