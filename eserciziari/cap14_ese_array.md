# ESERCIZIARIO DI INFORMATICA — Array monodimensionali

**Indirizzo:** ITIS Informatica e Telecomunicazioni · **Classe:** Terza (3ª) · **Capitolo:** 14 Array monodimensionali

*Palestra di lavoro: prima di scrivere un ciclo su un array, scrivi il primo e l'ultimo indice che userà, e controlla che siano tra 0 e N − 1.*

## Regole di lavoro

* Compila con `gcc -Wall -Wextra -std=c11 -D__USE_MINGW_ANSI_STDIO nome.c -o nome.exe`: **zero avvisi**.
* La dimensione di ogni array è una **costante simbolica** (`#define MAX 100`); non si usano array a dimensione variabile (`int v[n]`). Quando il numero di dati non è noto in anticipo, si dichiara una capacità e si tiene il conto dei dati letti.
* Nessun messaggio di richiesta: leggi con `scanf` nell'ordine indicato e stampa **esattamente** il formato richiesto. Fa eccezione il Problema P14.19, che ha un menu.
* Sono disponibili tutti gli strumenti visti finora, comprese le funzioni dei Capitoli 12 e 13. Una funzione che lavora su un array riceve **sempre** anche la dimensione.
* Prova ogni programma anche con i **casi limite**: un solo elemento, tutti gli elementi uguali, il valore cercato in prima e in ultima posizione o assente.
* Quando il risultato dipende da `rand()`, l'output della traccia è un **esempio di output**: il tuo sarà diverso.
* Nei problemi `[LIB]` scrivi il file `.c` di una **libreria del corso**: il file `.h` è dato e non si modifica, e un programma di prova già pronto ti dice quali funzioni sono corrette.

---

# CAPITOLO 14 — Array monodimensionali

## Sezione A — Problemi

### P14.01 · [CARTA]

**Dichiarazioni sotto esame.** Per ciascuna riga scrivi se compila **senza avvisi**, con un avviso o con un errore; quando compila, scrivi quanti elementi ha l'array e quanto vale ogni elemento (o «casuale»). Poi verifica compilando, una riga alla volta, dentro un `main` (non contare l'avviso `unused variable`: dice solo che l'array non viene usato).

1. `int ore[24];`
2. `double prezzi[] = {1.5, 2.25, 0.8};`
3. `int a[4] = {9};`
4. `char sigle[3] = {'A', 'B', 'C', 'D'};`
5. `int c[2.5];`
6. `int e[];`
7. `#define N 5` e poi `int f[N + 1] = {0};`
8. `int d[3] = {1, 2, 3};` e poi l'istruzione `d[3] = 4;`

Quale riga compila senza alcun avviso, eppure contiene un errore che può far danni durante l'esecuzione? Perché il compilatore non lo segnala?

### P14.02

**Le manche al contrario.** Un'atleta di salto in alto registra i punti di ogni manche. Leggi `N` (da 1 a 50) e poi gli `N` punteggi; stampali **dall'ultimo al primo**, poi il primo e l'ultimo.

**Input:** `N`, poi `N` interi.

**Output:** due righe.

```text
INPUT
5
7 4 9 6 8
OUTPUT
8 6 9 4 7 
Prima: 7, ultima: 8
```

Prova con `N = 1`: che cosa stampano le due righe?

### P14.03

**Il frigorifero del laboratorio.** Un sensore misura la temperatura del frigorifero ogni due ore, a partire dalla mezzanotte: 12 letture al giorno, numeri reali. Stampa la media, la massima e la minima con l'**ora** in cui sono state misurate, e quante letture superano i 5,0 gradi (soglia d'allarme).

**Input:** 12 reali.

**Output:** quattro righe, nel formato dell'esempio.

```text
INPUT
3.8 4.1 4.0 5.6 6.2 4.9 4.3 3.9 3.7 4.0 5.1 4.4
OUTPUT
Media: 4.50 gradi
Massima: 6.2 alle ore 8
Minima: 3.7 alle ore 16
Letture sopra 5.0: 3
```

Come passi dall'indice della lettura all'ora? Se due letture hanno la stessa temperatura massima, quale ora stampa il tuo programma?

### P14.04

**Sopra la media.** In una gara di tiro con l'arco partecipano al più 30 atleti. Leggi i punteggi, stampa la media e poi gli atleti che l'hanno **superata**, con il numero d'ordine (da 1) e i punti.

**Input:** `N`, poi `N` interi.

**Output:** due righe.

```text
INPUT
6
72 88 65 91 80 70
OUTPUT
Media: 77.67
Sopra la media: atleta 2 (88) atleta 4 (91) atleta 5 (80)
```

Perché senza un array questo problema non si può risolvere leggendo i dati una sola volta? Che cosa stampa il programma se tutti gli atleti hanno lo stesso punteggio?

### P14.05

**Gli spettatori del cinema.** Alla cassa di un cinema si registra l'età di ogni spettatore; la sequenza termina con `-1`. Conta gli spettatori per fascia, con un **array di quattro contatori**: bambini (0–12), ragazzi (13–17), adulti (18–64), senior (65 e oltre). Le età fuori da 0–120 sono errori di battitura: non si contano nelle fasce ma come scartate. Scrivi una funzione `int fascia(int eta)` che restituisce l'indice del contatore (da 0 a 3) oppure `-1` per un'età non valida.

**Input:** una sequenza di interi terminata da `-1`.

**Output:** una riga per fascia con il numero di spettatori e la percentuale sugli spettatori validi (un decimale), poi gli scartati.

```text
INPUT
8 15 34 70 42 12 17 66 25 130 -1
OUTPUT
bambini    2   22.2%
ragazzi    2   22.2%
adulti     3   33.3%
senior     2   22.2%
Scartati: 1
```

Che cosa deve stampare il programma se la sequenza è vuota (solo `-1`)? Attenzione alla divisione per zero.

### P14.06

**L'istogramma dei voti.** Leggi `N` voti interi da 1 a 10 e costruisci il **vettore delle frequenze**. Stampa, per ogni voto, una barra di asterischi (uno per ogni volta che il voto compare), poi il voto più frequente; in caso di parità vince il voto più basso.

**Input:** `N`, poi `N` interi da 1 a 10.

**Output:** dieci righe e la riga finale.

```text
INPUT
12
6 7 7 5 8 6 7 9 4 6 7 10
OUTPUT
 1 | 
 2 | 
 3 | 
 4 | *
 5 | *
 6 | ***
 7 | ****
 8 | *
 9 | *
10 | *
Voto piu' frequente: 7 (4 volte)
```

Quanti elementi ha il tuo vettore delle frequenze, e perché? Che cosa succederebbe con un voto `11` in ingresso? Come lo eviti?

### P14.07

**La playlist.** Una playlist contiene al più 100 brani, di cui si conosce la durata in secondi. Leggi le durate e una soglia `S`: stampa il **primo** brano che dura più di `S` secondi (numero d'ordine da 1 e durata) oppure un messaggio se non ce n'è nessuno; poi la durata totale in minuti e secondi.

**Input:** `N`, poi `N` interi, poi `S`.

**Output:** due righe.

```text
INPUT
6
185 240 199 312 260 175
250
OUTPUT
Primo brano oltre 250 s: n. 4 (312 s)
Durata totale: 22 min 51 s
```

Con `S = 400` la prima riga diventa `Nessun brano oltre 400 s`. Scrivi la ricerca con un `while` che si ferma appena trova il brano: in che ordine metti le due condizioni, e perché?

### P14.08

**Due settimane di passi.** Un'app conta i passi fatti ogni giorno. Leggi i passi di due settimane (7 + 7 interi) e stampa in quanti giorni la seconda settimana ha **superato** la prima, se le due settimane sono identiche, e un terzo array con il migliore dei due valori per ogni giorno.

**Input:** 7 interi (prima settimana), poi 7 interi (seconda).

**Output:** tre righe.

```text
INPUT
4200 6100 5800 3900 7200 8000 2500
4500 6100 5200 4100 7900 7600 3000
OUTPUT
Giorni migliorati: 4
Settimane identiche: no
Migliore: 4500 6100 5800 4100 7900 8000 3000
```

Perché non si può scrivere `if (prima == seconda)` per sapere se le settimane sono identiche? E `migliore = prima;` per copiare un array?

### P14.09 · [CARTA]

**La pila con un array.** Considera il programma:

```c
#include <stdio.h>

#define N 100

int somma(int v[], int n);

int main(void) {
    int dati[N];
    int i, tot;

    for (i = 0; i < N; i++)
        dati[i] = i % 7;
    tot = somma(dati, N);
    printf("%d\n", tot);
    return 0;
}

int somma(int v[], int n) {
    int i, s = 0;

    for (i = 0; i < n; i++)
        s += v[i];
    return s;
}
```

1. Disegna la pila mentre `somma` è in esecuzione, come nelle figure del Capitolo 13: a sinistra la chiamata con i valori dei parametri, dentro ogni RDA le variabili. Dove si trovano i 100 elementi di `dati`? Che cosa contiene il parametro `v`?
2. Con il modello del Capitolo 13 (`int` 4 byte, indirizzi 8 byte; in ogni RDA parametri, variabili locali, valore di ritorno se non `void`, indirizzo di ritorno), calcola la dimensione dell'RDA di `main` e di quello di `somma`.
3. Che cosa cambia nei due RDA se `N` diventa 1000? Perché passare un array a una funzione «costa poco»?
4. Se `somma` contenesse l'istruzione `v[0] = 99;`, il `main` se ne accorgerebbe? Perché, mentre con un parametro `int` non succederebbe?

### P14.10

**Quattro funzioni per un vettore.** Scrivi le funzioni `int leggi(int v[], int max)`, che legge `N` e poi `N` valori e restituisce `N` (oppure 0 se `N` non è tra 1 e `max`), `void stampa(int v[], int n)`, `int conta_pari(int v[], int n)` e `int posizione_minimo(int v[], int n)`. Il `main` usa solo queste funzioni.

**Input:** `N`, poi `N` interi.

**Output:** tre righe, oppure `Nessun dato valido`.

```text
INPUT
7
12 7 -3 8 15 -3 4
OUTPUT
Vettore: 12 7 -3 8 15 -3 4 
Pari: 3
Minimo: -3 (indice 2)
```

Con `N = 150` (e capacità 100) il programma stampa `Nessun dato valido`. Perché `leggi` riceve la capacità e le altre funzioni la dimensione logica? Il numero `-3` è pari o dispari, e che cosa vale `-3 % 2`?

### P14.11

**La media mobile.** Un sensore invia temperature intere; la sequenza termina con `999`. Per ridurre il «rumore», a partire dalla terza lettura si stampa la **media delle ultime tre** letture. Usa un array di 3 elementi come **finestra**: a ogni nuova lettura i valori scorrono di un posto a sinistra (il più vecchio esce) e il nuovo entra in fondo.

**Input:** una sequenza di interi terminata da `999`.

**Output:** una riga per ogni lettura dalla terza in poi, oppure `Letture insufficienti` se le letture sono meno di tre.

```text
INPUT
20 22 21 25 24 999
OUTPUT
Lettura 3: media mobile 21.0
Lettura 4: media mobile 22.7
Lettura 5: media mobile 23.3
```

Perché conviene inizializzare la finestra a zero, anche se le medie si stampano solo dalla terza lettura? Come cambia il programma per una finestra di 5 letture?

### P14.12

**Che ordine c'è?** Leggi `N` interi (al più 100) e stabilisci se la sequenza è `crescente` (ogni elemento è maggiore del precedente), `decrescente` (ogni elemento è minore del precedente), `costante` (tutti uguali) oppure se non ha `nessun ordine`. Usa tre variabili flag in un solo ciclo.

**Input:** `N`, poi `N` interi.

**Output:** una parola.

```text
INPUT
5
3 5 8 12 20
OUTPUT
crescente
```

Prova anche `9 6 6 2` (nessun ordine: c'è un elemento uguale al precedente), `7 7 7 7`, `9 5 1` e una sequenza di un solo elemento: che cosa deve rispondere il programma, e perché?

### P14.13

**Dal binario al decimale e all'esadecimale.** Leggi una riga di cifre binarie (al più 32) carattere per carattere con `getchar`, e salvale in un array di interi. Stampa il valore decimale, poi le cifre divise in **gruppi di quattro** a partire da destra, completando il primo gruppo con degli zeri a sinistra; dopo ogni gruppo scrivi la sua cifra esadecimale tra parentesi. Se la riga contiene un carattere diverso da `0` e `1`, o più di 32 cifre, stampa `Dato non valido`.

**Input:** una riga di cifre binarie.

**Output:** due righe.

```text
INPUT
10110110
OUTPUT
Decimale: 182
Gruppi: 1011(B) 0110(6)
```

Con `101` l'output è `Decimale: 5` e `Gruppi: 0101(5)`. Il valore si calcola con lo schema «valore = valore · 2 + cifra», scorrendo le cifre da sinistra: perché qui serve l'array, mentre nella conversione dal decimale al binario della sezione 14.3 l'array serviva per l'ordine di stampa?

### P14.14

**Tre dadi.** Si lanciano tre dadi e si sommano le facce: le somme vanno da 3 a 18. Simula `N` lanci con una funzione `int dado(void)` e un vettore delle frequenze, e stampa per ogni somma il numero di uscite e una barra con un asterisco per ogni **1 %** dei lanci (parte intera), poi la somma uscita più spesso.

**Input:** un intero `N`.

**Output:** sedici righe e la riga finale. Esempio di output:

```text
INPUT
10000
OUTPUT
 3    44 
 4   140 *
 5   276 **
 6   459 ****
 7   735 *******
 8   996 *********
 9  1199 ***********
10  1167 ***********
11  1231 ************
12  1129 ***********
13   946 *********
14   739 *******
15   446 ****
16   277 **
17   157 *
18    59 
Somma piu' frequente: 11
```

Quanti elementi ha il vettore delle frequenze, e quali non usi? Perché le somme centrali escono molto più spesso di 3 e di 18, se ogni dado è equo?

### P14.15

**La classifica senza ordinare.** I punteggi di al più 30 atleti sono in un array. Per ognuno stampa la **posizione in classifica**: 1 più il numero di atleti che hanno fatto **strettamente** più punti. Chi ha lo stesso punteggio ha la stessa posizione. Non riordinare l'array.

**Input:** `N`, poi `N` interi.

**Output:** una riga per atleta, nell'ordine di ingresso.

```text
INPUT
6
72 88 65 91 88 70
OUTPUT
Atleta 1: 72 punti, 4. posto
Atleta 2: 88 punti, 2. posto
Atleta 3: 65 punti, 6. posto
Atleta 4: 91 punti, 1. posto
Atleta 5: 88 punti, 2. posto
Atleta 6: 70 punti, 5. posto
```

Nessuno è terzo: perché? Quanti confronti fa il programma con `N` atleti?

### P14.16

**Ricerca e somma, ricorsive.** Scrivi due funzioni **ricorsive**: `int prima_posizione(int v[], int n, int x)`, che restituisce l'indice della **prima** volta in cui `x` compare nei primi `n` elementi (oppure `-1`), e `int somma_indici_pari(int v[], int n)`, che somma gli elementi di indice pari (0, 2, 4, …). Entrambe lavorano su «i primi `n − 1` elementi più l'ultimo».

**Input:** `N`, poi `N` interi, poi `x`.

**Output:** due righe.

```text
INPUT
8
3 7 1 7 9 7 2 5
7
OUTPUT
Prima posizione di 7: 1
Somma degli indici pari: 15
```

Con `x = 4` la prima riga diventa `Prima posizione di 4: -1`. Per trovare la **prima** posizione la funzione deve cercare prima nei primi `n − 1` elementi e solo dopo guardare l'ultimo: perché? Che cosa troverebbe invertendo l'ordine?

### P14.17

**Le scale e la memoria.** Si sale una scala di `n` gradini facendo passi da 1, 2 o 3 gradini: in quanti modi diversi si può arrivare in cima? In generale `modi(n) = modi(n − 1) + modi(n − 2) + modi(n − 3)`: l'ultimo passo è da 1, da 2 o da 3 gradini. I casi base sono `modi(0) = 1` (si è già in cima), `modi(1) = 1` e `modi(2) = 2` (1+1 oppure 2). Scrivi la funzione ricorsiva semplice e la versione con **memoization** (un array che ricorda i valori già calcolati). Ognuna riceve anche l'indirizzo di un contatore di chiamate, che incrementa a ogni esecuzione.

**Input:** un intero `n` (da 0 a 30).

**Output:** tre righe.

```text
INPUT
10
OUTPUT
Modi: 274 (con memoria: 274)
Chiamate senza memoria: 289
Chiamate con memoria: 25
```

Prova con `n = 25`: quante chiamate fa ciascuna versione? Quanti `long long` deve contenere l'array della memoization, e che cosa significa il valore 0 al suo interno?

### P14.18

**Fare posto.** Un array di capacità 20 contiene `N` interi. Scrivi la funzione `int inserisci(int v[], int *n, int max, int k, int valore)`, che inserisce `valore` nella posizione `k` spostando di un posto a destra gli elementi da `k` in poi, aggiorna `*n` e restituisce 1; se l'array è pieno o `k` non è tra 0 e `*n`, non cambia niente e restituisce 0.

**Input:** `N`, poi `N` interi, poi `k` e `valore`.

**Output:** l'array prima e dopo, con il numero di elementi, oppure `Inserimento impossibile`.

```text
INPUT
5
10 20 30 40 50
2 25
OUTPUT
10 20 30 40 50 (5 elementi)
10 20 25 30 40 50 (6 elementi)
```

Prova `k = 5` (inserimento in fondo) e `k = 7`. Perché lo spostamento va fatto **da destra verso sinistra**? Che cosa succede, con un esempio, se lo si fa da sinistra? Perché `n` si passa per indirizzo?

### P14.19

**Il parcheggio.** Un parcheggio ha 8 posti, rappresentati da un array: 0 = libero, 1 = occupato. Un menu permette di far **entrare** un'auto (va nel primo posto libero), farla **uscire** da un posto dato (da 1 a 8), vedere lo **stato** (una `X` per ogni posto occupato, un punto per quelli liberi, e il numero dei posti liberi) e finire. Scrivi le funzioni `int primo_libero(int posto[], int n)`, `int liberi(int posto[], int n)` e `void stampa_stato(int posto[], int n)`. In questo problema il programma stampa i messaggi del menu e degli errori.

**Esempio di esecuzione:**

```text
1) entra  2) esce  3) stato  0) fine: 1
Auto nel posto 1
1) entra  2) esce  3) stato  0) fine: 1
Auto nel posto 2
1) entra  2) esce  3) stato  0) fine: 1
Auto nel posto 3
1) entra  2) esce  3) stato  0) fine: 2
Posto: 2
Posto 2 liberato
1) entra  2) esce  3) stato  0) fine: 3
X.X.....  liberi: 6
1) entra  2) esce  3) stato  0) fine: 1
Auto nel posto 2
1) entra  2) esce  3) stato  0) fine: 2
Posto: 9
Posto non valido o gia' libero
1) entra  2) esce  3) stato  0) fine: 0
```

Che cosa deve stampare il programma quando entra la nona auto? Quali controlli servono prima di usare il numero del posto come indice?

### P14.20 · [LIB]

**La libreria `my_vect_utils`.** Il file di intestazione `my_vect_utils.h` è nella dispensa (sezione «La libreria del capitolo») e te lo fornisce il docente: **non va modificato**. Scrivi il file `my_vect_utils.c` con le definizioni di tutte le funzioni, rispettando i commenti del `.h`. Poi collaudalo con il programma di prova `test_my_vect_utils.c`, già pronto, che chiama ogni funzione su casi noti e stampa `ok` oppure `ERRORE`:

```c
/* test_my_vect_utils.c - prova le funzioni di my_vect_utils su casi noti.
   Ogni riga dice ok oppure ERRORE; alla fine il numero di errori. */
#include <stdio.h>
#include "my_vect_utils.h"

int prova(int condizione, char descrizione[]);

int main(void) {
    int a[] = {3, -1, 4, -1, 5, 9, 2, 6};
    int b[] = {7, 7, 7};
    int c[] = {1, 2, 3, 4, 5};
    int d[] = {1, 2, 3, 4};
    int e[8];
    int errori = 0;

    errori += prova(vect_sum(a, 8) == 27, "vect_sum di 8 elementi");
    errori += prova(vect_sum(a, 0) == 0, "vect_sum con n = 0");
    /* 3.0 e 2.5 si rappresentano esattamente in binario: qui il confronto con == e' sicuro */
    errori += prova(vect_mean(c, 5) == 3.0, "vect_mean di 1 2 3 4 5");
    errori += prova(vect_mean(d, 4) == 2.5, "vect_mean non intera");
    errori += prova(vect_max_index(a, 8) == 5, "vect_max_index");
    errori += prova(vect_max_index(b, 3) == 0, "vect_max_index a parita': il primo");
    errori += prova(vect_min_index(a, 8) == 1, "vect_min_index a parita': il primo");
    errori += prova(vect_min_index(c, 1) == 0, "vect_min_index con un solo elemento");
    errori += prova(vect_find(a, 8, 3) == 0, "vect_find in prima posizione");
    errori += prova(vect_find(a, 8, 6) == 7, "vect_find in ultima posizione");
    errori += prova(vect_find(a, 8, -1) == 1, "vect_find: la prima occorrenza");
    errori += prova(vect_find(a, 8, 8) == -1, "vect_find di un valore assente");
    errori += prova(vect_count(a, 8, -1) == 2, "vect_count");
    errori += prova(vect_count(b, 3, 7) == 3, "vect_count di tutti gli elementi");
    errori += prova(vect_count(a, 8, 0) == 0, "vect_count di un valore assente");
    vect_copy(e, a, 8);
    errori += prova(vect_equal(e, a, 8), "vect_copy e vect_equal");
    e[7] = 0;
    errori += prova(!vect_equal(e, a, 8), "vect_equal: ultimo elemento diverso");
    vect_reverse(c, 5);
    errori += prova(c[0] == 5 && c[2] == 3 && c[4] == 1, "vect_reverse con n dispari");
    vect_reverse(d, 4);
    errori += prova(d[0] == 4 && d[1] == 3 && d[2] == 2 && d[3] == 1, "vect_reverse con n pari");
    printf("Errori: %d\n", errori);
    return 0;
}

/* stampa l'esito di una prova e restituisce 1 se e' fallita */
int prova(int condizione, char descrizione[]) {
    if (condizione) {
        printf("ok      %s\n", descrizione);
        return 0;
    }
    printf("ERRORE  %s\n", descrizione);
    return 1;
}
```

Quando tutte le righe dicono `ok`, scrivi un `main.c` che usa la libreria: legge un vettore con `vect_read` e stampa il vettore, la somma, la media (due decimali), il massimo con il suo indice, quante volte compare il massimo e il vettore invertito; se i dati non sono validi stampa `Dati non validi`.

```text
INPUT
6
14 3 22 9 22 5
OUTPUT
14 3 22 9 22 5 
Somma: 75
Media: 12.50
Massimo: 22 (indice 2)
Il massimo compare 2 volte
5 22 9 22 3 14 
```

1. Compila in due passi (`-c` per ciascun file `.c`, poi il collegamento) e poi in un solo comando. Che cosa succede se dimentichi `my_vect_utils.c` nel comando unico?
2. Una riga `ERRORE` ti dice **quale** funzione è sbagliata e con quale caso: rompi di proposito `vect_max_index` scrivendo `>=` al posto di `>` e guarda quale prova se ne accorge. Perché le prove usano vettori con valori ripetuti e negativi?
3. `vect_mean` può usare `vect_sum`: dove deve stare il prototipo perché il compilatore lo conosca?
4. Se non sei riuscito a finire `my_vect_utils.c`, puoi collegare il file `my_vect_utils.o` fornito dal docente: che comando usi? Perché non ti serve il suo `.c`?

### P14.21 · [LIB]

**La libreria `my_vect_math`.** Come nel Problema P14.20: il file `my_vect_math.h` è nella dispensa e non va modificato; scrivi `my_vect_math.c` e collaudalo con `test_my_vect_math.c`. Le funzioni lavorano su vettori di `double` del piano o dello spazio; `vect_norm` e `vect_dist` usano `sqrt` di `math.h`.

```c
/* test_my_vect_math.c - prova le funzioni di my_vect_math su casi noti.
   Ogni riga dice ok oppure ERRORE; alla fine il numero di errori. */
#include <stdio.h>
#include <math.h>
#include "my_vect_math.h"

#define EPS 1e-9

int prova(int condizione, char descrizione[]);
int quasi_uguali(double x, double y);

int main(void) {
    double a[] = {1, 2, 2};
    double b[] = {3, -1, 0.5};
    double p[] = {3, 4};
    double o[] = {0, 0};
    double r[3];
    int errori = 0;

    vect_add(a, b, r, 3);
    errori += prova(quasi_uguali(r[0], 4) && quasi_uguali(r[1], 1) && quasi_uguali(r[2], 2.5), "vect_add");
    vect_sub(a, b, r, 3);
    errori += prova(quasi_uguali(r[0], -2) && quasi_uguali(r[1], 3) && quasi_uguali(r[2], 1.5), "vect_sub");
    vect_scale(a, -2, r, 3);
    errori += prova(quasi_uguali(r[0], -2) && quasi_uguali(r[1], -4) && quasi_uguali(r[2], -4), "vect_scale");
    errori += prova(quasi_uguali(vect_dot(a, b, 3), 2), "vect_dot");
    errori += prova(quasi_uguali(vect_dot(p, o, 2), 0), "vect_dot con il vettore nullo");
    errori += prova(quasi_uguali(vect_norm(a, 3), 3), "vect_norm nello spazio");
    errori += prova(quasi_uguali(vect_norm(p, 2), 5), "vect_norm nel piano");
    errori += prova(quasi_uguali(vect_dist(p, o, 2), 5), "vect_dist");
    errori += prova(quasi_uguali(vect_dist(a, a, 3), 0), "vect_dist di un punto da se stesso");
    errori += prova(vect_unit(p, r, 2) && quasi_uguali(r[0], 0.6) && quasi_uguali(r[1], 0.8), "vect_unit");
    errori += prova(vect_unit(o, r, 2) == 0, "vect_unit del vettore nullo");
    vect_add(a, a, a, 3);
    errori += prova(quasi_uguali(a[0], 2) && quasi_uguali(a[1], 4) && quasi_uguali(a[2], 4), "vect_add con r uguale ad a");
    printf("Errori: %d\n", errori);
    return 0;
}

/* stampa l'esito di una prova e restituisce 1 se e' fallita */
int prova(int condizione, char descrizione[]) {
    if (condizione) {
        printf("ok      %s\n", descrizione);
        return 0;
    }
    printf("ERRORE  %s\n", descrizione);
    return 1;
}

/* i double si confrontano con una tolleranza (Capitolo 8) */
int quasi_uguali(double x, double y) {
    return fabs(x - y) < EPS;
}
```

Poi usa la libreria per un problema di fisica. Su un carrello agiscono due forze **F1** e **F2** (in newton, tre componenti ciascuna), mentre il carrello si sposta del vettore **s** (in metri). Stampa la forza risultante, la sua intensità, la sua direzione (il versore), la lunghezza dello spostamento e il **lavoro** compiuto dalla risultante, che è il prodotto scalare tra forza e spostamento. Se le forze si annullano, la direzione non esiste.

**Input:** tre righe di tre reali: **F1**, **F2**, **s**.

**Output:** cinque righe.

```text
INPUT
3 0 4
1 2 -2
2 0 0
OUTPUT
Risultante: (4.00, 2.00, 2.00)
Intensita': 4.90 N
Direzione: (0.82, 0.41, 0.41)
Spostamento: 2.00 m
Lavoro: 8.00 J
```

Con le forze `1 2 3` e `-1 -2 -3` la terza riga diventa `Direzione: nessuna (forze in equilibrio)`.

1. Perché `vect_add` riceve un terzo array invece di restituire il risultato con `return`? Perché invece `vect_dot` e `vect_norm` usano `return`?
2. Il `.h` dice che `r` può coincidere con `a` o con `b`: `vect_add(a, b, a, 3)` aggiunge `b` ad `a`. La tua `vect_add` funziona anche così? Quale delle prove lo controlla?
3. Perché le prove confrontano i `double` con una tolleranza invece che con `==`?
4. `vect_norm` si può scrivere con una sola riga usando `vect_dot`: come?

## Sezione B — Quesiti di verifica

### Q14.01 · Completa

*Banca di parole:* stesso tipo, contigue, indice, 0, `N - 1`, `N`, costante, zero, casuali, inizializzatore, `sizeof`, dimensione.

Un array è una sequenza di elementi dello ____ (1), memorizzati in celle ____ (2). Ogni elemento si raggiunge con un ____ (3), che va da ____ (4) a ____ (5). La ____ (6) dell'array si scrive nella dichiarazione con una ____ (7). Con un ____ (8) incompleto gli elementi mancanti valgono ____ (9); un array locale non inizializzato contiene invece valori ____ (10). Il numero di elementi si ricava con l'operatore ____ (11).

### Q14.02 · Completa

*Banca di parole:* indirizzo, copia, dimensione, modificare, parentesi quadre, 8, 4, `return`, parametro in uscita, puntatore.

Quando si passa un array a una funzione, nella chiamata si scrive il nome senza ____ (1). La funzione riceve l'____ (2) del primo elemento, non una ____ (3) degli elementi: per questo può ____ (4) l'array del chiamante. Il parametro `int v[]` è in realtà un ____ (5) e nel modello del Capitolo 13 occupa ____ (6) byte, qualunque sia la lunghezza dell'array; per questo la ____ (7) si passa in un parametro a parte. Una funzione non può restituire un array con ____ (8): il risultato si scrive in un array passato come ____ (9).

### Q14.03 · Completa

La funzione restituisce l'**indice** del valore più grande; in caso di parità, il primo.

```c
int posizione_massimo(int v[], int n) {
    int i, pos = ____ (1);

    for (i = ____ (2); i < ____ (3); i++)
        if (v[i] ____ (4) v[pos])
            pos = ____ (5);
    return ____ (6);
}
```

Che cosa cambierebbe usando `>=` al punto (4)?

### Q14.04 · Cosa stampa

```c
int v[] = {6, 1, 8, 3, 9, 4, 2, 7};
int i;

for (i = 7; i >= 0; i -= 3)
    printf("%d ", v[i]);
printf("\n");
for (i = 1; i < 8; i *= 2)
    printf("%d ", v[i]);
printf("\n");
i = 0;
while (v[i] != 9)
    i++;
printf("%d\n", i);
```

Che cosa succederebbe nell'ultimo ciclo se l'array non contenesse il 9?

### Q14.05 · Cosa stampa

```c
int w[] = {5, 12, 7, 3, 10, 8, 1, 9};
int c[4] = {0};
int i, k;

for (i = 0; i < 8; i++)
    c[w[i] % 4]++;
for (k = 0; k < 4; k++)
    printf("%d ", c[k]);
```

Che cosa conta l'elemento `c[k]`? Perché l'indice `w[i] % 4` non esce mai dall'array, mentre `w[i] % 5` uscirebbe?

### Q14.06 · Cosa stampa

```c
#include <stdio.h>

int raddoppia_pari(int v[], int n) {
    int i, c = 0;

    for (i = 0; i < n; i += 2) {
        v[i] = v[i] * 2;
        c++;
    }
    return c;
}

int main(void) {
    int a[5] = {1, 2, 3, 4, 5};
    int i, k;

    k = raddoppia_pari(a, 5);
    for (i = 0; i < 5; i++)
        printf("%d ", a[i]);
    printf("\n%d\n", k);
    return 0;
}
```

Perché l'array `a` del `main` risulta modificato? Quale valore esce con `return` e quali attraverso l'array?

### Q14.07 · Cosa stampa

```c
void f(int v[], int n) {
    if (n > 0) {
        f(v, n - 1);
        if (v[n - 1] > 3)
            printf("%d ", v[n - 1]);
    }
}
```

Che cosa stampa `f(b, 5)` con `int b[] = {5, 2, 8, 1, 4};`? E se la `printf` (con il suo `if`) si sposta **prima** della chiamata ricorsiva? Quanti RDA di `f` ci sono al massimo nella pila?

### Q14.08 · Trova l'errore

Ogni frammento contiene un errore di indice. Trovalo, spiega che cosa succede durante l'esecuzione e correggilo.

```c
int voti[30];
for (i = 1; i <= 30; i++)
    scanf("%d", &voti[i]);
```

```c
int variazione = 0;
for (i = 0; i < N; i++)
    variazione += v[i] - v[i - 1];
```

### Q14.09 · Trova l'errore

```c
void azzera(int v[]) {
    int i;

    for (i = 0; i < sizeof v / sizeof v[0]; i++)
        v[i] = 0;
}
```

```c
int originale[5] = {1, 2, 3, 4, 5};
int copia[5];

copia = originale;
```

Quale dei due frammenti non compila, e con quale errore? Quale compila con un avviso ma funziona male? Correggili entrambi.

### Q14.10 · Trova l'errore

Il frammento dovrebbe contare le somme di due dadi (da 2 a 12) in 1000 lanci.

```c
int conta[12];
for (i = 0; i < 1000; i++)
    conta[dado() + dado()]++;
```

Gli errori sono due: quali? Il compilatore ne segnala qualcuno?

### Q14.11 · Rispondi in una frase

Usa le parole: **indice**, **limiti**, **compilatore**, **comportamento indefinito**. *Che cosa succede in C se si usa un indice fuori dall'array?*

### Q14.12 · Rispondi in una frase

Usa le parole: **capacità**, **dimensione logica**, **contatore**, **costante**. *Come si gestisce un numero di dati che non si conosce in anticipo?*

### Q14.13 · Rispondi in una frase

Usa le parole: **memoization**, **array**, **chiamate**, **memoria**. *Che cosa guadagna e che cosa paga la memoization?*
