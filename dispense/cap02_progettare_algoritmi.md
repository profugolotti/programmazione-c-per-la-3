# CAPITOLO 2: Progettare algoritmi: dati e strutture di controllo

## Introduzione e caso di studio

Una lavatrice non "capisce" che cosa significa lavare: esegue, uno dopo l'altro, passi precisi. Riempie il cestello d'acqua **finché** il livello non arriva al segno; scalda l'acqua **se** la temperatura scelta è più alta di quella di partenza; ripete il risciacquo **tante volte** quante ne prevede il programma; non parte **se** lo sportello è aperto. Chi la progetta deve rispondere a tre domande, e lo deve fare **prima** di costruire la macchina: con quali dati lavora (programma, temperatura, carico, livello dell'acqua)? Come si descrivono i passi in modo che nessuno possa interpretarli diversamente? In quale ordine si eseguono, quando si ripetono e quando si sceglie tra due strade?

Sono le stesse domande con cui si progetta qualunque programma, e a cui risponde questo capitolo. Nel Capitolo 1 abbiamo visto che un algoritmo trasforma dati in risultati; ora impariamo a **progettarne** uno, ancora senza linguaggio di programmazione: i linguaggi e la traduzione in codice eseguibile arrivano nel Capitolo 3. Servono tre ingredienti, che corrispondono alle tre sezioni del capitolo:

* **2.1 Dati, variabili ed espressioni:** con che cosa lavora l'algoritmo e dove tiene i valori.
* **2.2 Rappresentare gli algoritmi:** come si descrive e si verifica prima di scrivere codice (flowchart, pseudocodice, tracciamento, scomposizione top-down).
* **2.3 Strutture di controllo:** come si decide l'ordine delle istruzioni (sequenza, selezione, iterazione).

---

## 2.1 Dati, variabili ed espressioni

### Caso di studio: la calcolatrice

Quando usiamo la calcolatrice per sommare numeri, dove vengono memorizzati i valori intermedi? Nella **memoria RAM** del dispositivo. Per un programmatore la RAM è una lunga serie di caselle postali numerate. Ricordare gli indirizzi fisici (es. `0x7FFE10`) renderebbe la programmazione quasi impossibile: le **variabili** permettono di dare nomi comprensibili a queste locazioni.

| Identificatore | Indirizzo RAM (esadecimale) | Valore contenuto |
|---|---|---|
| `int eta` | `0x7FFE10` | 17 |
| `float prezzo` | `0x7FFE14` | 12.50 |
| `char iniziale` | `0x7FFE18` | 'A' |

### Definizioni chiave

* **Memoria RAM:** memoria primaria ad accesso casuale, veloce e volatile, che contiene dati e istruzioni in esecuzione.
* **Variabile:** porzione di RAM identificata da un nome (identificatore), destinata a contenere un valore di un determinato **tipo**, modificabile nel tempo.
* **Costante:** identificatore associato a un valore fisso, non modificabile durante l'esecuzione.
* **Tipo di dato:** insieme dei valori che una variabile può assumere e delle operazioni ammesse su di essa.
* **Assegnamento:** operazione che memorizza un valore in una variabile (simbolo `←` in pseudocodice, `=` in C).

### Tipi di dati primitivi in C

| Tipo in C | Significato | Spazio tipico | Intervallo / valori |
|---|---|---|---|
| `int` | Numero intero relativo | 4 byte (32 bit) | Da $-2.147.483.648$ a $+2.147.483.647$ |
| `float` | Numero reale (virgola mobile) | 4 byte | Decimali a singola precisione |
| `double` | Numero reale a doppia precisione | 8 byte | Decimali ad alta precisione |
| `char` | Singolo carattere | 1 byte | Un carattere tra apici (es. `'A'`) |

Nello pseudocodice i tipi si chiamano `integer` e `float`: `variable eta: integer`, `variable prezzo: float`.

### La meccanica dell'assegnamento

L'assegnamento **non è un'equazione matematica**: è un'operazione attiva di scrittura in memoria.

$$
\text{Variabile destinazione} \leftarrow \text{Espressione da valutare}
$$

![I tre passi dell'esecuzione di x ← x + 1](../immagini/cap02_assegnamento.png)

### Esempio e controesempi

```text
variable eta: integer
variable prezzo: float
variable totale: float

eta ← 16
prezzo ← 12.50
totale ← prezzo × 2
```

Le prime tre righe sono **dichiarazioni** (riservano una cella per ciascuna variabile), le ultime tre sono **assegnamenti**; l'ultimo assegna il risultato di un'espressione. In C, le stesse istruzioni diventano:

```c
int eta;                    // dichiarazione: riserva 4 byte in memoria
float prezzo;               // dichiarazione
eta = 16;                   // assegnamento
prezzo = 12.50;             // assegnamento
float totale = prezzo * 2;  // inizializzazione con un'espressione
```

* **Assegnamento invertito:** `10 ← x` (in C: `10 = x;`) → **errore!** A sinistra dell'assegnamento deve esserci una variabile.
* **Incompatibilità di tipo (troncamento):** assegnare `7.8` a una variabile intera (in C: `int voto = 7.8;`) → la variabile conterrà solo `7`. La parte decimale si perde irreversibilmente.

### Output non corretti: formati e unità di misura

Un valore numericamente esatto può produrre un **output sbagliato o fuorviante** se non è espresso nel formato o nell'unità attesa da chi lo legge. Il tipo di dato riguarda *come viene memorizzato* un valore; formato e unità riguardano *come viene comunicato*: sono due problemi distinti, entrambi da controllare.

* **Unità mancante o sbagliata:** un programma che stampa `12.5` senza indicare la valuta lascia il risultato ambiguo, anche se il numero è corretto.
* **Formato inatteso:** `36.66666667` invece di `36.7 °C` è lo stesso valore, ma inutilizzabile per chi legge in fretta.
* **Conversione dimenticata:** un sensore fornisce la temperatura in gradi Fahrenheit ma il programma la tratta come Celsius: l'output è plausibile ma sbagliato. L'errore non è nel calcolo, ma nell'aver ignorato l'unità di origine del dato.

Formato e unità vanno quindi definiti già nella fase di analisi.

### Esercizio 2.1 — Variabili, tipi, output

Un sito di e-commerce calcola il totale di un carrello: somma i prezzi dei prodotti, applica uno sconto percentuale e converte il totale nella valuta scelta dall'utente (euro o dollari).

1. Individua le variabili necessarie e il tipo più adatto per ciascuna (prezzo, sconto, valuta, totale).
2. Costruisci un caso in cui il calcolo è numericamente corretto ma l'output risulta comunque sbagliato o fuorviante per l'utente, per un problema di formato o di unità.
3. Individua un caso limite da gestire (es. sconto pari a 0%, carrello vuoto, sconto oltre il 100%).

---

## 2.2 Rappresentare gli algoritmi: flowchart, pseudocodice, tracing e top-down

### Caso di studio: l'architetto

Prima di costruire un edificio, un architetto realizza planimetrie dettagliate. In informatica, scrivere direttamente il codice senza aver progettato la logica porta a programmi pieni di bug. I **diagrammi a blocchi** e la **pseudocodifica** sono le nostre planimetrie: strumenti visivi e testuali, indipendenti dalla sintassi di un linguaggio.

![Flowchart: calcolo del prezzo finale con sconto del 20% o del 5%](../immagini/cap02_flow_sconto.png)

### Definizioni chiave

* **Flowchart (diagramma a blocchi):** rappresentazione grafica di un algoritmo con forme geometriche standard collegate da frecce orientate. Ovali per inizio/fine, parallelogrammi per input/output, rettangoli per le elaborazioni, rombi per le decisioni.
* **Pseudocodice:** rappresentazione testuale strutturata dell'algoritmo, intermedia tra lingua naturale e linguaggio di programmazione.
* **Trace table (tabella di tracciamento):** simulazione manuale che mostra il valore di ogni variabile passo dopo passo.
* **Flowgorithm:** software che permette di disegnare flowchart ed eseguirli passo-passo, osservando lo stato delle variabili.
* **Top-down:** metodo che scompone un problema complesso in sotto-problemi sempre più semplici.

### Pseudocodice

La sintassi di riferimento del corso è questa.

| Elemento | Sintassi |
|---|---|
| Dichiarazione di variabili | `variable nome: tipo` (es. `variable a: integer`, `variable x: float`) |
| Assegnazione | `variabile ← valore` (es. `a ← 3`, `somma ← somma + 1`) |
| Input / Output | `input variabile` · `output "testo", variabile` |
| Operatori aritmetici | `+` · `-` · `×` · `/` · `MOD` (resto della divisione intera) |
| Operatori relazionali | `=` · `<` · `>` · `≤` · `≥` · `≠` |
| Operatori logici | `!` (NOT) · `and` (AND) · `or` (OR) |
| Selezione | `if condizione then … else … endif` |
| Iterazione | `while condizione do … end while` |

Il flowchart dello sconto, tradotto in pseudocodice:

```text
variable prezzo: float
variable sconto: float
variable prezzoFinale: float

input prezzo
if prezzo > 100 then
    sconto ← prezzo × 0.20
else
    sconto ← prezzo × 0.05
endif
prezzoFinale ← prezzo - sconto
output prezzoFinale
```

### La trace table

Consideriamo questo pseudocodice:

```text
variable A: integer
variable B: integer

A ← 5
B ← 2
A ← A + B
B ← A × 2
```

| Istruzione eseguita | Variabile A | Variabile B | Output visibile |
|---|---|---|---|
| dichiarazione di A e B | non definita | non definita | - |
| `A ← 5` | 5 | non definita | - |
| `B ← 2` | 5 | 2 | - |
| `A ← A + B` | 7 | 2 | - |
| `B ← A × 2` | 7 | 14 | - |

La trace table permette di **verificare un algoritmo prima di scrivere il codice** e di capire dove va storto quando il risultato non è quello atteso. Flowgorithm fa la stessa cosa in automatico: mostra a ogni passo il contenuto delle variabili.

### Controesempio: flowchart non valido

* **Errore grafico:** un blocco rettangolare da cui escono due frecce, oppure un rombo da cui esce una sola freccia.
* **Regola:** da rettangoli e parallelogrammi esce **una e una sola** freccia. Dai rombi escono **esattamente due** frecce (SÌ/NO).
* **Convenzioni di disegno** (seguite in tutti i flowchart di queste dispense): **INIZIO** è il blocco più in alto e **FINE** il più in basso; le frecce **entrano in un blocco sempre dall'alto** e **escono dal basso**; dai rombi escono **dai lati** (selezione a due rami) oppure **da un lato e dal basso** (cicli); ogni freccia ha la **punta**, anche quando termina contro un'altra linea (l'unione dei rami dopo una selezione, il ritorno di un ciclo); nei parallelogrammi **non si scrive LEGGI o SCRIVI**, perché è la forma a indicare un'operazione di input/output: si scrive la variabile (`n`, `base, altezza`) oppure, tra virgolette, il messaggio (“Insufficiente”). Il colore distingue la lettura (azzurro) dalla stampa (verde acqua).

### La scomposizione top-down

Prima ancora di disegnare un flowchart dettagliato, un problema complesso va scomposto in sotto-problemi più semplici. Si parte da un'unica istruzione di alto livello che descrive l'obiettivo e la si raffina in passi via via più dettagliati, fino a istruzioni elementari traducibili direttamente in flowchart o pseudocodice.

Esempio quotidiano: "organizza una festa di compleanno" si scompone in "prepara la lista degli invitati", "scegli il menu", "prepara la sala"; a sua volta "scegli il menu" diventa "decidi antipasto", "decidi primo", "decidi dolce".

Esempio informatico: la gestione di uno sportello bancomat.

![Scomposizione top-down della gestione di uno sportello bancomat](../immagini/cap02_topdown_atm.png)

Il top-down permette di:

* affrontare un problema grande senza esserne sopraffatti;
* verificare la correttezza di ogni sotto-problema separatamente;
* riutilizzare lo stesso sotto-problema (es. "calcola la media") in punti diversi: è l'anticipazione del concetto di **funzione**, che incontreremo più avanti.

### Esercizio 2.2 — Pseudocodice e trace table

Una biblioteca vuole un algoritmo che, dato il numero di giorni di ritardo nella restituzione di un libro, calcoli la penale (0 € se in tempo, un importo fisso per ogni giorno oltre la scadenza).

1. Applica la scomposizione top-down: individua i sotto-problemi in cui si divide naturalmente.
2. Scrivi lo pseudocodice completo della soluzione.
3. Costruisci la trace table per un libro restituito con 3 giorni di ritardo, mostrando passo dopo passo il valore delle variabili.

---

## 2.3 Strutture di controllo: sequenza, selezione, iterazione

### Caso di studio: guidare un'auto

Di norma procediamo dritti lungo la strada (**sequenza**). Se incontriamo un semaforo, decidiamo se svoltare o proseguire in base al colore (**selezione**). Per cercare un parcheggio libero continuiamo a fare il giro dell'isolato finché non ne troviamo uno (**iterazione**).

Il **teorema di Böhm-Jacopini** dimostra che qualsiasi algoritmo può essere espresso combinando soltanto queste tre strutture.

![Le tre strutture di controllo: sequenza, selezione, iterazione](../immagini/cap02_tre_strutture.png)

### Definizioni chiave

* **Teorema di Böhm-Jacopini:** qualunque algoritmo può essere espresso usando solo sequenza, selezione e iterazione.
* **Sequenza:** esecuzione ordinata delle istruzioni, una dopo l'altra.
* **Selezione:** scelta del blocco di istruzioni da eseguire in base alla valutazione di un'espressione booleana.
* **Iterazione (ciclo):** ripetizione di un blocco di istruzioni finché una condizione resta soddisfatta.
* **Espressione logica (booleana):** espressione che vale soltanto VERO o FALSO.

### La selezione: espressioni logiche e operatori

Ogni selezione si basa su un'espressione logica, costruita con **operatori relazionali** (di confronto) ed eventualmente combinata con **operatori logici**.

| Operatore (pseudocodice) | In C | Significato |
|---|---|---|
| `>` | `>` | maggiore |
| `<` | `<` | minore |
| `≥`, `≤` | `>=`, `<=` | maggiore o uguale, minore o uguale |
| `=` | `==` | uguale |
| `≠` | `!=` | diverso |
| `and` | `&&` | AND: vero solo se entrambe le condizioni sono vere |
| `or` | `\|\|` | OR: vero se almeno una condizione è vera |
| `!` | `!` | NOT: inverte il valore di verità |

**Tavola di verità di AND e OR** (con A e B condizioni booleane):

| A | B | A and B | A or B |
|---|---|---|---|
| V | V | V | V |
| V | F | F | V |
| F | V | F | V |
| F | F | F | F |

Esempio: un candidato è ammesso a un concorso se ha *almeno 18 anni* **E** possiede la *cittadinanza richiesta*. Entrambe le condizioni devono essere vere (`and`): basta che una sia falsa perché l'ammissione sia negata.

### La selezione annidata

Quando i casi da distinguere sono più di due, si annidano più selezioni, o si usano più rami `else if` in cascata. Esempio: classificazione di un voto.

![Flowchart: classificazione di un voto con selezioni annidate](../immagini/cap02_flow_voto.png)

Più i rami annidati aumentano, più cresce il rischio di **condizioni ridondanti o contraddittorie**: dimenticare un caso, o scrivere condizioni che non possono mai essere vere nello stesso ramo. Va sempre verificato che tutti i casi possibili siano coperti **una e una sola volta**, controllando in particolare i valori ai confini (qui: 6 e 8).

### Le tre varianti dell'iterazione

1. **Pre-condizionata (`while`):** la condizione viene valutata **prima** del corpo (0 o più esecuzioni).
2. **Post-condizionata (`do-while`):** la condizione viene valutata **dopo** il corpo (almeno 1 esecuzione garantita).
3. **Definita (`for`):** si usa quando il numero di ripetizioni è **noto a priori**.

Nello pseudocodice di riferimento tutti i cicli si scrivono con `while … do … end while`; le altre due varianti compaiono nel linguaggio C (capitoli successivi) e si possono sempre ricondurre a un `while`.

![Flowchart dei cicli while e do-while](../immagini/cap02_flow_while_dowhile.png)

**Caso limite dei cicli:** un `while` la cui condizione è falsa fin dall'inizio non esegue il corpo nemmeno una volta (zero iterazioni): è corretto, ma va previsto. Un `do-while` esegue sempre il corpo almeno una volta.

### Esempio: validazione dell'input

In pseudocodice si usa il `while`, leggendo il voto prima del ciclo e di nuovo al suo interno:

```text
variable voto: integer

output "Inserisci un voto valido (1-10): "
input voto
while voto < 1 or voto > 10 do
    output "Voto non valido, riprova: "
    input voto
end while
```

Lo stesso algoritmo come flowchart: la lettura compare due volte, una prima del ciclo e una dentro.

![Flowchart: validazione dell'input con lettura prima del ciclo e dentro il ciclo](../immagini/cap02_flow_validazione.png)

In C il ciclo post-condizionato permette di scrivere la lettura una sola volta:

```c
int voto;
do {
    printf("Inserisci un voto valido (1-10): ");
    scanf("%d", &voto);
} while (voto < 1 || voto > 10);
```

La richiesta si ripete finché il voto non è valido; serve almeno una lettura, quindi il ciclo post-condizionato è la scelta naturale in C.

### Controesempio: ciclo infinito

```text
variable i: integer

i ← 1
while i ≤ 10 do
    output i
end while
```

**Errore:** manca l'incremento `i ← i + 1` dentro il ciclo. La condizione `i ≤ 10` resta sempre vera: l'algoritmo viola la proprietà di **finitezza**.

### Esercizio 2.3 — Selezione e iterazione insieme

Un termostato intelligente deve accendere il riscaldamento se la temperatura è sotto i 18 °C **e** in casa è rilevata la presenza di qualcuno; deve inoltre continuare a controllare la temperatura ogni 10 minuti finché il riscaldamento resta acceso.

1. Scrivi la condizione di accensione con operatori relazionali e logici e costruisci la sua tavola di verità.
2. Quale delle tre varianti di iterazione è più adatta al controllo ripetuto ogni 10 minuti? Motiva la scelta.
3. Rappresenta la soluzione con un flowchart che integri selezione e iterazione.
4. Individua un caso limite (es. nessuno è mai in casa, oppure la temperatura è esattamente 18 °C) e spiega come va gestito.

## Domande di comprensione

1. Che cos'è un tipo di dato e quali vincoli impone a una variabile? Elenca i tipi primitivi del C e cosa può contenere ciascuno.
2. Qual è la differenza tra l'uguaglianza matematica e l'assegnamento? Cosa accade nella RAM quando si esegue `x ← x + 5` (in C: `x = x + 5;`)?
3. Differenza tra variabile e costante: fai un esempio in cui una costante è indispensabile.
4. Quali sono i blocchi principali di un flowchart e che funzione ha ciascuno? Qual è la regola sulle frecce che escono da un rombo?
5. A cosa serve una trace table e che vantaggi dà lo pseudocodice rispetto a un diagramma a blocchi? In che modo il top-down aiuta a gestire un problema complesso?
6. Descrivi le funzionalità principali di Flowgorithm e spiega in che modo aiuta a comprendere il concetto di debugging.
7. Che cosa enuncia il teorema di Böhm-Jacopini? Qual è la differenza tra `while` e `do-while`, quando si preferisce `for`, e come si previene un ciclo infinito?
8. Scrivi in pseudocodice una selezione annidata che distingua tre intervalli di temperatura (es. freddo, mite, caldo) e indica quali valori ai confini devi controllare con particolare attenzione.

