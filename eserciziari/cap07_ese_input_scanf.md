# ESERCIZIARIO DI INFORMATICA — Input da tastiera con `scanf`

**Indirizzo:** ITIS Informatica e Telecomunicazioni · **Classe:** Terza (3ª) · **Capitolo:** 7 Input da tastiera con `scanf`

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

# CAPITOLO 7 — Input da tastiera con `scanf`

## Sezione A — Problemi

### P7.01

**Anno di nascita.** Leggi il nome di una persona (una sola parola), la sua età e l'anno corrente, e stampa l'anno di nascita, supponendo che abbia già compiuto gli anni.

**Input:** nome, età e anno corrente, separati da spazi.

**Output:** una riga nel formato dell'esempio.

```text
INPUT
Ugo 16 2026
OUTPUT
Ugo e' nato nel 2010
```

Che cosa succede se la persona non ha ancora compiuto gli anni? Quale dato in più servirebbe per dare sempre la risposta giusta?

### P7.02

**Da secondi a orario.** Leggi un numero intero di secondi e stampalo nel formato `hh:mm:ss`, con ore, minuti e secondi sempre su due cifre. Stampa poi lo stesso valore in minuti, con una cifra decimale.

```text
INPUT
3725
OUTPUT
3725 secondi = 01:02:05
3725 secondi = 62.1 minuti
```

Verifica anche con `59` e con `86399`. Che cosa stampa il programma con `90000`?

### P7.03

**Formati di data.** Leggi con una **sola** `scanf` una data scritta nella forma `gg/mm/aaaa` e ristampala in tre formati diversi. Giorno e mese devono avere sempre due cifre; nel secondo formato l'anno è su due cifre.

```text
INPUT
5/3/2026
OUTPUT
2026-03-05
05.03.26
05/03/2026
```

Che cosa stampa il programma se l'utente scrive `5-3-2026`? Perché?

### P7.04

**Tabella delle temperature.** Leggi una temperatura in gradi Celsius e stampa una tabella con la conversione in Fahrenheit ($F = C \cdot 9/5 + 32$) e in Kelvin ($K = C + 273.15$). I valori sono allineati a destra, con due decimali e con il segno sempre visibile.

```text
INPUT
-5
OUTPUT
+---------------+----------+
| Celsius       |    -5.00 |
| Fahrenheit    |   +23.00 |
| Kelvin        |  +268.15 |
+---------------+----------+
```

Prova anche con `37.5` e con `-273.15`. Che cosa succede se scrivi `37,5`?

### P7.05

**Biglietto da visita.** Leggi nome, cognome, classe ed età e stampa un biglietto da visita in una cornice di larghezza fissa, con le etichette a sinistra e i dati in colonna. Il bordo destro deve restare allineato qualunque sia la lunghezza dei dati, purché entro un limite che stabilisci tu (e che devi garantire anche nella `scanf`).

```text
INPUT
Mario Rossi 3A 16
OUTPUT
+--------------------------------+
| BIGLIETTO DA VISITA            |
+--------------------------------+
| Nome:    Mario                 |
| Cognome: Rossi                 |
| Classe:  3A                    |
| Eta':    16 anni               |
+--------------------------------+
```

### P7.06

**Orario compatto.** Le app dei treni a volte mostrano partenza e arrivo in forma compatta, senza separatori tra ore e minuti. Leggi una stringa nel formato `hhmm-hhmm` e stampa partenza, arrivo e durata del viaggio in minuti.

```text
INPUT
0812-0947
OUTPUT
Partenza: 08:12
Arrivo:   09:47
Durata:   95 min
```

Suggerimento: nella `scanf` la larghezza permette di leggere un numero di due sole cifre anche se è attaccato a un altro. Che cosa succede con un viaggio che parte alle 23:30 e arriva alle 00:45?

### P7.07

**Lo scontrino.** Leggi il nome di un prodotto (una sola parola, al massimo 8 caratteri), il prezzo unitario e la quantità. Stampa uno scontrino con imponibile, IVA al 22% e totale: descrizioni allineate a sinistra, importi allineati a destra con 2 decimali, seguiti da `EUR`. L'aliquota deve essere una macro.

```text
INPUT
Quaderno 2.50 4
OUTPUT
+---------------------------+
| SCONTRINO                 |
+---------------------------+
| Prodotto         Quaderno |
| Quantita'   4 x  2.50 EUR |
+---------------------------+
| Imponibile      10.00 EUR |
| IVA 22%          2.20 EUR |
| TOTALE          12.20 EUR |
+---------------------------+
```

Quali sono la quantità e il prezzo massimi che la cornice può contenere senza sfalsarsi?

### P7.08

**Che cosa legge `getchar`.** Consulta la documentazione di `getchar`. Esegui il frammento seguente digitando `a` e Invio, poi `b` e Invio.

```c
int c1 = getchar();
int c2 = getchar();
int c3 = getchar();
printf("%d %d %d\n", c1, c2, c3);
```

1. Perché il programma non termina dopo il primo Invio? Che carattere contiene `c2`?
2. Perché la documentazione dichiara che `getchar` restituisce un `int` e non un `char`?
3. Quale valore restituisce quando l'input termina? Prova a ottenerlo digitando Ctrl+Z e Invio come primo input.

### P7.09

**L'a capo residuo.** Leggi un intero con `scanf("%d", &n)` e subito dopo un carattere con `getchar()`, stampando il codice del carattere letto.

1. Che cosa si ottiene digitando `42` e Invio? E `42x` e Invio? E `42 ` (con uno spazio finale) e Invio?
2. Collega ogni risultato alla tabella della sezione 7.2 della dispensa.
3. Sostituisci `getchar()` con `scanf(" %c", &c)`: che cosa cambia nei tre casi?

### P7.10

**Il valore restituito.** Consulta la sezione *Return Value* della documentazione di `scanf`. Stampa il valore restituito da `scanf("%d%d", &a, &b)` e i valori di `a` e `b` (inizializzate a 0) con questi input:

* `5 7`
* `5 x`
* `x 5`
* `5` seguito da Invio e poi `7`
* solo Ctrl+Z e Invio

Riassumi i risultati in una tabella con le colonne *input*, *valore restituito*, *a*, *b* e *spiegazione*.

### P7.11

**Il nome troppo lungo.** Prova lo scontrino di P7.07 con l'input `Evidenziatore 1.20 10`.

1. Che cosa stampa? Disegna il contenuto del buffer dopo la lettura del nome.
2. Perché quantità e prezzo risultano sbagliati, anche se l'utente li ha scritti correttamente?
3. Modifica la lettura del nome con `%8s%*[^\n]` (dispensa, sezione 7.5) e riprova. Ora che cosa succede a prezzo e quantità? Proponi un formato di input diverso che risolva il problema.

## Sezione B — Quesiti di verifica

*Nei quesiti "Cosa stampa" l'input è indicato sotto il codice. Le variabili non lette conservano il valore iniziale.*

### Q7.01 · Completa

*Banca di parole:* indirizzo, valore, `&`, `*`, buffer, Invio, schermo.

In `scanf` davanti alle variabili si scrive l'operatore ____ (1), che ne fornisce l'____ (2) in memoria. I caratteri digitati vengono raccolti nel ____ (3) e consegnati al programma quando si preme ____ (4).

### Q7.02 · Completa

*Banca di parole:* `%d`, `%f`, `%lf`, `%c`, `" %c"`, `%s`, `%19s`.

Per leggere un `double` si usa ____ (1), per un `float` ____ (2). Per leggere un carattere saltando l'a capo rimasto nel buffer si usa ____ (3). Per leggere una parola in un vettore `char nome[20]` senza rischiare di superarne la dimensione si usa ____ (4).

### Q7.03 · Completa

*Banca di parole:* numero, variabili, `EOF`, zero, negativo, invariata, casuale.

`scanf` restituisce il ____ (1) di ____ (2) a cui è riuscita ad assegnare un valore. Se il primo dato non è valido restituisce ____ (3), e la variabile resta ____ (4). Se l'input termina prima di leggere qualunque dato restituisce ____ (5).

### Q7.04 · Cosa stampa

```c
int a = 0, r;
double b = 0;
char c = '?';
r = scanf("%d %lf %c", &a, &b, &c);
printf("%d %d %.1f %c\n", r, a, b, c);
```

**Input:** `12 7.5 kg`

### Q7.05 · Cosa stampa

```c
double prezzo = 0;
int qta = 0, r;
r = scanf("%lf %d", &prezzo, &qta);
printf("%d %.2f %d\n", r, prezzo, qta);
```

**Input:** `3,50 2`

### Q7.06 · Cosa stampa

```c
int g = 1, m = 1, r;
r = scanf("%d-%d", &g, &m);
printf("%d %02d/%02d\n", r, g, m);
```

**Input:** `25/12`

### Q7.07 · Cosa stampa

```c
int n;
char c;
scanf("%d", &n);
scanf("%c", &c);
printf("%d %d\n", n, c);
scanf(" %c", &c);
printf("%c %d\n", c, c);
```

**Input:** `7`, Invio, `x`, Invio.

### Q7.08 · Rispondi in una frase

Perché in `scanf` le variabili numeriche vogliono `&` e in `printf` no?

**Parole da usare:** valore · indirizzo · modificare · memoria

### Q7.09 · Rispondi in una frase

Perché dopo `scanf("%d", &n)` una lettura con `%c` non aspetta l'utente?

**Parole da usare:** buffer · a capo · Invio · spazio

### Q7.10 · Rispondi in una frase

Perché bisogna controllare il valore restituito da `scanf`?

**Parole da usare:** valore restituito · lettura · variabile · buffer

