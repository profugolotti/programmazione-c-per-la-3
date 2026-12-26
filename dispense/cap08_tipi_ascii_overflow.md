# CAPITOLO 8: Tipi, codifica ASCII, conversioni e overflow

## Introduzione e caso di studio

Quando inviamo un messaggio, la rete non trasporta lettere: trasporta **numeri**. Il testo `Ciao` parte dal telefono come la sequenza di byte `67 105 97 111`, e il telefono che lo riceve trasforma di nuovo quei numeri in lettere. Perché funzioni, mittente e destinatario devono usare la stessa **codifica**, cioè la stessa tabella che associa a ogni simbolo un numero. Se un disturbo sulla linea cambia un solo bit, `C` (67, in binario `01000011`) può arrivare come `A` (65, `01000001`): il byte è valido, il messaggio è sbagliato.

Lo stesso accade dentro un programma. Ogni variabile è una sequenza di bit, e il suo **tipo** stabilisce quanti bit occupa e come vanno interpretati. Gli stessi 8 bit `11111111` valgono 255 in un tipo senza segno e −1 in un tipo con segno; un numero troppo grande per il suo tipo "riparte da capo" senza alcun avviso; un numero con la virgola copiato in un intero perde i decimali. In questo capitolo vediamo i tipi del C, la codifica ASCII dei caratteri, le conversioni tra tipi e i loro tranelli: overflow, problema del segno e precisione dei numeri reali.

## Definizioni chiave

* **Tipo di dato:** stabilisce quanti byte occupa una variabile, quali valori può assumere e come vanno interpretati i suoi bit.
* **`sizeof`:** operatore che restituisce la dimensione in byte di un tipo o di una variabile.
* **Codifica dei caratteri:** tabella che associa a ogni simbolo un numero. La più importante è l'**ASCII**.
* **Tipo con segno e senza segno (`signed`, `unsigned`):** un tipo con segno rappresenta valori positivi e negativi; uno senza segno solo valori maggiori o uguali a zero.
* **Overflow:** situazione in cui il risultato di un'operazione non è rappresentabile nel tipo previsto.
* **Conversione implicita:** cambio di tipo eseguito automaticamente dal compilatore, per esempio in un'espressione tra un `int` e un `double`.
* **Cast (conversione esplicita):** cambio di tipo richiesto dal programmatore scrivendo il tipo tra parentesi, per esempio `(double)a`.
* **Troncamento e arrotondamento:** il troncamento elimina la parte decimale (7,8 → 7); l'arrotondamento sceglie l'intero più vicino (7,8 → 8).
* **Virgola mobile:** rappresentazione dei numeri reali con segno, esponente e mantissa (standard IEEE 754), usata da `float` e `double`.

## 8.1 Tipi e dimensioni

Lo standard del C fissa solo le **dimensioni minime** dei tipi: quelle reali dipendono dal compilatore e dal sistema. La tabella riporta i valori tipici di un PC a 64 bit.

| Tipo | Categoria | Dimensione tipica | Intervallo di valori tipico |
|---|---|---|---|
| `char` | Carattere / intero | 1 byte (8 bit) | $-128 \dots 127$ oppure $0 \dots 255$ (dipende dal compilatore) |
| `short` | Intero | 2 byte (16 bit) | $-32\,768 \dots 32\,767$ |
| `int` | Intero | 4 byte (32 bit) | $-2\,147\,483\,648 \dots 2\,147\,483\,647$ |
| `long` | Intero | 4 byte (Windows) o 8 byte (Linux, macOS) | Come `int` (4 byte) o come `long long` (8 byte) |
| `long long` | Intero | 8 byte (64 bit) | $\approx -9{,}22 \times 10^{18} \dots +9{,}22 \times 10^{18}$ |
| `float` | Virgola mobile | 4 byte (32 bit) | $\approx \pm 3{,}4 \times 10^{38}$, circa 6–7 cifre significative |
| `double` | Virgola mobile | 8 byte (64 bit) | $\approx \pm 1{,}8 \times 10^{308}$, circa 15–16 cifre significative |
| `long double` | Virgola mobile | 8, 12 o 16 byte | Almeno quanto `double`; fino a circa 33 cifre significative |
| `void` | Nessun valore | — | Indica l'assenza di un valore (es. una funzione che non restituisce nulla) |

Per conoscere con certezza le dimensioni sul proprio sistema si usa l'operatore `sizeof`, che restituisce un valore di tipo `size_t` da stampare con `%zu`:

```c
/* dimensioni.c
 * Dimensione in byte dei tipi fondamentali
 */
#include <stdio.h>

int main(void)
{
    printf("%-12s %zu byte\n", "char", sizeof(char));
    printf("%-12s %zu byte\n", "short", sizeof(short));
    printf("%-12s %zu byte\n", "int", sizeof(int));
    printf("%-12s %zu byte\n", "long", sizeof(long));
    printf("%-12s %zu byte\n", "long long", sizeof(long long));
    printf("%-12s %zu byte\n", "float", sizeof(float));
    printf("%-12s %zu byte\n", "double", sizeof(double));
    printf("%-12s %zu byte\n", "long double", sizeof(long double));
    return 0;
}
```

Con il `gcc` di Code::Blocks su Windows a 64 bit l'output è:

```text
char         1 byte
short        2 byte
int          4 byte
long         4 byte
long long    8 byte
float        4 byte
double       8 byte
long double  16 byte
```

Su Linux lo stesso programma stampa `long 8 byte`: è il motivo per cui un programma che deve essere portabile non dà per scontata la dimensione di `long`. I valori minimi e massimi di ogni tipo intero sono definiti come costanti nell'header `<limits.h>` (per esempio `INT_MAX`).

> Senza l'opzione `-D__USE_MINGW_ANSI_STDIO` (Capitolo 5), la `printf` di Windows non riconosce `%zu`: è uno dei motivi per cui la usiamo sempre.

## 8.2 Tipi con segno e senza segno

I modificatori `signed` e `unsigned` si applicano ai tipi interi (`char`, `short`, `int`, `long`, `long long`) e stabiliscono se il tipo può rappresentare anche valori negativi.

| Modificatore | Effetto sul tipo |
|---|---|
| `signed` | Il tipo rappresenta valori positivi e negativi. Per `short`, `int`, `long` e `long long` è implicito: `int` e `signed int` sono lo stesso tipo. |
| `unsigned` | Il tipo rappresenta solo valori $\ge 0$; il valore massimo diventa circa il doppio. Ad esempio un `unsigned int` a 32 bit va da $0$ a $4\,294\,967\,295$, un `unsigned char` da $0$ a $255$. |

Con $n$ bit si rappresentano $2^n$ valori diversi: con 8 bit sono 256. Un tipo senza segno li usa tutti per i numeri da $0$ a $2^n - 1$; un tipo con segno li divide a metà, da $-2^{n-1}$ a $2^{n-1} - 1$, cioè da $-128$ a $127$ per 8 bit.

> **Il caso di `char`.** `char`, `signed char` e `unsigned char` sono **tre tipi distinti**. Se un `char` senza modificatore abbia segno o no dipende dal compilatore e dal processore: con `gcc` su PC ha segno, su Linux per processori ARM (ad esempio Raspberry Pi) no. Per usare un `char` come piccolo numero intero conviene quindi scrivere sempre `signed char` o `unsigned char`.

## 8.3 Tipi e specificatori di formato

Ogni tipo ha il suo specificatore. In alcuni casi lo specificatore cambia tra `printf` e `scanf`.

| Tipo di dato | `printf` | `scanf` |
|---|---|---|
| `char` (come carattere) | `%c` | `%c` |
| `signed char` (come numero) | `%hhd` | `%hhd` |
| `unsigned char` (come numero) | `%hhu` | `%hhu` |
| `short` / `signed short` | `%hd` | `%hd` |
| `unsigned short` | `%hu` | `%hu` |
| `int` / `signed int` | `%d` | `%d` |
| `unsigned int` | `%u` | `%u` |
| `long` / `signed long` | `%ld` | `%ld` |
| `unsigned long` | `%lu` | `%lu` |
| `long long` / `signed long long` | `%lld` | `%lld` |
| `unsigned long long` | `%llu` | `%llu` |
| `float` | `%f` | `%f` |
| `double` | `%f` (oppure `%lf`) | `%lf` |
| `long double` | `%Lf` | `%Lf` |
| `size_t` (risultato di `sizeof`) | `%zu` | `%zu` |

**Perché `printf` e `scanf` differiscono.** `printf` riceve dei *valori*, e prima della chiamata i tipi piccoli vengono **promossi**: `char` e `short` diventano `int`, `float` diventa `double`. Per questo in `printf` un `char` si può stampare anche con `%d` e un `float` con `%f`. `scanf` riceve invece un *indirizzo* e deve sapere esattamente quanti byte scrivere in memoria: `%f` (4 byte, `float`) e `%lf` (8 byte, `double`) **non** sono intercambiabili, e lo stesso vale per `%hhd`, `%hd` e `%d`.

## 8.4 I caratteri sono numeri: la codifica ASCII

Un `char` contiene un **numero**, il codice del carattere. La codifica **ASCII** usa 7 bit e definisce quindi $2^7 = 128$ codici, da 0 a 127 (la tabella completa è nel compendio alla fine del capitolo):

* da 0 a 31, e il 127, ci sono i **caratteri di controllo**, non stampabili: ad esempio 10 è l'a capo `'\n'` e 9 la tabulazione `'\t'`;
* 32 è lo **spazio**;
* le cifre `'0'`…`'9'` occupano i codici consecutivi da **48** a 57;
* le maiuscole `'A'`…`'Z'` occupano i codici da **65** a 90, le minuscole `'a'`…`'z'` da **97** a 122.

Basta ricordare tre numeri, **48** (`'0'`), **65** (`'A'`) e **32** (la distanza tra maiuscole e minuscole): tutti gli altri si ricavano, perché cifre e lettere sono consecutive.

Lo specificatore decide **come** mostrare il numero contenuto in un `char`, e nelle espressioni un `char` viene convertito in `int`, quindi si può fare aritmetica sui caratteri:

```c
char c = 'A';

printf("%c %d %x %o\n", c, c, c, c);  /* A 65 41 101                       */
printf("%c %d\n", c + 1, c + 1);      /* B 66   carattere successivo        */
printf("%c\n", c + 32);               /* a      da maiuscola a minuscola    */
printf("%d\n", 'a' - 'A');            /* 32                                */

printf("%c %d\n", '7', '7');          /* 7 55   il carattere '7' NON vale 7 */
printf("%d\n", '7' - '0');            /* 7      da cifra a valore numerico  */

printf("[%c] %d\n", ' ', ' ');        /* [ ] 32 anche lo spazio ha un codice */
printf("%d %d\n", '\n', '\0');        /* 10 0                              */
```

Torniamo al caso di studio: ecco un messaggio "trasmesso" come sequenza di codici e "ricevuto" stampando i codici come caratteri.

```c
/* messaggio.c
 * Un messaggio trasmesso come sequenza di codici
 */
#include <stdio.h>

int main(void)
{
    char c1 = 'C', c2 = 'i', c3 = 'a', c4 = 'o';

    printf("Testo:       %c%c%c%c\n", c1, c2, c3, c4);
    printf("Decimale:    %d %d %d %d\n", c1, c2, c3, c4);
    printf("Esadecimale: %02X %02X %02X %02X\n", c1, c2, c3, c4);
    printf("Ricevuto:    %c%c%c%c\n", 67, 105, 97, 111);
    return 0;
}
```

```text
Testo:       Ciao
Decimale:    67 105 97 111
Esadecimale: 43 69 61 6F
Ricevuto:    Ciao
```

### Oltre ASCII: le lettere accentate

ASCII contiene solo l'alfabeto inglese. Un byte, però, ha 8 bit e può assumere 256 valori: i codici da 128 a 255 sono usati da **codifiche estese**, diverse tra loro. In Latin-1 (ISO 8859-1) la `è` ha codice 232; la console di Windows usa di default un'altra codifica (CP850), in cui lo stesso codice corrisponde a un simbolo diverso; i file salvati in UTF-8, la codifica più diffusa oggi, rappresentano la `è` con **due** byte. Per questo una lettera accentata in una stringa può comparire sullo schermo come un simbolo strano e può sfalsare le colonne di una tabella (Capitolo 6). Finché non si controlla la codifica usata, nei programmi si scrive `Eta'` invece di `Età`.

## 8.5 Conversioni tra tipi

### Conversioni implicite nelle espressioni

Quando un operatore lavora su due valori di tipo diverso, il valore del tipo "più piccolo" viene convertito in quello del tipo "più grande" prima del calcolo: un `char` diventa `int`, un `int` diventa `double`. Se entrambi gli operandi sono interi, però, il risultato è intero:

```c
int a = 7, b = 2;
printf("%d %d\n", a / b, a % b);           /* 3 1    divisione intera e resto */
printf("%.1f\n", a / 2.0);                 /* 3.5    2.0 e' double: a viene convertito */
printf("%.1f\n", (double)a / b);           /* 3.5    cast su a, poi divisione tra double */
printf("%.1f\n", (double)(a / b));         /* 3.0    prima la divisione intera, poi il cast */
```

L'ultima riga è l'errore tipico: il cast arriva **dopo** che la divisione intera ha già perso la parte decimale. Il **cast** si scrive con il nome del tipo tra parentesi e si applica al valore che lo segue immediatamente.

### Conversioni nell'assegnamento: troncamento

Assegnando un valore a una variabile, il valore viene convertito nel tipo della variabile. Da reale a intero la parte decimale si **tronca**, non si arrotonda:

```c
int voto = 7.8;          /* voto vale 7 */
```

Il compilatore, anche con `-Wall -Wextra`, non lo segnala: serve l'opzione `-Wconversion`. Se il valore non è rappresentabile nel tipo di destinazione, il risultato cambia del tutto: `char c = 300;` mette in `c` il valore 44, e questa volta `gcc` avvisa (`overflow in conversion from 'int' to 'char' changes value from '300' to '44'`).

### Troncamento o arrotondamento?

Lo stesso valore reale può diventare un intero in due modi diversi:

```c
double media = (5 + 6 + 6.5) / 3;   /* 5.8333... */
int troncata = media;               /* 5: assegnamento, la parte decimale si perde */

printf("%.2f\n", media);            /* 5.83 */
printf("%.0f\n", media);            /* 6    printf arrotonda */
printf("%d\n", troncata);           /* 5 */
```

Il cast `(int)media` tronca come l'assegnamento. Per arrotondare un valore **positivo** all'intero più vicino con le sole operazioni viste finora si può scrivere `(int)(media + 0.5)`.

## 8.6 Overflow e problema del segno

Una variabile ha un numero fisso di bit. Quando un risultato non ci sta, il C **non segnala nessun errore durante l'esecuzione**.

### Tipi senza segno: il contachilometri

Un `unsigned char` va da 0 a 255. Come il contachilometri di un'auto, dopo il massimo riparte da zero, e prima dello zero c'è il massimo. Questo comportamento è **garantito dallo standard**: i calcoli sui tipi senza segno avvengono modulo $2^n$.

```c
unsigned char seq = 255;   /* numero di sequenza di un pacchetto, a 8 bit */
seq = seq + 1;
printf("%d\n", seq);       /* 0 */

unsigned char b = 0;
b = b - 1;
printf("%d\n", b);         /* 255 */
```

Nei protocolli di rete i numeri di sequenza dei pacchetti fanno proprio così: dopo il massimo ripartono da zero, e chi riceve deve saperlo.

### Tipi con segno: stessi bit, valori diversi

```c
signed char a = 127;
a = a + 1;
printf("%d\n", a);        /* -128   dopo il massimo si "riparte" dal minimo */

unsigned char u = 200;
signed char   v = 200;
printf("%d %d\n", u, v);  /* 200 -56   stessi 8 bit (0xC8), valori diversi */

signed char   s = -1;
unsigned char t = s;
unsigned int  x = s;
printf("%d %d %u %x\n", s, t, x, x);
                          /* -1 255 4294967295 ffffffff */
```

Gli stessi bit vengono interpretati in modo diverso a seconda del tipo: `-1` memorizzato in 8 bit è `11111111`, cioè `0xFF`, che letto senza segno vale 255. Assegnato a un `unsigned int` a 32 bit diventa `0xFFFFFFFF`, il valore massimo $4\,294\,967\,295$.

Il problema si presenta anche con i caratteri oltre il 127, come le lettere accentate:

```c
char e = 0xE8;            /* 'è' in Latin-1: riga E_, colonna _8 del compendio */
printf("%d\n", e);        /* -24 se char ha segno, 232 se non ce l'ha */
```

Su PC con `gcc` si ottiene −24: un confronto come `e > 100`, che per una `è` "dovrebbe" essere vero, risulta falso.

> **Che cosa è garantito e che cosa no.**
> * Per i tipi `unsigned` il "giro" è **garantito**: `0 - 1` diventa 255 in un `unsigned char`.
> * Per i tipi con segno più piccoli di `int`, come `signed char`, i calcoli avvengono in `int` e il risultato viene poi convertito: il valore ottenuto (−128, −56) **dipende dal compilatore**. Quelli indicati sono i valori prodotti da `gcc` e dalla quasi totalità dei compilatori, ma lo standard non li garantisce.
> * Per `int` e i tipi più grandi, un overflow durante un calcolo con segno, per esempio `INT_MAX + 1`, è un **comportamento indefinito**: il programma può dare un risultato qualunque. Va evitato scegliendo un tipo abbastanza grande.

## 8.7 I numeri reali non sono esatti

`float` e `double` memorizzano i numeri in **virgola mobile** (standard IEEE 754): un bit di segno, un esponente e una mantissa, come nella notazione scientifica ma in base 2. Ne derivano due conseguenze.

**1. La precisione è limitata.** Un `float` ha circa 7 cifre significative, un `double` circa 15–16. Già il numero intero 16 777 217 non è rappresentabile in un `float`:

```c
float f = 16777217;
printf("%.1f\n", f);      /* 16777216.0 */
```

**2. Molti numeri decimali "semplici" non sono rappresentabili esattamente.** In base 2 il numero 0,1 ha infinite cifre, come 1/3 in base 10, e in memoria ne viene conservata un'approssimazione:

```c
printf("%.20f\n", 0.1);     /* 0.10000000000000000555 */
printf("%.20f\n", 2.675);   /* 2.67499999999999982236 */
printf("%.2f\n", 2.675);    /* 2.67, non 2.68 */
```

Ecco spiegato l'arrotondamento "sbagliato" del Capitolo 6: `printf` arrotonda correttamente il valore che c'è davvero in memoria, che è leggermente inferiore a 2,675. Per lo stesso motivo `0.1 + 0.2` non è esattamente uguale a `0.3`, e due reali **non si confrontano mai con `==`**: si controlla che la loro differenza sia molto piccola (lo vedremo nel Capitolo 10).

I numeri rappresentabili, inoltre, non sono distribuiti in modo uniforme: sono molto fitti vicino allo zero e sempre più distanti tra loro al crescere del valore. Per questo un `float` può rappresentare $10^{38}$, ma non 16 777 217.

> **Quale tipo scegliere.** Per contare (pezzi, persone, giorni) si usano gli interi. Per misure e calcoli con decimali si usa `double`, salvo vincoli particolari di memoria. Per gli importi in euro i programmi professionali usano spesso interi in **centesimi**, così le somme sono esatte.

### Esercizio 8.1 — Il cifrario di Cesare

Giulio Cesare cifrava i messaggi sostituendo ogni lettera con quella che si trova 3 posizioni più avanti nell'alfabeto, ricominciando da capo dopo la Z: `A` diventa `D`, `X` diventa `A`. È il più semplice esempio di **cifratura**, alla base della sicurezza delle comunicazioni.

1. Scrivi l'espressione che, data una lettera maiuscola `c` e una chiave `k` tra 0 e 25, calcola la lettera cifrata. *(Suggerimento: trasforma la lettera nella sua posizione da 0 a 25 sottraendo `'A'`, usa l'operatore `%` per "ricominciare da capo", poi torna al codice ASCII.)*
2. Scrivi un programma che legga una lettera maiuscola e la chiave, e stampi la lettera cifrata e il suo codice ASCII. Verifica che con chiave 3 `X` diventi `A`.
3. Che cosa succede se l'utente inserisce una lettera minuscola? E una cifra? Individua i **casi limite** e quali di essi potrai gestire solo con l'istruzione `if`.
4. Come si decifra un messaggio? Scrivi l'espressione inversa, facendo attenzione al caso in cui la sottrazione dà un numero negativo.

### Esercizio 8.2 — La luminosità di un'immagine

In un'immagine digitale in scala di grigi ogni pixel è un `unsigned char`: 0 è il nero, 255 il bianco. Un programma di fotoritocco aumenta la luminosità aggiungendo a ogni pixel lo stesso valore.

1. Un pixel vale 220 e la luminosità aumenta di 60. Che valore ottieni in un `unsigned char`? Di che colore diventa il pixel? Verificalo con un programma.
2. Spiega il risultato con l'aritmetica modulo 256. Perché il compilatore non segnala nulla?
3. Proponi due modi per evitare il problema: uno che cambia il **tipo** della variabile in cui si fa il calcolo, e uno che richiede una **selezione**, da scrivere quando studieremo l'istruzione `if`.
4. Il programma deve anche mostrare la luminosità del pixel in percentuale, con una cifra decimale: scrivi l'istruzione per un pixel che vale 200 (risultato atteso: `78.4%`). Quale errore di conversione devi evitare nella divisione?

## Domande di comprensione

1. Perché lo standard del C fissa solo le dimensioni minime dei tipi? Come si conosce la dimensione reale di un tipo su un certo sistema?
2. Quali valori può assumere un `unsigned char`? E un `signed char`? Perché lo stesso byte `11111111` vale 255 nel primo e −1 nel secondo?
3. Perché in `printf` si può stampare un `float` con `%f`, mentre in `scanf` per un `double` serve `%lf`?
4. Quali codici ASCII conviene ricordare a memoria? Come si ricava il codice di `'G'`, di `'g'` e di `'5'`? Come si ottiene il valore numerico di una cifra letta come carattere?
5. Che cosa stampano `7 / 2`, `7 % 2`, `7 / 2.0` e `(double)(7 / 2)`? Spiega la differenza tra le ultime due.
6. Qual è la differenza tra troncamento e arrotondamento? Come ottieni ciascuno dei due a partire da un `double`?
7. Che cos'è l'overflow? Che differenza c'è, secondo lo standard, tra l'overflow di un `unsigned char` e quello di un `int`?
8. Perché `printf("%.2f", 2.675)` stampa `2.67`? Perché due numeri reali non si confrontano con `==`?

---

> ## Compendio: la codifica ASCII
>
> Il codice esadecimale di un simbolo si ottiene accostando la cifra della sua riga a quella della sua colonna. Ad esempio `A` si trova nella riga `4_` e nella colonna `_1`, quindi il suo codice è `0x41` $= 4 \cdot 16 + 1 = 65$. Le sigle (`NUL`, `LF`, `CR`, …) indicano i caratteri di controllo; `SP` è lo spazio.
>
> | | **\_0** | **\_1** | **\_2** | **\_3** | **\_4** | **\_5** | **\_6** | **\_7** | **\_8** | **\_9** | **\_A** | **\_B** | **\_C** | **\_D** | **\_E** | **\_F** |
> | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
> | **0\_** | NUL | SOH | STX | ETX | EOT | ENQ | ACK | BEL | BS | HT | LF | VT | FF | CR | SO | SI |
> | **1\_** | DLE | DC1 | DC2 | DC3 | DC4 | NAK | SYN | ETB | CAN | EM | SUB | ESC | FS | GS | RS | US |
> | **2\_** | SP | \! | \" | \# | \$ | \% | \& | \' | \( | \) | \* | \+ | \, | \- | \. | \/ |
> | **3\_** | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | \: | \; | \< | \= | \> | \? |
> | **4\_** | \@ | A | B | C | D | E | F | G | H | I | J | K | L | M | N | O |
> | **5\_** | P | Q | R | S | T | U | V | W | X | Y | Z | \[ | \\ | \] | \^ | \_ |
> | **6\_** | \` | a | b | c | d | e | f | g | h | i | j | k | l | m | n | o |
> | **7\_** | p | q | r | s | t | u | v | w | x | y | z | \{ | \| | \} | \~ | DEL |
> | **8\_** | – | – | – | – | – | – | – | – | – | – | – | – | – | – | – | – |
> | **9\_** | – | – | – | – | – | – | – | – | – | – | – | – | – | – | – | – |
> | **A\_** | NBSP | ¡ | ¢ | £ | ¤ | ¥ | ¦ | § | ¨ | © | ª | « | ¬ | SHY | ® | ¯ |
> | **B\_** | ° | ± | ² | ³ | ´ | µ | ¶ | · | ¸ | ¹ | º | » | ¼ | ½ | ¾ | ¿ |
> | **C\_** | À | Á | Â | Ã | Ä | Å | Æ | Ç | È | É | Ê | Ë | Ì | Í | Î | Ï |
> | **D\_** | Ð | Ñ | Ò | Ó | Ô | Õ | Ö | × | Ø | Ù | Ú | Û | Ü | Ý | Þ | ß |
> | **E\_** | à | á | â | ã | ä | å | æ | ç | è | é | ê | ë | ì | í | î | ï |
> | **F\_** | ð | ñ | ò | ó | ô | õ | ö | ÷ | ø | ù | ú | û | ü | ý | þ | ÿ |
>
> **La seconda metà della tabella non è ASCII.** Le righe da `8_` a `F_` (codici da 128 a 255) dipendono dalla codifica in uso. In tabella è riportata la codifica **ISO 8859-1** (*Latin-1*), che contiene le lettere accentate dell'italiano e coincide con i primi 256 caratteri di Unicode; i codici da `0x80` a `0x9F` sono caratteri di controllo. La console di Windows usa invece di default la codifica CP850, in cui gli stessi codici corrispondono ad altri simboli.
