# CAPITOLO 3: Linguaggi e traduzione

## Introduzione e caso di studio

Chiedi indicazioni stradali a un passante: "Vai dritto, poi dopo un po' gira a destra vicino alla farmacia". Sono indicazioni comprensibili, ma **ambigue**: quanto è "un po'"? Quale farmacia, se ce ne sono due?

Un navigatore satellitare non potrebbe mai funzionare con istruzioni così. Deve ricevere coordinate precise (es. *45.4642° N, 9.1900° E*) espresse secondo regole rigide e non ambigue. Dietro quelle coordinate, un programma scritto in un linguaggio altrettanto rigoroso calcola e disegna il percorso.

Ma il microprocessore del navigatore non capisce nemmeno quel programma: comprende solo sequenze elettriche di $0$ e $1$. Questo capitolo spiega la scala di linguaggi che separa la frase del passante dal codice binario, e il lavoro di traduzione che li collega.

## Definizioni chiave

* **Linguaggio naturale:** il linguaggio parlato e scritto dagli esseri umani (italiano, inglese, ...). Ricco ed espressivo, ma spesso **ambiguo** e dipendente dal contesto.

* **Linguaggio formale:** linguaggio con regole sintattiche precise, in cui ogni espressione ha **un solo significato possibile** (notazione matematica, logica, coordinate geografiche, codice della strada).

* **Linguaggio di programmazione:** linguaggio formale progettato per descrivere algoritmi in modo che un esecutore automatico possa eseguirli senza margine di interpretazione.

* **Linguaggio macchina:** linguaggio delle sole sequenze di $0$ e $1$ che la CPU esegue direttamente. Dipende dall'architettura hardware.

* **Linguaggio assembly:** versione leggibile del linguaggio macchina, con nomi mnemonici al posto dei codici binari. Anch'esso dipende dall'hardware.

* **Linguaggio di alto livello:** linguaggio astratto e vicino alla logica umana, indipendente dall'hardware (C, Java, Python).

* **Compilatore:** traduttore che converte l'intero codice sorgente in un eseguibile in linguaggio macchina **prima** dell'esecuzione.

* **Interprete:** traduttore che legge, traduce ed esegue il sorgente **riga per riga** durante l'esecuzione.

## 3.1 Linguaggio naturale, formale e di programmazione

| Caratteristica | Linguaggio naturale | Linguaggio formale | Linguaggio di programmazione |
|---|---|---|---|
| **Ambiguità** | Alta: una stessa frase può avere più significati | Nessuna: ogni simbolo ha un significato univoco | Nessuna: ogni istruzione produce un solo comportamento |
| **Grammatica** | Flessibile, con eccezioni | Rigida, definita a priori | Rigidissima: un errore di sintassi impedisce l'esecuzione |
| **Interpretazione** | Richiede contesto e buon senso | Non richiede contesto | Eseguita meccanicamente, senza "buon senso" |
| **Scopo** | Comunicazione tra persone | Descrivere concetti in modo univoco | Far eseguire procedimenti a una macchina |

Un linguaggio di programmazione è un **caso particolare** di linguaggio formale: non basta che sia privo di ambiguità come la matematica, deve anche essere **eseguibile passo dopo passo** da un esecutore che non ha alcuna capacità di interpretare le intenzioni di chi scrive.

### Esempi e controesempi

* **Naturale → ambiguo:** "Metti il libro sul tavolo grande." *(Quale tavolo, se ce n'è più di uno grande?)*
* **Formale → non ambiguo, ma non eseguibile da solo:** $y = 2x + 3$ *(precisa, ma non dice a nessun esecutore come calcolarla passo passo)*
* **Di programmazione → non ambiguo ed eseguibile:**

  ```c
  int y = 2 * x + 3;
  ```

  Un compilatore la traduce meccanicamente in istruzioni macchina, senza bisogno di "capire" cosa rappresenti `x`.
* **Controesempio (errore tipico):** scrivere pseudocodice pensando "tanto si capisce cosa intendo", lasciando un passaggio implicito (es. non dire cosa succede se un valore non è stato ancora letto). Una persona lo intuisce dal contesto; un esecutore automatico no, e il risultato è un errore logico o un crash.

### Esercizio 3.1 — Dalla frase alla regola

Un parco divertimenti applica il biglietto ridotto ai visitatori con meno di 12 anni oppure con più di 65 anni, ma solo nei giorni feriali.

1. Scrivi la regola in **linguaggio naturale**, come la spiegheresti a un collega al telefono.
2. Riscrivila in **linguaggio formale** (una condizione logico-matematica precisa, senza ambiguità).
3. Individua almeno un punto della tua frase in linguaggio naturale che, lasciato così com'è, un programma non saprebbe interpretare correttamente.

## 3.2 Livelli dei linguaggi: macchina, assembly, alto livello

La CPU esegue soltanto il **linguaggio macchina**. Scrivere programmi direttamente in binario è però estremamente difficile e soggetto a errori: per questo sono nati livelli successivi di astrazione.

* **Basso livello (macchina e assembly):** istruzioni elementari, strettamente legate all'architettura della CPU. Un programma scritto per un tipo di processore non funziona su un altro. Offrono il massimo controllo sull'hardware, ma sono lunghi e faticosi da scrivere e da leggere.
* **Alto livello (C, Java, Python, ...):** istruzioni vicine al ragionamento umano; una sola riga può corrispondere a molte istruzioni macchina. Il programma è più breve, leggibile e **portabile**, cioè riutilizzabile su macchine diverse.

Il prezzo dell'alto livello è la **traduzione**: il codice scritto dal programmatore (**codice sorgente**) deve essere convertito in linguaggio macchina prima di poter essere eseguito. Ci pensano compilatori e interpreti.

## 3.3 Compilatori e interpreti

![Modello compilato e modello interpretato a confronto](../immagini/cap03_compilato_interpretato.png)

| Caratteristica | Compilazione (es. C, C++) | Interpretazione (es. Python, JS) |
|---|---|---|
| **Momento della traduzione** | Prima dell'esecuzione (una tantum). | Durante l'esecuzione (riga per riga). |
| **Velocità di esecuzione** | Molto elevata (codice binario nativo). | Più lenta (traduzione continua). |
| **Rilevazione errori sintattici** | Tutti segnalati in compilazione, prima che il programma parta. | Scoperti solo quando l'esecuzione raggiunge la riga errata. |
| **Portabilità** | L'eseguibile vale per una specifica architettura. | Il sorgente gira su ogni macchina dotata di interprete. |

## 3.4 La pipeline del C: dal sorgente all'eseguibile

Il C è un linguaggio **compilato**. La compilazione si svolge in quattro fasi consecutive, ciascuna con un proprio prodotto.

![Le quattro fasi della compilazione di un programma C](../immagini/cap03_quattro_fasi.png)

### Esempio: la pipeline in azione

1. Il programmatore scrive `main.c`.
2. Il **compilatore** (`gcc`) verifica la sintassi e genera `main.o`.
3. Il **linker** unisce `main.o` con il codice della libreria standard (le funzioni come `printf`, dichiarate nell'header `stdio.h`) e produce l'eseguibile.

L'eseguibile si chiama `main.exe` su Windows; su Linux e macOS non ha estensione (di default `a.out`, oppure il nome scelto).

### Controesempio

* **Errore concettuale:** "Il linguaggio C è veloce perché i suoi file finiscono con .exe."
* **Correzione:** la velocità deriva dal modello compilato: il programma viene tradotto una volta per tutte in istruzioni macchina che la CPU esegue direttamente. L'estensione del file non c'entra.

### Un po' di storia

Il C fu creato da **Dennis Ritchie** nei laboratori Bell Labs nei primi anni Settanta, per riscrivere il sistema operativo Unix in un linguaggio più portabile dell'assembly. Standardizzato negli anni successivi (lo standard ANSI è del 1989), è ancora oggi alla base di sistemi operativi, sistemi embedded e firmware: per questo è un ottimo linguaggio per chi studia informatica e telecomunicazioni.

### Esercizio 3.2 — Compilato o interpretato?

Un'app di streaming musicale deve elaborare un file audio. Alcuni suoi componenti (il player che riproduce la canzone mentre la scarica) funzionano "riga per riga", man mano che i dati arrivano; altri (la compressione del file prima della pubblicazione) vengono preparati per intero prima di essere distribuiti.

1. Individua quale delle due fasi si avvicina di più al modello della compilazione e quale a quello dell'interpretazione, motivando la scelta.
2. Se un errore è presente a metà del file audio, in quale delle due fasi verrebbe individuato prima? Perché?
3. Proponi un altro esempio di software quotidiano in cui riconosci una logica "a fasi separate" (compilata) oppure "riga per riga" (interpretata).

## Domande di comprensione

1. Quali sono le differenze tra un linguaggio naturale e un linguaggio formale? Perché un linguaggio naturale non è adatto a istruire direttamente un computer?
2. Fai un esempio di linguaggio formale che non sia un linguaggio di programmazione. In che senso un linguaggio di programmazione è "un caso particolare" di linguaggio formale?
3. Perché esistono i linguaggi di alto livello, se la CPU esegue soltanto il linguaggio macchina?
4. Spiega la differenza di funzionamento tra un compilatore e un interprete.
5. Descrivi le quattro fasi della compilazione di un programma C. Cos'è il *linking*?
6. Quali sono vantaggi e svantaggi di un linguaggio compilato rispetto a uno interpretato, in termini di velocità e individuazione degli errori?

