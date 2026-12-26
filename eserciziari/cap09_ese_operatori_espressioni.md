# ESERCIZIARIO DI INFORMATICA — Operatori ed espressioni

**Indirizzo:** ITIS Informatica e Telecomunicazioni · **Classe:** Terza (3ª) · **Capitolo:** 9 Operatori ed espressioni

*Palestra di lavoro: controlla sempre i risultati eseguendo il codice e, se qualcosa non torna, cerca di capire **perché** prima di passare oltre.*

## Regole di lavoro

* Compila con `gcc -Wall -Wextra -std=c11 -D__USE_MINGW_ANSI_STDIO nome.c -o nome.exe`: **zero avvisi**.
* Nessun messaggio di richiesta: leggi con `scanf` nell'ordine indicato e stampa **esattamente** il formato richiesto.
* Capitolo 9: solo espressioni (niente `if` né cicli). Capitolo 10: `if`, `else`, `switch`, `? :`, niente cicli.
* Negli esercizi sull'*overflow* conta osservare **che cosa succede davvero** quando un tipo non basta più, non ottenere un valore "giusto".
* Nei problemi sui **bit a bit** (P9.13–P9.19 e P9.22–P9.24) usa tipi `unsigned` e metti sempre le parentesi: i confronti hanno la precedenza su `&`, `^` e `|`.

---

# CAPITOLO 9 — Operatori ed espressioni

## Sezione A — Problemi

### P9.01 · [CARTA]

**Precedenza a mano.** Con `a = 4, b = 9, c = 2, d = 6`, calcola a mano, mostrando i passaggi:

1. `a + b * c - d`
2. `(a + b) * (c - d)`
3. `a * c % d + b`
4. `b / c + a % c`
5. `a + b / c * d`

Verifica poi ciascuna con un programma che stampa i cinque risultati.

### P9.02

**Il punteggio di un quiz.** In un quiz ogni risposta esatta vale `+10` punti, ogni risposta sbagliata `-5`, e si parte da 0. Leggi il numero di risposte esatte e sbagliate e calcola il punteggio finale usando **solo operatori composti** (`+=`, `-=`), aggiornando il punteggio una riga per ciascun dato (non con una formula diretta).

**Input:** risposte esatte e sbagliate, separate da spazio.

**Output:** una riga con il punteggio finale.

```text
INPUT
12 3
OUTPUT
Punteggio: 105
```

Che cosa succede al punteggio se le risposte sbagliate sono più del doppio delle esatte?

### P9.03

**Tre errori.** Il frammento seguente contiene tre errori (uno per riga). Individuali **senza compilare**, poi verifica.

```c
int a = 5, b = 2, c;
c = a / b
printf("%d\n", c);
c = a % b * 10
printf("%d\n", c)
```

### P9.04 · [CARTA]

**I cinque usi del resto.** Per ciascuna situazione scrivi l'espressione C che la risolve, usando `%` e, se serve, `/`.

1. Un numero `n` è multiplo di 7?
2. Le ultime due cifre di un codice a 6 cifre `codice`.
3. Un contatore `tot` che deve restare sempre tra 0 e 23 (ore del giorno), qualunque valore assuma.
4. Una stampante che deve avvisare ogni 500 pagine stampate (`pagine`).
5. La colonna (da 0 a `C`-1) della casella numero `k` in una griglia con `C` colonne.

### P9.05

**Il forno a microonde.** Il display di un forno mostra il tempo restante in minuti e secondi. Leggi un numero intero di secondi e stampa minuti e secondi separatamente, poi lo stesso tempo convertito in decimi di minuto con un decimale.

**Input:** un intero (secondi).

**Output:** tre righe nel formato dell'esempio.

```text
INPUT
125
OUTPUT
Minuti: 2
Secondi: 5
In minuti: 2.1
```

Verifica anche con `59` e con `600`. Quale espressione useresti per impedire che il forno accetti più di 99 minuti e 59 secondi?

### P9.06 · [CARTA]

**Prefisso e postfisso.** Con `int x = 8;`, prevedi il valore di ciascuna espressione e il valore di `x` **dopo** averla valutata (ripartendo ogni volta da `x = 8`):

1. `x++  + 2`
2. `++x  + 2`
3. `x-- + x`
4. `--x  - --x` *(non eseguire questa: spiega solo perché non ha un valore garantito)*

Verifica le prime tre con un programma.

### P9.07

**Sconto in un negozio online.** Leggi il prezzo di un articolo (con decimali) e la percentuale di sconto (intera). Stampa lo sconto in euro e il prezzo finale, entrambi con due decimali.

**Input:** prezzo e percentuale, separati da spazio.

**Output:** due righe come nell'esempio.

```text
INPUT
49.90 20
OUTPUT
Sconto:  9.98
Prezzo finale: 39.92
```

Un compagno ha scritto `sconto = prezzo * percentuale / 100;` con `percentuale` di tipo `int`: con quali valori di prova il suo programma dà un risultato comunque corretto, e con quali no? (Suggerimento: dipende dal tipo di `prezzo`.)

### P9.08 · [CARTA]

**L'allarme dell'officina.** Un allarme suona se: il sensore di fumo è attivo **oppure** (la porta è aperta **e** non è orario di lavoro). Scrivi un'unica espressione C che valga 1 se l'allarme deve suonare. Poi scrivi, con le leggi di De Morgan, la condizione per cui l'allarme **non** suona.

### P9.09

**La media sicura.** Leggi tre voti; se sono tutti e tre uguali a `-1` (nessun voto inserito) la media non si può calcolare. Scrivi **una sola espressione logica** che valga vero se almeno un voto è stato inserito, e usala per decidere, con l'operatore `&&` in cortocircuito, se calcolare `(v1 + v2 + v3) / 3.0` oppure stampare un valore convenzionale. *(Non usare `if`: costruisci l'espressione con `? :` o lascia il calcolo della media come unica riga, spiegando perché il cortocircuito la rende sicura solo se scritta nell'ordine giusto.)*

### P9.10 · [CARTA]

**Il parcheggio riservato.** Un posto è riservato se il veicolo è elettrico **oppure** se chi guida ha il pass disabili **e** non ci sono altri veicoli con pass disabili già parcheggiati. Scrivi la condizione C, poi la sua negazione con le leggi di De Morgan: "il posto NON è riservato per questo veicolo".

### P9.11

**Il fattoriale che esplode.** Scrivi un'unica istruzione che calcola 10! moltiplicando dieci costanti (`1 * 2 * 3 * ... * 10`), memorizzando il risultato in un `int`, e stampalo.

1. Verifica che il risultato sia 3628800.
2. Estendi l'espressione fino a 13! (tredici fattori). Confronta il valore stampato con il valore vero (puoi calcolarlo con una calcolatrice): 6 227 020 800. Che cosa osservi?
3. Il Capitolo 8 distingue overflow su tipi con segno (comportamento non garantito) e senza segno (garantito, "riparte da zero"). Riscrivi l'espressione con un `unsigned long long` e verifica che ora il risultato sia quello vero.
4. Qual è il più grande N per cui N! entra ancora in un `int`? (Puoi scoprirlo per tentativi, un fattore alla volta.)

### P9.12 · [LAB]

**Il conto del ristorante.** Un tavolo ha consumato un certo importo; va diviso tra un numero di persone, aggiungendo una mancia in percentuale, e il resto va arrotondato ai 50 centesimi per comodità del pagamento in contanti. Progetta tu i dati di input e le espressioni necessarie (niente `if` né cicli), documentando nei commenti ogni scelta di tipo e ogni cast. Prova con almeno tre casi, incluso uno in cui la divisione tra persone non è esatta.

### P9.13 · [CARTA]

**I bit a mano.** Con `unsigned char a = 44, b = 107;`, scrivi i due numeri in binario a 8 bit e calcola, bit per bit e poi in decimale:

1. `a & b`
2. `a | b`
3. `a ^ b`
4. `(unsigned char)~a`
5. `(unsigned char)(a << 2)`
6. `a >> 3`

Verifica poi i risultati con un programma. Che cosa succede ai bit che escono dal byte nel punto 5? Che valore avrebbe `~a` senza il cast, e perché?

### P9.14

**Gli interruttori della serra.** Le otto lampade di una serra sono controllate da un solo numero `stato` da 0 a 255: il bit `i` (da 0 a 7, partendo da destra) vale 1 se la lampada `i` è accesa. Leggi lo stato e il numero di una lampada e stampa: se la lampada è accesa (1) o spenta (0), e il nuovo stato che si ottiene accendendola, spegnendola e invertendola. Niente `if`.

**Input:** `stato` e `i`, separati da spazio.

**Output:** quattro righe nel formato dell'esempio.

```text
INPUT
37 3
OUTPUT
Acceso: 0
Dopo accendi: 45
Dopo spegni: 37
Dopo inverti: 45
```

Provalo anche con `0 7` e con `255 0`. Perché per accendere e spegnere si usano operatori diversi? Che cosa succede se `i` vale 8?

### P9.15

**Il colore di un pixel.** Un'immagine digitale memorizza il colore di ogni pixel in un unico numero a 24 bit: gli 8 bit più alti sono il rosso, i successivi 8 il verde, gli ultimi 8 il blu (il colore `FF8040` in esadecimale ha rosso `FF`, verde `80`, blu `40`). Leggi un colore in **esadecimale** (con `%x`) e stampa le tre componenti in decimale, il colore senza la componente verde e il colore **negativo** (ogni componente `c` diventa `255 - c`). I colori si stampano con sei cifre esadecimali maiuscole (`%06X`).

**Input:** un colore in esadecimale.

**Output:** cinque righe come nell'esempio.

```text
INPUT
FF8040
OUTPUT
Rosso: 255
Verde: 128
Blu: 64
Senza verde: FF0040
Negativo: 007FBF
```

Provalo anche con `000000` e con `FFFFFF`. *Suggerimento: il negativo si ottiene con un solo operatore e una sola maschera.*

### P9.16

**Maschera, rete e broadcast.** Un indirizzo IPv4 è dato da quattro numeri (da 0 a 255) seguiti dalla lunghezza `n` del prefisso di rete (da 1 a 32), cioè dal numero di bit a 1 all'inizio della maschera. Leggi i cinque valori e stampa la maschera, l'indirizzo di **rete** (tutti i bit di host a 0), l'indirizzo di **broadcast** (tutti i bit di host a 1) e il numero di host utilizzabili, cioè `2^(32-n) - 2`, calcolato con le maschere e non con la potenza.

**Input:** `a b c d n`, separati da spazio.

**Output:** quattro righe come nell'esempio.

```text
INPUT
192 168 1 77 24
OUTPUT
Maschera: 255.255.255.0
Rete: 192.168.1.0
Broadcast: 192.168.1.255
Host: 254
```

Provalo anche con `10 20 30 40 12` (risultati attesi: `255.240.0.0`, `10.16.0.0`, `10.31.255.255`, `1048574`) e con `172 16 5 9 30` (`255.255.255.252`, `172.16.5.8`, `172.16.5.11`, `2`). *Se scrivi tre volte la stessa riga di conversione "numero → quattro byte", prendine nota: è il motivo per cui arrivano le funzioni.* Che cosa succede con `n = 32`? E con `n = 0`, o con `n = 33`? Perché il programma non ha controlli sull'input e che cosa servirebbe per aggiungerli?

### P9.17 · [LAB]

**La data compressa.** Un vecchio file system memorizzava la data di un file in soli 16 bit: 7 bit per l'anno (contato a partire dal 1980), 4 bit per il mese e 5 bit per il giorno, in quest'ordine, dal bit più alto al più basso. Scrivi un programma che legge giorno, mese e anno, **comprime** la data in un unico numero, lo stampa e poi lo **decomprime** ristampando giorno, mese e anno (per verificare che il ciclo sia corretto).

**Input:** giorno, mese e anno, separati da spazio.

**Output:** quattro righe come nell'esempio.

```text
INPUT
15 11 2026
OUTPUT
Data compressa: 23919
Giorno: 15
Mese: 11
Anno: 2026
```

Prova con `1 1 1980` (compressa: `33`) e con `31 12 2107` (compressa: `65439`). Disegna lo schema dei 16 bit con le tre zone e scrivi accanto, per ciascun campo, la maschera e lo scorrimento che servono per estrarlo. Quali sono il primo e l'ultimo anno rappresentabili? Che cosa succede con il 1979, con il 2108 o con il mese 13? Documenta nei commenti i casi che il programma non gestisce.

### P9.18 · [CARTA]

**Precedenza dei bit.** Con `unsigned int n = 20, i = 2;` (in binario `n` è `10100`), scrivi le parentesi come le vede il compilatore e calcola, a mano, il valore di ciascuna espressione:

1. `n & 1 << i`
2. `n & 1 << i == 0`
3. `n | 1 << i`
4. `n >> 1 + 1`
5. `n ^ 3 & 1`
6. `~n & 0xF`

Verifica poi con un programma e leggi gli avvisi che dà il compilatore. Nel punto 2 l'autore voleva sapere se il bit `i` di `n` è spento: scrivi l'espressione corretta. Che valore dà con questi dati?

### P9.19

**Pagine di memoria.** Un microcontrollore divide la memoria in pagine da 8 byte. Dato un indirizzo `n`, il numero di pagina è `n / 8` e la posizione nella pagina è `n % 8`. Calcola i due valori **in due modi**: con gli operatori aritmetici e con gli operatori bit a bit (`>>` e `&`). Stampa anche `n * 16` e `n << 4`. Niente `if`.

**Input:** un intero senza segno `n`.

**Output:** tre righe, ciascuna con i due risultati.

```text
INPUT
1234
OUTPUT
Resto per 8: 2 2
Quoziente per 8: 154 154
Per 16: 19744 19744
```

Provalo anche con `7` e con `0`. Con quali valori le due scritture coincidono? Che cosa succede se `n` è un `int` **negativo**, per esempio -5? Perché i bit a bit si usano con tipi `unsigned`?

### P9.20

**Il saldo che cambia.** Un conto corrente cointestato a due persone ha un saldo iniziale in euro (intero). In una giornata si versa una somma, si preleva una somma e si accreditano gli interessi, calcolati con una percentuale intera sul saldo del momento. Infine il saldo si divide a metà tra i due intestatari. Usa **solo operatori composti** (`+=`, `-=`, `/=`) per aggiornare il saldo e stampa il saldo dopo ogni fase.

**Input:** `saldo versamento prelievo interesse`, separati da spazio.

**Output:** quattro righe come nell'esempio.

```text
INPUT
1000 250 400 3
OUTPUT
Dopo il versamento: 1250
Dopo il prelievo: 850
Dopo gli interessi: 875
Quota di ciascun intestatario: 437
```

Provalo anche con `0 100 150 5`. Come si comporta la divisione intera con un saldo negativo? Dove va a finire l'euro che manca nel primo esempio (875 non è divisibile per 2)? Come lo calcoleresti con `%`?

### P9.21 · [CARTA]

**Composti e precedenza.** Con `int x = 10, y = 3;`, esegui in sequenza le istruzioni seguenti e scrivi il valore di `x` dopo ciascuna (e di `y` nell'ultima):

1. `x += y * 2;`
2. `x -= y + 1;`
3. `x *= y - 1;`
4. `x /= y + 1;`
5. `x %= y * 2 + 1;`
6. `y -= x -= 2;`

Quale tra `y * 2` e `x` viene calcolato per primo nel punto 1? Nell'ultimo punto, in quale ordine avvengono i due assegnamenti e perché? Verifica poi con un programma.

### P9.22

**Scambio senza variabile temporanea.** Un robot di un magazzino deve scambiare i valori di due registri `a` e `b` senza usare un terzo registro. Scrivi **due versioni** dello scambio: la prima con lo XOR (`^=`) e la seconda con somma e differenza (`+=`, `-=`). Stampa i due valori dopo ciascun scambio. Usa variabili `unsigned int`.

**Input:** `a b`, separati da spazio.

**Output:** due righe come nell'esempio.

```text
INPUT
12 5
OUTPUT
XOR: 5 12
Somma: 5 12
```

Provalo con `7 7` e con `4000000000 1000000000`: la somma di quest'ultima coppia non entra in un `unsigned int`; perché il risultato è comunque giusto? Spiega perché la versione con lo XOR funziona (scrivi i passaggi sui bit di 12 e 5). Che cosa succederebbe con `int` con segno?

### P9.23

**L'ordine dei byte.** In una rete i numeri a 16 bit viaggiano con il byte più significativo per primo, ma molti processori li memorizzano all'incontrario. Per convertire bisogna scambiare i due byte. Leggi un numero a 16 bit (da 0 a 65535), scambia i due byte con scorrimenti e maschere e stampa il numero originale e quello scambiato, in esadecimale (quattro cifre) e in decimale.

**Input:** un intero senza segno.

**Output:** due righe come nell'esempio.

```text
INPUT
4660
OUTPUT
Originale: 0x1234 = 4660
Scambiato: 0x3412 = 13330
```

Provalo anche con `258`, `256` e `65535`. Di quanti bit si deve spostare ciascun byte? Che cosa succede se il numero in ingresso ha più di 16 bit?

### P9.24 · [LAB]

**Il bit di parità.** Per scoprire gli errori di trasmissione si aggiunge a ogni byte un **bit di parità**: vale 1 se il numero di bit a 1 del byte è dispari e 0 se è pari, così che il byte con la parità abbia sempre un numero **pari** di bit a 1. Il ricevitore ricalcola la parità sul numero ricevuto: se è 1, c'è stato un errore. Senza cicli, la parità di un numero si calcola con `x ^= x >> 4; x ^= x >> 2; x ^= x >> 1;` e poi `x & 1`. Il programma legge un byte e la posizione `k` di un bit da corrompere, e stampa la parità, il numero trasmesso (9 bit: il byte spostato di un posto a sinistra, con la parità nel bit 0), il risultato del controllo sul trasmesso e quello sul ricevuto, dopo aver invertito il bit `k`.

**Input:** `byte k`, separati da spazio.

**Output:** tre righe come nell'esempio.

```text
INPUT
181 3
OUTPUT
Bit di parita: 1
Trasmesso: 363, controllo: 0
Ricevuto: 355, controllo: 1
```

Spiega perché la formula con tre `^=` basta per un byte, ma per il numero a 9 bit serve un passo in più (`x ^= x >> 8`). Che cosa succede se si corrompono **due** bit? Che cosa dimostra questo sui limiti della parità?

## Sezione B — Quesiti di verifica

### Q9.01 · Completa

*Banca di parole:* aritmetici, relazionali, logici, assegnamento, precedenza, associatività, effetto collaterale.

Gli operatori `+ - * / %` sono ____ (1); `== != > <` sono ____ (2); `&& || !` sono ____ (3). La regola che stabilisce quale operatore viene applicato per primo si chiama ____ (4); quella che stabilisce l'ordine tra operatori di pari livello si chiama ____ (5).

### Q9.02 · Completa

*Banca di parole:* `+=`, `-=`, `*=`, `/=`, `%=`, `++`, `--`, `==`.

Per raddoppiare il valore di `n` si scrive `n ____ (1) 2`. Per aggiungere 3 a `tot` si scrive `tot ____ (2) 3`. Per aumentare `i` di 1 si usa ____ (3) oppure `i = i + 1`.

### Q9.03 · Completa

*Banca di parole:* contatore, accumulatore, flag, temporanea, zero, uno, casuale.

Un ____ (1) conta quante volte accade qualcosa; un ____ (2) raccoglie una somma o un prodotto e per i prodotti si inizializza a ____ (3); un ____ (4) ricorda se una condizione si è verificata. Una variabile non inizializzata parte da un valore ____ (5).

### Q9.04 · Cosa stampa

```c
int x = 6;
int a = x++ * 2;
int b = ++x + a;
printf("%d %d %d\n", a, b, x);
```

### Q9.05 · Cosa stampa

```c
int p = 100;
p -= 30;
p *= 2;
p %= 90;
printf("%d\n", p);
```

### Q9.06 · Cosa stampa

```c
int a = 7, b = 0, c = 3;
printf("%d\n", a > 5 && b == 0);
printf("%d\n", a > 5 || c / b > 1);
printf("%d\n", !(a > 5) || !(c > 0));
```

Spiega, per la seconda riga, perché il programma non va in crash nonostante `b` sia 0.

### Q9.07 · Cosa stampa

```c
int n = 9;
printf("%d %d\n", n % 2, n / 2);
printf("%d\n", n % 2 == 0);
printf("%d\n", (n + 1) % 2);
```

### Q9.08 · Rispondi in una frase

Perché `i = i++;` non ha un risultato garantito, mentre `i = i + 1;` sì?

**Parole da usare:** effetto collaterale · ordine · garantito · stesso

### Q9.09 · Rispondi in una frase

Che cosa cambia tra `A && B` scritto in quest'ordine o al contrario, quando la valutazione di `B` può causare un errore (per esempio una divisione per zero)?

**Parole da usare:** cortocircuito · sinistra · prima · sicurezza

### Q9.10 · Rispondi in una frase

Perché il prodotto dei primi 13 numeri interi non si può calcolare in modo affidabile con un `int`?

**Parole da usare:** overflow · tipo · garantito · `unsigned`

### Q9.11 · Completa

*Banca di parole:* bit, byte, AND, OR, XOR, maschera, scorrimento, complemento.

Gli operatori `&`, `|` e `^` lavorano sui singoli ____ (1) degli operandi. Per spegnere un bit si usa l'operatore ____ (2) con una ____ (3) che ha tutti 1 tranne quel bit; per invertirlo si usa lo ____ (4) con una maschera che ha solo quel bit a 1. Spostare a sinistra di `n` posizioni equivale a moltiplicare per 2^`n`: l'operatore `<<` realizza uno ____ (5).

### Q9.12 · Cosa stampa

```c
unsigned char a = 0x3C, b = 0x0F;
printf("%d %d %d\n", a & b, a | b, a ^ b);
printf("%d %d\n", a >> 2, b << 4);
printf("%d\n", (unsigned char)~b);
```

### Q9.13 · Cosa stampa

```c
unsigned int x = 2;
printf("%d\n", x & 4 == 0);
printf("%d\n", (x & 4) == 0);
printf("%d\n", x & 4 != 0);
```

Quali delle tre scritture dà il risultato che ci si aspetta da «il bit 2 di `x` è spento»? Compila con `-Wall` e leggi che cosa dice il compilatore.

### Q9.14 · Completa

*Banca di parole:* `/=`, `%=`, `*=`, `^=`, `<<=`, `|=`, `+=`.

Per dimezzare `n` (intero) si scrive `n ____ (1) 2`; per tenere solo le ultime due cifre decimali di `n` si scrive `n ____ (2) 100`; per invertire il bit 0 di `flag` si scrive `flag ____ (3) 1`; per accendere un bit di `stato` senza toccare gli altri si usa `stato ____ (4) (1u << i)`.

### Q9.15 · Cosa stampa

```c
int a = 5, b = 4;

a *= b + 1;
b -= a % 7;
a %= 4;
printf("%d %d\n", a, b);
printf("%d\n", a += b);
```

### Q9.16 · Cosa stampa

```c
unsigned char a = 0xA5, b = 0x5A;

printf("%d %d\n", a & b, a | b);
printf("%d\n", a ^ 0xFF);
printf("%d %d\n", a >> 4, (a & 0x0F) << 4);
```

### Q9.17 · Rispondi in una frase

Perché in C `x ^ 2` non calcola il quadrato di `x`, e come si ottiene il quadrato?

**Parole da usare:** XOR · potenza · prodotto · `x * x`

### Q9.18 · Rispondi in una frase

In quali casi `x << n` **non** coincide con la moltiplicazione per 2ⁿ?

**Parole da usare:** overflow · segno · bit · tipo
