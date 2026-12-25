# Smistatore automatico tra gli agenti di Lenergia AI

Data: 25 dicembre 2026.
Stato: idea da valutare, non è stato ancora costruito nulla.

## 1. Richiesta
Parere critico: conviene aggiungere uno smistatore che assegni in automatico i
compiti agli agenti, per velocizzare i passaggi?

## 2. Da dove nasce l'idea
Da due video di Simone Rizzo, riassunti in `archivio-video/01-ai-che-decide/`:
- **Jev** (TypeSafe AI): sceglie tra opzioni date, senza generare testo.
- **Rizzo Flow**: versione aperta, gratuita e locale della stessa idea.

Altre alternative aperte: SemIf, Jevlike, Needle 3.

## 3. La proposta
1. Arriva una richiesta.
2. Lo smistatore sceglie l'agente da un elenco fisso, con una confidenza.
3. L'agente svolge il lavoro.
4. Lo smistatore decide il passo dopo: altro agente, dati mancanti, finito,
   oppure serve una persona.

Sotto una soglia di confidenza decide una persona. Ogni decisione è registrata.

Esempio inventato: "Vorrei un preventivo per il fotovoltaico, allego la
bolletta" -> agente preventivi, 94%.

## 4. Vantaggi attesi
- Passaggi più rapidi: sceglie senza scrivere una risposta.
- Costi più bassi: modelli grandi solo per il lavoro vero.
- Più controllo: si vede chi ha ricevuto cosa e perché.

## 5. Limiti e rischi
- Accelera solo i passaggi, non il lavoro degli agenti.
- Può assegnare un compito all'agente sbagliato.
- Per i passaggi sempre uguali basta una regola fissa.
- Un modello locale rende meglio con una scheda grafica.
- Pagamenti, contratti e messaggi ai clienti: conferma di una persona.
- Le probabilità di Rizzo Flow non sono ancora calibrate, per ammissione
  dell'autore: la soglia va tarata su richieste reali.

## 6. Cosa è certo e cosa no
- SemIf dichiara 21 decisioni sì/no in circa 1,0 secondi, contro 5,3 in JSON, su
  una RTX 3090. Rizzo Flow dichiara 195 ms per una richiesta di assistenza e
  fino a 26 opzioni per domanda. Dati degli autori, non verificati.
- SemIf dichiara di non riprodurre il modello di Jev, che è chiuso.
- Non è stato misurato quanto tempo si perde oggi nei passaggi.
- Non sono ancora noti gli agenti attuali né dove girano.

## 7. Prova proposta
Elenco agenti, smistatore, soglia e registro. Test su 20-30 richieste
realistiche, confrontando:
- a) regole fisse
- b) un normale LLM piccolo
- c) SemIf
- d) Rizzo Flow

Misure: assegnazioni corrette, tempo, costo, casi passati a una persona.
Si va avanti solo se batte in modo chiaro la soluzione più semplice.

## 8. Domande
1. Quali agenti esistono oggi, cosa fanno e dove girano?
2. I passaggi tra agenti sono davvero il punto lento?
3. Quali passaggi sono fissi e quali richiedono una scelta?
4. Meglio uno smistatore centrale o agenti che si passano il lavoro?
5. Quali decisioni non devono mai essere automatiche?
6. Conviene provare Rizzo Flow prima di costruire qualcosa di nostro?
7. C'è una soluzione più semplice, o rischi che mancano qui?

Concludere con: PROCEDERE, MODIFICARE o LASCIAR PERDERE, e il perché.
