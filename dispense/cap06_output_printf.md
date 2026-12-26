# CAPITOLO 6: Output con `printf`

## Introduzione e caso di studio

Sul tabellone delle partenze di una stazione ogni informazione ha il suo posto: l'orario sempre con due cifre per le ore e due per i minuti, il nome del treno in una colonna, la destinazione in un'altra, il ritardo con il segno, il binario allineato a destra. Un viaggiatore trova il suo treno con un'occhiata proprio perché tutto è **incolonnato**.

Proviamo a stampare gli stessi dati con le `printf` che conosciamo dal Capitolo 4, cioè solo con `%d` e `%s`:

```text
8:12 R 2263 Bologna Centrale 5 3
8:20 FR 9511 Milano Centrale 0 1
9:3 R 2269 Brescia 0 2
```

I dati sono giusti, ma il risultato è quasi illeggibile: `9:3` invece di `09:03`, le colonne sfalsate, e non si capisce se `5` sia un ritardo o un binario. Con le stesse informazioni, usando bene la stringa di formato, si ottiene:

```text
PARTENZE - Stazione di Parma                    08:05
Ora    Treno     Destinazione           Ritardo  Bin.
08:12  R 2263    Bologna Centrale        +5 min     3
08:20  FR 9511   Milano Centrale         +0 min     1
08:47  RV 2117   La Spezia Centrale     +15 min     5
09:03  R 2269    Brescia                 +0 min     2
```

In questo capitolo impariamo tutti gli strumenti che servono: gli specificatori di conversione, la larghezza dei campi, la precisione, i flag e le sequenze di escape.

## Definizioni chiave

* **Standard output (`stdout`):** il canale su cui un programma scrive il proprio output; di norma è lo schermo.
* **Stringa di formato:** il primo argomento di `printf`, che contiene il testo da stampare e gli specificatori.
* **Specificatore di conversione:** sequenza che inizia con `%` e indica dove e come inserire un valore (es. `%d`, `%8.2f`).
* **Larghezza:** numero **minimo** di caratteri che un valore deve occupare.
* **Precisione:** per i reali, il numero di cifre dopo la virgola; per le stringhe, il numero massimo di caratteri.
* **Flag:** simbolo che modifica allineamento, segno o riempimento del campo (es. `-`, `+`, `0`).
* **Sequenza di escape:** coppia di caratteri, che inizia con `\`, usata per rappresentare un carattere speciale (es. `\n`).
* **Comportamento indefinito:** situazione in cui lo standard del C non stabilisce che cosa debba succedere; il programma può fare qualunque cosa.

## 6.1 La funzione `printf` e le sue sorelle

La funzione `printf`, dichiarata in `<stdio.h>`, scrive sullo standard output un testo formattato:

```c
printf(stringa_di_formato, valore1, valore2, ...);
```

La **stringa di formato** contiene:

* **caratteri normali**, stampati così come sono;
* **sequenze di escape** (sezione 6.4), che rappresentano caratteri speciali come l'a capo `\n`;
* **specificatori di conversione**, che iniziano con `%` e vengono sostituiti, **nell'ordine**, dai valori che seguono la stringa.

Ogni specificatore deve corrispondere, per **numero** e per **tipo**, a un valore. Se non corrisponde, il comportamento è **indefinito**: il compilatore lo segnala con un avviso (se si compila con `-Wall`), ma il programma viene prodotto comunque e stampa valori privi di senso (sezione 6.6).

`printf` **restituisce** il numero di caratteri stampati, oppure un valore negativo in caso di errore. Di solito il valore restituito si ignora, ma si può memorizzare: `int n = printf("Binario 3\n");` assegna a `n` il valore 10 (nove caratteri visibili più l'a capo).

### `puts` e `putchar`

Per due casi frequenti `stdio.h` offre funzioni più semplici:

* **`puts("testo")`** stampa una stringa e **aggiunge da sola un a capo**. Non interpreta gli specificatori: `puts("Sconto del 20%")` stampa il simbolo `%` così com'è. `puts("Ciao")` equivale quindi a `printf("Ciao\n")`.
* **`putchar(c)`** stampa un solo carattere e restituisce il carattere stampato. `putc(c, stdout)` fa la stessa cosa indicando esplicitamente il canale di uscita.

Si potrebbe pensare che `puts` sia una scorciatoia per `printf("%s\n", ...)`, ma non è così: `puts` non deve analizzare nessuna stringa di formato, quindi è più semplice e veloce, e non corre il rischio di interpretare per sbaglio un `%` contenuto nel testo.

> **Approfondimento: i canali di uscita.** Un programma C ha due canali di uscita standard: `stdout` per i risultati e `stderr` per i messaggi di errore. Entrambi finiscono sullo schermo, ma si possono separare. La funzione `fprintf` permette di scegliere il canale: `fprintf(stderr, "Errore: sensore non raggiungibile\n");` scrive sul canale degli errori. Se l'output del programma viene rediretto in un file con `>` (Capitolo 5), i risultati finiscono nel file mentre gli errori restano visibili sullo schermo. `printf(...)` non è altro che `fprintf(stdout, ...)`. Lo stesso meccanismo, con un file al posto di `stdout`, permetterà di scrivere su disco (Capitolo 20).

## 6.2 Gli specificatori di conversione

Il carattere finale dello specificatore dice a `printf` **di che tipo è** il valore e **come rappresentarlo**.

| Conversione | Tipo del valore | Rappresentazione |
|---|---|---|
| `%d`, `%i` | `int` | Intero decimale con segno |
| `%u` | `unsigned int` | Intero decimale senza segno |
| `%o` | `unsigned int` | Intero in base 8 (ottale) |
| `%x`, `%X` | `unsigned int` | Intero in base 16; cifre `a`–`f` minuscole con `%x`, maiuscole con `%X` |
| `%c` | `char` | Singolo carattere |
| `%s` | stringa | Sequenza di caratteri |
| `%f` | `double` (anche `float`) | Notazione decimale, di default con 6 cifre dopo il punto |
| `%e`, `%E` | `double` (anche `float`) | Notazione esponenziale (scientifica) |
| `%g`, `%G` | `double` (anche `float`) | La più compatta tra `%f` e `%e`, senza zeri finali inutili |
| `%%` | — | Il carattere `%` |

Per i tipi più grandi o più piccoli di `int` (`long`, `long long`, `short`, …) si aggiunge una lettera di **lunghezza** prima della conversione, per esempio `%ld` o `%lld`: la tabella completa, tipo per tipo, è nel Capitolo 8.

In `printf` un `float` viene convertito automaticamente in `double` prima della stampa: per questo `%f` va bene per entrambi. Si può scrivere anche `%lf`, che in `printf` ha lo stesso significato. In `scanf`, invece, la differenza conta (Capitolo 7).

Lo stesso valore può essere mostrato in modi diversi:

```c
printf("Characters: %c %c\n", 'a', 65);                                  /* Characters: a A */
printf("Some different radices: %d %x %o %#x\n", 100, 100, 100, 100);    /* 100 64 144 0x64 */
printf("floats: %4.2f %+.0e %E\n", 3.1416, 3.1416, 3.1416);              /* 3.14 +3e+00 3.141600E+00 */
```

Nella prima riga il numero `65` stampato con `%c` diventa la lettera `A`: un carattere, per il computer, è un numero (Capitolo 8).

## 6.3 Larghezza, precisione e flag

Uno specificatore completo ha la forma:

```text
%[flag][larghezza][.precisione][lunghezza]conversione
```

Solo il `%` e la conversione sono obbligatori; le altre parti sono facoltative ma, se presenti, devono comparire in quest'ordine.

| Parte | Significato |
|---|---|
| **flag** | Modifica allineamento, segno o riempimento (tabella seguente) |
| **larghezza** | Numero minimo di caratteri da occupare; se il valore è più corto, il campo viene completato con spazi |
| **.precisione** | Per i reali: cifre dopo il punto (il valore viene **arrotondato**). Per le stringhe: numero massimo di caratteri. Per gli interi: numero minimo di cifre |
| **lunghezza** | Indica la dimensione del tipo: `hh`, `h`, `l`, `ll`, `L` (Capitolo 8) |
| **conversione** | Tipo del valore e sua rappresentazione: `d`, `u`, `x`, `o`, `c`, `s`, `f`, … |

| Flag | Effetto |
|---|---|
| `-` | Allinea a sinistra nel campo (di default l'allineamento è a destra) |
| `+` | Stampa sempre il segno, anche per i numeri positivi |
| *spazio* | Stampa uno spazio al posto del segno per i numeri positivi |
| `0` | Completa il campo con zeri a sinistra invece che con spazi |
| `#` | Forma alternativa: prefisso `0x` per `%x`, `0` per `%o` |

La larghezza (e anche la precisione) può essere indicata con `*`: in questo caso viene letta dall'argomento che precede il valore. `printf("%*d", 6, n)` equivale a `printf("%6d", n)`, ma la larghezza può essere una variabile.

### Esempi

Le parentesi quadre nel formato servono solo a rendere visibile l'ampiezza del campo.

```c
int n = 42;
double x = 3.14159;

printf("[%d]\n", n);          /* [42]           */
printf("[%5d]\n", n);         /* [   42]        */
printf("[%-5d]\n", n);        /* [42   ]        */
printf("[%05d]\n", n);        /* [00042]        */
printf("[%+d]\n", n);         /* [+42]          */
printf("[%.4d]\n", n);        /* [0042]         */
printf("[%*d]\n", 6, n);      /* [    42]       */
printf("[%x] [%X] [%#x]\n", 255, 255, 255);  /* [ff] [FF] [0xff] */
printf("[%o]\n", 8);          /* [10]           */

printf("[%f]\n", x);          /* [3.141590]     */
printf("[%.2f]\n", x);        /* [3.14]         */
printf("[%8.3f]\n", x);       /* [   3.142]     */
printf("[%-8.2f]\n", x);      /* [3.14    ]     */
printf("[%e]\n", x);          /* [3.141590e+00] */
printf("[%g]\n", x);          /* [3.14159]      */

printf("[%c]\n", 'A');        /* [A]            */
printf("[%s]\n", "ciao");     /* [ciao]         */
printf("[%6s]\n", "ciao");    /* [  ciao]       */
printf("[%.3s]\n", "ciao");   /* [cia]          */
printf("Sconto del 20%%\n");  /* Sconto del 20% */
```

> **Arrotondamento.** La precisione non tronca il numero, lo **arrotonda**: `%.2f` applicato a `3.14159` stampa `3.14`, mentre `%.3f` stampa `3.142`. Il valore memorizzato nella variabile non cambia: cambia solo come viene mostrato.

> **La larghezza è un minimo.** Se il valore richiede più caratteri, viene stampato per intero e l'incolonnamento salta: `printf("[%3d]", 12345)` stampa `[12345]`. Quando si progetta una tabella, la larghezza di ogni colonna va scelta in base al valore **più lungo** che può comparire.

## 6.4 Le sequenze di escape

Le sequenze di escape rappresentano caratteri speciali all'interno delle costanti stringa (`"..."`) e delle costanti carattere (`'...'`). Sono formate da una barra rovesciata `\` seguita da un carattere, ma rappresentano **un solo carattere**: `'\n'` è un unico `char`.

| Sequenza | Significato | Codice ASCII |
|---|---|---|
| `\'` | Apice singolo | `0x27` |
| `\"` | Virgolette doppie | `0x22` |
| `\?` | Punto interrogativo | `0x3F` |
| `\\` | Barra rovesciata (*backslash*) | `0x5C` |
| `\a` | Segnale acustico (*bell*) | `0x07` |
| `\b` | Ritorno di un carattere (*backspace*) | `0x08` |
| `\n` | A capo (*line feed*, *new line*) | `0x0A` |
| `\r` | Ritorno all'inizio della riga (*carriage return*) | `0x0D` |
| `\t` | Tabulazione orizzontale | `0x09` |
| `\v` | Tabulazione verticale | `0x0B` |
| `\0` | Carattere nullo (terminatore di stringa) | `0x00` |

* **Quando servono `\'` e `\"`.** L'apice singolo va scritto `'\''` in una costante carattere, ma in una stringa può comparire direttamente (`"l'anno"`). Le virgolette, al contrario, vanno scritte `\"` dentro una stringa (`"Premi \"Invio\""`), ma non in una costante carattere (`'"'`). `\?` esiste solo per ragioni storiche e non è quasi mai necessario.
* **La barra rovesciata nei percorsi.** Un percorso di Windows dentro una stringa richiede la barra doppia: `printf("C:\\Corso\\cap06")` stampa `C:\Corso\cap06`. Con una sola barra, `\c` non è una sequenza valida e il compilatore lo segnala.
* **Il percento non è una sequenza di escape.** Per stampare `%` con `printf` si scrive `%%`: è `printf` a interpretare il `%`, non il compilatore. Scrivere `\%` è un errore.
* **`\n` su Windows.** Nei file di testo Windows l'a capo è formato da due caratteri (`\r\n`), ma nei programmi C si scrive sempre e solo `\n`: la conversione avviene automaticamente.
* **Effetto sul terminale.** `\a`, `\b` e `\v` dipendono dal terminale: il segnale acustico potrebbe non suonare e la tabulazione verticale non è gestita da molti terminali. `\r` riporta il cursore all'inizio della riga, quindi il testo successivo **sovrascrive** quello già stampato: `printf("12345\rAB")` mostra `AB345`.
* **`\0`** è il carattere con codice 0, usato in C per indicare la fine di una stringa (Capitolo 15). Per questo `printf("Ciao\0Mondo")` stampa solo `Ciao`.

## 6.5 Incolonnare i dati: il tabellone

Ecco il programma che produce il tabellone dell'introduzione:

```c
/* tabellone.c
 * Tabellone delle partenze di una stazione
 */
#include <stdio.h>

int main(void)
{
    printf("%-48s%02d:%02d\n", "PARTENZE - Stazione di Parma", 8, 5);
    printf("%-5s  %-8s  %-20s  %8s  %4s\n", "Ora", "Treno", "Destinazione", "Ritardo", "Bin.");
    printf("%02d:%02d  %-8s  %-20s  %+4d min  %4d\n", 8, 12, "R 2263", "Bologna Centrale", 5, 3);
    printf("%02d:%02d  %-8s  %-20s  %+4d min  %4d\n", 8, 20, "FR 9511", "Milano Centrale", 0, 1);
    printf("%02d:%02d  %-8s  %-20s  %+4d min  %4d\n", 8, 47, "RV 2117", "La Spezia Centrale", 15, 5);
    printf("%02d:%02d  %-8s  %-20s  %+4d min  %4d\n", 9, 3, "R 2269", "Brescia", 0, 2);
    return 0;
}
```

Ogni scelta ha una ragione:

* `%02d:%02d` scrive ore e minuti sempre su due cifre, con lo zero iniziale: `9` e `3` diventano `09:03`.
* `%-8s` e `%-20s` allineano a **sinistra** i testi, come si legge; la larghezza 20 è quella della destinazione più lunga (`La Spezia Centrale`, 18 caratteri) con un po' di margine.
* `%+4d` mostra il ritardo con il segno, allineato a **destra** come tutti i numeri, così le unità stanno una sotto l'altra.
* L'intestazione usa le **stesse larghezze** dei dati: `%8s` per `Ritardo` corrisponde agli 8 caratteri di `%+4d min`. Se le larghezze dell'intestazione e dei dati non coincidono, le colonne non si allineano.
* Lo spazio tra le colonne è scritto nella stringa di formato una volta per tutte: tutte le righe usano lo stesso formato, quindi tutte hanno la stessa struttura.

> **Perché non usare `\t`?** La tabulazione porta il cursore alla successiva colonna di tabulazione, di solito ogni 8 caratteri. Se un valore supera quella soglia, la tabulazione salta alla colonna dopo e la riga si sfalsa. Inoltre la distanza tra le colonne dipende dal terminale. La larghezza dei campi, invece, dà un risultato sempre identico.

## 6.6 Output non corretti

Un programma può calcolare tutto bene e comunque **comunicare male** il risultato. Ecco gli errori più frequenti.

**1. Specificatore e tipo non corrispondenti.**

```c
double prezzo = 2.675;
int pezzi = 3;
printf("Prezzo: %d\n", prezzo);              /* stampa un numero casuale */
printf("Pezzi: %f\n", pezzi);                /* stampa un valore senza senso */
printf("Totale: %.2f %s\n", prezzo * pezzi); /* manca il valore per %s */
```

`printf` non converte i valori: legge i byte ricevuti come se fossero del tipo indicato dallo specificatore. Il risultato è un **comportamento indefinito**, e l'output può cambiare da un'esecuzione all'altra. Con `-Wall` il compilatore avvisa su ognuna delle tre righe:

```text
warning: format '%d' expects argument of type 'int', but argument 2 has type 'double' [-Wformat=]
warning: format '%f' expects argument of type 'double', but argument 2 has type 'int' [-Wformat=]
warning: format '%s' expects a matching 'char *' argument [-Wformat=]
```

**2. Il simbolo `%` nel posto sbagliato.** Nella stringa di formato `%` introduce uno specificatore: `printf("IVA 10% inclusa\n")` viene letto come lo specificatore `% i` (flag spazio e conversione `i`), che stampa un numero casuale al posto di `% i`. Si deve scrivere `%%`. Al contrario, `%%` raddoppiato **in un argomento** non viene interpretato: `printf("%s\n", "IVA 22%%")` stampa `IVA 22%%`, con due simboli.

**3. Arrotondamenti inattesi.** `printf("%.2f", 2.675)` stampa `2.67` e non `2.68`. Il numero `2.675` non è rappresentabile esattamente in binario: in memoria c'è un valore leggermente inferiore, e l'arrotondamento è corretto per quel valore. Lo vedremo nel Capitolo 8.

**4. Formato e unità di misura** (Capitolo 2). `76.325` non è un importo leggibile: `76.33 EUR` sì. Un numero senza unità di misura, o con un numero di decimali non adatto, è un output scorretto anche se il calcolo è giusto.

**5. Colonne sfalsate.** Succede quando una larghezza è più piccola del valore più lungo, quando intestazione e dati usano larghezze diverse, quando si usa `\t`, o quando compaiono lettere accentate, che in alcune codifiche occupano più di un byte (Capitolo 8). Per ora la regola pratica è: nei testi stampati si scrive `Eta'` invece di `Età`.

> **Nota per Windows: perché `-D__USE_MINGW_ANSI_STDIO`.** Il `gcc` di MinGW, senza indicazioni, usa la `printf` della libreria di Microsoft (`msvcrt.dll`), che non rispetta pienamente lo standard C. Alcuni specificatori non funzionano o producono output errato: `%lld` e `%llu` per i `long long`, il modificatore `hh` (`%hhd`, `%hhu`), e `%Lf` per il `long double`, che MinGW memorizza in 10 byte e la libreria Microsoft in 8, con risultati privi di senso. L'opzione `-D__USE_MINGW_ANSI_STDIO` del comando raccomandato (Capitolo 5), o in alternativa la riga `#define __USE_MINGW_ANSI_STDIO 1` scritta prima di ogni `#include`, fa usare la versione conforme allo standard e tutti gli specificatori di questo capitolo funzionano. In codice scritto per Windows si incontrano a volte gli specificatori `%I64d` e `%I64u`: **non sono standard**, funzionano solo con la libreria Microsoft e rendono il programma non portabile.

### Esercizio 6.1 — La bolletta della luce

Un fornitore di energia stampa il riepilogo della bolletta mensile con questo programma:

```c
#include <stdio.h>

int main(void)
{
    int kwh = 270;
    double tariffa = 0.2475;      /* EUR per kWh */
    double quota_fissa = 9.5;     /* EUR al mese */
    double totale = kwh * tariffa + quota_fissa;

    printf("BOLLETTA LUCE\n");
    printf("Consumo: %f\n", kwh);
    printf("Tariffa: %d EUR/kWh\n", tariffa);
    printf("Quota fissa %.2f\n", quota_fissa);
    printf("Totale: %.1f\n", totale);
    printf("IVA 10% inclusa\n");
    return 0;
}
```

1. Compilalo con il comando raccomandato e leggi gli avvisi. A quali righe si riferiscono? Che cosa stampa il programma su quelle righe, e perché?
2. Individua anche i difetti che il compilatore **non** segnala: unità di misura mancanti, numero di decimali non adatto, etichette scritte in modo incoerente.
3. Riscrivi il programma in modo che stampi un riepilogo incolonnato: etichette allineate a sinistra in un campo di 14 caratteri, valori allineati a destra in un campo di 10, ciascuno seguito dalla sua unità di misura (`kWh`, `EUR/kWh`, `EUR`). La tariffa va mostrata con 4 decimali, gli importi con 2.
4. Il fornitore cambia la tariffa in `0.31`. Che cosa devi modificare nel tuo programma? E se il consumo diventasse `12500` kWh, le colonne resterebbero allineate?

### Esercizio 6.2 — Una riga di log

Un server registra gli eventi in un file di log, una riga per evento. Date le variabili

```c
int g = 11, m = 11, a = 2026, h = 8, mi = 5, s = 3, perc = 87;
```

scrivi **una sola** istruzione `printf` che stampi esattamente:

```text
[11/11/2026 08:05:03] WARN  disco "C:\server\dati" pieno all'87%
```

1. Quali caratteri della riga richiedono una sequenza di escape? Quale richiede un trattamento particolare anche se non è una sequenza di escape?
2. Verifica l'istruzione con i valori `g = 1`, `m = 2`, `h = 9`, `mi = 0`, `s = 7`: la data e l'ora mantengono il formato a due cifre?
3. Se il server scrivesse questa riga sul canale `stderr` invece che su `stdout`, che cosa cambierebbe redirigendo l'output del programma in un file con `>`?

## Domande di comprensione

1. Da quali tre tipi di elementi può essere composta la stringa di formato di `printf`? Che cosa succede se il numero degli specificatori non corrisponde al numero dei valori?
2. Che differenza c'è tra `puts("Ciao")` e `printf("Ciao")`? Perché `puts` stampa correttamente un testo che contiene il simbolo `%`?
3. Spiega il significato di ciascuna parte dello specificatore `%-8.2f` e scrivi che cosa stampa `printf("[%-8.2f]", 3.14159)`.
4. Perché si dice che la larghezza di un campo è un "minimo"? Come si sceglie la larghezza delle colonne di una tabella?
5. Che cosa stampano `%x`, `%#x` e `%o` applicati al numero 255? Perché `%c` applicato al numero 65 stampa una lettera?
6. Che cosa succede se si stampa un `double` con `%d`? Perché il compilatore lo segnala solo come avviso e non come errore?
7. Quali sono le sequenze di escape per l'a capo, la tabulazione, le virgolette e la barra rovesciata? Come si stampa il simbolo `%`, e perché non è una sequenza di escape?
8. Perché per incolonnare una tabella è meglio usare la larghezza dei campi invece della tabulazione `\t`?

## Riferimenti

* `printf`: [cplusplus.com/reference/cstdio/printf](https://cplusplus.com/reference/cstdio/printf/)
* `puts`: [cplusplus.com/reference/cstdio/puts](https://cplusplus.com/reference/cstdio/puts/)
* `putchar` e `putc`: [cplusplus.com/reference/cstdio/putchar](https://cplusplus.com/reference/cstdio/putchar/), [cplusplus.com/reference/cstdio/putc](https://cplusplus.com/reference/cstdio/putc/)
* `fprintf`: [cplusplus.com/reference/cstdio/fprintf](https://cplusplus.com/reference/cstdio/fprintf/)

