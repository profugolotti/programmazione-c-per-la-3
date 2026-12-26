# ESERCIZIARIO DI INFORMATICA — Iterazione in C

**Indirizzo:** ITIS Informatica e Telecomunicazioni · **Classe:** Terza (3ª) · **Capitolo:** 11 Iterazione in C

*Palestra di lavoro: controlla sempre i risultati eseguendo il codice e, se qualcosa non torna, cerca di capire **perché** prima di passare oltre.*

## Regole di lavoro

* Compila con `gcc -Wall -Wextra -std=c11 -D__USE_MINGW_ANSI_STDIO nome.c -o nome.exe`: **zero avvisi**.
* Nessun messaggio di richiesta: leggi con `scanf` nell'ordine indicato e stampa **esattamente** il formato richiesto.
* Sono disponibili tutti gli strumenti visti finora.
* Negli esercizi sull'*overflow* conta osservare **che cosa succede davvero** quando un tipo non basta più, non ottenere un valore "giusto".

---

# CAPITOLO 11 — Iterazione in C

## Sezione A — Problemi

### P11.01 · [CARTA]

**Trace table.** Costruisci la trace table (colonne `i`, `somma`) di questo ciclo, riga per riga, fino all'uscita:

```c
int i, somma = 0;
for (i = 1; i <= 6; i++) {
    somma += i;
}
```

Quante righe ha la tabella? Qual è il valore finale di `somma`?

### P11.02

**L'allenamento che cresce.** Un atleta decide di correre 1 km il primo giorno, 2 km il secondo, e così via, aumentando di 1 km al giorno per N giorni. Scrivi **due versioni** del programma che calcola i km totali: una con `for`, una con `while`. Devono dare lo stesso risultato.

**Input:** un intero N (numero di giorni).

**Output:** una riga con il totale.

```text
INPUT
10
OUTPUT
Totale: 55 km
```

### P11.03

**La serie armonica.** Scrivi un programma che calcola $1 + 1/2 + 1/3 + \ldots + 1/N$ con un ciclo, usando variabili `double`.

**Input:** un intero N.

**Output:** una riga con il risultato, sei decimali.

```text
INPUT
10
OUTPUT
Somma: 2.928968
```

Prova con N = 100 e N = 1000: la somma continua a crescere, ma sempre più lentamente. Al contrario della somma dei primi N interi, per questa serie non esiste una formula chiusa altrettanto semplice: qui il ciclo resta necessario.

### P11.04

**Il triangolo di asterischi.** Con due cicli annidati, stampa un triangolo di altezza N, con tanti asterischi quante la riga, separati da uno spazio.

**Input:** un intero N.

**Output:** come nell'esempio.

```text
INPUT
4
OUTPUT
*
* *
* * *
* * * *
```

Modifica il programma perché il triangolo sia **rovesciato** (la riga più lunga in alto).

### P11.05

**Il registro voti.** Leggi una sequenza di voti (interi da 1 a 10), terminata dalla sentinella `-1`, e calcola media e numero di voti insufficienti (sotto il 6).

**Input:** voti separati da spazio, terminati da `-1`.

**Output:** due righe come nell'esempio.

```text
INPUT
7 5 9 4 8 -1
OUTPUT
Media: 6.60
Insufficienti: 2
```

Che cosa stampa il programma se il primo valore letto è già `-1`? Gestiscilo senza dividere per zero.

### P11.06

**Il primo valore oltre soglia.** Leggi una sequenza di interi (anche negativi), terminata dalla sentinella `-9999`, e stampa il primo valore **non negativo** che supera una soglia data, ignorando (con `continue`) i valori negativi e interrompendo (con `break`) la ricerca appena trovato.

**Input:** una soglia, poi la sequenza terminata da `-9999`.

**Output:** il primo valore trovato, oppure `Nessuno` se non esiste.

```text
INPUT
50
-3 10 -7 62 90 -9999
OUTPUT
Trovato: 62
```

### P11.07

**Dal ciclo alla formula: quanto costa?** Riprendi il programma di P11.02 (versione `for`) e aggiungi, nello stesso programma, il calcolo dello stesso totale con la formula di Gauss $N \cdot (N+1)/2$. Stampa entrambi i risultati e verifica che coincidano per N = 10, N = 1000 e N = 1000000.

Poi completa questa tabella (puoi farlo a mano, non serve il programma):

| N | Iterazioni del ciclo | Operazioni della formula |
|---|---|---|
| 10 | | |
| 1 000 | | |
| 1 000 000 | | |

Quale delle due soluzioni ha **costo O(N)** e quale **costo O(1)**? Perché, in questo caso, conviene sempre la formula?

### P11.08

**Il numero palindromo.** Un numero è palindromo se si legge allo stesso modo da sinistra a destra e da destra a sinistra (per esempio 1221, oppure 7). Leggi un intero positivo e, usando un flag, stabilisci se è palindromo, costruendo il numero rovesciato con un ciclo (resto e divisione, come nella sezione 11.8 della dispensa) e confrontandolo con l'originale.

**Input:** un intero positivo.

**Output:** `Palindromo` oppure `Non palindromo`.

Che cosa succede con un numero che termina per 0, come 120? Il suo rovesciamento (021) è ancora un numero a tre cifre?

### P11.09

**La somma dei quadrati.** Scrivi un programma che calcola $1^2 + 2^2 + \ldots + N^2$ con un ciclo, poi con la formula $N(N+1)(2N+1)/6$.

**Input:** un intero N.

**Output:** due righe, come nell'esempio.

```text
INPUT
10
OUTPUT
Ciclo:   385
Formula: 385
```

Verifica anche con N = 20 (risultato atteso: 2870). Questa formula ha costo O(N) o O(1)? E il ciclo?

### P11.10

**Il fattoriale con un ciclo.** Riscrivi con un ciclo `for` l'espressione del Problema P9.11 (il prodotto dei primi N interi), così che N sia un dato letto da input e non un numero fisso di fattori scritti a mano.

**Input:** un intero N.

**Output:** una riga con N! calcolato in un `int`.

```text
INPUT
10
OUTPUT
10! = 3628800
```

1. Prova con N = 12 e con N = 13: a quale N il risultato stampato non è più quello vero (6227020800)? Con questo compilatore, per N = 13, che valore viene stampato?
2. Il Capitolo 8 ricorda che l'overflow di un tipo con segno non ha un comportamento garantito dallo standard: per questo il valore sbagliato può cambiare da un compilatore all'altro, anche se il programma è lo stesso.
3. Cambia il tipo dell'accumulatore in `unsigned long long` e lo specificatore in `%llu`: da quale N in su il risultato non entra più nemmeno in questo tipo? (Non serve arrivare a provarlo: un fattoriale cresce molto in fretta.)

### P11.11

**Da sequenza binaria a decimale.** Un sensore trasmette un numero come sequenza di caratteri `'0'` e `'1'`, letti uno alla volta con `getchar` fino all'a capo. Scrivi un programma che legge la sequenza e stampa il valore decimale corrispondente, costruendolo cifra per cifra (per ogni carattere letto, il numero diventa `numero * 2 + (c - '0')`).

**Input:** una sequenza di `0` e `1` terminata dall'a capo.

**Output:** il valore decimale.

```text
INPUT
101101
OUTPUT
45
```

Verifica anche con `110110` (deve dare 54) e con una sequenza di un solo carattere.

### P11.12

**I batteri che raddoppiano.** Una colonia di batteri raddoppia ogni ora, partendo da un solo batterio. Scrivi un programma che calcola, con un ciclo che moltiplica per 2 a ogni iterazione, quanti batteri ci sono dopo N ore.

**Input:** un intero N (ore).

**Output:** una riga con il conteggio, nel tipo che usi.

1. Con l'accumulatore dichiarato `int`, prova N = 30 e N = 31. A N = 31 il risultato vero (2 147 483 648) supera il massimo di un `int` **di una sola unità**: che valore stampa il tuo programma?
2. Cambia il tipo in `unsigned int` (specificatore `%u`): a che ora il conteggio "torna a zero"? Perché succede esattamente a quell'ora, e non prima né dopo?
3. Cambia il tipo in `unsigned long long` (specificatore `%llu`): verifica che a N = 63 il conteggio sia ancora corretto (9 223 372 036 854 775 808) e che a N = 64 torni a zero.
4. Scrivi in una frase, usando i tre casi, la differenza tra l'overflow di un tipo con segno e quello di un tipo senza segno.

### P11.13

**Il capitale con interesse composto.** Un capitale cresce del 5% ogni anno. Scrivi un programma che legge il capitale iniziale (reale) e il numero di anni, e calcola il capitale finale moltiplicandolo per 1,05 a ogni iterazione di un ciclo.

**Input:** capitale iniziale e anni, separati da spazio.

**Output:** una riga con il capitale finale, due decimali.

```text
INPUT
1000 10
OUTPUT
Capitale dopo 10 anni: 1628.89
```

Perché in questo caso, usando `double`, non c'è un vero "overflow" anche con molti anni (prova con 200 anni)? Che cosa succede invece alla **precisione** del risultato, rispetto all'overflow di un tipo intero?

### P11.14

**Dal decimale all'ottale e all'esadecimale.** Adatta il metodo delle divisioni successive della sezione 11.8 della dispensa (quello usato per il binario) per stampare un intero non negativo in **base 8**. Poi adattalo per la **base 16**: qui serve un problema in più, perché una cifra può valere da 0 a 15, e le cifre da 10 a 15 vanno rappresentate con le lettere `A`–`F`.

**Input:** un intero non negativo.

**Output:** due righe, ottale ed esadecimale.

```text
INPUT
500
OUTPUT
Ottale: 764
Esadecimale: 1F4
```

Verifica anche con `100` (ottale `144`) e con `4000` (esadecimale `FA0`).

### P11.15

**Quante password sono possibili?** Un sistema genera password lunghe L caratteri, scelti tra 62 simboli (lettere maiuscole, minuscole e cifre). Il numero di password possibili è $62^L$ (62 moltiplicato per sé stesso L volte). Scrivi un programma che calcola questo valore con un ciclo che moltiplica per 62 a ogni iterazione, usando un accumulatore `unsigned long long`.

**Input:** un intero L (lunghezza).

**Output:** una riga con il numero di password possibili.

```text
INPUT
8
OUTPUT
Password possibili: 218340105584896
```

1. Verifica che con L = 10 il risultato (839299365868340224) entra ancora in un `unsigned long long`.
2. Prova con L = 11: il valore vero (52036560683837093888) supera il massimo del tipo. Che cosa stampa il tuo programma? È un valore "a caso" o segue una regola precisa? (Suggerimento: confrontalo con il resto della divisione del valore vero per $2^{64}$.)
3. Una password di soli 10 caratteri richiede già un tipo a 64 bit solo per **contare** quante combinazioni esistono: che cosa suggerisce questo sulla sicurezza di una password più corta?

### P11.16

**Fibonacci e il suo limite.** La sequenza di Fibonacci è definita da $F(1) = 1$, $F(2) = 1$, $F(n) = F(n-1) + F(n-2)$. Scrivi un programma che calcola e stampa $F(N)$ con un ciclo (senza ricorsione: la vedremo nel Capitolo 13), usando due variabili che si aggiornano a ogni iterazione.

**Input:** un intero N (almeno 2).

**Output:** una riga con $F(N)$.

```text
INPUT
10
OUTPUT
F(10) = 55
```

1. Con l'accumulatore `int`, verifica che F(46) = 1836311903 è ancora corretto, ma F(47) non lo è più (il valore vero è 2971215073).
2. Cambia il tipo in `unsigned int`: ora F(47) risulta corretto. Fino a che punto? Verifica con F(48) (il valore vero è 4807526976).
3. A differenza del fattoriale e dei batteri, qui il valore vero di F(47) **entra** in un `unsigned int`, ma non in un `int`: la differenza tra i due tipi non è solo "quanto sono grandi", ma anche **come si dividono** l'intervallo di valori rappresentabili (Capitolo 8).

### P11.17 · [LAB]

**Il registro di produzione.** Un reparto registra, per ogni pezzo prodotto in un turno, il suo peso in grammi; la sequenza termina con la sentinella `0` (un pezzo non può pesare zero grammi). Il programma deve calcolare: il numero di pezzi, il peso totale, il peso medio, il peso massimo e la **produttoria** dei pesi (il prodotto di tutti i pesi, usato in un controllo di qualità che confronta il prodotto con un valore di riferimento).

1. Progetta i ruoli delle variabili (contatore, accumulatore della somma, accumulatore del prodotto, massimo provvisorio) prima di scrivere il codice.
2. Scegli il tipo dell'accumulatore del prodotto motivando la scelta nei commenti: anche con pesi ragionevoli (poche centinaia di grammi), quanti pezzi bastano perché il prodotto non entri più in un `int`? E in un `long long`?
3. Verifica il programma con almeno due sequenze, inclusa una che fa andare in overflow il tipo che hai scelto per il prodotto: descrivi, in un commento, cosa osservi.

## Sezione B — Quesiti di verifica

### Q11.01 · Completa

*Banca di parole:* inizializzazione, condizione, aggiornamento, corpo, almeno una, zero.

Un ciclo ben costruito ha tre ingredienti: la ____ (1) della variabile di controllo, la ____ (2) che decide se continuare, e l'____ (3) che la fa cambiare. Nel `do … while` il ____ (4) viene eseguito ____ (5) volta, anche se la condizione è falsa fin dall'inizio.

### Q11.02 · Completa

*Banca di parole:* O(1), O(N), formula, ciclo, costante, proporzionale.

Un ciclo che somma i numeri da 1 a N esegue un numero di passi ____ (1) a N: si dice che ha un costo ____ (2). Una ____ (3) chiusa come quella di Gauss richiede invece un numero ____ (4) di operazioni, indipendente da N: ha un costo ____ (5).

### Q11.03 · Completa

*Banca di parole:* `unsigned long long`, `%llu`, `int`, `%d`, `long long`.

Per un accumulatore che deve contenere numeri molto grandi e sempre non negativi, come il conteggio di una popolazione che raddoppia, il tipo più adatto è ____ (1), da stampare con lo specificatore ____ (2). Con il comando di compilazione raccomandato (opzione `-D__USE_MINGW_ANSI_STDIO`) questo specificatore funziona correttamente anche su Windows.

### Q11.04 · Cosa stampa

```c
int i, somma = 0;
for (i = 10; i > 0; i -= 3) {
    somma += i;
}
printf("%d %d\n", somma, i);
```

### Q11.05 · Cosa stampa

```c
int n = 5, fatt = 1;
while (n > 0) {
    fatt *= n;
    n--;
}
printf("%d\n", fatt);
```

### Q11.06 · Cosa stampa

```c
int i = 0, pari = 0, dispari = 0;
while (i < 10) {
    if (i % 2 == 0) {
        pari++;
    } else {
        dispari++;
    }
    i++;
}
printf("%d %d\n", pari, dispari);
```

### Q11.07 · Cosa stampa

```c
int tot = 0;
for (int i = 1; i <= 5; i++) {
    for (int j = 1; j <= i; j++) {
        tot++;
    }
}
printf("%d\n", tot);
```

### Q11.08 · Cosa stampa

```c
unsigned int x = 4294967295u;
x = x + 1;
printf("%u\n", x);
```

Collega il risultato a quanto osservato nel Problema P11.12.

### Q11.09 · Rispondi in una frase

Perché la somma dei primi N interi si può calcolare senza ciclo, mentre la serie armonica (P11.03) no?

**Parole da usare:** formula chiusa · costo · O(1) · O(N)

### Q11.10 · Rispondi in una frase

Che differenza c'è tra l'overflow di un `int` e quello di un `unsigned int`?

**Parole da usare:** garantito · comportamento · segno · zero

### Q11.11 · Rispondi in una frase

Perché, cercando quante iterazioni servono per un ciclo `for (i = a; i <= b; i++)`, non basta guardare solo `b`?

**Parole da usare:** valore iniziale · intervallo · numero di passi · estremi

### Q11.12 · Rispondi in una frase

In quale caso un flag dentro la condizione di un ciclo (come nell'esempio dei numeri primi della dispensa) rende il programma più efficiente di un ciclo che prova sempre tutti i tentativi?

**Parole da usare:** flag · interrompe · appena · inutili
