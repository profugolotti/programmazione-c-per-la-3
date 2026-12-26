# ESERCIZIARIO DI INFORMATICA — Dal problema all'algoritmo

**Indirizzo:** ITIS Informatica e Telecomunicazioni · **Classe:** Terza (3ª) · **Capitolo:** 1 Dal problema all'algoritmo

*Palestra di lavoro: controlla sempre il risultato (a mano, con Flowgorithm o eseguendo il codice) e, se qualcosa non torna, cerca di capire **perché** prima di passare oltre.*

## Regole di lavoro

* Nei quesiti **Completa** se c'è una *banca di parole* contiene qualche parola in più del necessario; ogni parola si usa al massimo una volta.
* Nei quesiti **Cosa produce / Cosa stampa** (dal Capitolo 2) scrivi l'output **prima** di eseguire, poi eseguilo (Flowgorithm o `gcc`) e confronta. Se differisce, scopri il motivo.
* Nei quesiti **Rispondi in una frase** scrivi una o due frasi corrette che contengano **tutte** le parole indicate: la frase è giusta se è vera, se usa tutte le parole e se un compagno la capisce.

---

# CAPITOLO 1 — Dal problema all'algoritmo

## Sezione A — Problemi

### P1.01 · [CARTA]

**Dato o informazione?** Il display di un contatore elettrico intelligente mostra, una dopo l'altra, queste schermate:

* (a) `3.2`
* (b) `3,2 kWh consumati ieri`
* (c) `18:30`
* (d) `Picco di consumo ieri alle 18:30`

1. Per ciascuna schermata indica se è un **dato** o un'**informazione**, motivando in una riga.
2. Per ogni schermata che è un dato, aggiungi il **contesto minimo** che la trasforma in informazione.
3. Il contatore misura il consumo ogni ora. Quale elaborazione trasforma le 24 misure di una giornata (dati) nell'informazione (d)?

### P1.02 · [CARTA]

**Il ciclo IPO in un parcheggio.** Alla colonnina di pagamento di un parcheggio l'automobilista inserisce il ticket; la colonnina legge l'ora di ingresso, calcola l'importo in base ai minuti di sosta, chiede il pagamento e, a pagamento avvenuto, stampa la ricevuta e sblocca la barriera di uscita.

1. Compila una tabella con tre colonne (**Input**, **Elaborazione**, **Output**) con almeno tre voci per colonna.
2. Per ogni voce di input e di output indica il **dispositivo fisico** coinvolto (per esempio: lettore di ticket).
3. Individua un dato che cambia di significato a seconda del contesto (per esempio un numero che può essere un importo o un numero di minuti) e spiega come la colonnina "sa" come interpretarlo.

### P1.03 · [CARTA]

**Chi fa che cosa.** Chiara, ingegnere dei trasporti, spiega come deve funzionare una colonnina di ricarica per auto elettriche: quanta energia erogare e quando fermarsi. Marco scrive il programma in linguaggio C. Il microcontrollore della colonnina esegue il programma.

1. Assegna a Chiara, Marco e al microcontrollore i ruoli di **risolutore**, **programmatore**, **esecutore**.
2. Che cosa produce ciascuno dei tre? (Scegli tra: algoritmo, codice sorgente, ricarica dell'auto.)
3. Chiara scrive: "ferma la ricarica quando la batteria è quasi piena". Marco le chiede: "quanto è *quasi*?". Quale proprietà dell'algoritmo sta proteggendo Marco con questa domanda?
4. L'azienda decide di riscrivere il programma in Python. Quale dei tre prodotti cambia e quale resta identico?

### P1.04 · [CARTA]

**Utili, inutili, ridondanti.** Un tornio automatico deve fermarsi se il mandrino si surriscalda. Ogni secondo il sistema registra:

1. temperatura del mandrino in °C;
2. temperatura del mandrino in °F;
3. velocità di rotazione in giri/min;
4. matricola dell'operatore di turno;
5. colore della carcassa della macchina;
6. data e ora della misura;
7. temperatura del lubrificante in °C.

Rispetto all'obiettivo **"fermare la macchina se il mandrino si surriscalda"**, classifica ogni dato come *necessario*, *inutile (rumore)* o *ridondante*, motivando la scelta. Poi rispondi: se l'obiettivo diventasse **"stimare l'usura del mandrino nel tempo"**, cambierebbe la classificazione di qualche dato? Quali e perché?

### P1.05 · [CARTA]

**Quale proprietà viola?** Ciascuna delle seguenti procedure non è un buon algoritmo. Per ognuna indica **quale proprietà viola** (finitezza, non ambiguità, generalità, efficacia, efficienza) e riscrivila in modo corretto.

* (a) "Per scaldare la minestra metti la pentola sul fuoco e togli quando è abbastanza calda."
* (b) "1. Leggi un numero. 2. Aggiungilo al totale. 3. Torna al passo 1."
* (c) "Per sapere se un numero è pari: dividi 36 per 2 e controlla che il resto sia 0."
* (d) "Per classificare un'email come spam, valuta se il mittente ha cattive intenzioni."
* (e) "Per trovare un cognome in un elenco ordinato alfabeticamente di 10.000 nomi, parti dal primo e confrontalo con tutti, uno per uno." *(Il procedimento è corretto: che cosa gli manca? Proponi un modo più rapido.)*

### P1.06 · [CARTA]

**Il problema mal posto.** "Trova il tragitto migliore per andare a scuola" non è un problema modellizzabile così com'è.

1. Spiega perché.
2. Riscrivilo come **tre problemi ben posti**, scegliendo tre criteri diversi di "migliore". Per ciascuno indica input, output e vincoli.
3. Descrivi una situazione concreta in cui le tre versioni darebbero tre tragitti diversi.

### P1.07 · [CARTA]

**Due strade per la stessa somma.** Per calcolare la somma dei numeri interi da 1 a N si propongono due algoritmi.

* **Algoritmo A:** parti da 0 e somma 1, poi 2, poi 3, e così via fino a N.
* **Algoritmo B:** calcola N × (N + 1) e dividi il risultato per 2.

1. Verifica a mano che diano lo stesso risultato per N = 4 e per N = 10.
2. Per N = 1.000.000, quante operazioni aritmetiche richiede circa ciascuno?
3. Entrambi rispettano le cinque proprietà? Quale dei due è più efficiente?
4. Che cosa restituisce ciascuno per N = 0? È un risultato sensato?

### P1.08 · [CARTA]

**Dal problema al modello: la ricarica.** Un'auto elettrica ha una batteria da C kWh. La colonnina eroga una potenza costante P kW. L'autista vuole portare la carica dal x % al y % (esempio: batteria da 60 kWh, colonnina da 20 kW, carica dal 20 % all'80 %).

1. Individua i dati di **input**, il dato di **output** e l'unità di misura di ciascuno.
2. Scrivi il **modello** (le formule) che dà il tempo di ricarica in ore e poi in minuti, e calcolalo per l'esempio.
3. Quali **dettagli reali** stai trascurando con questa astrazione? Citane almeno due.
4. Elenca i **vincoli** sui dati di ingresso e almeno due **casi limite**.

### P1.09 · [CARTA]

**Anno bisestile.** Un anno è bisestile se è divisibile per 4, tranne gli anni di inizio secolo (multipli di 100), che lo sono solo se divisibili per 400.

1. Scrivi in linguaggio naturale, con passi numerati e senza ambiguità, l'algoritmo che stabilisce se un anno è bisestile.
2. Provalo sugli anni 2024, 2100, 2000 e 2023 compilando una tabella (anno, passi eseguiti, risultato).
3. La regola vale solo dall'introduzione del calendario gregoriano (1582). Come lo scrivi tra i **vincoli** dell'input? Che cosa deve fare l'algoritmo per un anno minore di 1582?

### P1.10 · [CARTA]

**Casi limite in una media.** Un videogioco di corse registra i tempi sul giro (in secondi) di un pilota e deve mostrare il tempo medio.

1. Scrivi il modello della media.
2. Elenca almeno **cinque casi limite o dati anomali** (per esempio: nessun giro completato, un solo giro, tempo uguale a zero, tempo negativo…).
3. Per ciascuno decidi se è (i) un **vincolo** da imporre già in ingresso, (ii) un caso da **gestire** con un messaggio oppure (iii) un caso **normale** che il modello già tratta bene. Motiva.
4. Che cosa mostra il gioco se il pilota non ha completato nessun giro? Scegli e giustifica.

### P1.11 · [CARTA]

**Analisi di un prelievo.** Uno sportello bancario autorizza un prelievo se l'importo richiesto non supera il saldo del conto e se, sommato a quanto già prelevato nella giornata, non supera il limite giornaliero di 500 €. Il sistema ha a disposizione: saldo, importo richiesto, totale già prelevato oggi, nome del titolare, numero della carta, colore della carta, ora dell'operazione.

1. Individua i dati di input **utili** e quelli **inutili**.
2. Definisci l'**output** e i **vincoli**.
3. Scrivi le condizioni di autorizzazione come **modello**.
4. Elenca almeno tre **casi limite**, scegliendo per ciascuno la risposta attesa e motivandola (per esempio: importo uguale al saldo; importo che porta il totale esattamente a 500 €; importo uguale a zero).
5. Scrivi la **strategia risolutiva** in linguaggio naturale, passo per passo.

### P1.12 · [CARTA]

**Indovina il numero.** Nel gioco il computer sceglie un numero intero tra 1 e 100. A ogni tentativo risponde "troppo alto", "troppo basso" oppure "indovinato".

1. Scrivi in linguaggio naturale una **strategia** che garantisca di indovinare in un numero finito di tentativi, dicendo con precisione quale numero provi a ogni passo.
2. Simula la tua strategia quando il numero da indovinare è 73, scrivendo la sequenza dei tentativi.
3. Quanti tentativi richiede **al massimo** la tua strategia? Confrontala con la strategia "provo 1, poi 2, poi 3…".
4. Quali proprietà dell'algoritmo sono messe in gioco (finitezza, efficienza, non ambiguità, generalità)? Come le verifichi?

## Sezione B — Quesiti di verifica

### Q1.01 · Completa

*Banca di parole: contesto, dato, informazione, elaborazione, algoritmo, vincolo.*

Il numero 38 è un ____ (1): da solo non dice nulla. Se sappiamo che è la temperatura in gradi Celsius di un paziente, abbiamo aggiunto un ____ (2) e il numero diventa un'____ (3) utile per decidere. Questo passaggio avviene nella fase di ____ (4) del modello IPO.

### Q1.02 · Completa

*Banca di parole: elaborati, risultati, input, output, vincoli, algoritmi.*

Nel paradigma IPO i dati entrano, vengono ____ (1) ed escono i ____ (2). Un sensore di temperatura appartiene alla fase di ____ (3); un display appartiene alla fase di ____ (4).

### Q1.03 · Completa

Analizzare un problema significa individuare i dati in ____ (1), i risultati attesi, cioè i dati in ____ (2), e i limiti da rispettare, chiamati ____ (3) (per esempio: l'età non può essere negativa).

### Q1.04 · Completa

*Banca di parole: astrazione, irrilevanti, modello, rumore, ridondante, algoritmo, vincolo.*

L'____ (1) consiste nel tenere solo le caratteristiche essenziali di un problema, eliminando i dettagli ____ (2). Il ____ (3) è la rappresentazione semplificata e formalizzata della realtà, per esempio una formula. Un dato corretto ma inutile per l'obiettivo, come il colore della carrozzeria per calcolare il consumo di un furgone, si chiama ____ (4).

### Q1.05 · Completa

*Banca di parole: limite, zero, uno, vincoli, ridondante, input.*

Un caso ____ (1) è una situazione ai margini dell'intervallo previsto, in cui un modello pensato per i valori normali può fallire. Nel calcolo della media di n voti, se n vale ____ (2) la divisione non è definita. I voti fuori scala si trattano imponendo dei ____ (3) già nella fase di analisi.

### Q1.06 · Completa

*Banca di parole: finita, non ambigue, eseguibili, finito, generale, veloce.*

Un algoritmo è una sequenza ____ (1) di istruzioni ____ (2) ed ____ (3) che, applicata ai dati di ingresso, produce un risultato in un tempo ____ (4).

### Q1.07 · Completa

*Banca di parole: finitezza, generalità, efficacia, efficienza, non ambiguità, completezza.*

La ____ (1) richiede che l'algoritmo termini dopo un numero finito di passi. La ____ (2) richiede che risolva un'intera classe di problemi e non un solo caso. L'____ (3) richiede che ogni istruzione sia materialmente eseguibile dall'esecutore. L'____ (4) riguarda il consumo di tempo e di memoria.

### Q1.08 · Completa

*Banca di parole: risolutore, programmatore, esecutore, codice, compilatore, utente.*

Il ____ (1) comprende il problema reale e progetta l'algoritmo. Il ____ (2) lo traduce in un linguaggio di programmazione, producendo il ____ (3) sorgente. L'____ (4), per esempio il microprocessore, esegue le istruzioni alla lettera, senza conoscere lo scopo finale.

### Q1.09 · Rispondi in una frase

Perché in un problema reale conviene applicare l'astrazione?

**Parole da usare:** dettagli · essenziali · modello · semplificare

### Q1.10 · Rispondi in una frase

Perché un algoritmo deve essere generale?

**Parole da usare:** classe · dati · riutilizzare

### Q1.11 · Rispondi in una frase

Perché una persona capisce "aggiungi un pizzico di sale" mentre un esecutore automatico no?

**Parole da usare:** ambigua · contesto · esecutore · alla lettera

