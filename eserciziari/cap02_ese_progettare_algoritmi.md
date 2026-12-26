# ESERCIZIARIO DI INFORMATICA — Progettare algoritmi: dati e strutture di controllo

**Indirizzo:** ITIS Informatica e Telecomunicazioni · **Classe:** Terza (3ª) · **Capitolo:** 2 Progettare algoritmi: dati e strutture di controllo

*Palestra di lavoro: controlla sempre il risultato (a mano, con Flowgorithm o eseguendo il codice) e, se qualcosa non torna, cerca di capire **perché** prima di passare oltre.*

## Regole di lavoro

* Nei quesiti **Completa** se c'è una *banca di parole* contiene qualche parola in più del necessario; ogni parola si usa al massimo una volta.
* Nei quesiti **Cosa produce / Cosa stampa** (dal Capitolo 2) scrivi l'output **prima** di eseguire, poi eseguilo (Flowgorithm o `gcc`) e confronta. Se differisce, scopri il motivo.
* Nei quesiti **Rispondi in una frase** scrivi una o due frasi corrette che contengano **tutte** le parole indicate: la frase è giusta se è vera, se usa tutte le parole e se un compagno la capisce.

---

# CAPITOLO 2 — Progettare algoritmi: dati e strutture di controllo

## Sezione A — Problemi

### Sintassi di riferimento

In questo capitolo gli algoritmi si scrivono con la sintassi seguente.

* **Dichiarazione di variabili:** `variable nome: tipo` (per esempio `variable a: integer`, `variable x: float`)
* **Assegnazione:** `variabile ← valore` (per esempio `a ← 3`, `somma ← somma + 1`)
* **Input/Output:** `input variabile` (legge da tastiera), `output "testo", variabile` (scrive a video)
* **Operatori aritmetici:** `+`, `-`, `×`, `/`, `MOD` (resto della divisione intera)
* **Operatori relazionali:** `=`, `<`, `>`, `≤`, `≥`, `≠`
* **Operatori logici:** `!` (NOT), `and` (AND), `or` (OR)
* **Selezione:** `if condizione then … else … endif`
* **Iterazione:** `while condizione do … end while`

Tutti i cicli si scrivono con `while`: la sintassi di riferimento non ha `for` né `do-while`.

*Nota sulla divisione intera.* La sintassi non ha un operatore dedicato al quoziente intero. Quando serve, per esempio per eliminare l'ultima cifra di `n`, si può scrivere `(n - n MOD 10) / 10`: dopo aver tolto il resto, la divisione per 10 è esatta.

### Esempio svolto: conteggio e somma di numeri positivi

**Problema.** Scrivi un algoritmo che chieda all'utente di inserire una sequenza di numeri interi. Il programma deve continuare a chiedere finché non viene inserito un numero negativo. Per tutti i numeri positivi inseriti deve calcolare la somma e contare quanti sono. Alla fine deve stampare la somma, il conteggio e la media dei numeri positivi (se inseriti).

**1. Analisi del problema**

* **Input:** una sequenza di numeri interi, terminata da un numero negativo (*sentinella*).
* **Output:** la somma dei numeri positivi, il loro conteggio e la loro media.
* **Strategia risolutiva:**
  1. inizializzare le variabili di appoggio (`somma` a 0 e `contatore` a 0);
  2. leggere il primo numero e continuare finché il numero letto è maggiore o uguale a zero;
  3. dopo ogni lettura, se il numero è strettamente positivo (> 0) aggiungerlo a `somma` e incrementare `contatore`; se è zero non fare nulla, leggere il successivo e ripetere;
  4. usciti dal ciclo, controllare se `contatore` è maggiore di zero (per evitare la divisione per zero): se sì, calcolare la media e stampare i risultati; altrimenti avvisare che non sono stati inseriti numeri positivi.

**2. Diagramma a blocchi**

<img src="../immagini/cap02_flow_conteggio_positivi.png" width="460" alt="Flowchart: conteggio e somma dei numeri positivi, con sentinella negativa">

**3. Pseudocodifica**

```text
variable num: integer
variable somma: integer
variable contatore: integer
variable media: float

somma ← 0
contatore ← 0

output "Inserisci un numero intero (negativo per terminare): "
input num

while num ≥ 0 do
    if num > 0 then
        somma ← somma + num
        contatore ← contatore + 1
    endif

    output "Inserisci un altro numero (negativo per terminare): "
    input num
end while

if contatore > 0 then
    media ← somma / contatore
    output "Somma dei numeri positivi: ", somma
    output "Quantità di numeri positivi: ", contatore
    output "Media dei numeri positivi: ", media
else
    output "Non sono stati inseriti numeri positivi"
endif
```

### Consegna

Per ciascun problema di questa sezione, **dove la traccia non dice altro**, svolgi i tre punti dell'esempio svolto:

1. **Analisi del problema:** dati di input, dati di output, strategia risolutiva descritta a parole (e, se servono, vincoli e casi limite);
2. **Diagramma a blocchi:** il flowchart completo e corretto;
3. **Pseudocodifica:** la traduzione del diagramma nella sintassi di riferimento.

Prima di consegnare, **verifica** ogni algoritmo con la trace table (almeno due serie di valori, una ai limiti) oppure in Flowgorithm.

### P2.01 · [CARTA]

**Il tipo giusto.** Un impianto fotovoltaico registra, per ogni giorno, i dati seguenti.

* (a) numero di pannelli installati
* (b) energia prodotta in un giorno, in kWh (per esempio 18,4)
* (c) stato dell'inverter, indicato con una lettera ('A' = acceso, 'S' = spento)
* (d) numero di giorni di funzionamento nell'anno
* (e) rendimento percentuale (per esempio 17,8 %)
* (f) potenza di picco in watt, sempre intera (per esempio 4500)

Per ciascun dato indica il **tipo più adatto** (`integer`, `float` o `char`), scrivi la **dichiarazione** nella sintassi di riferimento e indica almeno un **valore non ammesso** (vincolo). Quale dei dati, se registrato con il tipo sbagliato, perderebbe informazione?

### P2.02 · [CARTA]

**Scambio di due variabili.** Due variabili `a` e `b` contengono due valori interi. Scrivi le istruzioni che scambiano i valori, in modo che alla fine `a` contenga il valore che aveva `b` e viceversa.

1. Prova la sequenza `a ← b` seguita da `b ← a` con `a = 3` e `b = 8` costruendo la trace table. Perché non funziona?
2. Correggi usando una variabile d'appoggio e verifica con la trace table.
3. È possibile scambiare i due valori **senza** variabile d'appoggio, usando solo somme e sottrazioni? Scrivi la sequenza e verificala con la trace table.

### P2.03 · [CARTA]

**Pari o dispari.** Scrivi un algoritmo che legga un numero intero inserito dall'utente e determini se è pari o dispari, stampando un messaggio appropriato.

### P2.04 · [CARTA]

**Somma dei primi N numeri.** Scrivi un algoritmo che chieda all'utente di inserire un numero intero positivo N. Il programma deve calcolare e stampare la somma di tutti i numeri interi da 1 a N.

### P2.05 · [CARTA]

**Tabellina di un numero.** Chiedi un numero intero N e stampa la sua tabellina (da 1 a 10) nel formato `N x i = risultato`.

### P2.06 · [CARTA]

**Massimo tra tre numeri.** Scrivi un algoritmo che acquisisca tre numeri interi (A, B, C) e determini qual è il valore massimo, stampandolo a video.

### P2.07 · [FLOWGORITHM]

**Output giusto: formato e unità.** Un sensore di un forno industriale trasmette la temperatura in gradi Fahrenheit. Un tecnico scrive questo algoritmo per mostrarla al capo reparto in gradi Celsius (formula: C = (F − 32) × 5 / 9).

```text
variable f: float
variable c: float

input f
c ← f - 32 × 5 / 9
output c
```

1. Esegui l'algoritmo con `f = 212` (la temperatura di ebollizione dell'acqua). Che cosa stampa? Che cosa avrebbe dovuto stampare?
2. Trova l'errore e correggilo. Di che tipo di errore si tratta?
3. Anche con il calcolo corretto, l'output è poco utile per chi legge. Che cosa manca? Riscrivi l'istruzione `output` in modo che il risultato sia chiaro.
4. Individua un **vincolo** sul valore di `f` (esistono temperature impossibili) e descrivi come l'algoritmo dovrebbe reagire.

### P2.08 · [FLOWGORITHM]

**Validazione di un voto.** Un registro elettronico accetta soltanto voti interi da 1 a 10. Scrivi un algoritmo che chieda il voto e lo richieda finché non è valido; poi stampi `Voto registrato: ` seguito dal voto.

1. Scrivi **due versioni** con il solo `while`: (i) leggendo il voto prima del ciclo e di nuovo dentro il ciclo; (ii) assegnando a `voto` un valore non valido prima del ciclo, così da leggere una sola volta, dentro il ciclo. Quale ti sembra più leggibile? Perché?
2. Costruisci la trace table per la sequenza di input 12, 0, 7.
3. Esegui le due versioni in Flowgorithm con la stessa sequenza e confronta i risultati.

### P2.09 · [CARTA]

**Media di N numeri.** Chiedi all'utente quanti numeri vuole inserire (N). Successivamente, leggi N numeri (che possono essere decimali) e calcolane la media aritmetica.

### P2.10 · [CARTA]

**Calcolo del fattoriale.** Scrivi un algoritmo che calcoli il fattoriale di un numero intero positivo N inserito dall'utente (N! = 1 × 2 × 3 × … × N). Attenzione: il fattoriale di 0 è 1.

### P2.11 · [CARTA]

**Conteggio pari e dispari con sentinella.** Scrivi un algoritmo che continui a chiedere all'utente di inserire numeri interi finché non viene inserito il numero 0 (che funge da sentinella e non deve essere conteggiato). Il programma deve contare quanti numeri pari e quanti numeri dispari sono stati inseriti.

### P2.12 · [FLOWGORITHM]

**Caccia al bug.** L'algoritmo seguente dovrebbe contare quanti multipli di 3 ci sono tra 1 e N (N compreso).

```text
variable n: integer
variable i: integer
variable conta: integer

input n
i ← 1
while i < n do
    if i MOD 3 = 0 then
        conta ← conta + 1
    endif
end while
output conta
```

1. Costruisci la trace table con `n = 7`. Che cosa succede?
2. Individua **tutti** i difetti (sono tre) e per ciascuno indica quale proprietà dell'algoritmo o quale buona pratica viola.
3. Scrivi la versione corretta e verificala con la trace table per `n = 7` (risultato atteso: 2) e per `n = 9` (risultato atteso: 3). Quale dei due valori di prova ti permette di scoprire l'errore sul confine del ciclo?
4. Controlla in Flowgorithm.

### P2.13 · [CARTA]

**Tariffa del biglietto.** Un'azienda di trasporti applica queste tariffe: gratis fino a 5 anni; tariffa ridotta di 1,50 € da 6 a 17 anni; tariffa intera di 3,00 € da 18 a 64 anni; tariffa ridotta di 1,50 € da 65 anni in su. L'età deve essere compresa tra 0 e 120. Scrivi un algoritmo che legga l'età e stampi la tariffa oppure il messaggio `Età non valida`.

Oltre ai tre punti della consegna:

1. elenca i **valori ai confini** che devi controllare;
2. verifica con la trace table che ogni età valida finisca in **uno e un solo** ramo;
3. le due fasce a tariffa ridotta si possono unire in una sola condizione? Scrivila con gli operatori logici.

### P2.14 · [CARTA]

**Massimo Comune Divisore (algoritmo di Euclide).** Scrivi un algoritmo che calcoli il Massimo Comune Divisore (MCD) tra due numeri interi positivi A e B utilizzando l'algoritmo di Euclide (sottrazioni successive o modulo).

### P2.15 · [CARTA]

**Inversione di un numero.** Leggi un numero intero positivo e stampa il numero ottenuto invertendo l'ordine delle sue cifre (esempio: input 1234, output 4321).

### P2.16 · [CARTA]

**Scomposizione top-down: il parcheggio.** Un parcheggio a pagamento funziona così: all'ingresso, se ci sono posti liberi, la barriera si apre e il sistema registra l'ora di arrivo; all'uscita calcola l'importo (la prima mezz'ora è gratis, poi si pagano 1,20 € per ogni ora o frazione di ora), accetta il pagamento e apre la barriera.

1. Applica la scomposizione **top-down**: disegna l'albero dei sotto-problemi, su almeno tre livelli, fino a istruzioni elementari.
2. Individua un sotto-problema che potrebbe essere **riutilizzato** in punti diversi.
3. Scegli il sotto-problema "calcolo dell'importo" (la sosta è espressa in minuti, intero) e svolgi per esso i tre punti della consegna. *Suggerimento: puoi togliere 60 minuti alla volta finché ne restano.*

### P2.17 · [CARTA]

**Calcolatrice con menu.** Scrivi un algoritmo che presenti un menu con quattro operazioni (Addizione, Sottrazione, Moltiplicazione, Divisione). L'utente sceglie l'operazione e inserisce due numeri; il programma calcola e stampa il risultato (gestendo la divisione per zero). *Suggerimento: progetta prima il flusso di scelta del menu, poi ogni operazione come sotto-problema a parte.*

### P2.18 · [CARTA]

**Gestione voti di una classe.** Scrivi un algoritmo che gestisca i voti di una classe di N studenti. Il programma deve: (a) leggere N e poi i voti di ogni studente; (b) calcolare la media della classe; (c) per ciascuno studente, stabilire ed esprimere un giudizio (`Insufficiente` se voto < 6, `Sufficiente` se 6 ≤ voto < 8, `Buono` se voto ≥ 8). *Suggerimento: scomponi in due moduli — raccolta dati/media e assegnazione giudizio — poi componili.*

### P2.19 · [CARTA]

**Verifica numero primo.** Scrivi un algoritmo che verifichi se un numero intero N (maggiore di 1) inserito dall'utente è un numero primo. Un numero è primo se è divisibile solo per 1 e per se stesso.

### P2.20 · [CARTA]

**Validazione di una password.** Scrivi un algoritmo che validi una password secondo tre criteri indipendenti: (a) lunghezza minima 8 caratteri; (b) almeno un numero; (c) almeno una lettera maiuscola. Il programma stampa quali criteri sono soddisfatti e se la password è complessivamente valida. *Suggerimento: progetta ogni criterio separatamente prima di unirli nella logica finale.*

*Nota.* La sintassi di riferimento non ha le stringhe. Per questo problema puoi supporre di avere `variable pw: string`, la funzione `lunghezza(pw)`, l'accesso al carattere in posizione `i` con `pw[i]` (da 1 a `lunghezza(pw)`) e il confronto tra caratteri secondo l'ordine alfabetico e numerico (per esempio `pw[i] ≥ "0" and pw[i] ≤ "9"`).

## Sezione B — Quesiti di verifica

*Nei quesiti "Cosa produce" ogni istruzione `output` stampa su una riga. Scrivi l'output, poi eseguilo in Flowgorithm e confronta.*

### Q2.01 · Completa

*Banca di parole: assegnamento, costante, sovrascrive, tipo, variabile, indirizzo.*

Una ____ (1) è una porzione di memoria RAM identificata da un nome e destinata a contenere un valore di un certo ____ (2). L'istruzione `x ← x + 1` non è un'equazione matematica: è un ____ (3). Per eseguirla si legge il valore attuale di `x`, si calcola l'espressione e si ____ (4) la cella di `x` con il nuovo valore.

### Q2.02 · Completa

*Banca di parole: ovale, parallelogramma, rettangolo, rombo, due, tre, cerchio.*

Nel diagramma a blocchi INIZIO e FINE si disegnano con un ____ (1); le istruzioni di input e output con un ____ (2); le elaborazioni (assegnamenti e calcoli) con un ____ (3); le decisioni con un ____ (4), da cui escono esattamente ____ (5) frecce, una per SÌ e una per NO.

### Q2.03 · Completa

Il teorema di ____ (1) afferma che ogni algoritmo si può esprimere con tre sole strutture di controllo: la sequenza, la ____ (2), che sceglie il blocco da eseguire in base a una condizione, e l'____ (3), che ripete un blocco finché una condizione resta vera. Un ciclo che valuta la condizione prima del corpo si dice ____ (4) e può non eseguire il corpo nemmeno una volta; un ciclo che la valuta dopo il corpo lo esegue ____ (5) una volta.

### Q2.04 · Completa

*Banca di parole:* `MOD`, `≠`, `and`, `or`, `!`, `←`, `=`, `≥`.

Nella sintassi di riferimento il resto della divisione intera si ottiene con l'operatore ____ (1) e la condizione "diverso da" si scrive con il simbolo ____ (2). La condizione `n > 0 ____ (3) n < 10` è vera solo per i valori da 1 a 9, mentre `n < 0 ____ (4) n > 100` è vera per i valori esterni all'intervallo da 0 a 100. L'operatore ____ (5) inverte il valore di verità di una condizione.

### Q2.05 · Completa

L'algoritmo legge numeri interi finché non viene inserito 0 (escluso) e stampa la loro somma. Completa le parti mancanti.

```text
variable n: integer
variable somma: integer

somma ← ____ (1)
input n
while n ____ (2) 0 do
    somma ← ____ (3) + n
    input n
end while
output "Somma: ", somma
```

### Q2.06 · Cosa produce

```text
variable a: integer
variable b: integer
variable c: integer

a ← 4
b ← 7
c ← a
a ← b + 1
b ← c × 2
c ← a - b
output a
output b
output c
output a + b + c
```

### Q2.07 · Cosa produce

L'algoritmo legge due numeri `a` e `b`.

```text
variable a: integer
variable b: integer

input a
input b
if a > b or a = 0 then
    output "X"
else
    if a + b > 10 and !(b = 8) then
        output "Y"
    else
        output "Z"
    endif
endif
output "fine"
```

Scrivi l'output per ciascuna coppia di input (a, b): **(3, 2)**, **(4, 9)**, **(4, 8)**, **(5, 5)**.

### Q2.08 · Cosa produce

```text
variable i: integer
variable s: integer
variable c: integer

i ← 1
s ← 0
c ← 0
while i ≤ 10 do
    if i MOD 3 = 0 then
        s ← s + i
        c ← c + 1
    endif
    i ← i + 1
end while
output s
output c
output i
```

### Q2.09 · Cosa produce

```text
variable n: integer
variable pos: integer
variable neg: integer
variable ultimo: integer

pos ← 0
neg ← 0
input n
while n ≠ 0 do
    if n > 0 then
        pos ← pos + 1
    else
        neg ← neg + 1
    endif
    ultimo ← n
    input n
end while
output pos
output neg
output ultimo
```

1. Scrivi l'output se i numeri inseriti sono, nell'ordine: 5, -2, 8, 8, -1, 0.
2. Che cosa succede se il primo numero inserito è subito 0? Che cosa si può dire dell'ultimo `output`?

### Q2.10 · Rispondi in una frase

A cosa serve la trace table e quando conviene usarla?

**Parole da usare:** simulare · variabili · passo · errori

### Q2.11 · Rispondi in una frase

Qual è la differenza tra un ciclo `while` e un ciclo `do-while`?

**Parole da usare:** condizione · prima · dopo · almeno una volta

### Q2.12 · Rispondi in una frase

Perché conviene scomporre un problema complesso con il metodo top-down?

**Parole da usare:** sotto-problemi · verificare · riutilizzare

