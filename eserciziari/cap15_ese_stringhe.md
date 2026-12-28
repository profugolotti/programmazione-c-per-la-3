# ESERCIZIARIO DI INFORMATICA — Stringhe

**Indirizzo:** ITIS Informatica e Telecomunicazioni · **Classe:** Terza (3ª) · **Capitolo:** 15 Stringhe

*Palestra di lavoro: prima di dichiarare una stringa, scrivi la lunghezza massima che deve contenere e aggiungi uno per il terminatore.*

## Regole di lavoro

* Compila con `gcc -Wall -Wextra -std=c11 -D__USE_MINGW_ANSI_STDIO nome.c -o nome.exe`: **zero avvisi**.
* La capacità di ogni stringa è una **costante simbolica** (`#define CAP 31`) e comprende il posto per `'\0'`.
* Una riga si legge con la funzione `leggi_riga` della dispensa (riportata qui sotto): copiala nel tuo programma. Mai `%s` senza larghezza, mai `gets`.
* Nessun messaggio di richiesta: leggi nell'ordine indicato e stampa **esattamente** il formato richiesto.
* Quando il problema dice **senza librerie**, non usare `string.h` né `ctype.h`: scrivi tu i cicli e i confronti tra caratteri. Negli altri problemi puoi usare tutto quello che hai studiato.
* Prova ogni programma anche con i **casi limite**: la riga vuota, una riga di soli spazi, una riga più lunga della capacità, maiuscole e minuscole mescolate. Non usare lettere accentate.
* Quando il risultato dipende da `rand()`, l'output della traccia è un **esempio di output**: il tuo sarà diverso.
* Nei problemi `[LIB]` scrivi il file `.c` di una **libreria del corso**: il file `.h` è dato e non si modifica (salvo quando la traccia ti chiede di progettare funzioni nuove), e un programma di prova già pronto ti dice quali funzioni sono corrette. Se non riesci a finire una libreria, puoi collegare il file `.o` fornito dal docente.

```c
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
```

---

# CAPITOLO 15 — Stringhe

## Sezione A — Problemi

### P15.01 · [CARTA]

**Dichiarazioni sotto esame.** Per ciascuna riga scrivi se compila **senza avvisi**, con un avviso o con un errore; quando compila, scrivi `sizeof` dell'array e, se è una stringa, la sua lunghezza. Poi verifica compilando, una riga alla volta, dentro un `main` (non contare l'avviso `unused variable`).

1. `char a[] = "wifi";`
2. `char b[10] = "lan";`
3. `char c[4] = "wifi";`
4. `char d[3] = "wifi";`
5. `char e[] = {'o', 'k', '\0'};`
6. `char f[] = {'o', 'k'};`
7. `char g[] = "uno\0due";`
8. `char h = "x";`
9. `char k[] = "";`

Quali righe danno un array che **non** è una stringa? Quale di queste compila senza alcun avviso?

### P15.02 · [LIB]

**La libreria `my_string`, prima parte.** Il file `my_string.h` è nella dispensa (sezione «La libreria del capitolo») e te lo fornisce il docente: **non va modificato**. In questo problema scrivi, in `my_string.c`, solo le funzioni della prima parte del `.h`: `my_strlen`, `my_strcpy`, `my_strcat` e `my_strcmp`, **senza `string.h`**, e `my_read_line`, che è la `leggi_riga` delle regole di lavoro con un nome nuovo. Le altre funzioni le aggiungerai nel Problema P15.18. Collauda la libreria con il programma di prova `test_my_string_1.c`, già pronto:

```c
/* test_my_string_1.c - prova le prime quattro funzioni di my_string.
   Ogni riga dice ok oppure ERRORE; alla fine il numero di errori. */
#include <stdio.h>
#include "my_string.h"

int prova(int condizione, char descrizione[]);

int main(void) {
    char s[32];
    int errori = 0;

    errori += prova(my_strlen("ciao") == 4, "my_strlen");
    errori += prova(my_strlen("") == 0, "my_strlen della stringa vuota");
    my_strcpy(s, "rete");
    errori += prova(s[0] == 'r' && s[3] == 'e' && s[4] == '\0', "my_strcpy, terminatore compreso");
    my_strcpy(s, "");
    errori += prova(s[0] == '\0', "my_strcpy della stringa vuota");
    my_strcpy(s, "wi");
    my_strcat(s, "-fi");
    errori += prova(my_strcmp(s, "wi-fi") == 0, "my_strcat");
    my_strcat(s, "");
    errori += prova(my_strlen(s) == 5, "my_strcat della stringa vuota");
    errori += prova(my_strcmp("anna", "anna") == 0, "my_strcmp di stringhe uguali");
    errori += prova(my_strcmp("anna", "andrea") > 0, "my_strcmp: anna viene dopo andrea");
    errori += prova(my_strcmp("Zeta", "alfa") < 0, "my_strcmp: le maiuscole vengono prima");
    errori += prova(my_strcmp("ciao", "ciaone") < 0, "my_strcmp: il prefisso viene prima");
    errori += prova(my_strcmp("ciaone", "ciao") > 0, "my_strcmp: la stringa piu' lunga viene dopo");
    printf("Errori: %d\n", errori);
    return 0;
}

/* stampa l'esito di una prova e restituisce 1 se e' fallita */
int prova(int condizione, char descrizione[]) {
    if (condizione) {
        printf("ok      %s\n", descrizione);
        return 0;
    }
    printf("ERRORE  %s\n", descrizione);
    return 1;
}
```

Quando tutte le righe dicono `ok`, scrivi un `main.c` che usa la libreria: legge due parole (al più 30 caratteri ciascuna) e stampa le lunghezze, quale viene prima in ordine lessicografico (o se sono uguali) e le due parole unite da uno spazio in un terzo array, con la sua lunghezza.

**Input:** due righe.

**Output:** tre righe.

```text
INPUT
Rossi
Rosa
OUTPUT
Lunghezze: 5 e 4
"Rosa" viene prima
Unite: [Rossi Rosa] (10 caratteri)
```

1. Prova anche `anna` e `anna`, `Zeta` e `alfa`. Quale capacità deve avere il terzo array per essere sicuri che le due parole ci stiano sempre?
2. Perché le funzioni si chiamano `my_strlen` e non semplicemente `strlen`? Prova a chiamarne una `strlen`: che cosa dice il compilatore se nel programma c'è anche `#include <string.h>`? E se non c'è?
3. Nel programma di prova c'è una riga per ogni caso **limite** di `my_strcmp`: quali sono, e perché servono tutti?
4. Sostituisci nel `main.c` le tue funzioni con quelle di `string.h`: l'output cambia?

### P15.03

**La targhetta.** Leggi un nome (al più 30 caratteri, anche con spazi) e stampalo dentro una cornice di asterischi: una riga di asterischi lunga quanto il nome più 4, il nome tra `* ` e ` *`, di nuovo la riga di asterischi; infine la lunghezza.

**Input:** una riga.

**Output:** quattro righe.

```text
INPUT
Anna Maria Rossi
OUTPUT
********************
* Anna Maria Rossi *
********************
Lunghezza: 16
```

Che cosa stampa il programma con la riga vuota? E con `Bartolomeo Massimiliano Dellacasa`, che ha 33 caratteri? Perché?

### P15.04

**Le vocali del titolo.** Leggi il titolo di un film (al più 100 caratteri) e conta vocali, consonanti, cifre e altri caratteri (spazi, punteggiatura), **senza librerie**. Le vocali sono `a e i o u`, maiuscole o minuscole. Scrivi una funzione `int vocale(char c)`.

**Input:** una riga.

**Output:** quattro righe.

```text
INPUT
Il Signore degli Anelli - 2001
OUTPUT
Vocali: 9
Consonanti: 11
Cifre: 4
Altri: 6
```

Come riconosci una lettera senza `isalpha`? Perché conviene portare il carattere in minuscolo **dentro** `vocale`, invece di controllare dieci casi?

### P15.05

**La lettera cercata.** Leggi una frase (al più 100 caratteri) e, sulla riga successiva, una lettera. Stampa quante volte la lettera compare nella frase **senza distinguere maiuscole e minuscole**, e in quali posizioni (contando da 1). Se la seconda riga non contiene esattamente una lettera, stampa `Lettera non valida`. Senza librerie.

**Input:** due righe.

**Output:** una riga.

```text
INPUT
Anna ama la Banana
A
OUTPUT
La lettera a compare 8 volte, nelle posizioni: 1 4 6 8 11 14 16 18
```

Con la lettera `z` l'output è `La lettera z compare 0 volte`, senza l'elenco. Con la seconda riga `ab` è `Lettera non valida`. Scrivi una funzione `char minuscola(char c)`: perché restituisce il carattere invece di modificarlo?

### P15.06

**Il titolo del video.** Chi carica un video scrive il titolo come capita: spazi ripetuti, spazi all'inizio e alla fine, maiuscole a caso. Scrivi la funzione `void titolo(char dest[], char src[])`, che scrive in `dest` il titolo ripulito: **un solo spazio** tra due parole, nessuno all'inizio e alla fine, l'**iniziale** di ogni parola maiuscola e le altre lettere minuscole. Senza librerie. Stampa il risultato tra parentesi quadre e la sua lunghezza.

**Input:** una riga (al più 80 caratteri).

**Output:** una riga.

```text
INPUT
   iL   miO  primo VIDEO  
OUTPUT
[Il Mio Primo Video] (18 caratteri)
```

Prova con `tutorial C 2027` (le cifre non cambiano) e con una riga di soli spazi: che cosa deve stampare? Perché `dest` può avere la stessa capacità di `src`?

### P15.07

**L'indirizzo email.** Un modulo di iscrizione controlla che un indirizzo email sia **plausibile** (non che esista): nessuno spazio; **una sola** `@`; almeno un carattere prima della `@`; dopo la `@`, un punto che non sia subito dopo la `@` né l'ultimo carattere. Scrivi `int controlla_email(char e[])`, che restituisce 0 se l'indirizzo è plausibile, altrimenti il numero della prima regola violata (1 spazi, 2 numero di `@`, 3 niente prima della `@`, 4 dominio), e il `main` stampa il messaggio.

**Input:** una riga (al più 60 caratteri).

**Output:** una riga.

```text
INPUT
mario.rossi@scuola.it
OUTPUT
mario.rossi@scuola.it: indirizzo plausibile
```

Gli altri messaggi sono `Contiene spazi`, `Ci vuole una sola @`, `Manca il nome prima della @`, `Dominio non valido`. Prepara una tabella di prove con almeno sette indirizzi, uno per ogni regola e qualche caso limite (`mario@.it`, `mario@scuola.`, `mario@scuola`), scrivi prima l'output atteso e poi confrontalo con quello del programma.

### P15.08

**L'estensione del file.** L'estensione di un nome di file è la parte dopo l'**ultimo** punto. Leggi un nome di file, estrai l'estensione in un secondo array, portala in minuscolo e stampa il tipo con `strcmp`: `txt`, `docx`, `pdf` → documento; `jpg`, `png`, `gif` → immagine; `mp3`, `wav` → audio; `c`, `h` → sorgente C; altrimenti sconosciuto. Se non c'è un punto, se il punto è il primo carattere (i file nascosti come `.gitignore`) o l'ultimo, stampa `Nessuna estensione`.

**Input:** una riga (al più 60 caratteri).

**Output:** due righe, oppure una.

```text
INPUT
Relazione.Finale.DOCX
OUTPUT
Estensione: docx
Tipo: documento
```

Prova anche `main.c`, `LEGGIMI`, `.gitignore`, `foto.` e `video.mkv`. Perché non si può scrivere `if (est == "pdf")`?

### P15.09

**Il formato del codice fiscale.** Un codice fiscale ha 16 caratteri secondo lo schema `LLLLLLCCLCCLCCCL` (L = lettera, C = cifra), per esempio `RSSMRA08T10G337Y`. Leggi un codice, portalo in maiuscolo e controllane il **formato** (non il carattere di controllo finale) con una stringa che contiene lo schema: per ogni posizione confronta il carattere del codice con la lettera dello schema. Stampa `formato corretto`, `Servono 16 caratteri` oppure la posizione (da 1) del primo carattere sbagliato.

**Input:** una riga.

**Output:** una riga.

```text
INPUT
rssmra08t10g337y
OUTPUT
RSSMRA08T10G337Y: formato corretto
```

Con `RSSMRA08TX0G337Y` l'output è `Carattere 10 non valido`, con `RSSMRA 8T10G337Y` è `Carattere 7 non valido`. Perché usare una stringa per lo schema è meglio di sedici `if`?

### P15.10

**Da stringa a numero.** Un programma legge tutto con `leggi_riga`, anche i numeri. Scrivi `int converti(char s[], int *valore)`, che controlla che `s` sia un intero (un segno `+` o `-` facoltativo, poi da 1 a 9 cifre) e, se lo è, scrive il valore in `*valore` e restituisce 1; altrimenti restituisce 0. Senza librerie: il valore si costruisce con lo schema «valore = valore · 10 + cifra», con `s[i] - '0'`. Stampa il valore e il suo doppio, oppure `Non e' un numero valido`.

**Input:** una riga.

**Output:** una riga.

```text
INPUT
-1234
OUTPUT
Valore: -1234, il doppio: -2468
```

Prova `+77`, `007`, `12a4`, `-`, la riga vuota e `1234567890`. Perché si accettano al più 9 cifre? La libreria offre `atoi` per la stessa conversione: che cosa restituisce con `12a4`? Che cosa fa di più la tua funzione?

### P15.11

**Le lettere più usate.** Leggi una frase (al più 200 caratteri) e conta quante volte compare ogni lettera, senza distinguere maiuscole e minuscole, con un **vettore delle frequenze** di 26 elementi: la lettera `c` corrisponde all'indice `c - 'a'`. Stampa, in ordine alfabetico, le lettere presenti con il loro conteggio, poi la più frequente (a parità, la prima in ordine alfabetico).

**Input:** una riga.

**Output:** una riga per ogni lettera presente e la riga finale, oppure `Nessuna lettera`.

```text
INPUT
Nel mezzo del cammin
OUTPUT
a: 1
c: 1
d: 1
e: 3
i: 1
l: 2
m: 3
n: 2
o: 1
z: 2
Piu' frequente: e (3 volte)
```

Perché, prima di calcolare l'indice, il carattere va portato in minuscolo e bisogna controllare che sia una lettera? Che cosa succederebbe con uno spazio?

### P15.12

**Sono anagrammi?** Due parole o frasi sono **anagrammi** se contengono le stesse lettere lo stesso numero di volte, senza contare spazi e maiuscole (`Teatro` e `attore`, `calendario` e `locandiera`). Leggi due righe e confronta i loro vettori delle frequenze, calcolati con una funzione `void frequenze(char s[], int conta[])`. Se non sono anagrammi, stampa la prima lettera, in ordine alfabetico, che compare un numero diverso di volte.

**Input:** due righe (al più 60 caratteri ciascuna).

**Output:** una riga.

```text
INPUT
Roma
rame
OUTPUT
Non sono anagrammi (la prima lettera diversa e' e)
```

Con `Teatro` e `attore` l'output è `Sono anagrammi`. Perché questo metodo è molto più veloce che generare tutti gli anagrammi della prima parola e cercare la seconda?

### P15.13

**La password che va bene.** Genera con `rand` password di 10 caratteri, scelti dalla stringa dei caratteri ammessi della dispensa, finché ne esce una che contiene **almeno** una maiuscola, una minuscola, una cifra e un simbolo. Stampa ogni tentativo numerato e, alla fine, quanti ne sono serviti. Scrivi le funzioni `void genera(char p[], int lung)` e `int completa(char p[])`.

**Input:** nessuno.

**Output:** una riga per tentativo e la riga finale. Esempio di output:

```text
 1: gM952ePz8a
 2: vPSceM?L&D
 3: 4VzB9q%x#!
Password scelta dopo 3 tentativi
```

Quanti caratteri deve avere l'array `p`? Esegui il programma una decina di volte e conta quale tipo di carattere manca più spesso nelle password scartate: perché proprio quello? (Conta quanti caratteri di ogni tipo ci sono nella stringa degli ammessi.)

### P15.14

**La frase palindroma, senza ricorsione.** Leggi una frase (al più 100 caratteri) e copia in un secondo array solo le lettere, portate in minuscolo; stampala, poi controlla con **due indici** che partono dagli estremi e si avvicinano se è palindroma.

**Input:** una riga.

**Output:** due righe.

```text
INPUT
Ai lati d'Italia!
OUTPUT
Lettere: ailatiditalia
Palindroma
```

Prova `Anna`, `E' una bella giornata` e `1, 2, 3...` (in quest'ultimo caso la seconda riga è `Nessuna lettera`). Confronta questa versione con la funzione ricorsiva della dispensa: quale delle due ti sembra più semplice, e perché?

### P15.15

**Rovesciare sul posto.** Scrivi due funzioni **ricorsive**: `void inverti(char s[], int i, int j)`, che rovescia la stringa **sul posto** scambiando `s[i]` e `s[j]` e poi lavorando sulla parte interna, e `int conta_maiuscole(char s[], int i)`, che conta le lettere maiuscole dalla posizione `i` alla fine. Il `main` legge una riga e stampa il numero di maiuscole e la riga rovesciata.

**Input:** una riga (al più 100 caratteri).

**Output:** due righe.

```text
INPUT
Viva la Scuola ITIS
OUTPUT
Maiuscole: 6
Al contrario: SITI aloucS al aviV
```

Qual è il caso base di ciascuna funzione? Con quale chiamata si rovescia l'intera stringa? Che cosa succede con la riga vuota, e perché il programma funziona lo stesso?

### P15.16

**Tutti gli anagrammi.** Leggi una parola di 1–7 lettere e stampa tutti i suoi anagrammi, **numerati**, con la funzione ricorsiva `anagrammi` della dispensa, poi il totale. La funzione riceve anche l'indirizzo di un contatore. Se la parola è più lunga, stampa `Da 1 a 7 lettere`.

**Input:** una riga.

**Output:** una riga per anagramma e il totale.

```text
INPUT
ora
OUTPUT
  1 ora
  2 oar
  3 roa
  4 rao
  5 aro
  6 aor
Totale: 6
```

1. Quanti anagrammi stampa con una parola di 5 lettere diverse? E di 7? Verifica.
2. Prova con `otto`: quanti anagrammi stampa, e quanti sono davvero **diversi**? Da che cosa dipende la differenza?
3. Perché il programma limita la parola a 7 lettere? Prova a stimare quante righe stamperebbe con 12 lettere.

### P15.17

**Lo scambio dei regali.** Alcuni amici, indicati con le iniziali (`ABCD`), fanno lo scambio dei regali: ognuno fa il regalo a un altro, e **nessuno a sé stesso**. Un'estrazione si scrive come un anagramma delle iniziali: in `BADC`, A fa il regalo a B, B ad A, C a D, D a C. Stampa tutte le estrazioni valide e quante sono. Parti dalla funzione `anagrammi` e modificala così: dopo lo scambio, chiama la ricorsione **solo se** la lettera appena messa al posto `k` è diversa da quella originale in quel posto; poi torna indietro come sempre.

**Input:** una riga di iniziali tutte diverse (da 2 a 8).

**Output:** una riga per estrazione e il totale.

```text
INPUT
ABCD
OUTPUT
BADC
BCDA
BDAC
CADB
CDAB
CDBA
DCBA
DCAB
DABC
Estrazioni valide: 9
```

1. Con `AB` e con `ABC`, quante estrazioni valide ci sono? Elencale a mano prima di eseguire il programma.
2. Il controllo prima della chiamata evita di esplorare le scelte già sbagliate: è il **backtracking** che «taglia». In alternativa si potrebbero generare tutti gli anagrammi e scartare alla fine quelli non validi: con 4 amici, quante estrazioni si dovrebbero generare?
3. Perché la funzione deve ricevere anche la stringa originale delle iniziali?

### P15.18 · [LIB]

**La libreria `my_string`, seconda parte.** Completa la libreria del Problema P15.02.

1. Aggiungi a `my_string.c` le funzioni della seconda parte del `.h` (`my_strlower`, `my_strupper`, `my_count_words`, `my_count_char`), **senza librerie**, e collauda tutta la libreria con il programma di prova completo `test_my_string.c`:

```c
/* test_my_string.c - prova le funzioni di my_string su casi noti.
   Ogni riga dice ok oppure ERRORE; alla fine il numero di errori.
   my_read_line legge dalla tastiera: si prova a mano, non qui. */
#include <stdio.h>
#include "my_string.h"

int prova(int condizione, char descrizione[]);

int main(void) {
    char s[32];
    char t[] = "Che BELLA giornata";
    int errori = 0;

    errori += prova(my_strlen("ciao") == 4, "my_strlen");
    errori += prova(my_strlen("") == 0, "my_strlen della stringa vuota");
    my_strcpy(s, "rete");
    errori += prova(s[0] == 'r' && s[3] == 'e' && s[4] == '\0', "my_strcpy, terminatore compreso");
    my_strcpy(s, "");
    errori += prova(s[0] == '\0', "my_strcpy della stringa vuota");
    my_strcpy(s, "wi");
    my_strcat(s, "-fi");
    errori += prova(my_strcmp(s, "wi-fi") == 0, "my_strcat");
    my_strcat(s, "");
    errori += prova(my_strlen(s) == 5, "my_strcat della stringa vuota");
    errori += prova(my_strcmp("anna", "anna") == 0, "my_strcmp di stringhe uguali");
    errori += prova(my_strcmp("anna", "andrea") > 0, "my_strcmp: anna viene dopo andrea");
    errori += prova(my_strcmp("Zeta", "alfa") < 0, "my_strcmp: le maiuscole vengono prima");
    errori += prova(my_strcmp("ciao", "ciaone") < 0, "my_strcmp: il prefisso viene prima");
    errori += prova(my_strcmp("ciaone", "ciao") > 0, "my_strcmp: la stringa piu' lunga viene dopo");
    my_strcpy(s, "Wi-Fi ZONE 6E");
    my_strlower(s);
    errori += prova(my_strcmp(s, "wi-fi zone 6e") == 0, "my_strlower, dalla A alla Z");
    my_strupper(s);
    errori += prova(my_strcmp(s, "WI-FI ZONE 6E") == 0, "my_strupper, dalla a alla z");
    errori += prova(my_count_words(t) == 3, "my_count_words");
    errori += prova(my_count_words("  due   parole  ") == 2, "my_count_words con spazi ripetuti");
    errori += prova(my_count_words("") == 0, "my_count_words della stringa vuota");
    errori += prova(my_count_char(t, 'a') == 3, "my_count_char");
    errori += prova(my_count_char(t, 'B') == 1, "my_count_char senza distinguere le maiuscole");
    errori += prova(my_count_char(t, 'z') == 0, "my_count_char di un carattere assente");
    printf("Errori: %d\n", errori);
    return 0;
}

/* stampa l'esito di una prova e restituisce 1 se e' fallita */
int prova(int condizione, char descrizione[]) {
    if (condizione) {
        printf("ok      %s\n", descrizione);
        return 0;
    }
    printf("ERRORE  %s\n", descrizione);
    return 1;
}
```

2. **Progetta** due funzioni nuove, che il `.h` non ha ancora: questa volta il `.h` lo modifichi tu, aggiungendo in fondo i prototipi con il loro commento.
   * `my_is_palindrome`: dice se una frase è palindroma, senza contare gli spazi e senza distinguere maiuscole e minuscole (`I topi non avevano nipoti`).
   * `my_title`: produce il titolo ripulito del Problema P15.06 (un solo spazio tra le parole, iniziali maiuscole).

   Per `my_title` un compagno propone quattro prototipi. Quale non compila? Quale modifica la stringa ricevuta, e quale invece lascia intatto l'originale? Che cosa aggiunge l'ultimo, e quando conviene?

   ```c
   char[] my_title(char s[]);
   void my_title(char s[]);
   void my_title(char dest[], char src[]);
   int my_title(char dest[], char src[], int cap);
   ```

   Scegli e motiva i tuoi prototipi, scrivi le definizioni e aggiungi al programma di prova almeno tre prove per ciascuna funzione, con la funzione `prova`.
3. Scrivi un `main.c` che legge una riga (al più 100 caratteri) e stampa: la lunghezza, la riga in minuscolo e in maiuscolo, il titolo, il numero di parole, quante volte compare la lettera `a` e se è palindroma.

```text
INPUT
I topi non avevano nipoti
OUTPUT
Lunghezza: 25
Minuscolo: i topi non avevano nipoti
Maiuscolo: I TOPI NON AVEVANO NIPOTI
Titolo: I Topi Non Avevano Nipoti
Parole: 5
Lettera a: 2
Palindroma: si'
```

4. `my_strlower` e `my_strupper` modificano la stringa: come fai a stampare entrambe le versioni senza rileggere la riga?
5. Hai modificato `my_string.h`: quali file ricompili? Se un compagno usa la tua libreria solo attraverso il `.h`, che cosa deve sapere delle tue due funzioni nuove, e dove lo trova?

## Sezione B — Quesiti di verifica

### Q15.01 · Completa

*Banca di parole:* terminatore, `'\0'`, `'0'`, uno, capacità, lunghezza, `sizeof`, `strlen`, virgolette, apici, 2, 1.

Una stringa è un array di `char` chiuso dal ____ (1), il carattere ____ (2), che ha codice 0 e non va confuso con la cifra ____ (3). La ____ (4) dell'array deve essere almeno la ____ (5) della stringa più ____ (6). La capacità si ottiene con ____ (7), la lunghezza con ____ (8). Una stringa costante si scrive tra ____ (9), un carattere tra ____ (10): `"a"` occupa ____ (11) byte, `'a'` ne occupa ____ (12).

### Q15.02 · Completa

*Banca di parole:* riga, parola, spazio, a capo, capacità, buffer, `getchar`, `scanf`, `NULL`, terminatore, `gets`.

`scanf("%15s", s)` legge una sola ____ (1), perché si ferma al primo ____ (2). `fgets(s, sizeof s, stdin)` legge un'intera ____ (3), al più la ____ (4) meno uno, e conserva l'____ (5), che va sostituito con il ____ (6). Se la riga è troppo lunga, il resto rimane nel ____ (7) e si scarta con un ciclo di ____ (8). Quando l'input è finito, `fgets` restituisce ____ (9). La funzione ____ (10) non conosce la capacità e non si usa mai.

### Q15.03 · Completa

La funzione copia `src` in `dest`, trasformando le lettere minuscole in maiuscole, senza librerie.

```c
void copia_maiuscolo(char dest[], char src[]) {
    int i;

    for (i = 0; src[i] ____ (1); i++)
        if (src[i] >= ____ (2) && src[i] <= 'z')
            dest[i] = src[i] - 'a' + ____ (3);
        else
            dest[i] = ____ (4);
    dest[____ (5)] = ____ (6);
}
```

Che cosa contiene `dest` dopo `copia_maiuscolo(dest, "Wi-Fi 6e")`? Che cosa succede se si dimentica l'ultima istruzione?

### Q15.04 · Cosa stampa

```c
char a[] = "pc\0rete";
char b[10] = "modem";

printf("%zu %zu\n", sizeof a, strlen(a));
printf("%zu %zu\n", sizeof b, strlen(b));
b[3] = '\0';
printf("%s %zu\n", b, strlen(b));
printf("%c%c\n", b[1], a[4]);
```

Perché `a[4]` esiste, anche se `printf("%s", a)` non lo stamperebbe mai?

### Q15.05 · Cosa stampa

```c
char s[20] = "rete";

strcat(s, "-");
strcat(s, "lan");
printf("%s %zu\n", s, strlen(s));
printf("%d %d %d\n", strcmp("lan", "LAN") > 0, strcmp("wifi", "wi") > 0, strcmp("", "a") < 0);
strcpy(s, "ok");
printf("%s %c\n", s, s[3]);
```

Dopo `strcpy(s, "ok")` i caratteri di `rete-lan` sono spariti dall'array?

### Q15.06 · Cosa stampa

```c
#include <stdio.h>

int g(char s[], char c) {
    int i, k = 0;

    for (i = 0; s[i] != '\0'; i++)
        if (s[i] == c) {
            s[i] = '*';
            k++;
        }
    return k;
}

int main(void) {
    char t[] = "banana";
    int n;

    n = g(t, 'a');
    printf("%s %d\n", t, n);
    n = g(t, 'n');
    printf("%s %d\n", t, n);
    return 0;
}
```

Perché il secondo `printf` mostra anche gli asterischi messi dalla prima chiamata? Che cosa succederebbe chiamando `g("banana", 'a')` con una costante?

### Q15.07 · Cosa stampa

```c
void r(char s[], int i) {
    if (s[i] != '\0') {
        if (i % 2 == 0)
            putchar(s[i]);
        r(s, i + 1);
        if (i % 2 == 1)
            putchar(s[i]);
    }
}
```

Che cosa stampa `r("computer", 0)`? Quali caratteri escono durante la discesa delle chiamate e quali durante la risalita? Quanti RDA di `r` ci sono al massimo nella pila?

### Q15.08 · Completa la tabella

Per ogni valore di `c` (codici ASCII in esadecimale) scrivi il carattere e segna con V le funzioni che restituiscono vero.

| `c` | carattere | `isdigit` | `isalpha` | `isalnum` | `isupper` | `isspace` | `ispunct` |
|---|---|---|---|---|---|---|---|
| `0x39` | | | | | | | |
| `0x5A` | | | | | | | |
| `0x20` | | | | | | | |
| `0x21` | | | | | | | |
| `0x7A` | | | | | | | |

Che relazione c'è tra le colonne `isalpha`, `isdigit` e `isalnum`?

### Q15.09 · Trova l'errore

Ogni frammento contiene un errore. Trovalo, spiega che cosa succede e correggilo. Quale dei tre fa avvisare il compilatore?

```c
char pin[4];                     /* un PIN di 4 cifre */
scanf("%4s", pin);
```

```c
if (pass == "segreta")
    printf("Benvenuto\n");
```

```c
for (i = 0; src[i] != '\0'; i++)
    dest[i] = src[i];
printf("%s\n", dest);
```

### Q15.10 · Trova l'errore

```c
void maiuscole_alterne(char s[]) {
    int i;

    for (i = 0; s[i] != '\0'; i += 2)
        s[i] = toupper(s[i]);
}
```

```c
void leggi(char s[]) {
    fgets(s, sizeof s, stdin);
}
```

```c
if (strcmp(user, "admin"))
    printf("Benvenuto, amministratore\n");
```

Il primo frammento funziona con `"rete"` ma non con `"lan"`: perché? Quale frammento fa avvisare il compilatore, e con quale avviso? Nel terzo, chi riceve il benvenuto?

### Q15.11 · Rispondi in una frase

Usa le parole: **terminatore**, **capacità**, **lunghezza**, **uno**. *Quanto deve essere grande un array per contenere una stringa?*

### Q15.12 · Rispondi in una frase

Usa le parole: **`strcmp`**, **segno**, **ASCII**, **maiuscole**. *Come si confrontano due stringhe in C?*

### Q15.13 · Rispondi in una frase

Usa le parole: **`strcpy`**, **destinazione**, **overflow**, **lunghezza**. *Perché copiare una stringa può essere pericoloso, e come si evita il rischio?*
