# CAPITOLO 14: Array monodimensionali

## Introduzione e caso di studio

Sotto l'asfalto di una strada che porta in città c'è una **spira**: un sensore che si accorge di ogni veicolo che le passa sopra. Il comune vuole un programma che, a fine giornata, legga i **24 conteggi** orari (quanti veicoli sono passati dalle 0 alle 1, dalle 1 alle 2, …, dalle 23 alle 24) e risponda ad alcune domande: quanti veicoli in tutto? Qual è l'**ora di punta**? In quante ore il traffico ha superato la soglia di congestione?

Con quello che sappiamo finora servirebbero 24 variabili:

```c
int hours0, hours1, hours2, hours3, /* ... */ hours23;
```

e 24 `scanf`, una somma con 24 termini scritti a mano, 23 confronti per trovare il massimo. Nessun ciclo può aiutare, perché `hours0`, `hours1`, … sono nomi diversi: non c'è un modo di scrivere «la variabile numero `i`». E se domani i conteggi diventassero uno ogni quarto d'ora, le variabili sarebbero 96.

Serve un modo per dare **un solo nome** a tutti i 24 valori e scegliere quello che interessa con un **numero**. È l'**array** (o **vettore**): 24 caselle una dopo l'altra, che si chiamano `vehicles[0]`, `vehicles[1]`, …, `vehicles[23]`. Il numero tra parentesi quadre, l'**indice**, può essere una variabile: con un ciclo `for` la stessa istruzione lavora su tutte le caselle.

In questo capitolo vediamo come si dichiara e si inizializza un array, come lo si scorre con un ciclo, gli algoritmi di base (somma, media, massimo, conteggi, ricerca, frequenze), che cosa succede se si esce dai limiti, come si passa un array a una funzione e, per finire, come la ricorsione del Capitolo 13 lavora sugli array. Il sensore del traffico ci accompagna in tutte le sezioni.

## Definizioni chiave

* **Array (vettore):** sequenza di elementi **dello stesso tipo**, memorizzati uno dopo l'altro e raggiunti con un unico nome e un indice.
* **Elemento:** ognuna delle caselle dell'array; si usa come una variabile del tipo dell'array.
* **Indice:** numero intero che individua un elemento; in C va da `0` a `N − 1`.
* **Dimensione:** il numero di elementi dell'array, fissato nella dichiarazione con una costante.
* **Memoria contigua:** gli elementi occupano celle di memoria consecutive, senza spazi tra l'uno e l'altro.
* **Inizializzatore:** l'elenco di valori tra graffe, `{10, 20, 30}`, che dà il valore iniziale agli elementi.
* **Dimensione fisica e dimensione logica:** la fisica è il numero di caselle dichiarate (la **capacità**); la logica è il numero di caselle davvero usate, tenuto in una variabile.
* **Accesso fuori dai limiti:** uso di un indice minore di 0 o maggiore di `N − 1`; il C non lo controlla e il comportamento è **indefinito**.
* **Array come parametro:** la funzione riceve l'**indirizzo** del primo elemento, quindi lavora sull'array del chiamante e può modificarlo.
* **Vettore delle frequenze (dei contatori):** array in cui l'elemento `k` conta quante volte si è presentato il valore `k`.
* **Memoization:** tecnica che salva in un array i risultati già calcolati da una funzione, per non ricalcolarli.

## 14.1 Che cos'è un array

### Dichiarazione e indici

Un array si dichiara scrivendo il tipo degli elementi, il nome e, tra parentesi quadre, la **dimensione**:

```c
int vehicles[24];
```

Si legge: «`vehicles` è un array di 24 `int`». Gli elementi sono `vehicles[0]`, `vehicles[1]`, …, `vehicles[23]`: l'indice del primo è **0** e quello dell'ultimo è **23**, cioè la dimensione meno uno. Nel caso del sensore l'indice coincide con l'ora: `vehicles[0]` conta i veicoli passati dalla mezzanotte all'una, `vehicles[23]` quelli dell'ultima ora.

Perché si parte da 0? Perché l'indice dice **di quante caselle spostarsi** dall'inizio dell'array: il primo elemento è all'inizio, cioè a distanza 0. Lo vedremo nella figura qui sotto.

La dimensione è un numero fisso, deciso quando si scrive il programma. Si scrive quasi sempre con una costante simbolica (Capitolo 5), così si cambia in un punto solo:

```c
#define HOURS 24

int vehicles[HOURS];
```

Un elemento si usa **esattamente come una variabile** del suo tipo: si assegna, si stampa, si incrementa, si legge con `scanf`. L'indice può essere una costante, una variabile o un'espressione intera:

```c
#include <stdio.h>

#define HOURS 24

int main(void) {
    int vehicles[HOURS];
    int hour;

    vehicles[7] = 920;
    vehicles[8] = 1150;
    vehicles[9] = 760;

    printf("Dalle 7 alle 8: %d veicoli in piu'\n", vehicles[8] - vehicles[7]);

    hour = 9;
    printf("Alle %d: %d veicoli\n", hour, vehicles[hour]);
    vehicles[hour]++;
    printf("Dopo la correzione: %d\n", vehicles[hour]);
    printf("Ora successiva alle 7: %d veicoli\n", vehicles[7 + 1]);
    return 0;
}
```

```text
Dalle 7 alle 8: 230 veicoli in piu'
Alle 9: 760 veicoli
Dopo la correzione: 761
Ora successiva alle 7: 1150 veicoli
```

Le altre 21 caselle esistono, ma non le abbiamo assegnate: contengono valori casuali, e il programma non le usa.

Attenzione alle parentesi quadre, che hanno due significati diversi. Nella **dichiarazione** `int vehicles[24];` il numero è la **dimensione**; in un'**istruzione** come `vehicles[9] = 760;` il numero è l'**indice** di un elemento. `vehicles[24]` nella dichiarazione è corretto; in un'istruzione, invece, è un errore, perché l'elemento di indice 24 non esiste (sezione 14.5).

### Un array in memoria

Gli elementi di un array stanno in memoria **uno dopo l'altro**, senza spazi. Ogni `int` occupa 4 byte (Capitolo 8), quindi, se il primo elemento comincia all'indirizzo `0x1000`, il secondo comincia a `0x1004`, il terzo a `0x1008`, e l'elemento di indice `i` a `0x1000 + 4 · i`. Gli indirizzi si scrivono di solito in **esadecimale**: è così che li stampa `printf` con `%p` (sezione 13.3).

![Mappa della RAM a quadretti (un quadretto = 1 byte, una riga = 16 byte, indirizzi esadecimali con la parte alta a sinistra e la cifra bassa in alto): i 24 elementi di vehicles occupano 6 righe intere, da 0x1000 a 0x105F, tra la variabile hour e altri dati](../immagini/cap14_array_memoria.png)

Nella figura la RAM è disegnata come una **mappa di memoria**: ogni quadretto è un byte e ogni riga ne contiene 16. L'indirizzo di un quadretto si legge come nella tabella ASCII del Capitolo 8: si accosta l'intestazione della **riga** (la parte alta) alla cifra della **colonna** (la parte bassa). Per esempio `vehicles[5]` comincia nella riga `0x101`, colonna `4`: il suo indirizzo è `0x1014`, e infatti `0x1000 + 4 · 5 = 0x1000 + 0x14 = 0x1014`.

Ogni elemento occupa quattro quadretti, quindi una riga contiene quattro `int` e i 24 elementi riempiono esattamente sei righe: 96 byte, da `0x1000` a `0x105F`. L'array è un blocco unico, senza buchi: dopo l'ultimo byte di una riga si prosegue con il primo byte della riga successiva. Ma non è solo: subito prima e subito dopo ci sono altri dati del programma, come la variabile `hour`. Lo ricorderemo nella sezione 14.5, quando vedremo che cosa succede usando un indice fuori dai limiti.

È per questo che l'accesso a un elemento è immediato, qualunque sia l'indice: il programma non deve «scorrere» le caselle precedenti, ma calcola subito l'indirizzo con una moltiplicazione e una somma. Ed è per questo che l'indice parte da 0: `vehicles[0]` sta proprio all'indirizzo di partenza, a distanza 0. Gli indirizzi sono gli stessi che abbiamo visto con i puntatori (sezione 13.6): `&vehicles[i]` è l'indirizzo dell'elemento `i`, e si usa con `scanf`:

```c
scanf("%d", &vehicles[i]);
```

### Che cosa non si può dichiarare

Il compilatore rifiuta le dichiarazioni scritte male:

| Dichiarazione | Che cosa succede |
|---|---|
| `int hours[24];` | corretta: un array di 24 `int` |
| `int hours;` | corretta, ma è un solo `int`, non un array |
| `int hours(24);` | errore: la dimensione va tra parentesi **quadre** |
| `vettore hours[24];` | errore: `vettore` non è un tipo del C |
| `int 24ore[24];` | errore: un nome non può cominciare con una cifra |

La dimensione è un numero **costante**. Il C11 permetterebbe anche `int v[n];` con `n` letto da tastiera (*array a lunghezza variabile*), ma è una caratteristica facoltativa, che non tutti i compilatori offrono, e un `n` troppo grande blocca il programma senza preavviso: **nel corso non si usa**. Quando il numero di dati non si conosce in anticipo, si dichiara un array abbastanza grande e si tiene il conto dei dati usati (sezione 14.3).

### Esercizio 14.1 — La settimana del meteo

Una stazione meteo registra la temperatura massima di ogni giorno della settimana, da lunedì a domenica, in gradi interi (anche sotto zero).

1. Quanti elementi servono? Di che tipo? Scrivi la dichiarazione con una costante simbolica. Quale indice ha il giovedì, quale la domenica?
2. Scrivi un programma che assegna a mano tre temperature (lunedì, mercoledì, domenica) e stampa la differenza tra domenica e lunedì. Quale elemento resterebbe da assegnare se volessi stampare anche il martedì?
3. Il testo dice che la stazione registra anche l'umidità e la pressione: servono per questo programma? Se servissero, conviene metterle nello stesso array delle temperature? Perché?

## 14.2 Inizializzazione e `sizeof`

### L'inizializzatore

Come una variabile, un array si può inizializzare nella dichiarazione, con un elenco di valori tra graffe:

```c
int bands[4] = {450, 4270, 3950, 3410};
```

Valgono tre regole, che conviene vedere tutte insieme:

1. **Inizializzazione completa:** tanti valori quanti gli elementi; il primo va nell'elemento 0, il secondo nell'1, e così via.
2. **Inizializzazione parziale:** se i valori sono **meno** degli elementi, quelli mancanti valgono **0**. Per azzerare tutto l'array basta quindi `= {0}`.
3. **Dimensione ricavata:** se le parentesi quadre sono vuote, il compilatore conta i valori e dà all'array quella dimensione.

```c
#include <stdio.h>

int main(void) {
    int complete[5] = {10, 20, 30, 40, 50};
    int partial[5] = {9, 5};
    int zeros[5] = {0};
    int f[] = {15, 8, 23, 4, 42, 16, 7};
    int i;

    for (i = 0; i < 5; i++) {
        printf("%4d%4d%4d\n", complete[i], partial[i], zeros[i]);
    }
    printf("f ha %zu elementi\n", sizeof f / sizeof f[0]);
    return 0;
}
```

```text
  10   9   0
  20   5   0
  30   0   0
  40   0   0
  50   0   0
f ha 7 elementi
```

Se invece i valori sono **più** degli elementi, per esempio `double pesi[3] = {1.5, 2.0, 0.8, 1.2};`, il `gcc` 8.1 dà un avviso e scarta il valore in più:

```text
warning: excess elements in array initializer
```

Per noi è un errore come un altro: il comando di compilazione del corso non deve dare **alcun** avviso.

### Array non inizializzati

Un array **locale** non inizializzato contiene valori casuali, esattamente come una variabile locale (sezione 13.5): sono i byte rimasti nella pila da chiamate precedenti. Un array **globale** o `static`, invece, sta nel segmento dati e parte con tutti gli elementi a zero. Se un algoritmo ha bisogno di partire da zero (per esempio per contare), l'array si inizializza in modo esplicito con `= {0}`, senza contare sulla posizione in memoria.

### Quanti elementi? `sizeof`

L'operatore `sizeof` (Capitolo 8) applicato a un array dà i byte **dell'intero array**; diviso per i byte di un elemento dà il numero di elementi:

```c
#include <stdio.h>

#define HOURS 24

int main(void) {
    int vehicles[HOURS];
    double temperatures[7];
    char code[3];

    printf("veicoli:     %2zu byte, %2zu elementi\n",
           sizeof vehicles, sizeof vehicles / sizeof vehicles[0]);
    printf("temperature: %2zu byte, %2zu elementi\n",
           sizeof temperatures, sizeof temperatures / sizeof temperatures[0]);
    printf("sigla:       %2zu byte, %2zu elementi\n",
           sizeof code, sizeof code / sizeof code[0]);
    return 0;
}
```

```text
veicoli:     96 byte, 24 elementi
temperature: 56 byte,  7 elementi
sigla:        3 byte,  3 elementi
```

`sizeof` non legge gli elementi: il compilatore conosce la dimensione dalla dichiarazione, per questo non importa che gli array non siano inizializzati. La formula `sizeof v / sizeof v[0]` è utile soprattutto con la dimensione ricavata (`int f[] = {…}`), quando nessuno ha scritto il numero degli elementi. Ha però un limite importante: **non funziona dentro una funzione** che riceve l'array come parametro (sezione 14.6). Per questo nei programmi del corso la dimensione si tiene di solito in una costante simbolica.

### Che cosa non si può fare con un array intero

Un array non è una variabile come le altre: con l'array **intero** si possono fare pochissime cose. In particolare:

* **non si assegna:** `today = yesterday;` dà l'errore `assignment to expression with array type`. Per copiare un array si copia un elemento alla volta, con un ciclo:

  ```c
  for (i = 0; i < HOURS; i++) {
      today[i] = yesterday[i];
  }
  ```

* **non si confronta:** `today == yesterday` compila senza avvisi, ma confronta gli **indirizzi** dei due array, non i loro contenuti, e quindi è sempre falso. Per sapere se due array sono uguali si confrontano gli elementi uno a uno (Esercizio 14.4);
* **non si legge né si stampa in un colpo:** `printf` e `scanf` non hanno un segnaposto per un array di numeri; serve un ciclo (sezione 14.3).

### Esercizio 14.2 — Il campionato

Una squadra di pallavolo registra i punti segnati in ciascuna delle prime partite del campionato.

1. Per ogni dichiarazione, di' quanti elementi ha l'array, quanto valgono gli elementi e se compila senza avvisi:
   `int a[5] = {25, 23};` — `int b[] = {25, 23, 18};` — `int c[3] = {25, 23, 18, 25};` — `int d[4] = {0};` — `int e[4];`
2. Che cosa stampa `printf("%zu", sizeof b / sizeof b[0]);`? E `printf("%zu", sizeof b);`?
3. Le partite del campionato sono 22, ma il programma deve funzionare anche se il calendario cambia: come scrivi la dichiarazione? Quale dato del problema stabilisce la dimensione, e quale invece la riempie?

## 14.3 Cicli sugli array

### Il ciclo canonico

La forza dell'array è che l'indice può essere la variabile di un ciclo. Il ciclo che visita **tutti** gli elementi è sempre lo stesso:

```c
for (i = 0; i < N; i++) {
    /* lavora su v[i] */
}
```

`i` parte da 0 (il primo indice) e si ferma **prima** di arrivare a `N`, cioè all'ultimo indice valido `N − 1`. Il confronto è `<`, non `<=`: con `i <= N` l'ultimo giro userebbe `v[N]`, che non esiste (sezione 14.5).

Ecco il programma del sensore che legge i conteggi e li stampa incolonnati. Per provarlo senza scrivere ogni volta 24 numeri, la costante `HOURS` è abbassata a 6: è uno dei vantaggi della costante simbolica, che si cambia in un punto solo e il programma resta corretto.

```c
#include <stdio.h>

#define HOURS 6      /* 24 nel programma vero; 6 per provarlo */

int main(void) {
    int vehicles[HOURS];
    int i;

    for (i = 0; i < HOURS; i++) {
        scanf("%d", &vehicles[i]);
    }

    printf("Ora   Veicoli\n");
    for (i = 0; i < HOURS; i++) {
        printf("%2d:00 %7d\n", i, vehicles[i]);
    }
    return 0;
}
```

```text
INPUT
120 80 55 40 45 110
OUTPUT
Ora   Veicoli
 0:00     120
 1:00      80
 2:00      55
 3:00      40
 4:00      45
 5:00     110
```

Lettura e stampa stanno in due cicli separati: prima si **memorizzano** tutti i dati, poi si **elaborano**. È proprio questo che un array permette e che con una sola variabile, nel Capitolo 11, non si poteva fare: i dati letti restano disponibili e si possono usare tutte le volte che serve, in qualunque ordine.

### Altri modi di scorrere un array

Cambiando i tre pezzi del `for` si visita l'array in altri modi. Con `int v[] = {5, 12, 7, 3, 9, 14, 1, 8, 6, 11};`, cioè 10 elementi:

| Ciclo | Elementi visitati | Stampa |
|---|---|---|
| `for (i = 0; i < 10; i++)` | tutti, in ordine | `5 12 7 3 9 14 1 8 6 11` |
| `for (i = 9; i >= 0; i--)` | tutti, al contrario | `11 6 8 1 14 9 3 7 12 5` |
| `for (i = 0; i < 10; i += 2)` | indici pari | `5 7 9 1 6` |
| `for (i = 1; i < 10; i += 2)` | indici dispari | `12 3 14 8 11` |
| `for (i = 0; i < 4; i++)` | i primi quattro | `5 12 7 3` |
| `for (i = 9; i >= 0; i -= 3)` | uno ogni tre, dal fondo | `11 1 3 5` |

Nel ciclo al contrario si parte da `N − 1` (non da `N`) e la condizione è `i >= 0` (non `i > 0`, che salterebbe il primo elemento). Attenzione a non confondere l'**indice** con il **valore**: nella riga degli «indici pari» si stampano `v[0]`, `v[2]`, `v[4]`, … qualunque sia il loro valore, e `v[2]` vale 7.

Ogni `for` si può scrivere come `while`, con l'inizializzazione prima del ciclo e l'incremento in fondo al corpo:

```c
i = 0;
while (i < N) {
    printf("%d ", v[i]);
    i++;
}
```

### Quando i dati non si sanno in anticipo: capacità e contatore

Spesso non si sa quanti dati arriveranno. Il sensore portatile che il comune presta ai quartieri, per esempio, invia un conteggio ogni quarto d'ora finché qualcuno non lo spegne, e alla fine manda `-1`. Non potendo usare `int v[n]` (sezione 14.1), si dichiara un array **abbastanza grande** (la **capacità**, cioè la dimensione fisica) e si usa una variabile `n` che conta i dati davvero memorizzati (la dimensione logica):

```c
#include <stdio.h>

#define MAX 100    /* capacita': al massimo 100 conteggi */

int main(void) {
    int counts[MAX];
    int n = 0;     /* dimensione logica: quanti conteggi sono stati letti */
    int item, i;

    scanf("%d", &item);
    while (item != -1 && n < MAX) {
        counts[n] = item;
        n++;
        scanf("%d", &item);
    }

    printf("Conteggi ricevuti: %d\n", n);
    printf("Dall'ultimo al primo:");
    for (i = n - 1; i >= 0; i--) {
        printf(" %d", counts[i]);
    }
    printf("\n");
    return 0;
}
```

```text
INPUT
31 45 52 38 -1
OUTPUT
Conteggi ricevuti: 4
Dall'ultimo al primo: 38 52 45 31
```

Tre dettagli da notare:

* `n` fa due lavori: è l'**indice** in cui scrivere il prossimo dato e, alla fine, il **numero** dei dati letti;
* la condizione `n < MAX` impedisce di scrivere oltre la capacità, anche se i dati sono più di 100: senza, il centunesimo dato finirebbe fuori dall'array;
* da qui in poi tutti i cicli usano `n`, **non** `MAX`: le caselle da `n` a `MAX − 1` esistono ma contengono valori casuali.

Il caso limite è la sequenza vuota (`-1` subito): `n` vale 0, il ciclo di stampa non fa nessun giro e il programma scrive `Conteggi ricevuti: 0`.

### Le cifre binarie, finalmente in ordine

Nella sezione 11.8 abbiamo convertito un numero in binario con il metodo delle divisioni successive per 2, che produce le cifre **dalla meno significativa alla più significativa**, cioè al contrario. Per stamparle nell'ordine giusto avevamo dovuto usare gli scorrimenti e le maschere. Con un array il problema si risolve in modo diretto: si salvano le cifre man mano che escono, poi si stampano al contrario.

```c
#include <stdio.h>

int main(void) {
    int bit[32];   /* un int non ha piu' di 32 cifre binarie */
    int n, k = 0, i;

    scanf("%d", &n);
    do {
        bit[k] = n % 2;
        n = n / 2;
        k++;
    } while (n > 0);

    for (i = k - 1; i >= 0; i--) {
        printf("%d", bit[i]);
    }
    printf("\n");
    return 0;
}
```

```text
INPUT
37
OUTPUT
100101
```

Il `do … while` garantisce almeno un giro, così anche `n = 0` produce la cifra `0`. Il programma vale per `n` non negativo: con un numero negativo `n % 2` darebbe `-1`, e il controllo del dato va fatto prima.

### Esercizio 14.3 — Le serate in streaming

Un'app registra quanti minuti di streaming guarda una famiglia ogni sera; i dati arrivano uno alla volta e terminano con `0` (una sera senza streaming chiude la registrazione).

1. Quale capacità scegli per l'array, sapendo che le registrazioni durano al più due mesi? Quale variabile tiene la dimensione logica?
2. Scrivi il programma che legge i dati, stampa quante sere sono state registrate e poi i minuti dall'ultima sera alla prima.
3. Quali casi limite provi (nessuna sera, una sola sera, esattamente la capacità, più della capacità)? Che cosa deve fare il programma nell'ultimo caso?
4. Modifica la stampa in modo che mostri solo le sere di indice pari: quali giorni sono, se l'indice 0 è la prima sera?

## 14.4 Algoritmi di base

Una volta memorizzati i dati, le domande del comune si riducono a pochi schemi che ricorrono in moltissimi problemi. Da questa sezione in poi applichiamo la regola dei Capitoli 12 e 13: le graffe si scrivono solo quando servono.

### Somma, media, massimo e conteggi

Il programma che segue lavora sui 24 conteggi di una giornata, scritti nell'inizializzatore per non doverli digitare a ogni prova:

```c
#include <stdio.h>

#define HOURS 24
#define THRESHOLD 900   /* veicoli all'ora oltre i quali la strada e' congestionata */

int main(void) {
    int vehicles[HOURS] = {120, 80, 55, 40, 45, 110, 380, 920, 1150, 760, 540, 520,
                        610, 580, 530, 560, 690, 980, 1210, 870, 520, 380, 260, 170};
    int i, total = 0, peak = 0, congested = 0;

    for (i = 0; i < HOURS; i++)
        total += vehicles[i];

    for (i = 1; i < HOURS; i++)
        if (vehicles[i] > vehicles[peak])
            peak = i;

    for (i = 0; i < HOURS; i++)
        if (vehicles[i] > THRESHOLD)
            congested++;

    printf("Totale della giornata: %d veicoli\n", total);
    printf("Media oraria: %.2f veicoli\n", (double) total / HOURS);
    printf("Ora di punta: %d:00 (%d veicoli)\n", peak, vehicles[peak]);
    printf("Ore congestionate: %d\n", congested);
    return 0;
}
```

```text
Totale della giornata: 12080 veicoli
Media oraria: 503.33 veicoli
Ora di punta: 18:00 (1210 veicoli)
Ore congestionate: 4
```

Vediamo i tre schemi uno alla volta.

* **Somma (accumulatore).** `total` parte da 0 e a ogni giro aggiunge un elemento: è l'accumulatore del Capitolo 11, applicato agli elementi dell'array. La **media** si calcola dopo il ciclo, con la conversione a `double` per non perdere i decimali (Capitolo 8).
* **Massimo e sua posizione.** Non ci basta sapere *quanti* veicoli ci sono stati nell'ora peggiore: vogliamo sapere *quale* ora era. Per questo `peak` non è il valore massimo ma il suo **indice**: il valore si ritrova come `vehicles[peak]`. Si parte dall'ipotesi che il massimo sia il primo elemento (`peak = 0`) e il ciclo controlla gli altri, da 1 in poi. Con `>` vince la **prima** ora con il valore massimo; con `>=` vincerebbe l'ultima.
* **Conteggio con condizione.** `congested` parte da 0 e aumenta di 1 solo quando l'elemento soddisfa la condizione. Lo stesso schema conta quante volte compare un valore (`if (vehicles[i] == x)`), quanti elementi sono pari, quanti sono minori di una soglia.

I tre cicli si potrebbero fondere in uno solo; li abbiamo tenuti separati perché ognuno si legge da sé. Nella sezione 14.6 diventeranno tre funzioni.

### Il massimo non parte da 0

Un errore frequente è inizializzare il massimo (o il minimo) con un valore fisso, come `0`:

```c
int maximum = 0;
for (i = 0; i < N; i++)
    if (t[i] > maximum)
        maximum = t[i];
```

Sembra funzionare finché i dati sono positivi. Ma con le temperature minime di una settimana di gennaio a Bolzano, `{-3, -7, -1, -4, -6, -2, -5}`, nessun elemento è maggiore di 0 e il programma risponde che la massima è 0 gradi: un valore **che nell'array non c'è**. Allo stesso modo, un minimo che parte da 0 sbaglia con dati tutti positivi. La regola è semplice: il massimo e il minimo partono **dal primo elemento** dell'array, che è sicuramente un candidato valido.

### Verificare una proprietà di tutti gli elementi

Domande come «tutte le ore hanno avuto almeno un veicolo?» o «i conteggi del mattino sono crescenti?» chiedono se una proprietà vale per **tutti** gli elementi. Basta **un** controesempio per rispondere di no, quindi si usa un flag (sezione 11.5) che parte da «sì» e diventa «no» appena si trova un elemento che non va bene:

```c
int increasing = 1;   /* ipotesi: e' crescente */
i = 1;
while (i < N && increasing) {
    if (v[i] <= v[i - 1])
        increasing = 0;    /* trovato un controesempio */
    i++;
}
```

Il ciclo parte da `i = 1` perché confronta ogni elemento con il **precedente**, `v[i - 1]`: partendo da 0 si userebbe `v[-1]`, che non esiste. La condizione `&& increasing` ferma il ciclo appena il flag diventa 0, senza controllare il resto. Il caso limite è l'array di un solo elemento: il ciclo non fa nessun giro e la risposta è «crescente», come deve essere.

### La ricerca lineare

«C'è stata un'ora con esattamente 1000 veicoli? Quale?». Per rispondere si scorre l'array dal primo elemento finché non si trova il valore cercato oppure finché l'array non finisce:

```c
#include <stdio.h>

#define HOURS 24

int main(void) {
    int vehicles[HOURS] = {120, 80, 55, 40, 45, 110, 380, 920, 1150, 760, 540, 520,
                        610, 580, 530, 560, 690, 980, 1210, 870, 520, 380, 260, 170};
    int target, i;

    scanf("%d", &target);
    i = 0;
    while (i < HOURS && vehicles[i] != target)
        i++;

    if (i < HOURS)
        printf("%d veicoli alle %d:00\n", target, i);
    else
        printf("Nessuna ora con %d veicoli\n", target);
    return 0;
}
```

```text
INPUT
520
OUTPUT
520 veicoli alle 11:00
```

Il ciclo si ferma per uno di due motivi, e dopo il ciclo bisogna capire quale: se `i < HOURS` il valore è stato trovato in posizione `i`, altrimenti l'array è finito senza trovarlo. Le due condizioni del `while` vanno in quest'ordine: grazie alla valutazione **in cortocircuito** di `&&` (Capitolo 9), quando `i` arriva a `HOURS` il controllo `vehicles[i] != target` non viene eseguito, e quindi non si legge l'elemento inesistente `vehicles[24]`.

Il valore 520 compare due volte, alle 11 e alle 20: la ricerca trova la **prima** posizione. Con 1000 il programma stampa `Nessuna ora con 1000 veicoli`. Questa ricerca si dice **lineare** perché nel caso peggiore controlla tutti gli elementi, uno dopo l'altro. Se l'array è ordinato esistono metodi molto più veloci, che vedremo nel Capitolo 17.

### Il vettore delle frequenze

Il Capitolo 12 ha lasciato una domanda in sospeso: `rand() % 6 + 1` produce davvero le sei facce del dado con la stessa probabilità? Per scoprirlo si lancia il dado 6000 volte e si conta quante volte esce ogni faccia: ci si aspetta circa 1000 uscite per faccia. Servono sei contatori, e invece di sei variabili usiamo un array in cui l'**indice è la faccia**:

```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

#define ROLLS 6000

int main(void) {
    int count[7] = {0};   /* usiamo le posizioni da 1 a 6; conta[0] resta inutilizzato */
    int i, face;

    srand(time(NULL));
    for (i = 0; i < ROLLS; i++) {
        face = rand() % 6 + 1;
        count[face]++;
    }

    for (face = 1; face <= 6; face++)
        printf("Faccia %d: %4d volte\n", face, count[face]);
    return 0;
}
```

Un'esecuzione con il `gcc` 8.1 di MinGW (i numeri cambiano a ogni avvio):

```text
Faccia 1:  943 volte
Faccia 2: 1001 volte
Faccia 3: 1044 volte
Faccia 4:  981 volte
Faccia 5:  993 volte
Faccia 6: 1038 volte
```

L'istruzione chiave è `count[face]++`: **il valore uscito diventa l'indice** del contatore da incrementare. Non serve nessun `if` o `switch` per scegliere quale contatore aumentare. Le facce vanno da 1 a 6, quindi l'array ha 7 elementi e il primo non si usa: è più chiaro di `count[face - 1]++`, che userebbe 6 elementi al prezzo di un `- 1` da ricordare ovunque. L'azzeramento iniziale `= {0}` è indispensabile: un contatore deve partire da zero.

Lo stesso schema funziona ogni volta che i valori da contare sono interi piccoli, o si possono trasformare in interi piccoli. Il comune, per esempio, vuole il traffico per **fascia oraria** di sei ore: notte (0–5), mattina (6–11), pomeriggio (12–17), sera (18–23). La fascia di un'ora è `hour / 6`, la divisione intera del Capitolo 9, e qui al contatore si somma il numero di veicoli invece di 1:

```c
int bands[4] = {0};
for (i = 0; i < HOURS; i++)
    bands[i / 6] += vehicles[i];
```

Con i dati della giornata, `bands` contiene `{450, 4270, 3950, 3410}`: la mattina è la fascia più trafficata.

### Esercizio 14.4 — Gli ordini del negozio online

Un piccolo negozio online registra il numero di ordini ricevuti in ognuno dei 30 giorni di novembre.

1. Scrivi un programma che calcola il totale del mese, la media giornaliera e il **giorno** (da 1 a 30, non l'indice!) con più ordini. Come passi dall'indice al giorno del mese?
2. Conta i giorni sotto la media: perché questo conteggio richiede **due** cicli, e quindi l'array?
3. Il negozio vuole sapere se in qualche giorno non è arrivato nessun ordine, e quale fu il primo: che schema usi? Come si accorge il programma che quel giorno non c'è?
4. Gli ordini di un giorno vanno da 0 a 20: costruisci il vettore delle frequenze (quanti giorni con 0 ordini, quanti con 1, …). Quanti elementi deve avere? Che cosa succede se un giorno arrivano 25 ordini?
5. Il negozio ha anche i dati di ottobre: come verifichi se i due mesi hanno avuto **esattamente** gli stessi ordini giorno per giorno? Perché non basta `october == november`?

## 14.5 Fuori dai limiti

### Il C non controlla gli indici

Che cosa succede se si scrive `vehicles[24]` in un array di 24 elementi? In molti linguaggi il programma si ferma con un messaggio di errore. In C, invece, **nessuno controlla**: il programma calcola l'indirizzo `start + 4 · 24` e legge o scrive lì, come se l'elemento esistesse. Ma quell'indirizzo è **fuori** dall'array, e appartiene a qualcos'altro: un'altra variabile, i dati della pila, una zona proibita. Il comportamento è **indefinito**:

* a volte il programma stampa un valore senza senso e prosegue;
* a volte modifica un'altra variabile, e l'errore si manifesta molto più avanti, in un punto che non c'entra niente;
* a volte il sistema operativo lo blocca;
* a volte, per caso, sembra funzionare, e l'errore resta nascosto fino al giorno in cui fa danni.

Ecco il caso più comune:

```c
#include <stdio.h>

int main(void) {
    int a[] = {4, 8, 15, 16, 23, 42};
    int j;

    for (j = 0; j <= 6; j++)        /* ERRORE: dovrebbe essere j < 6 */
        printf("%d\n", a[j]);
    return 0;
}
```

L'array ha 6 elementi, con indici da 0 a 5, ma il ciclo arriva fino a `j = 6` e legge `a[6]`. Con il comando di compilazione del corso il `gcc` 8.1 **non dà nessun avviso**: il programma compila, e le prime sei righe sono corrette. Solo chiedendo al compilatore di ottimizzare il codice (opzione `-O2`), il `gcc` analizza il ciclo più a fondo e se ne accorge:

```text
warning: iteration 6 invokes undefined behavior [-Waggressive-loop-optimizations]
```

La conclusione è che **non si può contare sul compilatore**: il controllo degli indici è compito di chi scrive il programma. La correzione è `j < 6`, o meglio `j < N` con una costante.

### Errori tipici

1. **`<=` al posto di `<`** nel ciclo, come nell'esempio: l'ultimo giro esce dall'array.
2. **Indici da 1 a N**, come si conta nella vita di tutti i giorni: `for (i = 1; i <= N; i++)` salta il primo elemento e usa `v[N]`, che non esiste.
3. **Capacità non controllata:** si leggono i dati in un array di capacità `MAX` senza la condizione `n < MAX` (sezione 14.3), oppure si legge `n` da tastiera senza controllare che sia al più `MAX`.
4. **Indice calcolato che diventa negativo:** `v[i - 1]` con `i = 0` (sezione 14.4: il ciclo che confronta con il precedente parte da 1).
5. **Vettore delle frequenze troppo piccolo:** `int count[6]` per le facce da 1 a 6 non ha la casella `count[6]`; un valore inatteso, come 25 ordini in un giorno in cui ne erano previsti al massimo 20, finisce fuori dall'array.
6. **`sizeof` su un parametro:** dentro una funzione `sizeof v / sizeof v[0]` non dà il numero di elementi (sezione 14.6).

### Casi limite da provare sempre

Un programma che lavora su un array va provato almeno con:

* **nessun dato** (`n = 0`), quando la dimensione logica può essere nulla: la media non si può calcolare, e il massimo non esiste;
* **un solo elemento**: il ciclo del massimo da 1 in poi non fa nessun giro, e il risultato deve essere quell'elemento;
* **tutti gli elementi uguali**: quale posizione viene restituita?
* **il valore cercato in prima e in ultima posizione**, e un valore assente;
* **esattamente la capacità** e **un dato in più** della capacità.

### Esercizio 14.5 — Caccia al bug in palestra

Una palestra registra gli ingressi di ogni giorno della settimana. Ognuno dei frammenti seguenti contiene **un** errore di indice. Per ciascuno, trova l'errore, spiega che cosa succede quando il programma viene eseguito e correggilo.

```c
int entries[7];
for (i = 1; i <= 7; i++)
    scanf("%d", &entries[i]);
```

```c
int max = entries[0];
for (i = 0; i < 7; i++)
    if (entries[i + 1] > max)
        max = entries[i + 1];
```

```c
int bands[3] = {0};     /* meno di 50, da 50 a 99, da 100 in su */
for (i = 0; i < 7; i++)
    bands[entries[i] / 50]++;
```

```c
for (i = 7; i >= 0; i--)
    printf("%d ", entries[i]);
```

Per il terzo frammento: con quali dati funziona, e con quali no? Che cosa si deve controllare prima di usare un valore come indice?

## 14.6 Array e funzioni

### Un array come parametro

Il programma del traffico della sezione 14.4 ha tre cicli che fanno tre cose diverse: è il momento di trasformarli in funzioni, come abbiamo imparato nel Capitolo 13. Un parametro array si dichiara con le parentesi quadre vuote, e la dimensione si passa **in un parametro a parte**:

```c
#include <stdio.h>

#define HOURS 24
#define THRESHOLD 900

void print_array(int v[], int n);
int total(int v[], int n);
int max_index(int v[], int n);
int count_above(int v[], int n, int threshold);

int main(void) {
    int vehicles[HOURS] = {120, 80, 55, 40, 45, 110, 380, 920, 1150, 760, 540, 520,
                        610, 580, 530, 560, 690, 980, 1210, 870, 520, 380, 260, 170};
    int peak = max_index(vehicles, HOURS);

    print_array(vehicles, 8);
    printf("Totale: %d\n", total(vehicles, HOURS));
    printf("Ora di punta: %d:00\n", peak);
    printf("Ore congestionate: %d\n", count_above(vehicles, HOURS, THRESHOLD));
    return 0;
}

void print_array(int v[], int n) {
    int i;

    for (i = 0; i < n; i++)
        printf("%d ", v[i]);
    printf("\n");
}

int total(int v[], int n) {
    int i, s = 0;

    for (i = 0; i < n; i++)
        s += v[i];
    return s;
}

int max_index(int v[], int n) {
    int i, pos = 0;

    for (i = 1; i < n; i++)
        if (v[i] > v[pos])
            pos = i;
    return pos;
}

int count_above(int v[], int n, int threshold) {
    int i, count = 0;

    for (i = 0; i < n; i++)
        if (v[i] > threshold)
            count++;
    return count;
}
```

```text
120 80 55 40 45 110 380 920 
Totale: 12080
Ora di punta: 18:00
Ore congestionate: 4
```

Nella **chiamata** si scrive solo il nome dell'array, senza parentesi quadre: `total(vehicles, HOURS)`. Scrivere `total(vehicles[HOURS], HOURS)` sarebbe un errore doppio: `vehicles[HOURS]` è un singolo `int` (per di più fuori dai limiti), non l'array.

Il parametro `n` rende le funzioni **generali**: `print_array(vehicles, 8)` stampa solo le prime 8 ore, e le stesse funzioni vanno bene per un array di 7 temperature o di 100 conteggi, qualunque sia la sua capacità. Con un array riempito in parte (sezione 14.3) si passa la dimensione **logica** `n`, non `MAX`.

### L'array passa per indirizzo

Nel Capitolo 13 abbiamo visto che in C gli argomenti passano **per valore**: la funzione riceve una copia, e modificarla non cambia l'originale. Con gli array succede qualcosa di diverso. Quando si scrive `total(vehicles, HOURS)`, il nome dell'array, usato da solo, vale l'**indirizzo del suo primo elemento**, `&vehicles[0]`: la funzione riceve quell'indirizzo (per valore, come sempre), non una copia dei 24 elementi. Il parametro `int v[]` è in realtà un puntatore, e `v[i]` raggiunge l'elemento `i` **dell'array del chiamante**.

Le conseguenze sono due.

* **Costa poco.** Nell'RDA della funzione (sezione 13.3) il parametro `v` occupa 8 byte, quelli di un indirizzo, anche se l'array ha migliaia di elementi.
* **La funzione può modificare l'array del chiamante.** Con un `int` serviva il passaggio per indirizzo esplicito, `swap(&a, &b)` (sezione 13.7); con un array è automatico.

Completiamo la tabella dei modi di comunicazione della sezione 13.7:

| Che cosa si passa | Nella chiamata | La funzione riceve | Può modificare l'originale? |
|---|---|---|---|
| un `int` | `f(x)` | una copia del valore | no |
| l'indirizzo di un `int` | `f(&x)` | l'indirizzo | sì, con `*p` |
| un array | `f(v, n)` | l'indirizzo del primo elemento | **sì**, con `v[i]` |

### Il `sizeof` che non funziona più

Proprio perché il parametro è un indirizzo, dentro la funzione **non si può** ricavare il numero di elementi con `sizeof`:

```c
int total(int v[]) {
    int i, s = 0;
    int n = sizeof v / sizeof v[0];    /* SBAGLIATO */

    for (i = 0; i < n; i++)
        s += v[i];
    return s;
}
```

Qui `sizeof v` vale 8, i byte di un indirizzo (sezione 13.6), e `n` diventa 2 qualunque sia l'array. Il `gcc` 8.1 se ne accorge e avvisa:

```text
warning: 'sizeof' on array function parameter 'v' will return size of 'int *' [-Wsizeof-array-argument]
```

È il motivo per cui la dimensione si passa **sempre** in un parametro a parte.

> 📘 **Approfondimento — `const` per gli array di sola lettura.** Le funzioni `print_array`, `total`, `max_index` e `count_above` leggono l'array ma non lo modificano. Lo si può dichiarare scrivendo `const` davanti al tipo: `int total(const int v[], int n)`. Se per sbaglio il corpo contiene un'assegnazione come `v[i] = 0;`, il compilatore la rifiuta con l'errore `assignment of read-only location '*v'`. Chi legge il prototipo sa subito che la funzione non tocca i dati. Nel corso non è obbligatorio, e negli esempi lo omettiamo per tenere le intestazioni più semplici.

### Funzioni che modificano un array

Poiché la funzione lavora sull'array del chiamante, può cambiarne gli elementi **sul posto**, senza un secondo array. Ecco due operazioni tipiche: **invertire** l'ordine degli elementi e **ruotarli** di una posizione verso sinistra (il primo diventa l'ultimo). L'inversione scambia il primo con l'ultimo, il secondo con il penultimo, e così via fino a metà; per scambiare due elementi riusiamo `swap` della sezione 13.7, a cui passiamo gli indirizzi di due elementi.

```c
#include <stdio.h>

void print_array(int v[], int n);
void swap(int *a, int *b);
void reverse(int v[], int n);
void rotate_left(int v[], int n);

int main(void) {
    int v[] = {1, 2, 3, 4, 5, 6, 7};
    int n = sizeof v / sizeof v[0];

    print_array(v, n);
    reverse(v, n);
    print_array(v, n);
    rotate_left(v, n);
    print_array(v, n);
    return 0;
}

void print_array(int v[], int n) {
    int i;

    for (i = 0; i < n; i++)
        printf("%d ", v[i]);
    printf("\n");
}

void swap(int *a, int *b) {
    int t = *a;

    *a = *b;
    *b = t;
}

void reverse(int v[], int n) {
    int i;

    for (i = 0; i < n / 2; i++)
        swap(&v[i], &v[n - 1 - i]);
}

void rotate_left(int v[], int n) {
    int i, first = v[0];

    for (i = 0; i < n - 1; i++)
        v[i] = v[i + 1];
    v[n - 1] = first;
}
```

```text
1 2 3 4 5 6 7 
7 6 5 4 3 2 1 
6 5 4 3 2 1 7 
```

Nel `main`, dove `v` è dichiarato come array, `sizeof v / sizeof v[0]` funziona e dà 7. Due dettagli negli algoritmi:

* `reverse` si ferma a **metà** (`i < n / 2`): proseguendo fino alla fine, ogni coppia verrebbe scambiata due volte e l'array tornerebbe com'era. Con `n` dispari l'elemento centrale resta al suo posto. L'elemento che fa coppia con `v[i]` è `v[n - 1 - i]`: per `i = 0` è l'ultimo, `v[n - 1]`.
* `rotate_left` salva il primo elemento **prima** del ciclo, perché il primo spostamento lo sovrascrive; ogni elemento prende il valore del successivo, e alla fine il primo va in fondo. Per ruotare di `r` posizioni si può ripetere la rotazione `r` volte.

### Un array come risultato

Una funzione **non può restituire un array**: `return` restituisce un solo valore, e un array non è un valore che si possa copiare (sezione 14.2). Quando il risultato è un array, il chiamante prepara un array vuoto e lo passa alla funzione, che lo riempie. Per esempio, la differenza ora per ora tra oggi e ieri:

```c
void difference(int today[], int yesterday[], int diff[], int n) {
    int i;

    for (i = 0; i < n; i++)
        diff[i] = today[i] - yesterday[i];
}
```

Nel `main`: `int diff[HOURS];` e poi `difference(today, yesterday, diff, HOURS);`. I primi due array sono dati **in ingresso**, il terzo è **in uscita**, esattamente come i parametri puntatore della sezione 13.7. Il nome del parametro lo dice; con `const` sui primi due lo direbbe anche il prototipo.

### Esercizio 14.6 — I prestiti della biblioteca

La biblioteca della scuola registra i prestiti di ogni giorno di apertura, al più 200 giorni l'anno.

1. Scrivi le funzioni `int read(int v[], int max)`, che legge i prestiti fino a `-1` e restituisce quanti ne ha letti, `double mean(int v[], int n)` e `int days_above(int v[], int n, double value)`. Che cosa deve fare `mean` se `n` vale 0?
2. Perché `read` riceve la capacità `max`, mentre `mean` riceve la dimensione logica `n`?
3. Scrivi `void reset_below(int v[], int n, int minimum)`, che sostituisce con 0 i giorni con meno di `minimum` prestiti (giorni da non considerare). Dopo la chiamata, il `main` vede gli array cambiati? Perché, mentre una funzione che riceve un `int` non può cambiarlo?
4. Che cosa stampa questo programma? Rispondi senza eseguirlo, poi controlla.

```c
#include <stdio.h>

void f(int v[], int n) {
    int i;

    for (i = 1; i < n; i++)
        v[i] = v[i] + v[i - 1];
}

int main(void) {
    int loans[5] = {3, 1, 4, 1, 5};
    int i;

    f(loans, 5);
    for (i = 0; i < 5; i++)
        printf("%d ", loans[i]);
    printf("\n");
    return 0;
}
```

## 14.7 Ricorsione con gli array

### Un array è il suo ultimo elemento più un array più corto

Nella sezione 13.4 la ricorsione lavorava sui numeri: il fattoriale di `n` si costruisce dal fattoriale di `n − 1`. Con gli array c'è un'idea altrettanto naturale: un array di `n` elementi è formato dai **primi `n − 1` elementi**, che sono a loro volta un array (più corto), e dall'**ultimo elemento** `v[n - 1]`. Una funzione ricorsiva su un array riceve quindi l'array e la sua lunghezza, lavora sull'ultimo elemento e chiama sé stessa su `n − 1`. Il **caso base** è l'array vuoto (`n == 0`) oppure, quando l'array vuoto non ha senso, l'array di un solo elemento (`n == 1`).

Vediamo tre esempi con lo stesso schema.

```c
#include <stdio.h>

void print_reversed(int v[], int n);
void print_in_order(int v[], int n);
int all_odd(int v[], int n);
int minimum(int v[], int n);

int main(void) {
    int a[] = {7, 3, 9, -5, 1};
    int b[] = {7, 3, 8, -5, 1};

    print_reversed(a, 5);
    printf("\n");
    print_in_order(a, 5);
    printf("\n");
    printf("a tutti dispari? %d\n", all_odd(a, 5));
    printf("b tutti dispari? %d\n", all_odd(b, 5));
    printf("minimo di a: %d\n", minimum(a, 5));
    return 0;
}

void print_reversed(int v[], int n) {
    if (n == 0)
        return;
    printf("%d ", v[n - 1]);          /* prima l'ultimo... */
    print_reversed(v, n - 1);    /* ...poi il resto */
}

void print_in_order(int v[], int n) {
    if (n == 0)
        return;
    print_in_order(v, n - 1);       /* prima il resto... */
    printf("%d ", v[n - 1]);          /* ...poi l'ultimo */
}

int all_odd(int v[], int n) {
    if (n == 0)
        return 1;                     /* un array vuoto non ha elementi pari */
    return v[n - 1] % 2 != 0 && all_odd(v, n - 1);
}

int minimum(int v[], int n) {
    int m;

    if (n == 1)
        return v[0];
    m = minimum(v, n - 1);             /* minimo dei primi n - 1 */
    return v[n - 1] < m ? v[n - 1] : m;
}
```

```text
1 -5 9 3 7 
7 3 9 -5 1 
a tutti dispari? 1
b tutti dispari? 0
minimo di a: -5
```

* **Stampa al contrario e in ordine.** Le due funzioni differiscono solo per la posizione della `printf` rispetto alla chiamata, come `count_down` e `count_up` della sezione 13.4. Stampando **prima** della chiamata, l'ultimo elemento esce per primo; stampando **dopo**, la stampa avviene durante la fase di ritorno, quando la chiamata più profonda (`n = 1`, il primo elemento) ha già stampato.
* **«Tutti dispari?»** Un array è tutto dispari se l'ultimo elemento è dispari **e** i primi `n − 1` sono tutti dispari. Il caso base `n == 0` risponde 1 («vero»): non c'è nessun elemento pari. Grazie al cortocircuito di `&&`, appena si trova un elemento pari la ricorsione si ferma. Il controllo usa `% 2 != 0` e non `% 2 == 1`, perché per `-5` il resto vale `-1` (Capitolo 9).
* **Minimo.** Il minimo di un array è il più piccolo tra l'ultimo elemento e il minimo dei primi `n − 1`. Qui il caso base è `n == 1`, perché un array vuoto non ha minimo; la funzione va chiamata con `n >= 1`.

Queste funzioni hanno una versione iterativa più semplice e più efficiente (sezione 14.4): servono per allenarsi a pensare in modo ricorsivo, uno schema che tornerà con gli algoritmi di ordinamento del Capitolo 17.

### Memoization: Fibonacci che ricorda

Nella sezione 13.4 abbiamo visto perché `fib_rec(40)` è così lento: la funzione ricalcola gli stessi valori moltissime volte (`fib(38)` due volte, `fib(37)` tre volte, …), per un totale di `2 · fib(40) − 1`, cioè 204 668 309 chiamate. La soluzione, rimandata a questo capitolo, è **ricordare** i valori già calcolati in un array: la prima volta che serve `fib(k)` lo si calcola e lo si scrive in `memo[k]`; le volte successive lo si legge da lì. È la tecnica chiamata **memoization** (dall'inglese *memo*, «promemoria»).

```c
#include <stdio.h>

#define MAXF 93     /* fib(92) e' il piu' grande che sta in un long long */

long long fib_memo(int n, long long memo[]);

int main(void) {
    long long memo[MAXF] = {0};   /* 0 = "non ancora calcolato" */

    printf("fib(40) = %lld\n", fib_memo(40, memo));
    printf("fib(92) = %lld\n", fib_memo(92, memo));
    return 0;
}

long long fib_memo(int n, long long memo[]) {
    if (n < 2)
        return n;
    if (memo[n] == 0)
        memo[n] = fib_memo(n - 1, memo) + fib_memo(n - 2, memo);
    return memo[n];
}
```

```text
fib(40) = 102334155
fib(92) = 7540113804746346429
```

Il programma risponde all'istante, anche per `fib(92)`: con la versione ricorsiva semplice servirebbero secoli. Il motivo è nel numero di chiamate. `fib_memo(n)` chiama `fib_memo(n − 1)`, che calcola e memorizza tutti i valori fino a `n − 1`; quando poi chiama `fib_memo(n − 2)`, il valore è già in `memo` e la chiamata termina subito. In tutto le chiamate sono `2n − 1`: **79** per `fib(40)`, contro più di 204 milioni.

Qualche dettaglio:

* l'array `memo` è dichiarato nel `main` e passato come parametro, non globale (sezione 13.5): la funzione lo modifica e le modifiche restano, perché l'array passa per indirizzo;
* lo 0 nell'array significa «non ancora calcolato». Funziona perché, per `n >= 2`, `fib(n)` non vale mai 0;
* la seconda chiamata nel `main` sfrutta i valori già memorizzati dalla prima: `fib(40)` non viene ricalcolato;
* la dimensione dell'array limita `n`: per `n` maggiore di 92 si uscirebbe da `memo` e, comunque, `fib(93)` non sta più in un `long long` (overflow, Capitolo 8).

La memoization scambia **memoria contro tempo**: si usano 93 `long long` (744 byte) e in cambio si evitano centinaia di milioni di chiamate. La versione iterativa del Capitolo 11 resta comunque la più efficiente per Fibonacci; la memoization è preziosa nei problemi in cui una versione iterativa non è facile da scrivere.

### Esercizio 14.7 — Il sensore dell'orto

Un sensore misura l'umidità del terreno di un orto (in percentuale, da 0 a 100) una volta all'ora.

1. Scrivi una funzione **ricorsiva** `int sum(int v[], int n)` che restituisce la somma delle misure. Qual è il caso base? Usala per calcolare la media.
2. Scrivi una funzione ricorsiva che dice se **tutte** le misure sono sopra il 30 % (terreno abbastanza umido). Che cosa restituisce per un array vuoto, e perché?
3. Una sequenza si dice **palindroma** se letta al contrario è uguale: `40 35 30 35 40`. Scrivi una funzione ricorsiva `int is_palindrome(int v[], int first, int last)` che confronta gli estremi e poi chiama sé stessa sulla parte interna. Qual è il caso base, con un numero pari e con un numero dispari di elementi?
4. Disegna la pila delle chiamate di `sum` con l'array `{40, 35, 30}`: quanti RDA ci sono al massimo? Che cosa contiene, in ognuno, il parametro `v`?

## La libreria del capitolo

Nella sezione 13.8 abbiamo raccolto le funzioni della calcolatrice in una **libreria** (un modulo): un file di intestazione `.h` con i prototipi e un file `.c` con le definizioni. Da questo capitolo in poi ogni capitolo ha la sua libreria, che cresce con gli esercizi e si riusa nei capitoli successivi, come succede nelle aziende, dove ognuno lavora sul proprio modulo rispettando i prototipi concordati con il gruppo.

Le librerie del corso hanno nomi **inglesi**, come quasi tutto il codice che si incontra fuori dalla scuola, e ogni funzione comincia con un **prefisso** che dice a quale libreria appartiene: qui `vect_`, da *vector*. Le librerie degli array sono due:

* **`my_vect_utils`** (*utilità per i vettori*): le operazioni di base della sezione 14.4 e della sezione 14.6 sui vettori di `int`;
* **`my_vect_math`** (*matematica dei vettori*): il **calcolo vettoriale** della fisica e della geometria su vettori di `double`. Un vettore del piano ha due componenti, uno dello spazio tre: si sommano componente per componente, si moltiplicano per un numero e hanno una lunghezza (la **norma**), calcolata con `sqrt` (sezione 12.3).

Molte funzioni le abbiamo già scritte negli esempi; nella libreria prendono il prefisso `vect_`:

| Nel capitolo | Nella libreria |
|---|---|
| `print_array` | `vect_print` |
| `total` | `vect_sum` |
| `max_index` | `vect_max_index` |
| la ricerca lineare della sezione 14.4 | `vect_find` |
| `reverse` | `vect_reverse` |
| la copia elemento per elemento della sezione 14.2 | `vect_copy` |

Il file `.h` è il **contratto** tra chi scrive la libreria e chi la usa: per ogni funzione un commento dice che cosa riceve, che cosa restituisce, che cosa modifica e che cosa richiede (per esempio `n >= 1`). Chi usa la libreria legge solo il `.h`; chi la scrive deve rispettarlo alla lettera.

```c
/* my_vect_utils.h - funzioni di utilita' sui vettori di int (Capitolo 14).
   Ogni funzione riceve il vettore e la sua dimensione logica n. */
#ifndef MY_VECT_UTILS_H
#define MY_VECT_UTILS_H

/* Legge n e poi n interi in v. Restituisce n, oppure 0 se n non e' tra 1 e max
   (in quel caso v non viene modificato). */
int vect_read(int v[], int max);

/* Stampa gli n elementi di v separati da uno spazio, poi va a capo. */
void vect_print(int v[], int n);

/* Restituisce la somma degli elementi (0 se n vale 0). */
int vect_sum(int v[], int n);

/* Restituisce la media degli elementi. Richiede n >= 1. */
double vect_mean(int v[], int n);

/* Restituisce l'indice del massimo; a parita', il primo. Richiede n >= 1. */
int vect_max_index(int v[], int n);

/* Restituisce l'indice del minimo; a parita', il primo. Richiede n >= 1. */
int vect_min_index(int v[], int n);

/* Restituisce l'indice della prima occorrenza di x, oppure -1 se x non c'e'. */
int vect_find(int v[], int n, int x);

/* Restituisce quante volte x compare in v. */
int vect_count(int v[], int n, int x);

/* Copia i primi n elementi di src in dest (dest deve avere almeno n elementi). */
void vect_copy(int dest[], int src[], int n);

/* Restituisce 1 se a e b sono uguali elemento per elemento, 0 altrimenti. */
int vect_equal(int a[], int b[], int n);

/* Inverte v sul posto: il primo elemento diventa l'ultimo, e cosi' via. */
void vect_reverse(int v[], int n);

#endif
```

```c
/* my_vect_math.h - calcolo vettoriale su vettori di double (Capitolo 14).
   Un vettore di n componenti rappresenta un vettore del piano (n = 2) o dello spazio (n = 3).
   Il risultato vettoriale va in r, che puo' anche coincidere con a o con b. */
#ifndef MY_VECT_MATH_H
#define MY_VECT_MATH_H

/* Legge le n componenti di v. */
void vect_read_real(double v[], int n);

/* Stampa v nella forma (1.00, -2.50, 3.00), poi va a capo. */
void vect_print_real(double v[], int n);

/* r = a + b, componente per componente. */
void vect_add(double a[], double b[], double r[], int n);

/* r = a - b, componente per componente. */
void vect_sub(double a[], double b[], double r[], int n);

/* r = k * a (prodotto per uno scalare). */
void vect_scale(double a[], double k, double r[], int n);

/* Restituisce il prodotto scalare a . b = a0*b0 + a1*b1 + ... */
double vect_dot(double a[], double b[], int n);

/* Restituisce la norma (lunghezza) di a: la radice di a . a */
double vect_norm(double a[], int n);

/* Restituisce la distanza tra i punti a e b: la norma di a - b. */
double vect_dist(double a[], double b[], int n);

/* Scrive in r il versore di a (stessa direzione, norma 1) e restituisce 1;
   se a e' il vettore nullo non modifica r e restituisce 0. */
int vect_unit(double a[], double r[], int n);

#endif
```

Due osservazioni sui prototipi. Il risultato di una somma di vettori è un vettore, e una funzione non può restituire un array (sezione 14.6): per questo `vect_add` riceve un terzo array `r` in cui scrivere. Il prodotto scalare e la norma, invece, sono **numeri**, e si restituiscono con `return`. Nell'eserciziario (Problemi P14.20 e P14.21) si scrivono i due file `.c` e si collaudano con un `main` di prova già pronto.

## Il progetto personale con gli array

Il progetto che ognuno sviluppa da inizio anno (con il menu dei Capitoli 10 e 11 e le funzioni del Capitolo 13) può ora **ricordare** i dati. Qualche idea:

* conservare lo **storico** delle ultime 10 operazioni, in un array con contatore, e aggiungere al menu la voce «mostra storico»;
* aggiungere le **statistiche**: totale, media, massimo e minimo dei valori inseriti, con le funzioni della sezione 14.6;
* trasformare una catena di `if` o uno `switch` che sceglie un valore in una **tabella**: un array inizializzato in cui l'indice è la scelta (per esempio il prezzo dei prodotti di un distributore);
* contare le scelte del menu con un **vettore delle frequenze**, per sapere quali voci si usano di più.

Ogni nuovo array va dichiarato con una costante simbolica per la capacità, e ogni funzione deve ricevere la dimensione come parametro.

## Domande di comprensione

1. Che cos'è un array? Che cosa significa che i suoi elementi sono «contigui» e «dello stesso tipo»? Perché si chiamano anche vettori?
2. Perché il primo indice è 0? Qual è l'ultimo indice di un array di `N` elementi? Che differenza c'è tra il numero tra parentesi quadre in una dichiarazione e quello in un'istruzione?
3. Che valori hanno gli elementi di `int a[5] = {1};`? E di `int b[5];` dichiarato dentro il `main`? E dello stesso array dichiarato fuori da ogni funzione?
4. Come si calcola il numero di elementi di un array con `sizeof`? Perché questa formula non funziona dentro una funzione che riceve l'array come parametro?
5. Perché non si può scrivere `a = b` con due array? Che cosa confronta `a == b`? Come si copia un array e come si verifica che due array siano uguali?
6. Che cosa succede in C quando si usa un indice fuori dai limiti? Perché il compilatore di solito non lo segnala? Elenca tre errori che portano fuori dai limiti.
7. Che differenza c'è tra dimensione fisica e dimensione logica di un array? Perché nel ciclo di lettura serve la condizione `n < MAX`?
8. Perché il massimo e il minimo partono dal primo elemento e non da 0? Perché la ricerca lineare scrive `i < N && v[i] != x` in quest'ordine?
9. Perché una funzione che riceve un array può modificarlo, mentre una funzione che riceve un `int` non può modificare la variabile del chiamante? Quanto spazio occupa un parametro array nell'RDA?
10. Come restituisce una funzione un array come risultato?
11. Che cos'è un vettore delle frequenze? Perché, nell'esempio del dado, l'array ha 7 elementi e non 6?
12. Qual è il caso base di una funzione ricorsiva su un array? Che cosa cambia tra stampare prima o dopo la chiamata ricorsiva?
13. Che cos'è la memoization? Quante chiamate fa `fib_memo(40)` e quante la versione ricorsiva semplice? Che cosa si «paga» in cambio?

## Riferimenti

* Array in C: [cplusplus.com/doc/tutorial/arrays](https://cplusplus.com/doc/tutorial/arrays/)
* Opzioni degli avvisi di `gcc` (`-Wsizeof-array-argument`, `-Waggressive-loop-optimizations`): [gcc.gnu.org/onlinedocs/gcc/Warning-Options.html](https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html)
