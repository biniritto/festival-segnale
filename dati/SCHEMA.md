# Scheda dati — Segnale (Festival di design)

## 1. Entità
- **Evento**: un appuntamento del programma del festival (incontro, laboratorio o mostra), con data, orario, descrizione, immagine e riferimento alla sede.
- **Sede**: un luogo del festival a Torino, con nome e indirizzo.

## 2. Campi di ciascuna entità

### Evento (scheda `eventi` — CSV pubblicato da Google Fogli)
| Campo | Tipo | Esempio |
| :--- | :--- | :--- |
| `id` | `number` (intero) | `1` |
| `titolo` | `string` | `"Lettere in movimento"` |
| `data` | `string` (data ISO `YYYY-MM-DD`) | `"2026-06-12"` |
| `orario` | `string` (`HH:MM`) | `"10:00"` |
| `categoria` | `string` | `"Incontro"` |
| `descrizione` | `string` | `"Come cambia un messaggio quando cambiano le lettere? Un incontro su tipografia, ritmo e comunicazione visiva."` |
| `immagine` | `string` (percorso file) | `"assets/lettere-in-movimento.svg"` |
| `immagine_alt` | `string` | `"Lettere geometriche disposte su una griglia"` |
| `sede_id` | `number` (intero, chiave esterna verso `Sede.id`) | `1` |

### Sede (scheda `sedi` — CSV pubblicato da Google Fogli)
| Campo | Tipo | Esempio |
| :--- | :--- | :--- |
| `id` | `number` (intero) | `1` |
| `nome` | `string` | `"Officina Nord — Sede centrale"` |
| `indirizzo` | `string` | `"Corso Duca degli Abruzzi 24, Torino"` |

## 3. Chiavi primarie
- **Evento**: `id` numerico, univoco all'interno della scheda `eventi` e stabile (non è necessario che sia consecutivo).
- **Sede**: `id` numerico, univoco all'interno della scheda `sedi` e stabile.

## 4. Relazione
- Relazione **uno-a-molti (`1:N`)** tra **Sede** ed **Evento**: una sede può ospitare più eventi, mentre ogni evento si svolge in una sola sede.
- Il campo `Evento.sede_id` funge da chiave esterna e fa riferimento a `Sede.id` (nome e indirizzo della sede risiedono solo nella scheda `sedi` e vengono recuperati tramite `sede_id`).

## 5. Quantità
- **6 eventi** (distribuiti su due giornate, 12–13 giugno 2026).
- **3 sedi** a Torino.

## 6. Chi aggiorna i dati e come
- I dati vengono aggiornati dai curatori o dagli organizzatori modificando direttamente le schede `eventi` e `sedi` nel documento Google Fogli condiviso, mantenendo intatta la prima riga delle intestazioni e la coerenza tra `Evento.sede_id` e `Sede.id`.
- Poiché le due schede sono pubblicate sul web in formato **CSV** e lette dinamicamente da `programma.html`, non è necessario effettuare commit o push sulla repository: le modifiche salvate nel foglio si riflettono automaticamente sul sito pubblicato ricaricando la pagina (al netto di eventuali brevi tempi di aggiornamento della cache di Google).
- I dati inseriti nel foglio sono esclusivamente informazioni pubbliche da programma/cartellone, poiché gli indirizzi CSV pubblicati sono accessibili in sola lettura a chiunque disponga del collegamento.

## 7. Che cosa mostra la pagina
- Nella pagina **Programma** (`programma.html`) vengono mostrati gli appuntamenti del festival letti dai CSV pubblicati (tramite `fetch` e Papa Parse), con immagine e testo alternativo, data/orario/categoria, titolo, descrizione e nome della sede recuperato tramite `sede_id` (oppure «Sede da definire» se assente).
- Nelle pagine **Info e luoghi** (`info.html`) e **Home** (`index.html`) vengono presentate le sedi del festival (con indirizzi, mappa, indicazioni e galleria fotografica) e la panoramica generale delle due giornate[cite: 11].

---

## Schema Evento–Sede

```mermaid
erDiagram
    SEDE ||--o{ EVENTO : "ospita"
    SEDE {
        int id PK
        string nome
        string indirizzo
    }
    EVENTO {
        int id PK
        string titolo
        string data
        string orario
        string categoria
        string descrizione
        string