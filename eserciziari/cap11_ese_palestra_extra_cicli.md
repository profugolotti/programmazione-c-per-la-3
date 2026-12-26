# ESERCIZIARIO DI INFORMATICA — Iterazione in C: palestra extra sui cicli

**Indirizzo:** ITIS Informatica e Telecomunicazioni · **Classe:** Terza (3ª) · **Capitolo:** 11 Iterazione in C (la numerazione prosegue quella del capitolo)

*Da svolgere prima delle funzioni (Capitolo 13). Controlla sempre i risultati eseguendo il codice e, se qualcosa non torna, cerca di capire **perché** prima di passare oltre.*

## Regole di lavoro

* Compila con `gcc -Wall -Wextra -std=c11 -D__USE_MINGW_ANSI_STDIO nome.c -o nome.exe`: **zero avvisi**.
* **Qui i programmi possono stampare messaggi di richiesta e di errore** (testo libero); le righe dei **risultati** devono avere esattamente il formato degli esempi, dove ciò che digiti compare dopo il messaggio.
* Ogni dato letto va **validato** con un `do … while`: se è fuori dominio, messaggio di errore e nuova richiesta.
* Niente array (Capitolo 14), funzioni (Capitolo 13) né `math.h`. Se scrivi due volte lo stesso pezzo di codice, prendine nota: è il motivo per cui arrivano le funzioni.
* Prova ogni programma con un caso tipico, con i valori ai confini e con un valore non valido.

---

## Problemi

### P11.18 · [CARTA]

**Quante volte gira?** Per ciascuno dei cinque cicli scrivi quante volte viene eseguito il corpo e quanto vale la variabile di controllo **all'uscita** (`i`; nell'ultimo caso conta le esecuzioni di `n++`). Ragiona con una trace table, poi verifica con un programma. Prima di ogni ciclo, `n` vale 0.

```c
/* a */ for (i = 3; i <= 20; i += 4) { n++; }
/* b */ for (i = 10; i > 0; i -= 3) { n++; }
/* c */ i = 5; while (i < 5) { n++; i++; }
/* d */ i = 1; do { i *= 2; n++; } while (i < 50);
/* e */ for (i = 1; i <= 3; i++) { for (j = i; j <= 3; j++) { n++; } }
```

In quale dei cicli il corpo verrebbe eseguito anche se la condizione fosse falsa fin dall'inizio? Quale non viene eseguito mai?

### P11.19 · [CARTA]

**Caccia al bug nei cicli.** Ciascun frammento compila, ma non fa quello che l'autore voleva. Per ognuno scrivi che cosa succede davvero, che tipo di errore è e come lo correggi.

```c
/* a: voglio stampare 1 2 3 4 5, uno per riga */
for (i = 1; i <= 5; i++);
    printf("%d\n", i);

/* b: voglio calcolare 5! */
n = 5; f = 1;
while (n > 1) {
    f *= n;
}

/* c: voglio stampare i primi 10 multipli di 3: 3 6 9 ... 30 */
for (i = 0; i <= 10; i++) {
    printf("%d ", i * 3);
}

/* d: somma e n sono int, media è double: voglio la media di n numeri letti */
media = somma / n;
```

Per il frammento *d* indica **due** problemi diversi. Poi compila il frammento *a* con `-Wall -Wextra`: che cosa dice il compilatore?

### P11.20

**La tabellina.** Un'app per bambini mostra la tabellina del numero scelto. Leggi un intero `n` e stampa le dieci righe `n x 1`, `n x 2`, … `n x 10`, con le colonne allineate (usa la larghezza nei formati di `printf`, Capitolo 6).

**Input:** un intero da 1 a 20 (da validare).

**Output:** dieci righe nel formato dell'esempio.

```text
Numero della tabellina (da 1 a 20): 0
Valore non valido.
Numero della tabellina (da 1 a 20): 25
Valore non valido.
Numero della tabellina (da 1 a 20): 7
 7 x  1 =   7
 7 x  2 =  14
 7 x  3 =  21
 7 x  4 =  28
 7 x  5 =  35
 7 x  6 =  42
 7 x  7 =  49
 7 x  8 =  56
 7 x  9 =  63
 7 x 10 =  70
```

Riscrivi poi il ciclo che stampa le righe con un `while` e con un `do … while`: l'output deve restare identico. Perché per questo problema il `for` è la scelta più naturale?

### P11.21

**Fizz Buzz.** Un gioco da tavolo per bambini si fa contando a turno: al posto dei multipli di 3 si dice `Fizz`, al posto dei multipli di 5 si dice `Buzz`, al posto dei numeri che sono multipli di entrambi `FizzBuzz`. Leggi N e stampa, su un'unica riga separati da spazio, la sequenza da 1 a N.

**Input:** un intero N maggiore o uguale a 1 (da validare).

**Output:** una riga con la sequenza, senza spazio finale.

```text
Inserisci N: 0
Valore non valido.
Inserisci N: 15
1 2 Fizz 4 Buzz Fizz 7 8 Fizz Buzz 11 Fizz 13 14 FizzBuzz
```

Prova a mettere per prima, nella cascata `else if`, la condizione `i % 3 == 0`: per quali valori di `i` la risposta diventa sbagliata? Quale regola delle cascate hai appena riscoperto?

### P11.22

**La tavola pitagorica.** Leggi un intero `N` e stampa la tavola pitagorica `N × N`, con una riga e una colonna di intestazione e i numeri incolonnati con la larghezza `%4d`.

**Input:** `N` da 1 a 12 (da validare).

**Output:** la tabella come nell'esempio.

```text
Dimensione della tavola (da 1 a 12): 5

    |   1   2   3   4   5
----+--------------------
  1 |   1   2   3   4   5
  2 |   2   4   6   8  10
  3 |   3   6   9  12  15
  4 |   4   8  12  16  20
  5 |   5  10  15  20  25
```

Quante moltiplicazioni esegue il programma? Se togliessi il limite 12, fino a quale `N` le colonne resterebbero allineate con la larghezza `%4d`? Come cambieresti il programma per valori di `N` più grandi?

### P11.23

**La serratura a codice.** Una serratura elettronica si apre con il codice `4821` (definiscilo con `#define`). Chi la usa ha **tre tentativi**: al primo codice corretto la porta si apre; dopo un tentativo sbagliato (non l'ultimo) il programma indica quanti ne restano; dopo il terzo errore il dispositivo si blocca. Il codice digitato può essere un intero qualsiasi: qui non c'è nulla da rifiutare, perché l'errore è proprio il caso che il programma deve gestire.

**Input:** i codici digitati, uno alla volta, finché serve.

**Output:** i messaggi nel formato degli esempi.

```text
Codice: 1234
Codice errato. Tentativi rimasti: 2
Codice: 4821
Accesso consentito al tentativo 2
```

```text
Codice: 1111
Codice errato. Tentativi rimasti: 2
Codice: 2222
Codice errato. Tentativi rimasti: 1
Codice: 3333
Dispositivo bloccato
```

Perché il `do … while` è il ciclo naturale? Perché nella condizione servono **sia** il flag che dice se la porta è aperta **sia** il contatore dei tentativi? Che cosa succederebbe scrivendo `||` al posto di `&&`?

### P11.24

**Fibonacci a limite.** Nella successione di Fibonacci ogni termine è la somma dei due precedenti, e i primi due sono 0 e 1. Leggi un limite `N` e stampa tutti i termini **strettamente minori di `N`**, quanti sono e la somma dei termini pari. Usa due variabili che si aggiornano a ogni iterazione e un terzo valore temporaneo.

**Input:** `N` da 0 a 1 000 000 (da validare).

**Output:** tre righe.

```text
Inserisci il limite N (da 0 a 1000000): -1
Valore non valido.
Inserisci il limite N (da 0 a 1000000): 20
Termini di Fibonacci minori di 20: 0, 1, 1, 2, 3, 5, 8, 13
Termini stampati: 8
Somma dei termini pari: 10
```

Con `N = 0` il programma stampa `nessuno` al posto dell'elenco; con `N = 1` stampa solo `0`. Poi cambia il ciclo in modo che si fermi dopo **K termini** (con K letto da tastiera) invece che al raggiungimento di un valore: quale dei due cicli ha un'iterazione definita e quale indefinita? Perché il programma accetta solo `N` fino a 1 000 000? Che cosa potrebbe succedere con `N = 2000000000` e variabili `int` (Capitolo 8)?

### P11.25

**Conta cifre.** Leggi un intero non negativo `n` e una cifra `d`. Stampa quante cifre ha `n` e quante volte la cifra `d` compare al suo interno. Scrivi «volta» se il conteggio è 1 e «volte» altrimenti, usando l'operatore `? :` (Capitolo 10).

**Input:** `n` maggiore o uguale a 0 e `d` da 0 a 9 (da validare entrambi).

**Output:** due righe nel formato dell'esempio.

```text
Numero (>= 0): -5
Valore non valido.
Numero (>= 0): 30213
Cifra da cercare (da 0 a 9): 11
Valore non valido.
Cifra da cercare (da 0 a 9): 3
Cifre: 5
La cifra 3 compare 2 volte
```

Verifica con `n = 0` e `d = 0` (quante cifre ha lo zero? quante volte compare lo 0?), con `n = 5050` e `d = 7`. Con quale ciclo il caso `n = 0` viene gestito senza un `if` apposta?

### P11.26

**Rettangolo pieno e vuoto.** Leggi la base `B`, l'altezza `H` e un carattere `ch` scelto dall'utente. Stampa prima il rettangolo pieno e poi il rettangolo vuoto (solo il contorno). Ricorda lo spazio prima di `%c` nello `scanf` (Capitolo 7).

**Input:** `B` da 1 a 40, `H` da 1 a 20 (da validare), poi un carattere.

**Output:** i due rettangoli, ciascuno preceduto dal suo titolo.

```text
Base (da 1 a 40): 6
Altezza (da 1 a 20): 4
Carattere: *

Rettangolo pieno:
******
******
******
******

Rettangolo vuoto:
******
*    *
*    *
******
```

Una cella è sul contorno se si trova nella prima o nell'ultima riga, **oppure** nella prima o nell'ultima colonna. Verifica il programma con `B = 1`, con `H = 1` e con `B = 2`.

### P11.27

**Triangoli a sinistra.** Leggi un intero positivo `N` (l'altezza) e stampa, uno sotto l'altro, due triangoli rettangoli di asterischi allineati a sinistra: prima quello crescente, poi quello decrescente.

**Input:** `N` da 1 a 20 (da validare).

**Output:** i due triangoli, ciascuno con il proprio titolo.

```text
Altezza N (da 1 a 20): 4

1) Crescente
*
**
***
****

2) Decrescente
****
***
**
*
```

Verifica con `N = 1` e con `N = 2`. Quanti asterischi stampa in tutto il triangolo crescente per `N = 4`? E per un `N` qualsiasi? (Ti ricorda una somma già incontrata nel Capitolo 11?)

### P11.28

**Numeri primi in un intervallo.** Leggi due interi `a` e `b` e stampa tutti i numeri primi dell'intervallo chiuso `[a, b]`, poi quanti sono. Usa il controllo di primalità con il flag e la condizione `d * d <= n` (sezione 11.5 della dispensa). Ricorda che 1 non è primo.

**Input:** `a` e `b` con `1 <= a <= b` (da validare).

**Output:** l'elenco separato da virgole e il totale.

```text
Estremo inferiore a: 30
Estremo superiore b: 10
Valore non valido: serve 1 <= a <= b.
Estremo inferiore a: 10
Estremo superiore b: 30
Numeri primi nell'intervallo [10, 30]:
11, 13, 17, 19, 23, 29
Totale numeri primi trovati: 6
```

Verifica `[1, 1]` e `[24, 28]`: se non c'è nessun numero primo il programma non deve stampare un elenco vuoto ma la parola `nessuno`.

### P11.29

**La sequenza di Collatz.** Si parte da un intero positivo `N`; a ogni passo, se il numero corrente è pari lo si divide per 2, se è dispari lo si moltiplica per 3 e si aggiunge 1. Si ripete finché si arriva a 1. (Nessuno ha ancora dimostrato che ci si arriva sempre, ma finora è successo con tutti i numeri provati.) Stampa la sequenza, il numero di passi e il valore massimo toccato.

**Input:** `N` maggiore o uguale a 1 (da validare).

**Output:** tre righe.

```text
Inserisci N: 6
Sequenza: 6 -> 3 -> 10 -> 5 -> 16 -> 8 -> 4 -> 2 -> 1
Passi totali: 8
Valore massimo raggiunto: 16
```

1. Verifica con `N = 1` (nessun passo) e con `N = 27`: i passi sono 111 e il massimo è 9232.
2. Prova `N = 113383` con tutte le variabili `int` (per questa prova puoi togliere la stampa della sequenza). Il valore massimo vero, 2 482 111 348, supera il limite di un `int` (2 147 483 647). Che cosa succede al programma? Se sembra bloccato, interrompilo con `Ctrl+C`. Spiega che cosa hai osservato con quanto sai di overflow (Capitolo 8) e di cicli infiniti (sezione 11.7).
3. Cambia il tipo in `long long` (specificatore `%lld`): i passi diventano 247 e il massimo 2482111348.

### P11.30

**Calcolare π con una serie.** La serie di Leibniz dice che $\pi/4 = 1 - 1/3 + 1/5 - 1/7 + \ldots$ (frazioni con i numeri dispari al denominatore, i cui segni si alternano). Leggi il numero di termini `n`, calcola la somma con un ciclo `for` (variabili `double`, nessun `if` per alternare il segno), moltiplica per 4 e stampa l'approssimazione di π e l'errore rispetto al valore vero (definiscilo con `#define PI_VERO 3.14159265358979323846`). Poi, con un secondo ciclo `while` (iterazione indefinita), determina quanti termini servono perché l'errore scenda sotto 0,001.

**Input:** `n` da 1 a 1 000 000 (da validare).

**Output:** tre righe.

```text
Numero di termini (da 1 a 1000000): 10
Pi greco con 10 termini: 3.041840
Errore: 0.099753
Termini necessari per un errore sotto 0.001: 1000
```

Prova con `n = 1000000`: quante cifre decimali di π sono giuste? Quanti termini servono, in proporzione, per guadagnare una cifra decimale in più? Questa serie è utile per calcolare π nella pratica?

### P11.31

**Indovina il numero.** Due giocatori: il primo digita un numero segreto da 1 a 100, il secondo ha **al massimo 7 tentativi** per indovinarlo e a ogni errore riceve un suggerimento. Se indovina, il programma stampa in quanti tentativi; se esaurisce i tentativi, rivela il numero. Un numero fuori da 1–100 non è un tentativo valido: viene rifiutato e **non** viene contato. (In un gioco vero il numero lo sceglierebbe il computer: lo faremo nel Capitolo 12.)

**Input:** il numero segreto, poi i tentativi.

**Output:** i messaggi nel formato degli esempi (singolare «tentativo» se è andato bene al primo).

```text
Giocatore 1, numero segreto (da 1 a 100): 37
Tentativo 1: 50
Troppo alto
Tentativo 2: 25
Troppo basso
Tentativo 3: 37
Indovinato in 3 tentativi
```

```text
Giocatore 1, numero segreto (da 1 a 100): 80
Tentativo 1: 1
Troppo basso
Tentativo 2: 2
Troppo basso
Tentativo 3: 3
Troppo basso
Tentativo 4: 4
Troppo basso
Tentativo 5: 5
Troppo basso
Tentativo 6: 6
Troppo basso
Tentativo 7: 7
Troppo basso
Hai perso: il numero era 80
```

Il programma contiene un ciclo dentro un altro: quale è il ruolo di ciascuno? Provando sempre a metà dell'intervallo possibile, 7 tentativi bastano per qualunque numero da 1 a 100: perché? (Pensa a quante volte puoi dimezzare 100 prima di arrivare a 1, e a $2^7$.)

### P11.32

**Radice digitale.** Si sommano ripetutamente le cifre di un numero fino a ottenere un risultato di una sola cifra. Leggi un intero non negativo `N` e stampa tutti i passaggi e la radice digitale. Servono due cicli `while` annidati: quello interno somma le cifre, quello esterno ripete finché il risultato ha ancora più di una cifra.

**Input:** `N` maggiore o uguale a 0 (da validare).

**Output:** due righe.

```text
Inserisci N: 9875
Passaggi: 9875 -> 29 -> 11 -> 2
Radice digitale: 2
```

Verifica con `0`, con `9`, con `10` e con `999999999`. Perché nel ciclo esterno la variabile `n` viene modificata dal ciclo interno? Che cosa ti serve per non perdere il valore della somma?

### P11.33

**Numeri perfetti con sviluppo.** Un numero perfetto è un intero positivo uguale alla somma dei suoi divisori propri positivi (quelli diversi da sé stesso). Leggi un limite `N` e stampa tutti i numeri perfetti minori di `N`, ciascuno con il suo sviluppo.

**Input:** `N` maggiore di 1 (da validare).

**Output:** una riga per ogni numero perfetto trovato.

```text
Inserisci il limite N (> 1): 1000

Numeri perfetti minori di 1000:
6 = 1 + 2 + 3
28 = 1 + 2 + 4 + 7 + 14
496 = 1 + 2 + 4 + 8 + 16 + 31 + 62 + 124 + 248
```

Per ogni `n` basta provare i divisori fino a `n / 2`. Aggiungi (e poi togli) un contatore che conta le operazioni `%` eseguite. Quante sono per `N = 1000`? E per `N = 10000`, dove compare anche un quarto numero perfetto? Per quale fattore sono cresciute le operazioni quando `N` è diventato dieci volte più grande? Che costo ha questo programma?

### P11.34

**L'orologio digitale.** Un orologio digitale a 24 ore mostra `hh:mm`. Un orario si dice *palindromo* se le quattro cifre, lette da sinistra a destra e da destra a sinistra, sono uguali: `12:21` lo è, `12:34` no. Scrivi un programma, **senza input**, che con due cicli annidati (ore da 0 a 23, minuti da 0 a 59) stampa tutti gli orari palindromi della giornata e quanti sono. Le quattro cifre si ricavano con `/` e `%` (Capitolo 9).

**Output:** un orario per riga, poi il totale.

```text
Orari palindromi di un orologio digitale a 24 ore:
00:00
01:10
02:20
03:30
04:40
05:50
10:01
11:11
12:21
13:31
14:41
15:51
20:02
21:12
22:22
23:32
Totale: 16
```

Quante volte viene eseguito il corpo del ciclo interno? Perché dopo `05:50` il prossimo orario palindromo è `10:01` e non `06:60`?

### P11.35

**Triangoli a destra.** Riprendi i triangoli di P11.27 allineandoli a destra. Qui gli spazi **sono** caratteri e vanno stampati con un ciclo: per ogni riga un primo ciclo stampa gli spazi e un secondo gli asterischi. Prima di scrivere il codice, per `N = 4` compila una tabella con una riga per ogni riga della figura e due colonne (quanti spazi, quanti asterischi) e trova la formula che le lega al numero della riga `i`.

**Input:** `N` da 1 a 20 (da validare).

**Output:** i due triangoli, ciascuno con il proprio titolo.

```text
Altezza N (da 1 a 20): 4

1) Crescente
   *
  **
 ***
****

2) Decrescente
****
 ***
  **
   *
```

*Sfida:* stampa i quattro triangoli (due a sinistra e due a destra) **affiancati**, con un solo gruppo di cicli annidati: per ogni riga servono quattro cicli interni.

### P11.36

**Fattori primi distinti.** Leggi un intero `N` maggiore di 1 e stampa i suoi fattori primi, **ciascuno una sola volta**, separati da virgole. Non serve verificare che un divisore sia primo: se provi i divisori in ordine crescente (2, 3, 4, …) e, appena uno divide `N`, lo stampi e dividi `N` per quel divisore finché si può, i divisori composti non arrivano mai a dividere ciò che resta. Perché?

**Input:** `N` maggiore di 1 (da validare).

**Output:** una riga.

```text
Inserisci N (> 1): 1
Valore non valido.
Inserisci N (> 1): 60
Fattori primi: 2, 3, 5
```

Verifica con `10` (risultato `2, 5`), con `97` (`97`) e con `64` (`2`). *Sfida:* `1000000007` è un numero primo: il programma prova circa un miliardo di divisori e impiega qualche secondo. Limita il ciclo con la condizione `d * d <= n` (ricordati di stampare ciò che resta se è maggiore di 1) e conta le iterazioni nei due casi.

### P11.37

**Piramide piena e vuota.** Leggi un intero positivo `N` (l'altezza) e stampa una piramide centrata di asterischi, prima piena e poi vuota (solo i bordi laterali e la base). Prima di scrivere il codice, compila una tabella con una riga per ogni riga della figura (per `N = 4`) e due colonne: quanti spazi a sinistra, quanti asterischi. Quale formula lega questi numeri al numero della riga `i`?

**Input:** `N` da 1 a 30 (da validare).

**Output:** le due piramidi, ciascuna con il suo titolo.

```text
Altezza N (da 1 a 30): 4

Piramide piena:
   *
  ***
 *****
*******

Piramide vuota:
   *
  * *
 *   *
*******
```

Verifica anche `N = 1` e `N = 2`: nella piramide vuota la riga di base va stampata tutta, mentre la prima riga ha un solo asterisco.

### P11.38

**Da esadecimale a decimale.** Un tecnico di rete legge un indirizzo come sequenza di cifre esadecimali, digitate come caratteri e terminate dall'a capo. Con `getchar` leggi un carattere alla volta e costruisci il valore decimale, secondo la regola `numero = numero * 16 + valore`, dove `valore` è quello della cifra (`'0'`–`'9'` valgono 0–9, `'A'`–`'F'` e `'a'`–`'f'` valgono 10–15). Il programma deve accettare sia le lettere maiuscole sia le minuscole.

**Input:** una sequenza di cifre esadecimali, terminata dall'a capo.

**Output:** il valore decimale, oppure un messaggio di errore.

```text
Numero esadecimale: 1F4
Valore decimale: 500
```

Verifica `ff` (risultato 255), `FA0` (4000) e `7FFFFFFF` (2147483647). Se compare un carattere che non è una cifra esadecimale (per esempio `1g4`) il programma stampa `Carattere non valido: 'g'`; se si preme subito Invio stampa `Nessuna cifra`; con più di 16 cifre stampa `Numero troppo grande`. Perché l'accumulatore è un `unsigned long long`? Quante cifre esadecimali possono entrarci al massimo?

### P11.39

**Fattorizzazione con esponenti.** Leggi un intero `N` maggiore di 1 e stampa la scomposizione in fattori primi, mostrando per ciascun fattore il suo esponente (anche quando vale 1).

**Input:** `N` maggiore di 1 (da validare).

**Output:** una riga.

```text
Inserisci N (> 1): 60
60 = 2^2 * 3^1 * 5^1
```

Verifica con `97` (risultato `97 = 97^1`), con `64` (`64 = 2^6`) e con `360` (`360 = 2^3 * 3^2 * 5^1`). Quale variabile fa da contatore dell'esponente e quando va azzerata? Quale flag ti serve per scrivere `*` solo tra un fattore e l'altro?

### P11.40

**Numeri primi gemelli.** Due numeri primi sono *gemelli* se la loro differenza è 2 (come 11 e 13). Leggi un limite `N` e stampa tutte le coppie di primi gemelli in cui **entrambi** i numeri sono minori di `N`, poi quante sono.

**Input:** `N` maggiore di 3 (da validare).

**Output:** una coppia per riga e il totale.

```text
Inserisci il limite N (> 3): 3
Valore non valido.
Inserisci il limite N (> 3): 20
Coppie di primi gemelli minori di 20:
(3, 5)
(5, 7)
(11, 13)
(17, 19)
Totale coppie trovate: 4
```

Verifica che per `N = 100` le coppie siano 8. Quanto codice hai scritto **due volte** (il controllo di primalità per `p` e per `p + 2`)? Annotalo: nel Capitolo 13 lo scriverai una volta sola.

### P11.41

**Numeri di Armstrong.** Un numero di `k` cifre è di Armstrong se è uguale alla somma delle sue cifre, ciascuna elevata alla potenza `k` (per esempio $153 = 1^3 + 5^3 + 3^3$). Leggi un limite `N` e stampa tutti i numeri di Armstrong minori di `N`, separati da virgole. La potenza si calcola con un ciclo (senza `math.h`): hai tre livelli di cicli, uno dentro l'altro.

**Input:** `N` da 1 a 1 000 000 (da validare).

**Output:** una riga di elenco.

```text
Inserisci il limite N (da 1 a 1000000): 1000
Numeri di Armstrong minori di 1000:
1, 2, 3, 4, 5, 6, 7, 8, 9, 153, 370, 371, 407
```

Con `N = 10000` compaiono altri tre numeri; con `N = 1000000` sono venti in tutto. Quali sono i tre cicli annidati e che cosa fa ciascuno? Perché `N` è limitato a 1 000 000? Che cosa potrebbe andare storto con numeri più grandi (Capitolo 8)?

### P11.42

**Rombo pieno e vuoto.** Leggi un intero **positivo e dispari** `N` (l'altezza totale del rombo) e stampa un rombo di asterischi, prima pieno e poi vuoto (solo il contorno). Il vincolo «dispari» si impone con il `do … while` della validazione.

**Input:** `N` dispari da 1 a 39 (da validare).

**Output:** i due rombi, ciascuno con il suo titolo.

```text
Altezza N (dispari, da 1 a 39): 4
Valore non valido.
Altezza N (dispari, da 1 a 39): 5

Rombo pieno:
  *
 ***
*****
 ***
  *

Rombo vuoto:
  *
 * *
*   *
 * *
  *
```

Suggerimento: per ogni riga `i` calcola quanto dista dalla riga centrale e scrivi spazi e asterischi in funzione di quella distanza, così la metà superiore e quella inferiore usano lo stesso codice. Verifica anche `N = 1` e `N = 3`.

### P11.43

**Clessidra piena e vuota.** Leggi un intero positivo e dispari `N` (l'altezza totale) e stampa una clessidra di asterischi, prima piena e poi vuota (solo il contorno). Confronta la struttura del programma con quella del rombo: quali parti sono uguali? quali si invertono?

**Input:** `N` dispari da 1 a 39 (da validare).

**Output:** le due clessidre, ciascuna con il suo titolo.

```text
Altezza N (dispari, da 1 a 39): 5

Clessidra piena:
*****
 ***
  *
 ***
*****

Clessidra vuota:
*****
 * *
  *
 * *
*****
```

Verifica con `N = 1` (un solo asterisco) e con `N = 7`.

### P11.44

**Numeri amici.** Due numeri interi positivi diversi `A` e `B` sono *amici* se la somma dei divisori propri di `A` è uguale a `B` **e**, contemporaneamente, la somma dei divisori propri di `B` è uguale ad `A`. Leggi due numeri, stampa le due somme e dì se sono amici. I due numeri devono essere diversi: perché? (Che cosa succede con `6` e `6`?)

**Input:** `A` e `B` interi positivi e diversi (da validare).

**Output:** tre righe.

```text
Inserisci A: 220
Inserisci B: 284
Somma divisori propri di 220 = 284
Somma divisori propri di 284 = 220
220 e 284 sono numeri amici!
```

Con `220` e `285` il programma stampa un messaggio con la parola `NON` (somma dei divisori di 285: 195).

*Sfida:* dato un limite `N`, stampa tutte le coppie di numeri amici `(A, B)` con `A < B < N`, ciascuna una sola volta. Per `N = 3000` sono `(220, 284)`, `(1184, 1210)` e `(2620, 2924)`; con `N = 10000` ce ne sono due in più. Come cresce il tempo di esecuzione quando `N` raddoppia?

### P11.45 · [LAB]

**Statistiche su una sequenza.** Un sensore trasmette una sequenza di numeri interi di lunghezza arbitraria, terminata dal valore sentinella `0` (che non fa parte dei dati e **non va incluso nei conteggi**). Alla fine il programma stampa un riepilogo con: quanti numeri sono stati inseriti; quanti positivi e quanti negativi; quanti pari e quanti dispari; quanti multipli di 3; quanti numeri primi; quanti quadrati perfetti (verificali con un ciclo, senza `math.h`); il valore massimo e il minimo; quante volte un numero è uguale a quello immediatamente precedente. Se la sequenza è vuota (l'utente digita subito `0`) il programma stampa `Sequenza vuota.`

I valori accettati vanno da −1 000 000 a 1 000 000: un valore fuori da questo intervallo viene rifiutato con un messaggio e **non** entra nella sequenza.

**Input:** una sequenza di interi terminata da `0`.

**Output:** il riepilogo nel formato dell'esempio.

```text
Inserisci una sequenza di interi (0 per terminare):
4 -3 9 9 7 -6 12 0

--- Riepilogo sequenza ---
Numeri inseriti: 7
Positivi: 5 | Negativi: 2
Pari: 3 | Dispari: 4
Multipli di 3: 5
Numeri primi: 1
Quadrati perfetti: 3
Massimo: 12 | Minimo: -6
Valori consecutivi uguali: 1
```

1. Prima di scrivere il codice elenca tutte le variabili con il loro **ruolo** (contatore, accumulatore, flag, temporanea) e il valore iniziale.
2. Con un numero negativo, `n % 2` può valere `-1` (Capitolo 9): quale confronto devi usare per riconoscere i dispari? Dove inizializzi massimo e minimo, e perché non a 0?
3. Provala con almeno cinque sequenze: una vuota; una di soli numeri negativi; una con un solo numero; una con tanti valori uguali di seguito; una con un valore fuori dominio.
4. Quale schema hai scelto per la lettura con sentinella: la doppia lettura (una prima del ciclo e una alla fine del corpo) oppure un ciclo infinito con `break`? Motiva la scelta in un commento.

### P11.46 · [LAB]

**Programma a menu.** Realizza un programma che mostra un menu e, finché l'utente non sceglie `0`, esegue l'operazione richiesta e poi ripropone il menu. La struttura è un `do … while` per la ripetizione e uno `switch` per la scelta. Le quattro operazioni riprendono altrettanti problemi di questa sezione, con i loro controlli sui dati: **1** Fattorizzazione con esponenti (P11.39), **2** Fibonacci a limite (P11.24, senza il conteggio dei termini), **3** Primi nell'intervallo (P11.28, senza il totale), **4** Rombo pieno (P11.42). Una scelta diversa da quelle del menu stampa `Scelta non valida.` e il menu viene riproposto.

**Input:** la scelta del menu e, di volta in volta, i dati dell'operazione scelta.

**Output:** il menu e il risultato di ogni operazione, come nell'esempio.

```text
=== MENU ===
1. Fattorizzazione
2. Fibonacci
3. Primi nell'intervallo
4. Rombo
0. Esci
Scelta: 1
Inserisci N (> 1): 60
60 = 2^2 * 3^1 * 5^1

=== MENU ===
1. Fattorizzazione
2. Fibonacci
3. Primi nell'intervallo
4. Rombo
0. Esci
Scelta: 4
Altezza N (dispari, da 1 a 39): 3
 *
***
 *

=== MENU ===
1. Fattorizzazione
2. Fibonacci
3. Primi nell'intervallo
4. Rombo
0. Esci
Scelta: 7
Scelta non valida.

=== MENU ===
1. Fattorizzazione
2. Fibonacci
3. Primi nell'intervallo
4. Rombo
0. Esci
Scelta: 0
Arrivederci
```

1. Dichiara **tutte** le variabili all'inizio di `main`, senza metterne di nuove dentro i `case`. Quante te ne servono? Quali puoi riutilizzare tra un'operazione e l'altra, e quali no?
2. Verifica che dopo ogni operazione il menu ricompaia e che `0` chiuda il programma anche se è la prima scelta.
3. Conta le righe di `main` e quante volte compare la lettura validata di un intero. Che cosa ti suggerisce questo sul Capitolo 13?
4. Questo menu sarà lo scheletro del tuo **progetto personale**: nei prossimi capitoli le voci chiameranno funzioni e lavoreranno su array, strutture e file.

*I Problemi da P11.47 a P11.54 usano anche gli operatori composti, il ternario e i bit a bit (sezione 9.6): le regole di lavoro valgono anche qui, quindi i dati fuori dominio (per esempio un byte maggiore di 255 o un numero di clienti nullo) vanno rifiutati con un `do … while`. Le righe dei risultati hanno il formato degli esempi.*

### P11.47 · [CARTA]

**Trace table con i composti.** Costruisci la trace table (colonne `i`, `x`) del ciclo seguente, riga per riga, e scrivi il valore finale di `x`:

```c
int x = 1, i;

for (i = 1; i <= 5; i++) {
    x *= 2;
    x -= i;
    x %= 7;
}
```

Ad `i = 3` il valore di `x` diventa negativo: perché il resto della divisione per 7 non è mai maggiore di 6 ma qui può essere negativo? Verifica poi con un programma che stampa `i` e `x` a ogni giro.

### P11.48

**Il bilancio del chiosco.** Un chiosco registra ogni movimento di cassa: un numero positivo è un'entrata, un numero negativo è un'uscita, e lo `0` chiude la giornata. Leggi la sequenza e stampa il saldo (accumulatore con `+=`), l'entrata più alta e l'uscita più alta (in valore positivo), aggiornando i massimi con l'operatore condizionale. Se non ci sono entrate o uscite il valore corrispondente è 0.

**Input:** una sequenza di interi terminata da `0`.

**Output:** tre righe come nell'esempio.

```text
INPUT
120 -45 80 -200 15 0
OUTPUT
Saldo: -30 EUR
Entrata maggiore: 120 EUR
Uscita maggiore: 200 EUR
```

Prova anche con `0` e con `50 50 0`. Perché lo `0` non va elaborato? Come cambia il programma se i movimenti possono valere 0 e serve un'altra sentinella?

### P11.49

**Quanti bit servono?** Un'anagrafica deve dare a ogni cliente un identificativo numerico binario. Leggi il numero `M` di clienti (da 1 a 2 147 483 648) e trova il **più piccolo `k`** tale che `1 << k` sia maggiore o uguale a `M`: con `k` bit si rappresentano 2^`k` valori. Prima stampa la tabella delle potenze di 2 da 2^0 fino a 2^`k`, poi quanti bit servono.

**Input:** un intero senza segno `M`.

**Output:** una riga per potenza e la riga finale.

```text
INPUT
100
OUTPUT
2^0 = 1
2^1 = 2
2^2 = 4
2^3 = 8
2^4 = 16
2^5 = 32
2^6 = 64
2^7 = 128
Servono 7 bit: 128 combinazioni per 100 valori
```

Prova con `1`, `256` e `257`. Perché non è corretto usare un `int` per i valori più grandi (oltre 2³⁰)? Che cosa succede a `1 << 32` e perché il programma limita `M`?

### P11.50

**Contare i bit a 1.** Leggi un intero senza segno e conta quanti dei suoi 32 bit valgono 1 e quanti 0. Il conteggio dei bit a 1 si chiama *peso di Hamming* ed è la base dei controlli di parità e della compressione. Esamina il bit meno significativo con una maschera e poi sposta il numero a destra, finché non resta zero.

**Input:** un intero senza segno.

**Output:** due righe.

```text
INPUT
13
OUTPUT
Bit a 1: 3
Bit a 0: 29
```

Prova con `0`, `255`, `1024` e `4294967295`. Quante volte gira il ciclo con `1024`? E con `0`? Perché il ciclo non può essere un `for` da 0 a 31 se si vuole fermarlo appena non restano bit a 1?

### P11.51

**L'indirizzo IP in binario.** Leggi un indirizzo IPv4 (quattro numeri da 0 a 255) e stampalo in binario, otto cifre per ciascun numero, con un punto tra un byte e l'altro. Costruisci un unico numero a 32 bit con gli scorrimenti e poi estrai i quattro byte con due cicli annidati (uno sui byte, uno sui bit), senza array.

**Input:** `a b c d`, separati da spazio.

**Output:** una riga.

```text
INPUT
192 168 1 77
OUTPUT
11000000.10101000.00000001.01001101
```

Prova con `10 0 0 1` e con `255 255 255 0`. Come cambia il programma se si vuole stampare la maschera di rete a partire dalla lunghezza del prefisso (`/24`)? Perché i due cicli si fermano su `i >= 0` e il tipo di `i` deve essere `int`?

### P11.52

**La distanza di Hamming.** Due parole di codice a 8 bit si dicono lontane tanto quanti sono i bit in cui differiscono. Leggi due numeri da 0 a 255, stampali in binario a 8 bit, stampa il loro XOR (che ha un bit a 1 dove i numeri sono diversi) e conta i bit a 1 dell'XOR: è la **distanza di Hamming**.

**Input:** due interi, separati da spazio.

**Output:** quattro righe come nell'esempio.

```text
INPUT
181 200
OUTPUT
A:   10110101
B:   11001000
XOR: 01111101
Distanza di Hamming: 6
```

Prova con `5 5` e con `0 255`. Un codice che ammette solo parole a distanza minima 3 riesce a correggere un errore su un singolo bit: perché? E a scoprirne quanti?

### P11.53

**Il byte capovolto.** Una linea seriale invia i bit del byte a partire dal meno significativo, ma il ricevitore si aspetta il più significativo per primo. Leggi un byte e costruisci il numero che ha i **bit in ordine inverso**: a ogni giro del ciclo sposta a sinistra il risultato e aggiungi in fondo il bit meno significativo del byte, poi sposta il byte a destra (`<<=`, `>>=`, `|`). Stampa il byte originale e quello invertito in binario a 8 bit e in decimale.

**Input:** un intero da 0 a 255.

**Output:** due righe come nell'esempio.

```text
INPUT
13
OUTPUT
Originale: 00001101 = 13
Invertito: 10110000 = 176
```

Prova con `1`, `255`, `129` e `0`. Quali numeri coincidono con il proprio capovolto (palindromi binari)? Che cosa cambia se, invece di capovolgere un byte, si capovolge un numero a 32 bit?

### P11.54 · [LAB]

**La cifratura XOR.** Un app di messaggi cifra il testo applicando lo XOR tra ogni carattere e una chiave da 0 a 255. Scrivi **due programmi**. Il programma `cifra` legge la chiave e poi una riga di testo, e stampa il codice esadecimale di ogni carattere cifrato (due cifre maiuscole, ciascuna seguita da uno spazio). Il programma `decifra` legge la chiave e poi i codici esadecimali fino alla fine dell'input (la condizione del ciclo è il valore restituito da `scanf`) e stampa il testo originale.

**Input di `cifra`:** la chiave su una riga e il testo sulla riga seguente.

**Output di `cifra`:** una riga di codici.

```text
INPUT
90
Ciao
OUTPUT
19 33 3B 35
```

**Input di `decifra`:** la chiave su una riga e i codici sulla riga seguente.

```text
INPUT
90
19 33 3B 35
OUTPUT
Ciao
```

Prova con la chiave `255` e il testo `FitRun 5km`. Perché per decifrare si usa la stessa chiave e la stessa operazione? Che cosa succede con la chiave `0`? Che cosa rende questo cifrario facile da violare, e come si romperebbe con un ciclo che prova tutte le 256 chiavi?

## Quesiti di verifica

*Scrivi che cosa pensi che stampi, poi esegui e, se il risultato è diverso, cerca di capire **perché**.*

### Q11.13 · Completa

*Banca di parole:* `for`, `while`, `do … while`, sentinella, flag, `break`, `continue`, validazione, almeno una.

Se il numero di ripetizioni è noto prima di iniziare si sceglie un ciclo ____ (1). Se il corpo deve essere eseguito ____ (2) volta, come nella ____ (3) dell'input, si sceglie il ____ (4). Un valore speciale che segnala la fine dei dati si chiama ____ (5); l'istruzione che termina subito il ciclo che la contiene è ____ (6), quella che salta solo all'iterazione successiva è ____ (7).

### Q11.14 · Completa

*Banca di parole:* `%`, `/`, `*`, `n > 0`, `n < 0`, `do … while`, `while`, `for`, destra, sinistra.

Per ottenere l'ultima cifra di un intero `n` si scrive `n ____ (1) 10`; per eliminarla si scrive `n = n ____ (2) 10`. Ripetendo le due operazioni si scorrono le cifre da ____ (3) verso ____ (4). Il ciclo che conta le cifre di un numero, valido anche per 0, è un ____ (5) con condizione `____ (6)`.

### Q11.15 · Completa

*Banca di parole:* esterno, interno, riga, colonna, per intero, una volta, `'\n'`, `' '`.

In un disegno il ciclo ____ (1) scorre le righe e il ciclo ____ (2) scorre le colonne. Per ogni iterazione del ciclo esterno, il ciclo interno viene eseguito ____ (3). L'a capo `____ (4)` si stampa alla fine di ogni ____ (5). Per allineare una figura a destra si stampano prima tanti caratteri `____ (6)` quanti ne servono.

### Q11.16 · Cosa stampa

```c
int i = 1, s = 0;
while (i < 100) {
    s += i;
    i *= 3;
}
printf("%d %d\n", s, i);
```

### Q11.17 · Cosa stampa

```c
int i, j;
for (i = 1; i <= 3; i++) {
    for (j = 1; j <= 3; j++) {
        if (j == 2) {
            continue;
        }
        if (i == 2) {
            break;
        }
        printf("%d%d ", i, j);
    }
}
printf("\n");
```

Perché per `i = 2` non viene stampato nulla? Il `break` ferma tutto il programma o solo un ciclo?

### Q11.18 · Cosa stampa

```c
int n = 10;
do {
    printf("%d ", n);
    n -= 4;
} while (n > 10);
printf("| %d\n", n);
```

Quante volte è stato eseguito il corpo? Con un `while` al posto del `do … while`, l'output sarebbe lo stesso?

### Q11.19 · Cosa stampa

```c
int n = 70520, cifre = 0, zeri = 0;
while (n > 0) {
    if (n % 10 == 0) {
        zeri++;
    }
    cifre++;
    n /= 10;
}
printf("%d %d\n", cifre, zeri);
```

### Q11.20 · Cosa stampa

```c
int i, j;
for (i = 1; i <= 4; i++) {
    for (j = 1; j <= 4; j++) {
        if (j == i || j == 5 - i) {
            putchar('X');
        } else {
            putchar('.');
        }
    }
    putchar('\n');
}
```

Disegna la figura riga per riga. Per quali coppie `(i, j)` viene stampata una `X`?

### Q11.21 · Cosa stampa

```c
int a = 84, b = 36, r, passi = 0;
while (b != 0) {
    r = a % b;
    a = b;
    b = r;
    passi++;
}
printf("%d %d\n", a, passi);
```

Che cosa calcola questo frammento? Come si chiama l'algoritmo?

### Q11.22 · Cosa stampa

```c
int n = 35, d = 2, trovato = 0;
while (d * d <= n && !trovato) {
    if (n % d == 0) {
        trovato = 1;
    } else {
        d++;
    }
}
printf("%d %d\n", trovato, d);
```

Perché la condizione del ciclo contiene `!trovato`? Quale vantaggio dà rispetto a un ciclo che prova sempre tutti i divisori fino alla radice?

### Q11.23 · Rispondi in una frase

In quali casi si sceglie un `do … while` invece di un `while`?

**Parole da usare:** almeno una volta · validazione · condizione · dopo

### Q11.24 · Rispondi in una frase

Perché, leggendo dati fino a una sentinella, il valore sentinella non va né elaborato né contato, e come si dispongono di conseguenza le letture rispetto al ciclo?

**Parole da usare:** sentinella · prima del ciclo · fine del corpo · elaborato

### Q11.25 · Completa

*Banca di parole:* `!=`, `==`, `&`, `|`, `>>=`, `<<=`, `%`.

Il ciclo conta i bit a 1 di `n`: `while (n ____ (1) 0) { uni += n ____ (2) 1; n ____ (3) 1; }`. L'operatore (2) si chiama ____ e isola il bit meno significativo; l'operatore (3) sposta tutti i bit di una posizione a destra.

### Q11.26 · Cosa stampa

```c
unsigned int x = 180;
int n = 0, k = 0;

while (x != 0) {
    n += x & 1;
    x >>= 1;
    k++;
}
printf("%d %d\n", n, k);
```

Che cosa rappresentano `n` e `k`?

### Q11.27 · Cosa stampa

```c
unsigned int p = 1;
int i;

for (i = 0; i < 5; i++) {
    p <<= 1;
    putchar(i % 2 == 0 ? '#' : '-');
}
printf(" %u\n", p);
```

### Q11.28 · Rispondi in una frase

Perché il ciclo `for (unsigned int i = 31; i >= 0; i--)` non termina mai, e come si corregge?

**Parole da usare:** `unsigned` · mai negativo · infinito · `int`
