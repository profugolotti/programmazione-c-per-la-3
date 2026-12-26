# ESERCIZIARIO DI INFORMATICA — Selezione in C

**Indirizzo:** ITIS Informatica e Telecomunicazioni · **Classe:** Terza (3ª) · **Capitolo:** 10 Selezione in C

*Palestra di lavoro: controlla sempre i risultati eseguendo il codice e, se qualcosa non torna, cerca di capire **perché** prima di passare oltre.*

## Regole di lavoro

* Compila con `gcc -Wall -Wextra -std=c11 -D__USE_MINGW_ANSI_STDIO nome.c -o nome.exe`: **zero avvisi**.
* Nessun messaggio di richiesta: leggi con `scanf` nell'ordine indicato e stampa **esattamente** il formato richiesto.
* Capitolo 9: solo espressioni (niente `if` né cicli). Capitolo 10: `if`, `else`, `switch`, `? :`, niente cicli.
* Negli esercizi sull'*overflow* conta osservare **che cosa succede davvero** quando un tipo non basta più, non ottenere un valore "giusto".

---

# CAPITOLO 10 — Selezione in C

## Sezione A — Problemi

### P10.01 · [CARTA]

**Il parcheggio a tempo.** Un parcheggio costa 1,50 € all'ora, con un minimo di 1 ora. Scrivi la selezione (anche solo a parole, poi in C) che calcola il costo dato il numero di ore (intero, sempre almeno 1). Non serve ancora un ciclo.

### P10.02 · [CARTA]

**Il giudizio sul voto.** Dato un voto da 1 a 10 (intero), scrivi una cascata `else if` che stampi: `Insufficiente` (fino a 5), `Sufficiente` (6), `Buono` (7–8), `Ottimo` (9–10). Elenca tutti i valori ai confini e la risposta attesa per ciascuno.

### P10.03 · [CARTA]

**Il ternario.** Prevedi l'output, poi verifica.

```c
int n = 17;
printf("%d e' %s\n", n, (n % 2 == 0) ? "pari" : "dispari");
printf("%s\n", (n > 0) ? ((n % 2 == 0) ? "positivo e pari" : "positivo e dispari") : "non positivo");
```

Riscrivi la seconda riga con un `if … else` annidato: quale versione è più facile da leggere?

### P10.04

**Tre errori, versione selezione.** Il frammento seguente contiene tre errori (uno per riga): individuali senza compilare, poi verifica con il compilatore.

```c
int credito = 20;
if (credito = 50)
    printf("Alto\n")
if (credito < 10);
    printf("Basso\n");
```

### P10.05 · [CARTA]

**Caccia ai buchi.** Un compagno ha scritto questa classificazione delle fasce orarie di un parcheggio:

```c
if (ora < 8) tariffa = 0;
else if (ora <= 8) tariffa = 1;
else if (ora < 20) tariffa = 2;
```

Trova un valore di `ora` per cui nessuna delle tre condizioni assegna `tariffa` (un "buco"). Correggi la cascata.

### P10.06

**Il giorno della settimana.** Leggi un intero da 1 a 7 e stampa il nome del giorno con uno `switch`. Se il numero non è valido, stampa `Numero non valido`.

### P10.07

**La città più calda.** Leggi le temperature di tre città e stampa il nome di quella con la temperatura più alta (usa tre stringhe costanti `"A"`, `"B"`, `"C"` o i nomi che preferisci). Gestisci anche il caso di parità tra due o tre città, stampando tutte quelle a pari merito.

**Input:** tre temperature (anche decimali), separate da spazio.

**Output:** una riga con il nome o i nomi della città più calda.

```text
INPUT
18.5 21.0 21.0
OUTPUT
Citta' piu' calda: B, C
```

### P10.08

**Weekend o feriale.** Riscrivi il problema P10.06 in modo che lo `switch` distingua solo due casi: `Weekend` (6 e 7) e `Feriale` (1–5), usando il *fall-through* (i `case` vuoti) per raggruppare i giorni feriali.

### P10.09

**La bolletta a scaglioni.** Un fornitore di energia applica queste tariffe al kWh: i primi 100 kWh a 0,20 €, i successivi (da 101 a 300) a 0,25 €, oltre i 300 a 0,30 €. Leggi il consumo totale in kWh (intero) e stampa il costo, calcolando **solo la parte di consumo che cade in ciascuno scaglione**.

**Input:** un intero (kWh).

**Output:** una riga con il costo, due decimali.

```text
INPUT
250
OUTPUT
Costo: 57.50
```

Verifica il calcolo a mano: 100 kWh a 0,20 (20.00) più 150 kWh a 0,25 (37.50) fa 57.50. Prova anche con `50` e con `500`.

### P10.10

**La password accettabile.** Una password è valida se: è lunga almeno 8 caratteri (leggi solo la lunghezza come intero, non la password stessa) **e** contiene almeno una cifra (leggi 1 o 0) **e** (contiene almeno una maiuscola **oppure** un carattere speciale, letti come 1 o 0). Scrivi il programma che legge i quattro dati e stampa `Valida` o `Non valida`. Poi scrivi, con le leggi di De Morgan, la condizione per cui la password **non** è valida, e verifica che dia lo stesso risultato negato.

### P10.11

**La calcolatrice a quattro operazioni.** Leggi due numeri reali e un carattere che indica l'operazione (`+`, `-`, `*`, `/`). Con uno `switch`, stampa il risultato. Se l'operazione è `/` e il secondo numero è 0, stampa `Divisione non valida` invece di eseguire il calcolo; se il carattere non è uno dei quattro, stampa `Operazione non valida`.

### P10.12 · [LAB]

**La tariffa di spedizione.** Un corriere calcola il costo di una spedizione in base al peso (in kg) e alla destinazione (`N` nazionale, `I` internazionale UE, `E` extra-UE), con queste regole (da completare e rendere coerenti tu): una tariffa base diversa per ciascuna destinazione, un supplemento a scaglioni di peso (0–5 kg, 5–20 kg, oltre 20 kg) e un supplemento fisso se il pacco è "fragile" (0 o 1). Progetta tu i valori numerici, documentali in un commento iniziale e scrivi il programma con `switch` e `if` annidati, verificando almeno cinque combinazioni diverse, incluse quelle ai confini degli scaglioni di peso.

### P10.13

**Sconti cumulabili.** Un negozio online applica al prezzo di un articolo, nell'ordine: il 10 % di sconto ai clienti fedeli (`prezzo *= 0.9`), poi l'eventuale buono sconto in euro (`prezzo -= buono`). Il prezzo non può scendere sotto zero. Se il risultato è maggiore di zero e minore di 50 euro si aggiungono 4,90 euro di spedizione; oltre i 50 euro (50 compresi) la spedizione è gratuita. Usa gli operatori composti per ogni aggiornamento del prezzo.

**Input:** `prezzo fedele buono`: il prezzo (con decimali), un intero (1 se il cliente è fedele, 0 altrimenti) e il valore del buono (0 se non c'è).

**Output:** una riga con il totale a due decimali.

```text
INPUT
80 1 5
OUTPUT
Da pagare: 67.00 EUR
```

Provalo anche con `30 0 40` (il buono supera il prezzo), `30 1 0` (la spedizione si paga) e `50 0 0` (caso limite). Se il buono azzera il carrello, la spedizione si paga? Decidi e documentalo nei commenti.

### P10.14

**L'orologio a 12 ore.** Un orologio riceve l'ora in formato 24 ore e la mostra in formato a 12 ore con `AM` o `PM`. Mezzanotte è `12:00 AM` e mezzogiorno è `12:00 PM`. Usa `%=` per ridurre l'ora e il ternario per il caso dello zero e per scegliere `AM` o `PM`.

**Input:** `ore minuti`, separati da spazio (ore da 0 a 23).

**Output:** una riga nel formato `h:mm AM/PM` (i minuti sempre a due cifre).

```text
INPUT
13 40
OUTPUT
1:40 PM
```

Provalo anche con `0 5`, `12 0`, `23 59` e `11 30`. Quale caso rende necessario il ternario? Perché con `ore % 12` da solo mezzanotte e mezzogiorno vengono sbagliati?

### P10.15

**Il badge aziendale.** La tessera di un dipendente è un numero da 0 a 15 in cui ogni bit è un permesso: bit 0 = lettura, bit 1 = scrittura, bit 2 = amministrazione, bit 3 = sospesa. Un'azienda ha tre sale: la sala `A` (archivio) richiede il permesso di lettura; la sala `B` (laboratorio) richiede lettura **e** scrittura; la sala `C` (server) richiede l'amministrazione. Una tessera sospesa non apre nessuna porta. Usa lo `switch` sulla sala e le maschere per i permessi.

**Input:** il valore della tessera e la lettera della sala, separati da spazio.

**Output:** una riga: `Accesso consentito`, `Accesso negato`, `Accesso negato: tessera sospesa` oppure `Sala inesistente`.

```text
INPUT
5 A
OUTPUT
Accesso consentito
```

Provalo anche con `3 C`, `9 A`, `3 B`, `1 B`, `7 D` e `15 C`. Perché il controllo della sospensione va fatto **prima** dello `switch`? Come si scrive la condizione «tutti e due i bit 0 e 1 sono accesi» e perché `(tessera & 3) == 3` è corretta mentre `tessera & 3` non lo è?

### P10.16

**Il registro del robot.** Un robot restituisce il suo stato in un unico byte: bit 0 = motore acceso, bit 1 = sensore di ostacolo attivo, bit 2–3 = codice di errore (0 nessuno, 1 temperatura, 2 comunicazione, 3 meccanico), bit 7 = emergenza. Leggi il byte e stampa un rapporto: il motore e l'ostacolo con il ternario, il codice di errore con uno `switch` sul campo di 2 bit estratto con scorrimento e maschera, e la riga `EMERGENZA` solo se il bit 7 è acceso.

**Input:** un intero da 0 a 255.

**Output:** tre o quattro righe come nell'esempio.

```text
INPUT
134
OUTPUT
Motore: spento
Ostacolo: presente
Errore: temperatura
EMERGENZA
```

Provalo anche con `77` (errore meccanico, motore acceso), `0` e `255`. Quanti bit ha il campo di errore e perché la maschera è `3`? Che cosa succede se lo `switch` non ha il caso `default`?

### P10.17

**Le luci del palco.** Le otto lampade di un palcoscenico sono controllate da un solo numero `stato` (bit `i` = lampada `i`). Il tecnico invia un comando: `a` accende una lampada, `s` la spegne, `t` la inverte. Leggi lo stato, il comando e il numero della lampada (da 0 a 7), applica il comando con uno `switch` e gli operatori composti (`|=`, `&=`, `^=`) e stampa il nuovo stato in decimale e in esadecimale a due cifre. Se la lampada non esiste o il comando non è valido, stampa un messaggio di errore.

**Input:** `stato comando lampada`, separati da spazio.

**Output:** una riga: `Nuovo stato: N (0xHH)`, oppure `Lampada inesistente` oppure `Comando sconosciuto`.

```text
INPUT
37 a 3
OUTPUT
Nuovo stato: 45 (0x2D)
```

Provalo anche con `37 s 0` (36), `37 t 5` (5), `37 x 1`, `37 a 9` e `0 a 7`. Quale controllo va fatto per primo, quello della lampada o quello del comando? Importa l'ordine?

### P10.18 · [LAB]

**I flag di un pacchetto.** In una connessione TCP ogni pacchetto porta alcuni **flag** in un byte: bit 0 = FIN, bit 1 = SYN, bit 2 = RST, bit 3 = PSH, bit 4 = ACK. Leggi il byte e stampa prima l'elenco dei flag accesi (con il ternario, in una sola `printf`) e poi la classificazione del pacchetto, con questa priorità:

1. nessun flag acceso: `Pacchetto nullo (scansione)`;
2. SYN insieme a FIN o a RST: `Pacchetto anomalo`;
3. RST: `Connessione respinta (RST)`;
4. SYN e ACK: `Risposta di apertura (SYN-ACK)`;
5. solo SYN: `Richiesta di apertura (SYN)`;
6. FIN (anche con ACK): `Chiusura (FIN)`;
7. ACK (anche con PSH): `Conferma (ACK)`.

**Input:** un intero da 0 a 255.

**Output:** due righe come nell'esempio.

```text
INPUT
18
OUTPUT
Flag: SYN ACK
Risposta di apertura (SYN-ACK)
```

Prova anche `2`, `16`, `17`, `4`, `6`, `0` e `24`. Perché la classificazione si scrive come una cascata `else if` e non con uno `switch`? Perché l'ordine dei controlli conta (per esempio `6` e `18`)? Quali di questi pacchetti anomali sono usati dagli attaccanti per esplorare una rete?

## Sezione B — Quesiti di verifica

### Q10.01 · Completa

*Banca di parole:* condizione, blocco, selezione semplice, selezione binaria, annidamento, fall-through, default.

Un `if` senza `else` è una ____ (1); con l'`else` è una ____ (2). Una selezione dentro un ramo di un'altra selezione è un ____ (3). In uno `switch`, l'esecuzione che continua nel `case` successivo per la mancanza di `break` si chiama ____ (4); il caso che raccoglie tutti i valori non previsti è il ____ (5).

### Q10.02 · Completa

*Banca di parole:* `==`, `=`, graffe, `;`, `-Wall`, avviso, errore.

Scrivere `if (x = 5)` invece di `if (x == 5)` è un errore facile da commettere, perché `____ (1)` è l'assegnamento e `____ (2)` è il confronto; il compilatore con l'opzione `____ (3)` lo segnala come ____ (4), non come ____ (5). Mettere sempre le graffe, anche con un'unica istruzione, è il modo più sicuro per evitare l'`else` ambiguo.

### Q10.03 · Cosa stampa

```c
int v = 7;
if (v > 5)
    if (v > 10)
        printf("A\n");
    else
        printf("B\n");
printf("C\n");
```

### Q10.04 · Cosa stampa

```c
int x = 4;
switch (x) {
    case 1:
    case 2:
        printf("basso\n");
        break;
    case 3:
    case 4:
        printf("medio\n");
    case 5:
        printf("alto\n");
        break;
    default:
        printf("altro\n");
}
```

### Q10.05 · Cosa stampa

```c
int a = 3, b = 3;
printf("%d\n", (a == b) ? 1 : 0);
printf("%s\n", (a < b) ? "minore" : (a > b) ? "maggiore" : "uguale");
```

### Q10.06 · Cosa stampa

```c
int t = 6;
if (t <= 6)
    printf("Regolare\n");
if (t <= 10)
    printf("Attenzione\n");
```

Perché, a differenza di una cascata `else if`, questo frammento può stampare più di una riga?

### Q10.07 · Cosa stampa

```c
int n = 0;
if (n)
    printf("vero\n");
else
    printf("falso\n");
printf("%d\n", !n);
```

### Q10.08 · Rispondi in una frase

Perché, in una cascata `else if` che classifica delle fasce, l'ordine delle condizioni può cambiare il risultato?

**Parole da usare:** cascata · ordine · prima vera · fascia

### Q10.09 · Rispondi in una frase

In quali casi non si può usare uno `switch` al posto di una cascata `else if`?

**Parole da usare:** costante, intervallo, espressione, intero

### Q10.10 · Rispondi in una frase

Perché le graffe vanno messe anche quando il blocco di un `if` contiene una sola istruzione?

**Parole da usare:** indentazione · `else` · ambiguo · errore

### Q10.11 · Cosa stampa

```c
int n = 7, r = 10;

r += n > 5 ? n : -n;
n %= 4;
printf("%d %d\n", n, r);
printf("%s\n", r > 15 ? (n == 3 ? "A" : "B") : "C");
```

### Q10.12 · Cosa stampa

Scrivi l'output e poi compila con `-Wall -Wextra`: quale avviso dà il compilatore e perché?

```c
unsigned int x = 13;

if (x & 4) {
    printf("bit 2 acceso\n");
}
switch (x & 3) {
case 0:
    printf("zero\n");
    break;
case 1:
    printf("uno\n");
case 2:
    printf("due\n");
    break;
default:
    printf("tre\n");
}
```

### Q10.13 · Rispondi in una frase

Quando conviene l'operatore condizionale `? :` a un `if … else`, e quando no?

**Parole da usare:** espressione · valore · due casi · leggibilità
