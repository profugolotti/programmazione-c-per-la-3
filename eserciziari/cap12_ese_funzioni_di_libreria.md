# ESERCIZIARIO DI INFORMATICA — Funzioni di libreria

**Indirizzo:** ITIS Informatica e Telecomunicazioni · **Classe:** Terza (3ª) · **Capitolo:** 12 Funzioni di libreria

*Palestra di lavoro: le funzioni di libreria non servono a fare meno fatica, ma a non reinventare ciò che esiste già. Prima di usarne una, leggi il prototipo e chiediti che tipo ha il risultato.*

## Regole di lavoro

* Compila con `gcc -Wall -Wextra -std=c11 -D__USE_MINGW_ANSI_STDIO nome.c -o nome.exe`: **zero avvisi**.
* Nessun messaggio di richiesta: leggi con `scanf` nell'ordine indicato e stampa **esattamente** il formato richiesto. Fanno eccezione i giochi (P12.13, P12.14, P12.16), dove la traccia dice quali messaggi stampare.
* Sono disponibili selezione, cicli e tutti gli operatori del Capitolo 9. **Non** si usano array né funzioni scritte da te.
* Quando il risultato dipende da `rand()` e dall'ora, l'output della traccia è un **esempio di output**: il tuo sarà diverso. Quando dipende da un seme fisso, i numeri valgono per MinGW (Code::Blocks): con un altro compilatore sono diversi, e per questo si confrontano con quelli dei compagni solo sullo stesso computer.
* `srand()` si chiama **una sola volta**, prima di tutti i `rand()`, e mai dentro un ciclo.

---

# CAPITOLO 12 — Funzioni di libreria

## Sezione A — Problemi

### P12.01 · [CMD]

**Il mazzo cambia?** Scrivi un programma che stampa 5 numeri con `rand()`, uno per riga, **senza** `srand()`. Eseguilo 3 volte e annota i risultati in una tabella. Ripeti aggiungendo prima `srand(7);` e poi `srand(time(NULL));` (aspetta più di un secondo tra due esecuzioni). Per ciascuna versione spiega che cosa succede usando la metafora del mazzo di carte.

### P12.02

**Il seme lo sceglie l'utente.** Il programma legge un seme intero, lo usa con `srand()` e stampa tre numeri casuali.

**Input:** un intero (il seme).

**Output:** tre righe nel formato `Casuale = N`.

```text
INPUT
10
OUTPUT
Casuale = 71
Casuale = 16899
Casuale = 3272
```

Due compagni inseriscono lo stesso seme sullo stesso computer: ottengono gli stessi numeri? E con semi diversi?

### P12.03

**Il dado.** Un gioco da tavolo lancia un dado N volte. Stampa su un'unica riga i risultati, separati da spazi.

**Input:** un intero N.

**Output:** N numeri tra 1 e 6.

```text
INPUT
8
OUTPUT
2 1 1 5 3 5 2 4
```

### P12.04

**Testa o croce.** Lancia una moneta N volte e conta le teste e le croci.

**Input:** un intero N.

**Output:** una riga con i due conteggi.

```text
INPUT
10
OUTPUT
Teste: 4, croci: 6
```

Esegui il programma con N = 10 e con N = 100000: la proporzione tra teste e croci è la stessa?

### P12.05

**Alto o basso?** Dopo `srand(time(NULL))`, con un ciclo `for` estrai 10 numeri con `rand()`. Per ciascuno stampa il numero seguito da `ALTO` se è maggiore di `RAND_MAX / 2`, altrimenti da `BASSO`. Alla fine stampa quanti sono alti e quanti bassi.

**Input:** nessuno.

**Output:** 10 righe e una riga finale con i conteggi.

```text
INPUT
(nessuno)
OUTPUT
21599 ALTO
12508 BASSO
15786 BASSO
11812 BASSO
24309 ALTO
12527 BASSO
3116 BASSO
19369 ALTO
2951 BASSO
15136 BASSO
Alti: 3, bassi: 7
```

Esegui più volte: i conteggi cambiano? Sono circa metà e metà?

### P12.06

**La distanza del percorso.** Un'app sportiva registra due punti del percorso con le loro coordinate in metri. Calcola la distanza in linea retta con `sqrt` e `pow`.

**Input:** quattro reali: `x1 y1 x2 y2`.

**Output:** una riga con la distanza, con due decimali.

```text
INPUT
1 2 4 6
OUTPUT
Distanza: 5.00 m
```

### P12.07

**L'equazione di secondo grado.** Il programma legge i coefficienti `a`, `b`, `c` (con `a` diverso da zero) di `ax² + bx + c = 0` e stampa le radici reali, se esistono. Prima di chiamare `sqrt` controlla il segno del discriminante.

**Input:** tre reali: `a b c`.

**Output:** `x1 = …, x2 = …` con `x1 ≥ x2`, oppure `Radice doppia: x = …`, oppure `Nessuna radice reale`.

```text
INPUT
1 -3 2
OUTPUT
x1 = 2.00, x2 = 1.00
```

Quali altri tre casi di prova scegli? Che cosa stamperebbe il programma senza il controllo?

### P12.08

**I pacchi.** Un magazzino deve spedire N oggetti in pacchi da C oggetti ciascuno. Calcola quanti pacchi servono in totale e quanti sono pieni, usando `ceil` e `floor`.

**Input:** due interi: `N C`.

**Output:** una riga.

```text
INPUT
25 10
OUTPUT
Pacchi: 3 (pieni: 2)
```

Attenzione al tipo della divisione: provala con `N = 25`, `C = 10` scritta come divisione tra interi e poi tra reali. Che differenza fa per `ceil`?

### P12.09

**Il messaggio.** Leggi con `getchar` una riga di testo (fino all'a capo) e conta separatamente le lettere maiuscole, le lettere minuscole, le cifre e gli spazi.

**Input:** una riga di testo.

**Output:** una riga con i quattro conteggi.

```text
INPUT
Allenamento 3 Km: ok
OUTPUT
Maiuscole: 2, minuscole: 13, cifre: 1, spazi: 3
```

### P12.10

**Maiuscole al contrario.** Leggi una riga e riscrivila **scambiando** maiuscole e minuscole: le lettere maiuscole diventano minuscole e viceversa; cifre, spazi e simboli restano uguali.

**Input:** una riga di testo.

**Output:** la riga trasformata.

```text
INPUT
Corsa 5 KM a Parma
OUTPUT
cORSA 5 km A pARMA
```

### P12.11

**Pesca finché…** Leggi un seme e usalo con `srand()`. Con un ciclo `while` (o `do … while`) estrai numeri con `rand()` finché non esce un numero minore di `RAND_MAX / 10`. Stampa quante estrazioni sono state necessarie.

**Input:** un intero (il seme).

**Output:** una riga.

```text
INPUT
1000
OUTPUT
Estrazioni: 5
```

Con MinGW, il seme 1000 dà 5 estrazioni, il seme 5000 ne dà 16. Ripeti più volte con lo stesso seme: il numero cambia? Prova poi semi diversi. Che cosa noti con i semi molto piccoli (1, 2, 3…)? Perché secondo te?

### P12.12

**Due dadi.** Lancia due dadi N volte (senza array!) e conta quante volte la somma è 7 e quante volte esce il doppio sei (somma 12). Stampa i due conteggi e le percentuali, con una cifra decimale.

**Input:** un intero N.

**Output:** due righe.

```text
INPUT
6000
OUTPUT
Somma 7: 984 volte (16.4%)
Somma 12: 170 volte (2.8%)
```

In teoria, il 7 esce in 6 casi su 36 e il 12 in 1 caso su 36. I tuoi risultati si avvicinano a 16,7 % e 2,8 %?

### P12.13

**Morra cinese.** Il computer gioca contro l'utente 3 manches di sasso (0), carta (1), forbici (2). A ogni manche il programma chiede la mossa con il messaggio `Mossa (0 sasso, 1 carta, 2 forbici): `, estrae la mossa del computer e stampa `Pareggio`, `Punto a te` oppure `Punto al computer`. Alla fine stampa il punteggio e il vincitore.

**Input:** tre interi, uno per manche.

**Output:** un esito per manche e le righe finali.

```text
INPUT
0
1
2
OUTPUT
Mossa (0 sasso, 1 carta, 2 forbici): Punto al computer
Mossa (0 sasso, 1 carta, 2 forbici): Pareggio
Mossa (0 sasso, 1 carta, 2 forbici): Punto a te
Punteggio: tu 1, computer 1
Pareggio finale
```

Come si può decidere chi vince con una sola espressione aritmetica, invece di un elenco di nove casi?

### P12.14

**Tabelline casuali.** Il programma fa 5 domande di moltiplicazione con due fattori casuali tra 2 e 10. Per ogni domanda stampa `a x b = ` e legge la risposta; se è giusta aggiunge un punto e stampa `Esatto`, altrimenti stampa `Sbagliato: a x b = risultato`. Alla fine stampa `Punteggio: x/5`.

**Input:** cinque interi (le risposte).

**Output:** una riga per domanda e il punteggio finale.

```text
INPUT
56
18
OUTPUT
7 x 8 = Esatto
9 x 3 = Sbagliato: 9 x 3 = 27
...
Punteggio: 3/5
```

### P12.15

**Il cifrario.** Scrivi un programma che legge un intero `k` e una riga di testo, e la riscrive spostando ogni **lettera** di `k` posizioni in avanti nell'alfabeto (dopo la `z` si riparte dalla `a`). Le maiuscole restano maiuscole e le minuscole minuscole; cifre, spazi e simboli restano uguali. Usa `isalpha`, `isupper` e l'operatore `%`.

**Input:** `k` su una riga, poi una riga di testo.

**Output:** il testo cifrato.

```text
INPUT
3
Ciao, Mondo!
OUTPUT
Fldr, Prqgr!
```

Come si decifra? Che cosa succede se `k` vale 26? E se vale 29?

### P12.16

**Indovina il numero.** Il computer sceglie un numero segreto **tra 0 e 9**; l'utente ha **al massimo 3 tentativi**. A ogni tentativo il programma stampa `Tentativo: ` e legge un intero; se è sbagliato risponde `Troppo alto!` oppure `Troppo basso!`. Se l'utente indovina stampa `Hai vinto!`, se finisce i tentativi stampa `Hai perso! Il numero era N`.

**Input:** fino a tre interi.

**Output:** i messaggi di ogni tentativo e l'esito finale.

```text
INPUT
5
8
7
OUTPUT
Tentativo: Troppo basso!
Tentativo: Troppo alto!
Tentativo: Hai vinto!
```

Attenzione: `rand()` restituisce numeri fino a `RAND_MAX`. Come si può ottenere un numero tra 0 e 9?

### P12.17

**Stima di π.** Il metodo Monte Carlo stima π con i numeri casuali. Si estraggono N punti `(x, y)` con `x` e `y` reali casuali tra 0 e 1 e si conta quanti cadono dentro il quarto di cerchio di raggio 1, cioè con `x² + y² ≤ 1`. Il rapporto tra i punti dentro e N vale circa π/4. Il programma stampa la stima di π.

**Input:** un intero N.

**Output:** una riga con quattro decimali.

```text
INPUT
1000000
OUTPUT
Pi greco circa 3.1386
```

Prova con N = 100, 10000, 1000000: la stima migliora? Perché il numero stampato cambia a ogni esecuzione?

### P12.18 · [LAB]

**Il timer di allenamento.** *Programma per Windows: dichiaralo nel commento iniziale.* Scrivi un menu con `getch` che non aspetta Invio: premendo `1` parte un conto alla rovescia da 10 a 0, con una riga al secondo (usa `Sleep(1000)` e `system("cls")` per pulire lo schermo a ogni numero); premendo un tasto qualsiasi durante il conto (usa `kbhit`) il conto si interrompe e si torna al menu; premendo `0` il programma termina.

**Input:** tasti premuti.

**Output:** il menu e il conto alla rovescia.

Poi rispondi: quali righe impediscono di compilare il programma su Linux? Come cambierebbe il programma se dovesse essere portabile?

---

## Sezione B — Quesiti di verifica

### Q12.01 · Completa

Per ottenere un numero casuale **tra 1 e 20** (estremi compresi) si scrive `x = ___ + rand() % ___;`. Per estrarre una **lettera maiuscola** a caso si scrive `c = ___ + rand() % ___;`.

*Banca di parole: 0, 1, 19, 20, 21, 25, 26, 'A', 'Z', 'a'.*

### Q12.02 · Completa

Per ottenere un reale casuale tra 0 e 1 si scrive `double r = (___) rand() / ___;`. Senza il primo elemento la divisione avviene tra ___ e il risultato vale quasi sempre ___.

*Banca di parole: double, int, RAND_MAX, 32767, interi, reali, 0, 1, 0.5.*

### Q12.03 · Completa

Il frammento conta le cifre di una riga letta da tastiera.

```c
c = getchar();
while (c != '\n') {
    if (___(c))
        cifre++;
    c = ___();
}
```

*Banca di parole: isdigit, isalpha, getchar, putchar, scanf, toupper.*

### Q12.04 · Cosa stampa

Scrivi l'output (due righe e un numero) e poi esegui il programma per controllare.

```c
printf("%.1f %.1f\n", floor(-1.5), ceil(-1.5));
printf("%.1f %.1f\n", round(1.5), round(-1.5));
printf("%.0f\n", pow(2, 3) + sqrt(9));
```

Che cosa cambierebbe se `floor(-1.5)` fosse scritto `(int) -1.5`?

### Q12.05 · Cosa stampa

Scrivi l'output (una riga) e poi esegui il programma per controllare.

```c
int c;

for (c = 'a'; c <= 'e'; c++)
    putchar(c % 2 == 0 ? toupper(c) : c);
putchar('\n');
```

Che cosa stamperebbe se il ciclo partisse da `'A'`?

### Q12.06 · Cosa stampa

Scrivi che cosa stampano questi due programmi, poi eseguili.

```c
srand(3);
a = rand();
srand(3);
b = rand();
printf("%s\n", a == b ? "UGUALI" : "DIVERSI");
```

```c
srand(3);
a = rand();
b = rand();
printf("%s\n", a == b ? "UGUALI" : "DIVERSI");
```

Spiega la differenza con la metafora del mazzo di carte.

### Q12.07 · Trova l'errore

Il programma dovrebbe stampare tre numeri diversi, ma stampa tre numeri uguali. Spiega perché e correggilo.

```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main(void) {
    srand(time(NULL));
    printf("Casuale = %d\n", rand());
    srand(time(NULL));
    printf("Casuale = %d\n", rand());
    srand(time(NULL));
    printf("Casuale = %d\n", rand());
    return 0;
}
```

### Q12.08 · Trova l'errore

Questo frammento dovrebbe dare un reale tra 0 e 1, ma `r` vale quasi sempre 0. Spiega perché, correggilo e dimmi quando `r` non vale 0.

```c
double r = rand() / RAND_MAX;
```

### Q12.09 · Rispondi in una frase

Spiega perché `rand()` produce numeri **pseudo-casuali**, usando le parole: *algoritmo, seme, sequenza, prevedibile*.

### Q12.10 · Rispondi in una frase

Che cosa fa `#include <math.h>` e chi fornisce il codice della funzione `sqrt`? Usa le parole: *prototipo, libreria, linker*.

### Q12.11 · Rispondi in una frase

Un compagno vuole usare `getch` e `Sleep` in un programma da consegnare a una scuola che usa Linux. Che cosa gli rispondi? Usa le parole: *non standard, portabilità, sistema operativo*.
