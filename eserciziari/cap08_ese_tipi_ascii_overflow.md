# ESERCIZIARIO DI INFORMATICA — Tipi, codifica ASCII, conversioni e overflow

**Indirizzo:** ITIS Informatica e Telecomunicazioni · **Classe:** Terza (3ª) · **Capitolo:** 8 Tipi, codifica ASCII, conversioni e overflow

*Palestra di lavoro: controlla sempre il risultato eseguendo il codice e, se qualcosa non torna, cerca di capire **perché** prima di passare oltre.*

## Regole di lavoro

* Compila sempre con il comando raccomandato nel Capitolo 5 della dispensa:

  ```text
  gcc -Wall -Wextra -std=c11 -D__USE_MINGW_ANSI_STDIO nome.c -o nome.exe
  ```

  Il programma **non deve produrre alcun avviso**. Se usi Code::Blocks, imposta le stesse opzioni come indicato nella sezione 5.7.
* I programmi **non stampano messaggi di richiesta**: leggono i dati con `scanf` nell'ordine indicato e stampano **esattamente** il formato richiesto. Così puoi confrontare il tuo output con quello dell'esempio, e gli stessi programmi potranno essere controllati in automatico.
* Nelle tracce, `INPUT` è ciò che viene digitato e `OUTPUT` ciò che il programma deve stampare. Gli spazi contano: quando servono a incolonnare, sono parte del risultato.
* In questa parte i programmi usano solo **sequenza, variabili, input e output**: niente `if` né cicli. L'allineamento si ottiene con gli specificatori di formato, **non** con spazi scritti a mano.
* Nei quesiti **Completa** se c'è una *banca di parole* contiene qualche parola in più del necessario; ogni parola si usa al massimo una volta.
* Nei quesiti **Cosa stampa** scrivi l'output **prima** di eseguire, poi compila, esegui e confronta. Se differisce, scopri il motivo.
* Nei quesiti **Rispondi in una frase** scrivi una o due frasi corrette che contengano **tutte** le parole indicate: la frase è giusta se è vera, se usa tutte le parole e se un compagno la capisce.

---

# CAPITOLO 8 — Tipi, codifica ASCII, conversioni e overflow

## Sezione A — Problemi

### P8.01

**Quanto pesa un tipo?** Scrivi un programma che stampi, in una tabella allineata, la dimensione in byte di `char`, `short`, `int`, `long`, `long long`, `float`, `double` e `long double`, usando `sizeof` e lo specificatore `%zu`.

1. Confronta i valori ottenuti sul PC del laboratorio con quelli della tabella della sezione 8.1 della dispensa. Quale tipo ha dimensioni diverse su Windows e su Linux?
2. Aggiungi una colonna con il numero di bit, calcolato dal programma.
3. Quanti valori diversi può assumere un `short`? Scrivi il calcolo come potenza di 2.

### P8.02

**Carta d'identità di un carattere.** Leggi un carattere e stampa il suo codice in decimale, in esadecimale (con prefisso `0x`) e in ottale, poi il carattere che lo precede e quello che lo segue nella tabella ASCII. Le etichette sono incolonnate.

```text
INPUT
A
OUTPUT
Carattere   : A
Decimale    : 65
Esadecimale : 0x41
Ottale      : 101
Precedente  : @
Successivo  : B
```

Prova anche con `0`, con `a` e con `~`. Che cosa stampa la riga *Successivo* con `~`? Cerca il codice nel compendio ASCII.

### P8.03

**Da maiuscola a minuscola.** Leggi una lettera maiuscola e stampa la corrispondente minuscola, usando solo aritmetica sui caratteri (nessuna funzione di libreria oltre a `scanf` e `printf`).

```text
INPUT
G
OUTPUT
g
```

1. Scrivi la soluzione in due modi: con il numero 32 e con la differenza `'a' - 'A'`. Quale è più leggibile?
2. Che cosa succede se si inserisce una lettera già minuscola, o una cifra? Calcola il codice ottenuto e cercalo nel compendio.

### P8.04

**Le cifre di un numero.** Leggi un intero di tre cifre e stampa separatamente centinaia, decine e unità. Stampa poi il numero con le cifre in ordine inverso, una volta come intero e una volta come sequenza di tre caratteri ottenuti dai codici ASCII delle cifre.

```text
INPUT
472
OUTPUT
Centinaia: 4
Decine:    7
Unita':    2
Rovesciato: 274
Come caratteri: 274
```

Prova con `120`: perché le due ultime righe sono diverse?

### P8.05

**La media dei voti.** Leggi tre voti con decimali e calcolane la media. Stampala in tre modi: con due decimali; arrotondata all'intero più vicino, usando solo `printf`; troncata, assegnandola a una variabile `int`.

```text
INPUT
5 6 6.5
OUTPUT
Media con 2 decimali : 5.83
Media arrotondata    : 6
Media troncata       : 5
```

Prova anche con `6.5 7 7.5`. Spiega in un commento nel codice perché gli ultimi due risultati possono essere diversi.

### P8.06

**Le sei operazioni.** Leggi due interi A e B e stampa, in una tabella allineata, i risultati di: A + B, A − B, A × B, A / B come divisione intera, A / B come divisione reale con 3 decimali, A % B, A elevato a B, radice quadrata di A con 3 decimali.

```text
INPUT
17 5
OUTPUT
A + B                  22
A - B                  12
A * B                  85
A / B (int)             3
A / B (reale)       3.400
A % B                   2
A ^ B             1419857
radice di A         4.123
```

Per la potenza e la radice cerca nella documentazione di `math.h` le funzioni adatte: quali parametri ricevono, e di che tipo è il valore che restituiscono? Prova poi con `-7 2`: quali risultati ti sorprendono?

### P8.07

**Oltre il massimo.** L'header `<limits.h>` definisce i valori massimi dei tipi interi (`UCHAR_MAX`, `USHRT_MAX`, `UINT_MAX`, `SCHAR_MAX`). Scrivi un programma che, per ciascuno dei quattro tipi `unsigned char`, `unsigned short`, `unsigned int`, `signed char`, memorizzi il valore massimo in una variabile di quel tipo, le aggiunga 1 e stampi i due valori.

```text
OUTPUT
Tipo                 Massimo  Massimo + 1
unsigned char            255            0
unsigned short         65535            0
unsigned int      4294967295            0
signed char              127         -128
```

Quali di questi risultati sono garantiti dallo standard e quale dipende dal compilatore? Perché non è stata aggiunta una riga per `int`?

### P8.08

**Un byte, tre letture.** Leggi un intero tra 0 e 255, memorizzalo sia in un `unsigned char` sia in un `signed char`, e stampa il byte in esadecimale, i due valori numerici e il carattere corrispondente.

```text
INPUT
232
OUTPUT
Esadecimale:    E8
Senza segno:    232
Con segno:      -24
Come carattere: è
```

Prova anche con `65`, `127`, `128` e `255`. Per quali valori le due interpretazioni coincidono? Perché il carattere dell'ultima riga può comparire diverso sul tuo terminale? (L'esempio mostra la `è` di Latin-1.)

### P8.09

**Euro e centesimi.** Leggi tre prezzi in euro con due decimali e calcolane la somma in due modi: sommando i `double`, e convertendo prima ogni prezzo in centesimi interi. Stampa la somma in `double` con due decimali e con 20 decimali, e la somma in centesimi nel formato euro.

```text
INPUT
0.1 0.2 0.3
OUTPUT
Somma in double:    0.60 EUR
Valore in memoria:  0.60000000000000008882
Somma in centesimi: 0.60 EUR
```

1. Per convertire un prezzo in centesimi, perché non basta moltiplicare per 100 e assegnare a un `int`? Prova con il prezzo `0.29`.
2. Come si stampa una somma in centesimi nel formato euro usando `/` e `%`?
3. Perché i programmi professionali che gestiscono denaro preferiscono gli interi?

### P8.10

**Il codice di controllo.** Nelle trasmissioni di dati il mittente aggiunge al messaggio un **codice di controllo** (*checksum*): un numero calcolato dai byte del messaggio. Il destinatario rifà il calcolo e, se ottiene un numero diverso, sa che il messaggio si è rovinato. Leggi una parola di esattamente 4 caratteri e calcola il checksum come la somma dei 4 codici ASCII, ridotta a un byte (cioè modulo 256). Stampalo in decimale e in esadecimale su due cifre.

```text
INPUT
Ciao
OUTPUT
Messaggio: Ciao
Codici:    67 105 97 111
Checksum:  124 (0x7C)
```

1. Calcola a mano il checksum di `Ciap` e verificalo con il programma. Perché basta cambiare un solo carattere per accorgersene?
2. Trova due parole diverse di 4 lettere con lo stesso checksum. Che cosa significa per chi deve rilevare gli errori?
3. Memorizza il checksum in un `unsigned char` invece di usare `% 256`: ottieni lo stesso risultato? Perché?

## Sezione B — Quesiti di verifica

*Nei quesiti "Cosa stampa" usa il compendio ASCII alla fine del Capitolo 8 della dispensa solo per controllare: i codici di `'0'`, `'A'` e `'a'` vanno ricordati a memoria.*

### Q8.01 · Completa

*Banca di parole:* 32, 48, 57, 65, 90, 97, 128, 256.

Nella codifica ASCII il carattere `'0'` ha codice ____ (1), la lettera `'A'` ha codice ____ (2) e la lettera `'a'` ha codice ____ (3). Maiuscola e minuscola corrispondenti differiscono sempre di ____ (4). L'ASCII usa 7 bit e definisce quindi ____ (5) codici.

### Q8.02 · Completa

*Banca di parole:* `sizeof`, `%zu`, `%d`, minime, massime, `long`, `int`.

Lo standard del C fissa solo le dimensioni ____ (1) dei tipi. Per conoscere la dimensione reale si usa l'operatore ____ (2), il cui risultato si stampa con ____ (3). Il tipo ____ (4) occupa 4 byte su Windows e 8 byte su Linux.

### Q8.03 · Completa

*Banca di parole:* troncamento, arrotondamento, cast, promozione, overflow, `unsigned`, `signed`.

Assegnando 7.8 a una variabile `int` si ottiene 7: è un ____ (1). Scrivere `(double)a` è un ____ (2). Quando un risultato non è rappresentabile nel tipo previsto si ha un ____ (3); per i tipi ____ (4) il risultato "riparte da zero" in modo garantito dallo standard.

### Q8.04 · Cosa stampa

```c
char c = 'M';
printf("%c %d %x\n", c, c, c);
printf("%c %c\n", c + 3, c + 32);
printf("%d %c\n", '0' + 5, '0' + 5);
```

### Q8.05 · Cosa stampa

```c
printf("%d %d %d\n", 'D' - 'A', 'd' - 'D', '9' - '0');
printf("%c%c%c\n", 'A' + 2, 'a' + 8, '0' + 7);
```

### Q8.06 · Cosa stampa

```c
signed char a = 100;
unsigned char b = 250;
a = a + a;
b = b + 10;
printf("%d %d\n", a, b);
```

Spiega il risultato con la rappresentazione binaria su 8 bit.

### Q8.07 · Cosa stampa

```c
int a = 9, b = 4;
double x = a / b;
double y = (double)a / b;
int z = 2.99;
printf("%.2f %.2f %d %d\n", x, y, z, a % b);
```

### Q8.08 · Rispondi in una frase

Perché un `char` si può stampare sia con `%c` sia con `%d`?

**Parole da usare:** codice · numero · specificatore · carattere

### Q8.09 · Rispondi in una frase

Perché `0.1 + 0.2` non è esattamente uguale a `0.3` in un programma C?

**Parole da usare:** binario · approssimazione · virgola mobile · esatto

### Q8.10 · Rispondi in una frase

Che cosa succede a un `unsigned char` che vale 255 quando gli si aggiunge 1?

**Parole da usare:** overflow · 8 bit · zero · modulo
