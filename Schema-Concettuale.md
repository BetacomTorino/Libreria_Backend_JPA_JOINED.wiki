# Libreria Online – Schema concettuale del database

> Versione 1.0 – basata su `analisi-requisiti.md` v1.1.
> Notazione E-R di Chen: rettangoli = entità, rombi = associazioni, (min,max) = cardinalità con cui
> l'entità partecipa all'associazione. Gli attributi sono nel dizionario dei dati (§3), per non
> appesantire il diagramma.

<img width="2528" height="1980" alt="er-concettuale" src="https://github.com/user-attachments/assets/3f8d8dba-680e-4c54-ae8a-2217e2944981" />


---

## 1. Lettura delle cardinalità

La cardinalità sta sul ramo dell'entità a cui si riferisce. Esempio, **Scrittura**:
- AUTORE (0,N): una scheda autore ha scritto da 0 a N libri (0 perché si può creare prima dei libri);
- LIBRO (1,N): un libro ha almeno un autore, anche più di uno (coautori).

---

## 2. Scelte di modellazione

| # | Scelta | Motivo |
|---|---|---|
| S1 | **AUTORE separato da UTENTE**, collegati da *Collegamento* (0,1)–(0,1). | Un libro può avere autori senza account (libreria vera); un account autore è collegato a una sola scheda. |
| S2 | **Generalizzazione LIBRO → FISICO / EBOOK / AUDIOLIBRO**, totale ed esclusiva (t,e). | Ogni libro ha un solo formato; i formati hanno attributi diversi (copie, file, durata). |
| S3 | **VOCE_CARRELLO come entità** e niente entità CARRELLO. | Il carrello di un utente è l'insieme delle sue voci: un'entità CARRELLO non avrebbe attributi propri. |
| S4 | **VOCE_ORDINE con tipo PURCHASE/RENTAL**; una voce di tipo RENTAL *genera* un NOLEGGIO. | Un solo carrello e un solo checkout (D7); il noleggio ha un proprio ciclo di vita (ritiro, scadenza, penale). |
| S5 | **Rinnovo come associazione ricorsiva** su NOLEGGIO (precedente/successivo). | Il rinnovo è un nuovo noleggio che parte dalla scadenza del precedente (D5). |
| S6 | **MESSAGGIO** collegato a RECENSIONE (*Conversazione*) e al mittente (*Invio*). | Conversazione illimitata e alternata (D4). Il "lato" del mittente (recensore o autore) si ricava dal mittente. |
| S7 | **Ruolo e stati come attributi**, non come entità. | Ruolo unico per account; gli stati sono valori fissi (enum). |
| S8 | **Pagamento senza entità propria**. | È simulato: i dati utili (ultime 4 cifre, data) sono attributi di ORDINE e di NOLEGGIO (penale). Un pagamento rifiutato non salva nulla. |
| S9 | **NOLEGGIO non collegato direttamente a UTENTE e LIBRO**. | Utente e libro si ricavano da VOCE_ORDINE → ORDINE / LIBRO. Si valuterà in fase logica se aggiungere questi collegamenti come ridondanza per velocizzare le query. |

---

## 3. Dizionario dei dati – Entità

Legenda: **sottolineato** = identificatore; *(U)* = unico; `?` = opzionale; *(comp.)* = composto.

| Entità | Descrizione | Attributi |
|---|---|---|
| **UTENTE** | Account registrato (utente, autore o admin). | <u>id</u>, username *(U)*, email *(U)*, password, nome, cognome, telefono, foto?, indirizzo *(comp.: via, città, CAP, provincia)*, ruolo {USER, AUTHOR, ADMIN}, stato {ACTIVE, DISABLED, DELETED}, dataRegistrazione |
| **AUTORE** | Scheda anagrafica di chi ha scritto libri, con o senza account. | <u>id</u>, nome, cognome, biografia?, foto? |
| **RICHIESTA_AUTORE** | Domanda di un utente per diventare autore. | <u>id</u>, biografia, stato {PENDING, APPROVED, REJECTED}, motivoRifiuto?, dataRichiesta, dataEsito? |
| **LIBRO** | Un titolo in un formato. | <u>id</u>, isbn *(U)*, titolo, descrizione, lingua, editore, dataPubblicazione, prezzoAcquisto, prezzoNoleggio, copertina?, stato {DRAFT, PENDING, APPROVED, REJECTED, WITHDRAWN}, motivoRifiuto?, dataInserimento |
| **FISICO** | Specializzazione: libro cartaceo. | numeroPagine, copieDisponibili |
| **EBOOK** | Specializzazione: libro digitale. | numeroPagine, file (percorso PDF) |
| **AUDIOLIBRO** | Specializzazione: libro audio. | durataMinuti, file (percorso MP3) |
| **CATEGORIA** | Macro-classificazione (Scolastico, Narrativa…). | <u>id</u>, nome *(U)* |
| **GENERE** | Genere letterario (Horror, Giallo…). | <u>id</u>, nome *(U)* |
| **VOCE_CARRELLO** | Riga del carrello di un utente. | <u>id</u>, tipo {PURCHASE, RENTAL}, quantità, dataInserimento |
| **ORDINE** | Checkout pagato. | <u>id</u>, data, totale, ultime4Cifre, modalitàConsegna? {SHIPPING, STORE_PICKUP}, indirizzoSpedizione? *(comp.)*, stato {PAID, SHIPPED, DELIVERED, PICKED_UP, COMPLETED, CANCELLED}, dataSpedizione?, dataConsegna? |
| **VOCE_ORDINE** | Riga di un ordine, con prezzo congelato. | <u>id</u>, tipo {PURCHASE, RENTAL}, quantità, prezzoUnitario |
| **NOLEGGIO** | Noleggio di un libro da parte di un utente. | <u>id</u>, stato {RESERVED, SCHEDULED, ACTIVE, OVERDUE, RETURNED, EXPIRED, CANCELLED, TERMINATED}, dataRitiro?, dataInizio?, dataScadenza?, dataRestituzione?, importoPenale?, dataPagamentoPenale? |
| **RECENSIONE** | Valutazione di un libro da parte di chi l'ha comprato o noleggiato. | <u>id</u>, voto (1–5), testo, dataCreazione, dataModifica? |
| **MESSAGGIO** | Messaggio della conversazione sotto una recensione. | <u>id</u>, testo, dataInvio |

---

## 4. Dizionario dei dati – Associazioni

| Associazione | Entità (cardinalità) | Descrizione |
|---|---|---|
| **Collegamento** | UTENTE (0,1) – AUTORE (0,1) | L'account autore corrisponde a una scheda autore. |
| **Richiesta** | UTENTE (0,N) – RICHIESTA_AUTORE (1,1) | Un utente presenta richieste per diventare autore. |
| **Indicazione** | RICHIESTA_AUTORE (0,1) – AUTORE (0,N) | La richiesta può indicare una scheda esistente ("sono io"). |
| **Scrittura** | AUTORE (0,N) – LIBRO (1,N) | Autori e coautori di un libro. |
| **Appartenenza** | LIBRO (1,1) – CATEGORIA (0,N) | Ogni libro ha una categoria. |
| **Classificazione** | LIBRO (1,N) – GENERE (0,N) | Ogni libro ha uno o più generi. |
| **Inserimento** | UTENTE (0,N) – VOCE_CARRELLO (1,1) | Voci nel carrello dell'utente. |
| **Oggetto carrello** | VOCE_CARRELLO (1,1) – LIBRO (0,N) | Libro a cui si riferisce la voce. |
| **Rinnovo richiesto** | VOCE_CARRELLO (0,1) – NOLEGGIO (0,1) | La voce RENTAL è il rinnovo di questo noleggio. |
| **Effettua** | UTENTE (0,N) – ORDINE (1,1) | Ordini dell'utente. |
| **Composizione** | ORDINE (1,N) – VOCE_ORDINE (1,1) | Righe dell'ordine. |
| **Oggetto ordine** | VOCE_ORDINE (1,1) – LIBRO (0,N) | Libro acquistato o noleggiato. |
| **Generazione** | VOCE_ORDINE (0,1) – NOLEGGIO (1,1) | Una voce RENTAL genera il noleggio. |
| **Rinnovo** | NOLEGGIO precedente (0,1) – NOLEGGIO successivo (0,1) | Il successivo parte dalla scadenza del precedente. |
| **Redazione** | UTENTE (0,N) – RECENSIONE (1,1) | Autore della recensione (il recensore). |
| **Valutazione** | RECENSIONE (1,1) – LIBRO (0,N) | Libro recensito. |
| **Conversazione** | RECENSIONE (0,N) – MESSAGGIO (1,1) | Messaggi sotto una recensione. |
| **Invio** | UTENTE (0,N) – MESSAGGIO (1,1) | Mittente del messaggio. |

---

## 5. Vincoli non esprimibili nel diagramma

Andranno garantiti con vincoli SQL (`UNIQUE`, `CHECK`) dove possibile, altrimenti nei service.

| # | Vincolo |
|---|---|
| V1 | Un UTENTE partecipa a *Collegamento* se e solo se ha ruolo AUTHOR. |
| V2 | Al massimo una RICHIESTA_AUTORE in stato PENDING per utente. |
| V3 | `motivoRifiuto` presente se e solo se lo stato è REJECTED (LIBRO, RICHIESTA_AUTORE). |
| V4 | Al massimo una RECENSIONE per coppia (utente, libro). |
| V5 | Un utente recensisce un libro solo se esiste una sua VOCE_ORDINE di quel libro in un ordine non annullato. |
| V6 | Un utente collegato a una scheda AUTORE non acquista, non noleggia e non recensisce i libri di quella scheda. |
| V7 | MESSAGGIO: il mittente è il recensore o un utente collegato a un autore del libro; il primo messaggio è di un autore; i messaggi si alternano tra recensore e lato autori. |
| V8 | VOCE_ORDINE partecipa a *Generazione* se e solo se è di tipo RENTAL; le voci RENTAL e le voci di libri digitali hanno quantità 1. |
| V9 | `modalitàConsegna` presente se e solo se l'ordine contiene acquisti fisici; `indirizzoSpedizione` presente se e solo se la modalità è SHIPPING. |
| V10 | `copieDisponibili` ≥ 0. |
| V11 | Un libro digitale non può comparire in due voci PURCHASE dello stesso utente (ordini non annullati). |
| V12 | Per utente e libro: al massimo un noleggio in RESERVED/ACTIVE/OVERDUE e al massimo uno in SCHEDULED. |
| V13 | *Rinnovo*: il successivo riguarda lo stesso utente e lo stesso libro del precedente, e la sua `dataInizio` coincide con la `dataScadenza` del precedente; un noleggio OVERDUE non si rinnova. |
| V14 | *Rinnovo richiesto*: solo voci di tipo RENTAL, per un noleggio dello stesso utente e dello stesso libro. |
| V15 | Noleggio digitale: mai negli stati RESERVED, OVERDUE, RETURNED. Noleggio fisico: mai EXPIRED. |
| V16 | Date coerenti: `dataInizio` ≤ `dataScadenza`; `dataRestituzione` ≥ `dataRitiro`; penale presente solo se il noleggio è stato OVERDUE. |
| V17 | Nuove voci (carrello/ordine) solo per libri in stato APPROVED. |
| V18 | `voto` compreso tra 1 e 5; prezzi ≥ 0. |

---

## 6. Dati derivati

Non vanno salvati, si calcolano:
- **valutazione media** e **numero di recensioni** di un libro (da RECENSIONE);
- **termine per il ritiro** di un noleggio/ordine (data dell'ordine + 7 giorni);
- **penale** (giorni di ritardo × penale giornaliera); si salva solo l'importo finale al momento della restituzione;
- **totale dell'ordine** (somma di quantità × prezzoUnitario): è ridondante. Si decide nella fase logica se tenerlo, visto che semplifica storico e statistiche.

---

## 7. Prossimo passo: dallo schema concettuale allo schema logico

Da decidere insieme nella ristrutturazione:
1. **Generalizzazione di LIBRO**: un'unica tabella `book` con colonna `format` e attributi opzionali (consigliato, più semplice con JPA) oppure tre tabelle figlie.
2. **Attributi composti** (indirizzo): colonne separate o tipo `@Embeddable` in JPA.
3. **Ridondanze**: `totale` dell'ordine; `utente`/`libro` direttamente su NOLEGGIO (S9).
4. **Associazioni N–N** (*Scrittura*, *Classificazione*) → tabelle ponte `book_author`, `book_genre`.
