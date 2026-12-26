# ESERCIZIARIO DI INFORMATICA — Dall'algoritmo al programma C

**Indirizzo:** ITIS Informatica e Telecomunicazioni · **Classe:** Terza (3ª) · **Capitolo:** 4 Dall'algoritmo al programma C

*Palestra di lavoro: controlla sempre il risultato (a mano, con Flowgorithm o eseguendo il codice) e, se qualcosa non torna, cerca di capire **perché** prima di passare oltre.*

## Regole di lavoro

* Nei quesiti **Completa** se c'è una *banca di parole* contiene qualche parola in più del necessario; ogni parola si usa al massimo una volta.
* Nei quesiti **Cosa produce / Cosa stampa** (dal Capitolo 2) scrivi l'output **prima** di eseguire, poi eseguilo (Flowgorithm o `gcc`) e confronta. Se differisce, scopri il motivo.
* Nei quesiti **Rispondi in una frase** scrivi una o due frasi corrette che contengano **tutte** le parole indicate: la frase è giusta se è vera, se usa tutte le parole e se un compagno la capisce.

---

# CAPITOLO 4 — Dall'algoritmo al programma C

## Sezione A — Problemi

### Come si lavora

* Salva ogni programma in un file `nome.c` e compilalo dal Prompt dei comandi (CMD) con `gcc -Wall -Wextra -o nome.exe nome.c`. Il programma **non deve produrre alcun avviso (warning)**. Eseguilo scrivendo il suo nome: `nome`.
* I programmi **non stampano messaggi di richiesta**: leggono i dati con `scanf` nell'ordine indicato (separati da spazi o a capo) e stampano **esattamente** il formato richiesto. In questo modo puoi confrontare il tuo output con quello dell'esempio, e gli stessi programmi potranno essere controllati in automatico. In un programma interattivo vero, invece, un messaggio di richiesta è buona pratica (come negli esempi della dispensa): qui lo omettiamo solo per questo motivo.
* In C il resto della divisione intera si ottiene con l'operatore `%` (corrisponde a `MOD`). Tra due interi, `/` è la divisione intera.
* Nelle tracce, `INPUT` è ciò che viene digitato e `OUTPUT` ciò che il programma deve stampare.

### P4.01

**Primo programma dal Prompt dei comandi.** Scrivi un programma che stampi esattamente queste tre righe:

```text
Officina Rossi
Turno: mattina
Pezzi prodotti: 0
```

1. Salvalo in `officina.c`, compilalo con `gcc -Wall -Wextra -o officina.exe officina.c` ed eseguilo scrivendo `officina`.
2. Togli volutamente il punto e virgola alla fine di una `printf` e ricompila. Leggi il messaggio del compilatore: in quale riga indica l'errore? Di che tipo è? Rimetti il punto e virgola.

### P4.02

**Costo dell'energia.** Calcola il costo di un consumo elettrico.

**Input:** il consumo in kWh (intero) e la tariffa in euro per kWh (numero reale), separati da uno spazio.

**Output:** una riga `Costo: X EUR`, con X a due cifre decimali.

```text
INPUT
250 0.25
OUTPUT
Costo: 62.50 EUR
```

### P4.03

**Tempo di download.** Calcola il tempo necessario per scaricare un file. Ricorda che 1 byte = 8 bit.

**Input:** la dimensione del file in MB (numero reale) e la velocità della connessione in Mbit/s (numero reale maggiore di zero).

**Output:** una riga `Tempo: T s`, con T in secondi a due cifre decimali.

```text
INPUT
700 100
OUTPUT
Tempo: 56.00 s
```

### P4.04

**Scatole e avanzo.** Una linea di produzione confeziona pezzi in scatole da K pezzi ciascuna.

**Input:** il numero di pezzi N e la capacità K di una scatola (interi, K > 0).

**Output:** due righe: le scatole **piene** e i pezzi **avanzati**.

```text
INPUT
47 6
OUTPUT
Scatole piene: 7
Pezzi avanzati: 5
```

### P4.05

**Correggi gli errori.** Il programma seguente dovrebbe calcolare quante scatole complete si ottengono da un certo numero di pezzi (12 pezzi per scatola) e il peso totale (2,5 kg per scatola completa). Se non si riempie nessuna scatola deve anche stampare `Nessuna scatola completa` prima delle altre righe.

```c
#include <stdio.h>

int main() {
    int pezzi, scatole
    float peso;

    scanf("%d", pezzi);
    scatole = pezzi / 12;
    peso = scatole * 2.5;
    if (scatole = 0) {
        printf("Nessuna scatola completa\n");
    }
    printf("Scatole complete: %d\n", scatole);
    printf("Peso totale: %.1f kg\n", peso)
    return 0;
}
```

1. Ricopialo, compilalo e leggi **tutti** i messaggi: errori e avvisi.
2. Dopo aver corretto gli errori di sintassi, ricompila: quali difetti segnala ancora il compilatore (come avvisi)? Individua ogni difetto e classificalo come *sintattico*, *di runtime* oppure *logico*.
3. Scrivi il programma corretto e verificalo con i due esempi.

```text
INPUT
30
OUTPUT
Scatole complete: 2
Peso totale: 5.0 kg
```

```text
INPUT
5
OUTPUT
Nessuna scatola completa
Scatole complete: 0
Peso totale: 0.0 kg
```

### P4.06

**Pari o dispari.** Traduci in C la tua soluzione di P2.03.

**Input:** un numero intero.

**Output:** la parola `pari` oppure `dispari`.

```text
INPUT
7
OUTPUT
dispari
```

Verifica il programma anche con `0` e con un numero negativo.

### P4.07

**Massimo tra tre numeri.** Traduci in C la tua soluzione di P2.06.

**Input:** tre numeri interi su una riga.

**Output:** il valore massimo.

```text
INPUT
12 45 9
OUTPUT
45
```

### P4.08

**Tabellina.** Traduci in C la tua soluzione di P2.05.

**Input:** un numero intero N.

**Output:** dieci righe nel formato `N x i = risultato`, per i da 1 a 10.

```text
INPUT
3
OUTPUT
3 x 1 = 3
3 x 2 = 6
3 x 3 = 9
3 x 4 = 12
3 x 5 = 15
3 x 6 = 18
3 x 7 = 21
3 x 8 = 24
3 x 9 = 27
3 x 10 = 30
```

### P4.09

**Somma e media di N numeri.** Traduci in C la tua soluzione di P2.09, limitandoti a numeri interi.

**Input:** un intero N ≥ 0, seguito da N numeri interi.

**Output:** se N > 0 due righe, la somma e la media a due cifre decimali; se N = 0 la sola riga `Nessun dato`.

```text
INPUT
4
10 7 8 5
OUTPUT
Somma: 30
Media: 7.50
```

```text
INPUT
0
OUTPUT
Nessun dato
```

### P4.10

**Conteggio con sentinella.** Traduci in C la tua soluzione di P2.11.

**Input:** una sequenza di numeri interi (anche negativi) terminata da `0`.

**Output:** due righe con il numero dei pari e dei dispari inseriti (lo `0` finale non si conta).

```text
INPUT
4 7 10 3 0
OUTPUT
Pari: 2
Dispari: 2
```

Verifica il programma anche con una sequenza che contiene numeri negativi dispari.

### P4.11

**Riformatta il programma.** Il programma seguente compila e funziona, ma è illeggibile.

```c
#include <stdio.h>
int main(){int a,b,c,d;scanf("%d %d",&a,&b);c=0;d=0;
while(a<=b){if(a%2==0){c=c+a;}else{d=d+1;}a=a+1;}
printf("%d %d\n",c,d);return 0;}
```

1. Riscrivilo con indentazione coerente, **una istruzione per riga**, **nomi di variabili significativi** e un commento iniziale che spieghi che cosa fa. Il suo comportamento non deve cambiare.
2. Controlla di aver mantenuto lo stesso comportamento con questo esempio.

```text
INPUT
3 10
OUTPUT
28 4
```

### P4.12

**Fattoriale.** Traduci in C la tua soluzione di P2.10.

**Input:** un intero N con 0 ≤ N ≤ 12.

**Output:** il valore di N!.

```text
INPUT
5
OUTPUT
120
```

Verifica anche N = 0 e N = 12. Perché la traccia si ferma a 12?

### P4.13

**Caccia al bug.** Il programma seguente deve leggere N misure orarie di potenza (in kW, intere, anche negative per un impianto che immette energia in rete) e stampare la media e il valore massimo. Compila senza errori, ma i risultati sono sbagliati.

```c
#include <stdio.h>

int main() {
    int n, i, kw, somma, massimo = 0;
    float media;
    scanf("%d", &n);
    for (i = 1; i < n; i++) {
        scanf("%d", &kw);
        somma = somma + kw;
        if (kw > massimo) {
            massimo = kw;
        }
    }
    media = somma / n;
    printf("Media: %.2f\n", media);
    printf("Massimo: %d\n", massimo);
    return 0;
}
```

1. Con la trace table e l'esempio qui sotto, individua i **quattro** difetti e classificali.
2. Scrivi il programma corretto e verificalo con i due esempi.
3. Quali tra questi difetti il compilatore non potrebbe segnalare in nessun caso, qualunque avviso si attivi? Perché?

```text
INPUT
4
12 18 15 9
OUTPUT
Media: 13.50
Massimo: 18
```

```text
INPUT
3
-5 -2 -8
OUTPUT
Media: -5.00
Massimo: -2
```

### P4.14

**Cifre rovesciate.** Traduci in C la tua soluzione di P2.15.

**Input:** un intero positivo di al più 9 cifre.

**Output:** il numero ottenuto invertendo l'ordine delle cifre, senza zeri iniziali.

```text
INPUT
1234
OUTPUT
4321
```

Che cosa deve stampare il programma per `1200`? Verificalo.

### P4.15

**Massimo Comune Divisore.** Traduci in C la tua soluzione di P2.14.

**Input:** due interi positivi A e B su una riga.

**Output:** il loro MCD.

```text
INPUT
48 18
OUTPUT
6
```

### P4.16

**Numero primo.** Traduci in C la tua soluzione di P2.19.

**Input:** un intero N con 2 ≤ N ≤ 1.000.000.

**Output:** `primo` oppure `non primo`.

```text
INPUT
29
OUTPUT
primo
```

```text
INPUT
91
OUTPUT
non primo
```

### P4.17

**Calcolatrice con menu.** Traduci in C la tua soluzione di P2.17, usando una catena di `if … else if … else`.

**Input:** la scelta (1 = addizione, 2 = sottrazione, 3 = moltiplicazione, 4 = divisione) e due numeri reali, separati da spazi o a capo.

**Output:** `Risultato: R` con due cifre decimali; se la scelta è 4 e il secondo numero è 0 la riga `Divisione per zero`; se la scelta non è tra 1 e 4 la riga `Scelta non valida`.

```text
INPUT
1 2.5 4
OUTPUT
Risultato: 6.50
```

```text
INPUT
4 5 0
OUTPUT
Divisione per zero
```

```text
INPUT
7 1 1
OUTPUT
Scelta non valida
```

## Sezione B — Quesiti di verifica

*Nei quesiti "Cosa stampa" scrivi l'output a mano; poi compila con `gcc -Wall -Wextra` ed esegui per confrontare.*

### Q4.01 · Completa

*Banca di parole:* `#include`, header, `main`, `return`, `printf`, `scanf`.

Un programma C inizia con la direttiva ____ (1) `<stdio.h>`, che include l'____ (2) con le dichiarazioni di `printf` e `scanf`. L'esecuzione parte dalla funzione ____ (3), che termina con l'istruzione ____ (4) 0, per comunicare al sistema operativo che tutto è andato bene.

### Q4.02 · Completa

*Banca di parole:* `%d`, `%f`, `&`, indirizzo, `*`, `%c`.

Per leggere un intero con `scanf` si usa lo specificatore ____ (1); per un numero reale ____ (2). La variabile è preceduta dall'operatore ____ (3), che ne restituisce l'____ (4) in memoria, perché la funzione deve sapere dove scrivere il valore letto.

### Q4.03 · Completa

*Banca di parole: sintattico, runtime, logico, tipo, linker.*

Un errore ____ (1) viola la grammatica del linguaggio e impedisce di ottenere l'eseguibile. Un errore di ____ (2) fa bloccare il programma mentre gira, come una divisione per zero. Un errore ____ (3) produce risultati sbagliati senza alcun avviso.

### Q4.04 · Completa

Il programma legge un intero N e poi N numeri interi e stampa la loro somma. Completa le parti mancanti.

```c
#include <stdio.h>

int main() {
    int n, i, somma = ____ (1);
    scanf("%d", &n);
    for (i = 1; i <= n; i____ (2)) {
        int x;
        scanf("%d", ____ (3)x);
        somma = somma + x;
    }
    printf("%d\n", somma);
    return 0;
}
```

### Q4.05 · Completa

*Banca di parole:* `-Wall -Wextra`, `pannello.exe`, `pannello`, `./`, `-c`, `a.exe`, `stdio.h`.

Per compilare `pannello.c` dal Prompt dei comandi attivando gli avvisi e ottenere un eseguibile con lo stesso nome del sorgente si scrive `gcc ____ (1) -o ____ (2) pannello.c`. Per eseguirlo, nel Prompt dei comandi si scrive ____ (3).

### Q4.06 · Cosa stampa

```c
#include <stdio.h>

int main() {
    int a = 10, b = 4;
    float m1 = a + b / 2.0;
    float m2 = (a + b) / 2.0;
    int q = a / 3;
    float r = a / 3;
    float s = a / 3.0;
    printf("%.2f %.2f\n", m1, m2);
    printf("%d %.2f %.2f\n", q, r, s);
    return 0;
}
```

Scrivi le due righe stampate. Poi rispondi: quale tra `m1` e `m2` è la media di `a` e `b`? Quale errore commette l'altra?

### Q4.07 · Cosa stampa

```c
#include <stdio.h>

int main() {
    int conformi = 0, scarti = 0;
    for (int i = 1; i <= 6; i++) {
        int diametro = 10 + (i * 3) % 5;
        if (diametro >= 11 && diametro <= 13) {
            conformi = conformi + 1;
        } else {
            scarti = scarti + 1;
        }
    }
    printf("Conformi: %d\n", conformi);
    printf("Scarti: %d\n", scarti);
    return 0;
}
```

Suggerimento: costruisci la trace table con le colonne `i`, `diametro`, `conformi`, `scarti`.

### Q4.08 · Cosa stampa

```c
#include <stdio.h>

int main() {
    int n = 100, passi = 0;
    int k = 10;
    while (n > 1) {
        n = n / 2;
        passi++;
    }
    do {
        printf("k=%d\n", k);
        k = k + 1;
    } while (k < 10);
    printf("%d %d\n", n, passi);
    return 0;
}
```

### Q4.09 · Cosa stampa

```c
#include <stdio.h>

int main() {
    int a, b, t;
    scanf("%d %d", &a, &b);
    if (a < b) {
        t = a;
        a = b;
        b = t;
    }
    printf("%d %d\n", a, b);
    printf("%d\n", a - b);
    return 0;
}
```

Scrivi l'output per ciascuna delle tre coppie di input: **3 8**, **8 3**, **4 4**. Che cosa fa il programma, in una frase?

### Q4.10 · Rispondi in una frase

Perché nella `scanf` la variabile è preceduta da `&`?

**Parole da usare:** indirizzo · memoria · valore · variabile

### Q4.11 · Rispondi in una frase

Perché conviene curare indentazione, nomi delle variabili e commenti, anche se il compilatore non lo richiede?

**Parole da usare:** leggibile · compilatore · errori · correggere

### Q4.12 · Rispondi in una frase

Perché un errore logico è il più difficile da trovare?

**Parole da usare:** compila · messaggio · risultato · trace table
