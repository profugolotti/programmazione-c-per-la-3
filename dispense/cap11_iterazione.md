# CAPITOLO 11: Iterazione in C

## Introduzione e caso di studio

Un contatore elettrico intelligente registra ogni giorno i kWh consumati da un'abitazione. A fine periodo il gestore vuole sapere: il consumo totale, la media giornaliera, il giorno di consumo massimo e quanti giorni hanno superato la soglia di 10 kWh.

Per un periodo di tre giorni basterebbero tre `scanf` e qualche `if`. Ma per un mese servirebbero trenta copie dello stesso codice, e per un periodo di lunghezza scelta dall'utente il programma non si potrebbe nemmeno scrivere. Quando le stesse istruzioni vanno **ripetute**, serve l'**iterazione**: nel Capitolo 2 l'abbiamo scritta con `while … do … end while`; il C offre tre cicli, `while`, `do … while` e `for`.

## Definizioni chiave

* **Ciclo (iterazione):** struttura che ripete un blocco di istruzioni finché una condizione resta vera. In un flowchart si riconosce perché è l'unico caso in cui una freccia torna a un punto già visitato.
* **Corpo del ciclo:** il blocco di istruzioni ripetuto.
* **Iterazione:** una singola esecuzione del corpo.
* **Condizione di permanenza:** la condizione che, finché è vera, fa ripetere il corpo. In C tutti i cicli continuano **finché la condizione è vera**.
* **Ciclo pre-condizionato / post-condizionato:** la condizione è valutata prima / dopo il corpo.
* **Iterazione definita (enumerativa):** il numero di ripetizioni è noto prima di iniziare.
* **Iterazione indefinita:** il numero di ripetizioni dipende da ciò che accade nel corpo.
* **Sentinella:** valore speciale, diverso da ogni dato valido, che segnala la fine dell'input.
* **Ciclo infinito:** ciclo la cui condizione non diventa mai falsa.

## 11.1 Il ciclo `while`

```c
while (condizione) {
    // corpo del ciclo
}
```

La condizione viene valutata **prima** di ogni iterazione: se è vera si esegue il corpo e si torna a valutarla; se è falsa si prosegue con l'istruzione dopo il blocco. Se la condizione è falsa fin dall'inizio, il corpo non viene eseguito **nemmeno una volta**.

```c
#include <stdio.h>

int main(void) {
    int giorno = 1;

    while (giorno <= 5) {
        printf("Lettura del giorno %d\n", giorno);
        giorno++;
    }
    printf("Fine: giorno vale %d\n", giorno);
    return 0;
}
```

```text
Lettura del giorno 1
Lettura del giorno 2
Lettura del giorno 3
Lettura del giorno 4
Lettura del giorno 5
Fine: giorno vale 6
```

Ogni ciclo ben costruito ha tre ingredienti: l'**inizializzazione** della variabile di controllo (`giorno = 1`), la **condizione** (`giorno <= 5`) e l'**aggiornamento** (`giorno++`) che prima o poi rende falsa la condizione. All'uscita la variabile vale 6: il primo valore che **non** soddisfa la condizione.

## 11.2 Il ciclo `do … while`

```c
do {
    // corpo del ciclo
} while (condizione);
```

Il corpo viene eseguito una prima volta, **poi** si valuta la condizione: il corpo è eseguito **almeno una volta**. È l'unico ciclo che termina con un punto e virgola.

L'uso tipico è la **validazione dell'input**: prima si legge, poi si controlla, e si ripete finché il dato non è accettabile.

```c
#include <stdio.h>

int main(void) {
    double kwh;

    do {
        printf("Consumo del giorno (kWh, da 0 a 100): ");
        scanf("%lf", &kwh);
    } while (kwh < 0 || kwh > 100);
    printf("Registrato: %.1f kWh\n", kwh);
    return 0;
}
```

```text
Consumo del giorno (kWh, da 0 a 100): 150
Consumo del giorno (kWh, da 0 a 100): -3
Consumo del giorno (kWh, da 0 a 100): 12.5
Registrato: 12.5 kWh
```

La condizione del ciclo è la **negazione** della condizione di validità: il dato è valido se `kwh >= 0 && kwh <= 100`, quindi si ripete finché `kwh < 0 || kwh > 100` (leggi di De Morgan, sezione 9.5).

*Caso limite.* Se l'utente digita una lettera, `scanf` non la consuma (sezione 7.3) e il ciclo si ripete all'infinito. La validazione completa controlla anche il valore restituito da `scanf` e svuota il buffer.

## 11.3 Il ciclo `for`

```c
for (inizializzazione; condizione; aggiornamento) {
    // corpo del ciclo
}
```

Il `for` raccoglie nella prima riga i tre ingredienti del ciclo, separati da **punto e virgola**.

![Flowchart del ciclo for: inizializzazione, condizione, corpo, aggiornamento](../immagini/cap11_flow_for.png)

1. L'**inizializzazione** viene eseguita una sola volta, all'inizio.
2. La **condizione** viene valutata prima di ogni iterazione (ciclo pre-condizionato).
3. L'**aggiornamento** viene eseguito alla fine di ogni iterazione, dopo il corpo.

Il ciclo della sezione 11.1 diventa:

```c
for (giorno = 1; giorno <= 5; giorno++) {
    printf("Lettura del giorno %d\n", giorno);
}
```

Un `for` è sempre equivalente a un `while`:

| `for` | `while` equivalente |
|---|---|
| `for (i = 0; i < n; i++) { corpo }` | `i = 0; while (i < n) { corpo i++; }` |

Schemi da riconoscere a colpo d'occhio:

| Ciclo | Valori assunti da `i` | Iterazioni |
|---|---|---|
| `for (i = 0; i < n; i++)` | 0, 1, …, n−1 | n |
| `for (i = 1; i <= n; i++)` | 1, 2, …, n | n |
| `for (i = n; i > 0; i--)` | n, n−1, …, 1 | n |
| `for (i = 0; i <= 20; i += 5)` | 0, 5, 10, 15, 20 | 5 |

Sbagliare `<` con `<=` produce un'iterazione in più o in meno: è l'**errore di uno** (*off-by-one*), il più comune con i cicli. Si scopre provando il ciclo con un valore piccolo e contando le iterazioni a mano.

## 11.4 Quale ciclo scegliere

| Situazione | Tipo di iterazione | Ciclo naturale |
|---|---|---|
| Il numero di ripetizioni è noto prima di iniziare ("per 30 giorni", "N volte") | definita | `for` |
| Si ripete finché accade qualcosa, anche zero volte ("finché ci sono dati") | indefinita, pre-condizionata | `while` |
| Si ripete finché accade qualcosa, ma almeno una volta ("chiedi finché non è valido", "mostra il menu finché l'utente non esce") | indefinita, post-condizionata | `do … while` |

Ogni ciclo si può riscrivere con gli altri due: la scelta serve a rendere il programma più leggibile, non più potente.

## 11.5 Schemi ricorrenti: contare, accumulare, cercare il massimo

Torniamo al contatore intelligente. Il programma usa i ruoli delle variabili della sezione 9.4.

```c
#include <stdio.h>

int main(void) {
    int n, giorno, sopraSoglia = 0, giornoMax = 1;
    double kwh, totale = 0, massimo = 0;

    printf("Quanti giorni? ");
    scanf("%d", &n);

    for (giorno = 1; giorno <= n; giorno++) {
        printf("Consumo del giorno %d (kWh): ", giorno);
        scanf("%lf", &kwh);

        totale += kwh;                    // accumulatore
        if (kwh > 10.0) {
            sopraSoglia++;                // contatore
        }
        if (giorno == 1 || kwh > massimo) {
            massimo = kwh;                // massimo provvisorio
            giornoMax = giorno;
        }
    }

    if (n > 0) {
        printf("\nTotale: %.1f kWh\n", totale);
        printf("Media: %.2f kWh al giorno\n", totale / n);
        printf("Massimo: %.1f kWh (giorno %d)\n", massimo, giornoMax);
        printf("Giorni sopra i 10 kWh: %d\n", sopraSoglia);
    } else {
        printf("Nessun dato\n");
    }
    return 0;
}
```

Con 5 giorni e i consumi 8.2, 11.5, 9.0, 14.3 e 10.0 il programma stampa:

```text
Totale: 53.0 kWh
Media: 10.60 kWh al giorno
Massimo: 14.3 kWh (giorno 4)
Giorni sopra i 10 kWh: 2
```

* **Contatore** (`sopraSoglia`): parte da 0 e aumenta di 1 ogni volta che la condizione è vera.
* **Accumulatore** (`totale`): parte da 0 e a ogni iterazione riceve il nuovo dato.
* **Massimo provvisorio** (`massimo`): il primo dato è per forza il massimo "finora"; ogni dato successivo lo sostituisce solo se è più grande. Inizializzare il massimo a 0 e basta funziona solo se i dati non sono mai negativi: con temperature o saldi bancari darebbe risultati sbagliati.

**Casi limite.** Il giorno con 10.0 kWh **non** è sopra la soglia (la condizione è `>`). Con `n = 0` il ciclo non viene mai eseguito e la media richiederebbe una divisione per zero: per questo il programma controlla `n > 0` prima di stampare. La data di installazione del contatore o il nome dell'intestatario sarebbero dati **inutili** per questi calcoli.

### Lettura con sentinella

Se il numero di dati non è noto, l'utente segnala la fine con una **sentinella**: un valore che non può essere un dato. Per un consumo va bene un numero negativo. Il flowchart evidenzia lo schema: **una lettura prima del ciclo e una alla fine del corpo**.

![Flowchart della lettura con sentinella: due blocchi di lettura, prima e dentro il ciclo](../immagini/cap11_flow_sentinella.png)

```c
#include <stdio.h>

int main(void) {
    int letture = 0;
    double kwh, totale = 0;

    scanf("%lf", &kwh);
    while (kwh >= 0) {
        totale += kwh;
        letture++;
        scanf("%lf", &kwh);
    }

    if (letture > 0) {
        printf("%d letture, media %.2f kWh\n", letture, totale / letture);
    } else {
        printf("Nessuna lettura\n");
    }
    return 0;
}
```

Con l'input `8.2 11.5 9.0 -1` stampa `3 letture, media 9.57 kWh`; con il solo `-1` stampa `Nessuna lettura`. Lo schema è quello del Capitolo 2: **una lettura prima del ciclo e una alla fine del corpo**. In questo modo la sentinella viene letta ma non elaborata. Come sentinella non si può usare un valore che potrebbe essere un dato: lo 0 andrebbe bene per un prezzo, non per un consumo (un giorno a consumo zero esiste).

### Il flag

Un **flag** ricorda se durante il ciclo è accaduto qualcosa. Questo programma stabilisce se un numero è primo cercando un divisore:

```c
#include <stdio.h>

int main(void) {
    int n, d, primo = 1;   // flag: 1 = finora nessun divisore trovato

    scanf("%d", &n);
    for (d = 2; d * d <= n && primo; d++) {
        if (n % d == 0) {
            primo = 0;
        }
    }
    if (n >= 2 && primo) {
        printf("%d e' primo\n", n);
    } else {
        printf("%d non e' primo\n", n);
    }
    return 0;
}
```

Il flag compare anche nella condizione del ciclo: appena viene trovato un divisore il ciclo si ferma, senza provare gli altri. La condizione `d * d <= n` evita di provare divisori maggiori della radice quadrata di `n`: per `n = 97` bastano 8 tentativi invece di 95. I casi limite sono 1 (non primo) e 2 (primo): il ciclo non viene eseguito e decide il controllo finale.

### Dal ciclo alla formula: costo e overflow di un accumulatore

Non tutti gli accumulatori hanno bisogno di un ciclo. Il gestore del contatore intelligente vuole stimare, senza aspettare la fine dell'anno, quanti kWh consumerebbe in un anno un'abitazione il cui consumo crescesse in modo regolare: 1 kWh il giorno 1, 2 kWh il giorno 2, e così via fino al giorno N. Il totale è la somma dei primi N numeri interi.

```c
#include <stdio.h>

int main(void) {
    int n = 1000, i;
    long somma = 0;

    for (i = 1; i <= n; i++) {
        somma += i;
    }
    printf("Ciclo:   %ld\n", somma);

    somma = (long) n * (n + 1) / 2;
    printf("Formula: %ld\n", somma);
    return 0;
}
```

```text
Ciclo:   500500
Formula: 500500
```

I due calcoli danno lo stesso risultato, ma non costano lo stesso. La **formula di Gauss** $N \cdot (N + 1) / 2$ viene dal fatto che si può accoppiare il primo termine con l'ultimo, il secondo con il penultimo, e così via, ottenendo sempre $N + 1$: ci sono $N / 2$ coppie, quindi il totale è $(N + 1) \cdot N / 2$.

Il ciclo esegue un numero di passi che cresce **in proporzione a N**: per calcolare la somma di un milione di termini servono un milione di iterazioni. Si dice che il ciclo ha un **costo O(N)** ("ordine N"). La formula invece richiede sempre lo stesso numero di operazioni — una moltiplicazione, una somma, una divisione — **qualunque sia N**: ha un **costo O(1)** ("ordine costante").

| N | Passi del ciclo | Operazioni della formula |
|---|---|---|
| 1 000 | 1 000 | 3 |
| 100 000 | 100 000 | 3 |
| 1 000 000 | 1 000 000 | 3 |

Non è un dettaglio da dimenticare: ogni volta che un risultato si può ottenere con un calcolo diretto, conviene preferirlo al ciclo. Il ciclo resta necessario quando, come nell'esempio precedente, i dati non seguono una regola fissa e vanno letti uno a uno.

**L'accumulatore che esce dal proprio tipo.** Un accumulatore cresce a ogni iterazione, e un `int` ha spazio solo fino a 2 147 483 647 (Capitolo 8). Con la somma dei primi N interi il limite si raggiunge prima di quanto si pensi:

```c
#include <stdio.h>

int main(void) {
    int n, i;
    int somma;

    n = 65535;
    somma = 0;
    for (i = 1; i <= n; i++) {
        somma += i;
    }
    printf("N = %d  ->  somma (int) = %d\n", n, somma);

    n = 65536;
    somma = 0;
    for (i = 1; i <= n; i++) {
        somma += i;
    }
    printf("N = %d  ->  somma (int) = %d\n", n, somma);

    return 0;
}
```

```text
N = 65535  ->  somma (int) = 2147450880
N = 65536  ->  somma (int) = -2147450880
```

Con N = 65535 la somma vera (2 147 450 880) entra ancora in un `int`. Con N = 65536 la somma vera (2 147 516 416) supera il massimo: il valore memorizzato non è più quello corretto, e il compilatore non avvisa di nulla, perché il programma compila e viene eseguito comunque.

Per periodi lunghi — un anno, dieci anni — l'accumulatore va dichiarato di un tipo più ampio: `unsigned long long`, che arriva fino a circa $1,8 \times 10^{19}$. Lo specificatore di formato corrispondente è `%llu`; con il comando di compilazione raccomandato dal Capitolo 5 (l'opzione `-D__USE_MINGW_ANSI_STDIO`) funziona correttamente anche su Windows.

```c
#include <stdio.h>

int main(void) {
    int n = 100000, i;
    unsigned long long somma = 0;

    for (i = 1; i <= n; i++) {
        somma += i;
    }
    printf("N = %d  ->  somma (unsigned long long) = %llu\n", n, somma);
    return 0;
}
```

```text
N = 100000  ->  somma (unsigned long long) = 5000050000
```

**Casi limite.** Scegliere il tipo giusto non basta se si sbaglia il calcolo intermedio: in `(long) n * (n + 1) / 2` il cast su `n` serve a far avvenire la moltiplicazione nel tipo largo **prima** che il risultato superi i limiti di un `int`; scritto senza cast, `n * (n + 1)` verrebbe calcolato come `int` e potrebbe già andare in overflow, anche se il risultato finale fosse poi assegnato a una variabile più larga.

## 11.6 Cicli annidati

Il corpo di un ciclo può contenere un altro ciclo. Per **ogni** iterazione del ciclo esterno, quello interno viene eseguito **per intero**.

```c
#include <stdio.h>

int main(void) {
    int settimana, giorno;

    for (settimana = 1; settimana <= 3; settimana++) {
        printf("Settimana %d:", settimana);
        for (giorno = 1; giorno <= 7; giorno++) {
            printf(" %2d", (settimana - 1) * 7 + giorno);
        }
        printf("\n");
    }
    return 0;
}
```

```text
Settimana 1:  1  2  3  4  5  6  7
Settimana 2:  8  9 10 11 12 13 14
Settimana 3: 15 16 17 18 19 20 21
```

Il corpo del ciclo interno viene eseguito 3 × 7 = 21 volte. Ogni ciclo ha il **suo** contatore: usare la stessa variabile per entrambi è un errore. I cicli annidati sono lo strumento per tutto ciò che ha righe e colonne: tabelle, griglie, immagini (Capitolo 16).

## 11.7 `break`, `continue` e cicli infiniti

* **`break`** termina subito il ciclo che lo contiene: l'esecuzione prosegue dopo il blocco.
* **`continue`** termina l'iterazione corrente: si passa direttamente alla valutazione della condizione (nel `for`, prima viene eseguito l'aggiornamento).

```c
#include <stdio.h>

int main(void) {
    int i;

    for (i = 1; i <= 10; i++) {
        if (i % 3 == 0) {
            continue;      // salta i multipli di 3
        }
        if (i == 8) {
            break;         // esce dal ciclo
        }
        printf("%d ", i);
    }
    printf("\nUscito con i = %d\n", i);
    return 0;
}
```

```text
1 2 4 5 7 
Uscito con i = 8
```

Nei cicli annidati `break` e `continue` agiscono solo sul ciclo **più interno** che li contiene. Vanno usati con parsimonia: un ciclo con molte uscite è difficile da seguire. Spesso un flag nella condizione (sezione 11.5) è più chiaro.

### Cicli infiniti

Un ciclo infinito viola la proprietà di **finitezza** dell'algoritmo (sezione 1.4). Le cause più frequenti:

| Codice | Che cosa succede |
|---|---|
| `while (i <= 10) { printf("%d\n", i); }` | manca l'aggiornamento: `i` non cambia mai |
| `while (i <= 5);` | il punto e virgola è un corpo vuoto: il blocco che segue non fa parte del ciclo |
| `for (i = 10; i > 0; i++)` | l'aggiornamento va nella direzione sbagliata |
| `while (i != 10) { i += 3; }` | la condizione di uscita viene "saltata": conviene `i < 10` |
| `for (i = 0; i < 3; i++);` | non è infinito, ma il corpo è vuoto: l'istruzione che segue viene eseguita una volta sola |

Nel Prompt dei comandi un programma bloccato in un ciclo infinito si interrompe con **Ctrl+C**.

A volte il ciclo infinito è voluto: il firmware di un distributore o di un contatore deve funzionare finché c'è corrente. Si scrive `while (1) { … }` oppure `for (;;) { … }` e, se serve, si esce con un `break` quando si verifica una condizione precisa.

## 11.8 Lavorare con le cifre di un numero

Con `% 10` si ottiene l'ultima cifra di un intero; con `/ 10` la si elimina (sezione 9.2). Ripetendo le due operazioni si scorrono tutte le cifre, **da destra verso sinistra**:

```c
#include <stdio.h>

int main(void) {
    int num, cifre = 0, somma = 0;

    scanf("%d", &num);
    do {
        somma += num % 10;   // ultima cifra
        num /= 10;           // la elimina
        cifre++;
    } while (num > 0);
    printf("%d cifre, somma %d\n", cifre, somma);
    return 0;
}
```

Con 2347 stampa `4 cifre, somma 16`. Il `do … while` gestisce il caso limite dello 0, che ha una cifra: con un `while` il corpo non verrebbe mai eseguito e il programma risponderebbe "0 cifre".

### Dal decimale al binario

Lo stesso schema, con 2 al posto di 10, estrae le **cifre binarie**: è il metodo delle divisioni successive.

```c
while (num > 0) {
    putchar(num % 2 + '0');
    num /= 2;
}
```

`num % 2` vale 0 oppure 1; sommando `'0'` (codice 48, Capitolo 8) si ottiene il carattere `'0'` o `'1'`. C'è però un problema: per 6 il programma stampa `011` e per 13 stampa `1011`. Le cifre sono giuste ma **al contrario**, perché il metodo produce per prima la cifra meno significativa. È un output non corretto anche se ogni calcolo è esatto.

Una soluzione è procedere **dall'alto**: si cerca la più grande potenza di 2 contenuta nel numero, poi si divide per potenze via via più piccole. Ogni quoziente è una cifra, ogni resto è ciò che rimane da convertire.

```c
#include <stdio.h>

int main(void) {
    int num, div = 1;

    scanf("%d", &num);
    while (num >= div * 2) {
        div *= 2;
    }
    while (div > 0) {
        putchar(num / div + '0');
        num %= div;
        div /= 2;
    }
    putchar('\n');
    return 0;
}
```

Per 13: `div` cresce fino a 8; poi 13 / 8 = 1 (resta 5), 5 / 4 = 1 (resta 1), 1 / 2 = 0, 1 / 1 = 1. Output: `1101`. Per 0 stampa `0`.

### Dal decimale al binario con scorrimenti e maschere

Nella sezione 9.6 abbiamo visto che `(num >> i) & 1` vale il bit `i` di `num`. Se lo si legge per `i` da 31 fino a 0, i bit escono **già nell'ordine giusto**, dal più significativo al meno significativo: non servono né divisioni né il capovolgimento delle cifre. Un `unsigned int` ha 32 bit (Capitolo 8), quindi il ciclo ha un numero di ripetizioni noto: il `for` è la scelta naturale.

Prima versione, la più esplicita: si sposta il bit in fondo, si ritaglia con la maschera `1` e si decide con un `if` quale carattere stampare.

```c
#include <stdio.h>

int main(void) {
    unsigned int num, tmp;
    int i;

    scanf("%u", &num);
    for (i = 31; i >= 0; i--) {
        tmp = num >> i;
        if (tmp & 1) {
            putchar('1');
        } else {
            putchar('0');
        }
    }
    putchar('\n');
    return 0;
}
```

Con 13 stampa `00000000000000000000000000001101`. Seconda versione: `(num >> i) & 1` vale già 0 oppure 1, e sommando `'0'` (come nel metodo delle divisioni) diventa il carattere giusto. Il corpo del ciclo si riduce a una riga:

```c
for (i = 31; i >= 0; i--) {
    putchar(((num >> i) & 1) + '0');
}
```

Resta il problema degli **zeri iniziali**: 13 compare con ventotto zeri davanti. Terza versione: si parte dalla posizione del primo bit a 1, cercandola con un ciclo, e si usa l'operatore condizionale `? :` (sezione 10.5) per scegliere il carattere:

```c
#include <stdio.h>

int main(void) {
    unsigned int num;
    int i = 31;

    scanf("%u", &num);
    while (i > 0 && ((num >> i) & 1) == 0) {
        i--;                                    /* salta gli zeri iniziali */
    }
    for (; i >= 0; i--) {
        putchar(((num >> i) & 1) ? '1' : '0');
    }
    putchar('\n');
    return 0;
}
```

Con 13 stampa `1101`, con 6 stampa `110`, con 0 stampa `0` e con 255 stampa `11111111`. La condizione `i > 0` nel primo ciclo ha il compito di fermarsi sull'ultimo bit anche quando `num` vale 0: senza, per 0 la variabile `i` scenderebbe fino a −1 e lo scorrimento di un numero negativo di posizioni è comportamento indefinito (sezione 9.6). Come sempre, il caso limite è lo 0.

Le tre soluzioni si confrontano così:

| Metodo | Ordine delle cifre | Zeri iniziali | Operazioni per cifra |
|---|---|---|---|
| Divisioni successive (resto) | dal basso: **al contrario** | nessuno | `%` e `/` |
| Dall'alto con potenze di 2 | giusto | nessuno | `/` e `%` |
| Scorrimento e maschera | giusto | da eliminare | `>>` e `&` |

Il terzo metodo non usa divisioni: scorrere e mascherare sono operazioni elementari per il processore, ed è il modo in cui si lavora sui bit nei programmi che comunicano con i dispositivi.

### Esercizio 11.1 — Cifre in uscita, cifre in entrata

Il display di un contachilometri digitale riceve i numeri una cifra alla volta, e la tastiera numerica di un bancomat trasmette un carattere per ogni tasto premuto. In entrambi i casi il programma lavora con **caratteri**, non con numeri.

1. Scrivi un programma che legge un intero non negativo e ne stampa le cifre **una per riga**, dalla più significativa alla meno significativa, usando solo `putchar`. Con 2347 l'output è `2`, `3`, `4`, `7` su quattro righe. *Suggerimento: adatta il metodo "dall'alto" con le potenze di 10.*
2. Scrivi un programma che legge con `getchar` una sequenza di cifre terminata dall'a capo e le **assembla** in un unico numero intero, poi stampa il doppio di quel numero. Con `2347` stampa `4694`. *Suggerimento: per ogni carattere* `c`*, il numero diventa* `num * 10 + (c - '0')`.
3. Per ciascun programma: quale ciclo hai scelto e perché? Qual è la sentinella nel secondo?
4. Casi limite: che cosa fa il primo programma con 0 e con 1000? Che cosa fa il secondo se l'utente preme subito Invio, o digita `12a4`? Decidi il comportamento corretto e realizzalo.
5. Quante cifre può avere al massimo il numero perché il secondo programma non vada in overflow?

### Esercizio 11.2 — Il convertitore difettoso

Un tecnico ha scritto questa versione del convertitore "dall'alto":

```c
#include <stdio.h>

int main(void) {
    int num, div = 1;

    scanf("%d", &num);
    while (num > div) {
        div *= 2;
    }
    div /= 2;
    while (div > 0) {
        putchar(num / div + '0');
        num %= div;
        div /= 2;
    }
    putchar('\n');
    return 0;
}
```

Con 6 stampa `110` e con 13 stampa `1101`: sembra corretto. Poi qualcuno prova 8 e ottiene `200`.

1. Costruisci la trace table per `num = 8` (colonne: `num`, `div`, carattere stampato). In quale punto nasce l'errore?
2. Per quali numeri il programma sbaglia? Verifica la tua ipotesi con 1, 2, 4, 16 e con 0.
3. Perché i valori di prova 6 e 13 non hanno fatto scoprire il difetto? Che cosa insegna sulla scelta dei casi di prova?
4. Correggi il programma in due modi diversi e verifica entrambi con 0, 1, 8, 13 e 255.
5. Modifica la versione corretta perché stampi il numero in **ottale** (base 8). Che cosa cambia? E per la base 16, quale problema in più bisogna risolvere?
6. Usa gli operatori di scorrimento e le maschere (sezione 9.6) per convertire lo stesso numero in binario. Quanti cicli e quante iterazioni servono? Confrontale con quelle dei due metodi precedenti per 13 e per 1 000 000.

## 11.9 Confrontare due algoritmi: il massimo comun divisore

Un'impresa edile deve piastrellare il pavimento di una stanza rettangolare di 420 cm × 300 cm con piastrelle **quadrate, tutte uguali e intere** (niente tagli). Qual è il lato massimo possibile? Quante piastrelle servono?

Il lato deve entrare un numero intero di volte in entrambi i lati della stanza: deve essere un **divisore comune** di 420 e 300. Il più grande tra i divisori comuni si chiama **massimo comun divisore** (MCD). Il colore delle piastrelle e il prezzo sono dati **inutili** per questo calcolo.

Lo stesso problema si può risolvere in due modi molto diversi. Qui ci interessa soprattutto **confrontarli**: stesso risultato, costo diverso, come con la somma e la formula di Gauss della sezione 11.5.

### Algoritmo 1: ricerca esaustiva

Si provano tutti i candidati, da 2 fino al più piccolo dei due numeri, e si ricorda l'**ultimo** che divide entrambi. Si parte da `mcd = 1` perché 1 divide sempre ogni numero. La divisibilità si controlla con `%` (sezione 9.2) e le due condizioni si combinano con `&&`:

```c
mcd = 1;
for (divisore = 2; divisore <= a && divisore <= b; divisore++) {
    if (a % divisore == 0 && b % divisore == 0) {
        mcd = divisore;
    }
}
```

### Algoritmo 2: Euclide

Si basa su due fatti:

* `MCD(a, b)` è uguale a `MCD(b, a % b)`;
* `MCD(a, 0)` è uguale ad `a`.

Il primo fatto vale perché ogni divisore comune di `a` e `b` divide anche il resto `r = a - q·b` (dove `q` è il quoziente), e viceversa: la coppia `(a, b)` e la coppia `(b, r)` hanno gli stessi divisori comuni, ma la seconda ha numeri più piccoli. Si ripete finché il resto vale 0.

```c
while (b != 0) {
    r = a % b;
    a = b;
    b = r;
}
```

Traccia con 420 e 300:

| Passo | `a` | `b` | `r = a % b` | Nuova coppia (`a`, `b`) |
|---|---|---|---|---|
| 1 | 420 | 300 | 120 | (300, 120) |
| 2 | 300 | 120 | 60 | (120, 60) |
| 3 | 120 | 60 | 0 | (60, 0) |

Quando `b` vale 0, in `a` c'è il risultato: MCD = 60. Il lato è 60 cm, e servono (420 / 60) · (300 / 60) = 7 · 5 = 35 piastrelle.

### Il programma completo, con due contatori

Per confrontare i due metodi si conta quante iterazioni fa ciascuno, con due variabili con il ruolo di **contatore** (sezione 9.4): `passiEuclide` e `passiEsaustiva`. Il ciclo di Euclide **distrugge** `a` e `b`: per questo i valori letti vengono conservati in `ta` e `tb` e ripristinati prima del secondo algoritmo. L'input viene validato con un `do … while` (sezione 11.2).

```c
#include <stdio.h>

int main(void) {
    int ta, tb, a, b, r, divisore, mcd = 1;
    int passiEuclide = 0, passiEsaustiva = 0;

    do {
        printf("Lati del pavimento in cm (due interi positivi): ");
        scanf("%d %d", &ta, &tb);
    } while (ta <= 0 || tb <= 0);

    a = ta;
    b = tb;
    while (b != 0) {
        r = a % b;
        a = b;
        b = r;
        passiEuclide++;
    }
    printf("Euclide:   MCD = %d in %d passi\n", a, passiEuclide);

    a = ta;
    b = tb;
    for (divisore = 2; divisore <= a && divisore <= b; divisore++) {
        passiEsaustiva++;
        if (a % divisore == 0 && b % divisore == 0) {
            mcd = divisore;
        }
    }
    printf("Esaustiva: MCD = %d in %d passi\n", mcd, passiEsaustiva);
    printf("Piastrelle di lato %d cm: %d\n", mcd, (ta / mcd) * (tb / mcd));
    return 0;
}
```

```text
Lati del pavimento in cm (due interi positivi): 420 300
Euclide:   MCD = 60 in 3 passi
Esaustiva: MCD = 60 in 299 passi
Piastrelle di lato 60 cm: 35
```

### Confronto

Con altre coppie di numeri il programma dà:

| `a` | `b` | MCD | Passi di Euclide | Passi della ricerca esaustiva |
|---|---|---|---|---|
| 60 | 24 | 12 | 2 | 23 |
| 420 | 300 | 60 | 3 | 299 |
| 1 000 000 | 999 999 | 1 | 2 | 999 998 |
| 832 040 | 514 229 | 1 | 28 | 514 228 |

* **Ricerca esaustiva:** i passi sono sempre `min(a, b) − 1`, perché il ciclo prosegue anche dopo aver trovato il divisore giusto. Il costo cresce **in proporzione al numero più piccolo**: come il ciclo della somma, è un costo **O(N)**.
* **Euclide:** il numero di passi dipende dai resti, non dalla grandezza dei numeri. Ogni due passi circa il valore si **dimezza almeno**, per questo bastano pochi passi anche con numeri enormi. Il costo cresce con il **logaritmo** del numero: si scrive **O(log N)**.
* **Il caso peggiore** di Euclide si ha con due numeri di Fibonacci consecutivi, come 832 040 e 514 229: 28 passi, contro più di mezzo milione della ricerca esaustiva.

La lezione è la stessa della sezione 11.5: due algoritmi corretti possono avere costi enormemente diversi, e un contatore inserito nel ciclo è il modo più semplice per **misurarlo**. Per numeri piccoli la differenza non si vede; per numeri grandi decide se il programma risponde subito o dopo molto tempo.

### Casi limite

* **Valori nulli o negativi.** Con `a` o `b` uguali a 0, il `for` della ricerca esaustiva non entra e il programma stampa `1`: sbagliato, perché `MCD(0, 5)` vale 5. Per questo la lettura è validata e accetta solo interi positivi.
* **Numeri uguali.** Con `a = b = 7` Euclide ci mette 1 passo, la ricerca esaustiva 6; il risultato è 7. Con `b = 1` il risultato è 1: Euclide ci mette 1 passo e la ricerca esaustiva non fa nemmeno un'iterazione.
* **Overflow.** Con 1 000 000 e 999 999 il numero di piastrelle `(ta / mcd) * (tb / mcd)` supera il massimo di un `int` e il programma stampa un numero **negativo** (Capitolo 8). Il problema è nel prodotto finale, non nell'MCD.

### Esercizio 11.3 — Ingranaggi in fase

In una trasmissione due ruote dentate, con `z1` e `z2` denti, sono a contatto. Il progettista vuole sapere dopo quanti denti le due ruote tornano **nella stessa posizione di partenza** e quanti giri compie ciascuna. Il materiale delle ruote, il modulo e il colore sono dati **inutili** per questo calcolo.

1. Con `z1 = 48` e `z2 = 36`, calcola a mano l'MCD con Euclide scrivendo la trace table. Il numero di denti dopo cui le ruote tornano in fase è il **minimo comune multiplo**, `z1 · z2 / MCD`: calcolalo e ricava i giri di ciascuna ruota.
2. Scrivi il programma: legge `z1` e `z2` (con validazione: interi positivi), calcola l'MCD con Euclide e stampa MCD, minimo comune multiplo e giri delle due ruote. Provalo con (48, 36), (60, 24), (20, 20) e (17, 5). Risultati attesi per MCD, minimo comune multiplo e giri: (12, 144, 3, 4), (12, 120, 2, 5), (20, 20, 1, 1), (1, 85, 5, 17).
3. Il minimo comune multiplo si può scrivere `z1 * z2 / mcd` oppure `z1 / mcd * z2`. Danno lo stesso risultato? Quale dei due rischia l'overflow con valori grandi, e perché?
4. Un compagno propone un altro algoritmo: per ogni `i` da 2 in su, finché `z1` e `z2` sono **entrambi divisibili** per `i`, li dividi per `i` e moltiplichi il risultato per `i`; poi passi all'`i` successivo. Fino a quando si ripete il ciclo? Fai la traccia per 60 e 24 e confronta il risultato con quello di Euclide.
5. Nell'algoritmo del compagno serve controllare che `i` sia **primo** (come nella sezione 11.5)? Perché? Quanti passi fa, nel caso peggiore, rispetto a Euclide e alla ricerca esaustiva?

## Domande di comprensione

1. Quali sono i tre ingredienti di un ciclo ben costruito? Che cosa succede se ne manca uno?
2. Che differenza c'è tra `while` e `do … while`? Fai un esempio in cui il secondo è la scelta naturale.
3. In che ordine vengono eseguite le tre parti di un `for`? Riscrivi `for (i = 10; i > 0; i -= 2)` con un `while` ed elenca i valori di `i`.
4. Che differenza c'è tra iterazione definita e indefinita? Quale ciclo si sceglie in ciascun caso?
5. Che cos'è una sentinella? Perché servono due letture, una prima del ciclo e una alla fine del corpo?
6. Perché, cercando il massimo, non è sempre corretto inizializzare la variabile a 0?
7. Quante volte viene eseguito il corpo del ciclo interno in due `for` annidati da 4 e da 6 iterazioni? Su quale ciclo agisce un `break` scritto nel ciclo interno?
8. Elenca tre cause di ciclo infinito. Come si interrompe il programma dal Prompt dei comandi? Quando un ciclo infinito è voluto?
9. Perché un ciclo che calcola la somma dei primi N interi ha un costo O(N), mentre la formula di Gauss ha un costo O(1)? In quale caso un ciclo resta comunque necessario?
10. Un accumulatore dichiarato `int` somma i numeri da 1 a 100 000. Perché il risultato non è corretto? Quale tipo e quale specificatore di formato andrebbero usati?
11. Perché la ricerca esaustiva dell'MCD fa sempre `min(a, b) − 1` passi, anche dopo aver trovato il divisore giusto? Perché Euclide ne fa molti meno?
12. Nel programma dell'MCD, perché i valori letti si conservano in `ta` e `tb`? Che cosa succederebbe se si usasse direttamente `a` per il secondo algoritmo?
13. Come si ottiene il bit `i` di un numero con uno scorrimento e una maschera? Perché, leggendo `i` da 31 a 0, le cifre binarie escono nell'ordine giusto? Come si evitano gli zeri iniziali e quale caso limite richiede attenzione?
