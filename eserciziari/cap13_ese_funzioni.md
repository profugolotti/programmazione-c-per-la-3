# ESERCIZIARIO DI INFORMATICA — Funzioni proprie

**Indirizzo:** ITIS Informatica e Telecomunicazioni · **Classe:** Terza (3ª) · **Capitolo:** 13 Funzioni proprie

*Palestra di lavoro: una funzione si prova da sola, con i suoi casi limite, prima di essere usata nel programma. Scrivi il prototipo prima di scrivere il corpo.*

## Regole di lavoro

* Compila con `gcc -Wall -Wextra -std=c11 -D__USE_MINGW_ANSI_STDIO nome.c -o nome.exe`: **zero avvisi**.
* Il `main` racconta che cosa si fa, le funzioni dicono come: scrivi i **prototipi in cima** e il `main` per primo.
* Nessun messaggio di richiesta: leggi con `scanf` nell'ordine indicato e stampa **esattamente** il formato richiesto. Fanno eccezione i problemi che lo dicono (P13.07, P13.08, P13.18).
* Sono disponibili tutti gli strumenti visti finora, comprese le funzioni del Capitolo 12. **Non** si usano array.
* Quando il risultato dipende da `rand()` e dall'ora, l'output della traccia è un **esempio di output**: il tuo sarà diverso.
* Le funzioni di lettura e di stampa non vanno nel mezzo delle funzioni di calcolo: una funzione fa **una** cosa.

---

# CAPITOLO 13 — Funzioni proprie

## Sezione A — Problemi

### P13.01 · [CARTA]

**Chiamate valide o no?** Con questi prototipi:

```c
int somma(int a, int b);
double media(double a, double b);
void stampa(int n);
```

per ciascuna delle otto istruzioni scrivi se è **corretta**; se lo è, quale valore o effetto ha, se no che cosa segnala il compilatore. Poi verifica compilando.

1. `x = somma(3, 4);`
2. `x = somma(3.7, 4);`
3. `x = somma(3);`
4. `x = somma(1, 2, 3);`
5. `y = media(5, 8);` (con `y` di tipo `double`)
6. `x = stampa(5);`
7. `printf("%d\n", media(2, 4));`
8. `stampa(somma(2, 3));`

Quali di queste sono errori e quali solo **avvisi**? Quali compilano senza segnalare niente, ma fanno qualcosa di diverso da quello che ci si aspetta?

### P13.02

**La media di tre voti.** Scrivi la funzione `double media(int a, int b, int c)` e usala nel `main`. Attenzione al tipo della divisione.

**Input:** tre interi, separati da spazio.

**Output:** una riga con la media a due decimali.

```text
INPUT
6 7 9
OUTPUT
Media: 7.33
```

Prova con `7 7 7` e con `10 9 10`. Che cosa succederebbe con `(a + b + c) / 3` (tutti interi)?

### P13.03

**Il maggiore di tre.** Un negozio confronta tre prezzi. Scrivi `int massimo(int a, int b)` e trova il maggiore di tre numeri **chiamandola due volte**, senza scrivere nuovi `if`: la composizione `massimo(a, massimo(b, c))`.

**Input:** tre interi.

**Output:** una riga.

```text
INPUT
12 35 20
OUTPUT
Il maggiore e' 35
```

Prova anche con tre numeri uguali e con numeri negativi. Come ricavi con la stessa funzione il **minore** di tre? (Suggerimento: serve una seconda funzione.)

### P13.04

**Il convertitore.** Una stazione meteo registra temperature in gradi Celsius. Scrivi `double celsius_in_fahrenheit(double c)` (la formula è `c * 9 / 5 + 32`) e stampa una tabella di conversione da un minimo a un massimo con un certo passo.

**Input:** tre reali: `minimo massimo passo`.

**Output:** una riga per valore, nel formato dell'esempio.

```text
INPUT
0 30 10
OUTPUT
0.0 C = 32.0 F
10.0 C = 50.0 F
20.0 C = 68.0 F
30.0 C = 86.0 F
```

Che cosa succede con un passo uguale a zero? Che cosa si può dire sull'uso di un ciclo `for` con una variabile `double`?

### P13.05

**Il dado, con le funzioni.** Riprendi il lancio del dado del Problema P12.03. Scrivi `int lancia_dado(void)` che restituisce un numero da 1 a 6 (con `rand()`), e un `main` che lancia il dado `N` volte e conta quante volte esce il 6 e la media dei lanci. Chiama `srand()` **una sola volta**, nel `main`.

**Input:** un intero `N`.

**Output:** due righe.

```text
INPUT
600
OUTPUT
Sei: 120 volte
Media: 3.48
```

Il numero di sei e la media si avvicinano ai valori attesi (circa un sesto di `N` e 3,5)? Perché `srand()` non può stare dentro `lancia_dado`?

### P13.06 · [CARTA]

**La pila a mano.** Un programma ha queste funzioni:

```c
int succ(int x) {
    return x + 1;
}

int doppio_succ(int x) {
    return succ(x) * 2;
}

int totale(int x) {
    int p, s;

    p = doppio_succ(x);
    s = succ(x);
    return p + s;
}
```

Il `main` chiama `totale(3)`.

1. Elenca **in ordine** tutte le chiamate e i ritorni, con i valori restituiti. Qual è il risultato?
2. Disegna la pila nel momento in cui `succ(3)` sta per restituire il suo valore **nella prima** chiamata: quali RDA ci sono e che cosa contengono?
3. Quanti RDA di `succ` vengono creati in tutto? Qual è il **massimo** numero di RDA presenti contemporaneamente, `main` compreso?
4. Perché le due istruzioni `p = …;` e `s = …;` sono separate, e non è scritto `return doppio_succ(x) + succ(x);`? (Suggerimento: leggi di nuovo che cosa dice il C sull'ordine di valutazione.)
5. Con il modello di calcolo dell'RDA (`int` 4 byte, indirizzo di ritorno 8 byte) calcola la dimensione dell'RDA di `succ`, `doppio_succ` e `totale`, indicando i singoli termini. Quanti byte occupa la pila nel momento del punto 2, se l'RDA del `main` è di 16 byte?

### P13.07

**I primi gemelli, con le funzioni.** Riprendi il Problema P11.40, con gli stessi input e output (richiesta del limite validata con un `do … while`, coppie di primi gemelli, totale). Questa volta scrivi **una sola** funzione `int e_primo(int n)` e usala per `p` e per `p + 2`.

```text
INPUT
3
20
OUTPUT
Inserisci il limite N (> 3): Valore non valido.
Inserisci il limite N (> 3): Coppie di primi gemelli minori di 20:
(3, 5)
(5, 7)
(11, 13)
(17, 19)
Totale coppie trovate: 4
```

Verifica che per `N = 100` le coppie siano 8. Quante righe di codice hai risparmiato rispetto alla versione del Capitolo 11? Dove trovi il controllo `n < 2`?

### P13.08

**La morra cinese, con le funzioni.** Riprendi il Problema P12.13 (stessi input e output, con i messaggi). Scrivi due funzioni: `int mossa_computer(void)`, che estrae una mossa da 0 a 2, e `int esito(int utente, int computer)`, che restituisce 0 per il pareggio, 1 se vince l'utente e -1 se vince il computer. Il `main` conta i punti e decide il vincitore finale.

Come scrivi `esito` con **una sola espressione aritmetica** invece di nove casi? Quali sono i casi limite da provare (mosse uguali, mossa non valida)? Dove va controllata la mossa dell'utente: nel `main` o in `esito`?

### P13.09

**Il cifrario, con le funzioni.** Riprendi il Problema P12.15 (stessi input e output). Scrivi `int cifra(int c, int k)`, che restituisce il carattere cifrato: sposta di `k` posizioni le lettere (mantenendo maiuscole e minuscole) e lascia uguali gli altri caratteri. Il `main` legge la chiave, poi la riga con `getchar`, e chiama `cifra` per ogni carattere.

```text
INPUT
3
Ciao, Mondo!
OUTPUT
Fldr, Prqgr!
```

Per decifrare basta chiamare la stessa funzione con un `k` diverso: quale? Prova con `k = 26` e con `k = 29`.

### P13.10

**Su e giù.** Scrivi due funzioni ricorsive: `su(n)` stampa i numeri da 1 a `n` e `giu(n)` li stampa da `n` a 1, separati da spazio. Le due funzioni hanno la stessa struttura e differiscono **solo per la posizione della `printf`**.

**Input:** un intero `n`.

**Output:** due righe.

```text
INPUT
5
OUTPUT
1 2 3 4 5
5 4 3 2 1
```

Qual è il caso base? Che cosa stampano le funzioni con `n = 0` e con `n` negativo? Perché in una delle due funzioni i numeri escono **in ordine inverso** rispetto a quello delle chiamate?

### P13.11

**Cifre ricorsive.** Un magazzino codifica i prodotti con numeri interi. Scrivi `int conta_pari(int n)`, che restituisce quante cifre **pari** ha `n` (lo 0 conta come cifra pari), e `int prodotto_cifre(int n)`, che restituisce il prodotto delle cifre **diverse da zero** di `n`, entrambe **ricorsive**.

**Input:** due interi: `N` e `M`.

**Output:** due righe.

```text
INPUT
2026 1234
OUTPUT
Cifre pari: 4
Prodotto: 24
```

Prova anche con `7 100` (0 cifre pari, prodotto 1) e con `0 305` (1 cifra pari, prodotto 15). Qual è il caso base di ciascuna? Perché nel prodotto si saltano le cifre uguali a zero? Confronta con `somma_cifre` della dispensa: che cosa cambia nel passo ricorsivo?

### P13.12

**Potenza e MCD ricorsivi.** Scrivi `int potenza(int base, int esp)` e `int mcd(int a, int b)` ricorsive (l'MCD con l'algoritmo di Euclide, sezione 11.9). La funzione `mcd` stampa, a ogni chiamata, la riga `mcd(a, b)`: così si vede la **discesa**.

**Input:** quattro interi: `base esp a b`.

**Output:** la potenza, le righe stampate da `mcd` e il risultato.

```text
INPUT
2 10 84 36
OUTPUT
2^10 = 1024
mcd(84, 36)
mcd(36, 12)
mcd(12, 0)
MCD = 12
```

Prova con `a < b` (per esempio `36 84`): che cosa fa la prima chiamata? Quante chiamate servono per `mcd(1000, 3)`? Quanto vale `potenza(2, 31)` con un `int`?

### P13.13 · [CARTA]

**Dove vive ogni variabile.** Prevedi l'output del programma e rispondi alle domande **senza compilare**; poi verifica.

```c
#include <stdio.h>

int livello = 0;

void scendi(int n) {
    static int chiamate = 0;
    int livello = n * 10;

    chiamate++;
    if (n > 0)
        scendi(n - 1);
    printf("n=%d livello=%d chiamate=%d\n", n, livello, chiamate);
}

int main(void) {
    scendi(2);
    printf("%d\n", livello);
    return 0;
}
```

1. Che cosa stampa? In quale ordine escono le tre righe e perché?
2. Quante variabili di nome `livello` ci sono? Per ciascuna scrivi dove è visibile e quando nasce e muore. Quale `livello` stampa l'ultima riga del `main`?
3. Perché `chiamate` vale 3 in **tutte** e tre le righe, mentre `livello` è diverso in ciascuna? (Disegna la pila nel momento di massima profondità.)
4. Che cosa segnala il compilatore con `-Wshadow`? Come cambierebbe l'output se `chiamate` non fosse `static`?
5. Riassumi in una tabella con le colonne **variabile**, **valore**, **visibilità** e **tempo di vita** (*life-time*) tutte le variabili del programma, parametro `n` compreso. Quali sono automatiche e quali statiche? Quale variabile è mascherata, e dove?

### P13.14 · [CARTA]

**Quanto pesa la pila.** Usa il modello di computer a 64 bit: `char` 1 byte, `int` 4, `double` e `long long` 8, ogni indirizzo (puntatore o indirizzo di ritorno) 8. Un programma di cassa contiene queste funzioni:

```c
void stampa_cornice(char simbolo, int larghezza) {
    int i;

    for (i = 0; i < larghezza; i++)
        putchar(simbolo);
    putchar('\n');
}

double sconto(double prezzo, int percentuale) {
    double risultato;

    risultato = prezzo * percentuale / 100;
    return risultato;
}

void minmax(int a, int b, int *min, int *max) {
    *min = a < b ? a : b;
    *max = a < b ? b : a;
}

long long cubo(int n) {
    long long c;

    c = (long long)n * n * n;
    return c;
}
```

1. Calcola la dimensione dell'RDA di ciascuna funzione, indicando i singoli termini (parametri, variabili locali, valore di ritorno, indirizzo di ritorno). Quali sono procedure e quali funzioni? Che cosa cambia nel calcolo?
2. Perché in `minmax` i parametri `min` e `max` occupano 8 byte ciascuno, anche se puntano a un `int` di 4 byte? Quanto varrebbero `sizeof(char *)` e `sizeof(double *)`?
3. Ricalcola l'RDA di `minmax` su un computer a 32 bit, dove gli indirizzi occupano 4 byte.
4. La funzione ricorsiva `somma_cifre` della dispensa ha un parametro `int` e restituisce un `int`. Quanti byte occupano i suoi RDA nel momento di massima profondità con `somma_cifre(2026)`? E con un numero di 9 cifre?
5. Il compilatore conosce la dimensione di questi RDA prima di eseguire il programma? Che cosa, invece, si sa solo durante l'esecuzione?

### P13.15

**Ordina tre numeri.** Un cronometro registra tre tempi di una gara. Scrivi `void ordina2(int *x, int *y)`, che scambia i due valori **solo se** il primo è maggiore del secondo, e ordina tre numeri chiamandola **tre volte** con gli indirizzi giusti.

**Input:** tre interi.

**Output:** una riga.

```text
INPUT
9 4 7
OUTPUT
Ordinati: 4 7 9
```

Prova con `1 5 5`, con numeri già ordinati e in ordine inverso. In quale ordine vanno le tre chiamate (coppie `a b`, `b c`, `a b`) e perché basta una chiamata in più rispetto a due?

### P13.16

**Dal decimale a una base qualsiasi.** Scrivi la funzione ricorsiva `void stampa_base(unsigned int n, unsigned int b)` che stampa `n` nella base `b` (da 2 a 16), con le cifre da `0` a `9` e da `A` a `F`. Estende il Problema P11.14, ma senza capovolgere le cifre: la ricorsione le stampa **nell'ordine giusto**.

**Input:** `n b`, separati da spazio.

**Output:** una riga.

```text
INPUT
500 16
OUTPUT
1F4
```

Prova con `13 2` (`1101`), `64 8` (`100`) e `0 2`. Dove si stampa la cifra: prima o dopo la chiamata ricorsiva? Perché?

### P13.17

**La riga al contrario.** Scrivi `int inverti(void)`: legge una riga carattere per carattere con `getchar` e la stampa **al contrario con le lettere maiuscole** (con `toupper`), senza array. La funzione restituisce anche il **numero di caratteri** letti: nel `main` si stampa dopo la riga invertita.

**Input:** una riga di testo.

**Output:** due righe.

```text
INPUT
Corsa 5 km
OUTPUT
MK 5 ASROC
Caratteri: 10
```

Che cosa succede con la riga vuota? Perché il controllo della fine dell'input non può essere solo `c != '\n'`? Quanti RDA ci sono nel momento di massima profondità con `arco`?

### P13.18

**I tagli della banconota.** Un bancomat eroga importi multipli di 5 euro tra 5 e 500. Scrivi `void leggi_intervallo(int *n, int min, int max)`, che stampa `Importo (min-max): `, legge un intero e lo rilegge, con il messaggio `Valore non valido.`, finché non è nell'intervallo e multiplo di 5; e `void tagli(int importo, int *b50, int *b20, int *b10, int *b5)`, che calcola quante banconote da 50, 20, 10 e 5 servono (con il **minor numero** di banconote).

**Input:** una o più righe con un importo.

**Output:** i messaggi di lettura e le quattro righe dei tagli.

```text
INPUT
700
123
125
OUTPUT
Importo (5-500): Valore non valido.
Importo (5-500): Valore non valido.
Importo (5-500): 50: 2
20: 1
10: 0
5: 1
```

Prova con `5` e con `495` (`50: 9`, `20: 2`, `10: 0`, `5: 1`). Quali parametri di `tagli` sono di ingresso e quali di uscita? Perché `leggi_intervallo` riceve `int *n` e non un `int`?

### P13.19

**La Torre di Hanoi.** Scrivi `void hanoi(int n, int da, int a, int via)`, che stampa le mosse per spostare `n` dischi dal perno `da` al perno `a`, e `int mosse(int n)`, che **restituisce** il numero di mosse con la relazione `M(n) = 2 · M(n - 1) + 1`. Il `main` legge `n`, chiama `hanoi(n, 1, 2, 3)` e stampa il totale.

**Input:** un intero `n`.

**Output:** una riga per mossa e il totale.

```text
INPUT
2
OUTPUT
disco 1: perno 1 -> perno 3
disco 2: perno 1 -> perno 2
disco 1: perno 3 -> perno 2
Mosse: 3
```

Prova con `n = 3` (7 mosse) e `n = 4` (15). Se ogni mossa durasse un secondo, quanto servirebbe per `n = 30`? E per `n = 64`? Da quale `n` in poi `mosse(n)` non entra più in un `int`?

### P13.20

**Due successioni che si inseguono.** Il matematico Douglas Hofstadter ha definito due successioni, `F` e `M`, ciascuna con l'aiuto dell'altra:

* `F(0) = 1` e `M(0) = 0`;
* per `n > 0`: `F(n) = n - M(F(n - 1))` e `M(n) = n - F(M(n - 1))`.

Scrivi le due funzioni ricorsive `int f(int n)` e `int m(int n)`, traducendo le formule, e un `main` che stampa i valori da 0 a `n`.

**Input:** un intero `n` (da 0 a 20).

**Output:** due righe.

```text
INPUT
10
OUTPUT
F: 1 1 2 2 3 3 4 5 5 6 6
M: 0 0 1 2 2 3 4 4 5 6 6
```

Qual è il caso base di ciascuna funzione? Perché qui i **prototipi** sono indispensabili, comunque si ordinino le definizioni? Questa ricorsione è diretta o indiretta (mutua)? Calcola a mano `F(2)` scrivendo la catena delle chiamate.

### P13.21

**Fibonacci contato.** Scrivi `fib_g(n)`, la versione ricorsiva di Fibonacci con un **contatore globale** delle chiamate, e `fib_p(n, chiamate)`, che lo conta con un **parametro puntatore** (`long long *chiamate`). Stampa, per lo stesso `n`, il valore e il numero di chiamate calcolato nei due modi.

**Input:** un intero `n`.

**Output:** due righe.

```text
INPUT
10
OUTPUT
Globale: fib(10) = 55, chiamate = 109
Puntatore: fib(10) = 55, chiamate = 109
```

Prova con `20` (6765 e 13 529 chiamate). Quale delle due versioni riusi in un altro programma senza portarti dietro una variabile? Perché un contatore `static` dentro `fib` non basterebbe a fornire il valore al `main`? Elenca i modi in cui `fib_g` e `fib_p` comunicano con il `main` (parametro per valore, valore di ritorno, parametro per indirizzo, variabile globale), con un pro e un contro per ciascuno.

### P13.22 · [LAB]

**La libreria `mialib`.** Costruisci una piccola libreria personale e un programma che la usa.

1. Scrivi `mialib.h` (con la **guardia di inclusione**) e `mialib.c` con almeno cinque funzioni scelte tra quelle dei problemi precedenti: per esempio `e_primo`, `mcd`, `leggi_intervallo`, `somma_cifre`, `stampa_base`. Le funzioni di servizio sono `static`. Documenta nell'header ogni funzione con un commento (che cosa fa, che cosa riceve, che cosa restituisce).
2. In un terzo file, `main.c`, scrivi un **menu** che permette di scegliere una funzione, leggerne i dati e stamparne il risultato, e ripropone il menu finché si sceglie `0`.
3. Compila in **tre modi** e annota i comandi: un solo comando `gcc` con tutti i `.c`; con `-c` e poi il collegamento; con una libreria `libmialib.a` creata con `ar` e usata con `-L` e `-l`. Quali file vanno ricompilati se cambi solo `main.c`? E se cambi `mialib.c`?
4. Provoca di proposito **tre errori** e leggi i messaggi: togli la guardia e includi due volte l'header; dimentica `mialib.c` nel comando; metti `-lmialib` prima di `main.c`. Che cosa dice ciascun messaggio e che cosa significa?
5. Che cosa è meglio mettere nell'header e che cosa no? Perché non si include mai `mialib.c`?

---

## Sezione B — Quesiti di verifica

### Q13.01 · Completa

*Banca di parole:* prototipo, definizione, chiamata, parametri formali, argomenti, `void`, `return`, corpo.

Il ____ (1) dice com'è fatta una funzione e finisce con `;`; la ____ (2) contiene il ____ (3) tra graffe. Nella ____ (4) `somma(x, y)` i valori `x` e `y` sono gli ____ (5), mentre nella definizione `int somma(int a, int b)` le variabili `a` e `b` sono i ____ (6). Una funzione che non restituisce nessun valore ha tipo ____ (7); per consegnare un risultato si usa ____ (8).

### Q13.02 · Completa

*Banca di parole:* copia, indirizzo, valore, `&`, `*`, originale, modificare, riferimento, alias.

Con il passaggio per ____ (1) la funzione riceve una ____ (2) dell'argomento e non può ____ (3) la variabile ____ (4) del chiamante. Per poterlo fare si passa l'____ (5) della variabile: nella chiamata si scrive l'operatore ____ (6) e nella funzione si accede con l'operatore ____ (7). Molti testi chiamano questa tecnica anche passaggio per ____ (8).

### Q13.03 · Completa

*Banca di parole:* procedura, funzione, intestazione, invocazione, firma, chiamante, chiamato, mascheramento, *scope*, *life-time*, automatiche, statica, globale, riuso, velocità, manutenzione.

Un sottoprogramma che restituisce un valore è una ____ (1); uno che non restituisce niente (in C, una funzione `void`) è una ____ (2). La prima riga della definizione è l'____ (3); il prototipo si chiama anche ____ (4) della funzione. La messa in esecuzione di una funzione si chiama chiamata o ____ (5), e il blocco di codice da cui parte è il ____ (6). La parte di programma in cui un nome è visibile è lo ____ (7), il periodo in cui la variabile esiste è il ____ (8). Le variabili locali, che nascono e muoiono con la chiamata, si dicono ____ (9); una locale dichiarata `static` è una variabile ____ (10). Se una locale ha lo stesso nome di una globale si ha il ____ (11). Le funzioni favoriscono il ____ (12) del codice e la sua ____ (13), ma non ne aumentano la ____ (14).

### Q13.04 · Completa

*Banca di parole:* segmenti, codice, dati, heap, pila, LIFO, FIFO, record di attivazione, valore di ritorno, indirizzo di ritorno, compilazione, esecuzione, coda.

La memoria di un programma è divisa in ____ (1). Le istruzioni compilate stanno nel segmento del ____ (2) (*text*), le variabili globali e `static` in quello dei ____ (3), le variabili dinamiche nello ____ (4). A ogni chiamata nella ____ (5) si crea un ____ (6), che contiene i parametri, le variabili locali, il ____ (7) e l'____ (8). La pila segue la logica ____ (9): l'ultimo arrivato è il primo a uscire; il contrario, ____ (10), è la logica della ____ (11). La dimensione di un RDA si conosce già in ____ (12).

### Q13.05 · Completa

*Banca di parole:* `n <= 1`, `n == 5`, `1`, `0`, `n * fattoriale(n - 1)`, `fattoriale(n) * n`, `n * fattoriale(n)`.

```c
int fattoriale(int n) {
    if (____ (1))
        return ____ (2);
    return ____ (3);
}
```

### Q13.06 · Cosa stampa

```c
int classifica(int n) {
    if (n < 0)
        return -1;
    if (n == 0)
        return 0;
    if (n % 2 == 0)
        return 2;
    return 1;
}
```

Che cosa stampa `printf("%d %d %d %d\n", classifica(-5), classifica(0), classifica(8), classifica(7));`? Quante istruzioni `return` vengono eseguite in ciascuna chiamata?

### Q13.07 · Cosa stampa

```c
#include <stdio.h>

int aggiorna(int punti, int bonus) {
    punti = punti + bonus;
    bonus = bonus * 2;
    return punti;
}

int main(void) {
    int p = 10, b = 3, r;

    r = aggiorna(p, b);
    printf("%d %d %d\n", p, b, r);
    return 0;
}
```

Spiega, con le parole «copia» e «valore restituito», perché `p` e `b` non cambiano e `r` sì. Dove vengono modificati `punti` e `bonus`?

### Q13.08 · Cosa stampa

```c
int g = 10;

void prova(void) {
    static int s = 0;
    int g = 1;

    s += g;
    printf("%d %d\n", s, g);
}
```

Che cosa stampa il programma che chiama `prova();` due volte e poi stampa `g` nel `main`? Quale `g` è visibile in `prova` e quale nel `main`?

### Q13.09 · Cosa stampa

```c
int a = 4, b = 9;
int *p = &a, *q = &b;

*p += *q;
q = p;
*q -= 3;
printf("%d %d\n", a, b);
```

Disegna le variabili e i puntatori dopo ogni istruzione.

### Q13.10 · Cosa stampa

```c
void f(int n) {
    if (n > 0) {
        printf("%d ", n);
        f(n - 2);
        printf("%d ", n);
    }
}
```

Che cosa stampa `f(5)`? E `f(4)`? Quante volte viene eseguita la funzione in ciascun caso?

### Q13.11 · Cosa stampa

```c
void ping(int n);
void pong(int n);

void ping(int n) {
    if (n <= 0)
        return;
    printf("ping %d ", n);
    pong(n - 1);
}

void pong(int n) {
    if (n <= 0)
        return;
    ping(n - 2);
    printf("pong %d ", n);
}
```

Che cosa stampa `ping(6)`? E `ping(5)`? Scrivi la catena delle chiamate. Perché, con `ping(6)`, `pong 2` esce prima di `pong 5`? Che cosa succede se si tolgono i due prototipi?

### Q13.12 · Trova l'errore

Il programma non compila. Trova i due errori, scrivi che cosa segnala il compilatore e correggili. Attenzione: il compilatore stampa **tre** messaggi, perché uno dei due errori ne provoca un secondo.

```c
#include <stdio.h>

int volume(int lato, int altezza);
void stampa_volume(int v);

int main(void) {
    stampa_volume(volume(3, 5));
    return 0;
}

double volume(int lato, int altezza) {
    return lato * lato * altezza;
}

void stampa_volume(int) {
    printf("Volume: %d\n", v);
}
```

Perché nel prototipo `void stampa_volume(int);` si potrebbe omettere il nome del parametro e nella definizione no?

### Q13.13 · Trova l'errore

La funzione dovrebbe restituire la somma `1 + 2 + … + n`, ma con certi valori il programma si ferma con un errore e senza stampare niente.

```c
int somma_fino(int n) {
    if (n == 0)
        return 0;
    return n + somma_fino(n - 1);
}
```

Con quale valore di `n`? Perché? Come la correggi e che cosa ci dice questo sul **caso base**?

### Q13.14 · Trova l'errore

La funzione dovrebbe restituire quoziente e resto, ma il `main` stampa sempre `0 0`. Spiega perché e correggi.

```c
void dividi(int a, int b, int *q, int *r) {
    q = a / b;
    r = a % b;
}
```

Che cosa segnala il compilatore?

### Q13.15 · Rispondi in una frase

Che differenza c'è tra `#define MAX 10`, `x = MAX + 1;` e `int doppio(int n) { return 2 * n; }`?

**Parole da usare:** direttiva · preprocessore · istruzione · funzione

### Q13.16 · Rispondi in una frase

Che cosa succede nella pila quando una funzione viene chiamata e quando termina?

**Parole da usare:** RDA · chiamata · ritorno · variabili locali

### Q13.17 · Rispondi in una frase

Perché un header ha una guardia di inclusione e non deve contenere la definizione delle funzioni?

**Parole da usare:** doppia · definizione · prototipo · linker
