# Assistente Contratti Consulente — Product Spec (MVP v2)

## 1) Obiettivo
Costruire un assistente virtuale (web + mobile) che guidi il consulente nella gestione operativa di ogni contratto con checklist, reminder e tracciamento stato, riducendo errori umani e tempi morti.

## 2) Vincoli e decisioni di business
- **Canale**: per ora solo chat in-app (web/mobile). **WhatsApp escluso** dall'MVP.
- **Privacy**: non è consentito allegare/archiviare documenti cliente nel sistema.
- **Dati cliente**: al momento apertura contratto, anagrafica cliente già completa; l'assistente verifica solo la corretta intestazione:
  - Persona fisica;
  - Persona giuridica.
- **Controllo manageriale**: necessaria sezione Admin per vedere avanzamento pratiche di tutti i consulenti.

## 3) Problema operativo
Ogni contratto richiede molte azioni e verifiche, con rischio elevato di dimenticanze quando le pratiche sono numerose in parallelo:
- mancato follow-up;
- attività fuori tempo;
- blocchi scoperti in ritardo;
- ritardi sulla consegna veicolo.

## 4) Visione soluzione
Un assistente conversazionale in-app che:
1. imposta automaticamente i task della pratica;
2. pone domande operative puntuali in base allo stato contratto;
3. invia reminder a cadenza definita;
4. evidenzia blocchi e priorità;
5. traccia l'avanzamento per consulente e per team (vista Admin).

## 5) Flussi operativi chiave

### 5.1 Apertura pratica
1. Creazione contratto con dati base già disponibili.
2. Verifica guidata intestazione: **P. fisica / P. giuridica**.
3. Domanda su permuta: **Sì / No**.

### 5.2 Regole disponibilità veicolo

#### Caso A — Auto in stock
L'obiettivo è consegnare il prima possibile. L'assistente deve chiedere subito di:
- richiedere saldo cliente **oppure**
- caricare immediatamente il finanziamento.

Il task resta aperto finché uno dei due percorsi non risulta completato.

#### Caso B — Auto non in stock
- Il sistema deve chiedere **ogni 3 giorni**: "L'auto è arrivata?".
- Se la risposta è **No**, continua il ciclo ogni 3 giorni.
- Se la risposta è **Sì**, la pratica passa al flusso **Auto in stock** (saldo/finanziamento immediato).

### 5.3 Regole permuta
- **Permuta = No**: nessuna azione aggiuntiva.
- **Permuta = Sì**: aprire task obbligatori:
  - Doc auto;
  - Scheda Waluta (periziatore interno).

## 6) Funzionalità MVP

### 6.1 Gestione contratti
- Creazione/modifica pratica.
- Stati suggeriti: `Aperto`, `In lavorazione`, `In attesa veicolo`, `Pronto consegna`, `Consegnato`.
- Filtri per stato, priorità, consulente, scadenza.

### 6.2 Task engine a regole
- Task automatici da regole di business (stock/non stock, permuta sì/no).
- Task con: assegnatario, scadenza, priorità, stato, dipendenze.
- Niente upload documentale: solo check operativi e note testuali.

### 6.3 Assistente conversazionale in-app
- Domande guidate contestuali (es. arrivo veicolo ogni 3 giorni).
- Comandi naturali:
  - "Cosa manca per la pratica X?"
  - "Segna completato saldo cliente"
  - "Mostrami pratiche bloccate"
- Log conversazioni legato alla pratica.

### 6.4 Reminder e solleciti
- Reminder automatici su task aperti e in scadenza.
- Scheduler regola 3 giorni per veicoli non in stock.
- Digest giornaliero attività urgenti.

### 6.5 Sezione Admin (obbligatoria)
- Vista globale avanzamento di tutti i consulenti.
- KPI per consulente: pratiche aperte, in ritardo, bloccate, tempo medio chiusura.
- Drill-down su singola pratica e storico attività.

### 6.6 Ruoli e sicurezza
- Ruoli: `Consulente`, `Admin/Manager`.
- Accesso autenticato.
- Audit log minimo (chi aggiorna cosa e quando).
- Nessun archivio allegati cliente per conformità privacy.

## 7) Architettura proposta
- **Frontend**: web app responsive (desktop + mobile browser).
- **Backend API**: contratti, task, reminder, chat.
- **Rule engine**: logica stock/non stock, ciclo 3 giorni, permuta.
- **Database**: utenti, pratiche, task, messaggi, eventi reminder.
- **Scheduler jobs**: reminder periodici e digest.
- **AI layer**: comprensione comandi e domande guidate su dati strutturati.

## 8) Modello dati minimo
- `users` (id, nome, ruolo, team).
- `contracts` (id, cliente_id, intestazione_tipo, stato, owner_id, stock_status).
- `contract_events` (id, contract_id, tipo_evento, timestamp, note).
- `tasks` (id, contract_id, tipo, stato, scadenza, priorità, assegnatario_id).
- `trade_ins` (id, contract_id, enabled, doc_auto_ok, waluta_ok, periziatore_id).
- `messages` (id, contract_id, autore_id, canale, testo, timestamp).
- `reminders` (id, contract_id/task_id, trigger_at, regola, stato).

## 9) KPI di successo
- Riduzione pratiche in ritardo.
- Riduzione tempo medio da apertura a consegna.
- % pratiche non stock monitorate con check 3 giorni rispettato.
- % pratiche con step stock (saldo/finanziamento) chiuso entro SLA.
- Adozione: aggiornamenti pratica eseguiti via chat / totale aggiornamenti.

## 10) Roadmap consigliata (6-8 settimane)

### Settimane 1-2
- Definizione stati e regole (stock/non stock, permuta, intestazione).
- Prototipo UX chat + dashboard consulente/admin.

### Settimane 3-4
- CRUD pratiche + task engine.
- Reminder base + scheduler a 3 giorni.

### Settimane 5-6
- Assistente conversazionale in-app.
- Sezione Admin con KPI principali.

### Settimane 7-8
- Hardening, test pilota con consulenti reali, tuning reminder.

## 11) Rischi e mitigazioni
- **Reminder ignorati** → priorità visiva e digest giornaliero.
- **Regole non aderenti all'operatività reale** → regole configurabili per team.
- **Qualità dati stato pratica** → obbligo aggiornamento guidato in chat per step critici.

## 12) Prossimo passo operativo
Avviare MVP con focus su:
1. regole operative stock/non stock e permuta;
2. reminder automatico ogni 3 giorni per non stock;
3. sezione Admin di controllo avanzamento consulenti;
4. chat in-app come unico canale.
