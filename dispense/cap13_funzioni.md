# CAPITOLO 13: Funzioni proprie

## Introduzione e caso di studio

Un gruppo di studenti vuole costruire una **calcolatrice** da riga di comando. Parte con tre operazioni: la somma, il massimo di due numeri, il quoziente e il resto di una divisione. Poi arrivano le richieste: il fattoriale, l'MCD, la conversione in binario, una potenza. Il `main` cresce fino a duecento righe. Il pezzo che legge un numero e controlla che sia positivo compare cinque volte, quasi uguale, e quando se ne scopre l'errore bisogna correggerlo cinque volte. Il menu è copiato in due punti. Nessuno riesce più a leggere il programma per intero.

Nel Capitolo 12 abbiamo usato funzioni scritte da altri: `printf`, `sqrt`, `rand`. Ora impariamo a scrivere le nostre. Una funzione dà un **nome** a un pezzo di programma: lo si scrive una volta e lo si usa quante volte serve; lo si prova da solo; lo si cambia in un posto solo. Il `main` diventa il **direttore** che chiama gli specialisti.

In questo capitolo vediamo come si scrive e si chiama una funzione, che cosa succede in memoria a ogni chiamata (la **pila** e i **record di attivazione**), come una funzione può chiamare sé stessa (la **ricorsione**), dove vivono le variabili e per quanto tempo, che cosa sono i **puntatori** e come permettono a una funzione di modificare le variabili di chi la chiama. Alla fine dividiamo il programma in più **file**, con un file di intestazione (*header*) e una libreria personale.

## Definizioni chiave

* **Sottoprogramma:** blocco di codice con un nome, zero o più **parametri** e al più un **valore restituito**. Si distinguono la **funzione**, che restituisce un valore, e la **procedura**, che non ne restituisce. In C sono tutte funzioni: una procedura è una funzione `void`.
* **Prototipo (dichiarazione, o firma):** riga che dice come si chiama una funzione, di che tipo sono i parametri e il risultato; permette di chiamarla prima della sua definizione.
* **Definizione:** il codice completo della funzione: l'**intestazione** (o testata), cioè la prima riga, e il **corpo** tra graffe.
* **Chiamata (o invocazione):** messa in esecuzione della funzione, in un'espressione o in un'istruzione. Chi chiama è il **chiamante**, la funzione chiamata è il **chiamato**.
* **Parametri formali e attuali:** i formali sono le variabili elencate nell'intestazione, e fanno da variabili locali della funzione; gli attuali (o *argomenti*) sono i valori passati nella chiamata.
* **`void`:** tipo che indica «nessun valore»: una funzione `void` non restituisce niente.
* **Passaggio per valore:** la funzione riceve una **copia** degli argomenti; modificarla non cambia l'originale.
* **Segmenti:** le parti in cui è divisa la memoria di un programma in esecuzione: codice, dati, heap, pila.
* **Pila (*stack*):** segmento di memoria, gestito con la logica LIFO, in cui si impilano i record di attivazione delle funzioni in esecuzione.
* **Record di attivazione (RDA):** blocco di memoria creato a ogni chiamata, che contiene i parametri, le variabili locali, il valore di ritorno e l'indirizzo a cui tornare.
* **Ricorsione:** tecnica in cui una funzione chiama sé stessa; ha un **caso base** (si ferma) e un **passo ricorsivo** (si avvicina al caso base).
* **Ambito (*scope*) o visibilità:** la parte di programma in cui un nome è visibile.
* **Tempo di vita (durata, *life-time*):** il periodo dell'esecuzione in cui una variabile esiste in memoria.
* **Mascheramento (*shadowing*):** una variabile dichiarata in un blocco interno nasconde una variabile omonima esterna.
* **Puntatore:** variabile che contiene l'**indirizzo** di un'altra variabile.
* **Passaggio per indirizzo:** la funzione riceve gli indirizzi delle variabili e può modificarle.
* **Modulo:** coppia di file (l'*header* `.h`, il file sorgente con i prototipi, e il `.c` con le definizioni) che raccoglie funzioni dello stesso argomento. Attenzione ai nomi: l'**intestazione** di una funzione è la sua prima riga, il **file di intestazione** (*header*) è il file `.h`.

## 13.1 Dalle funzioni degli altri alle nostre

### Scomporre un problema

Nel Capitolo 2 (sezione 2.2) abbiamo scomposto un problema in sotto-problemi, dall'alto verso il basso (*top-down*). Ogni sotto-problema che ha un nome e un compito preciso diventa una funzione. La calcolatrice si scompone così:

| Compito | Funzione | Riceve | Restituisce |
|---|---|---|---|
| mostrare il menu | `stampa_menu` | niente | niente |
| sommare | `somma` | due interi | un intero |
| trovare il maggiore | `massimo` | due interi | un intero |
| dire se un numero è primo | `e_primo` | un intero | 1 o 0 |

Perché vale la pena di scrivere **sottoprogrammi**:

* **riuso:** un pezzo di codice si scrive una volta e si chiama quante volte serve, senza copie;
* **top-down e modularità:** ogni sotto-problema diventa una funzione con un compito preciso;
* **leggibilità e manutenzione:** il nome dice che cosa fa la funzione, e un errore si corregge in un posto solo;
* **prove:** ogni funzione si prova da sola, con i suoi casi limite;
* **lavoro di gruppo:** persone diverse scrivono funzioni diverse.

Due cose, invece, le funzioni **non** fanno: non rendono il programma più **veloce** (ogni chiamata costa un po' di lavoro in più, sezione 13.3) e non fanno **risparmiare memoria**. Si usano perché il programma diventa più chiaro e più facile da correggere.

### Com'è fatta una funzione

```c
int quadrato(int n) {
    return n * n;
}
```

| Parte | Nell'esempio | Significato |
|---|---|---|
| tipo del risultato | `int` | il tipo del valore che la funzione restituisce |
| nome | `quadrato` | come la si chiama |
| parametri formali | `int n` | variabili che ricevono i dati; ognuna ha il suo tipo |
| corpo | `{ … }` | le istruzioni da eseguire |
| `return` | `return n * n;` | termina la funzione e consegna il risultato a chi l'ha chiamata |

Le prime tre parti formano l'**intestazione** (o **testata**) della funzione, `int quadrato(int n)`: la parte dichiarativa, che dice com'è fatta la funzione. Il corpo dice che cosa fa.

Si chiama scrivendo il nome seguito dagli argomenti tra parentesi, dentro un'espressione. La chiamata si dice anche **invocazione**:

```c
#include <stdio.h>

int quadrato(int n) {
    return n * n;
}

int main(void) {
    int x = 7;

    printf("%d\n", quadrato(x));
    printf("%d\n", quadrato(x + 1));
    return 0;
}
```

```text
49
64
```

La chiamata `quadrato(x + 1)` è un'espressione: prima si calcola `x + 1` (8), poi il valore viene **copiato** nel parametro `n`, poi si esegue il corpo, e il valore restituito prende il posto della chiamata. Anche `main` è una funzione: la chiama il sistema operativo.

### Prototipo e ordine delle funzioni

Il compilatore legge il file dall'alto verso il basso e deve conoscere una funzione **prima** di vederne la chiamata. Ci sono due modi per soddisfarlo:

1. definire tutte le funzioni **prima** del `main`;
2. scrivere in cima i **prototipi** e mettere il `main` per primo, con le definizioni dopo.

Noi usiamo il secondo, perché il programma si legge dall'alto: prima il `main`, che racconta cosa si fa, poi i dettagli. Un prototipo è l'intestazione della definizione, terminata da `;`. Si chiama anche **firma** della funzione, perché dice al compilatore come va usata: nome, tipi dei parametri, tipo del risultato. Nel prototipo i nomi dei parametri si possono omettere (`int somma(int, int);`), ma conviene scriverli perché spiegano a che cosa servono; nella definizione, invece, sono obbligatori. Prototipo e definizione devono **coincidere** nel tipo del risultato e nei tipi dei parametri.

```c
#include <stdio.h>

void stampa_menu(void);
int somma(int a, int b);
int massimo(int a, int b);

int main(void) {
    int scelta, x, y;

    stampa_menu();
    scanf("%d %d %d", &scelta, &x, &y);
    if (scelta == 1)
        printf("Somma: %d\n", somma(x, y));
    else if (scelta == 2)
        printf("Massimo: %d\n", massimo(x, y));
    else
        printf("Scelta non valida\n");
    return 0;
}

void stampa_menu(void) {
    printf("1) somma\n");
    printf("2) massimo\n");
}

int somma(int a, int b) {
    return a + b;
}

int massimo(int a, int b) {
    return a > b ? a : b;
}
```

```text
INPUT
2 7 4
OUTPUT
1) somma
2) massimo
Massimo: 7
```

Il prototipo di `stampa_menu` ha `void` tra le parentesi: **nessun parametro**. Il tipo `void` davanti al nome significa: **nessun risultato**. Una funzione `void` fa qualcosa (stampa, modifica) ma non restituisce un valore: non si può usare dentro un'espressione.

Molti linguaggi (per esempio il Pascal) distinguono due tipi di sottoprogramma: la **funzione**, che restituisce un valore, e la **procedura**, che esegue un compito senza restituire niente. In C esistono solo funzioni, ma il nome resta: una funzione `void` come `stampa_menu` è una **procedura**.

In codice vecchio si trova a volte `int f()` con le parentesi vuote: in C significa «parametri non specificati», e il compilatore non controlla gli argomenti. Per dire «nessun parametro» si scrive `void` tra le parentesi, come in `stampa_menu(void)` e `main(void)`.

> ### Direttive, istruzioni e funzioni
>
> Il programma della calcolatrice contiene tre cose diverse, che ora conviene distinguere:
>
> | | Direttiva | Istruzione | Funzione |
> |---|---|---|---|
> | Esempio | `#include <stdio.h>`, `#define MAX 10` | `x = somma(3, 4);`, `if`, `for`, `return` | `int somma(int a, int b) { … }` |
> | Chi la elabora | il **preprocessore**, **prima** della compilazione (Capitolo 5) | il programma, durante l'**esecuzione** | il compilatore la traduce; viene eseguita quando qualcuno la **chiama** |
> | Come si riconosce | comincia con `#` | è dentro il corpo di una funzione | ha intestazione e corpo tra graffe |
> | Punto e virgola | **no** | **sì** | **no** dopo la definizione; **sì** dopo il prototipo |
> | Produce codice eseguibile | no: modifica il testo del sorgente | sì | sì, un blocco di istruzioni con un nome |
>
> Una direttiva agisce sul **testo** del programma prima che venga compilato (`#include` copia un file, `#define` sostituisce un nome); un'istruzione è un **passo** del programma; una funzione **raggruppa** istruzioni sotto un nome per riusarle. Il prototipo è una **dichiarazione**: non produce codice, informa il compilatore.

### Parametri formali e attuali

Nella definizione `int somma(int a, int b)` le variabili `a` e `b` sono i parametri **formali**: compaiono nell'intestazione (e nel prototipo) e sono **variabili locali** della funzione, che all'inizio della chiamata ricevono i valori degli argomenti. Nella chiamata `somma(x, y)` i valori `x` e `y` sono i parametri **attuali** (o *argomenti*). I parametri sono il canale con cui il chiamante passa le informazioni al chiamato. Valgono tre regole:

* la corrispondenza è **per posizione**: il primo argomento va nel primo parametro, non importano i nomi;
* se i tipi sono diversi il valore viene **convertito** (come nelle conversioni del Capitolo 8): passando un `int` a un parametro `double` il valore diventa `double`;
* gli argomenti sono **espressioni**: `somma(2 * x, y - 1)` è valida, ed è anche valida la composizione `massimo(a, massimo(b, c))`, che trova il maggiore di tre numeri.

### `return`

`return` fa due cose: **termina subito** la funzione e consegna un valore. Una funzione può avere più `return`: quando se ne esegue uno, le istruzioni successive non vengono eseguite. Riprendiamo la ricerca dei numeri primi della sezione 11.5, come funzione che restituisce 1 (vero) o 0 (falso):

```c
int e_primo(int n) {
    int d;

    if (n < 2)
        return 0;
    for (d = 2; d * d <= n; d++)
        if (n % d == 0)
            return 0;
    return 1;
}
```

Non serve più il flag del Capitolo 11: appena si trova un divisore, `return 0` esce dalla funzione e dal ciclo. Il `main` la usa come una condizione: `if (e_primo(x))`. In una funzione `void` si può scrivere `return;` senza valore per uscire in anticipo.

> **Un valore restituito si può ignorare.** `printf` restituisce il numero di caratteri stampati, e nessuno lo usa. Se invece una funzione calcola un risultato e il chiamante non lo usa, di solito è un errore: il lavoro è andato perso.

### Errori frequenti

**1. Dimenticare il `return`.**

```c
int doppio(int n) {
    n * 2;
}
```

```text
warning: statement with no effect [-Wunused-value]
warning: control reaches end of non-void function [-Wreturn-type]
```

`n * 2;` calcola un valore e lo butta via; la funzione finisce senza restituire niente, e il chiamante riceve un valore casuale. Compilare con `-Wall` serve proprio a vedere questi avvisi: **nessun avviso** deve restare.

**2. Chiamare una funzione senza averla dichiarata.** Se `quadrato(5)` compare nel `main` e la definizione sta dopo, senza prototipo:

```text
warning: implicit declaration of function 'quadrato' [-Wimplicit-function-declaration]
```

**3. Numero sbagliato di argomenti.** `somma(3)` per una funzione con due parametri:

```text
error: too few arguments to function 'somma'
```

**4. Mettere il tipo nella chiamata.** `somma(int x, y)` è la sintassi di una definizione, non di una chiamata: nella chiamata si scrivono solo i valori.

**5. Un solo risultato.** Una funzione restituisce **al più un valore**. Se ne servono due (il quoziente *e* il resto di una divisione) il `return` non basta: servono i puntatori, che vedremo nella sezione 13.7.

**6. Prototipo e definizione diversi.** Il prototipo promette `int media(int a, int b);`, ma poi la definizione comincia con `double media(int a, int b)`:

```text
error: conflicting types for 'media'
note: previous declaration of 'media' was here
```

Il compilatore ha già usato il prototipo per tradurre le chiamate e trova una definizione che non gli corrisponde. Si corregge rendendo uguali le due righe: tipo del risultato, numero e tipi dei parametri. Lo stesso errore compare quando una funzione dichiarata `int` viene definita `void`, o viceversa.

**7. Nomi dei parametri mancanti nella definizione.** `int somma(int, int b) { … }`:

```text
error: parameter name omitted
```

Nel prototipo i nomi si possono omettere, nella definizione no: senza nome il corpo non potrebbe usare il parametro.

### Esercizio 13.1 — La gita scolastica

Una classe organizza una gita: il pullman costa una cifra fissa, l'ingresso al museo costa a persona, e gli studenti pagano una quota uguale. Per i soli studenti che hanno la certificazione ISEE l'ingresso è ridotto del 50 %.

1. Scomponi il problema in funzioni (nome, parametri, risultato) e scrivi i **prototipi**. Quali compiti compaiono più di una volta?
2. Scrivi il programma con il `main` che legge i dati e chiama le funzioni. Quali **casi limite** vanno provati (zero partecipanti, nessuno con ISEE, tutti con ISEE)?
3. Quali dati del testo sono inutili? Dove va il controllo dei dati non validi: nel `main` o nelle funzioni? Perché?

## 13.2 Il passaggio per valore

Proviamo a scrivere una funzione che scambia due numeri.

```c
#include <stdio.h>

void scambia(int a, int b);

int main(void) {
    int x = 3, y = 5;

    scambia(x, y);
    printf("fuori: %d %d\n", x, y);
    return 0;
}

void scambia(int a, int b) {
    int t;

    t = a;
    a = b;
    b = t;
    printf("dentro: %d %d\n", a, b);
}
```

```text
dentro: 5 3
fuori: 3 5
```

Dentro la funzione lo scambio è riuscito; fuori no. Il motivo è il **passaggio per valore**: quando si chiama `scambia(x, y)`, i valori di `x` e `y` vengono **copiati** in `a` e `b`, che sono variabili nuove, distinte da quelle del `main`. Lo scambio avviene tra le copie, e alla fine della funzione le copie spariscono.

| Variabile | Appartiene a | Valore prima | Valore dopo lo scambio |
|---|---|---|---|
| `x` | `main` | 3 | 3 |
| `y` | `main` | 5 | 5 |
| `a` | `scambia` | 3 (copia di `x`) | 5 |
| `b` | `scambia` | 5 (copia di `y`) | 3 |

La figura mostra la **pila** (sezione 13.3) nei tre momenti. Ogni chiamata ha il suo blocco di memoria, disegnato come una fascia: a sinistra c'è la chiamata, con i valori passati, dentro le variabili. `a` e `b` sono variabili **diverse** da `x` e `y`, in un'altra fascia; quando `scambia` termina, la sua fascia viene eliminata (è barrata) e `x` e `y` non sono cambiate.

![La pila durante scambia(3, 5): a e b sono copie di x e y; lo scambio avviene tra le copie, che spariscono al ritorno](../immagini/cap13_pila_scambia_valore.png)

Questa è una **protezione**: una funzione non può rovinare per errore le variabili di chi la chiama. Ma è anche un limite: con il solo `return` una funzione restituisce un solo valore e non può modificare le variabili del `main`. Come fa allora `scanf` a scrivere dentro `x`? Perché riceve non il valore, ma l'**indirizzo** di `x` (è il significato di `&x`). Lo vedremo nelle sezioni 13.6 e 13.7. Prima, però, vogliamo capire che cosa succede esattamente in memoria a ogni chiamata.

## 13.3 L'ambiente di esecuzione: la pila e i record di attivazione

Quando un programma parte, il sistema operativo gli assegna della memoria divisa in parti, dette **segmenti**. L'insieme dei segmenti è l'**ambiente di esecuzione** del programma.

| Segmento | Nome inglese | Che cosa contiene |
|---|---|---|
| **Codice** | *code* o *text* | il codice macchina del programma, già compilato, e le costanti come le stringhe tra virgolette; è di sola lettura |
| **Dati** (statici) | *data* | le variabili globali e `static` (sezione 13.5) |
| **Heap** | *heap* | la memoria richiesta durante l'esecuzione, le variabili **dinamiche** (Capitolo 18) |
| **Pila** | *stack* | i dati delle funzioni in esecuzione: i record di attivazione |

Per ogni chiamata di funzione il programma crea nella pila un blocco, il **record di attivazione** (RDA): la struttura che contiene tutta la memoria necessaria per eseguire quella chiamata, cioè:

* i **parametri** formali (le copie degli argomenti);
* le **variabili locali**;
* lo spazio per il **valore di ritorno**, se la funzione non è `void`;
* l'**indirizzo di ritorno**: il punto del chiamante da cui riprendere quando la funzione finisce.

La funzione che chiama si chiama **chiamante**, quella chiamata **chiamato**. Un RDA nasce quando si chiama e **sparisce** quando la funzione termina. Gli RDA si impilano uno sopra l'altro: l'ultimo arrivato è il primo a uscire (*last in, first out*, **LIFO**); per questo si parla di **pila**, come una pila di piatti. Il contrario è la **coda** (*queue*): il primo arrivato è il primo a uscire (*first in, first out*, **FIFO**), come la fila alla cassa.

Il **processo di chiamata**, passo per passo:

1. il chiamante calcola il valore degli argomenti;
2. nella pila si crea l'RDA del chiamato e i valori vengono **copiati** nei parametri formali;
3. si salva l'indirizzo di ritorno e il controllo passa al chiamato;
4. il chiamato esegue il corpo, lavorando sulle **sue** variabili;
5. con `return` (o alla graffa finale) il valore di ritorno viene consegnato al chiamante, l'RDA viene **rimosso** e la pila recupera tutto il suo spazio;
6. il chiamante riprende dall'indirizzo di ritorno, cioè subito dopo la chiamata.

Seguiamo un programma con tre funzioni:

```c
#include <stdio.h>

int doppio(int x);
int somma_doppi(int a, int b);

int main(void) {
    int r;

    r = somma_doppi(3, 4);
    printf("risultato %d\n", r);
    return 0;
}

int somma_doppi(int a, int b) {
    int s;

    s = doppio(a) + doppio(b);
    return s;
}

int doppio(int x) {
    return x * 2;
}
```

```text
risultato 14
```

| Passo | Che cosa succede | La pila (dal basso verso l'alto) |
|---|---|---|
| 1 | parte `main` | `main` (r = ?) |
| 2 | `main` chiama `somma_doppi(3, 4)` | `main`, `somma_doppi` (a = 3, b = 4, s = ?) |
| 3 | `somma_doppi` chiama `doppio(3)` | `main`, `somma_doppi`, `doppio` (x = 3) |
| 4 | `doppio` restituisce 6: il suo RDA sparisce | `main`, `somma_doppi` |
| 5 | `somma_doppi` chiama `doppio(4)` | `main`, `somma_doppi`, `doppio` (x = 4) |
| 6 | `doppio` restituisce 8: il suo RDA sparisce | `main`, `somma_doppi` (s = 14 dopo la somma) |
| 7 | `somma_doppi` restituisce 14 | `main` (r = 14) |

La figura mostra la pila al passo 3:

![La pila delle chiamate mentre doppio(3) è in esecuzione](../immagini/cap13_pila_chiamate.png)

Dove si trova la pila? Nella figura seguente la memoria del programma è disegnata come una **mappa**: ogni quadretto è un **byte** e ogni riga ne contiene 16. L'indirizzo di un quadretto si legge come nella tabella ASCII del Capitolo 8: si accosta l'intestazione della **riga** (la parte alta, a sinistra) alla cifra della **colonna** (la parte bassa, in alto). Gli indirizzi bassi stanno in alto. Si vedono i quattro segmenti: il codice, con la stringa costante `"risultato %d
"` (14 byte, compreso il terminatore), i dati statici (vuoti: il programma non ha variabili globali), lo heap e la pila con i tre RDA del passo 3, che occupano i 56 byte calcolati più avanti in «Quanto è grande un RDA». La pila parte dagli indirizzi alti e cresce verso quelli bassi: nella mappa, verso l'alto.

![Mappa della memoria del programma somma_doppi: segmento codice, dati, heap e pila con i tre RDA del passo 3](../immagini/cap13_mappa_segmenti.png)

Questo spiega tre fatti già incontrati:

* ogni chiamata ha le **sue** variabili: la `x` di `doppio` non c'entra con altre variabili chiamate `x`;
* le variabili locali **spariscono** quando la funzione termina, e per questo `scambia` non poteva modificare `x` e `y`;
* l'**indirizzo di ritorno** dice dove riprendere: lo stesso `doppio` viene chiamato da due punti diversi e torna sempre al punto giusto.

> ### 📘 Approfondimento – Vedere la pila
>
> Possiamo stampare l'indirizzo di una variabile con `%p` e `&` (il cast `(void *)` serve a `printf`; lo spiegheremo nella sezione 13.6):
>
> ```c
> #include <stdio.h>
>
> int doppio(int x) {
>     printf("  doppio:      x a %p\n", (void *)&x);
>     return x * 2;
> }
>
> int somma_doppi(int a, int b) {
>     int s;
>
>     printf("  somma_doppi: a a %p\n", (void *)&a);
>     s = doppio(a) + doppio(b);
>     return s;
> }
>
> int main(void) {
>     int r;
>
>     printf("  main:        r a %p\n", (void *)&r);
>     r = somma_doppi(3, 4);
>     printf("risultato %d\n", r);
>     return 0;
> }
> ```
>
> Esempio di output (gli indirizzi cambiano da un computer all'altro):
>
> ```text
>   main:        r a 000000000061fe4c
>   somma_doppi: a a 000000000061fe20
>   doppio:      x a 000000000061fdd0
>   doppio:      x a 000000000061fdd0
> risultato 14
> ```
>
> Gli indirizzi **scendono**: ogni RDA nuovo si trova a un indirizzo più basso di quello del chiamante (su questi computer la pila cresce verso gli indirizzi bassi). E le due chiamate a `doppio` usano **lo stesso indirizzo**: il primo RDA è sparito e il secondo ha riutilizzato lo stesso posto.

### Quanto è grande un RDA

La dimensione di un RDA si calcola sommando i suoi pezzi:

```text
RDA = parametri + variabili locali + valore di ritorno (se non è void) + indirizzo di ritorno
```

Usiamo un **modello** di computer a 64 bit con queste dimensioni:

| Che cosa | Byte |
|---|---:|
| `char` | 1 |
| `int`, `float` | 4 |
| `double`, `long long` | 8 |
| un indirizzo: un puntatore (sezione 13.6) o l'indirizzo di ritorno | 8 |

Il programma di `somma_doppi`:

| Funzione | Parametri | Locali | Valore di ritorno | Indirizzo di ritorno | Totale |
|---|---|---|---|---|---:|
| `main` | nessuno: 0 | `r`: 4 | `int`: 4 | 8 | 16 |
| `somma_doppi` | `a`, `b`: 2 · 4 = 8 | `s`: 4 | `int`: 4 | 8 | 24 |
| `doppio` | `x`: 4 | nessuna: 0 | `int`: 4 | 8 | 16 |

Al passo 3 la pila contiene i tre RDA: 16 + 24 + 16 = **56 byte**. Altri due esempi:

```c
void stampa_riga(char c, int n) {
    int i;

    for (i = 0; i < n; i++)
        putchar(c);
    putchar('\n');
}

double media3(double a, double b, double c) {
    double m;

    m = (a + b + c) / 3;
    return m;
}
```

* `stampa_riga`: parametri 1 + 4 = 5, locale `i` 4, nessun valore di ritorno (è una procedura), indirizzo di ritorno 8: **17 byte**;
* `media3`: parametri 3 · 8 = 24, locale `m` 8, valore di ritorno `double` 8, indirizzo di ritorno 8: **48 byte**.

Alcuni fatti che seguono da questo modello:

* la dimensione di un RDA si conosce **già in compilazione**: il compilatore vede quanti parametri e quante variabili ha la funzione e di che tipo sono. Durante l'esecuzione cambia soltanto **quanti** RDA ci sono nella pila;
* una stessa funzione può avere **più RDA** contemporaneamente nella pila: succede con la ricorsione (sezione 13.4);
* finché il programma è in esecuzione la pila contiene **almeno un RDA**, quello di `main`;
* quando una funzione termina, la pila recupera esattamente lo spazio del suo RDA, che verrà riusato dalla chiamata successiva: le variabili locali, grazie alla pila, **riusano** la memoria.

Il modello è una semplificazione: il compilatore vero aggiunge spazio per i registri salvati e per allineare i dati, e nel riquadro precedente gli RDA reali risultano più grandi. Ma i pezzi sono quelli, e il calcolo mostra come crescono la pila e la memoria usata.

### Esercizio 13.2 — La pila a mano

Un ristorante calcola il conto con queste funzioni:

```c
int con_servizio(int importo) {
    return importo + importo / 10;
}

int totale(int primo, int secondo) {
    int p, s;

    p = con_servizio(primo);
    s = con_servizio(secondo);
    return p + s;
}
```

Il `main` chiama `totale(20, 30)`.

1. Elenca **in ordine** tutte le chiamate e tutti i ritorni, con i valori restituiti.
2. Disegna la pila nel momento in cui `con_servizio(30)` sta per restituire il suo valore: quali RDA ci sono e che cosa contengono (parametri, variabili locali)?
3. Quante volte viene creato un RDA per `con_servizio` durante l'esecuzione? Quando sparisce il primo?
4. Quanti RDA al massimo sono presenti contemporaneamente nella pila, `main` compreso?
5. Con il modello della sezione (`int` 4 byte, indirizzi 8 byte) calcola la dimensione dell'RDA di `con_servizio` e di `totale`, indicando i singoli termini. Quanti byte occupa la pila nel momento del punto 2, se l'RDA di `main` è di 16 byte?

## 13.4 Funzioni ricorsive

Per contare i file contenuti in una cartella si contano quelli della cartella e poi, per ogni sottocartella, si fa **la stessa cosa**: lo stesso problema, su una cartella più piccola. Il processo si ferma quando una cartella non contiene altre cartelle. È l'idea della **ricorsione**: una funzione che per risolvere un problema chiama **sé stessa** su un problema più piccolo, finché il problema è così piccolo da avere una risposta immediata.

Ogni funzione ricorsiva ha due parti:

* il **caso base**: il caso più semplice, che si risolve senza altre chiamate. Dice quando fermarsi;
* il **passo ricorsivo**: riduce il problema e chiama la stessa funzione. Deve **avvicinarsi** al caso base.

La funzione **sceglie** quale dei due passi eseguire in base a una condizione, che è la **condizione di stop**. In pseudocodice (Capitolo 2) lo schema è sempre lo stesso:

```text
se (condizione di stop)
    risolvi il caso banale            (caso base)
altrimenti
    risolvi il caso più semplice      (chiamata ricorsiva)
    combina la soluzione con il resto (passo ricorsivo)
```

### Il fattoriale

Il fattoriale si definisce già in modo ricorsivo: 0! = 1 e n! = n · (n − 1)!.

```c
int fattoriale(int n) {
    if (n <= 1)
        return 1;                    // caso base
    return n * fattoriale(n - 1);    // passo ricorsivo
}
```

Il calcolo di `fattoriale(4)` si espande fino al caso base e poi si risolve all'indietro:

```text
fattoriale(4) = 4 * fattoriale(3)
              = 4 * (3 * fattoriale(2))
              = 4 * (3 * (2 * fattoriale(1)))
              = 4 * (3 * (2 * 1))              <- caso base
              = 4 * (3 * 2)
              = 4 * 6
              = 24
```

### Altri esempi

La calcolatrice ha altre operazioni che si prestano alla ricorsione.

```c
#include <stdio.h>

int fattoriale(int n);
int potenza(int base, int esp);
int somma_cifre(int n);
int mcd(int a, int b);
void stampa_binario(unsigned int n);

int main(void) {
    printf("fattoriale(5) = %d\n", fattoriale(5));
    printf("potenza(2, 10) = %d\n", potenza(2, 10));
    printf("somma_cifre(2026) = %d\n", somma_cifre(2026));
    printf("mcd(84, 36) = %d\n", mcd(84, 36));
    printf("13 in binario = ");
    stampa_binario(13);
    printf("\n");
    return 0;
}

int fattoriale(int n) {
    if (n <= 1)
        return 1;
    return n * fattoriale(n - 1);
}

int potenza(int base, int esp) {
    if (esp == 0)
        return 1;
    return base * potenza(base, esp - 1);
}

int somma_cifre(int n) {
    if (n < 10)
        return n;
    return n % 10 + somma_cifre(n / 10);
}

int mcd(int a, int b) {
    if (b == 0)
        return a;
    return mcd(b, a % b);
}

void stampa_binario(unsigned int n) {
    if (n > 1)
        stampa_binario(n / 2);
    putchar('0' + n % 2);
}
```

```text
fattoriale(5) = 120
potenza(2, 10) = 1024
somma_cifre(2026) = 10
mcd(84, 36) = 12
13 in binario = 1101
```

| Funzione | Caso base | Passo ricorsivo |
|---|---|---|
| `fattoriale(n)` | `n <= 1` → 1 | `n * fattoriale(n - 1)` |
| `potenza(b, e)` | `e == 0` → 1 | `b * potenza(b, e - 1)` |
| `somma_cifre(n)` | `n < 10` → `n` | ultima cifra + `somma_cifre(n / 10)` |
| `mcd(a, b)` | `b == 0` → `a` | `mcd(b, a % b)` (Euclide, sezione 11.9) |
| `stampa_binario(n)` | `n <= 1` | prima `stampa_binario(n / 2)`, poi la cifra `n % 2` |

L'ultimo esempio risolve un problema della sezione 11.8: il metodo delle divisioni successive produce le cifre binarie dall'ultima alla prima, cioè **al contrario**, e senza array non si poteva rovesciarle. Con la ricorsione la chiamata `stampa_binario(n / 2)` stampa **prima** tutte le cifre di peso maggiore e solo dopo la funzione stampa la propria: l'ordine è quello giusto, senza fare niente.

### Stampare prima o dopo la chiamata

La posizione della `printf` rispetto alla chiamata ricorsiva cambia il risultato. Queste due funzioni differiscono solo per l'ordine delle istruzioni:

```c
#include <stdio.h>

void conta_su(int n) {
    if (n > 0) {
        conta_su(n - 1);
        printf("%d ", n);
    }
}

void conta_giu(int n) {
    if (n > 0) {
        printf("%d ", n);
        conta_giu(n - 1);
    }
}

int main(void) {
    conta_su(5);
    printf("\n");
    conta_giu(5);
    printf("\n");
    return 0;
}
```

```text
1 2 3 4 5 
5 4 3 2 1 
```

In `conta_giu` la stampa è **prima** della chiamata, quindi avviene durante l'**espansione**: i numeri escono nell'ordine in cui le chiamate scendono. In `conta_su` la stampa è **dopo**, quindi avviene durante la **sostituzione**, quando la pila si svuota: i numeri escono in ordine inverso. La pila è una memoria «ultimo arrivato, primo ad uscire», e la ricorsione la sfrutta.

### La riga letta al contrario

Un problema classico: leggere una riga di testo e stamparla **al contrario** (da «arco» a «ocra»). Con i cicli bisognerebbe memorizzare tutte le lettere prima di stamparle, cioè servirebbe un array (Capitolo 14). Con la ricorsione la **pila fa da memoria**: ogni chiamata legge un carattere e lo tiene nella propria variabile `c`; dopo la chiamata ricorsiva lo stampa, quando la pila si svuota.

```c
#include <stdio.h>

void inverti(void) {
    int c;

    c = getchar();
    if (c != '\n' && c != EOF) {
        inverti();
        putchar(c);
    }
}

int main(void) {
    inverti();
    putchar('\n');
    return 0;
}
```

```text
INPUT
arco
OUTPUT
ocra
```

Il caso base è l'a capo (o la fine dell'input, `EOF`: senza questo controllo, a input finito la funzione si richiamerebbe all'infinito): la funzione non fa niente e la pila comincia a svuotarsi. Digitando `arco`, si creano quattro RDA, ognuno con la sua `c` (`'a'`, `'r'`, `'c'`, `'o'`); poi i ritorni stampano `o`, `c`, `r`, `a`. È lo stesso trucco di `stampa_binario`: la stampa sta **dopo** la chiamata.

### La ricorsione sulla pila

Che cosa succede in memoria con `fattoriale(4)`? Ogni chiamata crea un RDA nuovo (sezione 13.3), che aspetta il risultato della chiamata successiva. Aggiungendo una stampa all'inizio della funzione si vede la **discesa**:

```text
fattoriale(4)
  fattoriale(3)
    fattoriale(2)
      fattoriale(1)
risultato 24
```

| Chiamata | Aspetta | Restituisce |
|---|---|---|
| `fattoriale(4)` | `4 * fattoriale(3)` | 24 |
| `fattoriale(3)` | `3 * fattoriale(2)` | 6 |
| `fattoriale(2)` | `2 * fattoriale(1)` | 2 |
| `fattoriale(1)` | niente: è il caso base | 1 |

La pila **cresce** fino al caso base, con quattro RDA di `fattoriale` più quello di `main`; poi i ritorni **svuotano** la pila in ordine inverso, e ogni RDA, risvegliato, completa la moltiplicazione che aspettava. Ogni chiamata ha il **suo** `n`: sono quattro variabili diverse, ciascuna nel proprio RDA. Con il modello della sezione 13.3 ogni RDA di `fattoriale` misura 4 (`n`) + 4 (valore di ritorno) + 8 (indirizzo di ritorno) = 16 byte: al massimo della discesa la funzione occupa 4 · 16 = 64 byte, e `fattoriale(1000)` ne occuperebbe 16 000. La memoria usata dalla ricorsione cresce con la **profondità**.

Le due fasi hanno un nome:

* **espansione:** la funzione richiama sé stessa finché raggiunge il caso base, e la pila cresce;
* **sostituzione:** dal caso base in poi, la soluzione si ricostruisce **all'indietro**: ogni RDA riceve il valore restituito dalla chiamata sopra di lui, completa il calcolo e sparisce.

La figura mostra i fotogrammi di `fattoriale(4)` (in programma, la funzione si chiama `fact`): nella prima riga l'espansione, nella seconda la sostituzione. In ogni fotogramma la pila cresce verso l'alto.

![I fotogrammi della pila di fattoriale(4): espansione e sostituzione](../immagini/cap13_fattoriale_fotogrammi.png)

### Fibonacci e il costo della ricorsione

Il termine di Fibonacci si definisce in modo ricorsivo: F(1) = F(2) = 1 e F(n) = F(n − 1) + F(n − 2). La funzione si scrive in tre righe:

```c
int fib_ric(int n) {
    if (n <= 2)
        return 1;
    return fib_ric(n - 1) + fib_ric(n - 2);
}
```

L'albero delle chiamate di `fib(5)` mostra un problema:

![Albero delle chiamate di fib(5)](../immagini/cap13_albero_fibonacci.png)

`fib(3)` viene calcolata **due volte**, `fib(2)` tre: lo stesso lavoro si ripete. Il numero di chiamate cresce in fretta:

| `n` | `fib(n)` | chiamate |
|---:|---:|---:|
| 3 | 2 | 3 |
| 4 | 3 | 5 |
| 5 | 5 | 9 |
| 6 | 8 | 15 |
| 7 | 13 | 25 |
| 8 | 21 | 41 |
| 9 | 34 | 67 |
| 10 | 55 | 109 |

Il numero di chiamate è `2 * fib(n) - 1`, e cresce quanto `fib(n)`: `fib(25)` ne fa 150 049, `fib(40)` più di 204 milioni. Attenzione a non confondere due cose diverse: il numero **totale** di chiamate e la **profondità** della pila. In ogni istante gli RDA presenti sono al più `n` (la catena di chiamate più lunga), quindi `fib(40)` non riempie la pila: il problema è il **tempo**, perché le stesse chiamate si ripetono. Si migliora ricordando i risultati già calcolati (si chiama *memoization*), ma per memorizzarli serve un array: ci torneremo nel Capitolo 14. Confrontiamo la versione ricorsiva con quella iterativa del Capitolo 11 misurando il tempo con `clock` (sezione 12.5):

```c
#include <stdio.h>
#include <time.h>

int fib_ric(int n) {
    if (n <= 2)
        return 1;
    return fib_ric(n - 1) + fib_ric(n - 2);
}

long long fib_iter(int n) {
    long long a = 1, b = 1, c;
    int i;

    for (i = 3; i <= n; i++) {
        c = a + b;
        a = b;
        b = c;
    }
    return b;
}

int main(void) {
    clock_t inizio, fine;
    int n = 40;

    inizio = clock();
    printf("ricorsiva: %d\n", fib_ric(n));
    fine = clock();
    printf("tempo: %.3f s\n", (double)(fine - inizio) / CLOCKS_PER_SEC);
    inizio = clock();
    printf("iterativa: %lld\n", fib_iter(n));
    fine = clock();
    printf("tempo: %.3f s\n", (double)(fine - inizio) / CLOCKS_PER_SEC);
    return 0;
}
```

Esempio di output (i tempi dipendono dal computer):

```text
ricorsiva: 102334155
tempo: 0.331 s
iterativa: 102334155
tempo: 0.000 s
```

Il ciclo esegue 38 passi; la ricorsione, 204 milioni di chiamate. **Ricorsivo non vuol dire efficiente**: la definizione di Fibonacci è elegante, ma la traduzione diretta spreca lavoro.

### La Torre di Hanoi

Un gioco da tavolo ha tre perni, numerati 1, 2 e 3. Sul perno 1 sono infilati `n` dischi di diametro decrescente, il più grande in basso. Bisogna portarli tutti sul perno 2, rispettando le regole: si sposta **un solo disco alla volta**, solo quello **in cima** a un perno, e **mai un disco più grande sopra uno più piccolo**. Il perno 3 serve da appoggio.

Il problema sembra difficile, ma ha una soluzione ricorsiva di tre righe. Per spostare `n` dischi dal perno `da` al perno `a`, usando `via` come appoggio:

1. sposta `n - 1` dischi da `da` a `via` (è lo stesso problema, con un disco in meno);
2. sposta il disco più grande da `da` a `a` (una mossa sola);
3. sposta i `n - 1` dischi da `via` ad `a` (di nuovo lo stesso problema).

Il caso base è **nessun disco**: non c'è niente da spostare. Nota che a ogni livello i tre perni cambiano di ruolo: per questo nella funzione sono parametri.

```c
#include <stdio.h>

void hanoi(int n, int da, int a, int via) {
    if (n == 0)
        return;
    hanoi(n - 1, da, via, a);
    printf("disco %d: perno %d -> perno %d\n", n, da, a);
    hanoi(n - 1, via, a, da);
}

int main(void) {
    hanoi(3, 1, 2, 3);
    return 0;
}
```

```text
disco 1: perno 1 -> perno 2
disco 2: perno 1 -> perno 3
disco 1: perno 2 -> perno 3
disco 3: perno 1 -> perno 2
disco 1: perno 3 -> perno 1
disco 2: perno 3 -> perno 2
disco 1: perno 1 -> perno 2
```

I dischi si numerano da 1 (il più piccolo) a 3 (il più grande). La figura mostra i fotogrammi delle sette mosse:

![I fotogrammi della Torre di Hanoi con tre dischi](../immagini/cap13_hanoi_fotogrammi.png)

Quante mosse servono? Con `n` dischi, `M(n) = 2 * M(n - 1) + 1`, cioè `2^n - 1`: 1, 3, 7, 15, 31, … con 10 dischi sono 1 023 mosse, con 20 sono 1 048 575. Il numero cresce **in modo esponenziale**: con 64 dischi (la leggenda dei monaci di Hanoi) servirebbero 2⁶⁴ − 1 mosse, più di 18 miliardi di miliardi. In C si calcola `2^n - 1` con uno scorrimento (sezione 9.6), `(1u << n) - 1`, per `n` fino a 31.

### Ricorsione indiretta (mutua)

Finora la funzione chiamava sé stessa: è la ricorsione **diretta**. Nella ricorsione **indiretta**, o **mutua**, due funzioni si chiamano **a vicenda**: `A` chiama `B`, che chiama di nuovo `A`. Un esempio semplice: un numero è pari se il precedente è dispari, ed è dispari se il precedente è pari; lo 0 è pari.

```c
#include <stdio.h>

int e_pari(int n);
int e_dispari(int n);

int main(void) {
    int n;

    for (n = 0; n <= 5; n++)
        printf("%d: pari %d, dispari %d\n", n, e_pari(n), e_dispari(n));
    return 0;
}

int e_pari(int n) {
    if (n == 0)
        return 1;
    return e_dispari(n - 1);
}

int e_dispari(int n) {
    if (n == 0)
        return 0;
    return e_pari(n - 1);
}
```

```text
0: pari 1, dispari 0
1: pari 0, dispari 1
2: pari 1, dispari 0
3: pari 0, dispari 1
4: pari 1, dispari 0
5: pari 0, dispari 1
```

`e_pari(3)` chiama `e_dispari(2)`, che chiama `e_pari(1)`, che chiama `e_dispari(0)`: il caso base restituisce 0, e il valore risale la catena. Nella pila si alternano gli RDA delle due funzioni. Qui i **prototipi** sono indispensabili: comunque si ordinino le definizioni, una delle due funzioni chiama l'altra prima che il compilatore ne abbia visto la definizione. (Per sapere se un numero è pari basta `n % 2`: l'esempio serve solo a mostrare il meccanismo.)

### Quando la ricorsione non finisce

Se il caso base manca, o il passo non si avvicina al caso base, le chiamate non finiscono mai e ogni chiamata aggiunge un RDA alla pila, che è limitata:

```c
int conta(int n) {
    return conta(n + 1) + 1;     // manca il caso base!
}
```

Quando la pila è piena il programma viene fermato dal sistema operativo (*stack overflow*). Con MinGW su Windows il programma termina senza stampare niente, con il codice di errore `0xC00000FD` (nel Prompt dei comandi `echo %errorlevel%` mostra -1073741571). Un errore più sottile: scrivere `if (n == 0)` come caso base del fattoriale. Con `fattoriale(-3)` il passo porta a -4, -5, … e non incontra mai lo 0: il caso base **non è raggiungibile** da tutti i valori in ingresso. Con `n <= 1` il problema non esiste.

### Ricorsione o iterazione?

| | Iterazione (cicli) | Ricorsione |
|---|---|---|
| Memoria | poche variabili | un RDA per ogni chiamata, fino al caso base |
| Tempo | in genere minimo | una chiamata costa più di un passo di ciclo; con più chiamate per livello (Fibonacci) può esplodere |
| Quando è naturale | ripetizioni semplici, serie, conteggi | problemi che **contengono sé stessi** in piccolo: cartelle, alberi, frazionare un problema a metà |

Ogni ricorsione si può riscrivere con un ciclo, e viceversa. Si sceglie la ricorsione quando rende il codice più semplice e chiaro e la profondità resta piccola; si evita quando basta un ciclo. Nei prossimi capitoli la incontreremo di nuovo, per esempio nella ricerca binaria.

> ### 📘 Approfondimento – La ricorsione in coda
>
> Una funzione è **ricorsiva in coda** quando la chiamata ricorsiva è l'**ultima cosa** che fa: dopo il ritorno non resta niente da calcolare. `fattoriale` **non** lo è, perché dopo la chiamata deve ancora moltiplicare per `n`. Si ottiene una versione in coda aggiungendo un parametro che **accumula** il risultato:
>
> ```c
> #include <stdio.h>
>
> long long somma(long long n, long long acc) {
>     if (n == 0)
>         return acc;
>     return somma(n - 1, acc + n);    // l'ultima istruzione è la chiamata
> }
>
> int main(void) {
>     printf("%lld\n", somma(1000000, 0));
>     return 0;
> }
> ```
>
> In una ricorsione in coda il RDA del chiamante non serve più, e un compilatore può **riusarlo** trasformando la ricorsione in un ciclo. Con `gcc -O2` il programma stampa `500000500000`. Con le opzioni normali del corso (nessuna ottimizzazione) e con `-O1` il programma termina con *stack overflow*: un milione di RDA non entrano nella pila.
>
> Lo standard del C **non garantisce** questa ottimizzazione: non si può contare su di essa. Quando la profondità può essere grande, si preferisce il ciclo.

### Errori frequenti

* **Dimenticare il caso base** o farlo irraggiungibile: ricorsione infinita.
* **Un passo che non si avvicina:** `potenza(base, esp)` che richiama `potenza(base, esp)` con gli stessi valori.
* **Overflow:** `fattoriale(13)` con `int` vale 1 932 053 504 e non 6 227 020 800 (il tipo non basta, Capitolo 8). Con la ricorsione l'errore si propaga a tutti i livelli.
* **Chiamate doppie senza motivo:** il caso di Fibonacci.

### Esercizio 13.3 — Il torneo a eliminazione diretta

In un torneo a eliminazione diretta ogni turno dimezza le squadre; se il numero è dispari, una squadra passa il turno senza giocare. La funzione `turni(squadre)` restituisce quanti turni servono per arrivare a un solo vincitore.

1. Qual è il **caso base**? Quanti turni servono con 1 squadra? Scrivi la relazione tra `turni(n)` e `turni` del numero di squadre del turno successivo (attento alle squadre dispari: con 13 squadre ne passano 7).
2. Scrivi la funzione ricorsiva, poi una versione con un ciclo. Quale ti sembra più chiara?
3. Calcola a mano `turni(13)` e disegna la pila nel momento di massima profondità. Quanti RDA ci sono? Con il modello della sezione 13.3, quanti byte occupano gli RDA di `turni` in quel momento? E con 1000 squadre?
4. Che cosa succederebbe se il caso base fosse `squadre == 0`? Con quali valori il programma non termina?

## 13.5 Visibilità e tempo di vita delle variabili

Due domande diverse riguardano una variabile: **da dove** si può usare il suo nome (visibilità, ambito o *scope*) e **per quanto tempo** esiste in memoria (tempo di vita, durata o *life-time*).

### Ambito

Un nome è visibile dal punto in cui è dichiarato fino alla fine del blocco `{ }` in cui compare. Ci sono tre livelli:

| Ambito | Dove si dichiara | Dove si vede | Si chiama |
|---|---|---|---|
| **blocco** | dentro una coppia di graffe | fino alla graffa di chiusura | variabile **locale di blocco** |
| **funzione** | parametri e variabili all'inizio della funzione | in tutta la funzione | variabile **locale** (della funzione) |
| **file** | fuori da ogni funzione | da lì fino alla fine del file, in tutte le funzioni che seguono | variabile **globale** |

Una variabile **locale** esiste solo nella sua funzione: la `x` del `main` e la `x` di un'altra funzione sono variabili diverse, anche se hanno lo stesso nome. Questo è il motivo per cui, usando le funzioni, i nomi si possono ripetere senza problemi.

### Tempo di vita e dove vive la variabile

| Tipo di variabile | Dichiarata | Vive | In quale zona | Valore iniziale |
|---|---|---|---|---|
| **locale** (e parametro) | dentro una funzione | dalla chiamata al ritorno | pila (RDA, sezione 13.3) | **indefinito** (spazzatura) se non inizializzata |
| **locale di blocco** | dentro un blocco `{ }` | dall'ingresso all'uscita dal blocco | pila (RDA della funzione) | **indefinito** se non inizializzata |
| **globale** | fuori da tutte le funzioni | per tutta l'esecuzione | dati statici | **0** |
| **`static` locale** | dentro una funzione, con `static` | per tutta l'esecuzione | dati statici | **0** (o il valore dato, assegnato una sola volta) |

Una locale **nasce** a ogni chiamata e **muore** al ritorno: ogni chiamata la ricrea da capo e il valore precedente è perso. Per questo le locali si dicono anche variabili **automatiche**: nascono e muoiono da sole, con la chiamata. Una globale o una `static` (variabile **statica**) nasce all'inizio del programma e **dura fino alla fine**, e ricorda il suo valore da una chiamata all'altra.

### `static` locale: visibilità limitata, vita lunga

`static` davanti a una variabile locale cambia **il tempo di vita**, non l'ambito: la variabile resta visibile solo nella funzione, ma non sparisce al ritorno.

```c
#include <stdio.h>

int prossimo_biglietto(void) {
    static int numero = 0;

    numero++;
    return numero;
}

int senza_static(void) {
    int numero = 0;

    numero++;
    return numero;
}

int main(void) {
    int i;

    for (i = 0; i < 3; i++)
        printf("%d ", prossimo_biglietto());
    printf("\n");
    for (i = 0; i < 3; i++)
        printf("%d ", senza_static());
    printf("\n");
    return 0;
}
```

```text
1 2 3 
1 1 1 
```

La variabile `numero` con `static` viene inizializzata **una sola volta** e ricorda il valore tra le chiamate: è il «distributore di numeri» di un ufficio. Senza `static`, `numero` si ricrea a 0 a ogni chiamata, e il distributore darebbe sempre 1.

### Variabili globali

Una variabile globale si può usare in **tutte** le funzioni sotto la sua dichiarazione, senza passarla come parametro. È comoda, e per questo pericolosa. Contiamo le chiamate della versione ricorsiva di Fibonacci con una globale:

```c
#include <stdio.h>

int chiamate = 0;

int fib(int n) {
    chiamate++;
    if (n <= 2)
        return 1;
    return fib(n - 1) + fib(n - 2);
}

int main(void) {
    int n, f;

    for (n = 5; n <= 25; n += 10) {
        chiamate = 0;
        f = fib(n);
        printf("fib(%d) = %d, chiamate = %d\n", n, f, chiamate);
    }
    return 0;
}
```

```text
fib(5) = 5, chiamate = 9
fib(15) = 610, chiamate = 1219
fib(25) = 75025, chiamate = 150049
```

Funziona, ma si vede il difetto: leggendo la riga `f = fib(n);` **non si capisce** che `fib` modifica `chiamate`. Questa dipendenza nascosta ha un costo. Scrivendo `printf("...", n, fib(n), chiamate)` in una sola istruzione, il C non stabilisce l'ordine di valutazione degli argomenti: con MinGW `chiamate` viene letta **prima** di chiamare `fib` e stampa 0. Il programma sembra giusto e dà un risultato sbagliato.

Perché le variabili globali si evitano di norma:

* **dipendenze nascoste:** non compaiono nel prototipo; per capire una funzione bisogna leggere tutto il programma;
* **effetti collaterali:** qualunque funzione può modificarle, e trovare chi l'ha cambiata è difficile;
* **riuso difficile:** una funzione che usa una globale non si può copiare in un altro programma senza portarsi dietro la variabile;
* **ricorsione e prove:** il valore dipende da chiamate precedenti, e non si può provare la funzione da sola.

Le regole sono: dati **in ingresso** come parametri, risultato **in uscita** con `return` (o con i puntatori, sezione 13.7). Le costanti si dichiarano con `#define`, non con variabili globali.

### Mascheramento (*shadowing*)

Se in un blocco interno si dichiara una variabile con lo stesso nome di una esterna, la nuova **maschera** (in inglese *shadows*, «fa ombra a») l'altra: finché si resta nel blocco, il nome indica la variabile interna, e quella esterna non è raggiungibile. Il fenomeno si chiama **mascheramento** o *shadowing*. Una variabile locale **può** avere lo stesso nome di una globale: il compilatore lo accetta, e la locale maschera la globale.

```c
#include <stdio.h>

int n = 10;

int main(void) {
    int n = 3;

    {
        int n = 7;
        printf("%d\n", n);
    }
    printf("%d\n", n);
    return 0;
}
```

```text
7
3
```

Ci sono tre variabili `n`: la globale (10), quella del `main` (3), quella del blocco (7). Ognuna maschera la precedente, e la globale non si vede mai. Il compilatore con `-Wshadow` segnala il problema:

```text
warning: declaration of 'n' shadows a global declaration [-Wshadow]
warning: declaration of 'n' shadows a previous local [-Wshadow]
```

Il mascheramento è quasi sempre un **errore di distrazione**: si crede di modificare la variabile esterna e si modifica la copia interna. È anche uno dei motivi per cui si evitano le variabili globali: una locale con lo stesso nome le nasconde senza che ce ne si accorga. Per evitarlo: nomi diversi per variabili diverse e `-Wshadow` tra le opzioni quando si cercano errori.

### Valore, visibilità e tempo di vita: un esempio completo

Un esercizio tipico chiede, per ogni variabile di un programma, il **valore**, la **visibilità** e il **tempo di vita**. Proviamo con questo:

```c
#include <stdio.h>

int conta(int passo);

int totale = 100;

int main(void) {
    int a = 5, b;

    b = conta(a);
    {
        int a = 2;

        b = b + conta(a);
    }
    totale = totale - b;
    printf("%d %d %d\n", a, b, totale);
    return 0;
}

int conta(int passo) {
    static int giri = 0;
    int doppio = passo * 2;

    giri++;
    return doppio + giri;
}
```

```text
5 17 83
```

La prima chiamata `conta(5)` porta `giri` a 1 e restituisce 10 + 1 = 11; la seconda, `conta(2)` nel blocco, porta `giri` a 2 e restituisce 4 + 2 = 6. Quindi `b` vale 11 + 6 = 17 e `totale` 100 − 17 = 83.

| Variabile | Valore | Visibilità | Tempo di vita |
|---|---|---|---|
| `totale` (globale) | 100, poi 83 | tutto il file dopo la dichiarazione, `main` e `conta` compresi | tutta l'esecuzione |
| `a` (di `main`) | 5 | `main`, ma **non** nel blocco interno, dove è mascherata | dall'inizio alla fine di `main` |
| `b` (di `main`) | 11, poi 17 | tutto `main`, anche il blocco interno | dall'inizio alla fine di `main` |
| `a` (del blocco) | 2 | solo il blocco tra le graffe | dall'ingresso all'uscita dal blocco |
| `passo` (parametro) | 5 nella prima chiamata, 2 nella seconda | solo `conta` | ogni chiamata: nasce e muore due volte |
| `giri` (`static`) | 0, poi 1, poi 2 | solo `conta` | tutta l'esecuzione: inizializzata una sola volta |
| `doppio` (locale) | 10 nella prima chiamata, 4 nella seconda | solo `conta` | ogni chiamata (automatica) |

Con `-Wshadow` il compilatore segnala la seconda `a`: `declaration of 'a' shadows a previous local`.

La figura mostra dove vivono le variabili in due momenti dell'esecuzione. `totale` e `giri` stanno nel segmento **dati statici**, fuori dalla pila, e ci restano per tutto il programma; `passo` e `doppio` stanno nell'RDA di `conta` e spariscono a ogni ritorno; le due `a` sono due caselle diverse nell'RDA di `main`, e quella del blocco scompare alla fine del blocco.

![Dati statici e pila durante la seconda chiamata conta(2) e alla fine di main](../immagini/cap13_pila_visibilita.png)

### Errori frequenti

* **Locale non inizializzata:** contiene spazzatura (`int somma;` senza `= 0`); `-Wall` avvisa con `maybe-uninitialized`.
* **Variabile fuori ambito:** usare in `main` una variabile dichiarata in un'altra funzione dà `error: 'x' undeclared`.
* **`static` dimenticato:** un contatore che «non conta» perché si azzera a ogni chiamata.
* **Mascheramento involontario:** ridichiarare un parametro o una variabile nel blocco interno.
* **Globali modificate da più funzioni:** dipendenze che si scoprono solo a programma finito.

### Esercizio 13.4 — I posti del parcheggio

Un parcheggio ha 20 posti. Il programma seguente dovrebbe stampare i posti liberi dopo l'ingresso di 5 auto e l'uscita di 3.

```c
#include <stdio.h>

int posti = 20;

void entra(int n) {
    posti -= n;
}

void esce(int n) {
    int posti = 20;

    posti += n;
}

int main(void) {
    entra(5);
    esce(3);
    printf("%d\n", posti);
    return 0;
}
```

1. Che cosa stampa? Compila con `-Wall -Wextra -Wshadow` e leggi l'avviso: quale riga è sbagliata e perché?
2. Qual è il valore che l'autore si aspettava? Correggi il programma **mantenendo** la variabile globale.
3. Riscrivilo **senza** globale: le funzioni ricevono i posti liberi come parametro e restituiscono il nuovo valore. Che cosa si guadagna? Quali altri problemi di una funzione `entra` scritta così vanno considerati (posti negativi, più di 20)?
4. Dove vivono `posti` (globale) e il `posti` di `esce`, e quando nascono e muoiono?

## 13.6 I puntatori di base

Ogni variabile occupa una zona della memoria, e ogni zona ha un **indirizzo**, cioè un numero che la identifica, come il numero civico di una casa. L'indirizzo di una variabile si ottiene con l'operatore `&`: lo abbiamo già usato in `scanf("%d", &n)` senza dire che cosa fosse. Ora lo diciamo.

Un **puntatore** è una variabile che contiene, come valore, **l'indirizzo di un'altra variabile**. Si dice che «punta» a quella variabile.

![Mappa di memoria: n occupa 4 byte all'indirizzo 0x7FE0, p occupa 8 byte e contiene 0x7FE0](../immagini/cap13_mappa_puntatore.png)

Nella mappa (un quadretto = 1 byte, come nella sezione 13.3) `n` occupa 4 byte a partire dall'indirizzo `0x7FE0`; `p` ne occupa 8 e il suo **valore** è proprio `0x7FE0`, l'indirizzo di `n`. L'etichetta viola su `n` indica la variabile a cui punta `p`. Gli indirizzi sono d'esempio: quelli veri cambiano da un computer all'altro.

### Dichiarare e usare un puntatore

```c
int n = 42;
int *p = &n;
```

La seconda riga si legge: «`p` è un puntatore a `int`, e contiene l'indirizzo di `n`». L'asterisco nella dichiarazione fa parte del **tipo**: `int *` è il tipo «puntatore a intero». Con i puntatori si usano due operatori:

| Operatore | Nome | Che cosa dà | Esempio |
|---|---|---|---|
| `&` | indirizzo di | l'indirizzo di una variabile | `&n` |
| `*` | contenuto di (*dereferenziazione*) | la variabile **a cui punta** il puntatore | `*p` |

```c
#include <stdio.h>

int main(void) {
    int n = 42;
    int *p = &n;

    printf("n vale %d\n", n);
    printf("l'indirizzo di n e' %p\n", (void *)&n);
    printf("p vale %p\n", (void *)p);
    printf("*p vale %d\n", *p);
    *p = 100;
    printf("dopo *p = 100, n vale %d\n", n);
    return 0;
}
```

Esempio di output (l'indirizzo cambia da un computer all'altro):

```text
n vale 42
l'indirizzo di n e' 000000000061fe44
p vale 000000000061fe44
*p vale 42
dopo *p = 100, n vale 100
```

`p` e `&n` hanno lo stesso valore. `*p` è **la variabile `n` stessa**, vista attraverso il puntatore: leggere `*p` dà 42, e scrivere `*p = 100` cambia `n`. Per stampare un indirizzo si usa `%p`, con il cast `(void *)`.

### Ancora quattro fatti

* **Il tipo conta.** Un `int *` punta a un `int`, un `double *` a un `double`. Il tipo dice al compilatore quanti byte leggere e come interpretarli.
* **Tutti i puntatori hanno la stessa dimensione.** Un puntatore contiene un indirizzo, e un indirizzo ha sempre la stessa dimensione, qualunque sia il tipo puntato: **8 byte** su un computer a 64 bit, **4 byte** su uno a 32 bit. Con `sizeof` (sezione 8.1):

  ```c
  #include <stdio.h>

  int main(void) {
      printf("char   %zu   char *   %zu\n", sizeof(char), sizeof(char *));
      printf("int    %zu   int *    %zu\n", sizeof(int), sizeof(int *));
      printf("double %zu   double * %zu\n", sizeof(double), sizeof(double *));
      return 0;
  }
  ```

  ```text
  char   1   char *   8
  int    4   int *    8
  double 8   double * 8
  ```

  Il `char` occupa 1 byte, ma il suo indirizzo ne occupa 8, come quello di un `double`.
* **Anche un puntatore ha un indirizzo.** `p` è una variabile come le altre, quindi sta in memoria e `&p` è il suo indirizzo (di tipo `int **`, «puntatore a puntatore a `int`»; lo useremo nel Capitolo 18). Riassumendo, con `int *p = &n;`: `p` è l'indirizzo di `n`, `*p` è `n`, `&p` è l'indirizzo di `p`.
* **`NULL`.** È l'indirizzo «nessun indirizzo» (lo abbiamo incontrato nella sezione 12.2). Un puntatore che non punta ancora a niente si inizializza a `NULL`: è più sicuro di lasciarlo con un valore a caso.

### Che cosa fa davvero `scanf`

Ora si capisce la riga `scanf("%d", &n)`: `scanf` è una funzione, e per il passaggio per valore (sezione 13.2) non potrebbe modificare `n`. Per questo riceve l'**indirizzo** di `n` e scrive il numero letto **in quell'indirizzo**. Se si dimentica la `&`:

```c
scanf("%d", n);
```

```text
warning: format '%d' expects argument of type 'int *', but argument 2 has type 'int' [-Wformat=]
warning: 'n' is used uninitialized in this function [-Wuninitialized]
```

`scanf` riceve il **valore** di `n` (spazzatura) e lo scambia per un indirizzo dove scrivere: il programma scrive in una zona di memoria che non è sua. Questo errore, il più comune con `scanf`, adesso ha una spiegazione.

### Errori frequenti

* **Assegnare un valore a un puntatore:** `p = n;` invece di `p = &n;`.

  ```text
  warning: assignment to 'int *' from 'int' makes pointer from integer without a cast [-Wint-conversion]
  ```

* **Puntatore non inizializzato:** `int *p; *p = 5;` scrive in un indirizzo casuale.
* **Dereferenziare `NULL`:** `int *p = NULL; *p = 5;` compila, e a runtime il programma viene fermato dal sistema operativo (con MinGW, codice di errore `0xC0000005`, *violazione di accesso*).
* **Confondere `p` e `*p`:** `p` è l'indirizzo, `*p` è il valore puntato.
* **Due significati di `*`:** nella dichiarazione (`int *p`) fa parte del tipo; nelle espressioni (`*p`) è la dereferenziazione; tra due operandi (`a * b`) è la moltiplicazione.

### Esercizio 13.5 — La caldaia

Il programma seguente simula due sensori di temperatura di una caldaia.

```c
#include <stdio.h>

int main(void) {
    int temp_acqua = 42, temp_aria = 7;
    int *p = &temp_acqua;
    int *q = &temp_aria;

    *p += 8;
    q = p;
    *q = *q * 2;
    printf("%d %d\n", temp_acqua, temp_aria);
    return 0;
}
```

1. Disegna le due variabili e i due puntatori con le frecce **dopo ogni istruzione**. Che cosa stampa il programma?
2. Che cosa cambia tra `q = p;` e `*q = *p;`? Quale delle due istruzioni modifica una variabile intera e quale un puntatore?
3. Come si legge `*q = *q * 2;`? Quale operatore `*` è la moltiplicazione e quale la dereferenziazione?
4. Che cosa succederebbe se prima di `*p += 8;` si fosse scritto `p = NULL;`? Con quale tipo di errore termina il programma?

## 13.7 Il passaggio per indirizzo

Se una funzione riceve l'**indirizzo** di una variabile, può modificare la variabile originale attraverso `*`. Riscriviamo `scambia`:

```c
void scambia(int *a, int *b) {
    int t;

    t = *a;
    *a = *b;
    *b = t;
}
```

Il `main` la chiama con gli **indirizzi**: `scambia(&x, &y);`. Il passaggio resta **per valore**: la funzione riceve una **copia dell'indirizzo**, e `a` e `b` sono due variabili locali nell'RDA di `scambia`. Ma una copia di un indirizzo punta allo **stesso posto**: scrivere in `*a` cambia la `x` del `main`. Nella pila (sezione 13.3), gli RDA di `main` e di `scambia` restano separati, e i puntatori di `scambia` puntano dentro l'RDA di `main`. Con il modello della sezione 13.3 l'RDA di `scambia` misura 2 · 8 (i due puntatori) + 4 (`t`) + 8 (indirizzo di ritorno) = 28 byte: è una procedura, quindi non c'è valore di ritorno.

Confrontiamo la pila con quella di `scambia(3, 5)` della sezione 13.2. Gli indirizzi sono d'esempio, abbreviati: `x` sta a `0xA0`, `y` a `0xA4` (nella figura sono scritti in piccolo sotto le due caselle). La chiamata passa quindi `scambia(0xA0, 0xA4)`: `a` e `b` contengono quegli indirizzi e non cambiano mai, mentre `*a` e `*b` sono le caselle `x` e `y` del `main`, che alla fine risultano scambiate.

![La pila durante scambia(0xA0, 0xA4): a e b contengono gli indirizzi di x e y, che vengono scambiate e restano tali dopo il ritorno](../immagini/cap13_pila_scambia_indirizzo.png)

In C il passaggio dei parametri è **sempre per valore**: passando un indirizzo si passa per valore una copia dell'indirizzo. Questa tecnica, che permette alla funzione di accedere direttamente alla variabile del chiamante, si chiama **passaggio per indirizzo**; molti testi la chiamano anche passaggio **per riferimento**. Attenzione: in altri linguaggi, come il C++, esiste un vero passaggio per riferimento, in cui il parametro è un secondo nome (*alias*) della variabile, senza `&` e `*`. In C non c'è: lo si ottiene con i puntatori.

### Più risultati con una sola funzione

Con questa tecnica una funzione può restituire **più risultati**: i puntatori sono parametri **di uscita**. Il quoziente e il resto di una divisione, che con il solo `return` non si potevano restituire, sono un esempio. Un altro è il forno a microonde del Problema P9.05: da un numero di secondi si ricavano ore, minuti e secondi.

```c
#include <stdio.h>

void scambia(int *a, int *b);
void dividi(int dividendo, int divisore, int *quoziente, int *resto);
void secondi_in_hms(int secondi, int *ore, int *minuti, int *sec);

int main(void) {
    int x = 3, y = 5;
    int q, r;
    int h, m, s;

    scambia(&x, &y);
    printf("x = %d, y = %d\n", x, y);
    dividi(47, 5, &q, &r);
    printf("47 : 5 = %d resto %d\n", q, r);
    secondi_in_hms(3725, &h, &m, &s);
    printf("3725 s = %d h %d min %d s\n", h, m, s);
    return 0;
}

void scambia(int *a, int *b) {
    int t;

    t = *a;
    *a = *b;
    *b = t;
}

void dividi(int dividendo, int divisore, int *quoziente, int *resto) {
    *quoziente = dividendo / divisore;
    *resto = dividendo % divisore;
}

void secondi_in_hms(int secondi, int *ore, int *minuti, int *sec) {
    *ore = secondi / 3600;
    *minuti = secondi % 3600 / 60;
    *sec = secondi % 60;
}
```

```text
x = 5, y = 3
47 : 5 = 9 resto 2
3725 s = 1 h 2 min 5 s
```

Nelle funzioni `dividi` e `secondi_in_hms` i parametri **in ingresso** (`dividendo`, `divisore`, `secondi`) si passano per valore, quelli **in uscita** (`quoziente`, `resto`, …) per indirizzo. Nella chiamata le variabili che ricevono il risultato non occorre inizializzarle: la funzione le scrive. Le tre funzioni sono **procedure** (`void`): non restituiscono niente con `return`, ma consegnano i risultati attraverso i puntatori.

### Una funzione di lettura

All'inizio del capitolo la calcolatrice ripeteva cinque volte la lettura di un numero positivo. Ora si scrive una volta sola:

```c
#include <stdio.h>

void leggi_positivo(int *n);

int main(void) {
    int eta;

    leggi_positivo(&eta);
    printf("Hai inserito %d\n", eta);
    return 0;
}

void leggi_positivo(int *n) {
    do {
        printf("Inserisci un numero positivo: ");
        scanf("%d", n);
    } while (*n <= 0);
}
```

```text
INPUT
-4
0
17
OUTPUT
Inserisci un numero positivo: Inserisci un numero positivo: Inserisci un numero positivo: Hai inserito 17
```

Dentro la funzione, `n` è già un indirizzo, e a `scanf` si passa **`n`**, non `&n`: sarebbe l'indirizzo del puntatore.

### `return` o puntatori?

| Situazione | Che cosa si usa |
|---|---|
| un solo risultato | `return` |
| più risultati | un puntatore per ogni risultato oltre al primo (o per tutti) |
| modificare una variabile del chiamante | il suo indirizzo |
| una funzione di lettura come `scanf` | l'indirizzo della variabile da riempire |

Si usa `return` quando basta: è più semplice e più chiaro. Si passa un indirizzo quando serve davvero.

### Come comunicano chiamante e chiamato

Mettiamo insieme tutti i modi visti nel capitolo:

| Modo | Verso | Pro | Contro |
|---|---|---|---|
| **parametri per valore** | dal chiamante al chiamato | sicuro: il chiamato lavora su una copia e non può alterare le variabili del chiamante | non porta risultati indietro; la copia di dati grandi costa memoria e tempo |
| **valore di ritorno** (`return`) | dal chiamato al chiamante | semplice e leggibile; la chiamata si usa in un'espressione | un solo valore |
| **parametri per indirizzo** (puntatori) | nei due versi | più risultati; il chiamato modifica le variabili del chiamante | più rischi: effetti collaterali ed errori con `&` e `*` |
| **variabili globali** | nei due versi, senza dirlo | comode: nessun parametro | dipendenze nascoste, mascheramento, poco riuso e prove difficili (sezione 13.5): si evitano |

I primi tre compaiono nel **prototipo**: leggendo l'intestazione si sa che cosa entra e che cosa esce. Le globali no, ed è il loro difetto principale.

### Errori frequenti

**1. Dimenticare `&` nella chiamata.** `dividi(47, 5, q, r)`:

```text
warning: passing argument 3 of 'dividi' makes pointer from integer without a cast [-Wint-conversion]
warning: 'q' is used uninitialized in this function [-Wuninitialized]
```

La funzione scrive nell'indirizzo contenuto in `q`, cioè in un posto a caso.

**2. Dimenticare `*` dentro la funzione.** `q = a / b;` invece di `*q = a / b;`:

```text
warning: assignment to 'int *' from 'int' makes pointer from integer without a cast [-Wint-conversion]
warning: parameter 'q' set but not used [-Wunused-but-set-parameter]
```

Si assegna a **`q`**, la copia locale del puntatore, e non alla variabile del chiamante: il `main` si ritrova con i valori di prima.

**3. Restituire l'indirizzo di una variabile locale.**

```c
int *indirizzo(void) {
    int x = 5;
    return &x;
}
```

```text
warning: function returns address of local variable [-Wreturn-local-addr]
```

Al ritorno l'RDA di `indirizzo` sparisce (sezione 13.3), quindi `x` non esiste più: il puntatore indica una zona della pila che sarà riutilizzata. Usarlo ha un comportamento imprevedibile (con MinGW, il programma di prova viene fermato con una violazione di accesso). **Mai** restituire l'indirizzo di una variabile locale.

La figura mostra la pila con `p = indirizzo();` nel `main`: durante la chiamata il valore restituito è `&x`; dopo il ritorno `p` contiene ancora quell'indirizzo, ma l'RDA di `indirizzo` è stato deallocato (barrato) e `x` non esiste più.

![p = indirizzo(): dopo il ritorno p contiene l'indirizzo di x, che è stata deallocata insieme all'RDA](../immagini/cap13_pila_indirizzo_locale.png)

**4. Passare il valore dove serve l'indirizzo o viceversa.** I tipi sbagliati compaiono quasi sempre come avviso: leggere gli avvisi è la difesa migliore.

### Esercizio 13.6 — Il cronometro di gara

Un cronometro misura il tempo di una gara in **centesimi di secondo** (un intero). Il tabellone deve mostrarlo come `minuti:secondi.centesimi`. Serve anche tenere il **record**, cioè il tempo migliore tra le gare.

1. Scrivi una funzione che, dati i centesimi, restituisce **tre** risultati (minuti, secondi, centesimi). Quali parametri sono in ingresso e quali in uscita? Quali valori si provano (0, 59 centesimi, 6000, 123456)?
2. Scrivi `aggiorna_record(tempo, &record)`: se il tempo è migliore (minore) del record, lo sostituisce; la funzione **restituisce** 1 se c'è un nuovo record e 0 altrimenti. Perché qui servono sia `return` sia un puntatore?
3. Nel `main` leggi i tempi di cinque gare e stampa, per ciascuna, il tempo formattato e `NUOVO RECORD` quando serve. Come inizializzi il record prima della prima gara?
4. Disegna la pila durante la chiamata di `aggiorna_record`: dove si trova `record` e che cosa contiene il parametro `tempo`? Con il modello della sezione 13.3, quanti byte misura il suo RDA?

## 13.8 Programmazione modulare

La calcolatrice ora ha molte funzioni: `somma`, `fattoriale`, `mcd`, `area_cerchio`, i controlli… Se tutto sta in un solo file, il file diventa lungo, e più persone non possono lavorarci insieme senza pestarsi i piedi. Inoltre, per usare `mcd` in un altro programma bisogna copiare e incollare. La soluzione è la **programmazione modulare**: raggruppare le funzioni di uno stesso tema in un **modulo**, formato da due file.

| File | Che cosa contiene | Chi lo legge |
|---|---|---|
| **`calc.h`** (*header*, file di intestazione) | i **prototipi** delle funzioni e le costanti: l'**interfaccia**, cioè *che cosa* il modulo offre | chi usa il modulo |
| **`calc.c`** (implementazione) | le **definizioni** delle funzioni: *come* il modulo lo fa | chi scrive il modulo |
| **`main.c`** | il programma, che include `calc.h` e chiama le funzioni | |

Questo è esattamente ciò che abbiamo fatto con `math.h` e `libm`: noi leggiamo l'header e il linker collega il codice già compilato.

### Un esempio completo

Il file `calc.h`:

```c
#ifndef CALC_H
#define CALC_H

#define PI_GRECO 3.14159265358979

int somma(int a, int b);
int fattoriale(int n);
int mcd(int a, int b);
double area_cerchio(double raggio);

#endif
```

Il file `calc.c`:

```c
#include "calc.h"

static int controlla(int n) {
    return n >= 0;
}

int somma(int a, int b) {
    return a + b;
}

int fattoriale(int n) {
    if (!controlla(n))
        return -1;
    if (n <= 1)
        return 1;
    return n * fattoriale(n - 1);
}

int mcd(int a, int b) {
    if (b == 0)
        return a;
    return mcd(b, a % b);
}

double area_cerchio(double raggio) {
    return PI_GRECO * raggio * raggio;
}
```

Il file `main.c`:

```c
#include <stdio.h>
#include "calc.h"

int main(void) {
    printf("somma(3, 4) = %d\n", somma(3, 4));
    printf("fattoriale(5) = %d\n", fattoriale(5));
    printf("mcd(84, 36) = %d\n", mcd(84, 36));
    printf("area(2) = %.2f\n", area_cerchio(2));
    return 0;
}
```

Si compilano tutti i file `.c` con un solo comando:

```text
gcc -Wall -Wextra -std=c11 -D__USE_MINGW_ANSI_STDIO main.c calc.c -o calc.exe
calc.exe
somma(3, 4) = 7
fattoriale(5) = 120
mcd(84, 36) = 12
area(2) = 12.57
```

### `#include "..."` e le regole dell'header

* `#include <stdio.h>` con le parentesi angolari cerca l'header nelle cartelle del **compilatore**; `#include "calc.h"` con le virgolette lo cerca prima nella cartella del **file corrente**. Gli header nostri si includono con le virgolette.
* L'header contiene **dichiarazioni** (prototipi, costanti `#define`), mai **definizioni** di funzioni o di variabili. Se si definisce `int costante = 5;` in un header incluso da due file `.c`, ogni file ne produce una copia e il linker si ferma:

  ```text
  multiple definition of `costante'
  first defined here
  ```

* Si includono gli header, **mai** i file `.c`.

### Le guardie di inclusione

Se un file include due volte lo stesso header (direttamente o tramite un altro header), il compilatore vede le dichiarazioni due volte. Per i prototipi non è un problema, per altre cose sì: `int costante = 5;` incluso due volte dà `error: redefinition of 'costante'`. La protezione si chiama **guardia di inclusione**:

```c
#ifndef CALC_H
#define CALC_H
...
#endif
```

Si legge: «se `CALC_H` **non** è definito, definiscilo e tieni quanto segue; altrimenti salta tutto fino a `#endif`». La seconda inclusione trova `CALC_H` già definito e non fa niente. Ogni header ha la sua guardia, con un nome diverso (di solito il nome del file in maiuscolo).

### Dichiarazione e definizione

| | Dichiarazione | Definizione |
|---|---|---|
| Che cosa è | dice che la funzione esiste e com'è fatta | contiene il codice |
| Esempio | `int mcd(int a, int b);` | `int mcd(int a, int b) { … }` |
| Quante volte | quante servono (in ogni file che la usa) | **una sola** nel programma |
| Dove | nell'header | nel file `.c` |

### `static` a livello di file: le funzioni private

Nella sezione 13.5 abbiamo visto l'**ambito di file**. Una funzione dichiarata `static` è visibile **solo nel suo file**: `controlla` in `calc.c` serve solo al modulo e non compare nell'header. Un altro file che la usasse darebbe un errore del linker (`undefined reference to 'controlla'`). Le funzioni «di servizio» si rendono `static`: il modulo espone solo ciò che è nell'header.

### Compilare e collegare passo per passo

Con un solo comando `gcc` compila tutti i sorgenti e li unisce. Dietro le quinte fa quello che abbiamo visto nel Capitolo 5: ogni `.c` viene tradotto in un file oggetto `.o`, poi il **linker** li unisce.

![Dai sorgenti all'eseguibile con più file: compilazione di ogni file e collegamento](../immagini/cap13_compilazione_moduli.png)

```text
gcc -Wall -Wextra -std=c11 -D__USE_MINGW_ANSI_STDIO -c calc.c -o calc.o
gcc -Wall -Wextra -std=c11 -D__USE_MINGW_ANSI_STDIO -c main.c -o main.o
gcc main.o calc.o -o calc.exe
```

Il vantaggio: se si cambia solo `main.c`, basta ricompilare `main.c` e rifare il collegamento; `calc.o` resta quello di prima. Nei progetti grandi fa risparmiare molto tempo. Il linker è anche chi si lamenta quando manca un pezzo. Se si dimentica `calc.o`:

```text
gcc main.o -o calc.exe
main.o:main.c:(.text+0x6c): undefined reference to `somma'
main.o:main.c:(.text+0x84): undefined reference to `fattoriale'
...
collect2.exe: error: ld returned 1 exit status
```

`undefined reference` significa: «il compilatore conosce la funzione (c'è il prototipo), ma il linker non trova il suo codice».

### Le librerie

Un modulo già compilato si può raccogliere in una **libreria statica**: un archivio di file oggetto, con il nome `libNOME.a`. Si crea con il programma `ar`:

```text
ar rcs libcalc.a calc.o
```

Per usarla, si dice a `gcc` dove cercarla e come si chiama:

```text
gcc -Wall -Wextra -std=c11 -D__USE_MINGW_ANSI_STDIO main.c -L. -lcalc -o calc.exe
```

| Opzione | Significato |
|---|---|
| `-L.` | cerca le librerie anche nella cartella indicata (`.` = quella corrente) |
| `-lcalc` | usa la libreria `libcalc.a`: si scrive il nome **senza** `lib` e senza `.a` |
| `-lm` | usa la libreria matematica `libm` |

**L'ordine conta:** i sorgenti e i file oggetto vanno **prima** delle librerie. Con `gcc -L. -lcalc main.c -o calc.exe` il linker cerca la libreria prima di sapere che cosa serve e si lamenta con `undefined reference`.

Anche `-lm`, che abbiamo incontrato nella sezione 12.1, è una libreria: contiene il codice di `sqrt`, `pow` e delle altre funzioni di `math.h`. Con MinGW non è obbligatorio (il compilatore la collega da solo), ma sui sistemi Linux sì: `gcc main.c -o app -lm`. Scriverlo non fa mai male, ed è il modo corretto e portabile.

### In Code::Blocks

Con un progetto Code::Blocks i file si aggiungono al progetto (menu *Project → Add files…*): `main.c`, `calc.c` e `calc.h`. Il comando *Build* compila ogni `.c` e li collega, esattamente come i comandi sopra. Per usare una libreria si indicano il nome e la cartella nelle opzioni di collegamento del progetto (*Project → Build options → Linker settings* e *Search directories*; le voci possono cambiare con la versione dell'ambiente).

### Buone pratiche

* **Un modulo, un tema:** `geometria`, `calendario`, `calc`. Il nome del file è il nome del modulo.
* **L'header è la documentazione:** ogni prototipo ha un commento con che cosa fa, che cosa riceve e che cosa restituisce.
* **Il `main` sta in un file a parte**, il modulo no: così il modulo si riusa in un altro programma.
* **Meno si espone, meglio è:** le funzioni di servizio sono `static`, e non ci sono variabili globali nell'header.

### Esercizio 13.7 — La libreria geometrica (laboratorio)

Un programma di disegno tecnico (CAD) ha bisogno di calcoli geometrici. Costruisci il modulo `geometria`.

1. Scrivi `geometria.h` (con la guardia e una costante `PI_GRECO`) e `geometria.c` con almeno quattro funzioni: area e perimetro di un rettangolo, area di un cerchio, lunghezza della diagonale di un rettangolo (con `sqrt`). Il `main` sta in un terzo file, `main.c`, che legge i dati.
2. Compila in **tre modi**: un solo comando con tutti i `.c`; con `-c` e il collegamento separato; con una libreria `libgeometria.a` creata con `ar`. In tutti e tre, quali file cambiano se modifichi solo `main.c`?
3. Provoca di proposito quattro errori e leggi i messaggi: togli la guardia di inclusione e includi due volte l'header; dimentica `geometria.c` nel comando; dimentica `-lm` (e scrivi che cosa succede su MinGW); metti `-lgeometria` prima di `main.c`.
4. La diagonale usa una funzione di servizio per il quadrato. Rendila `static`: da dove non si può più chiamare?

## Domande di comprensione

1. Che differenza c'è tra funzione e procedura? Perché conviene usare i sottoprogrammi, e perché non rendono il programma più veloce? Che differenza c'è tra parametri formali e attuali? Che cosa significa che gli argomenti si passano «per valore»?
2. Che cosa devono contenere la definizione (intestazione e corpo) e il prototipo di una funzione? Perché si scrive il prototipo prima del `main`? Che cosa succede se prototipo e definizione non coincidono? Che differenza c'è tra una direttiva, un'istruzione e una funzione?
3. In quali segmenti è divisa la memoria di un programma? Che cosa succede quando una funzione viene chiamata e quando termina? Elenca che cosa contiene un record di attivazione e calcola la dimensione dell'RDA di `int f(int a, double b)` con una variabile locale `char c`. Perché la dimensione si conosce già in compilazione?
4. Perché `scambia(a, b)` non scambia le variabili del chiamante, mentre `scambia(&a, &b)` sì?
5. Che cosa sono il caso base e il passo ricorsivo? Che cosa sono l'espansione e la sostituzione? Che differenza c'è tra stampare prima o dopo la chiamata ricorsiva? Che cos'è la ricorsione mutua e perché richiede i prototipi? Che cosa succede se il caso base manca o non è raggiungibile?
6. Perché `fib_ric(40)` impiega molto più tempo della versione iterativa, pur senza riempire la pila? Quante mosse servono nella Torre di Hanoi con `n` dischi? In quali casi conviene la ricorsione?
7. Che differenza c'è tra ambito (*scope*) e tempo di vita (*life-time*) di una variabile? Perché le variabili locali si dicono automatiche? Come si comporta una variabile `static` in una funzione?
8. Che cos'è il mascheramento (*shadowing*) e perché è pericoloso? Quali sono i modi in cui chiamante e chiamato comunicano, con i loro pro e contro? Perché si evitano le variabili globali?
9. Che cosa contiene una variabile di tipo `int *`? Quanti byte occupa, e quanti un `char *`? Che differenza c'è tra `p`, `*p` e `&p`?
10. Perché a `scanf` si passa `&n`? Che cosa succede se si dimentica la `&`?
11. Perché in C il passaggio è sempre per valore, anche quando si passa un indirizzo? Perché non si deve mai restituire l'indirizzo di una variabile locale?
12. Che cosa contiene un header e che cosa un file `.c`? A che cosa servono le guardie di inclusione?
13. Che cosa significa `undefined reference`? Come si crea e come si usa una libreria statica con `ar`, `-L` e `-l`? Che cosa fa `-lm`?

## Riferimenti

* Funzioni in C: [cplusplus.com/doc/tutorial/functions](https://cplusplus.com/doc/tutorial/functions/)
* Puntatori: [cplusplus.com/doc/tutorial/pointers](https://cplusplus.com/doc/tutorial/pointers/)
* Opzioni del collegamento di `gcc` (`-l`, `-L`): [gcc.gnu.org/onlinedocs/gcc/Link-Options.html](https://gcc.gnu.org/onlinedocs/gcc/Link-Options.html)
* Guardie di inclusione e preprocessore: [gcc.gnu.org/onlinedocs/cpp](https://gcc.gnu.org/onlinedocs/cpp/)
