# ESERCIZIARIO DI INFORMATICA — Compilazione, GCC e ambiente

**Indirizzo:** ITIS Informatica e Telecomunicazioni · **Classe:** Terza (3ª) · **Capitolo:** 5 Compilazione, GCC e ambiente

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

# CAPITOLO 5 — Compilazione, GCC e ambiente

## Sezione A — Problemi

### P5.01 · [CMD]

**La cartella di lavoro.** Apri il Prompt dei comandi.

1. Spostati nella radice del disco `C:` e crea, con i comandi `md` e `cd`, la struttura di cartelle `C:\Corso\Esercizi\cap05`.
2. Entra in `cap05` e salva l'elenco del suo contenuto nel file `elenco.txt` usando la redirezione `>`. Mostra il contenuto del file con `type`.
3. Copia `elenco.txt` in `prova.txt`, rinomina `prova.txt` in `vecchio.txt`, poi cancellalo. Dopo ogni comando controlla con `dir`.
4. Torna alla cartella `C:\Corso` con un solo comando, prima usando un percorso relativo e poi uno assoluto.

### P5.02 · [CARTA]

**Percorsi.** Considera questa struttura di cartelle.

```text
C:\
└── Scuola
    ├── Info
    │   ├── cap05
    │   └── cap06
    └── Sistemi
        └── reti
```

La cartella corrente è `C:\Scuola\Info\cap05`. Scrivi il comando `cd` per raggiungere ciascuna delle cartelle seguenti, **una volta con un percorso relativo e una volta con uno assoluto**:

* (a) `C:\Scuola\Info\cap06`
* (b) `C:\Scuola\Sistemi\reti`
* (c) `C:\Scuola`

Poi rispondi: dopo il comando `cd ..\..\Sistemi`, in quale cartella ti trovi?

### P5.03 · [CMD]

**Dov'è il compilatore?**

1. In un Prompt appena aperto scrivi `gcc --version`. Che cosa succede?
2. Cerca con `cd` e `dir` la cartella `bin` di MinGW nell'installazione di Code::Blocks. Quali programmi della catena di montaggio riconosci? (Cerca `gcc.exe`, `cpp.exe`, `as.exe`, `ld.exe`.)
3. Aggiungi la cartella alla variabile `PATH` con il comando `set`, controlla con `echo %path%` e riprova `gcc --version`. Quale versione di `gcc` è installata?
4. Chiudi la finestra, aprine un'altra e riprova. Spiega il risultato.

### P5.04

**Primo programma da terminale, terza versione.** Scrivi `welcome.c` con il Blocco note (dispensa, sezione 5.3).

1. Compilalo con `gcc welcome.c` ed esegui il file prodotto. Come si chiama? Quanto è grande?
2. Compilalo con l'opzione `-o welcome.exe` ed eseguilo.
3. Compilalo con il comando raccomandato. Cambia qualcosa nell'output del compilatore? E nel programma?
4. Salva l'output del programma in un file `uscita.txt` con la redirezione e controllane il contenuto con `type`.

### P5.05

**Il programma che non fa niente.** Scrivi, compila ed esegui questo programma.

```c
/* nulla.c */
int main(void)
{
    return 0;
}
```

1. Che cosa stampa? È un programma C valido? Perché non serve `#include <stdio.h>`?
2. Subito dopo averlo eseguito scrivi `echo %errorlevel%`. Che cosa ottieni?
3. Cambia `return 0;` in `return 7;`, ricompila, esegui e controlla di nuovo `%errorlevel%`.
4. Che cosa succede a `%errorlevel%` se esegui `dir` subito dopo il programma? Perché?

### P5.06

**Un warning da non ignorare.** Copia esattamente questo programma.

```c
/* warning.c
 * Terzo programma in C
 */
int main(void)
{
    printf("Hello World!");
    printf("\nPosso parlarti...");
    printf("\n...ma ancora non ti sento\n\n");
    printf("Questo\ne'\nun\ntest\n\nHa detto: \"Come va?\"\n");
    return 0;
}
```

1. Prima di compilare, scrivi su carta l'output che ti aspetti, riga per riga, indicando anche le righe vuote.
2. Compila con il comando raccomandato. Che cosa segnala il compilatore? Viene prodotto l'eseguibile?
3. Esegui e confronta con la tua previsione.
4. Correggi il programma in modo che compili senza avvisi.

### P5.07

**Costanti con `#define`.** Un reparto di un'officina produce 48 pezzi all'ora, lavora su turni di 8 ore e scarta in media il 3% dei pezzi.

**Input:** nessuno.

**Output:** tre righe con i pezzi prodotti in un turno, i pezzi scartati (con due decimali) e i pezzi buoni (con due decimali).

```text
OUTPUT
Pezzi per turno:  384
Pezzi scartati:   11.52
Pezzi buoni:      372.48
```

Usa tre macro `PEZZI_ORA`, `ORE_TURNO` e `SCARTO` (in percentuale). Poi:

1. guarda con `gcc -E` che cosa diventano le tre macro nel file espanso;
2. cambia il turno a 6 ore modificando **una sola riga**, e verifica il nuovo output.

### P5.08

**Le tappe di `gcc`.** Usa il programma di P5.07.

1. Produci il file `.i` con `-E`, il file `.s` con `-S` e il file `.o` con `-c`. Per ciascuno indica quale programma della catena di montaggio lo ha prodotto.
2. Quante righe ha il file `.i`? In quale punto del file si trova il tuo `main`? Ci sono ancora i commenti?
3. Cerca nel file `.s` la riga che chiama `printf` (cerca la parola `call`).
4. Cancella i tre file e rigenerali tutti insieme con `-save-temps`. Che file trovi nella cartella?

### P5.09

**Collezione di errori.** Ciascuno dei quattro programmi seguenti contiene **un solo** difetto. Per ciascuno: prevedi se il problema verrà segnalato dal compilatore come errore, come avviso, oppure dal linker; poi compila e confronta; infine correggi.

```c
/* a.c */
#include <stdio.h>
int main(void)
{
    int pezzi = 12
    printf("%d\n", pezzi);
    return 0;
}
```

```c
/* b.c */
#include <stdio.h>
int main(void)
{
    int pezzi = 12;
    Printf("%d\n", pezzi);
    return 0;
}
```

```c
/* c.c */
#include <stdio.h>
int main(void)
{
    int pezzi = 12;
    printf("%d\n", pezzi);
    return 0;
```

```c
/* d.c */
#include <stdio.h>
int main(void)
{
    int pezzi = 12, scarti;
    printf("%d %d\n", pezzi, scarti);
    return 0;
}
```

Quale dei quattro produce comunque un eseguibile? Che cosa stampa? Perché è il più pericoloso?

### P5.10

**Dal terminale a Code::Blocks.**

1. Crea in Code::Blocks un progetto *Console application* in C chiamato `officina` e copia nel `main.c` il programma di P5.07.
2. Imposta le opzioni del corso (`-Wall`, `-Wextra`, `-std=c11`, `__USE_MINGW_ANSI_STDIO`) come nella sezione 5.7 della dispensa.
3. Compila con *Build* e copia dal *Build log* i comandi che Code::Blocks ha eseguito. Confrontali con quelli che scrivi a mano: quali opzioni in più compaiono? Quale fase corrisponde a ogni comando?
4. Trova nella cartella del progetto il file `.o` e l'eseguibile. Esegui l'eseguibile dal Prompt dei comandi, fuori da Code::Blocks.

## Sezione B — Quesiti di verifica

### Q5.01 · Completa

*Banca di parole:* `.c`, `.i`, `.s`, `.o`, `.exe`, `.h`, `.txt`.

Il preprocessore riceve il file ____ (1) e produce il file ____ (2); il compilatore produce il file assembly ____ (3); l'assemblatore produce il file oggetto ____ (4); il linker produce il file ____ (5).

### Q5.02 · Completa

*Banca di parole:* `dir`, `cd`, `md`, `copy`, `ren`, `del`, `type`, `cls`.

Per creare una cartella si usa ____ (1); per entrarci ____ (2); per vedere che cosa contiene ____ (3); per mostrare il contenuto di un file di testo ____ (4); per cambiare nome a un file ____ (5).

### Q5.03 · Completa

*Banca di parole:* `-o`, `-c`, `-E`, `-S`, `-Wall`, `-std=c11`, `-save-temps`.

L'opzione ____ (1) sceglie il nome del file prodotto. L'opzione ____ (2) attiva gli avvisi più importanti. L'opzione ____ (3) ferma la compilazione dopo il preprocessore, mentre ____ (4) la ferma dopo l'assemblatore, producendo il file oggetto. L'opzione ____ (5) conserva tutti i file intermedi.

### Q5.04 · Completa

*Banca di parole: errore, avviso, linker, preprocessore, eseguibile, `undefined reference`, sorgente.*

Un ____ (1) di compilazione impedisce di ottenere l'____ (2); un ____ (3) invece non lo impedisce, ma segnala un probabile difetto. Se una funzione è scritta con un nome sbagliato, è il ____ (4) a fermarsi, con il messaggio ____ (5).

### Q5.05 · Completa

*Banca di parole:* `PATH`, `%path%`, `set`, `echo`, cartella corrente, `bin`.

Quando si scrive il nome di un programma, la shell lo cerca nella ____ (1) e poi nelle cartelle elencate nella variabile ____ (2). Il comando `____ (3) path=____ (4);C:\Program Files\CodeBlocks\MinGW\bin` aggiunge la cartella del compilatore all'elenco, mantenendo quelle già presenti.

### Q5.06 · Cosa produce

La cartella corrente è `C:\Corso`, che contiene solo il file `prova.c`. Vengono eseguiti, nell'ordine, questi comandi:

```text
md cap05
copy prova.c cap05\uno.c
cd cap05
copy uno.c due.c
ren uno.c tre.c
del due.c
cd ..
```

1. Qual è la cartella corrente alla fine?
2. Quali file contiene `C:\Corso`? Quali file contiene `C:\Corso\cap05`?

### Q5.07 · Cosa stampa

```c
#include <stdio.h>

#define BASE 20
#define ALTEZZA BASE + 5

int main(void)
{
    printf("%d\n", BASE * 2);
    printf("%d\n", ALTEZZA);
    printf("%d\n", ALTEZZA * 2);
    return 0;
}
```

Scrivi le tre righe stampate. Poi guarda il risultato di `gcc -E` sulla terza `printf` e spiega perché il terzo valore non è 50. Come andrebbe scritta la macro `ALTEZZA`?

### Q5.08 · Rispondi in una frase

Perché un programma che compila con avvisi non è ancora un programma finito?

**Parole da usare:** avviso · eseguibile · difetto · esecuzione

### Q5.09 · Rispondi in una frase

Che cosa fa il preprocessore con le direttive `#include` e `#define`?

**Parole da usare:** testo · header · macro · sostituisce

### Q5.10 · Rispondi in una frase

Perché Code::Blocks produce sia un file `.o` sia un eseguibile?

**Parole da usare:** compilatore · linker · fasi · librerie

