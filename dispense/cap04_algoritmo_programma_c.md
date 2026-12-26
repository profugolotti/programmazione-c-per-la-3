# CAPITOLO 4: Dall'algoritmo al programma C

## Introduzione e caso di studio

Una falegnameria produce pannelli rettangolari su misura. Per ordinare vernice e bordatura deve calcolare, per ogni pannello, area e perimetro, e sapere quanti pannelli sono "grandi" e quanti "piccoli". Fatto a mano, su decine di pannelli, è lento e pieno di errori: è il lavoro ideale per un programma.

Abbiamo già tutti gli strumenti logici: sappiamo analizzare il problema (Capitolo 1), sappiamo progettare l'algoritmo con flowchart e strutture di controllo (Capitolo 2), conosciamo la differenza tra linguaggi e come si traducono (Capitolo 3). Ora lo traduciamo in **linguaggio C** e impariamo a individuare e correggere gli errori che inevitabilmente compariranno.

## Definizioni chiave

* **Libreria (header file):** file `.h` (es. `stdio.h`) che dichiara le funzioni di sistema precompilate.
* **Direttiva `#include`:** istruzione che include il contenuto di un header prima della compilazione.
* **Funzione `main()`:** punto di ingresso (*entry point*) di qualsiasi programma C.
* **`printf()`:** funzione della libreria standard che stampa testo formattato a schermo.
* **`scanf()`:** funzione che legge dati formattati da tastiera.
* **Operatore indirizzo (`&`):** restituisce l'indirizzo di memoria di una variabile.
* **Bug:** errore in un programma che causa malfunzionamenti o risultati errati.
* **Debugging:** processo sistematico di individuazione, isolamento e correzione dei bug.
* **Breakpoint:** punto in cui il debugger ferma l'esecuzione, per ispezionare lo stato delle variabili.

## 4.1 La struttura di un programma C

Ogni programma C segue lo stesso scheletro: inclusione delle librerie, funzione `main`, dichiarazione delle variabili, input, elaborazione, output.

![Struttura di un programma C: dalle librerie al return 0](../immagini/cap04_struttura_c.png)

Ecco il programma che calcola area e perimetro di un pannello rettangolare:

```c
/*
 * Descrizione: area e perimetro di un pannello rettangolare
 */

#include <stdio.h> // libreria standard di input/output

int main() {
    // 1. DICHIARAZIONE DELLE VARIABILI
    float base, altezza;
    float area, perimetro;

    // 2. INPUT DEI DATI
    printf("Base del pannello (m): ");
    scanf("%f", &base);          // &base passa a scanf l'indirizzo della variabile

    printf("Altezza del pannello (m): ");
    scanf("%f", &altezza);

    // 3. ELABORAZIONE
    area = base * altezza;
    perimetro = 2 * (base + altezza);

    // 4. OUTPUT DEI RISULTATI
    printf("\n--- RISULTATI ---\n");
    printf("Area: %.2f m2\n", area);
    printf("Perimetro: %.2f m\n", perimetro);

    return 0; // fine programma con successo
}
```

* `#include <stdio.h>` rende disponibili `printf` e `scanf`.
* `%f` è lo **specificatore di formato** per i numeri reali; `%d` serve per gli interi. In `%.2f` il `.2` indica due cifre decimali: è la soluzione al problema degli "output non corretti" visto nel Capitolo 3.
* `\n` manda a capo.
* La `&` davanti alla variabile in `scanf` è indispensabile: la funzione deve sapere **dove** scrivere in RAM il valore letto.
* `return 0;` segnala al sistema operativo che il programma è terminato senza errori.

### Compilare ed eseguire dal Prompt dei comandi

Salva il programma in un file `pannello.c`, apri il **Prompt dei comandi** (CMD) di Windows nella cartella in cui si trova il file e scrivi:

```text
gcc -Wall -Wextra -o pannello.exe pannello.c
pannello
```

Il primo comando traduce il sorgente nell'eseguibile `pannello.exe` (le opzioni `-Wall -Wextra` attivano gli avvisi del compilatore, `-o` sceglie il nome); il secondo lo esegue: nel Prompt dei comandi basta scrivere il nome del programma, anche senza l'estensione `.exe`. Più avanti passeremo all'ambiente di sviluppo Code::Blocks; la compilazione, i comandi del Prompt e il PATH verranno ripresi in dettaglio nel Capitolo 5.

## 4.2 Dal flowchart al codice C

Un algoritmo progettato in Flowgorithm o scritto in pseudocodice si traduce in C blocco per blocco.

| Concetto algoritmico | Pseudocodice / blocco Flowgorithm | Codice C |
|---|---|---|
| **Dichiarazione** | Rettangolo `variable x: integer` | `int x;` |
| **Output / scrittura** | Parallelogramma `output "Ciao"` | `printf("Ciao\n");` |
| **Input / lettura** | Parallelogramma `input x` | `scanf("%d", &x);` |
| **Assegnamento** | Rettangolo `x ← 10` | `x = 10;` |
| **Selezione** | Rombo `x > 0` | `if (x > 0) { ... } else { ... }` |
| **Ciclo pre-condizionato** | `while x < 10 do … end while` | `while (x < 10) { ... }` |
| **Ciclo post-condizionato** | Loop `x < 10` (in fondo) | `do { ... } while (x < 10);` |
| **Ciclo per** | For Loop `i = 1 to 10` | `for (int i = 1; i <= 10; i++) { ... }` |

Nella traduzione degli operatori ricorda: `←` diventa `=`, il confronto `=` diventa `==`, `≠` diventa `!=`, `≤` e `≥` diventano `<=` e `>=`, `and`/`or`/`!` diventano `&&`/`||`/`!`, e `MOD` diventa `%`.

### Un programma completo con selezione e iterazione

Torniamo alla falegnameria: dato il numero di pannelli, per ciascuno si legge base e altezza e si conta quanti hanno area di almeno 1 m² ("grandi") e quanti meno ("piccoli"). Il flowchart mostra la struttura; il codice che segue ne è la traduzione blocco per blocco, secondo la tabella qui sopra. Il ciclo `for` raccoglie in una sola riga i tre blocchi `i ← 1`, `i ≤ n ?` e `i ← i + 1`.

![Flowchart del programma dei pannelli: ciclo con selezione e due contatori](../immagini/cap04_flow_pannelli.png)

```c
#include <stdio.h>

int main() {
    int n, grandi = 0, piccoli = 0;
    float base, altezza, area;

    printf("Quanti pannelli? ");
    scanf("%d", &n);

    for (int i = 1; i <= n; i++) {
        printf("Pannello %d - base e altezza (m): ", i);
        scanf("%f %f", &base, &altezza);
        area = base * altezza;

        if (area >= 1.0) {
            grandi = grandi + 1;
        } else {
            piccoli = piccoli + 1;
        }
    }

    printf("\nPannelli grandi (>= 1 m2): %d\n", grandi);
    printf("Pannelli piccoli (< 1 m2): %d\n", piccoli);

    return 0;
}
```

Il ciclo `for` (iterazione definita: il numero di pannelli è noto) racchiude una selezione `if/else` rivalutata a ogni ripetizione. Sono le strutture del Capitolo 2, ora in un unico programma eseguibile. Nota che i contatori `grandi` e `piccoli` sono **inizializzati a 0** prima del ciclo.

## 4.3 Stile di codifica e indentazione

Un programma sintatticamente corretto può essere difficile da leggere e correggere se scritto senza cura. Alcune convenzioni, non obbligatorie per il compilatore ma indispensabili per chi legge (te stesso compreso, a distanza di tempo):

* **Indentazione coerente:** ogni blocco racchiuso da `{ }` va rientrato di un livello rispetto all'istruzione che lo contiene, come nell'esempio qui sopra (il corpo del `for` e quello dell'`if/else`).
* **Nomi di variabili leggibili:** `grandi` comunica subito cosa contiene; un nome come `x` o `a1` no.
* **Commenti mirati:** spiegano *perché* si fa qualcosa, non ripetono ciò che il codice dice già (`i++; // incrementa i` è superfluo).
* **Una istruzione per riga:** evita di accorpare più istruzioni separate da `;` sulla stessa riga, anche se il C lo permette.

Queste convenzioni non cambiano il risultato del programma, ma cambiano radicalmente il tempo necessario per capirlo e correggerlo.

### Esercizio 4.1 — Dal problema al programma

Una piccola stazione meteo raccoglie, per un numero di giorni scelto dall'utente, la temperatura massima giornaliera. Alla fine deve stampare quanti giorni sono stati "caldi" (sopra i 30 °C) e la temperatura massima registrata nel periodo.

1. Scrivi lo pseudocodice o il flowchart della soluzione (puoi usare l'approccio top-down della sezione 2.2).
2. Traduci la soluzione in un programma C completo, seguendo lo scheletro e lo stile visti in questo capitolo.
3. Verifica che il programma gestisca correttamente il caso limite di un solo giorno di rilevazione.

## 4.4 Errori e debugging

Anche un algoritmo ben scomposto e ben tradotto può contenere difetti. Quando il programma non funziona come previsto serve un metodo sistematico per individuarli ed eliminarli: il **debugging**.

### Classificazione degli errori

1. **Errore di compilazione (sintattico):** violazione delle regole grammaticali del linguaggio. Il compilatore lo segnala e non produce l'eseguibile.
2. **Errore di runtime (in esecuzione):** il programma si compila, ma si blocca mentre gira.
3. **Errore logico:** il programma gira senza crash ma produce **risultati sbagliati**. È il più difficile da trovare, perché nessun messaggio avverte che qualcosa non va.

![I tre tipi di errore: sintattici, runtime, logici](../immagini/cap04_tipi_errori.png)

```c
// 1. ERRORE SINTATTICO (il compilatore si ferma)
printf("Hello World")      // manca il ';' finale

// 2. ERRORE DI RUNTIME (il programma si blocca)
int a = 10, b = 0;
int c = a / b;             // divisione per zero: il programma termina con un errore

// 3. ERRORE LOGICO (risultato sbagliato, nessun avviso)
float media = (a + b) / 2.0;   // corretto
float mediaErrata = a + b / 2.0; // errore di precedenza: divide solo b per 2
```

### Errori tipici dei principianti

1. **Dimenticare la `&` nella `scanf`:** `scanf("%d", n);` → errore di runtime. La funzione scrive in una zona di memoria sbagliata e il programma può terminare con una violazione di accesso (*segmentation fault*).
2. **Non inizializzare un contatore o un accumulatore:** `int grandi;` (manca `= 0`) seguito da `grandi = grandi + 1;` → la variabile parte da un valore casuale presente in RAM, e il risultato è inaffidabile. È un errore logico che sembra un risultato "strano".
3. **Dimenticare l'incremento in un ciclo:** il ciclo non termina mai (vedi sezione 2.3).

### Come si cerca un bug

* **A mano**, con la trace table (sezione 2.2): si simula il codice riga per riga confrontando i valori attesi con quelli reali.
* **Con le stampe di controllo:** si aggiungono `printf` temporanee per vedere il valore delle variabili in punti chiave.
* **Con il debugger dell'IDE:** si inserisce un **breakpoint**, si esegue il programma passo-passo e si osserva il contenuto delle variabili (*watch*), esattamente come in Flowgorithm.
* **Scomponendo il problema:** se il programma è diviso in sotto-problemi (top-down), si verifica ogni parte separatamente e si restringe subito la zona sospetta.

### Esercizio 4.2 — Trova gli errori

Un sistema di biglietteria per un cinema calcola il prezzo totale moltiplicando il numero di biglietti per il prezzo unitario, poi applica uno sconto in percentuale per i possessori di tessera fedeltà.

```c
int biglietti, prezzoUnitario, sconto;
float totale;
printf("Numero biglietti: ")
scanf("%d", &biglietti);
totale = biglietti * prezzoUnitario - sconto / 100;
```

1. Individua tutti gli errori nel frammento e classifica ciascuno come sintattico, di runtime (anche solo potenziale, a seconda dei dati) o logico.
2. Riscrivi il codice corretto.
3. Individua un caso limite che il programma dovrebbe gestire esplicitamente (es. numero di biglietti pari a zero o negativo).

## Domande di comprensione

1. Qual è il ruolo della direttiva `#include <stdio.h>` e della funzione `main()` in un programma C?
2. A cosa servono gli specificatori di formato (`%d`, `%f`, `%.2f`)? Perché in `scanf` la variabile è preceduta da `&`?
3. Traduci in C: dichiarare un intero `n`, leggerlo da tastiera, e stamparlo se è positivo. Associa ogni istruzione al blocco Flowgorithm corrispondente.
4. Perché indentazione, nomi leggibili e commenti mirati sono importanti anche se il compilatore non li richiede?
5. Descrivi le tre tipologie di errore (sintattico, runtime, logico) con un esempio ciascuna. Perché gli errori logici sono i più difficili da individuare?
6. Che cos'è un breakpoint e a cosa serve? Quale rischio si corre se un contatore non viene inizializzato? In che modo il top-down facilita il debugging?
7. Qual è la differenza tra l'errore di `int x = 5 / 0;` e quello di `area = base + altezza;` usato per calcolare l'area di un rettangolo? Classifica ciascuno dei due.
