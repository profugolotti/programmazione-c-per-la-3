# CAPITOLO 9: Operatori ed espressioni

## Introduzione e caso di studio

Un gruppo di studenti sta scrivendo un piccolo videogioco arcade. A fine partita il gioco mostra due statistiche: il punteggio medio delle ultime tre partite e la precisione di tiro (colpi a segno su colpi sparati). Con i punteggi 1200, 850 e 1010 e con 37 colpi a segno su 50, il gioco stampa:

```text
Media errata:      2386.00
Media corretta:    1020.00
Precisione errata: 0%
Precisione:        74%
```

Le righe "errate" sono quelle scritte per prime dagli studenti. Il programma compila senza avvisi e i dati sono giusti: a essere sbagliato è il modo in cui sono scritte le **espressioni**.

```c
#include <stdio.h>

int main(void) {
    int p1 = 1200, p2 = 850, p3 = 1010;   // punteggi di tre partite
    int colpiti = 37, sparati = 50;

    double mediaErrata = p1 + p2 + p3 / 3;
    double media = (p1 + p2 + p3) / 3.0;
    int precisioneErrata = colpiti / sparati * 100;
    int precisione = colpiti * 100 / sparati;

    printf("Media errata:      %.2f\n", mediaErrata);
    printf("Media corretta:    %.2f\n", media);
    printf("Precisione errata: %d%%\n", precisioneErrata);
    printf("Precisione:        %d%%\n", precisione);
    return 0;
}
```

Nella prima media la divisione viene eseguita prima delle somme, e riguarda solo `p3`. Nella prima precisione `colpiti / sparati` è una divisione tra interi: 37 / 50 fa 0, e 0 per 100 resta 0. Per scrivere espressioni corrette bisogna sapere **quali operatori esistono**, **in che ordine vengono applicati** e **di che tipo è il risultato**: è l'argomento di questo capitolo.

## Definizioni chiave

* **Operatore:** simbolo che indica un'operazione (`+`, `%`, `==`, `&&`, `=`, …).
* **Operando:** valore su cui lavora un operatore; può essere una costante, una variabile o un'altra espressione.
* **Espressione:** combinazione di operandi e operatori che, una volta valutata, produce **un valore** di un certo tipo.
* **Precedenza:** regola che stabilisce quale operatore viene applicato per primo quando in un'espressione ce n'è più di uno.
* **Associatività:** regola che stabilisce l'ordine tra operatori con la stessa precedenza (da sinistra a destra oppure da destra a sinistra).
* **Effetto collaterale:** modifica di una variabile prodotta dalla valutazione di un'espressione (per esempio `i++` o `x = 5`).
* **Valutazione in cortocircuito:** con `&&` e `||` il secondo operando viene valutato solo se serve per conoscere il risultato.
* **Operatore bit a bit:** operatore che lavora sui singoli bit della rappresentazione binaria di un intero (`&`, `|`, `^`, `~`, `<<`, `>>`).
* **Maschera:** numero i cui bit a 1 selezionano i bit che interessano di un altro numero; con `&` si leggono, con `|` si accendono, con `&` e `~` si spengono, con `^` si invertono.

## 9.1 Gli operatori del C: una mappa

| Famiglia | Operatori | Dove se ne parla |
|---|---|---|
| Aritmetici | `+` `-` `*` `/` `%` `++` `--` | sezioni 9.2 e 9.4 |
| Relazionali | `==` `!=` `>` `<` `>=` `<=` | sezione 9.5 |
| Logici | `!` `&&` `\|\|` | sezione 9.5 |
| Di assegnamento | `=` `+=` `-=` `*=` `/=` `%=` | sezione 9.4 |
| Orientati ai bit | `~` `&` `\|` `^` `<<` `>>` | sezione 9.6 |
| Vari | `sizeof` · `(tipo)` · `&` (indirizzo) · `? :` (condizionale) | Capitoli 8, 7 e 10 |

Gli operatori orientati ai bit lavorano sulla rappresentazione binaria dei numeri. Li studiamo nella sezione 9.6, dopo gli operatori logici, con cui non vanno confusi: `&` non è `&&` e `|` non è `||`.

## 9.2 Operatori aritmetici, divisione intera e resto

Somma, sottrazione e prodotto si comportano come in matematica. La divisione invece dipende dal **tipo degli operandi** (Capitolo 8):

* tra due interi `/` è la **divisione intera**: il risultato è intero e la parte decimale viene eliminata (troncamento verso lo zero);
* se almeno un operando è reale, il risultato è reale;
* `%` dà il **resto** della divisione intera e si applica solo a operandi interi.

```c
#include <stdio.h>

int main(void) {
    int punti = 2347;
    int secondi = 3725;
    int casella = 13, colonne = 5;

    printf("%d %d\n", 17 / 5, 17 % 5);
    printf("%d %d\n", -17 / 5, -17 % 5);
    printf("%.1f\n", 17 / 5.0);
    printf("%d %d\n", punti % 100, punti / 100);
    printf("%d\n", punti % 2 == 0);
    printf("%02d:%02d:%02d\n", secondi / 3600, secondi % 3600 / 60, secondi % 60);
    printf("riga %d, colonna %d\n", casella / colonne, casella % colonne);
    return 0;
}
```

```text
3 2
-3 -2
3.4
47 23
0
01:02:05
riga 2, colonna 3
```

Vale sempre la relazione `a == (a / b) * b + a % b`: per questo, con un dividendo negativo, anche il resto è negativo (`-17 % 5` fa `-2`).

### A che cosa serve il resto

L'operatore `%` sembra marginale, ma è uno dei più usati. Gli schemi tipici sono cinque.

| Uso | Esempio | Significato |
|---|---|---|
| Controllare multipli e divisori | `num % 2 == 0` | vero se `num` è pari |
| Estrarre le ultime cifre | `2347 % 100` → `47` | le due cifre meno significative |
| Limitare un valore a un intervallo | `n % 100` | sempre tra 0 e 99 (per `n` non negativo) |
| Evento periodico su un contatore | `i % 1000 == 0` | vero una volta ogni 1000 passi |
| Passare da una a due dimensioni | `i / C` e `i % C` | riga e colonna della casella numero `i` in una griglia con `C` colonne |

Nell'ultimo esempio del programma la casella numero 13 di una griglia a 5 colonne (numerando da 0) si trova nella riga 2, colonna 3. Lo stesso schema servirà con gli array bidimensionali (Capitolo 16). L'evento periodico tornerà nel Capitolo 11: dentro un ciclo, `if (i % 1000 == 0) putchar('#');` stampa un cancelletto ogni mille iterazioni, ed è il modo più semplice per realizzare una barra di avanzamento.

### Casi limite

* **Divisione per zero.** Tra interi, `a / 0` e `a % 0` hanno comportamento indefinito: su Windows il programma di norma termina con un errore. Il divisore va sempre controllato prima.
* **Divisione intera involontaria.** `1 / 2` vale `0`, `1 / 2.0` vale `0.5`. Nelle formule con frazioni basta una costante scritta con il punto (`2.0`) oppure un cast: `(double) colpiti / sparati`.
* **Overflow.** `colpiti * 100 / sparati` è corretto finché `colpiti * 100` sta in un `int` (Capitolo 8).

## 9.3 Precedenza e associatività

Quando un'espressione contiene più operatori, il C li applica secondo una tabella di **precedenza**. A parità di precedenza conta l'**associatività**.

| Livello | Operatori | Associatività |
|---|---|---|
| 1 (più alto) | `()` · `x++` `x--` (postfissi) | da sinistra a destra |
| 2 | `!` · `-` (cambio di segno) · `++x` `--x` (prefissi) · `(tipo)` · `sizeof` | da destra a sinistra |
| 3 | `*` `/` `%` | da sinistra a destra |
| 4 | `+` `-` | da sinistra a destra |
| 5 | `<` `<=` `>` `>=` | da sinistra a destra |
| 6 | `==` `!=` | da sinistra a destra |
| 7 | `&&` | da sinistra a destra |
| 8 | `\|\|` | da sinistra a destra |
| 9 | `? :` | da destra a sinistra |
| 10 (più basso) | `=` `+=` `-=` `*=` `/=` `%=` | da destra a sinistra |

Tre conseguenze da ricordare: gli aritmetici vengono prima dei confronti, i confronti prima dei logici, e l'assegnamento è sempre l'ultimo. Per questo `ok = a + 1 > b && c != 0;` funziona senza parentesi.

### Esempi

Con `a = 6, b = 7, c = 8, d = 9, e = 10` e `p = 7, r = 5, q = 4, w = 9, x = 2, y = 3`:

| Espressione | Come viene valutata | Valore |
|---|---|---|
| `m = (a + b + c + d + e) / 5` | prima la somma tra parentesi (40), poi la divisione | 8 |
| `a + b + c + d + e / 5` | prima `e / 5` (2), poi le somme | 32 |
| `z = p * r % q + w / x - y` | `p * r` = 35, `35 % q` = 3, `w / x` = 4, poi `3 + 4 - 3` | 4 |
| `k = a * x * x + b * x + c` | i prodotti (24 e 14), poi le somme | 46 |
| `20 / 4 * 5` | stessa precedenza: da sinistra, `(20 / 4) * 5` | 25 |
| `20 / (4 * 5)` | le parentesi cambiano l'ordine | 1 |

La seconda riga è l'errore del caso di studio: per calcolare una media le parentesi sono obbligatorie. L'espressione `y = m * x + q` (l'equazione di una retta) e il polinomio `a * x * x + b * x + c` si scrivono invece senza parentesi, perché la precedenza del C coincide con quella dell'algebra.

**Regola pratica:** quando hai un dubbio, metti le parentesi. Non costano nulla e rendono l'espressione leggibile anche a chi non ricorda la tabella.

### Controesempio

```c
double media = p1 + p2 + p3 / 3;          // divide solo p3
double meta = 1 / 2 * base * altezza;     // 1 / 2 vale 0: il risultato è sempre 0
```

Nel secondo caso l'associatività da sinistra fa calcolare per primo `1 / 2`, che tra interi vale 0. Le versioni corrette sono `base * altezza / 2` oppure `0.5 * base * altezza`.

### Esercizio 9.1 — La stampante 3D

Il laboratorio di un'azienda usa una stampante 3D che lavora uno strato alla volta. Il software di controllo conosce: il numero di strati dell'oggetto, i secondi necessari per uno strato, il colore del filamento, i grammi di filamento per strato e il prezzo del filamento al chilogrammo. Deve mostrare la durata della stampa nel formato `hh:mm:ss`, i grammi totali e il costo del materiale in euro con due decimali.

1. Individua dati di input, dati di output e dati **inutili**. Di che tipo deve essere ogni variabile?
2. Scrivi le espressioni che calcolano ore, minuti e secondi a partire dai secondi totali, usando solo `/` e `%`.
3. Uno studente calcola il costo con `grammi / 1000 * prezzoKg`, dove `grammi` è un `int`. Per un oggetto da 350 g il risultato è 0. Perché? Scrivi due correzioni diverse.
4. Scrivi il programma completo (senza `if` né cicli) e verificalo con 480 strati, 45 secondi per strato, 0,6 g per strato e 24,90 €/kg. Risultato atteso: `06:00:00`, 288.0 g, 7.17 EUR.
5. Quali casi limite andrebbero controllati prima del calcolo? Con quanti strati la moltiplicazione per i secondi rischia l'overflow di un `int`?

## 9.4 Assegnamento, operatori composti, incremento e decremento

L'assegnamento `=` (sezione 2.1) è a sua volta un operatore: valuta l'espressione a destra, la memorizza nella variabile a sinistra e **restituisce il valore assegnato**. Per questo si può scrivere `a = b = 0;` (associatività da destra: prima `b = 0`, poi `a = 0`).

Quando una variabile viene aggiornata a partire dal suo stesso valore si usano gli **operatori composti** e, per aumentare o diminuire di uno, **incremento** e **decremento**.

| Forma compatta | Equivale a |
|---|---|
| `punti += 50;` | `punti = punti + 50;` |
| `vite -= 1;` | `vite = vite - 1;` |
| `punti *= 2;` | `punti = punti * 2;` |
| `n /= 10;` | `n = n / 10;` |
| `n %= 7;` | `n = n % 7;` |
| `i++;` oppure `++i;` | `i = i + 1;` |
| `i--;` oppure `--i;` | `i = i - 1;` |

### Prefisso e postfisso

Usati da soli, `i++` e `++i` hanno lo stesso effetto. La differenza compare quando il valore dell'espressione viene **usato**:

* `i++` (postfisso): restituisce il valore **vecchio**, poi incrementa;
* `++i` (prefisso): incrementa, poi restituisce il valore **nuovo**.

```c
#include <stdio.h>

int main(void) {
    int vite = 3, punti = 100, a, b;

    vite--;
    punti += 50;
    punti *= 2;
    printf("%d %d\n", vite, punti);

    a = vite++;
    printf("%d %d\n", a, vite);
    b = ++vite;
    printf("%d %d\n", b, vite);
    punti %= 7;
    printf("%d\n", punti);
    return 0;
}
```

```text
2 300
2 3
4 4
6
```

### Come si espande

Il modo più sicuro per capire un'espressione con `++` o `--` è **riscriverla in istruzioni semplici**, usando una variabile temporanea `tmp` per il valore che l'espressione restituisce. Con `i = 5` all'inizio di ogni riga:

| Istruzione | Equivale a | Stampa | `i` dopo |
|---|---|---|---|
| `printf("%d", i + 1);` | `tmp = i + 1; printf("%d", tmp);` | 6 | 5 (**non** cambia) |
| `printf("%d", i++);` | `tmp = i; i = i + 1; printf("%d", tmp);` | 5 | 6 |
| `printf("%d", ++i);` | `i = i + 1; printf("%d", i);` | 6 | 6 |
| `printf("%d", i--);` | `tmp = i; i = i - 1; printf("%d", tmp);` | 5 | 4 |
| `printf("%d", --i);` | `i = i - 1; printf("%d", i);` | 4 | 4 |

`i + 1` e `++i` stampano lo stesso numero, ma solo `++i` modifica `i`. Il valore restituito dipende dalla posizione dell'operatore (prima o dopo la variabile); l'effetto su `i` è sempre lo stesso.

### Dentro le espressioni

Lo stesso ragionamento vale quando l'incremento fa parte di un calcolo. Con `a = 3` all'inizio di ogni riga (e `b = 2` nell'ultima):

| Istruzione | Equivale a | Risultato |
|---|---|---|
| `x = a++ + 2;` | `x = a + 2; a = a + 1;` | `x` = 5, `a` = 4 |
| `x = ++a + 2;` | `a = a + 1; x = a + 2;` | `x` = 6, `a` = 4 |
| `x = a++ * 2;` | `x = a * 2; a = a + 1;` | `x` = 6, `a` = 4 |
| `x = a-- - 1;` | `x = a - 1; a = a - 1;` | `x` = 2, `a` = 2 |
| `c = a++ + ++b;` | `b = b + 1; c = a + b; a = a + 1;` | `c` = 6, `a` = 4, `b` = 3 |

Nelle istruzioni ricavate dall'espansione, la variabile viene modificata **dopo** l'uso se l'operatore è postfisso, **prima** se è prefisso.

**Attenzione a `a+++b`.** Il compilatore, leggendo il programma, forma sempre il simbolo **più lungo possibile**: `a+++b` diventa `a++ + b`, mai `a + ++b`. Con `a = 3` e `b = 2` vale 5 e `a` diventa 4. Per non dover contare i `+` si scrivono gli spazi o le parentesi.

### Comportamento indefinito

Le espansioni funzionano perché in ogni istruzione la variabile con `++` o `--` compare **una sola volta**. Quando compare due volte, oppure è modificata e letta nella stessa espressione, il C **non garantisce** quale delle due operazioni avvenga per prima. Anche l'ordine in cui vengono calcolati gli argomenti di una funzione come `printf` non è definito. Il risultato è un **comportamento indefinito**: può cambiare da un compilatore all'altro, da una versione all'altra e con le opzioni di ottimizzazione.

Sono tutte da evitare:

```c
printf("%d %d\n", i++, i++);   // due modifiche di i nella stessa chiamata
printf("%d %d\n", i, i++);     // i letta e modificata
printf("%d %d\n", ++i, i++);   // due modifiche di i
i = i++;                       // i modificata due volte (assegnamento e incremento)
i = i++ + ++i;                 // come sopra, ancora peggio
y = i + i++;                   // i letta e modificata
```

Con `-Wall` il compilatore avvisa:

```text
warning: operation on 'i' may be undefined [-Wsequence-point]
```

È un avviso, non un errore: l'eseguibile viene prodotto lo stesso, ma il valore stampato **non è affidabile**. Per questo la regola del corso è **zero avvisi**. Provare le righe in laboratorio, con compilatori o opzioni diverse, mostra che lo stesso codice può dare risultati diversi.

**Regola pratica:** in ogni istruzione una variabile con `++` o `--` compare **una sola volta** e non compare altrove nella stessa espressione. Il codice dubbio si spezza in due istruzioni: al posto di `printf("%d %d", i++, i++);` si scrive `printf("%d ", i); i++;` e poi di nuovo. Incremento e decremento si usano **in un'istruzione a sé** oppure nella terza parte di un `for`.

### I ruoli delle variabili

Molte variabili, in programmi diversi, fanno sempre lo stesso mestiere. Riconoscere il ruolo aiuta a scegliere il nome, il valore iniziale e l'operatore con cui aggiornarle.

| Ruolo | Che cosa fa | Nomi tipici | Valore iniziale | Aggiornamento tipico |
|---|---|---|---|---|
| **Contatore** | conta quante volte accade qualcosa | `i`, `j`, `k`, `conta` | di solito 0 o 1 | `i++`, `j -= 2` |
| **Accumulatore** | raccoglie una somma o un prodotto | `somma`, `totale`, `acc` | 0 per le somme, 1 per i prodotti | `somma += n`, `acc *= 4` |
| **Flag** | ricorda se una condizione si è verificata (vale 0 o 1) | `trovato`, `esci`, `continua` | 0 oppure 1 | `trovato = 1;` |
| **Temporanea** | conserva un valore per un attimo | `tmp`, `temp` | nessuno | `tmp = a;` |

L'esempio classico di variabile temporanea è lo **scambio** di due valori (lo hai già progettato nel Problema P2.02):

```c
tmp = a;
a = b;
b = tmp;
```

Contatori, accumulatori e flag diventeranno indispensabili con i cicli (Capitolo 11). Un contatore o un accumulatore **non inizializzato** parte da un valore casuale: è l'errore logico descritto nella sezione 4.4.

Due domande restano aperte su contatori e accumulatori, e torneranno nel Capitolo 11 quando lavoreranno dentro un ciclo: quante operazioni servono per calcolarli al crescere della quantità di dati (il loro *costo*) e quanto può diventare grande il risultato prima di non entrare più nel tipo scelto (il loro *overflow*, Capitolo 8).

## 9.5 Operatori relazionali e logici

In C non esiste, nella forma di base, un tipo "vero/falso": il risultato di un confronto è un **`int`** che vale **1** se la relazione è vera e **0** se è falsa. Viceversa, dove serve una condizione, **qualunque valore diverso da zero è considerato vero** e zero è considerato falso.

| Pseudocodice | In C | Significato |
|---|---|---|
| `=` | `==` | uguale |
| `≠` | `!=` | diverso |
| `<` `>` `≤` `≥` | `<` `>` `<=` `>=` | minore, maggiore, minore o uguale, maggiore o uguale |
| `and` | `&&` | vero solo se entrambi gli operandi sono veri |
| `or` | `\|\|` | vero se almeno un operando è vero |
| `!` | `!` | inverte il valore di verità |

Tavole di verità in C:

| `a` | `b` | `a && b` | `a \|\| b` | `!a` |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 1 |
| 0 | diverso da 0 | 0 | 1 | 1 |
| diverso da 0 | 0 | 0 | 1 | 0 |
| diverso da 0 | diverso da 0 | 1 | 1 | 0 |

Nel videogioco: il giocatore passa di livello se ha ancora vite **e** almeno 1000 punti; la porta segreta si apre se possiede la chiave **oppure** ha almeno 2000 punti.

```c
#include <stdio.h>

int main(void) {
    int vite = 2, punti = 1500, chiave = 0, nemici = 0;

    printf("%d %d %d\n", vite > 0, punti == 1000, punti != 1000);
    printf("%d\n", vite > 0 && punti >= 1000);
    printf("%d\n", chiave || punti >= 2000);
    printf("%d %d\n", !chiave, !vite);
    printf("%d\n", nemici != 0 && punti / nemici > 100);
    return 0;
}
```

```text
1 0 1
1
0
1 0
0
```

### La valutazione in cortocircuito

Gli operatori `&&` e `||` valutano gli operandi **da sinistra a destra** e si fermano appena il risultato è certo:

* in `A && B`, se `A` è falso il risultato è falso e `B` **non viene valutato**;
* in `A || B`, se `A` è vero il risultato è vero e `B` **non viene valutato**.

Nell'ultima riga del programma `nemici` vale 0: il primo operando è falso e la divisione `punti / nemici` non viene mai eseguita. Scritta al contrario (`punti / nemici > 100 && nemici != 0`) la stessa condizione provocherebbe una divisione per zero. L'ordine degli operandi, quindi, conta: **il controllo di sicurezza va messo per primo**.

### Negare una condizione: le leggi di De Morgan

Per negare una condizione composta si nega ogni parte e si scambia `&&` con `||`:

* `!(A && B)` equivale a `!A || !B`
* `!(A || B)` equivale a `!A && !B`

"Non è vero che ha vite e almeno 1000 punti" diventa `vite <= 0 || punti < 1000`. Attenzione ai confini: il contrario di `>=` è `<`, non `<=`.

### Errori frequenti

1. **`=` al posto di `==`.** `punti = 1000` è un assegnamento: modifica la variabile e vale 1000, cioè "vero". Con `-Wall` il compilatore avvisa quando lo trova dentro una condizione.
2. **Intervalli scritti come in matematica.** `5 < vite < 10` viene valutata da sinistra: `5 < vite` vale 0 oppure 1, e sia 0 sia 1 sono minori di 10. Il risultato è **sempre 1**. Il compilatore avvisa:

   ```text
   warning: comparisons like 'X<=Y<=Z' do not have their mathematical meaning [-Wparentheses]
   ```

   La forma corretta è `vite > 5 && vite < 10`.
3. **`&` e `|` al posto di `&&` e `||`.** Sono operatori sui bit: non lavorano in cortocircuito e danno risultati diversi (sezione 9.6).
4. **Confrontare numeri reali con `==`.** Per gli errori di rappresentazione visti nel Capitolo 8, `0.1 + 0.2 == 0.3` è falso. Si confronta la differenza con una tolleranza.

### Esercizio 9.2 — L'accesso al laboratorio

La porta di un laboratorio di elettronica si apre con un badge. Il sistema conosce, per ogni tentativo: il ruolo dell'utente (1 = studente, 2 = docente, 3 = tecnico), l'ora (da 0 a 23), il numero di persone già presenti, se il docente è in laboratorio (0 o 1), la marca del badge e il numero di serie del lettore. Le regole: docenti e tecnici entrano sempre tra le 7 e le 19 (19 esclusa); gli studenti entrano solo tra le 8 e le 14 (14 esclusa), solo se il docente è presente e solo se in laboratorio ci sono meno di 15 persone.

1. Quali dati servono per decidere e quali sono **inutili**?
2. Scrivi **una sola espressione** C che valga 1 se la porta si deve aprire e 0 altrimenti. Usa le parentesi dove servono.
3. Scrivi un programma (senza `if`) che legge ruolo, ora, presenti e docente presente, e stampa il valore dell'espressione. Provalo con: (1, 9, 14, 1) · (1, 9, 15, 1) · (1, 14, 3, 1) · (2, 18, 30, 0) · (3, 19, 0, 0). Risultati attesi: 1, 0, 0, 1, 0.
4. Quali di questi cinque casi sono **ai confini** delle regole? Aggiungine altri due.
5. Scrivi con le leggi di De Morgan la condizione "la porta resta chiusa a uno studente".

## 9.6 Operatori bit a bit

Il numero `12`, in un `unsigned char`, è memorizzato come la sequenza di bit `0000 1100` (Capitolo 8). Gli operatori **bit a bit** (*bitwise*) lavorano su questi bit uno per uno, e non sul valore del numero. Servono quando un singolo numero deve contenere più informazioni indipendenti: i flag di stato di un dispositivo, i permessi di un file, le maschere di rete di un indirizzo IP. Si usano quasi sempre con tipi **senza segno** (`unsigned`), per non incappare nei problemi del segno visti nel Capitolo 8.

| Operatore | Nome | Risultato, bit per bit |
|---|---|---|
| `&` | AND | 1 se **entrambi** i bit sono 1 |
| `\|` | OR | 1 se **almeno uno** dei due bit è 1 |
| `^` | XOR (OR esclusivo) | 1 se i due bit sono **diversi** |
| `~` | NOT (complemento) | inverte ogni bit |
| `<<` | scorrimento a sinistra | sposta i bit a sinistra, entrano zeri a destra |
| `>>` | scorrimento a destra | sposta i bit a destra |

Con `a = 12` (`0000 1100`) e `b = 10` (`0000 1010`):

```text
a & b  =  0000 1000  =  8
a | b  =  0000 1110  = 14
a ^ b  =  0000 0110  =  6
```

```c
#include <stdio.h>

int main(void)
{
    unsigned char a = 12;   /* 0000 1100 */
    unsigned char b = 10;   /* 0000 1010 */

    printf("a & b  = %d\n", a & b);
    printf("a | b  = %d\n", a | b);
    printf("a ^ b  = %d\n", a ^ b);
    printf("~a     = %d\n", ~a);
    printf("~a     = %d (convertito a unsigned char)\n", (unsigned char)~a);
    printf("a && b = %d\n", a && b);
    return 0;
}
```

```text
a & b  = 8
a | b  = 14
a ^ b  = 6
~a     = -13
~a     = 243 (convertito a unsigned char)
a && b = 1
```

Tre osservazioni:

* `~a` vale `-13` e non `243`: prima di calcolare `~`, il valore di `a` viene promosso a `int` (Capitolo 8), e i bit invertiti sono quelli di un `int` a 32 bit. Il cast a `unsigned char` riporta il risultato agli 8 bit originali: `1111 0011`, cioè 243.
* `a & b` e `a && b` **non sono la stessa cosa**: `&&` considera ciascun operando come vero o falso (qui entrambi diversi da zero) e dà 1; `&` combina i bit e dà 8. Inoltre `&&` e `||` lavorano in cortocircuito, `&` e `|` no: valutano sempre entrambi gli operandi.
* `&`, `^` e `|` seguono le regole di precedenza della sezione 9.3: vengono **dopo** i confronti e **prima** di `&&` e `||`.

### Gli scorrimenti

Spostare tutti i bit di `n` posizioni a sinistra equivale a moltiplicare per $2^n$; a destra, a dividere per $2^n$ con divisione intera:

```c
#include <stdio.h>

int main(void)
{
    unsigned int x = 5;
    unsigned int y = 200;

    printf("%u %u\n", x << 1, x << 3);      /* moltiplica per 2 e per 8 */
    printf("%u %u\n", y >> 1, y >> 2);      /* divide per 2 e per 4     */
    printf("%u %u\n", 1u << 0, 1u << 5);    /* maschere con un solo bit */
    printf("%u\n", y & 0x0F);               /* gli ultimi 4 bit di 200  */
    printf("%u\n", y >> 4);                 /* i primi 4 bit di 200     */
    return 0;
}
```

```text
10 40
100 50
1 32
8
12
```

Il numero 200 è `1100 1000`: gli ultimi quattro bit (`1000`) valgono 8, i primi quattro (`1100`) valgono 12. Per estrarre un gruppo di bit si **sposta** il gruppo in fondo con `>>` e poi lo si **ritaglia** con `&` e una maschera.

Con gli scorrimenti si lavora con attenzione:

* i bit che escono dal tipo si **perdono** (è lo stesso overflow del Capitolo 8, ma senza avvisi);
* scorrere di un numero negativo di posizioni, o di un numero di posizioni uguale o maggiore dei bit del tipo (per esempio `1u << 32` con `unsigned int` a 32 bit), è **comportamento indefinito**;
* `>>` applicato a un valore **negativo** dà un risultato che dipende dal compilatore: per questo si scorrono solo valori `unsigned`;
* la somma ha la precedenza sullo scorrimento: `1 << 2 + 1` vale 8 (cioè `1 << 3`), non 5.

### Le maschere

Una **maschera** è un numero scelto in modo che i suoi bit a 1 indichino quali bit di un altro numero interessano. La maschera più utile ha **un solo bit a 1**, in posizione `i` (si numera da destra, partendo da 0): `1u << i`. Con questa maschera e gli operatori `&`, `|`, `^`, `~` si eseguono le quattro operazioni fondamentali:

| Operazione sul bit `i` di `x` | Espressione | Perché funziona |
|---|---|---|
| **Leggerlo** | `(x & (1u << i)) != 0` oppure `(x >> i) & 1u` | l'AND azzera tutti i bit tranne `i` |
| **Accenderlo** (portarlo a 1) | `x \|= (1u << i);` | l'OR con 1 dà sempre 1; con 0 non cambia nulla |
| **Spegnerlo** (portarlo a 0) | `x &= ~(1u << i);` | `~` crea una maschera con tutti 1 tranne il bit `i`; l'AND lo azzera |
| **Invertirlo** | `x ^= (1u << i);` | lo XOR con 1 inverte, con 0 non cambia nulla |

Un caso reale: la scheda di rete di un dispositivo tiene in un solo numero quattro informazioni di stato. Si danno nomi ai bit con `#define` (Capitolo 5), e le operazioni sul registro si leggono come una frase:

```c
#include <stdio.h>

#define LINK     (1u << 0)   /* bit 0: collegamento attivo */
#define DHCP     (1u << 1)   /* bit 1: indirizzo da DHCP   */
#define ERRORE   (1u << 2)   /* bit 2: errore rilevato     */
#define ALLARME  (1u << 3)   /* bit 3: allarme acceso      */

int main(void)
{
    unsigned int stato = 0;

    stato |= LINK;                        /* accende LINK            */
    stato |= ERRORE | ALLARME;            /* accende due bit insieme */
    printf("stato        = %u\n", stato); /* 13: 1101                */

    stato &= ~ALLARME;                    /* spegne ALLARME          */
    printf("stato        = %u\n", stato); /* 5: 0101                 */

    stato ^= DHCP;                        /* inverte DHCP            */
    printf("stato        = %u\n", stato); /* 7: 0111                 */

    printf("errore?      = %d\n", (stato & ERRORE) != 0);
    printf("allarme?     = %d\n", (stato & ALLARME) != 0);
    printf("secondo bit  = %u\n", (stato >> 1) & 1u);
    return 0;
}
```

```text
stato        = 13
stato        = 5
stato        = 7
errore?      = 1
allarme?     = 0
secondo bit  = 1
```

Le maschere con più bit a 1 si ottengono combinando quelle semplici con `|`: `ERRORE | ALLARME` vale `1100`. Le parentesi nelle `#define` e nelle espressioni non sono un vezzo: servono per la precedenza (vedi sotto).

### Maschere di rete

Un indirizzo IPv4 è un numero a 32 bit, scritto come quattro numeri da 0 a 255 (i quattro byte). La **maschera di rete** indica quali bit identificano la rete e quali il singolo dispositivo (*host*): un AND con la maschera estrae la rete, un AND con la maschera invertita estrae l'host.

```c
#include <stdio.h>

int main(void)
{
    unsigned int ip       = (192u << 24) | (168u << 16) | (1u << 8) | 77u;
    unsigned int maschera = 0xFFFFFF00u;          /* 255.255.255.0 */
    unsigned int rete     = ip & maschera;
    unsigned int host     = ip & ~maschera;

    printf("indirizzo %u.%u.%u.%u\n", ip >> 24, (ip >> 16) & 0xFF, (ip >> 8) & 0xFF, ip & 0xFF);
    printf("rete      %u.%u.%u.%u\n", rete >> 24, (rete >> 16) & 0xFF, (rete >> 8) & 0xFF, rete & 0xFF);
    printf("host      %u\n", host);
    printf("ip = 0x%08X, rete = 0x%08X\n", ip, rete);
    return 0;
}
```

```text
indirizzo 192.168.1.77
rete      192.168.1.0
host      77
ip = 0xC0A8014D, rete = 0xC0A80100
```

Le due righe di `printf` in cima mostrano lo schema già visto: ogni byte dell'indirizzo si estrae con uno scorrimento seguito da `& 0xFF` (la maschera `1111 1111`). In esadecimale (Capitolo 8) ogni cifra corrisponde a quattro bit, ed è per questo che `0xC0A8014D` si legge a colpo d'occhio come `C0 A8 01 4D`, cioè 192.168.1.77.

### Errori frequenti

1. **La precedenza.** I confronti vengono **prima** di `&`, `^` e `|`. Per sapere se il bit `i` di `num` è spento, la scrittura che viene spontanea è sbagliata:

   ```c
   unsigned int num = 5;   /* 101 */
   int i = 1;

   printf("%d\n", num & (1 << i) == 0);     /* sbagliata */
   printf("%d\n", (num & (1 << i)) == 0);   /* corretta  */
   ```

   ```text
   warning: suggest parentheses around comparison in operand of '&' [-Wparentheses]
   0
   1
   ```

   Nella prima riga `==` viene valutato per primo: `(1 << i) == 0` vale 0, e `num & 0` vale sempre 0. Il bit 1 di 5 (`101`) è davvero spento, quindi la risposta giusta è 1. **Nelle espressioni con operatori bit a bit si mettono sempre le parentesi.**
2. **`&` al posto di `&&`** (e `|` al posto di `||`). Con `2 & 1` il risultato è 0 (nessun bit in comune), con `2 && 1` è 1 (due valori "veri"). Compila senza errori e dà risultati diversi.
3. **`~` sui tipi piccoli.** Come visto, `~a` con `a` di tipo `unsigned char` è un `int`: per ottenere gli 8 bit si usa il cast, oppure si maschera con `& 0xFF`.
4. **Maschere con `int` invece di `unsigned`.** `1 << 31` su un `int` produce overflow su un valore con segno; si scrive `1u << 31`.
5. **Scorrimenti fuori misura** (v. sopra): comportamento indefinito, spesso con risultati diversi da una macchina all'altra.

Gli operatori composti `&=`, `|=`, `^=`, `<<=`, `>>=` si comportano come gli altri operatori composti della sezione 9.4: `x &= m` equivale a `x = x & m`.

Nel Capitolo 11, con i cicli, gli scorrimenti e le maschere serviranno a scrivere un numero in binario esaminando un bit alla volta.

### Esercizio 9.3 — I permessi di un file

Su un sistema Unix i permessi di un file per un gruppo di utenti sono un solo numero da 0 a 7: il bit di valore 4 indica la **lettura** (*read*), quello di valore 2 la **scrittura** (*write*), quello di valore 1 l'**esecuzione** (*execute*). Per esempio, 6 (`110`) significa lettura e scrittura ma non esecuzione. Un amministratore archivia per ogni file: il nome, la dimensione in byte, il proprietario e il numero `p` dei permessi del gruppo.

1. Quali dei quattro dati servono per modificare o interrogare i permessi del gruppo e quali sono **inutili**?
2. Scrivi quattro espressioni C, in funzione di `p`: **(a)** vale 1 se il gruppo può scrivere, 0 altrimenti; **(b)** i permessi di `p` con l'esecuzione aggiunta; **(c)** i permessi di `p` con la scrittura tolta; **(d)** i permessi di `p` con la lettura invertita (se c'era, viene tolta; se non c'era, viene aggiunta).
3. Scrivi un programma (senza `if`) che legge `p` e stampa, su un'unica riga e separati da uno spazio, i valori delle quattro espressioni. Provalo con 5, 7, 0, 6 e 3. Risultati attesi: `0 5 5 1`, `1 7 5 3`, `0 1 0 4`, `1 7 4 2`, `1 3 1 7`.
4. Quali di questi cinque casi sono **ai confini** dell'intervallo ammesso? Che cosa succede se `p` vale 9? E se vale -1?
5. Una collega scrive `p & 2 == 0` per sapere se il gruppo **non** può scrivere. Che cosa calcola davvero? Correggi l'espressione.

## Domande di comprensione

1. Che differenza c'è tra `7 / 2`, `7 / 2.0` e `7 % 2`? Di che tipo è ciascun risultato?
2. Elenca tre usi dell'operatore `%` e scrivi per ciascuno un'espressione di esempio.
3. Che cosa sono precedenza e associatività? Perché `a + b + c / 3` non calcola la media di tre numeri?
4. Qual è la differenza tra `i++` e `++i`? Scrivi due istruzioni in cui danno risultati diversi.
5. Descrivi i ruoli di contatore, accumulatore, flag e variabile temporanea. Con quale valore si inizializza un accumulatore usato per un prodotto?
6. Che valore e che tipo ha il risultato di un confronto in C? Che cosa significa che "ogni valore diverso da zero è vero"?
7. Che cos'è la valutazione in cortocircuito? Mostra una condizione in cui l'ordine degli operandi evita un errore di runtime.
8. Perché `0 <= x <= 10` è sempre vera? Come si scrive correttamente, e come si scrive la sua negazione?
9. Con `i = 5`, riscrivi `printf("%d", i++ + 1);` e `printf("%d", ++i + 1);` in istruzioni semplici e indica che cosa stampano e quanto vale `i` dopo. Perché `printf("%d %d", i, i++);` non va scritta, e come la si corregge?
10. Che differenza c'è tra `12 & 10` e `12 && 10`? Come si accende il bit 3 di `x`, come si spegne e come si legge? Perché `x & (1 << i) == 0` non fa ciò che si vorrebbe?
