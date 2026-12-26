# CAPITOLO 12: Funzioni di libreria

## Introduzione e caso di studio

Una startup sviluppa **FitRun**, un'app per chi si allena. Ogni mattina l'app deve fare tre cose: proporre l'**esercizio del giorno** scegliendolo a caso tra quelli disponibili, calcolare la **distanza** percorsa tra due punti del percorso e **leggere i comandi** digitati dall'utente, distinguendo cifre, lettere e spazi. Nessuno degli sviluppatori si mette a scrivere da zero un generatore di numeri a caso, una radice quadrata o un riconoscitore di lettere: sono problemi già risolti, e le soluzioni sono raccolte in **librerie** pronte all'uso.

Finora abbiamo usato funzioni scritte da altri senza dirlo: `printf`, `scanf`, `getchar`, `putchar` sono **funzioni di libreria**. In questo capitolo guardiamo sotto il cofano: che cos'è una funzione, che cosa significa `#include`, come si legge la documentazione di una funzione, e quali funzioni utili offre la libreria standard del C (numeri casuali, matematica, caratteri, tempo). Vedremo anche che alcune funzioni comode **non sono standard** e legano il programma a un sistema operativo.

Quando saremo capaci di *usare* le funzioni degli altri, nel prossimo capitolo impareremo a *scriverne di nostre*.

## Definizioni chiave

* **Funzione:** blocco di codice con un nome, che riceve zero o più dati (**parametri**), svolge un compito e può restituire un risultato (**valore restituito**).
* **Funzione di libreria:** funzione già scritta e già compilata, raccolta in una libreria; il programma la usa senza conoscerne il codice.
* **Header (`.h`):** file di testo che contiene i **prototipi** delle funzioni di una libreria; si include con `#include`.
* **Prototipo (firma):** riga che descrive una funzione: tipo del risultato, nome, tipo dei parametri. Per esempio `double sqrt(double x);`.
* **Linker:** programma che unisce il codice del nostro programma al codice già compilato delle funzioni di libreria che usa.
* **Numero pseudo-casuale:** numero che sembra casuale ma è calcolato da un algoritmo a partire da un **seme**.
* **Seme (*seed*):** valore iniziale del generatore pseudo-casuale; stesso seme, stessa sequenza.
* **Funzione non standard:** funzione offerta da un compilatore o da un sistema operativo ma non prevista dallo standard del C; funziona solo dove esiste.
* **Portabilità:** capacità di un programma di essere compilato ed eseguito, senza modifiche, su sistemi e compilatori diversi.

## 12.1 Che cos'è una funzione di libreria

Una funzione è una **scatola nera**: entrano dei dati, esce un risultato, e a noi interessa *che cosa* fa, non *come* lo fa.

![Una funzione come scatola nera: parametri in ingresso, valore restituito in uscita](../immagini/cap12_scatola_nera.png)

`sqrt(16.0)` è una scatola nera con un solo parametro, il numero `16.0`, che restituisce `4.0`. Non sappiamo con quale algoritmo calcoli la radice, e non ci serve saperlo.

### Il prototipo e l'header

Per usare una funzione il compilatore deve conoscerne la **firma**: come si chiama, quanti parametri vuole, di che tipo, e di che tipo è il risultato. La firma si chiama **prototipo** ed è raccolta, insieme a quelle delle funzioni sorelle, in un file di intestazione, l'**header**.

```c
double sqrt(double x);        // da <math.h>: un parametro double, restituisce un double
int    rand(void);            // da <stdlib.h>: nessun parametro, restituisce un int
void   srand(unsigned int seme);   // da <stdlib.h>: restituisce niente (void)
```

Lo si legge così: «`sqrt` riceve un `double` e restituisce un `double`». La direttiva `#include <math.h>` fa copiare dal **preprocessore** il contenuto dell'header nel nostro file (Capitolo 5): da quel momento il compilatore conosce `sqrt` e può controllare che la usiamo bene.

### Dove sta il codice della funzione?

L'header contiene solo il prototipo, **non il codice**. Il codice di `sqrt` è già compilato dentro una libreria, che sul PC è un file; il **linker**, ultima fase della compilazione (sezione 5.4), lo unisce al nostro programma. Se dimentichiamo l'`#include` il compilatore non conosce la firma (avviso di *implicit declaration*); se la libreria non c'è, a fermarsi è il linker (`undefined reference`).

| Elemento | Che cosa contiene | Chi se ne occupa |
|---|---|---|
| Header `math.h` | prototipi (le firme) | preprocessore e compilatore |
| Libreria | codice già compilato | linker |
| Il nostro `.c` | il nostro codice | compilatore |

Con `gcc`, le funzioni di `math.h` richiedono in alcuni sistemi l'opzione `-lm` per dire al linker di cercare la libreria matematica; con MinGW non serve.

### Come si legge la documentazione

Di una funzione si cercano sempre cinque cose:

1. **l'header** da includere;
2. **il prototipo**: tipi dei parametri e del risultato;
3. **che cosa fa**, con eventuali condizioni (per esempio `sqrt` non accetta numeri negativi);
4. **che cosa restituisce**, anche in caso di errore;
5. **un esempio**.

Il sito di riferimento è `cplusplus.com/reference/` (sezioni `cstdlib`, `cmath`, `cctype`, `ctime`) e le pagine `man` su Linux. Imparare a leggere una pagina di documentazione è più utile che imparare a memoria le funzioni.

## 12.2 Numeri pseudo-casuali

L'app FitRun deve scegliere l'esercizio del giorno a caso. Come fa un computer a «tirare a caso»?

### Un computer può «tirare a caso»?

Un computer è un **sistema deterministico**: a parità di dati di partenza esegue sempre le stesse istruzioni e produce sempre lo stesso risultato. Per questo **un computer non può generare numeri davvero casuali** con il solo software.

Esistono però **algoritmi** che producono sequenze di numeri che *sembrano* casuali: non si riconosce uno schema a occhio e i valori sono distribuiti in modo uniforme. Sono i numeri **pseudo-casuali**, e l'algoritmo che li produce è un **generatore di numeri pseudo-casuali** (in inglese *PRNG, Pseudo-Random Number Generator*).

| | Casuale vero | Pseudo-casuale |
|---|---|---|
| Da dove viene | Fenomeni fisici (rumore elettrico, decadimento radioattivo, movimenti del mouse…) | Un algoritmo, cioè un calcolo |
| Si può prevedere? | No | Sì, se si conoscono l'algoritmo e il punto di partenza |
| Si può ripetere? | No | Sì: stesso punto di partenza → stessa sequenza |
| Esempi d'uso | Crittografia, sicurezza | Giochi, simulazioni, esercizi, test |

> **Attenzione:** `rand()` va bene per giochi ed esercizi, **non** per generare password o chiavi di sicurezza, proprio perché è prevedibile.

Il generatore parte da un numero iniziale, il **seme**, e ogni volta calcola il numero successivo a partire dal precedente con una formula: stesso seme, stessa sequenza.

> **Approfondimento: il generatore lineare congruenziale (LCG).**
>
> Uno dei generatori più semplici è il **generatore lineare congruenziale** (*Linear Congruential Generator*):
>
> ```text
> x_nuovo = (a · x_vecchio + c) mod m
> ```
>
> dove `a`, `c` e `m` sono costanti scelte con cura. Ecco un generatore «fatto in casa»:
>
> ```c
> #include <stdio.h>
>
> int main(void) {
>     unsigned int x = 7;   // il seme: provate a cambiarlo
>     int i;
>
>     for (i = 0; i < 5; i++) {
>         x = (1103515245 * x + 12345) % 32768;   // formula del generatore
>         printf("%u\n", x);
>     }
>     return 0;
> }
> ```
>
> Eseguendolo più volte si ottiene **sempre la stessa sequenza** (qui 21812, 20317, 20690, 5539, 4256): i numeri sembrano casuali, ma sono calcolati. Cambiando il seme cambia tutta la sequenza. È ciò che succede, in modo più sofisticato, dentro `rand()`.

### Le funzioni della libreria standard

| Funzione / costante | Header | Che cosa fa |
|---|---|---|
| `rand()` | `<stdlib.h>` | Restituisce il **numero successivo** della sequenza pseudo-casuale: un intero tra `0` e `RAND_MAX` (estremi compresi) |
| `srand(seme)` | `<stdlib.h>` | (*seed rand*) **Inizializza** il generatore con il seme indicato: semi diversi, sequenze diverse |
| `RAND_MAX` | `<stdlib.h>` | Costante: il valore massimo che `rand()` può restituire |
| `time(NULL)` | `<time.h>` | Restituisce l'ora corrente come **numero di secondi** trascorsi dal 1° gennaio 1970 |
| `NULL` | `<stdlib.h>`, `<stdio.h>` e altri | Costante che indica «nessun indirizzo, nessun valore» |

> **Approfondimento: le costanti standard.**
>
> L'uso di costanti standard come `RAND_MAX` e `NULL` **alza il livello di astrazione** del linguaggio e rende il programma **indipendente dall'architettura** (processore, sistema operativo, compilatore).
>
> Esempio concreto: `RAND_MAX` **non ha lo stesso valore ovunque**.
>
> | Ambiente | Valore di `RAND_MAX` |
> |---|---|
> | Windows (compilatori Microsoft, MinGW, Dev-C++, Code::Blocks) | 32767 |
> | Linux (gcc con glibc) | 2147483647 |
>
> Lo standard garantisce solo che sia **almeno 32767**. Se scriviamo `RAND_MAX` invece di un numero, il programma funziona su qualsiasi macchina. Altre costanti dello stesso tipo: `EOF`, e `INT_MAX` e `INT_MIN` (in `<limits.h>`, sezione 12.5).
>
> Per vedere il valore sul proprio PC:
>
> ```c
> #include <stdio.h>
> #include <stdlib.h>
>
> int main(void) {
>     printf("RAND_MAX su questo computer vale %d\n", RAND_MAX);
>     return 0;
> }
> ```

### La metafora del mazzo di carte

Immaginiamo il generatore come un **mazzo di carte già mescolato**, con carte numerate da 0 a `RAND_MAX`. L'ordine delle carte è deciso una volta per tutte: nessuno lo rimescola mentre giochiamo.

| Nel programma | Nel mazzo di carte |
|---|---|
| Generatore pseudo-casuale | Un mazzo già mescolato, sempre nello stesso ordine |
| `rand()` | Pesco la carta in cima al mazzo |
| Più chiamate a `rand()` | Pesco le carte una dopo l'altra: è la **sequenza** |
| Seme | Il numero del mazzo: ce ne sono tantissimi, ognuno mescolato in modo diverso |
| `srand(n)` | Scelgo il mazzo numero `n` |
| Nessuna `srand()` | Uso sempre il mazzo numero 1 |
| `srand(time(NULL))` | Scelgo il mazzo in base all'orologio: ogni secondo un mazzo diverso |

### Il programma in quattro passi

Costruiamo il programma finale per **approssimazioni successive**.

**Passo 1: un solo `rand()`**

```c
#include <stdio.h>
#include <stdlib.h>   // rand()

int main(void) {
    int a;

    a = rand();   // pesca la prima carta del mazzo
    printf("Casuale = %d\n", a);
    return 0;
}
```

Eseguito più volte, stampa **sempre lo stesso numero**. Con MinGW:

```text
Casuale = 41
```

Ogni volta che il programma parte prendiamo lo stesso mazzo e peschiamo la stessa prima carta.

**Passo 2: tre `rand()` per vedere la sequenza**

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    int a;

    a = rand();   // prima carta
    printf("Casuale = %d\n", a);
    a = rand();   // seconda carta
    printf("Casuale = %d\n", a);
    a = rand();   // terza carta
    printf("Casuale = %d\n", a);
    return 0;
}
```

```text
Casuale = 41
Casuale = 18467
Casuale = 6334
```

I tre numeri sono **diversi tra loro**, ma rieseguendo il programma esce **sempre la stessa terna**. `rand()` non inventa numeri: legge la carta successiva di una sequenza già stabilita. La prima carta è la stessa del passo 1.

**Passo 3: `srand()` con un numero intero**

```c
#include <stdio.h>
#include <stdlib.h>   // rand(), srand()

int main(void) {
    int a;

    srand(42);   // scelgo il mazzo numero 42
    a = rand();
    printf("Casuale = %d\n", a);
    a = rand();
    printf("Casuale = %d\n", a);
    a = rand();
    printf("Casuale = %d\n", a);
    return 0;
}
```

```text
Casuale = 175
Casuale = 400
Casuale = 17869
```

Con un seme diverso la sequenza **cambia**, ma con lo stesso seme è sempre la stessa: abbiamo cambiato mazzo, ma è sempre quel mazzo. Senza `srand()` il generatore si comporta come se fosse stato chiamato `srand(1)`. Un seme fisso è utile quando si vuole **ripetere un esperimento** o cercare un errore nel programma.

**Passo 4: `srand(time(NULL))`, il programma finale**

Per avere un mazzo diverso a ogni esecuzione serve un seme che cambi da solo: l'**ora corrente**, data da `time(NULL)`.

```c
#include <stdio.h>    // printf
#include <stdlib.h>   // rand(), srand(), RAND_MAX, NULL
#include <time.h>     // time()

int main(void) {
    int a;

    srand(time(NULL));   // (seed rand) inizializza il generatore con un seme:
                         // usando l'ora corrente il seme cambia a ogni esecuzione,
                         // quindi cambia anche la sequenza generata.
                         // time() ha la risoluzione di 1 secondo: due esecuzioni
                         // nello stesso secondo producono la stessa sequenza.
    a = rand();          // estrae il numero successivo (tra 0 e RAND_MAX)
    printf("Casuale = %d\n", a);
    a = rand();          // ogni chiamata dà il numero successivo della sequenza
    printf("Casuale = %d\n", a);
    a = rand();
    printf("Casuale = %d\n", a);
    return 0;
}
```

Esempio di output (a ogni esecuzione cambia):

```text
Casuale = 9034
Casuale = 22816
Casuale = 3781
```

È `rand()` a generare il numero; `printf()` si limita a stamparlo.

| Passo | Riga di inizializzazione | Nel mazzo | Risultato a ogni esecuzione |
|---|---|---|---|
| 1 | nessuna | mazzo n. 1, prima carta | sempre lo stesso numero |
| 2 | nessuna | mazzo n. 1, prime tre carte | sempre la stessa sequenza |
| 3 | `srand(42);` | mazzo n. 42 | sempre la stessa sequenza, diversa dalla precedente |
| 4 | `srand(time(NULL));` | un mazzo diverso ogni secondo | sequenza diversa |

I numeri dei passi 1–3 valgono per MinGW (Code::Blocks): con un altro compilatore `rand()` può percorrere un'altra sequenza. Che sia sempre la stessa a ogni esecuzione, invece, vale ovunque.

### Errore tipico: `srand()` dentro un ciclo

```c
// SBAGLIATO
for (i = 0; i < 5; i++) {
    srand(time(NULL));        // reimposta il seme a ogni giro...
    printf("%d\n", rand());   // ...quindi esce 5 volte lo stesso numero!
}
```

Il ciclo dura molto meno di un secondo, quindi `time(NULL)` restituisce sempre lo stesso valore. Nel mazzo di carte: a ogni giro prendo un **mazzo nuovo identico al precedente** e pesco di nuovo la prima carta.

> **Regola:** `srand()` si chiama **una sola volta**, all'inizio del `main()`, prima di qualsiasi `rand()`: si sceglie il mazzo una volta e poi si pesca.

Un secondo errore, più subdolo: non scrivere **più chiamate a `rand()` nella stessa istruzione**, per esempio `printf("%d %d", rand(), rand())`. Il C non stabilisce in quale ordine siano valutati gli argomenti, e con MinGW i numeri escono in ordine inverso rispetto a quello atteso. Si pesca una carta per istruzione.

### Numeri casuali in un intervallo

`rand()` restituisce numeri tra 0 e `RAND_MAX`, ma quasi sempre serve un intervallo più piccolo. Si usa il resto della divisione intera, `%` (sezione 9.2).

**Da 0 a N−1:**

```c
x = rand() % N;   // il resto della divisione per N va da 0 a N-1
```

**Da MIN a MAX (estremi compresi):**

```c
x = MIN + rand() % (MAX - MIN + 1);
```

Perché funziona:

1. `MAX - MIN + 1` è **quanti numeri** ci sono nell'intervallo;
2. `rand() % (MAX - MIN + 1)` dà un numero tra `0` e `MAX - MIN`;
3. sommando `MIN` si sposta tutto: si ottiene un numero tra `MIN` e `MAX`.

| Che cosa serve | Espressione | Valori possibili |
|---|---|---|
| Lancio di un dado | `1 + rand() % 6` | 1, 2, 3, 4, 5, 6 |
| Testa o croce | `rand() % 2` | 0, 1 |
| Voto da 1 a 10 | `1 + rand() % 10` | 1 … 10 |
| Numero da 10 a 20 | `10 + rand() % 11` | 10 … 20 |
| Temperatura da −5 a 35 | `-5 + rand() % 41` | −5 … 35 |
| Lettera maiuscola | `'A' + rand() % 26` | `'A'` … `'Z'` |

> **Errore frequente:** `1 + rand() % 6` non è `(1 + rand()) % 6`, che dà valori tra 0 e 5. Il `%` ha la precedenza sulla somma (sezione 9.3).

**Numero reale tra 0 e 1:**

```c
double r = (double) rand() / RAND_MAX;   // tra 0.0 e 1.0
```

Il **cast** `(double)` è indispensabile (sezione 8.5): senza, la divisione sarebbe tra interi e il risultato quasi sempre 0. Da qui si ottiene un reale in un intervallo qualsiasi:

```c
double prezzo = 5.0 + (double) rand() / RAND_MAX * (20.0 - 5.0);   // tra 5.0 e 20.0
```

> **Approfondimento:** quando `RAND_MAX + 1` non è un multiplo di N, con `rand() % N` alcuni valori escono leggermente più spesso di altri (*distorsione del modulo*). Con gli intervalli piccoli di questi esercizi la differenza è trascurabile.

### Esempi

**Lancio di un dado.**

```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main(void) {
    int dado;

    srand(time(NULL));
    dado = 1 + rand() % 6;
    printf("E' uscito: %d\n", dado);
    return 0;
}
```

**Testa o croce.**

```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main(void) {
    srand(time(NULL));
    if (rand() % 2 == 0)
        printf("TESTA\n");
    else
        printf("CROCE\n");
    return 0;
}
```

**Dieci numeri tra MIN e MAX.** L'app FitRun sceglie la durata di 10 allenamenti, tra 10 e 20 minuti.

```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main(void) {
    int i, x;
    int min = 10, max = 20;

    srand(time(NULL));   // una sola volta, fuori dal ciclo!
    for (i = 0; i < 10; i++) {
        x = min + rand() % (max - min + 1);
        printf("%d ", x);
    }
    printf("\n");
    return 0;
}
```

Esempio di output:

```text
14 20 11 17 10 19 12 15 18 13
```

### Esercizio 12.1 — L'estrazione della lotteria

La mensa della scuola organizza una lotteria: ogni studente ha un numero da 1 a N, e deve essere estratto il vincitore. Il programma legge N e stampa il numero estratto.

1. Quali sono i valori possibili? Scrivi l'espressione con `rand()` e controllala con i casi limite N = 1 e N = 2.
2. Il docente vuole poter **ripetere** l'estrazione per un'eventuale contestazione. Come si modifica il programma? Quale informazione bisogna conservare?
3. Un collega scrive `srand(time(NULL))` dentro un ciclo che estrae i tre premi. Che cosa succede? Correggi.
4. Estendi il programma: estrai tre vincitori. Che cosa può andare storto (vincitori ripetuti)? Come si potrebbe evitarlo? Dopo averlo ragionato, discutine in classe: la soluzione completa richiederà gli array.

## 12.3 `math.h`

Per calcolare la distanza percorsa tra due punti del percorso servono potenze e radici: le fornisce `math.h`. Tutte le funzioni lavorano con `double` e restituiscono un `double`.

| Funzione | Che cosa fa | Esempio | Risultato |
|---|---|---|---|
| `sqrt(x)` | radice quadrata | `sqrt(16.0)` | 4.0 |
| `pow(x, y)` | `x` elevato a `y` | `pow(2, 10)` | 1024.0 |
| `fabs(x)` | valore assoluto di un `double` | `fabs(-3.5)` | 3.5 |
| `floor(x)` | arrotonda per **difetto** (verso −∞) | `floor(2.7)`, `floor(-2.7)` | 2.0, −3.0 |
| `ceil(x)` | arrotonda per **eccesso** (verso +∞) | `ceil(2.1)`, `ceil(-2.1)` | 3.0, −2.0 |
| `round(x)` | arrotonda al più vicino (la metà si allontana da 0) | `round(2.5)`, `round(-2.5)` | 3.0, −3.0 |
| `sin(x)`, `cos(x)` | seno e coseno (`x` in **radianti**) | `cos(0.0)` | 1.0 |
| `log(x)`, `log10(x)` | logaritmo naturale e decimale | `log10(1000.0)` | 3.0 |

Il C non ha l'operatore di elevamento a potenza: `x^2` in C è uno **XOR** (sezione 9.6), non una potenza. Per elevare a potenza si usa `pow`, oppure, per il quadrato, il prodotto `x * x`.

### Esempio: la distanza tra due punti

```c
#include <stdio.h>
#include <math.h>

int main(void) {
    double x1, y1, x2, y2, distanza;

    scanf("%lf %lf %lf %lf", &x1, &y1, &x2, &y2);
    distanza = sqrt(pow(x2 - x1, 2) + pow(y2 - y1, 2));
    printf("Distanza: %.2f\n", distanza);
    return 0;
}
```

Con i punti (0, 0) e (3, 4):

```text
INPUT
0 0 3 4
OUTPUT
Distanza: 5.00
```

### Tipi del parametro e del risultato

I prototipi dicono che `sqrt`, `pow` e le altre ricevono e restituiscono `double`. Se passiamo un `int` il compilatore lo **converte** in `double` da solo (sezione 8.5); il risultato è sempre un `double`, anche quando è un numero intero come `sqrt(49)`.

```c
int lato = (int) sqrt(49);   // il cast riporta il risultato a int: 7
```

> **Controesempio:** `abs` (header `stdlib.h`) lavora con gli **interi**; `fabs` lavora con i `double`. Scrivere `abs(-3.7)` converte il numero in `int` e dà 3, non 3,7. Con i reali si usa sempre `fabs`.

### Casi limite

**Radice di un numero negativo.** `sqrt(-4.0)` non ha risultato reale: la funzione restituisce un valore speciale, `nan` (*not a number*: su qualche sistema si legge `-nan`), che `printf` stampa come testo. Il programma **non si ferma**: continua con un risultato inutilizzabile. Va controllato **prima**.

```c
if (d >= 0)
    x = sqrt(d);
else
    printf("Nessuna radice reale\n");
```

Altri valori speciali: `log(0.0)` dà `-inf` e `1.0 / 0.0` dà `inf` (infinito).

**Confronto tra reali.** I numeri reali non sono esatti (sezione 8.7) e anche le funzioni di `math.h` risentono degli arrotondamenti:

```c
printf("%d\n", 0.1 + 0.2 == 0.3);                   // stampa 0: i due valori NON sono uguali
printf("%d\n", fabs((0.1 + 0.2) - 0.3) < 1e-9);     // stampa 1: differenza trascurabile
```

Per confrontare due reali non si usa `==`: si controlla che la **differenza in valore assoluto** sia più piccola di una tolleranza (qui 10⁻⁹, scritta `1e-9`). Anche `sqrt(2.0) * sqrt(2.0)` non dà esattamente 2: dà 2,00000000000000044….

**Arrotondare con `round`.** `printf("%.0f")` e `round` non sempre coincidono con ciò che ci aspettiamo sui valori «a metà» (2,5; 3,5): conviene scegliere la funzione giusta (`floor`, `ceil`, `round`) in base al problema. Quanti pacchi servono per 25 oggetti da 10 per pacco? `ceil(25 / 10.0)` dà 3, `round` dà 3, `floor` dà 2: per un problema di contenitori serve `ceil`.

### Esercizio 12.2 — Il drone agricolo

Un drone sorvola un campo partendo dalla base nel punto (x₁, y₁) e arriva a una pianta malata nel punto (x₂, y₂), coordinate in metri. Consuma 1 % di batteria ogni 12 metri e la sua batteria ha il 90 % di carica.

1. Calcola la distanza in linea retta e la batteria consumata per l'andata. Quali sono i **dati inutili** del testo?
2. Il drone deve anche **tornare** alla base: la carica basta? Che cosa stampa il programma se non basta?
3. Quali **casi limite** vanno provati (stesso punto, punti sulla stessa retta, distanza al limite della carica)? Come si confronta una distanza con un limite quando i numeri sono `double`?
4. Quante «tappe» da 100 metri servono per percorrere la distanza? Scegli tra `floor`, `ceil`, `round` e spiega perché.

## 12.4 `ctype.h`

L'app FitRun legge i comandi dell'utente un carattere alla volta con `getchar` (Capitolo 11) e deve capire che cosa ha digitato. `ctype.h` offre funzioni che **classificano** i caratteri e che li **convertono**. Ricevono un `int` (il codice del carattere, sezione 8.4).

| Funzione | Restituisce un valore **diverso da zero** se il carattere è… |
|---|---|
| `isdigit(c)` | una cifra `'0'`…`'9'` |
| `isalpha(c)` | una lettera (maiuscola o minuscola) |
| `isupper(c)` | una lettera maiuscola |
| `islower(c)` | una lettera minuscola |
| `isspace(c)` | uno spazio, una tabulazione o un a capo |
| `toupper(c)` | *(restituisce il carattere maiuscolo; i non-lettere restano uguali)* |
| `tolower(c)` | *(restituisce il carattere minuscolo)* |

Le funzioni `is…` restituiscono **vero** (diverso da zero) o **falso** (zero), ma il «vero» non è sempre 1: dipende dal compilatore. Si usano quindi direttamente come condizione (`if (isdigit(c))`), senza confrontarle con 1.

### Esempio: contare lettere, cifre e spazi

```c
#include <stdio.h>
#include <ctype.h>

int main(void) {
    int c;
    int lettere = 0, cifre = 0, spazi = 0, altri = 0;

    c = getchar();
    while (c != '\n') {
        if (isalpha(c))
            lettere++;
        else if (isdigit(c))
            cifre++;
        else if (isspace(c))
            spazi++;
        else
            altri++;
        c = getchar();
    }
    printf("Lettere: %d, cifre: %d, spazi: %d, altri: %d\n", lettere, cifre, spazi, altri);
    return 0;
}
```

```text
INPUT
Ciao 2026, ok!
OUTPUT
Lettere: 6, cifre: 4, spazi: 2, altri: 2
```

### Esempio: da minuscole a maiuscole

```c
#include <stdio.h>
#include <ctype.h>

int main(void) {
    int c;

    c = getchar();
    while (c != '\n') {
        putchar(toupper(c));
        c = getchar();
    }
    putchar('\n');
    return 0;
}
```

```text
INPUT
Corsa 5 km
OUTPUT
CORSA 5 KM
```

### Che cosa fanno davvero

Queste funzioni sfruttano la codifica **ASCII** (sezione 8.4): le lettere maiuscole sono consecutive (`'A'` = 65 … `'Z'` = 90), le minuscole pure (`'a'` = 97 … `'z'` = 122), e ogni minuscola differisce dalla maiuscola corrispondente di 32 (un solo bit, sezione 9.6). Senza `ctype.h` si potrebbero scrivere così:

```c
if (c >= 'a' && c <= 'z')   // equivale a islower(c)
    c = c - 'a' + 'A';      // equivale a toupper(c)
```

La versione con `ctype.h` è più chiara e non dipende dalla codifica; `c - '0'` per trasformare una cifra in numero resta però la forma consueta (sezione 11.8).

> **Controesempio:** `toupper` agisce su **un** carattere, non su una parola: `toupper("ciao")` è un errore (una stringa non è un carattere). E `toupper(c)` **restituisce** il maiuscolo senza modificare `c`: va scritto `c = toupper(c);`.

### Esercizio 12.3 — I codici di un magazzino

Un magazzino codifica i prodotti con righe come `A12-b7`: lettere maiuscole e minuscole, cifre e trattini. Il programma legge una riga e deve dire se è un codice valido.

1. Una riga è valida se contiene **almeno una maiuscola, almeno una cifra** e **nessuno spazio**. Quali contatori servono? Quali sono i casi limite (riga vuota, solo spazi, solo trattini)?
2. Scrivi il programma con un ciclo `getchar` e `ctype.h`, e provalo con almeno cinque righe che coprano tutti i casi.
3. Aggiungi la **normalizzazione**: stampa il codice con tutte le lettere maiuscole. Che cosa succede ai trattini e alle cifre?

## 12.5 Altre funzioni standard

Poche altre funzioni standard rendono i programmi più robusti e permettono di osservarli.

### `abs` ed `exit` (`stdlib.h`)

`abs(n)` restituisce il valore assoluto di un **intero**. Ha un caso limite sorprendente: `abs(INT_MIN)` non può essere rappresentato (il valore positivo corrispondente supera `INT_MAX`, sezione 8.6) e con MinGW restituisce ancora `-2147483648`.

`exit(codice)` **termina subito il programma**, da qualsiasi punto. Il codice è quello di `return` nel `main` (0 = tutto bene, diverso da zero = errore, sezione 5.5). Si usa per fermarsi di fronte a un dato impossibile:

```c
if (n < 0) {
    printf("Errore: n deve essere positivo\n");
    exit(1);
}
```

### `limits.h`: i limiti dei tipi

`limits.h` definisce i limiti dei tipi interi come costanti standard (come `RAND_MAX`): `INT_MAX`, `INT_MIN`, `UINT_MAX`, `SHRT_MAX`, `LONG_MAX`, `CHAR_BIT` (bit per `char`). Sono utili per inizializzare un minimo o un massimo senza scrivere numeri a mano (sezione 11.5).

```c
#include <stdio.h>
#include <limits.h>

int main(void) {
    printf("INT_MAX = %d\n", INT_MAX);
    printf("INT_MIN = %d\n", INT_MIN);
    printf("UINT_MAX = %u\n", UINT_MAX);
    printf("Bit in un char: %d\n", CHAR_BIT);
    return 0;
}
```

```text
INT_MAX = 2147483647
INT_MIN = -2147483648
UINT_MAX = 4294967295
Bit in un char: 8
```

### `clock`: misurare il tempo di un programma (benchmark)

`clock()` (`time.h`) restituisce il tempo di processore usato finora dal programma, in «tick». Dividendo per la costante `CLOCKS_PER_SEC` si ottengono i secondi. Leggendo `clock()` prima e dopo un pezzo di codice, la differenza dice **quanto ci ha messo**: è il principio di un **benchmark**, cioè di una misura del tempo per confrontare soluzioni diverse.

Nel Capitolo 11 abbiamo confrontato la somma dei primi N interi con un ciclo (costo O(N)) e con la formula di Gauss (costo O(1)). Ora lo misuriamo.

```c
#include <stdio.h>
#include <time.h>

int main(void) {
    clock_t inizio, fine;
    unsigned long long n, somma;
    unsigned long long N = 1000000000ULL;
    double secondi;

    inizio = clock();
    somma = 0;
    for (n = 1; n <= N; n++)
        somma += n;
    fine = clock();
    secondi = (double)(fine - inizio) / CLOCKS_PER_SEC;
    printf("Ciclo   : somma = %llu in %.3f s\n", somma, secondi);

    inizio = clock();
    somma = N * (N + 1) / 2;
    fine = clock();
    secondi = (double)(fine - inizio) / CLOCKS_PER_SEC;
    printf("Formula : somma = %llu in %.3f s\n", somma, secondi);
    return 0;
}
```

Esempio di output (i tempi dipendono dal computer):

```text
Ciclo   : somma = 500000000500000000 in 0.953 s
Formula : somma = 500000000500000000 in 0.000 s
```

Il ciclo esegue un miliardo di passi; la formula, uno. Notiamo tre cose:

* `clock_t` è un tipo intero e la differenza `fine - inizio` è un intero: per ottenere secondi con la parte decimale serve il **cast** `(double)` prima della divisione, esattamente come in `(double) rand() / RAND_MAX`;
* con MinGW `CLOCKS_PER_SEC` vale 1000, quindi la risoluzione è un millisecondo: un pezzo di codice veloce dura «0.000 s». Per misurarlo si ripete molte volte, in un ciclo, e si divide per il numero di ripetizioni;
* per vedere differenze reali servono **molte ripetizioni**: una misura su poche operazioni è solo rumore.

**Un benchmark può smentire le intuizioni.** Nella sezione 9.6 abbiamo visto che `n & 1` è un modo alternativo di controllare se `n` è pari. È più veloce di `n % 2`? Misuriamo su 400 milioni di numeri:

```text
n % 2 == 0     : 200000000 pari in 0.744 s
(n & 1) == 0   : 200000000 pari in 0.764 s
```

Praticamente **nessuna differenza**: il compilatore sapeva già come tradurre bene il resto per 2. Scegliere la forma più oscura «perché è più veloce» spesso non serve a nulla, e rende il codice più difficile da leggere. **Prima si scrive codice chiaro, poi si misura, e solo se serve si ottimizza.**

Altre due regole di un benchmark corretto: si misurano **solo** le istruzioni da confrontare (niente `printf` dentro la parte misurata), e si ripete la misura più volte, perché il computer ha altri programmi in esecuzione.

## 12.6 Funzioni non standard e portabilità

Le funzioni viste finora sono **standard**: fanno parte dello standard del C e funzionano con qualsiasi compilatore su qualsiasi sistema. Alcuni compilatori, e specialmente quelli per Windows, offrono altre funzioni comode che **non sono standard**.

| Funzione | Header | Che cosa fa | Standard? |
|---|---|---|---|
| `getch()` | `<conio.h>` | legge un tasto **senza aspettare Invio** e senza mostrarlo | no |
| `getche()` | `<conio.h>` | come `getch`, ma mostra il tasto | no |
| `kbhit()` | `<conio.h>` | dice se è stato premuto un tasto (non si ferma ad aspettarlo) | no |
| `Sleep(ms)` | `<windows.h>` | ferma il programma per `ms` millisecondi | no (solo Windows) |
| `system("cls")` | `<stdlib.h>` | pulisce lo schermo | la funzione sì, l'**argomento** no |
| `system("pause")` | `<stdlib.h>` | «Premere un tasto per continuare…» | la funzione sì, l'**argomento** no |

`system(comando)` è una funzione standard, ma passa una **stringa al sistema operativo**, e il comando funziona solo se quel sistema lo conosce: `cls` e `pause` esistono in Windows; in Linux e macOS lo schermo si pulisce con `clear` e `pause` non esiste.

### Esempio: un menu che non aspetta Invio

```c
#include <stdio.h>
#include <stdlib.h>
#include <conio.h>
#include <windows.h>

int main(void) {
    int scelta;

    system("cls");
    printf("FitRun - menu\n");
    printf("1) Corsa\n");
    printf("2) Nuoto\n");
    printf("0) Esci\n");
    scelta = getch();            // un tasto, senza premere Invio
    if (scelta == '1')
        printf("Corsa selezionata\n");
    else if (scelta == '2')
        printf("Nuoto selezionato\n");
    Sleep(1000);                 // pausa di un secondo
    return 0;
}
```

Questo programma funziona con MinGW (Code::Blocks) su Windows, ma **non compila** altrove: `conio.h` e `windows.h` non esistono con `gcc` su Linux.

### Portabilità: quando legarsi a un sistema?

Le costanti standard come `RAND_MAX` hanno lo scopo di rendere il programma **indipendente** dal sistema. Una funzione non standard fa il contrario: lo **lega** a un compilatore o a un sistema operativo. Nasce una regola di giudizio:

| Situazione | Funzioni non standard |
|---|---|
| Menu e piccoli giochi per il laboratorio (stessi PC, stesso compilatore) | accettabili, **dichiarando** nel commento iniziale che il programma è per Windows |
| Programma da consegnare a qualcuno che non conosciamo, da compilare altrove, da conservare per anni | da evitare |
| Codice che deve girare su più sistemi (Windows, Linux, macOS, microcontrollori) | vietate: solo funzioni standard |

La soluzione standard più vicina a `getch` è `getchar`, che però aspetta Invio. Per pulire lo schermo in modo portabile non c'è una funzione standard: si stampano alcune righe vuote. **La comodità di oggi diventa un costo domani**, quando il programma va spostato.

### Esercizio 12.4 — Il menu di FitRun «per tutti»

Il programma della sezione precedente deve girare anche sui computer Linux del laboratorio di un'altra scuola.

1. Elenca **tutte** le righe del programma che non sono portabili e spiega perché.
2. Riscrivilo usando solo funzioni standard: che cosa si perde (non vedere il tasto, dover premere Invio, la pausa)?
3. Un collega propone di tenere `conio.h` e aggiungere un commento «solo Windows». In quali condizioni accetteresti? In quali no?

## 12.7 Verso le funzioni proprie

Finora abbiamo **usato** funzioni scritte da altri. L'app FitRun, per crescere, ha bisogno di funzioni **sue**: `calcola_calorie`, `scegli_esercizio`, `stampa_menu`. Scriverle è l'argomento del **Capitolo 13**: prototipo, definizione e chiamata; parametri e `return`; il passaggio per valore e l'ambiente di esecuzione (la pila delle chiamate); le funzioni ricorsive; la visibilità delle variabili; i puntatori di base, che finalmente spiegano il `&` di `scanf`; la divisione del programma in più file. Da quel capitolo in poi ogni programma sarà scritto con funzioni.

## Domande di comprensione

1. Che cos'è una funzione di libreria? Che differenza c'è tra header, prototipo e libreria, e quale fase della compilazione si occupa di ciascuno?
2. Che cosa succede se si usa `sqrt` senza `#include <math.h>`? E se l'header c'è ma la libreria non viene trovata?
3. Perché un computer non può generare numeri davvero casuali? Che cos'è il seme e che cosa produce lo stesso seme?
4. Spiega con la metafora del mazzo di carte che cosa fanno `rand()`, `srand(42)` e `srand(time(NULL))`. Perché senza `srand` esce sempre la stessa sequenza?
5. Perché `srand(time(NULL))` dentro un ciclo produce sempre lo stesso numero? Dove va scritta?
6. Scrivi l'espressione per un numero tra 5 e 15, e spiega perché funziona. Perché `(double) rand() / RAND_MAX` richiede il cast?
7. Che cosa succede con `sqrt(-4.0)`? Come si confrontano due numeri reali e perché `==` non basta? Quando serve `ceil` invece di `round`?
8. Perché le funzioni `is…` di `ctype.h` non si confrontano con 1? Che differenza c'è tra `toupper(c);` e `c = toupper(c);`?
9. Come si misura il tempo di un pezzo di codice con `clock`? Perché serve il cast e perché bisogna ripetere l'operazione molte volte?
10. Che cosa significa «non standard»? Fai due esempi e spiega perché `system("cls")` è un caso particolare. Quando è accettabile usarle?

## Riferimenti

* `rand`: [cplusplus.com/reference/cstdlib/rand](https://cplusplus.com/reference/cstdlib/rand/)
* `srand`: [cplusplus.com/reference/cstdlib/srand](https://cplusplus.com/reference/cstdlib/srand/)
* `time`: [cplusplus.com/reference/ctime/time](https://cplusplus.com/reference/ctime/time/)
* `clock`: [cplusplus.com/reference/ctime/clock](https://cplusplus.com/reference/ctime/clock/)
* `math.h`: [cplusplus.com/reference/cmath](https://cplusplus.com/reference/cmath/)
* `ctype.h`: [cplusplus.com/reference/cctype](https://cplusplus.com/reference/cctype/)
* `limits.h`: [cplusplus.com/reference/climits](https://cplusplus.com/reference/climits/)
