# CAPITOLO 10: Selezione in C

## Introduzione e caso di studio

Un distributore automatico vende tre prodotti: acqua (0,50 €), caffè (0,90 €) e succo (1,20 €). Chi lo usa sceglie un prodotto e inserisce le monete. La macchina deve decidere: il prodotto esiste? Il credito basta? C'è un resto da restituire? Ogni risposta apre una strada diversa.

In un programma fatto di sola sequenza tutte le istruzioni vengono eseguite, sempre. Per **scegliere** quali istruzioni eseguire serve la **selezione**, che nel Capitolo 2 abbiamo disegnato con il rombo e scritto con `if … then … else … endif`. Il C mette a disposizione quattro strumenti: `if`, `if … else` (anche in cascata), `switch` e l'operatore condizionale `? :`.

## Definizioni chiave

* **Condizione:** espressione il cui valore decide quale strada prendere; è vera se **diversa da zero**, falsa se uguale a zero.
* **Blocco:** gruppo di istruzioni racchiuse tra parentesi graffe `{ }`, trattato come un'unica istruzione.
* **Selezione semplice:** se la condizione è vera si esegue un blocco, altrimenti lo si salta.
* **Selezione binaria (doppia):** due blocchi alternativi; se ne esegue sempre uno e uno solo.
* **Selezione multipla:** più di due alternative, ottenute con `else if` in cascata oppure con `switch`.
* **Annidamento:** una selezione contenuta in un ramo di un'altra selezione.
* **Fall-through:** in uno `switch`, proseguimento dell'esecuzione nel `case` successivo per la mancanza di `break`.

## 10.1 `if` e `if … else`

```c
if (condizione) {
    // istruzioni eseguite se la condizione è vera
}
```

```c
if (condizione) {
    // istruzioni eseguite se la condizione è vera
} else {
    // istruzioni eseguite se la condizione è falsa
}
```

![Flowchart della selezione semplice (if) e binaria (if else)](../immagini/cap10_selezione_if_ifelse.png)

Tre regole di scrittura:

* la condizione va **sempre tra parentesi tonde**;
* dopo la parentesi chiusa **non** si mette il punto e virgola;
* le graffe sono facoltative quando il blocco contiene una sola istruzione, ma in questo corso **si mettono sempre**: evitano gli errori della sezione 10.6.

Esempio: il distributore controlla il credito.

```c
if (credito >= prezzo) {
    printf("Erogazione in corso\n");
} else {
    printf("Credito insufficiente: mancano %d centesimi\n", prezzo - credito);
}
```

La condizione è `credito >= prezzo`: il caso in cui il credito è **esattamente uguale** al prezzo è un caso limite e deve finire nel ramo dell'erogazione. Scrivere `>` al posto di `>=` produrrebbe un distributore che rifiuta l'importo giusto.

## 10.2 Selezioni annidate

Un ramo può contenere un'altra selezione. Qui il resto viene controllato solo se il prodotto è stato erogato:

```c
if (credito >= prezzo) {
    printf("Erogazione in corso\n");
    if (credito > prezzo) {
        printf("Resto: %d centesimi\n", credito - prezzo);
    }
} else {
    printf("Credito insufficiente\n");
}
```

Con le selezioni annidate si possono distinguere tutti i casi di un problema. Questo programma trova il massimo tra tre numeri:

```c
#include <stdio.h>

int main(void) {
    int a, b, c;

    scanf("%d %d %d", &a, &b, &c);
    if (a >= b) {
        if (a >= c) {
            printf("%d\n", a);
        } else {
            printf("%d\n", c);
        }
    } else {
        if (b >= c) {
            printf("%d\n", b);
        } else {
            printf("%d\n", c);
        }
    }
    return 0;
}
```

L'indentazione mostra a colpo d'occhio a quale `if` appartiene ogni `else`. Ogni livello di annidamento rende però il codice più difficile da leggere: oltre i due o tre livelli conviene cambiare strategia (condizioni composte con `&&` e `||`, oppure la cascata della sezione 10.3).

### Controesempio: l'`else` ambiguo

```c
if (credito >= prezzo)
    if (resto > 0)
        printf("Ritira il resto\n");
else
    printf("Credito insufficiente\n");
```

L'indentazione fa credere che l'`else` appartenga al primo `if`. Il compilatore però ignora l'indentazione e applica una regola fissa: **un `else` si lega all'`if` più vicino che ne è ancora privo**, qui il secondo. Risultato: con credito sufficiente e resto zero il programma stampa `Credito insufficiente`; con credito insufficiente non stampa nulla. Il compilatore avvisa:

```text
warning: suggest explicit braces to avoid ambiguous 'else' [-Wdangling-else]
```

Con le graffe il problema non può nascere.

### Esercizio 10.1 — A che cosa serve?

Osserva il flowchart: legge tre numeri interi positivi e stampa una parola.

![Flowchart: legge tre numeri e stampa uno, due o tre](../immagini/cap10_flow_abc.png)

1. Esegui il flowchart a mano con (5, 5, 5), (5, 5, 8), (5, 8, 5), (3, 4, 5). Che cosa stampa in ciascun caso?
2. A che cosa serve? Se `a`, `b` e `c` sono le misure dei lati di un triangolo, sostituisci le tre parole con tre termini più significativi.
3. Traducilo in un programma C con selezioni annidate e verificalo con i quattro casi.
4. I tre numeri (2, 3, 10) non possono essere i lati di un triangolo. Quale controllo manca? Aggiungilo come prima selezione del programma, insieme al controllo che i tre valori siano positivi.
5. Quanti casi di prova servono, come minimo, per percorrere **tutte** le frecce del flowchart?

## 10.3 La cascata `else if`

Quando le alternative sono più di due e si escludono a vicenda, le selezioni annidate si scrivono in **cascata**:

```c
if (condizione1) {
    // blocco 1
} else if (condizione2) {
    // blocco 2
} else if (condizione3) {
    // blocco 3
} else {
    // blocco eseguito se nessuna condizione è vera
}
```

Le condizioni vengono valutate **dall'alto verso il basso**; appena una è vera si esegue il suo blocco e **le altre non vengono più controllate**. L'`else` finale raccoglie tutti i casi rimasti.

Il distributore ha una cella frigorifera: sotto i 2 °C le bevande rischiano di gelare, tra 2 e 6 °C la temperatura è regolare, fino a 10 °C serve attenzione, oltre scatta l'allarme.

```c
#include <stdio.h>

int main(void) {
    int t;   // temperatura della cella frigorifera in gradi

    scanf("%d", &t);
    if (t < 2) {
        printf("Troppo freddo\n");
    } else if (t <= 6) {
        printf("Regolare\n");
    } else if (t <= 10) {
        printf("Attenzione\n");
    } else {
        printf("Allarme\n");
    }
    return 0;
}
```

Poiché ogni condizione viene controllata solo se le precedenti sono false, nel secondo ramo non serve scrivere `t >= 2 && t <= 6`: se l'esecuzione è arrivata lì, `t >= 2` è già certo.

### Casi limite: i valori ai confini

Le fasce si verificano provando i valori **sui confini** e quelli immediatamente accanto:

| `t` | 1 | 2 | 6 | 7 | 10 | 11 |
|---|---|---|---|---|---|---|
| Output | Troppo freddo | Regolare | Regolare | Attenzione | Attenzione | Allarme |

Ogni valore deve finire in **una e una sola** fascia. Gli errori tipici sono `<` scambiato con `<=` (un confine finisce nella fascia sbagliata) e l'ordine sbagliato delle condizioni: scrivendo per prima `t <= 10`, le fasce "Troppo freddo" e "Regolare" non verrebbero mai raggiunte.

### Controesempio: `if` separati invece della cascata

```c
if (t <= 6)  { printf("Regolare\n"); }
if (t <= 10) { printf("Attenzione\n"); }
```

Senza `else` le due selezioni sono indipendenti: con `t = 4` vengono stampate **entrambe** le righe.

## 10.4 `switch`

Quando la scelta dipende dal confronto di **un'espressione intera con valori costanti** (la voce di un menu, un codice, un carattere), la cascata di `else if` si sostituisce con lo `switch`:

```c
switch (espressione) {
    case costante1:
        // istruzioni
        break;
    case costante2:
        // istruzioni
        break;
    default:
        // istruzioni eseguite se nessun case corrisponde
}
```

L'espressione viene valutata una sola volta; l'esecuzione **salta** al `case` con il valore corrispondente, oppure a `default` se non ce n'è nessuno. Il `break` fa uscire dallo `switch`.

Ecco il programma completo del distributore, con gli importi in **centesimi** (interi) per evitare gli errori di rappresentazione dei numeri reali:

```c
#include <stdio.h>

int main(void) {
    int scelta, prezzo, credito;   // importi in centesimi

    printf("Prodotto (1 acqua, 2 caffe', 3 succo): ");
    scanf("%d", &scelta);
    printf("Credito inserito (centesimi): ");
    scanf("%d", &credito);

    switch (scelta) {
        case 1:
            prezzo = 50;
            break;
        case 2:
            prezzo = 90;
            break;
        case 3:
            prezzo = 120;
            break;
        default:
            prezzo = 0;
    }

    if (prezzo == 0) {
        printf("Prodotto non disponibile\n");
    } else if (credito < prezzo) {
        printf("Credito insufficiente: mancano %d centesimi\n", prezzo - credito);
    } else {
        printf("Erogazione in corso\n");
        if (credito > prezzo) {
            printf("Resto: %d centesimi\n", credito - prezzo);
        }
    }
    return 0;
}
```

```text
Prodotto (1 acqua, 2 caffe', 3 succo): 1
Credito inserito (centesimi): 100
Erogazione in corso
Resto: 50 centesimi
```

```text
Prodotto (1 acqua, 2 caffe', 3 succo): 2
Credito inserito (centesimi): 50
Credito insufficiente: mancano 40 centesimi
```

```text
Prodotto (1 acqua, 2 caffe', 3 succo): 7
Credito inserito (centesimi): 50
Prodotto non disponibile
```

Il `default` gestisce il caso limite della scelta inesistente: senza di esso `prezzo` resterebbe non inizializzata.

### Senza `break`: il fall-through

Il `case` è solo un **punto di ingresso**. Se manca il `break`, l'esecuzione prosegue nelle istruzioni dei `case` successivi, senza più alcun confronto:

```c
int livello = 2;

switch (livello) {
    case 1:
        printf("uno\n");
    case 2:
        printf("due\n");
    case 3:
        printf("tre\n");
    default:
        printf("altro\n");
}
```

```text
due
tre
altro
```

Quasi sempre è una dimenticanza, e con `-Wextra` il compilatore la segnala (`this statement may fall through`). C'è però un uso corretto e frequente: **raggruppare più valori che richiedono le stesse istruzioni**, lasciando i `case` vuoti uno sotto l'altro.

```c
switch (mese) {
    case 4:
    case 6:
    case 9:
    case 11:
        giorni = 30;
        break;
    case 2:
        giorni = 28;
        break;
    default:
        giorni = 31;
}
```

### Limiti dello `switch`

* L'espressione deve essere di tipo intero (`int`, `char`, …): niente `float`, `double` o stringhe.
* Ogni `case` vuole una **costante**: niente variabili e niente intervalli (`case x > 5:` non esiste).
* Per fasce di valori e condizioni composte si usa la cascata `else if`.

| | Cascata `else if` | `switch` |
|---|---|---|
| Tipo di condizione | qualunque espressione | uguaglianza con costanti intere |
| Fasce e intervalli | sì | no |
| Più valori, stesse istruzioni | con `\|\|` | `case` raggruppati |
| Caso "tutti gli altri" | `else` finale | `default` |
| Uso tipico | classificare un valore | menu, codici, caratteri |

## 10.5 L'operatore condizionale `? :`

L'operatore condizionale (o **ternario**, perché ha tre operandi) è una selezione che produce **un valore**:

```c
condizione ? valore_se_vera : valore_se_falsa
```

```c
#include <stdio.h>

int main(void) {
    int a = 10, b = 7, massimo;

    printf("%d\n", (a == 1) ? 20 : 30);
    printf("%d\n", (a == 10) ? 20 : 30);
    massimo = (a > b) ? a : b;
    printf("%d\n", massimo);
    printf("%d %s\n", b, (b == 1) ? "moneta" : "monete");
    return 0;
}
```

```text
30
20
10
7 monete
```

È comodo quando si deve **scegliere tra due valori** dentro un'espressione, come per il singolare e il plurale nell'ultima riga. Ha però tre difetti: è poco leggibile, è difficile da seguire con il debugger e, annidato, diventa incomprensibile. Regola: si usa solo per scelte brevi tra due valori; per scegliere tra due **azioni** si usa `if … else`.

## 10.6 Errori classici

```c
int credito = 30;

if (credito = 0)
    printf("Nessun credito\n");
if (credito > 100);
    printf("Credito alto\n");
if (credito < 50)
    printf("Credito basso\n");
    printf("Inserire altre monete\n");
```

```text
Credito alto
Credito basso
Inserire altre monete
```

Il frammento contiene tre errori, e tutti e tre compilano.

1. **`=` al posto di `==`.** `credito = 0` assegna 0 a `credito` e vale 0, cioè falso: il messaggio non viene stampato, e in più il credito è stato azzerato.
2. **Il punto e virgola dopo la condizione.** `if (credito > 100);` è una selezione il cui blocco è un'istruzione vuota. La `printf` che segue non dipende più dall'`if` e viene eseguita sempre.
3. **Le graffe mancanti.** Senza graffe l'`if` controlla **una sola istruzione**. La seconda `printf` è indentata come se facesse parte del blocco, ma viene eseguita in ogni caso.

Con `-Wall -Wextra` il compilatore segnala tutti e tre i punti (`suggest parentheses around assignment used as truth value`, `suggest braces around empty body`, `this 'if' clause does not guard...`). Sono avvisi, non errori: l'eseguibile viene prodotto lo stesso. Per questo la regola del corso è **zero avvisi**.

Altri errori frequenti:

* **condizioni che si sovrappongono o lasciano buchi** (un valore finisce in due fasce, o in nessuna);
* **`break` dimenticato** in uno `switch`;
* **confronto tra reali con `==`** (Capitolo 8): si lavora con interi, per esempio in centesimi, oppure con una tolleranza;
* **selezione inutile:** `if (x > 0) { positivo = 1; } else { positivo = 0; }` si scrive semplicemente `positivo = x > 0;`.

### Esercizio 10.2 — La qualità del segnale Wi-Fi

Un'app per tecnici di rete misura la potenza del segnale Wi-Fi ricevuto, in dBm: un numero intero **negativo**, tanto migliore quanto più è vicino a zero. Insieme alla potenza l'app registra il nome della rete, il canale (da 1 a 13) e la marca del router. La classificazione è: da −50 in su *ottimo*; da −51 a −60 *buono*; da −61 a −70 *sufficiente*; da −71 a −90 *scarso*; sotto −90 *assente*. Un valore maggiore di 0 o minore di −120 indica un errore di misura.

1. Quali dati servono alla classificazione e quali sono **rumore**? Quali sono i **vincoli** sul dato utile?
2. Elenca tutti i valori ai confini e, per ciascuno, la risposta attesa.
3. Scrivi il programma con una cascata `else if`: legge la potenza e stampa la classificazione oppure `Misura non valida`. In che ordine conviene scrivere le condizioni per non doverle scrivere doppie?
4. Aggiungi la lettura del canale e, con uno `switch`, stampa `Canale consigliato` per i canali 1, 6 e 11, `Canale sovrapposto` per gli altri canali validi e `Canale non valido` in tutti gli altri casi.
5. Un compagno ha scritto `if (-60 <= p <= -51)`. Che cosa succede? Che cosa dice il compilatore?

## Domande di comprensione

1. Quando una condizione è considerata vera in C? Che cosa stampa `if (5) printf("A"); else printf("B");`?
2. Che differenza c'è tra due `if` separati e un `if … else if`? Fai un esempio in cui danno output diversi.
3. A quale `if` si lega un `else`? Come si evita ogni ambiguità?
4. Come si verificano le fasce di una cascata `else if`? Che cosa sono i valori ai confini?
5. Come funziona lo `switch`? Che cosa succede se manca un `break`? Quando la mancanza del `break` è voluta?
6. In quali casi non si può usare lo `switch` e bisogna usare la cascata `else if`?
7. Che cosa fa l'operatore `? :`? Quando conviene usarlo e quando no?
8. Elenca tre errori di selezione che il compilatore non considera errori ma solo avvisi.

