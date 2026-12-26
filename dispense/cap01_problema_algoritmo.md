# CAPITOLO 1: Dal problema all'algoritmo

## Introduzione e caso di studio

Immaginiamo di lavorare per un'azienda di logistica e di dover monitorare la temperatura all'interno di un camion frigorifero che trasporta alimenti deperibili. Sul display del sensore appare continuamente la sequenza di numeri: `4`, `4`, `5`, `12`, `14`, `15`.

Per un computer o per un lettore distratto, si tratta semplicemente di una lista di cifre prive di senso. Tuttavia, per il responsabile della sicurezza alimentare, quella sequenza è un chiaro segnale di allarme: il sistema di refrigerazione si è guastato e la merce rischia di deteriorarsi irreversibilmente.

Come si passa da semplici cifre a una decisione operativa? Bisogna distinguere tra **dato** e **informazione**, saper **analizzare** il problema reale, **modellarlo** in un sistema informatico e infine descrivere la soluzione come **algoritmo**, cioè una sequenza di istruzioni che un esecutore automatico, privo di intuito, possa seguire alla lettera. Questo capitolo percorre tutto il cammino, dal problema reale all'algoritmo.

## Definizioni chiave

* **Dato:** rappresentazione grezza e non interpretata di un fatto, un valore o un oggetto (es. il numero $12$).

* **Informazione:** dato inserito in un contesto interpretativo che gli attribuisce significato e utilità per decidere (es. "$12^\circ\text{C}$ rilevati nel vano frigorifero alle ore 14:00").

* **Problema:** situazione in cui sono dati una condizione iniziale (stato iniziale) e un obiettivo (stato finale), nel rispetto di eventuali vincoli.

* **Analisi del problema:** scomposizione del problema per identificare gli elementi in ingresso (**input**), i risultati attesi (**output**) e le regole di trasformazione.

* **Astrazione:** isolare le caratteristiche essenziali di un problema o di un oggetto, tralasciando i dettagli irrilevanti per la sua risoluzione.

* **Modellizzazione:** creazione di una rappresentazione semplificata e formalizzata (modello) della realtà, su cui si può operare in modo analitico o computazionale.

* **Algoritmo:** sequenza finita di istruzioni non ambigue, comprensibili ed eseguibili che, applicata a un insieme di dati di ingresso, produce un risultato in un tempo finito.

* **Risolutore, programmatore, esecutore:** i tre ruoli che portano dal problema reale al risultato (sezione 1.5).

## 1.1 Dati e informazioni: il ciclo IPO

Nel contesto informatico il computer è un elaboratore di dati. Il suo funzionamento fondamentale si basa sul paradigma **IPO (Input - Process - Output)**: i dati entrano, vengono elaborati, escono i risultati.

![Schema input, elaborazione, output: dalle sorgenti dei dati ai risultati](../immagini/cap01_ipo.png)

Nel caso del camion frigorifero, i **dati** (le temperature) arrivano dal sensore (input), un confronto con la soglia di sicurezza è l'**elaborazione** (process), e l'**informazione** "allarme: guasto al frigorifero" compare sul display o come messaggio al responsabile (output). È l'elaborazione, guidata dal contesto, che trasforma i dati in informazione.

## 1.2 Analizzare il problema: astrazione e modellizzazione

Per capire come l'informatica risolve problemi reali, consideriamo la richiesta di un cliente aziendale:

> **Problema reale:**
> *"La nostra azienda logistica gestisce 20 furgoni per le consegne cittadine. Negli ultimi mesi i costi operativi sono aumentati. Vogliamo un sistema informatico in grado di monitorare i furgoni, rilevare consumi anomali di carburante e avvisare subito il gestore se un veicolo sta consumando troppo o rischia di rimanere a secco."*

Per risolverlo con un elaboratore serve un metodo rigoroso, in tre passi:

1. **Analisi.** Si esamina il testo per estrarre:

   * **dati di input:** quali informazioni sono fornite all'inizio? Quali sono utili per arrivare alla soluzione?
   * **dati di output:** qual è il risultato finale richiesto?
   * **vincoli:** quali limiti matematici o fisici sussistono? (es. l'età non può essere negativa, un nome ha al massimo 20 caratteri).

2. **Astrazione.** Se dobbiamo calcolare il costo del carburante per un viaggio in furgone, le caratteristiche essenziali sono la distanza da percorrere, il consumo medio del mezzo e il prezzo al litro. Il colore della carrozzeria o la marca della radio sono **dettagli irrilevanti** e vanno eliminati.

3. **Modellizzazione.** Una volta astratte le variabili essenziali, si definisce il modello matematico/logico:

$$
\text{Litri necessari} = \frac{\text{Distanza}}{\text{Consumo medio}}
$$

$$
\text{Costo totale} = \text{Litri necessari} \times \text{Prezzo al litro}
$$

### Esempio corretto di modellizzazione

* **Problema:** calcolare la media dei voti scolastici di uno studente.
* **Astrazione:** si considerano solo i valori numerici dei voti. Si ignorano la materia, il nome del docente e il giorno della settimana.
* **Input:** i singoli voti $V_1, V_2, \dots, V_n$.
* **Modello:** $\text{Media} = \dfrac{\sum_{i=1}^{n} V_i}{n}$.
* **Output:** il valore numerico della media.

### Controesempio: mancanza di astrazione e ambiguità

* **Problema:** "Trova il tragitto migliore per andare a scuola."
* **Errore:** non sono stabiliti i criteri di ottimizzazione (il tragitto più breve in km? Il più veloce in minuti? Il più economico?). Senza una definizione chiara di input, output e vincoli, il problema non è modellizzabile.

## 1.3 Dati inutili e casi limite

### Non tutti i dati sono informazione utile

Non basta che un dato sia corretto: se non è rilevante per il problema, è **rumore** che appesantisce l'analisi invece di aiutarla. Nel caso del camion frigorifero, se il sistema registra anche il colore della cabina o il numero di targa del rimorchio, questi sono dati veri ma **inutili** rispetto all'obiettivo "individuare un guasto di refrigerazione". Un buon processo di astrazione li scarta fin dalla fase di analisi.

* **Dato inutile (rumore):** corretto e reale, ma irrilevante per l'obiettivo (es. il colore della cabina).
* **Dato ridondante:** informazione già ricavabile da altri dati presenti (es. registrare sia la temperatura in °C sia la stessa in °F non aggiunge nulla).

### Casi limite (edge case)

Un modello che funziona per i valori "normali" può comportarsi in modo imprevisto ai margini dell'intervallo previsto. Individuare i **casi limite** già in fase di analisi evita sorprese quando il problema verrà tradotto in un programma. Riprendiamo la media dei voti:

* Cosa succede se la lista dei voti è **vuota** ($n = 0$)? Il modello richiederebbe una divisione per zero, non definita.
* Cosa succede se c'è **un solo voto**? Il modello resta valido, ma va verificato che non sia stato pensato solo per "tanti" voti.
* Cosa succede con **voti fuori scala** (un valore negativo, o superiore al massimo)? Vanno trattati come **vincoli** da imporre già in analisi (es. $0 \le V_i \le 10$).

Un'analisi che considera solo il caso "tipico" produce, più avanti, algoritmi fragili.

### Esercizio 1.1 — Analizza il problema

Un centro medico vuole un sistema che, misurata la temperatura corporea di un paziente, segnali se è nella norma, se indica febbre o se richiede attenzione urgente. Insieme alla misura, il sistema registra anche l'orario della rilevazione e il nome dell'infermiere che l'ha effettuata.

1. Individua i **dati di input** realmente necessari e quelli **inutili** rispetto all'obiettivo.
2. Definisci **output** e **vincoli** (es. intervalli di temperatura ragionevoli per un corpo umano).
3. Elenca almeno due **casi limite** che il sistema dovrebbe gestire esplicitamente.
4. Applica l'**astrazione**: quali dettagli del caso reale puoi tralasciare per arrivare a un modello semplice ma corretto?

## 1.4 L'algoritmo e le sue proprietà

Supponiamo di dover spiegare a un robot domestico come preparare una tazza di tè. Se gli diciamo "fammi un tè", il robot rimane immobile: non possiede l'intelligenza contestuale di una persona. Se gli diciamo "scalda l'acqua", potrebbe scaldarla fino a farla evaporare, danneggiando l'elettrodomestico.

Per far eseguire un compito a un esecutore privo di intuito servono istruzioni dettagliate, univoche e ordinate: un **algoritmo**. Perché un procedimento sia davvero un algoritmo deve avere cinque proprietà.

1. **Finitezza:** deve terminare dopo un numero finito di passi.
2. **Non ambiguità (determinismo):** ogni istruzione deve essere interpretabile in un solo modo.
3. **Generalità:** deve risolvere una classe di problemi, non un solo caso isolato.
4. **Efficacia (definitezza):** tutte le istruzioni devono essere materialmente eseguibili dall'esecutore.
5. **Efficienza:** deve raggiungere il risultato minimizzando il consumo di tempo (CPU) e di memoria (RAM).

### Esempio corretto: massimo tra due numeri

1. Leggi il valore del primo numero e salvalo in $A$.
2. Leggi il valore del secondo numero e salvalo in $B$.
3. Se $A > B$, allora il massimo è $A$.
4. Altrimenti (se $A \le B$), il massimo è $B$.
5. Comunica all'esterno il valore del massimo.
6. Termina.

### Controesempi: violazione delle proprietà

* **Violazione della non ambiguità:** "Aggiungi un pizzico di sale e lascia cuocere per un po'." (*pizzico* e *un po'* non hanno un significato univoco).
* **Violazione della finitezza:**
  1. Imposta $X = 1$.
  2. Incrementa $X$ di 1 ($X = X + 1$).
  3. Torna al passo 2. *(ciclo infinito)*

## 1.5 Risolutore, programmatore ed esecutore

È fondamentale separare i ruoli che portano alla risoluzione automatica di un problema.

![I ruoli che portano dal problema reale al risultato: risolutore, programmatore, esecutore](../immagini/cap01_ruoli.png)

1. **Il risolutore** (analista/progettista) vive nel mondo del problema: comprende il dominio reale, applica l'astrazione e crea la strategia risolutiva.
2. **Il programmatore** fa da ponte tra la logica umana e la macchina: prende l'algoritmo e lo traduce in un linguaggio di programmazione.
3. **L'esecutore** (es. il microprocessore) riceve le istruzioni ed esegue i comandi elementari del suo *instruction set*, alla lettera e senza conoscere il fine ultimo.

Un **algoritmo** è quindi la soluzione in forma astratta, indipendente dal linguaggio; un **programma** è la sua traduzione in un linguaggio specifico, eseguibile da una macchina. Lo stesso algoritmo può dare origine a programmi in C, Python o Java.

### Esercizio 1.2 — Scrivi un algoritmo

Un allenatore vuole un algoritmo che, dati i tempi di 4 atleti sui 100 metri, determini chi ha vinto la gara.

1. Scrivi l'algoritmo in linguaggio naturale, passo per passo, individuando input e output.
2. Verifica che rispetti le cinque proprietà (finitezza, non ambiguità, generalità, efficacia, efficienza): cosa succede se due atleti impiegano esattamente lo stesso tempo?
3. Indica chi ricopre il ruolo di risolutore, chi di programmatore e chi di esecutore se l'algoritmo viene implementato in un cronometro elettronico.

## Domande di comprensione

1. Spiega la differenza tra dato e informazione con un esempio di vita quotidiana diverso da quello del testo.
2. Descrivi le tre fasi del modello IPO e mostra come si applicano all'analisi di un problema a tua scelta.
3. Che cos'è l'astrazione e perché è fondamentale quando si progetta una soluzione informatica? Distingui tra dato inutile e dato ridondante con un esempio.
4. Per il calcolo dello sconto su un acquisto, indica dati di input, dati di output, vincoli e almeno un caso limite.
5. Elenca e spiega le cinque proprietà di un algoritmo. Perché la generalità è indispensabile nella progettazione del software?
6. Qual è la differenza tra risolutore ed esecutore? E tra algoritmo e programma? Perché un computer non può interpretare un'istruzione ambigua mentre una persona spesso ci riesce?

