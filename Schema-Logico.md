# Libreria Online – Schema logico e schema fisico del database

> Versione 1.0 – deriva da `schema-concettuale.md` e da `analisi-requisiti.md` v1.2.
> DBMS: PostgreSQL. Nessun codice SQL: le scelte qui descritte diventeranno la prima migrazione Flyway.

File collegati:
- `schema-logico.png`: diagramma delle tabelle (notazione crow's foot);
- `schema-logico.mmd`: lo stesso diagramma in Mermaid, da incollare su mermaid.live.

<img alt="schema-logico (1)" src="https://github.com/user-attachments/assets/42476670-4e1b-4599-96c1-6de5aee55ea8" />


**Come leggere le frecce (crow's foot):** il simbolo sta all'estremità della tabella a cui si riferisce.
`||` = esattamente uno · `|o` = zero o uno · `o{` = zero o molti. Esempio: `users ||──o{ orders`
= un ordine ha esattamente un utente; un utente ha zero o molti ordini.

---

## 1. Ristrutturazione dello schema concettuale

### 1.1 Ridondanze

| Dato | Decisione | Motivo |
|---|---|---|
| `orders.total_amount` (somma delle righe) | **Si tiene** | È "congelato" al pagamento; storico ordini e statistiche non devono ricalcolarlo. |
| `rentals.user_id`, `rentals.book_id` (ricavabili da `order_items` → `orders`) | **Si tengono** | Le query più frequenti ("i miei noleggi", job di scadenza) evitano due join; soprattutto permettono di imporre nel DB il vincolo "un solo noleggio in corso per utente e libro" con un indice unico parziale (§5.4). |
| Valutazione media di un libro | **Non si salva** | Si calcola con una query aggregata; i volumi di un progetto didattico sono piccoli. |
| Penale | **Si salva solo l'importo finale** | Calcolata alla restituzione con il parametro di configurazione in vigore. |

### 1.2 Eliminazione della generalizzazione di LIBRO

**Scelta: accorpamento nel padre.** Un'unica tabella `books` con la colonna `format` e le colonne
specifiche dei formati rese opzionali (`page_count`, `duration_minutes`, `available_copies`, `file_path`).

Motivi: i formati differiscono per pochi attributi; il catalogo interroga tutti i formati insieme;
con JPA basta una sola entità `Book` con un enum `BookFormat`. La coerenza tra formato e colonne è
garantita da vincoli `CHECK` (§5.2).

### 1.3 Attributi composti

L'indirizzo diventa colonne separate (`street`, `city`, `zip_code`, `province`) in `users` e, con prefisso
`shipping_`, in `orders`. L'indirizzo dell'ordine è una **copia**: se l'utente cambia indirizzo nel profilo,
gli ordini passati non cambiano. In JPA si può mappare come `@Embeddable Address` riusato nelle due entità.

### 1.4 Identificatori e nomi

- Ogni tabella con entità propria ha una chiave surrogata `id BIGINT` generata dal DB (identity).
  Le chiavi naturali diventano vincoli `UNIQUE` (`isbn`, `username`, `email`, nomi di categorie e generi).
- Le tabelle ponte delle associazioni N–N hanno chiave composta dalle due FK.
- Nomi in inglese, `snake_case`, al plurale. La tabella utenti si chiama `users` perché `user` è una parola riservata in PostgreSQL.

---

## 2. Traduzione delle associazioni

| Associazione | Cardinalità | Traduzione |
|---|---|---|
| Collegamento | UTENTE (0,1) – AUTORE (0,1) | `authors.user_id` FK **UNIQUE**, nullable. Sta in `authors` perché le schede sono meno degli utenti (meno valori NULL). |
| Richiesta | UTENTE (0,N) – RICHIESTA (1,1) | `author_requests.user_id` FK NOT NULL. |
| Indicazione | RICHIESTA (0,1) – AUTORE (0,N) | `author_requests.claimed_author_id` FK nullable. |
| Scrittura | AUTORE (0,N) – LIBRO (1,N) | Tabella ponte `book_authors`. Il minimo 1 lato libro si controlla nel service. |
| Appartenenza | LIBRO (1,1) – CATEGORIA (0,N) | `books.category_id` FK NOT NULL. |
| Classificazione | LIBRO (1,N) – GENERE (0,N) | Tabella ponte `book_genres`. Minimo 1 nel service. |
| Inserimento | UTENTE (0,N) – VOCE_CARRELLO (1,1) | `cart_items.user_id` FK NOT NULL. |
| Oggetto carrello | VOCE_CARRELLO (1,1) – LIBRO (0,N) | `cart_items.book_id` FK NOT NULL. |
| Rinnovo richiesto | VOCE_CARRELLO (0,1) – NOLEGGIO (0,1) | `cart_items.renewal_of_rental_id` FK **UNIQUE**, nullable. |
| Effettua | UTENTE (0,N) – ORDINE (1,1) | `orders.user_id` FK NOT NULL. |
| Composizione | ORDINE (1,N) – VOCE_ORDINE (1,1) | `order_items.order_id` FK NOT NULL. Minimo 1 nel service. |
| Oggetto ordine | VOCE_ORDINE (1,1) – LIBRO (0,N) | `order_items.book_id` FK NOT NULL. |
| Generazione | VOCE_ORDINE (0,1) – NOLEGGIO (1,1) | `rentals.order_item_id` FK NOT NULL **UNIQUE**. |
| Rinnovo | NOLEGGIO (0,1) – NOLEGGIO (0,1) | `rentals.previous_rental_id` FK **UNIQUE**, nullable (autoriferimento). |
| Redazione | UTENTE (0,N) – RECENSIONE (1,1) | `reviews.user_id` FK NOT NULL. |
| Valutazione | RECENSIONE (1,1) – LIBRO (0,N) | `reviews.book_id` FK NOT NULL. |
| Conversazione | RECENSIONE (0,N) – MESSAGGIO (1,1) | `review_messages.review_id` FK NOT NULL. |
| Invio | UTENTE (0,N) – MESSAGGIO (1,1) | `review_messages.sender_id` FK NOT NULL. |

Regola generale applicata: **1–N** → FK nella tabella del lato "molti"; **1–1 opzionale** → FK con `UNIQUE`
nella tabella dove i NULL sono meno; **N–N** → tabella ponte.

---

## 3. Schema logico (notazione relazionale)

Legenda: <u>sottolineato</u> = chiave primaria · *corsivo* = chiave esterna · `?` = può essere NULL.

- **users**(<u>id</u>, username, email, password_hash, first_name, last_name, phone?, photo_path?, street?, city?, zip_code?, province?, role, status, created_at)
- **authors**(<u>id</u>, first_name, last_name, biography?, photo_path?, *user_id*?)
- **author_requests**(<u>id</u>, *user_id*, *claimed_author_id*?, biography, status, rejection_reason?, created_at, decided_at?)
- **categories**(<u>id</u>, name)
- **genres**(<u>id</u>, name)
- **books**(<u>id</u>, isbn, title, description, format, language, publisher, publication_date, purchase_price, rental_price, cover_path?, status, rejection_reason?, created_at, *category_id*, page_count?, duration_minutes?, available_copies?, file_path?)
- **book_authors**(*<u>book_id</u>*, *<u>author_id</u>*)
- **book_genres**(*<u>book_id</u>*, *<u>genre_id</u>*)
- **cart_items**(<u>id</u>, *user_id*, *book_id*, type, quantity, *renewal_of_rental_id*?, created_at)
- **orders**(<u>id</u>, *user_id*, created_at, total_amount, card_last4, delivery_method?, shipping_street?, shipping_city?, shipping_zip_code?, shipping_province?, status, shipped_at?, delivered_at?, picked_up_at?)
- **order_items**(<u>id</u>, *order_id*, *book_id*, type, quantity, unit_price)
- **rentals**(<u>id</u>, *order_item_id*, *user_id*, *book_id*, *previous_rental_id*?, status, picked_up_at?, start_at?, due_at?, returned_at?, penalty_amount?, penalty_paid_at?)
- **reviews**(<u>id</u>, *user_id*, *book_id*, rating, text, created_at, updated_at?)
- **review_messages**(<u>id</u>, *review_id*, *sender_id*, text, created_at)

Chiavi esterne:
- authors.user_id → users · author_requests.user_id → users · author_requests.claimed_author_id → authors
- books.category_id → categories · book_authors.book_id → books · book_authors.author_id → authors
- book_genres.book_id → books · book_genres.genre_id → genres
- cart_items.user_id → users · cart_items.book_id → books · cart_items.renewal_of_rental_id → rentals
- orders.user_id → users · order_items.order_id → orders · order_items.book_id → books
- rentals.order_item_id → order_items · rentals.user_id → users · rentals.book_id → books · rentals.previous_rental_id → rentals
- reviews.user_id → users · reviews.book_id → books
- review_messages.review_id → reviews · review_messages.sender_id → users

---

## 4. Schema fisico – tabelle e tipi

Scelte di tipo valide per tutte le tabelle:

| Dato | Tipo PostgreSQL | Motivo |
|---|---|---|
| Identificatori | `BIGINT` identity | Generati dal DB; in JPA `GenerationType.IDENTITY`. |
| Importi | `NUMERIC(10,2)` | Mai `FLOAT`/`DOUBLE` per i soldi; in Java `BigDecimal`. |
| Istanti (creazione, scadenze, ritiri) | `TIMESTAMPTZ` | Con fuso orario; in Java `Instant` o `OffsetDateTime`. |
| Date di calendario | `DATE` | Solo `publication_date`; in Java `LocalDate`. |
| Enum (ruoli, stati, tipi) | `VARCHAR(20)` + `CHECK` | Si mappa con `@Enumerated(EnumType.STRING)`, senza i problemi dei tipi `ENUM` nativi con Hibernate. |
| Testi lunghi | `TEXT` | Descrizioni, biografie, recensioni, messaggi. |
| File | `VARCHAR(255)` | Solo il percorso relativo nella cartella `uploads`; il file sta sul disco. |
| Password | `VARCHAR(100)` | Hash BCrypt (60 caratteri), mai la password in chiaro. |

I campi di contatto di `users` (telefono, indirizzo) sono nullable nel DB: sono obbligatori nella
registrazione (validazione nel backend), ma gli admin creati dal seed possono non averli e
l'anonimizzazione li svuota.

#### `users`

| Colonna | Tipo | Null | Vincoli |
|---|---|---|---|
| `id` | BIGINT | no | PK |
| `username` | VARCHAR(50) | no | UNIQUE |
| `email` | VARCHAR(255) | no | UNIQUE |
| `password_hash` | VARCHAR(100) | no |  |
| `first_name` | VARCHAR(100) | no |  |
| `last_name` | VARCHAR(100) | no |  |
| `phone` | VARCHAR(20) | sì |  |
| `photo_path` | VARCHAR(255) | sì |  |
| `street` | VARCHAR(255) | sì |  |
| `city` | VARCHAR(100) | sì |  |
| `zip_code` | VARCHAR(5) | sì |  |
| `province` | CHAR(2) | sì |  |
| `role` | VARCHAR(20) | no |  |
| `status` | VARCHAR(20) | no |  |
| `created_at` | TIMESTAMPTZ | no |  |

#### `authors`

| Colonna | Tipo | Null | Vincoli |
|---|---|---|---|
| `id` | BIGINT | no | PK |
| `first_name` | VARCHAR(100) | no |  |
| `last_name` | VARCHAR(100) | no |  |
| `biography` | TEXT | sì |  |
| `photo_path` | VARCHAR(255) | sì |  |
| `user_id` | BIGINT | sì | FK → `users`, UNIQUE |

#### `author_requests`

| Colonna | Tipo | Null | Vincoli |
|---|---|---|---|
| `id` | BIGINT | no | PK |
| `user_id` | BIGINT | no | FK → `users` |
| `claimed_author_id` | BIGINT | sì | FK → `authors` |
| `biography` | TEXT | no |  |
| `status` | VARCHAR(20) | no |  |
| `rejection_reason` | TEXT | sì |  |
| `created_at` | TIMESTAMPTZ | no |  |
| `decided_at` | TIMESTAMPTZ | sì |  |

#### `categories`

| Colonna | Tipo | Null | Vincoli |
|---|---|---|---|
| `id` | BIGINT | no | PK |
| `name` | VARCHAR(100) | no | UNIQUE |

#### `genres`

| Colonna | Tipo | Null | Vincoli |
|---|---|---|---|
| `id` | BIGINT | no | PK |
| `name` | VARCHAR(100) | no | UNIQUE |

#### `books`

| Colonna | Tipo | Null | Vincoli |
|---|---|---|---|
| `id` | BIGINT | no | PK |
| `isbn` | VARCHAR(13) | no | UNIQUE |
| `title` | VARCHAR(255) | no |  |
| `description` | TEXT | no |  |
| `format` | VARCHAR(20) | no |  |
| `language` | VARCHAR(50) | no |  |
| `publisher` | VARCHAR(150) | no |  |
| `publication_date` | DATE | no |  |
| `purchase_price` | NUMERIC(10,2) | no |  |
| `rental_price` | NUMERIC(10,2) | no |  |
| `cover_path` | VARCHAR(255) | sì |  |
| `status` | VARCHAR(20) | no |  |
| `rejection_reason` | TEXT | sì |  |
| `created_at` | TIMESTAMPTZ | no |  |
| `category_id` | BIGINT | no | FK → `categories` |
| `page_count` | INTEGER | sì |  |
| `duration_minutes` | INTEGER | sì |  |
| `available_copies` | INTEGER | sì |  |
| `file_path` | VARCHAR(255) | sì |  |

#### `book_authors`

| Colonna | Tipo | Null | Vincoli |
|---|---|---|---|
| `book_id` | BIGINT | no | PK, FK → `books` |
| `author_id` | BIGINT | no | PK, FK → `authors` |

#### `book_genres`

| Colonna | Tipo | Null | Vincoli |
|---|---|---|---|
| `book_id` | BIGINT | no | PK, FK → `books` |
| `genre_id` | BIGINT | no | PK, FK → `genres` |

#### `cart_items`

| Colonna | Tipo | Null | Vincoli |
|---|---|---|---|
| `id` | BIGINT | no | PK |
| `user_id` | BIGINT | no | FK → `users` |
| `book_id` | BIGINT | no | FK → `books` |
| `type` | VARCHAR(20) | no |  |
| `quantity` | INTEGER | no |  |
| `renewal_of_rental_id` | BIGINT | sì | FK → `rentals`, UNIQUE |
| `created_at` | TIMESTAMPTZ | no |  |

#### `orders`

| Colonna | Tipo | Null | Vincoli |
|---|---|---|---|
| `id` | BIGINT | no | PK |
| `user_id` | BIGINT | no | FK → `users` |
| `created_at` | TIMESTAMPTZ | no |  |
| `total_amount` | NUMERIC(10,2) | no |  |
| `card_last4` | CHAR(4) | no |  |
| `delivery_method` | VARCHAR(20) | sì |  |
| `shipping_street` | VARCHAR(255) | sì |  |
| `shipping_city` | VARCHAR(100) | sì |  |
| `shipping_zip_code` | VARCHAR(5) | sì |  |
| `shipping_province` | CHAR(2) | sì |  |
| `status` | VARCHAR(20) | no |  |
| `shipped_at` | TIMESTAMPTZ | sì |  |
| `delivered_at` | TIMESTAMPTZ | sì |  |
| `picked_up_at` | TIMESTAMPTZ | sì |  |

#### `order_items`

| Colonna | Tipo | Null | Vincoli |
|---|---|---|---|
| `id` | BIGINT | no | PK |
| `order_id` | BIGINT | no | FK → `orders` |
| `book_id` | BIGINT | no | FK → `books` |
| `type` | VARCHAR(20) | no |  |
| `quantity` | INTEGER | no |  |
| `unit_price` | NUMERIC(10,2) | no |  |

#### `rentals`

| Colonna | Tipo | Null | Vincoli |
|---|---|---|---|
| `id` | BIGINT | no | PK |
| `order_item_id` | BIGINT | no | FK → `order_items`, UNIQUE |
| `user_id` | BIGINT | no | FK → `users` |
| `book_id` | BIGINT | no | FK → `books` |
| `previous_rental_id` | BIGINT | sì | FK → `rentals`, UNIQUE |
| `status` | VARCHAR(20) | no |  |
| `picked_up_at` | TIMESTAMPTZ | sì |  |
| `start_at` | TIMESTAMPTZ | sì |  |
| `due_at` | TIMESTAMPTZ | sì |  |
| `returned_at` | TIMESTAMPTZ | sì |  |
| `penalty_amount` | NUMERIC(10,2) | sì |  |
| `penalty_paid_at` | TIMESTAMPTZ | sì |  |

#### `reviews`

| Colonna | Tipo | Null | Vincoli |
|---|---|---|---|
| `id` | BIGINT | no | PK |
| `user_id` | BIGINT | no | FK → `users` |
| `book_id` | BIGINT | no | FK → `books` |
| `rating` | SMALLINT | no |  |
| `text` | TEXT | no |  |
| `created_at` | TIMESTAMPTZ | no |  |
| `updated_at` | TIMESTAMPTZ | sì |  |

#### `review_messages`

| Colonna | Tipo | Null | Vincoli |
|---|---|---|---|
| `id` | BIGINT | no | PK |
| `review_id` | BIGINT | no | FK → `reviews` |
| `sender_id` | BIGINT | no | FK → `users` |
| `text` | TEXT | no |  |
| `created_at` | TIMESTAMPTZ | no |  |

---

## 5. Schema fisico – vincoli

### 5.1 Valori ammessi (CHECK sugli enum)

| Colonna | Valori |
|---|---|
| `users.role` | USER, AUTHOR, ADMIN |
| `users.status` | ACTIVE, DISABLED, DELETED |
| `author_requests.status` | PENDING, APPROVED, REJECTED |
| `books.format` | PHYSICAL, EBOOK, AUDIOBOOK |
| `books.status` | DRAFT, PENDING, APPROVED, REJECTED, WITHDRAWN |
| `cart_items.type`, `order_items.type` | PURCHASE, RENTAL |
| `orders.delivery_method` | SHIPPING, STORE_PICKUP |
| `orders.status` | PAID, SHIPPED, DELIVERED, PICKED_UP, COMPLETED, CANCELLED |
| `rentals.status` | RESERVED, SCHEDULED, ACTIVE, OVERDUE, RETURNED, EXPIRED, CANCELLED, TERMINATED |

### 5.2 Altri CHECK

| Tabella | Vincolo |
|---|---|
| `books` | `format = PHYSICAL` ⇒ `page_count` e `available_copies` presenti, `duration_minutes` e `file_path` NULL |
| `books` | `format = EBOOK` ⇒ `page_count` presente, `duration_minutes` e `available_copies` NULL |
| `books` | `format = AUDIOBOOK` ⇒ `duration_minutes` presente, `page_count` e `available_copies` NULL |
| `books` | `available_copies ≥ 0`, `page_count > 0`, `duration_minutes > 0`, prezzi ≥ 0 |
| `books`, `author_requests` | `rejection_reason` presente ⇔ `status = REJECTED` |
| `cart_items`, `order_items` | `quantity > 0`; `type = RENTAL` ⇒ `quantity = 1` |
| `cart_items` | `renewal_of_rental_id` presente ⇒ `type = RENTAL` |
| `order_items` | `unit_price ≥ 0` |
| `orders` | `total_amount ≥ 0`; `card_last4` di 4 cifre |
| `orders` | `delivery_method = SHIPPING` ⇔ tutti i campi `shipping_*` presenti |
| `rentals` | `due_at ≥ start_at`; `penalty_amount ≥ 0` |
| `reviews` | `rating` tra 1 e 5 |

Il `file_path` di ebook e audiolibri può essere NULL finché il libro è in bozza; il backend lo
richiede quando il libro viene inviato in approvazione.

### 5.3 Vincoli UNIQUE

| Tabella | Colonne |
|---|---|
| `users` | `username`; `email` |
| `authors` | `user_id` |
| `categories`, `genres` | `name` |
| `books` | `isbn` |
| `cart_items` | (`user_id`, `book_id`, `type`): una sola riga per libro e tipo, si aumenta la quantità; `renewal_of_rental_id` |
| `rentals` | `order_item_id`; `previous_rental_id` |
| `reviews` | (`user_id`, `book_id`): una recensione per utente per libro |

### 5.4 Indici unici parziali (regole di business imposte dal DB)

Si scrivono a mano nella migrazione Flyway: JPA non li genera.

| Indice | Regola |
|---|---|
| `author_requests(user_id)` dove `status = PENDING` | Una sola richiesta autore pendente per utente. |
| `rentals(user_id, book_id)` dove `status` ∈ {RESERVED, ACTIVE, OVERDUE} | Un solo noleggio in corso per utente e libro. |
| `rentals(user_id, book_id)` dove `status = SCHEDULED` | Un solo rinnovo in coda per utente e libro. |

### 5.5 Indici di prestazione

PostgreSQL non crea automaticamente gli indici sulle chiavi esterne. Quelli necessari (le FK già
coperte da una chiave primaria o da un UNIQUE che inizia con quella colonna sono escluse):

| Tabella | Indice | Usato da |
|---|---|---|
| `author_requests` | `user_id`, `claimed_author_id` | richieste di un utente, verifica scheda |
| `books` | `category_id`; (`status`, `format`) | filtri del catalogo |
| `book_authors` | `author_id` | libri di un autore |
| `book_genres` | `genre_id` | filtro per genere |
| `cart_items` | `book_id` | rimozione dai carrelli di un libro ritirato |
| `orders` | `user_id`; `status` | storico utente, ordini da spedire |
| `order_items` | `order_id`; `book_id` | dettaglio ordine, statistiche vendite |
| `rentals` | `book_id`; (`status`, `due_at`) | statistiche noleggi, job di scadenza |
| `reviews` | `book_id` | recensioni nel dettaglio libro |
| `review_messages` | (`review_id`, `created_at`); `sender_id` | conversazione in ordine cronologico |

Opzionale: per la ricerca per titolo con `ILIKE '%testo%'` serve l'estensione `pg_trgm` con un indice
GIN su `books.title`. Con pochi dati di prova non è necessario.

### 5.6 Comportamento in cancellazione (ON DELETE)

Le tabelle di storico (ordini, noleggi, recensioni) non si cancellano mai: per questo quasi tutte le FK
sono `RESTRICT`, così il DB stesso impedisce di eliminare un utente o un libro che ha storico (RB-USR-2, RB-BOOK-7).

| FK | Regola | Motivo |
|---|---|---|
| `book_authors.book_id`, `book_genres.book_id` | CASCADE | Eliminando un libro senza storico spariscono i suoi legami. |
| `book_authors.author_id`, `book_genres.genre_id`, `books.category_id` | RESTRICT | Non si elimina una scheda, un genere o una categoria in uso. |
| `authors.user_id` | SET NULL | Se l'account viene eliminato, la scheda resta senza account. |
| `author_requests.user_id` | CASCADE | Le richieste seguono l'account. |
| `author_requests.claimed_author_id` | SET NULL | La richiesta resta, senza scheda indicata. |
| `cart_items.user_id`, `cart_items.book_id`, `cart_items.renewal_of_rental_id` | CASCADE | Il carrello non è storico. |
| `review_messages.review_id` | CASCADE | L'admin elimina una recensione → spariscono i suoi messaggi. |
| tutte le altre (`orders`, `order_items`, `rentals`, `reviews.*`, `review_messages.sender_id`) | RESTRICT | Storico da conservare. |

**Anonimizzazione (RB-USR-2):** l'utente con storico non si cancella. Si imposta `status = DELETED`,
`username` ed `email` diventano valori univoci fittizi (es. `deleted_42`), nome e cognome generici,
telefono, indirizzo e foto a NULL, e la password viene resa inutilizzabile.

### 5.7 Concorrenza sulle copie

Per evitare di vendere più copie di quelle disponibili (RB-ORD-3) si consiglia un aggiornamento
condizionato: "diminuisci le copie di N **solo se** ne restano almeno N", poi si controlla che sia stata
aggiornata una riga; se nessuna, si annulla la transazione con un errore "copie insufficienti".
Il vincolo `available_copies ≥ 0` fa da rete di sicurezza.

---

## 6. Vincoli che restano al backend

Non si possono esprimere (o non conviene) nel DB e vanno nei service, con test:

| Vincolo concettuale | Dove |
|---|---|
| Un libro ha almeno un autore e un genere | servizio libri |
| Un ordine ha almeno una riga | checkout |
| Ruolo AUTHOR ⇔ account collegato a una scheda (V1) | approvazione richiesta autore |
| Recensione solo dopo acquisto/noleggio (V5) | servizio recensioni (`OwnershipService`) |
| Un autore non compra, noleggia o recensisce i propri libri (V6) | checkout, recensioni |
| Alternanza dei messaggi e primo messaggio dell'autore (V7) | servizio recensioni |
| `delivery_method` presente solo se ci sono acquisti fisici (V9) | checkout |
| Un ebook/audiolibro non si riacquista (V11) | checkout |
| Coerenza del rinnovo: stesso utente/libro, inizio = scadenza precedente (V13) | servizio noleggi |
| Stati ammessi per formato del noleggio (V15) | servizio noleggi |
| Nuove righe solo per libri APPROVED (V17) | carrello, checkout |

---

## 7. Prossimi passi

1. Il gruppo rivede questo schema (soprattutto nomi e tipi: cambiarli dopo costa di più).
2. Si scrive la migrazione Flyway iniziale (`V1__init.sql`) con tabelle, vincoli e indici, e una
   migrazione di seed (`V2__seed.sql`) con admin, categorie, generi, schede autore e libri di esempio.
3. Si scrivono le entità JPA, con `spring.jpa.hibernate.ddl-auto=validate`: Hibernate controlla che le
   entità corrispondano allo schema creato da Flyway, senza modificarlo.
