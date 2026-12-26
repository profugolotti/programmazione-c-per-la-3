# ESERCIZIARIO DI INFORMATICA — Linguaggi e traduzione

**Indirizzo:** ITIS Informatica e Telecomunicazioni · **Classe:** Terza (3ª) · **Capitolo:** 3 Linguaggi e traduzione

*Palestra di lavoro: controlla sempre il risultato (a mano, con Flowgorithm o eseguendo il codice) e, se qualcosa non torna, cerca di capire **perché** prima di passare oltre.*

## Regole di lavoro

* Nei quesiti **Completa** se c'è una *banca di parole* contiene qualche parola in più del necessario; ogni parola si usa al massimo una volta.
* Nei quesiti **Cosa produce / Cosa stampa** (dal Capitolo 2) scrivi l'output **prima** di eseguire, poi eseguilo (Flowgorithm o `gcc`) e confronta. Se differisce, scopri il motivo.
* Nei quesiti **Rispondi in una frase** scrivi una o due frasi corrette che contengano **tutte** le parole indicate: la frase è giusta se è vera, se usa tutte le parole e se un compagno la capisce.

---

# CAPITOLO 3 — Linguaggi e traduzione

## Sezione A — Problemi

### P3.01 · [CARTA]

**Che linguaggio è?** Classifica ciascuna delle seguenti espressioni come: *linguaggio naturale*, *linguaggio formale non di programmazione*, *assembly*, *linguaggio macchina*, *linguaggio di programmazione di alto livello*. Segna anche quelle che possono risultare **ambigue**.

* (a) `45.4642° N, 9.1900° E`
* (b) "Gira a destra dopo il bar."
* (c) `MOV AX, 5`
* (d) `10110011 00001010`
* (e) `printf("ciao");`
* (f) un cartello stradale di divieto di sosta
* (g) $x^2 + y^2 = r^2$
* (h) "Cuoci finché è dorato."

### P3.02 · [CARTA]

**Dove sta l'ambiguità?** Ciascuna frase, scritta da un game designer, è ambigua. Per ognuna scrivi **due interpretazioni diverse** e poi una **riformulazione non ambigua** (con numeri o condizioni precise).

1. "Il giocatore colpisce il mostro con la spada rossa."
2. "Salva la partita dopo il livello tre."
3. "Ricarica l'arma quando i colpi sono pochi."
4. "Elimina i nemici e i bonus vicini al giocatore."

### P3.03 · [CARTA]

**I file della compilazione.** Il progetto "spedizioni" ha due sorgenti, `main.c` e `util.c`, che includono entrambi `stdio.h`.

1. Elenca, in ordine, le quattro fasi della compilazione e per ciascuna scrivi i **file (o prodotti) in ingresso e in uscita**.
2. Quanti file oggetto si ottengono? Quanti eseguibili?
3. In quale fase entra in gioco il codice della libreria standard (per esempio `printf`)?
4. Quali tra i file coinvolti puoi aprire con un editor di testo e leggere? Quali no?

### P3.04 · [CARTA]

**Correggi le affermazioni.** Ciascuna frase è sbagliata (del tutto o in parte). Per ognuna scrivi la versione corretta e spiega l'errore.

1. "Il C è veloce perché i suoi file finiscono con `.exe`."
2. "Un interprete traduce tutto il programma in un eseguibile prima di eseguirlo."
3. "Il linguaggio assembly è portabile: lo stesso programma funziona su qualsiasi CPU."
4. "Ogni linguaggio formale è un linguaggio di programmazione."
5. "Il linker traduce il codice C in linguaggio macchina."

### P3.05 · [CARTA]

**Dalla regola alla formula.** Un relè di protezione di una linea elettrica scatta se la corrente supera 16 A per più di 3 secondi consecutivi **oppure** se la tensione scende sotto i 200 V.

1. Quali parti della frase in linguaggio naturale possono essere interpretate in modi diversi? (Per esempio: "supera" include il valore 16?)
2. Scrivi la regola in **linguaggio formale** con le variabili I (corrente in A), t (durata in s), V (tensione in V).
3. Verifica la tua regola con queste terne (I, t, V): (18, 5, 230) · (16, 10, 230) · (10, 1, 190) · (18, 2, 230). In quali casi il relè scatta?
4. Come cambierebbe la formula se la regola dicesse "almeno 16 A"?

### P3.06 · [CARTA]

**Una somma a tre livelli.** Osserva la stessa operazione scritta in due linguaggi. L'assembly qui sotto è **inventato a scopo didattico**: `R1` e `R2` sono due celle di memoria temporanea interne alla CPU.

```c
c = a + b;
```

```text
LOAD  R1, a
LOAD  R2, b
ADD   R1, R2
STORE c, R1
```

1. Quante istruzioni di basso livello corrispondono a una istruzione di alto livello?
2. Perché un programma assembly scritto per una CPU non funziona su una CPU con un diverso insieme di istruzioni, mentre `c = a + b;` sì (dopo essere stato tradotto di nuovo)?
3. Con le istruzioni `LOAD`, `STORE`, `ADD` e `SUB` scrivi in questo assembly l'equivalente di `d = a + b - c;`.
4. Perché un programmatore preferisce scrivere in alto livello? E in quali casi potrebbe preferire il basso livello?

### P3.07 · [CARTA]

**Compilato o interpretato?** Per ciascuna situazione scegli il modello più adatto (compilato o interpretato) e giustificalo con almeno due argomenti tra: velocità di esecuzione, portabilità, tempo di sviluppo, individuazione degli errori.

* (a) Il firmware di una lavatrice, che gira su un microcontrollore con poca memoria e deve partire subito all'accensione.
* (b) Uno script che rinomina una sola volta 50 file in una cartella.
* (c) Il motore grafico di un videogioco, che deve disegnare decine di immagini al secondo.
* (d) La logica di una pagina web che deve funzionare su telefoni, tablet e PC con sistemi diversi.

### P3.08 · [CARTA]

**Dove si ferma il programma.** Un programma ha queste sei righe; la riga 4 contiene un errore di sintassi (manca un operando dopo il `+`).

```text
1  stampa "A"
2  stampa "B"
3  stampa "C"
4  stampa "D" +
5  stampa "E"
6  stampa "F"
```

1. Che cosa vede l'utente se il linguaggio è **compilato**? E se è **interpretato**?
2. Ora la riga 4 diventa `stampa 10 / 0`, corretta nella sintassi ma impossibile da eseguire. Che cosa vede l'utente nei due modelli?
3. Quale dei due errori (sintassi o divisione per zero) il compilatore riesce a segnalare prima dell'esecuzione? Perché?

### P3.09 · [CARTA]

**Il compilatore umano.** Un robot si muove su una griglia. Parte dalla casella (0, 0) rivolto a **nord** (l'asse y cresce verso nord). Il suo *linguaggio macchina* ha tre istruzioni: `A` (avanza di una casella), `D` (ruota di 90° a destra), `S` (ruota di 90° a sinistra). Un *linguaggio di alto livello* per lo stesso robot ha queste istruzioni:

| Istruzione | Significato |
|---|---|
| `PERCORRI(n)` | avanza di n caselle |
| `GIRA_DESTRA` | ruota di 90° a destra |
| `GIRA_SINISTRA` | ruota di 90° a sinistra |
| `QUADRATO(n)` | percorre il perimetro di un quadrato di lato n svoltando sempre a destra e torna nella casella e nell'orientamento di partenza |

Programma ad alto livello:

```text
QUADRATO(2)
PERCORRI(3)
GIRA_DESTRA
PERCORRI(1)
```

1. Sei tu il compilatore: traduci il programma, istruzione per istruzione, in linguaggio macchina.
2. Quante istruzioni macchina hai prodotto? Quante istruzioni di alto livello c'erano?
3. In quale casella e con quale orientamento si trova il robot alla fine?
4. Un nuovo modello di robot ha un linguaggio macchina diverso (`F`, `R`, `L`). Che cosa devi riscrivere: il programma ad alto livello o il compilatore? Perché?

### P3.10 · [CARTA]

**Perché non gira sull'altra macchina?** Marta compila `prezzi.c` su un PC con CPU x86 e ottiene l'eseguibile `prezzi`. Lo copia sul Raspberry Pi del laboratorio (CPU ARM, architettura diversa) e non parte. Poi copia sul Raspberry il file `prezzi.c`, lo ricompila e funziona. Sullo stesso Raspberry uno script interpretato `prezzi.py` gira senza essere ricompilato, purché sia installato l'interprete.

1. Spiega che cosa è successo con l'eseguibile copiato e perché.
2. In che senso il C è "portabile" anche se l'eseguibile non lo è?
3. Perché lo script interpretato funziona senza ricompilare? Quale prezzo si paga, in generale, rispetto al programma compilato?

## Sezione B — Quesiti di verifica

### Q3.01 · Completa

*Banca di parole: naturale, ambiguo, formale, significato, eseguibile, compilato.*

Il linguaggio ____ (1) è ricco ed espressivo, ma spesso ____ (2). Il linguaggio ____ (3) ha regole rigide e ogni espressione ha un solo ____ (4).

### Q3.02 · Completa

*Banca di parole: formale, eseguibile, buon senso, naturale, hardware.*

Un linguaggio di programmazione è un caso particolare di linguaggio ____ (1): oltre a non essere ambiguo, deve essere ____ (2) passo dopo passo da un esecutore che non ha alcun ____ (3) per intuire le intenzioni di chi scrive.

### Q3.03 · Completa

*Banca di parole: macchina, assembly, hardware, alto, basso, portabili, interpreti.*

La CPU esegue direttamente soltanto il linguaggio ____ (1). Il linguaggio ____ (2) ne è una versione leggibile, con nomi mnemonici al posto dei codici binari, ma dipende ancora dall'____ (3). I linguaggi di ____ (4) livello sono invece ____ (5), cioè riutilizzabili su macchine diverse.

### Q3.04 · Completa

*Banca di parole: compilatore, interprete, eseguibile, sorgente, riga, funzione.*

Il ____ (1) traduce l'intero codice sorgente prima dell'esecuzione e produce un file ____ (2). L'____ (3), invece, legge, traduce ed esegue il sorgente una ____ (4) alla volta, durante l'esecuzione.

### Q3.05 · Completa

Le quattro fasi della compilazione di un programma C sono, nell'ordine: ____ (1), compilatore, ____ (2), linker. Il prodotto dell'ultima fase è il file ____ (3).

### Q3.06 · Completa

Il linguaggio C fu creato da ____ (1) nei laboratori ____ (2) nei primi anni ____ (3), per riscrivere il sistema operativo ____ (4) in un linguaggio più portabile dell'assembly. Lo standard ANSI è del ____ (5).

### Q3.07 · Completa

*Banca di parole: prima, dopo, errata, corretta, architettura, interprete, compilatore.*

In un linguaggio compilato gli errori sintattici vengono segnalati ____ (1) che il programma parta; in uno interpretato si scoprono solo quando l'esecuzione raggiunge la riga ____ (2). L'eseguibile compilato vale per una specifica ____ (3), mentre il sorgente interpretato gira su ogni macchina dotata di ____ (4).

### Q3.08 · Rispondi in una frase

Perché un computer non può eseguire direttamente un testo scritto in linguaggio naturale?

**Parole da usare:** ambiguità · contesto · esecutore · regole

### Q3.09 · Rispondi in una frase

Perché esistono i linguaggi di alto livello, se la CPU capisce soltanto il linguaggio macchina?

**Parole da usare:** traduzione · leggibile · portabile · compilatore

### Q3.10 · Rispondi in una frase

Qual è il principale vantaggio della compilazione rispetto all'interpretazione?

**Parole da usare:** eseguibile · velocità · prima · errori

