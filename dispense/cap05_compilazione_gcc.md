# CAPITOLO 5: Compilazione, GCC e ambiente

## Introduzione e caso di studio

In un'officina meccanica un blocco di metallo diventa un pezzo finito passando per una **catena di montaggio**: taglio, foratura, verniciatura, assemblaggio. Ogni stazione riceve il semilavorato prodotto dalla stazione precedente, lo trasforma e lo passa alla successiva. Se una stazione trova un difetto grave, la linea si ferma; se trova un difetto lieve, lascia passare il pezzo ma attacca un cartellino di avviso, che un buon capo reparto non ignora mai.

La compilazione di un programma C funziona allo stesso modo. Nel Capitolo 3 abbiamo visto le quattro fasi (preprocessore, compilatore, assemblatore, linker) e nel Capitolo 4 abbiamo compilato il primo programma con un solo comando. In questo capitolo apriamo la catena di montaggio: impariamo a muoverci nel **Prompt dei comandi**, a far trovare il compilatore al sistema operativo, a osservare i semilavorati di ogni fase e a leggere i "cartellini" del compilatore, cioè errori e avvisi. Alla fine passiamo all'ambiente di sviluppo **Code::Blocks**, che esegue gli stessi comandi al posto nostro.

## Definizioni chiave

* **Shell (interfaccia a riga di comando, CLI):** programma che riceve comandi testuali e li fa eseguire al sistema operativo. In Windows è il **Prompt dei comandi** (`cmd.exe`).
* **Cartella corrente:** la cartella in cui la shell lavora in un dato momento; il suo percorso compare nel *prompt* (es. `C:\Users\Studente>`).
* **Percorso assoluto e relativo:** un percorso assoluto parte dalla radice del disco (`C:\Corso\Esercizi`); uno relativo parte dalla cartella corrente (`Esercizi\cap05`).
* **Variabile d'ambiente `PATH`:** elenco di cartelle in cui la shell cerca i programmi quando se ne scrive il nome.
* **`gcc` e MinGW:** `gcc` (*GNU Compiler Collection*) è il compilatore C che usiamo; MinGW è la sua versione (*porting*) per Windows, installata insieme a Code::Blocks.
* **Preprocessore e direttiva:** il preprocessore è la prima fase della compilazione; esegue le **direttive**, cioè le righe che iniziano con `#` (`#include`, `#define`).
* **Macro:** nome definito con `#define` che il preprocessore sostituisce con il suo valore in tutto il sorgente.
* **File oggetto (`.o`):** codice macchina di un solo file sorgente, non ancora eseguibile.
* **Linker:** programma che unisce i file oggetto e le librerie in un eseguibile.
* **Errore (error) e avviso (warning):** un errore impedisce di ottenere l'eseguibile; un avviso non lo impedisce, ma segnala un probabile difetto.
* **Codice di ritorno:** il numero che `main` restituisce al sistema operativo con `return`.
* **IDE (ambiente di sviluppo integrato):** programma che riunisce editor, compilatore e debugger. Il nostro è Code::Blocks.

## 5.1 La riga di comando

Il Prompt dei comandi si apre cercando **cmd** nel menu Start. Compare una finestra con il *prompt*, che indica la cartella corrente e attende un comando:

```text
C:\Users\Studente>
```

Per **eseguire un programma** basta scriverne il nome e premere Invio: `calc.exe` (o semplicemente `calc`) apre la calcolatrice di Windows. Allo stesso modo eseguiremo i nostri programmi.

### Comandi essenziali

| Comando | Funzione | Esempi |
|---|---|---|
| `dir` | Elenca file e cartelle della cartella corrente | `dir`, `dir *.c` |
| `cd` | Cambia cartella | `cd Corso`, `cd ..` (cartella superiore), `cd \` (radice del disco) |
| `md` | Crea una cartella | `md cap05` |
| `copy` | Copia un file | `copy welcome.c prova.c` |
| `ren` | Rinomina un file | `ren prova.c bozza.c` |
| `del` | Cancella un file | `del bozza.c` |
| `type` | Mostra il contenuto di un file di testo | `type welcome.c` |
| `cls` | Pulisce la finestra | `cls` |

Il simbolo `>` **redirige** l'output di un comando in un file invece che sullo schermo: `dir > elenco.txt` crea il file `elenco.txt` con l'elenco della cartella. Funziona anche con i nostri programmi: `welcome > uscita.txt` salva in un file ciò che il programma stamperebbe. (Il simbolo `|`, detto *pipe*, passa invece l'output di un comando come input al successivo: `dir | more` mostra l'elenco una pagina alla volta.)

### Percorsi assoluti e relativi

Supponiamo di avere questa struttura di cartelle:

```text
C:\
└── Corso
    └── Esercizi
        ├── cap04
        └── cap05
```

Se la cartella corrente è `C:\Corso`, per entrare in `cap05` si può scrivere il percorso **relativo** `cd Esercizi\cap05` oppure quello **assoluto** `cd C:\Corso\Esercizi\cap05`. Da `cap05`, il comando `cd ..\cap04` sale di un livello e scende in `cap04`.

> **Errore tipico:** compilare un file che non si trova nella cartella corrente. La shell cerca i file solo dove le si dice di cercarli: prima di compilare, controlla con `dir` che il sorgente sia davvero lì.

## 5.2 Il compilatore `gcc` e la variabile `PATH`

Code::Blocks si installa insieme a **MinGW**, che contiene `gcc.exe` e gli altri programmi della catena di montaggio. Con l'installazione predefinita si trovano nella cartella:

```text
C:\Program Files\CodeBlocks\MinGW\bin
```

Proviamo a chiamare il compilatore dalla nostra cartella di lavoro:

```text
C:\Corso\Esercizi\cap05>gcc --version
'gcc' non è riconosciuto come comando interno o esterno,
 un programma eseguibile o un file batch.
```

Il compilatore c'è, ma la shell non sa dove cercarlo. Quando scriviamo un nome di programma, la shell lo cerca nella cartella corrente e poi nelle cartelle elencate nella variabile d'ambiente **`PATH`**. Basta aggiungere la cartella di MinGW all'elenco:

```text
C:\Corso\Esercizi\cap05>set path=%path%;C:\Program Files\CodeBlocks\MinGW\bin
C:\Corso\Esercizi\cap05>gcc --version
gcc (x86_64-posix-seh-rev0, Built by MinGW-W64 project) 8.1.0
```

`%path%` indica il valore attuale della variabile: il comando lo conserva e vi aggiunge, dopo il `;`, la nuova cartella. Con `echo %path%` si può controllare il risultato. La modifica vale solo per quella finestra del Prompt: chiudendola si perde. Per renderla permanente si modifica `PATH` dalle impostazioni di sistema di Windows (*Modifica le variabili d'ambiente di sistema*), operazione che in laboratorio è già stata fatta.

## 5.3 Compilare ed eseguire

Scriviamo con il Blocco note il primo sorgente e salviamolo come `welcome.c` nella cartella di lavoro:

```c
/* welcome.c
 * Primo programma in C
 */
#include <stdio.h>

int main(void)
{
    printf("Welcome to C!\n");
    return 0;
}
```

Il comando più semplice è:

```text
C:\Corso\Esercizi\cap05>gcc welcome.c
C:\Corso\Esercizi\cap05>dir
...
11/11/2026  09:12           54.272 a.exe
11/11/2026  09:10              134 welcome.c
C:\Corso\Esercizi\cap05>a
Welcome to C!
```

Se tutto va bene, `gcc` non stampa nulla: il silenzio è il segnale che la compilazione è riuscita. Senza indicazioni, l'eseguibile si chiama `a.exe`. Con l'opzione `-o` si sceglie il nome:

```text
C:\Corso\Esercizi\cap05>gcc welcome.c -o welcome.exe
C:\Corso\Esercizi\cap05>welcome
Welcome to C!
```

### Il comando di compilazione raccomandato

Soprattutto mentre si impara, conviene chiedere al compilatore il massimo dei controlli. **Da qui in avanti compileremo sempre con:**

```text
gcc -Wall -Wextra -std=c11 -D__USE_MINGW_ANSI_STDIO welcome.c -o welcome.exe
```

| Opzione | Significato |
|---|---|
| `-o nome` | Sceglie il nome del file prodotto |
| `-Wall` | Attiva gli avvisi più importanti |
| `-Wextra` | Attiva ulteriori avvisi |
| `-std=c11` | Controlla che il codice rispetti lo standard C11 |
| `-D__USE_MINGW_ANSI_STDIO` | Fa usare a `printf` e `scanf` la versione conforme allo standard fornita da MinGW, invece di quella di Windows (dettagli nel Capitolo 6) |
| `-E`, `-S`, `-c` | Fermano la compilazione dopo una fase (sezione 5.4) |
| `-save-temps` | Conserva i file intermedi di tutte le fasi |
| `--help` | Elenca le opzioni disponibili |

L'opzione `-D` definisce una macro come se il sorgente iniziasse con una riga `#define`: `-D__USE_MINGW_ANSI_STDIO` equivale a scrivere `#define __USE_MINGW_ANSI_STDIO 1` prima di ogni `#include`.

## 5.4 Le quattro fasi viste da vicino

`gcc` non fa tutto da solo: è un **coordinatore** che passa il sorgente, uno dopo l'altro, a quattro programmi. Ogni fase produce un file che è l'ingresso della successiva.

![Le fasi della compilazione: preprocessore, compilatore, assemblatore, linker, con le opzioni -E, -S e -c](../immagini/cap05_fasi_compilazione.png)

*Con `-E`, `-S` e `-c` la compilazione si ferma dopo una fase e si ottiene il file intermedio corrispondente. Del compilatore diciamo semplicemente `gcc`; internamente il programma che traduce il C in assembly si chiama `cc1`, ed è il nome che si legge in certi messaggi di errore (sezione 5.6).*

| Fase | Programma | Che cosa fa | Comando per fermarsi qui | File prodotto |
|---|---|---|---|---|
| 1. Preprocessore | `cpp` | Toglie i commenti, inserisce gli header di `#include`, sostituisce le macro di `#define` | `gcc -E welcome.c -o welcome.i` | `.i` (testo) |
| 2. Compilatore | `gcc` (internamente `cc1`) | Controlla la sintassi e traduce il C in assembly | `gcc -S welcome.c -o welcome.s` | `.s` (testo) |
| 3. Assemblatore | `as` | Traduce l'assembly in codice macchina | `gcc -c welcome.c -o welcome.o` | `.o` (binario) |
| 4. Linker | `ld` | Unisce i file oggetto con il codice delle librerie (per esempio quello di `printf`) | `gcc welcome.c -o welcome.exe` | `.exe` (binario) |

Vale la pena di aprire i file intermedi con il Blocco note. `welcome.i` è sorprendentemente lungo, diverse centinaia di righe: sono le dichiarazioni copiate da `stdio.h`, seguite in fondo dal nostro `main`, senza più i commenti. `welcome.s` contiene istruzioni assembly leggibili. `welcome.o` e `welcome.exe`, invece, sono binari: il Blocco note mostra simboli incomprensibili, e per esaminarli serve un editor esadecimale (per esempio HxD).

> Con un solo file sorgente la distinzione tra `.o` ed eseguibile sembra inutile. Diventa fondamentale nei programmi divisi in più file: ciascuno si compila separatamente in un `.o`, e il linker li unisce. Se si modifica un solo file, si ricompila solo quello.

## 5.5 Struttura del sorgente: preprocessore, parole chiave, codice di ritorno

### Commenti e direttive

Il preprocessore lavora sul **testo** del sorgente, prima che il compilatore lo veda.

* **Commenti:** `// ...` fino a fine riga, oppure `/* ... */` su più righe. Il preprocessore li cancella: non arrivano mai al compilatore.
* **`#include <nome.h>`:** inserisce al suo posto il contenuto di un header della libreria standard. Con le virgolette, `#include "nome.h"`, l'header viene cercato prima nella cartella del progetto: si usa per i propri file.
* **`#define NOME valore`:** definisce una **macro**. Il preprocessore sostituisce `NOME` con `valore` ovunque compaia. Si usa per le costanti, scritte per convenzione in maiuscolo.

```c
/* interessi.c
 * Interesse annuo su un deposito bancario
 */
#include <stdio.h>

#define TASSO 2.5        /* tasso annuo in percentuale */

int main(void)
{
    double deposito = 1200.0;
    double interesse = deposito * TASSO / 100;  /* calcolo dell'interesse */

    printf("Interesse annuo: %.2f EUR\n", interesse);
    return 0;
}
```

Dopo `gcc -E interessi.c`, in fondo al file espanso il `main` è diventato:

```c
int main(void)
{
    double deposito = 1200.0;
    double interesse = deposito * 2.5 / 100;

    printf("Interesse annuo: %.2f EUR\n", interesse);
    return 0;
}
```

`TASSO` è sparito, sostituito da `2.5`, e i commenti non ci sono più. Se il tasso cambia, basta modificare una sola riga del sorgente.

### Le parole chiave

Le **parole chiave** (*keyword*) sono le parole riservate del linguaggio: hanno un significato fisso e non si possono usare come nomi di variabili. Lo standard ANSI del C ne definisce 32; gli standard successivi ne hanno aggiunte poche altre, che in questo corso non useremo.

| | | | |
|---|---|---|---|
| `auto` | `double` | `int` | `struct` |
| `break` | `else` | `long` | `switch` |
| `case` | `enum` | `register` | `typedef` |
| `char` | `extern` | `return` | `union` |
| `const` | `float` | `short` | `unsigned` |
| `continue` | `for` | `signed` | `void` |
| `default` | `goto` | `sizeof` | `volatile` |
| `do` | `if` | `static` | `while` |

`printf`, `scanf` e `main` **non** sono parole chiave: sono nomi di funzioni. Per questo `printf` è utilizzabile solo dopo aver incluso `stdio.h`, che la dichiara.

### `main` e il codice di ritorno

Da questo capitolo scriviamo `int main(void)`: la parola `void` dichiara esplicitamente che `main` non riceve parametri. Nel Capitolo 4 abbiamo usato `int main()`, che il compilatore accetta ugualmente; la forma con `void` è più precisa.

`main` termina con `return`, che consegna al sistema operativo un **codice di ritorno**: per convenzione `0` significa "tutto bene", un valore diverso da 0 segnala un errore. Nel Prompt il codice dell'ultimo programma eseguito si legge con `echo %errorlevel%`. Se `main` termina con `return 3;`:

```text
C:\Corso\Esercizi\cap05>codice
Pezzo scartato
C:\Corso\Esercizi\cap05>echo %errorlevel%
3
```

Il codice di ritorno è utile quando un programma viene lanciato da un altro programma o da uno script, che può così sapere se l'esecuzione è andata a buon fine.

## 5.6 Errori e avvisi del compilatore

I messaggi di `gcc` hanno sempre la stessa struttura: **file:riga:colonna: tipo: descrizione**, seguita dalla riga incriminata con un segno `^` sotto il punto del problema. Il testo esatto può variare un po' tra le versioni di `gcc`, ma la struttura resta questa. Vediamo quattro casi tipici.

**1. Errore di sintassi.** Manca il punto e virgola dopo la `printf`:

```text
manca_pv.c: In function 'main':
manca_pv.c:5:38: error: expected ';' before 'return'
    5 |     printf("Pezzo n. 1 completato\n")
      |                                      ^
      |                                      ;
```

È un **error**: l'eseguibile non viene prodotto. Il compilatore si accorge che manca il `;` solo quando incontra `return` sulla riga successiva, ma la colonna indicata (riga 5, colonna 38) punta esattamente al punto in cui va inserito.

**2. Header dimenticato.** Manca `#include <stdio.h>`:

```text
manca_include.c:3:5: warning: implicit declaration of function 'printf'
manca_include.c:1:1: note: include '<stdio.h>' or provide a declaration of 'printf'
```

È un **warning**: l'eseguibile viene prodotto e magari funziona pure, ma il compilatore ha dovuto "indovinare" come è fatta `printf` (*dichiarazione implicita*). La **note** suggerisce la correzione.

**3. Errore del linker.** `Printf` scritta con la maiuscola:

```text
linker.c:5:5: warning: implicit declaration of function 'Printf'; did you mean 'printf'?
...: undefined reference to `Printf'
collect2.exe: error: ld returned 1 exit status
```

Il compilatore emette solo un avviso: non sa se `Printf` esista da qualche parte. È il **linker** (`ld`) a fermarsi, perché non trova la funzione in nessuna libreria. Gli errori del linker non indicano un numero di riga: si riconoscono dalla dicitura `undefined reference` e dal nome `ld`.

**4. Avvisi che segnalano bug.**

```c
#include <stdio.h>

int main(void)
{
    int pezzi;
    int scarti = 3;
    printf("Pezzi prodotti: %d\n", pezzi);
    return 0;
}
```

```text
warn.c:6:9: warning: unused variable 'scarti' [-Wunused-variable]
warn.c:7:5: warning: 'pezzi' is used uninitialized [-Wuninitialized]
```

Il programma si compila e parte, ma stampa un valore casuale: `pezzi` non è mai stata inizializzata. L'avviso, se letto, rivela l'errore logico prima ancora di eseguire. Tra parentesi quadre compare l'opzione che ha attivato l'avviso: senza `-Wall` e `-Wextra` molti di questi messaggi non comparirebbero.

> **Regola del corso:** un programma è consegnabile solo se compila **senza errori e senza avvisi**. Un avviso ignorato oggi è il bug da cercare domani.

> **Come leggere molti messaggi:** si corregge sempre **il primo**, poi si ricompila. Un solo errore, come una parentesi graffa mancante, può generarne a catena decine di altri che spariscono da soli.

## 5.7 Dal terminale a Code::Blocks

Lavorare da terminale mostra che cosa succede davvero durante la compilazione. Per programmi più lunghi è però comodo un IDE, che riunisce editor, compilatore e debugger. Code::Blocks non sostituisce `gcc`: lo **chiama** con gli stessi comandi che abbiamo scritto a mano.

1. **Creare un progetto:** *File → New → Project… → Console application*, scegliere **C**, dare un nome e una cartella al progetto. Code::Blocks crea un file `main.c` con un programma di prova.
2. **Impostare le opzioni del corso** (una volta sola): in *Settings → Compiler… → Global compiler settings*, scheda *Compiler Flags*, attivare `-Wall`, `-Wextra` e `-std=c11`; nella scheda *#defines* scrivere `__USE_MINGW_ANSI_STDIO`.
3. **Compilare ed eseguire:** *Build* (Ctrl+F9) compila, *Run* (Ctrl+F10) esegue in una finestra del terminale, *Build and run* (F9) fa entrambe le cose.

Nella scheda **Build log**, in basso, compaiono i comandi effettivamente eseguiti, per esempio:

```text
gcc.exe -Wall -std=c11 -Wextra -D__USE_MINGW_ANSI_STDIO -g -c C:\Corso\prova\main.c -o obj\Debug\main.o
gcc.exe -o bin\Debug\prova.exe obj\Debug\main.o
```

Sono le fasi della sezione 5.4: prima `-c` produce il file oggetto nella cartella `obj`, poi il linker produce l'eseguibile nella cartella `bin`. L'opzione `-g` aggiunge le informazioni necessarie al **debugger**, che permette di inserire breakpoint ed eseguire il programma passo passo, come visto nel Capitolo 4. Errori e avvisi compaiono nella scheda *Build messages*: un doppio clic sul messaggio porta alla riga del sorgente.

### Esercizio 5.1 — Una sessione sfortunata

Luca sta sviluppando il programma `punteggio.c` di un videogioco, che calcola il punteggio finale di una partita. Ecco la sua sessione al Prompt dei comandi:

```text
C:\Users\Luca>gcc -Wall -Wextra -std=c11 punteggio.c -o punteggio.exe
'gcc' non è riconosciuto come comando interno o esterno,
 un programma eseguibile o un file batch.

C:\Users\Luca>set path=%path%;C:\Program Files\CodeBlocks\MinGW\bin

C:\Users\Luca>gcc -Wall -Wextra -std=c11 punteggio.c -o punteggio.exe
cc1.exe: fatal error: punteggio.c: No such file or directory
compilation terminated.

C:\Users\Luca>cd Giochi

C:\Users\Luca\Giochi>gcc -Wall -Wextra -std=c11 punteggio.c -o punteggio.exe
punteggio.c:9:9: warning: unused variable 'bonus' [-Wunused-variable]

C:\Users\Luca\Giochi>punteggio
Punteggio finale: 0
```

1. Per ciascuno dei tre messaggi del compilatore o della shell, spiega la **causa** e la **correzione**.
2. Luca dice: "l'ultima compilazione è andata, c'è solo un avviso". Perché il punteggio stampato potrebbe essere proprio una conseguenza di quell'avviso?
3. Luca chiude la finestra, ne apre un'altra e riscrive l'ultimo comando `gcc`. Che cosa succede? Come può evitarlo?
4. Riscrivi la sequenza di comandi corretta e completa, dalla finestra appena aperta all'esecuzione del programma.

### Esercizio 5.2 — Dentro la catena di montaggio

Copia il programma `interessi.c` della sezione 5.5 nella tua cartella di lavoro.

1. Produci, uno alla volta, i file `interessi.i`, `interessi.s` e `interessi.o` con le opzioni `-E`, `-S` e `-c`. Quali puoi leggere con il Blocco note?
2. Nel file `.i`, quante righe ci sono? Dove si trova il tuo `main`? Che cosa è successo a `TASSO` e ai commenti?
3. Modifica `TASSO` in `3.0` e rigenera il file `.i`: quale riga cambia?
4. Compila anche `welcome.c` con `-c`, poi prova a unire i due file oggetto in un solo eseguibile (`gcc interessi.o welcome.o -o prova.exe`). Che messaggio ottieni? Quale fase lo produce, e perché? *(Suggerimento: quante funzioni `main` ci sono?)*

## Domande di comprensione

1. Che cos'è la variabile d'ambiente `PATH`? Perché `gcc` può risultare "non riconosciuto" anche se è installato?
2. Qual è la differenza tra un percorso assoluto e uno relativo? Scrivi entrambi per raggiungere una cartella a tua scelta.
3. Descrivi le quattro fasi della compilazione indicando per ciascuna il file in ingresso, il file prodotto e l'opzione di `gcc` che si ferma a quella fase.
4. Che cosa fa il preprocessore con `#include` e con `#define`? Perché i commenti non arrivano mai al compilatore?
5. Qual è la differenza tra un errore e un avviso del compilatore? Perché nel corso un avviso va trattato come un errore?
6. Come si riconosce un errore del linker? Fai un esempio di errore che il compilatore non rileva ma il linker sì.
7. A che cosa serve il valore restituito da `main`? Come si legge nel Prompt dei comandi?
8. Che cosa fa Code::Blocks quando premi *Build*? Che relazione c'è tra le cartelle `obj` e `bin` del progetto e le fasi della compilazione?

