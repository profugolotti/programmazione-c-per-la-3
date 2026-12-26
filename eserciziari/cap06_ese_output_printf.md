# ESERCIZIARIO DI INFORMATICA — Output con `printf`

**Indirizzo:** ITIS Informatica e Telecomunicazioni · **Classe:** Terza (3ª) · **Capitolo:** 6 Output con `printf`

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

# CAPITOLO 6 — Output con `printf`

## Sezione A — Problemi

### P6.01

**Caratteri speciali.** Scrivi un programma che stampi **esattamente** queste tre righe (nella terza, tra le parole ci sono due tabulazioni):

```text
Il file si trova in "C:\temp\dati.txt" (100% sicuro)
Premi 'Invio' per continuare\uscire
Colonne:	A	B
```

Indica per ogni riga quali caratteri richiedono una sequenza di escape e quale richiede un trattamento diverso.

### P6.02

**Quattro basi in una riga.** Data la variabile `int n = 255;`, scrivi **una sola** istruzione `printf` che stampi il valore in decimale, in esadecimale minuscolo con prefisso `0x`, in esadecimale maiuscolo e in ottale, ciascuno in un campo di 6 caratteri allineato a destra.

```text
OUTPUT
[   255][  0xff][    FF][   377]
```

Verifica poi con `n = 4096`, `n = 100000` e `n = 7`. Per quale valore uno dei campi non basta più? Che cosa succede in quel caso?

### P6.03

**`puts` contro `printf`.** Per questo esercizio consulta la documentazione di `puts` (riferimenti alla fine del Capitolo 6).

```c
puts("Sconto del 20%");
printf("Sconto del 20%%\n");
```

1. Esegui le due istruzioni e confronta l'output. Quanti a capo vengono stampati? Che cosa succede al simbolo `%`? Perché?
2. Memorizza in una variabile `int` il valore restituito da `puts` e da `printf` e stampali. Che cosa garantisce la documentazione su ciascuno dei due valori? Si ottiene lo stesso numero?

### P6.04

**Un carattere alla volta.** Consulta la documentazione di `putchar` e di `putc`.

1. Usando **solo** `putchar`, stampa la parola `Ciao` seguita da un a capo. Stampa la `o` passando il suo codice numerico invece della costante carattere.
2. Prevedi, poi verifica, l'output di `printf("%d\n", putchar('A'));`, spiegandolo con il valore restituito indicato nella documentazione.
3. Riscrivi il punto 1 con `putc`. Che cosa indica il secondo parametro?

### P6.05

**Lo scontrino del negozio di cancelleria.** Con tre istruzioni `printf`, una per riga, stampa questo scontrino. Il nome del prodotto è allineato a sinistra in un campo di 10 caratteri, la quantità a destra in un campo di 4, il prezzo a destra in un campo di 9 con 2 decimali.

```text
OUTPUT
Penne        3     1.50
Quaderni    12    24.90
Zaino        1    39.00
```

Le tre `printf` devono avere **la stessa stringa di formato**. Aggiungi poi una riga di intestazione `Articolo   Qta   Prezzo`, con le parole allineate come le colonne dei dati.

### P6.06

**Classifica di un torneo.** Un torneo di videogiochi pubblica la classifica dei giocatori. Stampa questa tabella, con le colonne allineate come nell'esempio: posizione a destra in un campo di 3 seguita da un punto, nome a sinistra in un campo di 12, punti a destra in un campo di 7, percentuale di vittorie con una cifra decimale seguita dal simbolo `%`.

```text
OUTPUT
Pos  Giocatore      Punti  Vitt.%
  1. Shadow         15420   78.3%
  2. Blaze_99       12980   65.0%
  3. Kira            9875   59.4%
 10. Pixel            512    7.5%
```

I valori di partenza delle percentuali sono 78.31, 65.0, 59.375 e 7.5. Che cosa cambia nella tabella se il giocatore in prima posizione arriva a 1 250 000 punti?

### P6.07

**Un errore per riga.** Il frammento seguente contiene **un errore per riga**.

```c
int voto = 7;
double media = 7.5;
char iniziale = 'R';

printf("Media: %d\n", media);
printf("Voto: %f\n", voto);
printf("Iniziale: %c, voto: %d\n", iniziale);
printf("Sconto del 10\%\n");
printf('Ciao\n');
```

1. Individua e correggi ogni errore **senza compilare**.
2. Compila il frammento originale (inserito in un `main`) con il comando raccomandato e confronta i messaggi del compilatore con le tue risposte. Ogni riga sbagliata produce almeno un messaggio? Viene prodotto l'eseguibile?
3. Esegui il programma originale: che cosa stampano le righe sbagliate? Che cosa succede all'ultima riga?

### P6.08

**Prova tu.** Le istruzioni seguenti contengono errori o comportamenti curiosi. Inseriscile in un `main` con le dichiarazioni `int number = 7, width = 5;`.

```c
printf("I'm a Str\bing :)\n");
printf("Risultato: %10d \n");
printf("Percentage character: %%", 10);
printf("%d + %d = %d\n", number, number * 2);
printf("Foo: %c", 37);
printf("The value of number is %q\n", number);
printf("What is % \bd format specifier ?\n");
printf("%*d%*d\n", width, 10, width, 12);
```

1. Per ogni istruzione scrivi che cosa ti aspetti, poi compila ed esegui.
2. Leggi gli avvisi del compilatore e collega ciascuno a un'istruzione. Quali istruzioni non producono avvisi ma danno comunque un risultato inatteso?
3. Riscrivi le istruzioni sbagliate in modo che stampino un risultato sensato.

### P6.09

**Il titolo sottolineato.** Un report di produzione stampa ogni titolo sottolineato da una riga di trattini **lunga esattamente quanto il titolo**.

```text
OUTPUT
Report giornaliero - Reparto Assemblaggio
-----------------------------------------
Turno B
-------
```

Senza contare a mano i caratteri del titolo, usa:

* il **valore restituito** da `printf`, che dice quanti caratteri sono stati stampati;
* una stringa costante di trattini più lunga di qualunque titolo;
* la **precisione con l'asterisco** `%.*s`, che stampa solo i primi *n* caratteri di una stringa.

Verifica che cambiando il testo del titolo la sottolineatura si adatti da sola.

### P6.10 · [LAB]

**L'orario settimanale della classe.** Scrivi un programma C che visualizzi sul terminale l'orario settimanale della tua classe, dal lunedì al sabato, sotto forma di tabella ordinata e ben allineata.

L'esempio qui sotto è solo un punto di partenza, volutamente incompleto: manca il sabato e la grafica si può migliorare. Personalizza il risultato con l'orario della tua classe, una cornice più curata, un'intestazione e le informazioni che ritieni utili.

```text
+------------------------------------------------------------------------------+
| ORARIO SETTIMANALE - Classe 3A Informatica - A.S. 2026/27                    |
| Settimana dal 19/10/2026 al 23/10/2026                                       |
+-------------+------------+------------+------------+------------+------------+
| Ora         | Lun 19/10  | Mar 20/10  | Mer 21/10  | Gio 22/10  | Ven 23/10  |
+-------------+------------+------------+------------+------------+------------+
| 08:00-09:00 | Italiano   | Informat.  | Matematica | Inglese    | Sistemi    |
| 09:00-10:00 | Italiano   | Informat.  | Storia     | Inglese    | Sistemi    |
| 10:00-10:50 | Matematica | TPSIT      | Telecom.   | Sc. Motor. | Matematica |
|-------------+------------+------------+------------+------------+------------|
| 10:50-11:00 |                      I N T E R V A L L O                       |
|-------------+------------+------------+------------+------------+------------|
| 11:00-12:00 | Inglese    | Lab. Info  | Lab. Sist. | Informat.  | Italiano   |
| 12:00-13:00 | Sc. Motor. | Lab. Info  | Lab. Sist. | Lab. TPSIT | Storia     |
| 13:00-14:00 | Religione  | Lab. Info  | Telecom.   | Lab. TPSIT | Lab. Tele. |
+-------------+------------+------------+------------+------------+------------+
| Ore settimanali: 30    Ore di laboratorio:  8 (26.7%)                        |
+------------------------------------------------------------------------------+
```

**Requisiti**

* L'allineamento delle colonne deve essere ottenuto con gli specificatori di formato di `printf`, non inserendo spazi a mano nelle stringhe.
* I dati che cambiano da una settimana all'altra (date, totali, ecc.) devono essere memorizzati in variabili. I valori che ne derivano vanno calcolati dal programma.
* Il programma deve compilare senza errori né warning.

Sarà valutato positivamente l'uso consapevole e vario delle tecniche viste a lezione: specificatori, opzioni, sequenze di escape, codici ASCII.

**Da consegnare:** il file `Cognome_orario.c` e uno screenshot del terminale con il risultato.

## Sezione B — Quesiti di verifica

*Nei quesiti "Cosa stampa" le parentesi quadre servono a rendere visibile l'ampiezza dei campi: scrivi l'output carattere per carattere, spazi compresi.*

### Q6.01 · Completa

*Banca di parole:* flag, larghezza, precisione, conversione, lunghezza, escape, minimo, massimo.

Nello specificatore `%-10.3f` il segno `-` è un ____ (1) che allinea a sinistra; `10` è la ____ (2), cioè il numero ____ (3) di caratteri occupati; `.3` è la ____ (4), cioè il numero di cifre dopo il punto; `f` è il carattere di ____ (5).

### Q6.02 · Completa

*Banca di parole:* `\n`, `\t`, `\\`, `\"`, `\'`, `\0`, `%%`, `\r`.

Per andare a capo si usa ____ (1); per inserire una tabulazione ____ (2); per scrivere le virgolette dentro una stringa ____ (3); per scrivere una barra rovesciata ____ (4); per stampare il simbolo di percentuale con `printf` ____ (5), che però non è una sequenza di escape.

### Q6.03 · Completa

*Banca di parole:* `puts`, `putchar`, `printf`, `fprintf`, `stdout`, `stderr`, caratteri, a capo.

`printf` restituisce il numero di ____ (1) stampati. ____ (2) stampa una stringa e aggiunge da sola un ____ (3). ____ (4) stampa un solo carattere. Per scrivere un messaggio di errore sul canale ____ (5) si usa ____ (6).

### Q6.04 · Cosa stampa

```c
printf("[%7d][%-7d][%07d][%+d]\n", 2026, 2026, 2026, 2026);
```

### Q6.05 · Cosa stampa

```c
double v = 9.80665;
printf("[%.1f][%9.3f][%-9.2f][%.0f]\n", v, v, v, v);
```

### Q6.06 · Cosa stampa

```c
printf("[%8s][%-8s][%.4s][%2s]\n", "Parma", "Parma", "Parma", "Parma");
```

### Q6.07 · Cosa stampa

```c
printf("%c%c%c %d %o %#X\n", 80, 67, 49, 'Z', 16, 171);
```

Suggerimento: usa il compendio della codifica ASCII alla fine del Capitolo 8.

### Q6.08 · Cosa stampa

```c
int n = printf("Bin. %d\n", 12);
printf("%d\n", n);
printf("%5.1f%%\n", 12.345);
printf("ABCDE\rxy\n");
```

Scrivi le righe che compaiono sullo schermo del terminale.

### Q6.09 · Rispondi in una frase

Perché per incolonnare i dati conviene usare la larghezza dei campi invece della tabulazione?

**Parole da usare:** larghezza · tabulazione · colonna · sfalsata

### Q6.10 · Rispondi in una frase

Che cosa succede se in `printf` il tipo del valore non corrisponde allo specificatore?

**Parole da usare:** specificatore · tipo · indefinito · avviso

### Q6.11 · Rispondi in una frase

Che differenza c'è tra la precisione applicata a un numero reale e quella applicata a una stringa?

**Parole da usare:** precisione · decimali · arrotonda · caratteri

