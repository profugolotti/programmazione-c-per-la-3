# CAPITOLO 15: Stringhe

## Introduzione e caso di studio

Per usare il registro elettronico, un videogioco online o la piattaforma della scuola bisogna prima **registrarsi**: si sceglie uno *username* e una *password*, e il sistema controlla che rispettino alcune regole. Proviamo a scrivere noi quel controllo. Le regole sono queste.

* **Username:** da 3 a 15 caratteri; solo lettere, cifre e il trattino basso `_`; deve cominciare con una lettera. Si memorizza tutto in minuscolo, così `Anna_R` e `anna_r` sono lo stesso utente.
* **Password:** almeno 8 caratteri, con almeno una maiuscola, una minuscola, una cifra e un simbolo; nessuno spazio; non deve contenere lo username. Va digitata **due volte uguale**, per conferma.
* **Accesso:** chi rientra digita username e password; il programma li confronta con quelli registrati e, al terzo errore, blocca l'account.

Con quello che sappiamo, uno username di 15 caratteri richiederebbe 15 variabili `char`, oppure un array di `char` (Capitolo 14) e un contatore che dica quanti caratteri sono davvero usati. Ma c'è un problema in più: lo username si legge da tastiera, si stampa, si confronta, si copia, e ogni volta bisognerebbe portarsi dietro la sua lunghezza.

Il C risolve il problema con una **convenzione**: dopo l'ultimo carattere si scrive un carattere speciale, il **terminatore** `'\0'`, che dice «la stringa finisce qui». Un array di `char` con il terminatore è una **stringa**: tutte le funzioni che la ricevono sanno dove finisce senza bisogno di altri parametri.

In questo capitolo vediamo come una stringa sta in memoria, come si legge da tastiera senza rischi, come si scorre carattere per carattere, che cosa offre la libreria `string.h`, come si scrive il programma completo della registrazione e, per finire, qualche funzione ricorsiva sulle stringhe.

## Definizioni chiave

* **Stringa:** sequenza di caratteri memorizzata in un array di `char` e chiusa dal terminatore.
* **Terminatore `'\0'`:** il carattere di codice 0 (sezione 8.4), che segna la fine della stringa. Non è la cifra `'0'`, che ha codice 48.
* **Costante stringa (letterale):** una stringa scritta tra virgolette doppie nel programma, come `"anna"`; il compilatore aggiunge da solo il terminatore.
* **Lunghezza:** il numero di caratteri prima del terminatore; si calcola con `strlen`.
* **Capacità:** il numero di `char` dell'array, cioè i byte che `sizeof` restituisce; deve essere almeno la lunghezza più uno.
* **Stringa vuota:** la stringa `""`, di lunghezza 0: contiene solo il terminatore.
* **Ordine lessicografico:** l'ordine «da dizionario» delle stringhe, ottenuto confrontando i codici dei caratteri uno alla volta.
* **Buffer overflow:** scrittura oltre la fine di un array, per esempio copiando una stringa più lunga della capacità della destinazione.

## 15.1 Stringhe come array di `char`

### Il terminatore

Una stringa si dichiara come un array di `char` e si può inizializzare con una costante stringa:

```c
char user[16] = "anna";
```

L'array ha 16 caselle: le prime quattro contengono `'a'`, `'n'`, `'n'`, `'a'`, la quinta il terminatore `'\0'`, le altre sono azzerate come in ogni inizializzazione parziale (sezione 14.2). In uno username di questo array ci stanno al massimo **15** caratteri, perché uno spazio va sempre lasciato al terminatore.

Se la dimensione si omette, il compilatore conta i caratteri e **aggiunge uno** per il terminatore: `char s[] = "ciao";` riserva 5 byte. Diverso è inizializzare l'array carattere per carattere: `char t[] = {'c', 'i', 'a', 'o'};` riserva 4 byte e **non** contiene il terminatore, quindi non è una stringa.

![Mappa della RAM a quadretti (un quadretto = 1 byte): char user[16] = "anna" occupa una riga intera, con i codici 97 110 110 97, il terminatore e undici zeri; char s[] = "ciao" occupa 5 byte, l'ultimo è il terminatore; char t[] = {'c','i','a','o'} occupa 4 byte, seguiti da altri dati](../immagini/cap15_mappa_stringa.png)

Nella mappa ogni quadretto è un `char`, cioè un byte (Capitolo 8): sopra c'è il carattere, sotto il suo codice ASCII. Il terminatore (in verde) è un byte che vale 0. Dopo la `'o'` di `t`, invece, ci sono altri dati del programma: una funzione che cercasse la fine di `t` proseguirebbe nella memoria che non le appartiene, come un indice fuori dai limiti (sezione 14.5).

### Lunghezza e capacità

Due numeri descrivono una stringa: la **capacità** dell'array, data da `sizeof` (sezione 14.2), e la **lunghezza** della stringa, data dalla funzione `strlen` della libreria `string.h`, che conta i caratteri fino al terminatore escluso. Entrambi sono di tipo `size_t` e si stampano con `%zu`.

```c
#include <stdio.h>
#include <string.h>

int main(void) {
    char user[16] = "anna";
    char s[] = "ciao";
    char doppia[] = "anna\0rossi";

    printf("user:   sizeof %2zu, strlen %zu\n", sizeof user, strlen(user));
    printf("s:      sizeof %2zu, strlen %zu\n", sizeof s, strlen(s));
    printf("doppia: sizeof %2zu, strlen %zu\n", sizeof doppia, strlen(doppia));
    printf("[%s] [%s] [%s]\n", user, s, doppia);
    printf("Un char occupa %zu byte\n", sizeof user[1]);
    return 0;
}
```

```text
user:   sizeof 16, strlen 4
s:      sizeof  5, strlen 4
doppia: sizeof 11, strlen 4
[anna] [ciao] [anna]
Un char occupa 1 byte
```

La terza riga merita attenzione. `"anna\0rossi"` contiene un terminatore **in mezzo**: l'array è lungo 11 byte (10 caratteri più il terminatore finale), ma per `strlen` e per `printf` la stringa finisce al primo `'\0'`, e `rossi` non viene mai vista. Il terminatore non è un carattere qualunque: è il segnale di fine.

> **Attenzione:** con `printf("%d", strlen(s))` il `gcc` avvisa: `format '%d' expects argument of type 'int', but argument 2 has type 'size_t'`. La lunghezza si stampa con `%zu`, come `sizeof`.

### Stampare una stringa

Una stringa si stampa con lo specificatore `%s` di `printf` oppure con `puts`, che aggiunge da sola l'a capo. Con `%s` valgono la larghezza e l'allineamento del Capitolo 6: `%-15s` stampa la stringa a sinistra in un campo di 15 caratteri, utile per incolonnare.

```c
printf("%s\n", user);         /* anna                          */
puts(user);                   /* anna, con l'a capo            */
printf("[%-8s]\n", user);     /* [anna    ]                    */
printf("[%8s]\n", user);      /* [    anna]                    */
```

Sia `%s` sia `puts` stampano **fino al terminatore**. Stampare `t`, che non lo ha, è comportamento indefinito: si vedono i caratteri di `t` seguiti da quello che capita in memoria, finché per caso si incontra un byte a zero.

### Un carattere o una stringa?

Apici e virgolette non sono intercambiabili:

| Scrittura | Che cos'è | Byte |
|---|---|---|
| `'a'` | un carattere, cioè il numero 97 | 1 |
| `"a"` | una stringa: `'a'` e `'\0'` | 2 |
| `'\0'` | il terminatore, cioè il numero 0 | 1 |
| `""` | la stringa vuota: solo `'\0'` | 1 |

Per questo `char c = "a";` e `if (user[0] == "a")` sono sbagliati: il `gcc` li compila, ma avvisa (`initialization of 'char' from 'char *' makes integer from pointer without a cast` e `comparison between pointer and integer`), e per noi contano come errori. Un carattere si confronta con un carattere: `user[0] == 'a'`.

### Quando il posto non basta

| Dichiarazione | Che cosa succede con il `gcc` 8.1 |
|---|---|
| `char s[5] = "ciao";` | corretta: 4 caratteri e il terminatore |
| `char s[3] = "ciao";` | avviso `initializer-string for array of chars is too long`: i caratteri in più vengono scartati |
| `char s[4] = "ciao";` | **nessun avviso**: in C è permesso, ma il terminatore non c'è e `s` non è una stringa |

Il terzo caso è la trappola più subdola: il programma compila pulito e sbaglia più avanti, quando `strlen` o `printf` cercano la fine. La regola è semplice: **la capacità è sempre la lunghezza massima più uno**. Un PIN di 4 cifre si memorizza in `char pin[5]`.

> **Una riga sui puntatori.** Si incontra anche la scrittura `char *p = "ciao";`: qui `p` è un puntatore (sezione 13.6) a una costante stringa che il programma **non può modificare**; un'assegnazione come `p[0] = 'C';` compila, ma il programma va in crash. Nel corso usiamo sempre gli array, `char s[] = "ciao";`, che si possono modificare; i puntatori a carattere li riprenderemo nel Capitolo 18.

### Esercizio 15.1 — Il messaggio SMS

Un SMS contiene al massimo 160 caratteri; un'app di messaggistica deve memorizzarlo, contarne i caratteri e mostrare quanti ne restano.

1. Dichiara l'array per un SMS. Quanti `char` servono, e perché non 160?
2. Prevedi `sizeof` e `strlen` di `char a[] = "Ciao!";`, `char b[160] = "Ci vediamo alle 8";`, `char c[] = "";`, `char d[] = "ok\0ko";`, poi verifica con un programma. Quali delle quattro sono stringhe? E `char e[] = {'o', 'k'};`?
3. Scrivi un programma che, dato il messaggio `b`, stampa `Caratteri: 17, ne restano 143`. Il testo dice che l'app mostra anche l'ora di invio: serve per questo calcolo?

## 15.2 Leggere una stringa in modo sicuro

### `scanf` legge una parola

Nella sezione 7.5 abbiamo visto come leggere un nome con `scanf`:

```c
char user[16];
scanf("%15s", user);       /* niente &: il nome dell'array e' gia' un indirizzo */
```

La larghezza `%15s` impedisce di scrivere oltre la fine dell'array (*buffer overflow*), ma `%s` si ferma al primo spazio. Per uno username va bene, perché non contiene spazi; per nome e cognome, per una frase o per una password con uno spazio dentro no.

### `fgets` legge una riga

La funzione `fgets` di `stdio.h` legge un'**intera riga**, spazi compresi:

```c
fgets(s, sizeof s, stdin);
```

I tre argomenti sono l'array in cui scrivere, la sua **capacità** e da dove leggere (`stdin`, la tastiera). `fgets` legge al massimo `sizeof s - 1` caratteri, mette sempre il terminatore e, se c'è posto, **conserva l'a capo** finale:

```c
#include <stdio.h>

int main(void) {
    char nome[30];

    printf("Nome e cognome: ");
    fgets(nome, sizeof nome, stdin);
    printf("[%s]\n", nome);
    return 0;
}
```

```text
INPUT
Anna Maria Rossi
OUTPUT
Nome e cognome: [Anna Maria Rossi
]
```

La parentesi chiusa finisce sulla riga successiva: nella stringa c'è anche il `'\n'` digitato con Invio. Per confrontare o controllare la stringa, l'a capo va tolto.

C'è poi il caso opposto: la riga è **più lunga** della capacità. Con `char s[8]` e l'input `mariorossi99`, in `s` finisce `marioro` (7 caratteri più il terminatore), senza a capo, e il resto `ssi99` con il suo a capo **resta nel buffer**: la lettura successiva lo troverebbe lì, invece di aspettare l'utente.

### Una funzione che legge bene

Raccogliamo tutto in una funzione che useremo per il resto del capitolo. `leggi_riga` legge una riga con `fgets`; se trova l'a capo lo sostituisce con il terminatore; se non lo trova, l'a capo (ed eventualmente il resto di una riga troppo lunga) è rimasto nel buffer, e la funzione **svuota il buffer**, leggendo e scartando con `getchar` (Capitolo 11) i caratteri fino all'a capo:

```c
#include <stdio.h>

#define CAP_USER 16

void leggi_riga(char s[], int cap);

int main(void) {
    char user[CAP_USER];

    printf("Username: ");
    leggi_riga(user, CAP_USER);
    printf("[%s]\n", user);
    printf("Username: ");
    leggi_riga(user, CAP_USER);
    printf("[%s]\n", user);
    return 0;
}

void leggi_riga(char s[], int cap) {
    int i = 0;
    int c;

    if (fgets(s, cap, stdin) == NULL) {   /* input finito: stringa vuota */
        s[0] = '\0';
        return;
    }
    while (s[i] != '\n' && s[i] != '\0')
        i++;
    if (s[i] == '\n')
        s[i] = '\0';                      /* c'era l'a capo: lo tolgo */
    else {
        c = getchar();                    /* riga troppo lunga: svuoto il buffer */
        while (c != '\n' && c != EOF)
            c = getchar();
    }
}
```

```text
INPUT
mariorossi2009_superlungo
anna
OUTPUT
Username: [mariorossi2009_]
Username: [anna]
```

La prima riga è stata tagliata a 15 caratteri, e la seconda lettura è ripartita pulita. Qualche dettaglio:

* `fgets` restituisce `NULL` (sezione 12.2) quando l'input è finito; in quel caso la funzione restituisce una stringa vuota;
* la capacità si passa come parametro: dentro la funzione `sizeof s` darebbe 8, i byte di un indirizzo (sezione 14.6). Nel `main`, dove `user` è l'array, si può scrivere `leggi_riga(user, sizeof user)`;
* il ciclo `while` che cerca l'a capo è il primo esempio di **scorrimento** di una stringa, che vediamo nella prossima sezione.

### La trappola: `scanf` seguita da `fgets`

Che cosa succede se si legge prima un numero e poi una riga?

```c
#include <stdio.h>

int main(void) {
    int eta;
    char nome[30];

    printf("Eta': ");
    scanf("%d", &eta);
    printf("Nome: ");
    fgets(nome, sizeof nome, stdin);
    printf("[%d] [%s]\n", eta, nome);
    return 0;
}
```

```text
INPUT
16
Anna Rossi
OUTPUT
Eta': Nome: [16] [
]
```

Il programma non aspetta il nome. `scanf("%d")` legge `16` e si ferma davanti all'a capo, che **resta nel buffer** (sezione 7.3); `fgets` lo trova subito e legge una riga vuota. Il rimedio è svuotare il buffer dopo la `scanf`, con lo stesso ciclo di `leggi_riga`:

```c
scanf("%d", &eta);
c = getchar();                 /* scarto il resto della riga, a capo compreso */
while (c != '\n' && c != EOF)
    c = getchar();
```

Un'altra strada è leggere **tutto** con `fgets` e poi convertire la stringa in numero, con le funzioni `atoi` (di `stdlib.h`) o `sscanf` (di `stdio.h`, una `scanf` che legge da una stringa invece che dalla tastiera). Le citiamo soltanto: nel corso, per i numeri, resta `scanf`.

La funzione `gets`, che legge una riga senza conoscere la capacità dell'array, non va **mai** usata (sezione 7.5): è stata eliminata dallo standard C11.

### Esercizio 15.2 — La biglietteria del cinema

Il programma di una biglietteria chiede **prima** il numero di posti e **poi** nome e cognome dello spettatore, che possono contenere spazi (`Maria De Luca`).

1. Scrivi il programma con `scanf` per i posti e `fgets` per il nome, e provalo: che cosa succede? Spiega perché, poi correggilo.
2. Quale capacità scegli per il nome? Che cosa succede se lo spettatore digita un nome più lungo? Prova con un nome di 40 caratteri, prima con `fgets` e poi con `leggi_riga`.
3. La biglietteria registra anche il titolo del film, ma lo spettatore lo sceglie da un menu numerato: serve leggerlo come stringa?

## 15.3 Scorrere una stringa

### Il ciclo fino al terminatore

Per lavorare su ogni carattere di una stringa si usa un ciclo che si ferma al terminatore:

```c
for (i = 0; s[i] != '\0'; i++)
    /* ... s[i] ... */;
```

Non serve conoscere la lunghezza: il ciclo la scopre da solo. È anche il modo per scrivere la **propria** `strlen`:

```c
int lunghezza(char s[]) {
    int i = 0;

    while (s[i] != '\0')
        i++;
    return i;
}
```

Si vede spesso anche la forma `for (i = 0; i < strlen(s); i++)`, che però ha due difetti. Con `int i`, il `gcc` avvisa: `comparison of integer expressions of different signedness: 'int' and 'size_t' [-Wsign-compare]` (`strlen` restituisce un `size_t`, senza segno). E la condizione chiama `strlen` a **ogni giro**, ricontando ogni volta tutta la stringa. Il confronto con `'\0'` è più semplice e più veloce.

### Classificare i caratteri: `ctype.h`

Nella sezione 12.4 abbiamo usato le funzioni di `ctype.h` sui caratteri letti con `getchar`; ora le applichiamo ai caratteri di una stringa. Ne aggiungiamo due:

| Funzione | Vero se il carattere è… |
|---|---|
| `isalnum(c)` | una lettera **o** una cifra (*alphanumeric*) |
| `ispunct(c)` | un segno di punteggiatura o un simbolo: `! ? . , _ # @ $ %` … |

Le funzioni lavorano sui **codici** dei caratteri (tabella ASCII, sezione 8.4). Con `c = 0x30` (la cifra `'0'`) sono vere `isdigit` e `isalnum`; con `c = 0x41` (`'A'`) sono vere `isalpha`, `isupper` e `isalnum`; con `c = 0x61` (`'a'`) `isalpha`, `islower` e `isalnum`. Nessuna delle tre è uno spazio, quindi `isspace` è falsa.

Ogni funzione si può anche scrivere senza libreria, con i confronti tra caratteri della sezione 12.4: `c >= '0' && c <= '9'` per una cifra, `c - 'a' + 'A'` per passare da minuscola a maiuscola.

### Lo username è valido?

Con un ciclo e `ctype.h` le regole dello username diventano una funzione. Lo username si porta prima in minuscolo, **modificando la stringa sul posto**: come ogni array, la stringa passa per indirizzo (sezione 14.6) e la funzione lavora sui caratteri del chiamante.

```c
#include <stdio.h>
#include <ctype.h>

void in_minuscolo(char s[]);
int username_valido(char u[]);

int main(void) {
    char a[] = "Anna_R", b[] = "4ever", c[] = "al", d[] = "mario.rossi";

    in_minuscolo(a);
    printf("%-12s %d\n", a, username_valido(a));
    printf("%-12s %d\n", b, username_valido(b));
    printf("%-12s %d\n", c, username_valido(c));
    printf("%-12s %d\n", d, username_valido(d));
    return 0;
}

void in_minuscolo(char s[]) {
    int i;

    for (i = 0; s[i] != '\0'; i++)
        if (s[i] >= 'A' && s[i] <= 'Z')
            s[i] = s[i] - 'A' + 'a';
}

int username_valido(char u[]) {
    int i;

    if (!isalpha(u[0]))            /* vale anche per la stringa vuota */
        return 0;
    for (i = 0; u[i] != '\0'; i++)
        if (!isalnum(u[i]) && u[i] != '_')
            return 0;
    return i >= 3 && i <= 15;      /* alla fine del ciclo i e' la lunghezza */
}
```

```text
anna_r       1
4ever        0
al           0
mario.rossi  0
```

Tre osservazioni.

* `in_minuscolo` è scritta **senza libreria**, con i confronti della sezione 12.4: solo le maiuscole cambiano, spostandosi di `'a' - 'A'` (32) posizioni nella tabella ASCII. Con `ctype.h` il corpo del ciclo sarebbe `s[i] = tolower(s[i]);`: `tolower` **restituisce** il minuscolo, che va riassegnato. Saper scrivere entrambe le versioni serve, perché alcuni esercizi vietano le librerie.
* Il controllo del primo carattere copre anche la **stringa vuota**: se lo username è `""`, `u[0]` è il terminatore, che non è una lettera.
* Il ciclo esce con `return 0` appena trova un carattere non ammesso, come i cicli con flag del Capitolo 11; se arriva in fondo, `i` è proprio la lunghezza e serve per l'ultimo controllo.

### Quanto è forte la password?

Per la password servono quattro **flag**, uno per tipo di carattere, che partono da 0 e diventano 1 appena si trova un carattere di quel tipo. Molti siti mostrano un «misuratore di robustezza»: un punto per la lunghezza sufficiente e uno per ogni tipo presente.

```c
#include <stdio.h>
#include <ctype.h>

int punteggio(char p[]);

int main(void) {
    printf("%-12s %d/5\n", "ciao", punteggio("ciao"));
    printf("%-12s %d/5\n", "ciaociao", punteggio("ciaociao"));
    printf("%-12s %d/5\n", "Ciao2026", punteggio("Ciao2026"));
    printf("%-12s %d/5\n", "Gatto!2026", punteggio("Gatto!2026"));
    return 0;
}

int punteggio(char p[]) {
    int i;
    int maiuscola = 0, minuscola = 0, cifra = 0, simbolo = 0;

    for (i = 0; p[i] != '\0'; i++) {
        if (isupper(p[i]))
            maiuscola = 1;
        else if (islower(p[i]))
            minuscola = 1;
        else if (isdigit(p[i]))
            cifra = 1;
        else if (ispunct(p[i]))
            simbolo = 1;
    }
    return (i >= 8) + maiuscola + minuscola + cifra + simbolo;
}
```

```text
ciao         1/5
ciaociao     2/5
Ciao2026     4/5
Gatto!2026   5/5
```

La funzione riceve anche costanti stringa, come `"ciao"`: il parametro `char p[]` riceve l'indirizzo del primo carattere, qualunque sia la stringa. L'espressione `(i >= 8)` vale 1 se la condizione è vera e 0 se è falsa (Capitolo 9), quindi si può sommare ai flag.

### Contare le parole

Contare le parole di una frase sembra facile: «gli spazi più uno». Ma gli spazi possono essere ripetuti, all'inizio o alla fine, e la regola non funziona più. Conviene contare gli **inizi** di parola: un carattere che non è uno spazio, preceduto da uno spazio o dall'inizio della stringa. Una variabile `dentro` ricorda se siamo dentro una parola:

```c
#include <stdio.h>

int conta_parole(char s[]);

int main(void) {
    printf("%d\n", conta_parole("che bella giornata"));
    printf("%d\n", conta_parole("   che   bella  giornata  "));
    printf("%d\n", conta_parole(""));
    return 0;
}

int conta_parole(char s[]) {
    int i, parole = 0, dentro = 0;

    for (i = 0; s[i] != '\0'; i++) {
        if (s[i] == ' ')
            dentro = 0;
        else if (!dentro) {        /* inizia una nuova parola */
            dentro = 1;
            parole++;
        }
    }
    return parole;
}
```

```text
3
3
0
```

Con la stessa variabile `dentro` si possono trasformare le **iniziali** delle parole in maiuscole (`cHe bElLA` → `Che Bella`): il carattere che apre una parola si porta in maiuscolo, gli altri in minuscolo. Lo vedremo nell'eserciziario.

### Esercizio 15.3 — Gli hashtag

Un social network accetta un hashtag se comincia con `#`, è seguito da almeno un carattere e contiene solo lettere, cifre e `_` (niente spazi né accenti).

1. Individua i casi limite: `#`, `##ciao`, `#ciao mondo`, `#2026`, `#Gita_Roma`. Quali sono validi?
2. Scrivi `int hashtag_valido(char h[])`, con un ciclo fino al terminatore e le funzioni di `ctype.h`, e provala con i casi del punto 1.
3. Scrivi una funzione che conta quanti `#` ci sono in un post letto con `leggi_riga`. Un post contiene anche le menzioni (`@nome`) e gli emoji: ti servono per questo conteggio?

## 15.4 La libreria `string.h`

### Le quattro funzioni principali

Le operazioni più comuni sulle stringhe sono già pronte nella libreria `string.h`:

| Funzione | Che cosa fa | Attenzione |
|---|---|---|
| `strlen(s)` | restituisce la lunghezza di `s` | il risultato è un `size_t`: si stampa con `%zu` |
| `strcpy(dest, src)` | copia `src` in `dest`, terminatore compreso | **non controlla** che `dest` sia abbastanza grande |
| `strcat(dest, src)` | accoda `src` alla fine di `dest` | stesso problema: in `dest` devono starci tutte e due |
| `strcmp(a, b)` | confronta le due stringhe: restituisce un valore **negativo** se `a` viene prima di `b`, **zero** se sono uguali, **positivo** se viene dopo | si usa solo il **segno** del risultato |

```c
#include <stdio.h>
#include <string.h>

int main(void) {
    char user[16];
    char saluto[32];
    char pass[21] = "Gatto!2026";
    char conferma[21] = "Gatto!2026";

    strcpy(user, "anna");
    strcpy(saluto, "Benvenuto, ");
    strcat(saluto, user);
    strcat(saluto, "!");
    printf("%s (%zu caratteri)\n", saluto, strlen(saluto));

    if (strcmp(pass, conferma) == 0)
        printf("Le password coincidono\n");
    else
        printf("Le password sono diverse\n");
    return 0;
}
```

```text
Benvenuto, anna! (16 caratteri)
Le password coincidono
```

### Quello che non si può fare

Come per gli array (sezione 14.2), una stringa non si assegna e non si confronta con gli operatori:

```c
user = "anna";                 /* ERRORE: assignment to expression with array type */
if (pass == conferma)          /* SBAGLIATO: nessun avviso, ma confronta gli indirizzi */
if (pass == "Gatto!2026")      /* SBAGLIATO: il gcc avvisa */
```

Il secondo caso è il più pericoloso: `pass` e `conferma` sono due array diversi, quindi i loro indirizzi sono sempre diversi e la condizione è **sempre falsa**, anche quando le password coincidono. Il `gcc` 8.1 non dà nessun avviso. Nel terzo caso, con una costante, avvisa: `comparison with string literal results in unspecified behavior [-Waddress]`. Due stringhe si confrontano **sempre** con `strcmp`.

### L'ordine delle stringhe

`strcmp` confronta i caratteri uno alla volta, con i loro codici ASCII, e si ferma alla prima differenza (o al terminatore). È l'ordine del dizionario, con due sorprese: le maiuscole hanno codici **minori** delle minuscole, e una stringa che è l'inizio di un'altra viene prima.

```c
#include <stdio.h>
#include <string.h>

void ordine(char a[], char b[]);

int main(void) {
    ordine("anna", "anna");
    ordine("anna", "andrea");
    ordine("Zeta", "alfa");
    ordine("ciao", "ciaone");
    ordine("Anna", "anna");
    return 0;
}

void ordine(char a[], char b[]) {
    int r = strcmp(a, b);

    if (r < 0)
        printf("%-6s viene prima di %s\n", a, b);
    else if (r > 0)
        printf("%-6s viene dopo     %s\n", a, b);
    else
        printf("%-6s e' uguale a    %s\n", a, b);
}
```

```text
anna   e' uguale a    anna
anna   viene dopo     andrea
Zeta   viene prima di alfa
ciao   viene prima di ciaone
Anna   viene prima di anna
```

* `"anna"` e `"andrea"` differiscono al terzo carattere: `'n'` (110) viene dopo `'d'` (100).
* `"Zeta"` viene prima di `"alfa"` perché `'Z'` vale 90 e `'a'` 97: tutte le maiuscole precedono tutte le minuscole.
* `"ciao"` finisce prima di `"ciaone"`: il terminatore (0) è minore di `'n'`.
* `"Anna"` e `"anna"` sono **diverse**. Per questo lo username si porta in minuscolo prima di salvarlo e di confrontarlo, mentre la password resta sensibile alle maiuscole.

Il valore esatto restituito da `strcmp` non è fissato dallo standard: con il `gcc` di MinGW `strcmp("abc", "abd")` vale `-1`, con altri compilatori può valere la differenza dei codici dei due caratteri o un altro numero negativo. Si confronta quindi con 0, mai con `-1` o con `1`.

### Le stesse funzioni, scritte a mano

Le funzioni di `string.h` non hanno niente di magico: sono cicli fino al terminatore. Scriverle è un ottimo esercizio, e capita di doverlo fare quando una libreria non è disponibile.

```c
#include <stdio.h>

void copia(char dest[], char src[]);
int confronta(char a[], char b[]);

int main(void) {
    char a[16];

    copia(a, "anna");
    printf("[%s]\n", a);
    printf("%d %d %d\n", confronta(a, "anna") == 0,
           confronta(a, "andrea") > 0, confronta("Zeta", "alfa") < 0);
    return 0;
}

void copia(char dest[], char src[]) {
    int i = 0;

    while (src[i] != '\0') {
        dest[i] = src[i];
        i++;
    }
    dest[i] = '\0';                /* il terminatore va copiato a parte */
}

int confronta(char a[], char b[]) {
    int i = 0;

    while (a[i] != '\0' && a[i] == b[i])
        i++;
    return a[i] - b[i];            /* differenza dei codici al primo carattere diverso */
}
```

```text
[anna]
1 1 1
```

In `copia` il ciclo si ferma **prima** del terminatore, che quindi va scritto dopo il ciclo: dimenticarlo è uno degli errori più comuni. In `confronta` il ciclo avanza finché i caratteri sono uguali; se le stringhe sono uguali si ferma sui due terminatori e la differenza è 0. Non serve controllare anche `b[i] != '\0'`: se `b` finisce prima, `b[i]` è 0 e diverso da `a[i]`, e il ciclo si ferma.

### Overflow: quando la destinazione è troppo piccola

`strcpy` e `strcat` scrivono finché trovano caratteri da copiare, senza sapere quanto è grande la destinazione. Se non c'è posto scrivono **oltre la fine**, in memoria che appartiene ad altri dati: è un *buffer overflow*, lo stesso problema dell'indice fuori dai limiti (sezione 14.5), e una delle cause più frequenti delle falle di sicurezza dei programmi.

Il compilatore aiuta solo in parte. Con una costante il `gcc` 8.1 se ne accorge:

```c
char d[5];
strcpy(d, "password");
```

```text
warning: '__builtin_memcpy' writing 9 bytes into a region of size 5 overflows the destination [-Wstringop-overflow=]
```

Ma se la stringa da copiare è stata letta da tastiera, la sua lunghezza si conosce solo durante l'esecuzione, e il `gcc` **non dà nessun avviso**. Come per gli indici, non si può contare sul compilatore: il controllo spetta a chi scrive il programma, **prima** di copiare.

```c
if (strlen(saluto) + strlen(user) < sizeof saluto)
    strcat(saluto, user);
else
    printf("Nome troppo lungo\n");
```

La condizione usa `<` e non `<=`, perché serve un posto anche per il terminatore. Il controllo più efficace, però, sta all'ingresso: se ogni stringa si legge con una capacità giusta (con `leggi_riga` o con `%15s`), la sua lunghezza è nota e le copie si possono dimensionare.

> 📘 **Approfondimento — le versioni «con il limite».** `string.h` offre anche `strncpy(dest, src, n)` e `strncat(dest, src, n)`, che copiano al massimo `n` caratteri. Attenzione a `strncpy`: se `src` è lunga almeno `n`, **non** scrive il terminatore, e `dest` non è una stringa. Più comoda è `snprintf(dest, sizeof dest, "%s%s", a, b)` di `stdio.h`, una `printf` che scrive in una stringa e non supera mai la capacità indicata, terminatore compreso. Nel corso il metodo resta quello visto sopra: controllare le lunghezze prima di copiare.

> 📘 **Approfondimento — cercare dentro una stringa.** `strchr(s, c)` cerca il carattere `c` in `s`, `strstr(s, t)` cerca la stringa `t` dentro `s`; entrambe restituiscono `NULL` se non trovano niente (il risultato, quando c'è, è l'indirizzo del punto trovato, un puntatore: Capitolo 18). Per la regola «la password non deve contenere lo username» basta quindi `if (strstr(pass, user) != NULL)`. MinGW offre anche funzioni **non standard** come `stricmp` (confronto senza distinguere maiuscole e minuscole) e `strupr` e `strlwr` (tutto maiuscolo o minuscolo): come quelle di `conio.h` (sezione 12.6), con altri compilatori possono mancare.

### Errori tipici

1. **Nessun posto per il terminatore:** `char pin[4]` per un PIN di 4 cifre, `char s[4] = "ciao"`.
2. **`=` e `==` sulle stringhe:** si usano `strcpy` e `strcmp`.
3. **Apici al posto delle virgolette**, o viceversa: `user[0] == "a"`, `strcpy(s, 'a')`. Il `gcc` avvisa (`comparison between pointer and integer`, `makes pointer from integer without a cast`).
4. **`%d` per la lunghezza:** si usa `%zu`.
5. **Copia a mano senza terminatore:** il ciclo si ferma prima di `'\0'`, che va scritto dopo.
6. **`sizeof` al posto di `strlen`:** `sizeof user` è la capacità (16), non la lunghezza; dentro una funzione è addirittura 8 (sezione 14.6).
7. **`strcmp(a, b)` usata come vero/falso:** `if (strcmp(a, b))` è vero quando le stringhe sono **diverse**. Meglio scrivere sempre il confronto: `strcmp(a, b) == 0`.

### Casi limite da provare sempre

* la **stringa vuota** `""` (l'utente preme solo Invio);
* una riga di **soli spazi**;
* una riga lunga **esattamente** la capacità meno uno, e una di un carattere in più;
* maiuscole e minuscole mescolate, quando il confronto le distingue;
* caratteri che non sono lettere: cifre, simboli, spazi. Le lettere accentate non sono nella tabella ASCII di base, e le funzioni di `ctype.h` funzionano in modo garantito solo sui caratteri ASCII: nei programmi del corso si chiede di non usarle.

### Esercizio 15.4 — I cartellini del convegno

Per un convegno si stampano i cartellini con la scritta `COGNOME, Nome`, al massimo 30 caratteri.

1. Il programma legge nome e cognome con `leggi_riga` (anche con spazi, come `De Luca`), compone la scritta in un terzo array con `strcpy` e `strcat` e la stampa. Il cognome va in maiuscolo: quale funzione del capitolo usi?
2. Che cosa succede con un nome e un cognome molto lunghi? Aggiungi il controllo della lunghezza prima di copiare e scegli che cosa stampare se la scritta non ci sta.
3. Leggi due cognomi e stampali in ordine alfabetico con `strcmp`. Prova con `rossi` e `Bianchi`: il risultato è quello che ti aspetti? Come lo correggi?

## 15.5 Stringhe e funzioni: la registrazione completa

### Che cosa riceve una funzione

Una stringa passa a una funzione come ogni array: la funzione riceve l'**indirizzo** del primo carattere e lavora sulla stringa del chiamante (sezione 14.6). C'è però una differenza importante rispetto agli array di numeri:

* una funzione che **legge** la stringa (`lunghezza`, `username_valido`, `punteggio`) **non** ha bisogno della dimensione, perché la fine è segnata dal terminatore;
* una funzione che **scrive** una stringa più lunga di quella che c'era (`leggi_riga`) ha bisogno della **capacità**, per non andare oltre la fine.

Una funzione non può restituire una stringa con `return`, come non può restituire un array: scrive il risultato in un array del chiamante, come `copia` e `strcpy`.

### Il programma

Il programma della registrazione si scompone dall'alto in basso (sezione 13.1): leggere una riga, portare in minuscolo, controllare lo username, controllare la password, gestire l'accesso. La funzione `controlla_password` non si limita a dire «sì» o «no»: restituisce un **codice** che dice quale regola è violata, e il `main` sceglie il messaggio.

```c
#include <stdio.h>
#include <string.h>
#include <ctype.h>

#define CAP_USER 16                /* username: al massimo 15 caratteri */
#define CAP_PASS 21                /* password: al massimo 20 caratteri */
#define TENTATIVI 3

void leggi_riga(char s[], int cap);
void in_minuscolo(char s[]);
int username_valido(char u[]);
int controlla_password(char p[], char u[]);
int accedi(char user[], char pass[]);

int main(void) {
    char user[CAP_USER], pass[CAP_PASS], conferma[CAP_PASS];
    int esito;

    do {
        printf("Username: ");
        leggi_riga(user, CAP_USER);
        in_minuscolo(user);
    } while (!username_valido(user));

    do {
        printf("Password: ");
        leggi_riga(pass, CAP_PASS);
        esito = controlla_password(pass, user);
        if (esito == 1)
            printf("Almeno 8 caratteri\n");
        else if (esito == 2)
            printf("Servono maiuscole, minuscole, cifre e simboli\n");
        else if (esito == 3)
            printf("Niente spazi\n");
        else if (esito == 4)
            printf("Non deve contenere lo username\n");
        else {
            printf("Conferma: ");
            leggi_riga(conferma, CAP_PASS);
            if (strcmp(pass, conferma) != 0) {
                printf("Le due password sono diverse\n");
                esito = 5;
            }
        }
    } while (esito != 0);
    printf("Utente %s registrato\n", user);

    if (accedi(user, pass))
        printf("Accesso riuscito\n");
    else
        printf("Account bloccato\n");
    return 0;
}

void leggi_riga(char s[], int cap) {
    int i = 0;
    int c;

    if (fgets(s, cap, stdin) == NULL) {
        s[0] = '\0';
        return;
    }
    while (s[i] != '\n' && s[i] != '\0')
        i++;
    if (s[i] == '\n')
        s[i] = '\0';
    else {
        c = getchar();
        while (c != '\n' && c != EOF)
            c = getchar();
    }
}

void in_minuscolo(char s[]) {
    int i;

    for (i = 0; s[i] != '\0'; i++)
        if (s[i] >= 'A' && s[i] <= 'Z')
            s[i] = s[i] - 'A' + 'a';
}

int username_valido(char u[]) {
    int i;

    if (!isalpha(u[0]))
        return 0;
    for (i = 0; u[i] != '\0'; i++)
        if (!isalnum(u[i]) && u[i] != '_')
            return 0;
    return i >= 3 && i <= 15;
}

/* 0 = valida, 1 = corta, 2 = manca un tipo di carattere, 3 = spazi, 4 = contiene lo username */
int controlla_password(char p[], char u[]) {
    int i;
    int maiuscola = 0, minuscola = 0, cifra = 0, simbolo = 0;
    char minus[CAP_PASS];

    if (strlen(p) < 8)
        return 1;
    for (i = 0; p[i] != '\0'; i++) {
        if (isspace(p[i]))
            return 3;
        if (isupper(p[i]))
            maiuscola = 1;
        else if (islower(p[i]))
            minuscola = 1;
        else if (isdigit(p[i]))
            cifra = 1;
        else if (ispunct(p[i]))
            simbolo = 1;
    }
    if (!(maiuscola && minuscola && cifra && simbolo))
        return 2;
    strcpy(minus, p);              /* c'e' posto: p e minus hanno la stessa capacita' */
    in_minuscolo(minus);
    if (strstr(minus, u) != NULL)
        return 4;
    return 0;
}

int accedi(char user[], char pass[]) {
    char u[CAP_USER], p[CAP_PASS];
    int t;

    for (t = 1; t <= TENTATIVI; t++) {
        printf("Accesso, username: ");
        leggi_riga(u, CAP_USER);
        in_minuscolo(u);
        printf("Accesso, password: ");
        leggi_riga(p, CAP_PASS);
        if (strcmp(u, user) == 0 && strcmp(p, pass) == 0)
            return 1;
        printf("Dati errati (%d/%d)\n", t, TENTATIVI);
    }
    return 0;
}
```

```text
INPUT
4ever
Anna_R
ciao
Ciao2026
Anna_R!2026
Gatto!2026
Gatto!2025
Gatto!2026
Gatto!2026
anna_r
gatto!2026
ANNA_R
Gatto!2026
OUTPUT
Username: Username: Password: Almeno 8 caratteri
Password: Servono maiuscole, minuscole, cifre e simboli
Password: Non deve contenere lo username
Password: Conferma: Le due password sono diverse
Password: Conferma: Utente anna_r registrato
Accesso, username: Accesso, password: Dati errati (1/3)
Accesso, username: Accesso, password: Accesso riuscito
```

L'input non compare nell'output perché lo digita l'utente: nella prima riga, per esempio, lo username `4ever` è stato rifiutato e il programma lo ha chiesto di nuovo. Seguiamo la prova:

* `Anna_R!2026` ha tutti i tipi di carattere, ma contiene lo username: il controllo lavora su una **copia** in minuscolo, così trova `anna_r` anche se è scritto con le maiuscole;
* al primo accesso la password `gatto!2026` è sbagliata, perché la password distingue le maiuscole; al secondo lo username `ANNA_R` è accettato, perché viene portato in minuscolo prima del confronto.

La copia `minus` è sicura senza controlli: `p` è stata letta con capacità `CAP_PASS`, quindi la sua lunghezza è al massimo 20, e `minus` ha la stessa capacità.

### Una password generata a caso

Molti siti propongono una password generata dal programma. Con `rand` (sezione 12.2) si sceglie ogni carattere da una stringa che contiene tutti quelli ammessi; l'indice casuale va da 0 alla lunghezza meno uno.

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

#define LUNG 12

int main(void) {
    char ammessi[] = "ABCDEFGHJKLMNPQRSTUVWXYZabcdefghijkmnpqrstuvwxyz23456789!?#$%&";
    char pass[LUNG + 1];
    int n = strlen(ammessi);
    int i;

    srand(time(NULL));
    for (i = 0; i < LUNG; i++)
        pass[i] = ammessi[rand() % n];
    pass[LUNG] = '\0';
    printf("Password proposta: %s\n", pass);
    return 0;
}
```

```text
Password proposta: uRj5XSAFLc&6
```

L'output cambia a ogni esecuzione: quella riportata è un esempio. Nella stringa `ammessi` mancano di proposito i caratteri che si confondono (`I`, `l`, `O`, `0`, `1`, `o`). L'array `pass` ha un posto in più per il terminatore, scritto dopo il ciclo. Una password generata così non contiene sempre tutti i tipi di carattere: controllarla con `controlla_password`, e generarne un'altra se serve, è uno degli esercizi dell'eserciziario.

### Esercizio 15.5 — Le targhe

Le targhe italiane hanno il formato `AA000AA`: due lettere, tre cifre, due lettere (per esempio `GH125KL`).

1. Elenca i casi da provare: una targa corretta, una con una lettera minuscola, una troppo corta, una con una cifra al posto di una lettera, una con uno spazio (`GH 125KL`).
2. Scrivi `int targa_valida(char t[])`, che controlla la lunghezza e il tipo di carattere in ogni posizione. Conviene un ciclo unico con un `if` sulla posizione, o tre cicli?
3. Gli utenti scrivono spesso la targa in minuscolo: scrivi una funzione che la porta in maiuscolo prima del controllo. La funzione deve ricevere anche la capacità dell'array? Perché?

## 15.6 Ricorsione con le stringhe

### La frase palindroma

Nell'esercizio 14.7 abbiamo verificato con una funzione ricorsiva se una sequenza di numeri è palindroma, confrontando il primo e l'ultimo elemento e poi la parte interna. Con le stringhe il problema diventa più interessante, perché in una **frase** palindroma si ignorano gli spazi e le maiuscole: «I topi non avevano nipoti» letta al contrario è uguale.

La funzione riceve la stringa e i due indici `i` e `j` delle estremità ancora da confrontare. Se uno dei due caratteri è uno spazio, lo salta; se sono lettere diverse, la frase non è palindroma; se sono uguali, si passa alla parte interna.

```c
#include <stdio.h>
#include <string.h>
#include <ctype.h>

int palindroma(char s[], int i, int j);

int main(void) {
    char a[] = "I topi non avevano nipoti";
    char b[] = "Anna";
    char c[] = "Anna va";

    printf("%d\n", palindroma(a, 0, strlen(a) - 1));
    printf("%d\n", palindroma(b, 0, strlen(b) - 1));
    printf("%d\n", palindroma(c, 0, strlen(c) - 1));
    return 0;
}

int palindroma(char s[], int i, int j) {
    if (i >= j)                              /* caso base: niente da confrontare */
        return 1;
    if (s[i] == ' ')
        return palindroma(s, i + 1, j);
    if (s[j] == ' ')
        return palindroma(s, i, j - 1);
    if (tolower(s[i]) != tolower(s[j]))
        return 0;
    return palindroma(s, i + 1, j - 1);
}
```

```text
1
1
0
```

Il caso base è `i >= j`: gli indici si sono incontrati (numero dispari di caratteri) o superati (numero pari). Ogni chiamata avvicina almeno uno dei due indici, quindi la ricorsione finisce sempre. Nella chiamata, `strlen(a) - 1` è l'indice dell'ultimo carattere; il parametro `int j` lo riceve senza avvisi.

### La stringa al contrario

Nella sezione 13.4 abbiamo stampato al contrario una riga letta con `getchar`, usando la pila come memoria. Con una stringa già in memoria basta un indice: la funzione si richiama sul carattere successivo e stampa il proprio **dopo** la chiamata, come `conta_su`.

```c
#include <stdio.h>

void stampa_rovescia(char s[], int i);

int main(void) {
    stampa_rovescia("arco", 0);
    putchar('\n');
    return 0;
}

void stampa_rovescia(char s[], int i) {
    if (s[i] == '\0')                        /* caso base: fine della stringa */
        return;
    stampa_rovescia(s, i + 1);
    putchar(s[i]);
}
```

```text
ocra
```

### Gli anagrammi

Gli **anagrammi** di una parola sono tutte le parole che si ottengono cambiando l'ordine delle sue lettere: con `abc` sono `abc`, `acb`, `bac`, `bca`, `cba`, `cab`. Con tre lettere distinte gli anagrammi sono 3 · 2 · 1 = 6, il fattoriale di 3 (sezione 13.4); con dieci lettere sono più di tre milioni.

L'idea ricorsiva è questa: per costruire tutti gli anagrammi, si sceglie a turno **quale lettera mettere al primo posto**, e per ognuna di queste scelte si costruiscono tutti gli anagrammi del resto della parola. La scelta si fa con uno scambio: si scambia la lettera di posto `k` con quella di posto `i`, si chiama la ricorsione dal posto `k + 1` e poi **si rimette tutto com'era**, con lo stesso scambio, prima di provare la scelta successiva.

```c
#include <stdio.h>

void anagrammi(char s[], int k);
void scambia(char s[], int i, int j);

int main(void) {
    char parola[] = "abc";

    anagrammi(parola, 0);
    return 0;
}

void anagrammi(char s[], int k) {
    int i;

    if (s[k] == '\0') {                      /* tutti i posti sono decisi */
        printf("%s\n", s);
        return;
    }
    for (i = k; s[i] != '\0'; i++) {
        scambia(s, k, i);                    /* scelgo la lettera del posto k */
        anagrammi(s, k + 1);                 /* sistemo il resto */
        scambia(s, k, i);                    /* torno indietro */
    }
}

void scambia(char s[], int i, int j) {
    char tmp = s[i];

    s[i] = s[j];
    s[j] = tmp;
}
```

```text
abc
acb
bac
bca
cba
cab
```

Rimettere le cose a posto dopo aver esplorato una scelta, per poterne provare un'altra, si chiama **backtracking** («tornare sui propri passi»): è la tecnica con cui si risolvono labirinti, sudoku e molti giochi. Qui non la approfondiamo; basta riconoscere lo schema «scegli, esplora, torna indietro». La funzione `scambia` riceve un array, quindi può modificarlo: è la versione per stringhe di `scambia` della sezione 13.7.

### Esercizio 15.6 — Le parole del cruciverba

Un'app aiuta a risolvere i cruciverba e lavora su parole di sole lettere minuscole.

1. Scrivi una funzione **ricorsiva** `int lung(char s[], int i)` che restituisce la lunghezza della stringa a partire dall'indice `i`. Qual è il caso base? Con quale chiamata si ottiene la lunghezza dell'intera parola?
2. Scrivi una funzione ricorsiva che conta le vocali di una parola. Che cosa restituisce per la stringa vuota?
3. Esegui `anagrammi` con `"ab"` e con `"aab"`. Quanti anagrammi stampa nel secondo caso? Sono tutti diversi? Perché?

## La libreria del capitolo

Come nel Capitolo 14, le funzioni del capitolo diventano una libreria del corso: **`my_string`**. Le prime quattro rifanno le funzioni di `string.h` (sezione 15.4); le altre sono quelle che abbiamo scritto negli esempi, con un nome inglese:

| Nel capitolo | Nella libreria |
|---|---|
| `lunghezza` | `my_strlen` |
| `copia` | `my_strcpy` |
| `strcat` (sezione 15.4) | `my_strcat` |
| `confronta` | `my_strcmp` |
| `leggi_riga` | `my_read_line` |
| `in_minuscolo` | `my_strlower` |
| `conta_parole` | `my_count_words` |

Il prefisso `my_` non è un vezzo. Una funzione propria chiamata `strlen` entra in conflitto con quella della libreria standard: se il programma include `string.h` il `gcc` dà l'errore `conflicting types for 'strlen'`, e anche senza `string.h` avvisa `conflicting types for built-in function 'strlen'`, perché il compilatore conosce già quella funzione. Il prefisso evita il conflitto e dice a colpo d'occhio da quale libreria viene una funzione.

```c
/* my_string.h - funzioni sulle stringhe scritte senza string.h e ctype.h (Capitolo 15).
   Il prefisso my_ evita il conflitto con le funzioni della libreria standard. */
#ifndef MY_STRING_H
#define MY_STRING_H

/* --- Le funzioni di string.h, rifatte --- */

/* Restituisce la lunghezza di s (i caratteri prima del terminatore). */
int my_strlen(char s[]);

/* Copia src in dest, terminatore compreso. dest deve avere posto per my_strlen(src) + 1 caratteri. */
void my_strcpy(char dest[], char src[]);

/* Accoda src alla fine di dest. dest deve avere posto per entrambe le stringhe e il terminatore. */
void my_strcat(char dest[], char src[]);

/* Confronta a e b in ordine lessicografico (codici ASCII): restituisce un valore
   negativo se a viene prima di b, 0 se sono uguali, positivo se viene dopo. */
int my_strcmp(char a[], char b[]);

/* --- Funzioni aggiunte nel corso del capitolo --- */

/* Legge una riga in s (al massimo cap - 1 caratteri), toglie l'a capo e,
   se la riga era troppo lunga, scarta il resto. A fine input s diventa "". */
void my_read_line(char s[], int cap);

/* Porta s in minuscolo (o in maiuscolo), sul posto; gli altri caratteri non cambiano. */
void my_strlower(char s[]);
void my_strupper(char s[]);

/* Restituisce il numero di parole di s (sequenze di caratteri diversi dallo spazio). */
int my_count_words(char s[]);

/* Restituisce quante volte c compare in s, senza distinguere maiuscole e minuscole. */
int my_count_char(char s[], char c);

#endif
```

Nei commenti c'è quello che la sezione 15.5 dice dei parametri: le funzioni che **leggono** una stringa non ricevono la dimensione, quella che la **scrive** da tastiera (`my_read_line`) riceve la capacità, e quelle che scrivono in `dest` (`my_strcpy`, `my_strcat`) dichiarano nel commento quanto posto deve esserci, perché il controllo spetta a chi chiama. Nell'eserciziario la libreria si costruisce in due tempi (Problemi P15.02 e P15.18); nel secondo si progettano anche due funzioni nuove, scegliendo da sé i prototipi.

## Il progetto personale con le stringhe

Il progetto di ognuno, che dal Capitolo 14 conserva i dati in array, può ora gestire **testo**. Qualche idea:

* un **accesso** all'avvio, con username e password e tre tentativi, riprendendo le funzioni della sezione 15.5;
* un **nome** per l'utente o per la sessione, letto con `leggi_riga` e usato nei messaggi (`Ciao, Anna!`);
* i **comandi** del menu scritti a parole invece che con un numero (`aggiungi`, `mostra`, `esci`), riconosciuti con `strcmp` dopo averli portati in minuscolo.

Ogni stringa letta va dichiarata con una capacità simbolica (`#define CAP_NOME 31`) e letta con `leggi_riga`, mai con `%s` senza larghezza. Memorizzare **più** nomi, per esempio uno per ogni elemento dello storico, richiede un array di stringhe: è una matrice di `char`, e la vedremo nel Capitolo 16.

## Domande di comprensione

1. Che cos'è il terminatore e perché serve? Perché `char s[] = "ciao"` occupa 5 byte, mentre `char t[] = {'c', 'i', 'a', 'o'}` ne occupa 4? Quale delle due è una stringa?
2. Che differenza c'è tra `'a'` e `"a"`? E tra `'\0'` e `'0'`?
3. Che differenza c'è tra `sizeof s` e `strlen(s)`? Quanto valgono per `char s[20] = "ciao"`? Perché, dentro una funzione che riceve `char s[]`, `sizeof s` vale 8?
4. Che differenza c'è tra leggere con `scanf("%15s", s)` e con `fgets(s, sizeof s, stdin)`? Perché dopo `fgets` si toglie l'a capo? Che cosa succede se la riga è troppo lunga?
5. Perché, dopo una `scanf("%d", &n)`, una `fgets` sembra non leggere niente? Come si rimedia?
6. Perché `if (pass == conferma)` è sbagliato anche se compila senza avvisi? Perché il risultato di `strcmp` si confronta con 0 e non con `-1` o `1`? Perché `"Zeta"` viene prima di `"alfa"`?
7. In che cosa `strcpy` e `strcat` somigliano a un indice fuori dai limiti? Quando il compilatore se ne accorge, e quando no? Come si evita il problema?
8. Nelle funzioni ricorsive su una stringa, qual è il caso base? Che cosa significa, negli anagrammi, «tornare indietro»?

## Riferimenti

* Stringhe in C: [cplusplus.com/doc/tutorial/ntcs](https://cplusplus.com/doc/tutorial/ntcs/)
* `string.h`: [cplusplus.com/reference/cstring](https://cplusplus.com/reference/cstring/)
* `fgets`: [cplusplus.com/reference/cstdio/fgets](https://cplusplus.com/reference/cstdio/fgets/)
* `ctype.h`: [cplusplus.com/reference/cctype](https://cplusplus.com/reference/cctype/)
