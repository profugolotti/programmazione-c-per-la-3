# CAPITOLO 7: Input da tastiera con `scanf`

## Introduzione e caso di studio

Un'associazione studentesca raccoglie le iscrizioni a un sondaggio sulle abitudini digitali con un piccolo programma: chiede età e altezza e le registra. Il programma è stato provato con l'input `17 1.65` e funziona. Poi arrivano gli utenti veri:

| Chi digita | Che cosa scrive | Che cosa registra il programma |
|---|---|---|
| Giulia | `17 1.65` | 17 anni, 1.65 m |
| Marco | `17 1,65` | 17 anni, **1.00 m** |
| Sara | `diciassette 1.65` | **0 anni, 0.00 m** |
| Luca | `17 anni` | 17 anni, **0.00 m** |

Nessun messaggio di errore, nessun blocco: dati sbagliati registrati in silenzio. Il programma non ha difetti di sintassi; il problema è che non sa che cosa è successo durante la lettura. In questo capitolo vediamo come funziona davvero `scanf`, dove vanno a finire i caratteri digitati, come capire se una lettura è riuscita e quali casi limite bisogna prevedere.

## Definizioni chiave

* **Standard input (`stdin`):** il canale da cui un programma legge i dati; di norma è la tastiera.
* **Buffer di input:** area di memoria in cui vengono raccolti i caratteri digitati, compreso l'a capo, quando si preme Invio.
* **Carattere di spaziatura (*whitespace*):** spazio, tabulazione o a capo.
* **Operatore indirizzo `&`:** restituisce l'indirizzo di memoria di una variabile, cioè il punto in cui `scanf` deve scrivere il valore letto.
* **Valore restituito da `scanf`:** il numero di variabili a cui è stato assegnato un valore.
* **`EOF` (*End Of File*):** valore negativo che le funzioni di input restituiscono quando l'input è terminato. Da tastiera si ottiene con **Ctrl+Z** seguito da Invio (in Windows).

## 7.1 `scanf` e l'operatore `&`

La funzione `scanf`, dichiarata in `<stdio.h>`, legge dati dallo standard input, li converte secondo la stringa di formato e li memorizza nelle variabili indicate:

```c
scanf(stringa_di_formato, &variabile1, &variabile2, ...);
```

Davanti a ogni variabile c'è l'operatore `&`. `printf` riceve i **valori** da stampare; `scanf`, invece, deve **modificare** le variabili, quindi le serve sapere **dove** si trovano in memoria: il loro indirizzo. Se si dimentica `&`, `scanf` riceve il valore (spesso casuale) della variabile e lo usa come se fosse un indirizzo, scrivendo in un punto qualunque della memoria. Il programma può bloccarsi o produrre risultati assurdi. Con `-Wall` il compilatore lo segnala:

```text
warning: format '%d' expects argument of type 'int *', but argument 2 has type 'int' [-Wformat=]
```

`int *` si legge "indirizzo di un `int`": lo vedremo meglio nel Capitolo 18, dedicato ai puntatori.

### Gli specificatori in `scanf`

Gli specificatori sono quelli di `printf`, con due differenze importanti.

* **In `scanf` non esistono flag né precisione.** La forma è `%[*][larghezza][lunghezza]conversione`: la **larghezza** è il numero **massimo** di caratteri da leggere, mentre `*` legge un dato e lo scarta senza assegnarlo. `"%.2f"` in `scanf` è un errore.
* **Per i reali il tipo va indicato esattamente:** `%f` per un `float`, `%lf` per un `double`. In `printf` un `float` viene convertito in `double` e `%f` va bene per entrambi; `scanf`, invece, riceve un indirizzo e deve sapere quanti byte scrivere. Con `%f` applicato a un `double` il valore letto risulta sbagliato.

| Tipo della variabile | `printf` | `scanf` |
|---|---|---|
| `int` | `%d` | `%d` |
| `unsigned int` | `%u` | `%u` |
| `char` | `%c` | `%c` |
| `float` | `%f` | `%f` |
| `double` | `%f` (oppure `%lf`) | `%lf` |

La tabella completa, per tutti i tipi, è nel Capitolo 8.

### Il programma del sondaggio

```c
/* sondaggio.c
 * Iscrizione a un sondaggio: legge eta' e altezza
 */
#include <stdio.h>

int main(void)
{
    int eta = 0;
    double altezza = 0.0;
    int letti;

    printf("Eta' e altezza in metri: ");
    letti = scanf("%d%lf", &eta, &altezza);
    printf("Valori letti: %d\n", letti);
    printf("Eta': %d anni, altezza: %.2f m\n", eta, altezza);
    return 0;
}
```

Il messaggio per l'utente si stampa **prima**, con `printf`. Una sola `scanf` può leggere più valori: l'utente può separarli con spazi o con a capo. La variabile `letti` conserva il **valore restituito** da `scanf`, che è la chiave per capire i casi della tabella iniziale (sezione 7.3).

## 7.2 Il buffer di input

Quello che l'utente digita non arriva subito al programma. I caratteri vengono raccolti nel **buffer di input** e consegnati solo quando si preme **Invio**; anche l'Invio entra nel buffer, come carattere `'\n'`. `scanf` preleva dal buffer i caratteri che le servono e **lascia tutti gli altri**, che verranno letti dalla successiva operazione di input.

Le regole di lettura sono poche:

* gli specificatori numerici (`%d`, `%u`, `%f`, `%lf`, …) e `%s` **saltano** gli spazi, le tabulazioni e gli a capo iniziali, poi leggono finché i caratteri formano un valore valido;
* `%c` **non salta nulla**: legge il primo carattere presente nel buffer, anche se è uno spazio o un `'\n'`;
* un carattere normale nella stringa di formato, come `/` in `"%d/%d/%d"`, deve comparire **identico** nell'input;
* uno **spazio** nella stringa di formato salta tutti gli spazi e gli a capo presenti in quel punto, anche nessuno.

| Istruzione | Input digitato | Risultato | Valore restituito | Resta nel buffer |
|---|---|---|---|---|
| `scanf("%d", &n)` | `   42` | `n` vale 42 | 1 | `\n` |
| `scanf("%d", &n)` | `42abc` | `n` vale 42 | 1 | `abc\n` |
| `scanf("%d", &n)` | `3.7` | `n` vale 3 | 1 | `.7\n` |
| `scanf("%d", &n)` | `abc` | `n` non viene modificata | 0 | `abc\n` |
| `scanf("%lf", &x)` | `5` | `x` vale 5.0 | 1 | `\n` |
| `scanf("%lf", &x)` | `1,65` | `x` vale 1.0 | 1 | `,65\n` |
| `scanf("%d/%d/%d", &g, &m, &a)` | `14/10/2026` | `g`, `m`, `a` valgono 14, 10, 2026 | 3 | `\n` |
| `scanf("%d/%d/%d", &g, &m, &a)` | `14-10-2026` | solo `g` vale 14 | 1 | `-10-2026\n` |
| `scanf("%2d%2d", &g, &m)` | `1410` | `g` vale 14, `m` vale 10 | 2 | `\n` |
| `scanf("%u", &u)` | `-1` | `u` vale 4294967295 | 1 | `\n` |

Alcune righe meritano attenzione:

* con `3.7` la lettura di un intero si ferma al punto: `n` vale 3 e `.7` resta nel buffer;
* con `1,65` il C usa il **punto** come separatore decimale, quindi la virgola ferma la lettura: è quello che è successo a Marco;
* con `%2d%2d` la larghezza permette di leggere numeri scritti attaccati;
* l'ultima riga mostra che `%u` accetta anche un numero negativo e lo converte in un valore senza segno, senza segnalare errori: è un caso del problema del segno che studieremo nel Capitolo 8.

## 7.3 Il valore restituito e i casi limite

`scanf` restituisce il **numero di variabili a cui è riuscita ad assegnare un valore**, oppure `EOF` se l'input è terminato prima di leggere qualunque dato. È l'unico modo per sapere se la lettura è andata bene. Rieseguendo il programma del sondaggio con gli input della tabella iniziale:

| Input | Valori letti | Che cosa è successo |
|---|---|---|
| `17 1.65` | 2 | Tutto regolare |
| `17 1,65` | 2 | Entrambe le letture riuscite, ma l'altezza è `1.0`: la virgola ha fermato la lettura e `,65` resta nel buffer |
| `diciassette 1.65` | 0 | `d` non può iniziare un intero: nessuna variabile modificata, e tutto l'input resta nel buffer |
| `17 anni` | 1 | Letta l'età; `a` non può iniziare un reale, quindi l'altezza non viene modificata |
| Ctrl+Z e Invio | −1 (`EOF`) | Input terminato |

Da questi casi si ricavano due regole pratiche:

* **Una variabile non letta conserva il valore che aveva.** Per questo nel programma `eta` e `altezza` sono inizializzate a 0: senza inizializzazione, dopo una lettura fallita conterrebbero un valore casuale.
* **Il valore restituito va sempre controllato.** Per ora possiamo solo stamparlo; con l'istruzione `if` (Capitolo 10) il programma potrà reagire, per esempio avvisando l'utente, e con i cicli (Capitolo 11) potrà ripetere la richiesta finché il dato non è valido.

Altri casi limite da conoscere:

* **Input vuoto.** Se l'utente preme solo Invio, uno specificatore numerico salta l'a capo e **continua ad aspettare**: il programma sembra bloccato, ma attende un numero.
* **Input troppo lungo.** Con `%d` un numero troppo grande per un `int` produce un valore sbagliato senza alcun avviso. Con le stringhe il rischio è peggiore (sezione 7.5).

## 7.4 Leggere caratteri: l'a capo residuo e `getchar`

Dopo la lettura di un numero, nel buffer resta il `'\n'` dell'Invio. Una successiva lettura con `%c` lo preleva subito, senza attendere l'utente:

```c
int eta;
char sesso;

printf("Eta': ");
scanf("%d", &eta);          /* l'utente digita 17 e Invio: nel buffer resta '\n' */
printf("Sesso (M/F): ");
scanf("%c", &sesso);        /* non attende: legge il '\n' rimasto */
printf("%d\n", sesso);      /* stampa 10, il codice ASCII dell'a capo */
```

La soluzione è uno **spazio prima di `%c`**: con `scanf(" %c", &sesso)` lo spazio nel formato salta spazi e a capo, e viene letto il primo carattere visibile digitato.

### `getchar`

La funzione `getchar()` legge **un solo carattere** dal buffer e lo restituisce. Il risultato va memorizzato in un `int`, non in un `char`: oltre ai 256 possibili caratteri, `getchar` deve poter restituire `EOF`, che è un valore negativo diverso da qualunque carattere.

```c
int c1 = getchar();
int c2 = getchar();
printf("%d %d\n", c1, c2);
```

Digitando `a` e Invio si ottiene `97 10`: la lettera `a` e l'a capo. Anche Invio è un carattere, e `getchar` non lo salta.

## 7.5 Leggere parole e righe

Una stringa è una sequenza di caratteri memorizzata in un vettore di `char`; i vettori saranno l'argomento dei Capitoli 13 e 14. Già ora, però, è utile sapere come leggere un nome.

```c
char nome[20];             /* spazio per 19 caratteri e il terminatore '\0' */
scanf("%19s", nome);       /* niente & davanti al nome di un vettore */
```

* **Niente `&`:** il nome di un vettore indica già il suo indirizzo. Scrivere `&nome` è un errore, che il compilatore segnala con un avviso.
* **`%s` legge una sola parola:** si ferma al primo spazio. Con l'input `Anna Maria`, in `nome` finisce `Anna` e ` Maria` resta nel buffer.
* **La larghezza è indispensabile:** `%19s` legge al massimo 19 caratteri, lasciando posto al terminatore. Senza larghezza, un nome troppo lungo scriverebbe oltre la fine del vettore, in memoria che appartiene ad altre variabili (*buffer overflow*).
* **I caratteri in eccesso restano nel buffer.** Con `%8s` e l'input `Evidenziatore`, nel vettore finisce `Evidenzi`, ma `atore` resta nel buffer e fa fallire la `scanf` successiva.

| Funzione | Che cosa legge | Note |
|---|---|---|
| `getchar()` | Un singolo carattere | Restituisce un `int`: il codice del carattere oppure `EOF` |
| `fgets(s, n, stdin)` | Un'intera riga, spazi compresi | Legge al massimo `n - 1` caratteri e conserva il `'\n'` finale, se c'è spazio. La useremo nel Capitolo 15 |
| `gets(s)` | Un'intera riga | **Da non usare mai.** Non conosce la dimensione del vettore e può scrivere oltre la sua fine; è stata eliminata dallo standard C11 |

> **Approfondimento: scartare il resto della riga.** La specifica `%[^\n]` legge tutti i caratteri **diversi** dall'a capo; con l'asterisco, `%*[^\n]`, li legge e li scarta. Quindi `scanf("%8s%*[^\n]", nome)` tiene al massimo 8 caratteri e butta via il resto della riga, così le letture successive ripartono pulite. Il metodo generale per svuotare il buffer usa un ciclo con `getchar` e lo vedremo nel Capitolo 11.

## 7.6 Errori frequenti

* **Dimenticare `&`** davanti a una variabile numerica o carattere: `scanf` scrive in un punto casuale della memoria.
* **Usare `%f` per un `double`:** il valore letto è errato. Per i `double` serve `%lf`.
* **Scrivere il messaggio nella stringa di formato:** in `scanf("Inserisci %d", &n)` il testo `Inserisci` non viene stampato, ma deve essere **digitato** dall'utente. Il messaggio va stampato prima, con `printf`.
* **Mettere `\n` o uno spazio alla fine del formato:** `scanf("%d\n", &n)` non termina dopo l'Invio, ma attende un carattere diverso da spazi e a capo, e il programma sembra bloccato.
* **Ignorare il valore restituito:** se l'input non è valido la variabile non cambia, e i caratteri non validi restano nel buffer, facendo fallire anche le letture successive.
* **Usare `fflush(stdin)` per svuotare il buffer:** lo standard non ne definisce il comportamento; con alcuni compilatori Windows funziona, altrove no. Non va usato.

### Esercizio 7.1 — Il distributore di biglietti

Il distributore automatico di una linea di autobus usa questo programma per preparare il biglietto. Il programma compila, ma non funziona come previsto.

```c
#include <stdio.h>

int main(void)
{
    int zone;
    char tipo;
    double credito;

    printf("Numero di zone: ");
    scanf("%d", zone);
    printf("Tipo (O = ordinario, R = ridotto): ");
    scanf("%c", &tipo);
    printf("Credito inserito: ");
    scanf("%f", &credito);
    printf("Biglietto %c per %d zone, credito %.2f EUR\n", tipo, zone, credito);
    return 0;
}
```

1. Compila con il comando raccomandato: quali avvisi ottieni? Collega ciascuno a un errore del codice.
2. C'è un terzo errore che il compilatore non segnala: con l'input `2`, Invio, `R`, Invio, `5.50`, Invio, che cosa legge la `scanf` del tipo? Disegna il contenuto del buffer dopo ogni lettura.
3. Correggi il programma e fai stampare, dopo ogni lettura, il valore restituito da `scanf`.
4. Prova il programma corretto con questi input e annota per ciascuno valori letti e valori restituiti: `2 R 5.50`; `due R 5.50`; `2 R 5,50`; `2 ridotto 5.50`. Quali dati registrati sono sbagliati senza che l'utente se ne accorga?
5. Quali **casi limite** dovrebbe gestire un distributore vero (numero di zone, tipo, credito)? Quali di questi controlli potrai scrivere solo dopo aver studiato l'istruzione `if`?

### Esercizio 7.2 — Il codice di un collega

Un collega ha scritto questo frammento per registrare l'utente di un servizio di streaming e leggere un codice promozionale in esadecimale:

```c
char name[100];
int i;
printf("Enter your name and your age: ");
scanf("%s", &name);
scanf("%d", &i);
printf("Mr. %s , %d years old.\n", str, i);
printf("Enter a hexadecimal number: ");
scanf("%x", &i);
printf("You have entered %#x (%d).\n", i, i);
```

1. Individua i due errori: quale impedisce la compilazione? Quale produce solo un avviso?
2. Dopo averli corretti, che cosa succede con l'input `Ugo Rossi 16`? E con `Ugo 16`?
3. Con il codice promozionale `ff`, che cosa stampa l'ultima riga? E con `FF`? E con `0x1A`?
4. Perché `char name[100]` non protegge dal *buffer overflow*? Come va scritta la `scanf` del nome?

## Domande di comprensione

1. Perché in `scanf` le variabili numeriche sono precedute da `&`, mentre in `printf` no? Perché il nome di un vettore di `char` non vuole `&`?
2. Che cos'è il buffer di input? Che cosa contiene dopo che l'utente ha digitato `42` e premuto Invio, e dopo che `scanf("%d", &n)` ha letto il numero?
3. Che cosa restituisce `scanf`? Che cosa contiene una variabile che `scanf` non è riuscita a leggere? Perché conviene inizializzarla?
4. Perché `%f` e `%lf` sono intercambiabili in `printf` ma non in `scanf`?
5. Spiega il problema dell'a capo residuo con `%c` e come si risolve.
6. Che differenza c'è tra `%s` e `fgets` nella lettura di un nome? Perché `gets` non va mai usata?
7. Che cosa succede se l'utente scrive un numero decimale con la virgola invece del punto? E se scrive un numero in lettere?
8. Elenca tre errori frequenti nell'uso di `scanf` e spiega per ciascuno che cosa succede durante l'esecuzione.

## Riferimenti

* `scanf`: [cplusplus.com/reference/cstdio/scanf](https://cplusplus.com/reference/cstdio/scanf/)
* `getchar`: [cplusplus.com/reference/cstdio/getchar](https://cplusplus.com/reference/cstdio/getchar/)
* `fgets`: [cplusplus.com/reference/cstdio/fgets](https://cplusplus.com/reference/cstdio/fgets/)
* `gets`: [cplusplus.com/reference/cstdio/gets](https://cplusplus.com/reference/cstdio/gets/)

