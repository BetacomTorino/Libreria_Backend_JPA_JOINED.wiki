# Libreria Online – Analisi dei requisiti e analisi funzionale

> Versione 1.1 – decisioni D1–D22 incorporate (registro in §11). Schema concettuale in `schema-concettuale.md`.
> Stack: Spring Boot (monolite) · Angular · PostgreSQL · Spring Security + JWT.
> Contesto: **progetto didattico**, gira solo in **localhost**.

---

## 1. Scopo e ambito

Applicazione web di una **libreria vera** per la vendita e il noleggio di libri in tre formati
(fisico, ebook, audiolibro). Il catalogo contiene libri inseriti direttamente dall'amministratore
(anche di autori senza account, es. classici) e libri pubblicati da autori registrati, soggetti ad
approvazione. Gli utenti acquistano, noleggiano, leggono/ascoltano e recensiscono; l'amministratore
gestisce catalogo, magazzino, utenti, ordini, noleggi e moderazione.

**Fuori ambito:** pagamenti reali, email, OAuth e altri login esterni (l'architettura deve però
permettere di aggiungerli), sconti/coupon (forse in futuro: il modello non deve impedirli),
multilingua (solo italiano), anteprime, deploy, HTTPS.

---

## 2. Attori e ruoli

Ogni account ha **un solo ruolo**.

| Attore | Descrizione |
|---|---|
| **Visitatore** | Non autenticato. Consulta il catalogo, si registra, accede. |
| **Utente** (`USER`) | Acquista, noleggia, legge/ascolta, recensisce, gestisce il profilo; può chiedere di diventare autore. |
| **Autore** (`AUTHOR`) | Tutto ciò che fa l'utente (tranne comprare/noleggiare/recensire i propri libri) + crea e modifica i libri a cui è collegato (con approvazione), gestisce la propria scheda autore, partecipa alle conversazioni sulle recensioni dei propri libri. |
| **Amministratore** (`ADMIN`) | Inserisce e modifica libri e schede autore senza approvazione; approva libri e richieste autore; gestisce utenti, categorie/generi, magazzino, ordini, noleggi (ritiri, restituzioni, penali), moderazione, statistiche. |
| **Sistema** | Job pianificati: scadenza noleggi, attivazione rinnovi, annullamento prenotazioni non ritirate. |

---

## 3. Glossario

| Termine | Significato |
|---|---|
| Libro | Un titolo in **un** formato, con ISBN proprio. Lo stesso titolo in 3 formati = 3 libri. |
| Formato | `PHYSICAL`, `EBOOK`, `AUDIOBOOK`. |
| Scheda autore (`Author`) | Anagrafica di chi ha scritto libri (nome, cognome, biografia, foto). Esiste anche senza account (es. Manzoni). |
| Account autore | Account con ruolo `AUTHOR`, collegato a **una** scheda autore. |
| Autore collegato | Account autore la cui scheda è tra gli autori di un libro. |
| Categoria | Macro-classificazione (Scolastico, Narrativa, Saggistica…). Un libro ha **una** categoria. |
| Genere | Genere letterario (Horror, Giallo, Noir…). Un libro ha **uno o più** generi. |
| Magazzino | Unico, gestito dall'admin. Le copie fisiche sono condivise tra vendita e noleggio. |
| Ritiro in negozio | L'utente paga online e ritira il libro in libreria. Obbligatorio per i noleggi fisici, a scelta per gli acquisti fisici. |
| Rinnovo | Nuovo noleggio dello stesso libro che parte dalla scadenza del precedente. |
| Penale | Importo simulato per ogni giorno di ritardo nella restituzione di un noleggio fisico. |
| Libreria personale | Libri acquistati e noleggi in corso di un utente. |
| Ritiro dal catalogo | Il libro esce dal catalogo ma resta nel DB con tutto lo storico. |

---

## 4. Requisiti funzionali

Notazione **RF-<modulo>-<n>**. Priorità: **M** obbligatorio, **S** auspicabile.

### 4.1 Autenticazione e account (AUTH)

| ID | Requisito | Attore | Pr. |
|---|---|---|---|
| RF-AUTH-1 | Registrazione: username, email, password, nome, cognome, telefono, indirizzo (via, città, CAP, provincia), foto opzionale. Ruolo iniziale `USER`. | Visitatore | M |
| RF-AUTH-2 | Login con username o email + password → rilascio JWT. | Visitatore | M |
| RF-AUTH-3 | Logout. | Tutti | M |
| RF-AUTH-4 | Visualizzazione e modifica del profilo. | Utente/Autore/Admin | M |
| RF-AUTH-5 | Cambio password (richiede la password attuale). | Utente/Autore/Admin | M |
| RF-AUTH-6 | Un account disattivato non può fare login; un token già emesso smette di funzionare. | Sistema | M |
| RF-AUTH-7 | Richiesta di diventare autore, con biografia e, facoltativamente, l'indicazione di una scheda autore esistente ("sono io"). Una sola richiesta pendente per volta. | Utente | M |
| RF-AUTH-8 | Stato della propria richiesta autore e motivo dell'eventuale rifiuto. | Utente | M |

### 4.2 Gestione utenti (USR) – admin

| ID | Requisito | Pr. |
|---|---|---|
| RF-USR-1 | Elenco utenti con ricerca, filtro per ruolo/stato, paginazione. | M |
| RF-USR-2 | Disattivazione e riattivazione di un account. | M |
| RF-USR-3 | Eliminazione di un account (anonimizzazione se ha storico, RB-USR-2). | M |
| RF-USR-4 | Creazione di un account admin. | M |
| RF-USR-5 | Elenco richieste autore; approvazione o rifiuto con motivo. All'approvazione il ruolo diventa `AUTHOR` e l'account viene collegato alla scheda indicata (dopo verifica) oppure a una nuova scheda. | M |

### 4.3 Categorie e generi (CAT) – admin

| ID | Requisito | Pr. |
|---|---|---|
| RF-CAT-1 | CRUD categorie. | M |
| RF-CAT-2 | CRUD generi. | M |
| RF-CAT-3 | Non si elimina una categoria/genere usato da almeno un libro. | M |

### 4.4 Schede autore (APROF)

| ID | Requisito | Attore | Pr. |
|---|---|---|---|
| RF-APROF-1 | CRUD delle schede autore. | Admin | M |
| RF-APROF-2 | Non si elimina una scheda collegata a un libro o a un account. | Sistema | M |
| RF-APROF-3 | Modifica di biografia e foto della propria scheda (immediata). | Autore | S |
| RF-APROF-4 | Ricerca delle schede per nome (nei form dei libri e nella richiesta autore). | Utente/Autore/Admin | M |
| RF-APROF-5 | Pagina pubblica della scheda con i libri dell'autore. | Tutti | S |

### 4.5 Gestione libri (BOOK)

| ID | Requisito | Attore | Pr. |
|---|---|---|---|
| RF-BOOK-1 | Creazione libro: titolo, descrizione, ISBN, formato, lingua, editore (testo libero), data di pubblicazione, pagine (fisico/ebook) o durata (audiolibro), categoria, generi, autori (una o più schede), prezzo di acquisto, prezzo di noleggio, copertina opzionale. Per l'autore la propria scheda è inserita automaticamente. | Autore/Admin | M |
| RF-BOOK-2 | `PHYSICAL`: copie iniziali. `EBOOK`: un file PDF. `AUDIOBOOK`: un file MP3. Massimo 100 MB per file. | Autore/Admin | M |
| RF-BOOK-3 | Salvataggio in bozza e invio in approvazione. | Autore | S |
| RF-BOOK-4 | Elenco dei libri a cui l'autore è collegato, con stato e motivo dell'eventuale rifiuto. | Autore | M |
| RF-BOOK-5 | Modifica di un libro rifiutato e nuovo invio. | Autore | M |
| RF-BOOK-6 | Modifica di un libro approvato (anche se inserito dall'admin) da parte di un autore collegato → torna `PENDING` e sparisce dal catalogo fino alla nuova approvazione. | Autore | M |
| RF-BOOK-7 | Ritiro di un libro dal catalogo. | Autore/Admin | M |
| RF-BOOK-8 | Eliminazione di un libro in bozza/rifiutato senza storico. | Autore/Admin | S |
| RF-BOOK-9 | Il libro creato dall'admin nasce `APPROVED`; le modifiche dell'admin sono immediate e non cambiano lo stato. | Admin | M |
| RF-BOOK-10 | Aggiornamento delle copie in magazzino di qualsiasi libro fisico. | Admin | M |

### 4.6 Approvazione libri (APPR) – admin

| ID | Requisito | Pr. |
|---|---|---|
| RF-APPR-1 | Elenco libri `PENDING`. | M |
| RF-APPR-2 | Dettaglio del libro con i file caricati, per la verifica. | M |
| RF-APPR-3 | Approvazione o rifiuto con motivo obbligatorio. | M |

### 4.7 Catalogo e ricerca (CTLG)

| ID | Requisito | Pr. |
|---|---|---|
| RF-CTLG-1 | Elenco dei libri `APPROVED`, paginato. | M |
| RF-CTLG-2 | Ricerca per titolo, autore, ISBN. | M |
| RF-CTLG-3 | Filtri: formato, categoria, genere, lingua, fascia di prezzo, disponibilità. | M |
| RF-CTLG-4 | Ordinamento: prezzo, data di pubblicazione, titolo, valutazione media. | M |
| RF-CTLG-5 | Dettaglio libro: dati, autori, valutazione media, recensioni, disponibilità, "Aggiungi al carrello" (acquisto o noleggio). | M |
| RF-CTLG-6 | Un fisico senza copie è mostrato "Non disponibile" e non si può aggiungere al carrello. | M |

### 4.8 Carrello e ordini (ORD)

| ID | Requisito | Attore | Pr. |
|---|---|---|---|
| RF-ORD-1 | Carrello persistito lato server. Ogni riga ha un tipo: `PURCHASE` o `RENTAL`. Quantità modificabile solo per acquisti fisici. | Utente/Autore | M |
| RF-ORD-2 | Checkout unico: riepilogo; se ci sono acquisti fisici, scelta della modalità di consegna (spedizione o ritiro in negozio) e, per la spedizione, indirizzo precompilato dal profilo e modificabile; pagamento simulato con dati di carta fittizi. | Utente/Autore | M |
| RF-ORD-3 | Il numero di carta convenzionale (§5) produce un pagamento rifiutato: nessun ordine creato, carrello intatto. | Sistema | M |
| RF-ORD-4 | Pagamento riuscito: ordine con righe a prezzo congelato; scalo copie; acquisti digitali subito in libreria; righe `RENTAL` → creazione dei noleggi (§4.9); carrello svuotato. | Sistema | M |
| RF-ORD-5 | Storico ordini con dettaglio e stato. | Utente/Autore | M |
| RF-ORD-6 | Admin: elenco ordini, filtro per stato e modalità di consegna, aggiornamento dello stato di spedizione o registrazione del ritiro in negozio. | Admin | M |
| RF-ORD-7 | Annullamento ordine prima della spedizione (copie ripristinate, rimborso simulato). | Utente/Admin | S |

### 4.9 Noleggi (RENT)

| ID | Requisito | Attore | Pr. |
|---|---|---|---|
| RF-RENT-1 | Noleggio di qualsiasi formato tramite carrello; durata unica di sistema; prezzo di noleggio del libro. | Utente/Autore | M |
| RF-RENT-2 | **Digitale:** attivo subito dopo il pagamento fino alla scadenza. | Sistema | M |
| RF-RENT-3 | **Fisico:** dopo il pagamento il noleggio è prenotato e la copia è riservata. Non c'è spedizione: l'utente ritira in negozio. | Sistema | M |
| RF-RENT-4 | L'admin registra il ritiro in negozio: la durata parte da quel momento. | Admin | M |
| RF-RENT-5 | Una prenotazione non ritirata entro il termine (§5) viene annullata: copia liberata, rimborso simulato. | Sistema | M |
| RF-RENT-6 | L'admin registra la restituzione: copia di nuovo disponibile; se in ritardo il sistema calcola la penale (giorni di ritardo × penale giornaliera), che viene pagata in modo simulato e registrata sul noleggio. | Admin | M |
| RF-RENT-7 | Alla scadenza: digitale → accesso chiuso automaticamente; fisico non restituito → in ritardo. | Sistema | M |
| RF-RENT-8 | Rinnovo: negli ultimi N giorni di un noleggio attivo e non in ritardo, l'utente può rinnovare (passando dal carrello). Il nuovo noleggio parte dalla scadenza del precedente; per il fisico non serve un nuovo ritiro né una nuova copia. | Utente/Autore | M |
| RF-RENT-9 | Elenco dei propri noleggi (prenotati, attivi, rinnovati, passati) con scadenza ed eventuale penale. | Utente/Autore | M |
| RF-RENT-10 | Admin: elenco di tutti i noleggi con filtri (stato, formato, in ritardo, da ritirare), terminazione anticipata, modifica della scadenza. | Admin | M |

### 4.10 Libreria personale e fruizione (LIB)

| ID | Requisito | Pr. |
|---|---|---|
| RF-LIB-1 | "La mia libreria": libri acquistati e noleggi in corso. | M |
| RF-LIB-2 | Lettura dell'ebook nel browser, solo se acquistato o noleggio attivo. | M |
| RF-LIB-3 | Ascolto dell'audiolibro nel browser, solo se acquistato o noleggio attivo. | M |
| RF-LIB-4 | Download del file solo per i libri acquistati. | S |

### 4.11 Recensioni e conversazioni (REV)

| ID | Requisito | Attore | Pr. |
|---|---|---|---|
| RF-REV-1 | Recensione (voto 1–5 + testo) su un libro acquistato o noleggiato. | Utente/Autore | M |
| RF-REV-2 | Modifica ed eliminazione della propria recensione. | Utente/Autore | M |
| RF-REV-3 | Recensioni nel dettaglio libro, paginate, con valutazione media. | Tutti | M |
| RF-REV-4 | Sotto ogni recensione: conversazione illimitata e alternata tra il recensore e gli autori collegati al libro. La apre sempre un autore collegato. | Utente/Autore | M |
| RF-REV-5 | Sui libri senza autori collegati il pulsante "Rispondi" non compare. | Sistema | M |
| RF-REV-6 | Eliminazione di recensioni e messaggi inappropriati. | Admin | M |

### 4.12 Statistiche (STAT) – admin

Dashboard semplice con numeri e classifiche, senza grafici obbligatori.

| ID | Requisito | Pr. |
|---|---|---|
| RF-STAT-1 | Numero ordini e incasso totale (acquisti + noleggi + penali). | M |
| RF-STAT-2 | Top 5 libri più venduti e top 5 più noleggiati. | M |
| RF-STAT-3 | Contatori: utenti registrati, noleggi attivi, noleggi in ritardo, libri in attesa di approvazione, richieste autore pendenti, ordini da spedire. | M |

---

## 5. Parametri di configurazione

In `application.yml`, modificabili senza toccare il codice. Valori proposti:

| Parametro | Valore |
|---|---|
| Durata noleggio | 30 giorni |
| Finestra di rinnovo (N) | ultimi 5 giorni |
| Termine per il ritiro in negozio | 7 giorni dal pagamento |
| Penale giornaliera | 0,50 € |
| Dimensione massima file | 100 MB |
| Carta che produce il rifiuto | `4000 0000 0000 0002` (qualsiasi altra è accettata) |
| Durata del JWT | 2 ore |
| Cartella file caricati | `./uploads` (fuori dal repository, in `.gitignore`) |

---

## 6. Regole di business

| ID | Regola |
|---|---|
| RB-USR-1 | Un account ha esattamente un ruolo: `USER`, `AUTHOR` o `ADMIN`. |
| RB-USR-2 | Un account con ordini, noleggi o recensioni non si cancella fisicamente: si anonimizza. |
| RB-USR-3 | Username ed email sono unici. |
| RB-USR-4 | Gli admin si creano solo da un admin o con i dati iniziali (seed). |
| RB-AUT-1 | Un account `AUTHOR` è collegato a una sola scheda; una scheda a massimo un account. |
| RB-AUT-2 | Se un autore viene disattivato o degradato, i suoi libri restano in catalogo; si ritirano solo per decisione dell'admin. |
| RB-BOOK-1 | ISBN unico. |
| RB-BOOK-2 | Solo i libri `APPROVED` sono visibili e acquistabili/noleggiabili. |
| RB-BOOK-3 | Un libro ha almeno una scheda autore. Un autore non può togliere la propria scheda da un libro. |
| RB-BOOK-4 | Modificano un libro tutti gli autori collegati (anche se il libro l'ha creato l'admin) e l'admin. |
| RB-BOOK-5 | Le operazioni di un autore passano dall'approvazione; quelle dell'admin no. |
| RB-BOOK-6 | Prezzo di acquisto e di noleggio sono obbligatori; li imposta chi crea/modifica il libro (per i libri senza autori collegati, quindi, solo l'admin). |
| RB-BOOK-7 | Un libro con storico non si elimina, si ritira. Dopo il ritiro gli acquisti digitali restano accessibili e i noleggi in corso proseguono fino alla scadenza. |
| RB-ORD-1 | Non si acquista/noleggia un fisico con 0 copie disponibili. |
| RB-ORD-2 | Il prezzo è congelato nella riga d'ordine al momento del pagamento. |
| RB-ORD-3 | Lo scalo delle copie avviene in transazione con controllo di concorrenza (no overselling). |
| RB-ORD-4 | Un digitale già acquistato non si riacquista. |
| RB-ORD-5 | Un autore non può acquistare né noleggiare i libri a cui è collegato. |
| RB-ORD-6 | Gli acquisti fisici di un ordine hanno un'unica modalità di consegna (spedizione o ritiro in negozio); i noleggi fisici si ritirano sempre in negozio. |
| RB-RENT-1 | Per utente e libro: al massimo un noleggio in corso (prenotato, attivo o in ritardo) più un rinnovo in coda. |
| RB-RENT-2 | Si può noleggiare un libro già acquistato. |
| RB-RENT-3 | Un noleggio in ritardo non si rinnova. |
| RB-RENT-4 | Se un fisico viene restituito prima della fine del noleggio e c'è un rinnovo in coda, il rinnovo viene annullato **senza rimborso**. |
| RB-REV-1 | Recensisce solo chi ha acquistato o noleggiato (anche in passato) il libro. |
| RB-REV-2 | Una sola recensione per utente per libro. |
| RB-REV-3 | Nella conversazione scrivono solo il recensore e gli autori collegati; il recensore solo dopo un messaggio di un autore; i messaggi si alternano tra recensore e lato autori. |
| RB-FILE-1 | I file stanno in una cartella locale; nel DB solo il percorso. Nome generato dal server (UUID). |
| RB-FILE-2 | I file di ebook/audio non sono mai serviti come risorse statiche pubbliche: passano da un endpoint che verifica i diritti. Le copertine invece sono pubbliche. |

---

## 7. Stati

### 7.1 Libro – `BookStatus`
```
DRAFT ──invia──▶ PENDING ──approva──▶ APPROVED ──ritira──▶ WITHDRAWN
                   │  ▲                   │
             rifiuta│  │ripresenta        │modifica di un autore
                   ▼  │                   ▼
                 REJECTED              PENDING (fuori catalogo)

Creazione da admin ──▶ APPROVED   (le modifiche dell'admin non cambiano stato)
```

### 7.2 Richiesta autore – `AuthorRequestStatus`
`PENDING → APPROVED | REJECTED`

### 7.3 Ordine – `OrderStatus` (riguarda la consegna degli acquisti fisici)
```
acquisti fisici con spedizione:  PAID ──▶ SHIPPED ──▶ DELIVERED
acquisti fisici con ritiro:      PAID ──▶ PICKED_UP
senza acquisti fisici:           COMPLETED
annullamento:                    PAID ──▶ CANCELLED (prima di spedizione/ritiro)
```
Il pagamento rifiutato non crea l'ordine. I noleggi hanno il proprio stato.

### 7.4 Noleggio – `RentalStatus`
```
Digitale:  ACTIVE ──scadenza──▶ EXPIRED
Fisico:    RESERVED ──ritiro in negozio──▶ ACTIVE ──scadenza──▶ OVERDUE
              │                              │                    │
              │ non ritirato entro 7 gg      └────restituzione────┴──▶ RETURNED (+ penale se OVERDUE)
              ▼
           CANCELLED
Rinnovo:   SCHEDULED ──scadenza del precedente──▶ ACTIVE
Qualsiasi noleggio in corso ──admin──▶ TERMINATED
```

### 7.5 Account – `UserStatus`
`ACTIVE ⇄ DISABLED`, `→ DELETED` (anonimizzato).

---

## 8. Casi d'uso principali

| UC | Nome | Attore |
|---|---|---|
| UC-1 | Registrarsi / accedere | Visitatore |
| UC-2 | Richiedere il ruolo di autore | Utente |
| UC-3 | Approvare una richiesta autore | Admin |
| UC-4 | Pubblicare o modificare un libro | Autore |
| UC-5 | Inserire libri e schede autore | Admin |
| UC-6 | Approvare/rifiutare un libro | Admin |
| UC-7 | Cercare e consultare libri | Tutti |
| UC-8 | Acquistare e noleggiare (carrello → checkout) | Utente/Autore |
| UC-9 | Ritiro e restituzione di un noleggio fisico | Admin |
| UC-10 | Rinnovare un noleggio | Utente/Autore |
| UC-11 | Leggere / ascoltare | Utente/Autore |
| UC-12 | Recensire e conversare con l'autore | Utente/Autore |
| UC-13 | Spedire ordini o registrarne il ritiro in negozio | Admin |
| UC-14 | Moderare recensioni | Admin |
| UC-15 | Consultare statistiche | Admin |

### UC-8 – Acquistare e noleggiare
1. L'utente aggiunge al carrello righe `PURCHASE` e/o `RENTAL`.
2. Avvia il checkout. Il sistema verifica: libri `APPROVED`, copie sufficienti, digitali non già posseduti, nessun noleggio in corso dello stesso libro, l'utente non è autore collegato del libro.
3. Se ci sono acquisti fisici, l'utente sceglie spedizione (e conferma l'indirizzo) o ritiro in negozio.
4. Inserisce i dati di carta fittizi e conferma.
5. In un'unica transazione il sistema crea ordine e righe a prezzo congelato, scala le copie, crea i noleggi (digitali `ACTIVE`, fisici `RESERVED`), svuota il carrello.

**Alternative:** 2a copie insufficienti o libro ritirato → errore e carrello da aggiornare. 4a carta convenzionale di rifiuto → messaggio di errore, nulla viene salvato.

### UC-9 – Ritiro e restituzione (fisico)
1. L'utente si presenta in negozio; l'admin cerca il noleggio `RESERVED` e registra il ritiro → `ACTIVE`, scadenza = oggi + 30 giorni.
2. Alla restituzione l'admin registra il rientro → `RETURNED`, copia di nuovo disponibile.
3. Se il noleggio era `OVERDUE`, il sistema mostra la penale calcolata; l'admin registra il pagamento simulato.

### UC-10 – Rinnovare
1. Negli ultimi 5 giorni di un noleggio `ACTIVE`, in "La mia libreria" compare "Rinnova".
2. Il rinnovo entra nel carrello come riga `RENTAL` legata al noleggio precedente; dopo il checkout nasce un noleggio `SCHEDULED` che parte dalla scadenza del precedente.

---

## 9. Requisiti non funzionali

### Sicurezza
- **RNF-SEC-1** Password cifrate con BCrypt.
- **RNF-SEC-2** API stateless con JWT nell'header `Authorization: Bearer`. A ogni richiesta si controlla che l'account sia ancora attivo (così la disattivazione ha effetto subito).
- **RNF-SEC-3** Autenticazione isolata nel modulo di sicurezza (filtro JWT + `UserDetailsService`): aggiungere in futuro OAuth2 o altri metodi non deve cambiare il resto dell'applicazione.
- **RNF-SEC-4** Autorizzazione per ruolo (`@PreAuthorize`) **e** per proprietà (autore collegato al libro, proprietario dell'ordine, ecc.), sempre lato server.
- **RNF-SEC-5** Validazione di tutti gli input lato server (Bean Validation).
- **RNF-SEC-6** Upload: controllo di tipo ed estensione (PDF, MP3, JPG/PNG), dimensione massima, nessun path traversal.
- **RNF-SEC-7** CORS limitato a `http://localhost:4200`.
- **RNF-SEC-8** Errori in formato uniforme, senza stack trace né dati sensibili.
- **RNF-SEC-9** Segreto JWT e credenziali del DB fuori dal repository (variabili d'ambiente o `application-local.yml` in `.gitignore`).

### Architettura e dati
- **RNF-ARC-1** Monolite organizzato per funzionalità (`auth`, `user`, `author`, `book`, `catalog`, `cart`, `order`, `rental`, `review`, `stats`, `file`, `common`).
- **RNF-ARC-2** Le API espongono solo DTO, mai entità JPA.
- **RNF-ARC-3** Schema versionato con Flyway; dati iniziali (admin, categorie, generi, schede autore e libri di esempio) in una migrazione di seed.
- **RNF-ARC-4** Importi in `NUMERIC(10,2)` / `BigDecimal`; date in `timestamptz` / `Instant` o `LocalDate`.
- **RNF-ARC-5** Job pianificati con `@Scheduled` (es. ogni ora) per scadenze, rinnovi e prenotazioni non ritirate; inoltre il controllo di accesso ai file verifica sempre la scadenza, così l'accesso si chiude anche tra un'esecuzione e l'altra.
- **RNF-ARC-6** API documentate con Swagger UI (springdoc-openapi).
- **RNF-ARC-7** Angular: moduli/route lazy per area (pubblica, utente, autore, admin), guard per ruolo, interceptor che aggiunge il JWT.

### Fruizione dei file (soluzione semplice per localhost)
- **RNF-FILE-1** Angular scarica il file dall'endpoint protetto con `HttpClient` (che invia il JWT), crea un URL `blob:` e lo passa al visualizzatore PDF del browser (`<iframe>`/`<object>`) o all'`<audio>`. Con file fino a 100 MB in locale è sufficiente.

### Ambiente
- **RNF-ENV-1** PostgreSQL in locale o tramite `docker-compose.yml` nel repository (consigliato: tutti hanno la stessa versione).
- **RNF-ENV-2** Avvio: backend su `localhost:8080`, frontend su `localhost:4200`. Un README spiega come partire da zero.

### Qualità
- **RNF-QA-1** Test unitari sui service con le regole di business; test di integrazione sugli endpoint principali.
- **RNF-QA-2** Branch per funzionalità e pull request riviste da almeno un collega.

---

## 10. Modello concettuale

| Entità | Relazioni principali |
|---|---|
| User | ruolo, stato, dati profilo e indirizzo; 0–1 Author; 1–N Order, Rental, Review |
| AuthorRequest | N–1 User; 0–1 Author indicata ("sono io") |
| Author | 0–1 User; N–N Book |
| Book | N–1 Category; N–N Genre; N–N Author (`book_author`); stato, copie, prezzi, percorsi file |
| Category, Genre | gestite dall'admin |
| Cart / CartItem | Cart 1–1 User; CartItem N–1 Book, tipo `PURCHASE`/`RENTAL`, 0–1 Rental da rinnovare |
| Order / OrderItem | Order N–1 User, indirizzo di spedizione copiato, stato; OrderItem N–1 Book, tipo, prezzo congelato |
| Rental | N–1 User, N–1 Book, 1–1 OrderItem; stato, data ritiro, inizio, scadenza, data restituzione, penale; 0–1 Rental precedente (rinnovo) |
| Review | N–1 User, N–1 Book; voto, testo; vincolo unico (user, book) |
| ReviewMessage | N–1 Review, N–1 User (mittente), testo, data |

---

## 11. Registro delle decisioni

| # | Decisione |
|---|---|
| D0 | Libreria vera: libri inseriti sia dall'admin (senza approvazione) sia dagli autori (con approvazione); schede autore separate dagli account. |
| D1 | Libro approvato modificato da un autore → esce dal catalogo fino alla nuova approvazione. |
| D2 | Modificano il libro tutti gli autori collegati, anche sui libri creati dall'admin. |
| D3 | Recensione = voto 1–5 + testo, modificabile ed eliminabile dal recensore. |
| D4 | Conversazione illimitata e alternata tra recensore e autori collegati. |
| D5 | Rinnovo negli ultimi N giorni, parte dalla scadenza del precedente. |
| D6 | Noleggio fisico con ritiro in negozio, durata dal ritiro, penale simulata per il ritardo. |
| D7 | Carrello unico con righe `PURCHASE`/`RENTAL`, un solo checkout. |
| D8 | Durata di sistema configurabile; prezzo di noleggio impostato dall'autore, o dall'admin se il libro non ha autori collegati. |
| D9 | Magazzino unico dell'admin; l'autore indica le copie iniziali. |
| D10 | Un autore non compra, non noleggia e non recensisce i propri libri. |
| D11 | Solo JWT; architettura predisposta per aggiungere altri metodi. |
| D12 | Pagamento simulato con carta convenzionale di rifiuto. |
| D13 | Un file per libro: PDF o MP3, massimo 100 MB. |
| D14 | Profilo: nome, cognome, telefono, foto opzionale, un indirizzo; modificabile al checkout. |
| D15 | Libri di un autore disattivato/degradato restano in catalogo. |
| D16 | L'admin inserisce libri; admin creati solo da admin o seed. |
| D17 | Statistiche minime (§4.12). |
| D18 | Nessuna risposta sui libri senza autori collegati. |
| D19 | La richiesta autore può indicare una scheda esistente; l'admin verifica e collega. |
| D20 | Acquisti fisici: spedizione o ritiro in negozio, a scelta. |
| D21 | Parametri di §5 confermati. |
| D22 | Rinnovo in coda annullato senza rimborso in caso di restituzione anticipata. |

---

## 12. Domande aperte

| # | Domanda | Proposta |
|---|---|---|
| D23 | Un acquisto fisico con ritiro in negozio non ritirato entro il termine: cosa succede? | Come per i noleggi: dopo 7 giorni l'ordine si annulla e le copie tornano disponibili (rimborso simulato). |

---

## 13. Suddivisione del lavoro (6 persone, moduli verticali)

| # | Modulo | Contenuto |
|---|---|---|
| 1 | **Sicurezza, account e file** | Spring Security + JWT, registrazione/login, profilo, richiesta autore (lato utente); servizio di storage file, endpoint protetti, lettore PDF e player audio; interceptor e guard Angular. |
| 2 | **Amministrazione** | Gestione utenti e admin, approvazione richieste autore, CRUD categorie/generi, dashboard statistiche. |
| 3 | **Libri e autori** | Schede autore, CRUD libro (autore e admin), coautori, upload, workflow di approvazione, ritiro, magazzino. |
| 4 | **Catalogo e recensioni** | Ricerca, filtri, ordinamento, dettaglio libro, recensioni, conversazioni, moderazione. |
| 5 | **Carrello e ordini** | Carrello con righe acquisto/noleggio, checkout, pagamento simulato, ordini, spedizioni. |
| 6 | **Noleggi e libreria** | Creazione noleggi dal checkout, ritiro/restituzione/penali, rinnovi, job pianificati, gestione noleggi admin, "La mia libreria", `OwnershipService`. |

**Prima di dividersi (tutti insieme):**
1. Schema logico del DB (dallo schema concettuale) e migrazione Flyway iniziale con le entità condivise (User, Author, Book, Category, Genre) + seed.
2. Struttura dei package e del progetto Angular, convenzioni di naming, `docker-compose.yml`.
3. Formato comune di errori e paginazione.
4. Il modulo 1 consegna per primo login + JWT minimi: tutti ne dipendono.

**Interfacce tra moduli da concordare subito:**
- `OwnershipService.canAccess(userId, bookId)` / `hasPurchasedOrRented(userId, bookId)` (modulo 6) → usato da recensioni (4) e fruizione (1).
- `RentalService.createFromOrderItem(...)` (modulo 6) → chiamato dal checkout (5).
- `StockService.reserve/release(bookId, qty)` (modulo 3) → usato da 5 e 6.
- `BookAuthorizationService.isLinkedAuthor(userId, bookId)` (modulo 3) → usato da 4, 5.
