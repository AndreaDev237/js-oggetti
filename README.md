# js-oggetti

Esercizio da fare da soli sugli argomenti di martedì 1/12: gli **oggetti**. Scrivere un oggetto con le graffe, leggerlo con il punto e con le quadre (anche con una chiave dentro una variabile), cambiare, aggiungere e togliere proprietà, scorrerlo con il `for...in`. Poi le strutture fatte di oggetti e array: oggetti dentro oggetti, array di array, array di oggetti. Servono anche i cicli, i metodi degli array (`forEach`, `filter`, `find`) e, in due tracce, il DOM di sabato.

## Cosa devi fare

Otto tracce, ordinate dalla più facile alla più difficile, più due bonus. Ognuna è una piccola situazione vera: il libro preferito, il profilo di un sito, la lavatrice, il meteo, la pagella, il cinema, la spesa, la rubrica del telefono.

Ogni traccia ha la sua pagina HTML, già scritta e già collegata al CSS e al suo file JavaScript. **Scrivi solo nel file `.js`** della traccia: HTML e CSS non si toccano. Fai le tracce in ordine: non devi finirle tutte in una sera.

Quasi tutte le tracce lavorano **in console**: la pagina serve solo ad aprire il file JavaScript. La 04 e la 08 scrivono nella pagina.

## Prima di cominciare

- **Suggerimenti AI di Antigravity spenti**, come a lezione: l'autocompletamento ti scriverebbe la riga intera.
- Apri la pagina della traccia con **Live Server** oppure con **doppio clic** sul file `.html`. Se si apre un browser diverso da Chrome: tasto destro sul file, **Apri con** e scegli Google Chrome.
- **Strumenti per sviluppatori sempre aperti**: F12 (su Mac Cmd+Opt+J), scheda **Console**.
- Dopo ogni modifica salva il file e premi **F5** nella pagina (con Live Server si aggiorna da sola).
- In console, quando apri un oggetto con la freccetta, Chrome ti mostra com'è **adesso**, non com'era quando l'hai stampato. Per vedere un valore in un momento preciso, stampa proprio quel valore (`profiloUtente.citta`), non tutto l'oggetto.

## Cosa trovi qui

```
├── 01-libro.html … 08-rubrica.html            ← una pagina per traccia
├── bonus-1-zucchine.html, bonus-2-squadra.html
├── css/style.css                              ← già pronto
├── js/
│   ├── 01-libro.js                            ← qui scrivi il codice della traccia 1
│   ├── …
│   └── bonus-2-squadra.js
├── README.md                                  ← questo file
├── AGENTS.md                                  ← le istruzioni per il tutor AI
└── TUTOR.md                                   ← le note del docente sull'esercizio, per il tutor AI
```

## Come lavori su ogni traccia

Ogni file `.js` contiene già i dati della traccia (tranne la 01, dove l'oggetto lo scrivi tu) e lo scheletro dei commenti. I dati scritti in alto **non si cambiano a mano**: se la traccia chiede di cambiare un oggetto, lo cambi con le istruzioni nel tuo codice, sotto. Dentro il file:

1. **Guarda i dati**: com'è fatto l'oggetto (o l'array)? Quali chiavi ha? Dove sono gli array?
2. **Scrivi gli STEPS**: i passi in italiano, uno per riga, prima del codice.
3. **Scrivi il codice**, con nomi parlanti in italiano (`numeroCaratteristiche`, `votoPiuAlto`, `contattoTrovato`), non `x`, `n` o `obj`.
4. **Apri la pagina** e fai **tutte** le prove di "Come verifichi". Alcune prove ti chiedono di cambiare per un momento i dati: poi rimettili com'erano.
5. **Fai un commit** quando la traccia funziona. Una traccia, un commit.

Il **Suggerimento** è chiuso: aprilo solo se resti bloccato.

## Come consegnare

1. Fai il **fork** di questa repo: bottone **Fork** in alto a destra, lascia il nome `js-oggetti`. Il fork è la tua consegna: così il docente la vede.
2. Clona il **tuo** fork sul computer (`git clone` con l'indirizzo del tuo fork, non di questa repo) e apri la cartella in Antigravity.
3. Dopo ogni traccia: `git add`, `git commit` con un messaggio che dice quale traccia hai fatto, `git push` sul tuo fork.
4. Nessuna scadenza. Quando hai finito, incolla il link del tuo fork nel canale del corso.

---

## Le tracce

### 01 · Il libro preferito

*Il tuo primo oggetto: un libro, con tutte le sue informazioni in un posto solo.*

Pagina `01-libro.html`, codice in `js/01-libro.js`.

- **Obiettivo**: scrivi l'oggetto `libroPreferito` con quattro proprietà: `titolo` `'Il barone rampante'`, `autore` `'Italo Calvino'`, `anno` 1957, `pagine` 288. Poi stampa in console, in quest'ordine:
  1. `Il barone rampante di Italo Calvino, 1957, 288 pagine`, con un template literal e i valori letti dall'oggetto;
  2. `Uscito 69 anni fa`: il conto lo fa JavaScript, partendo da una costante `annoCorrente` che vale 2026;
  3. `Autore: Italo Calvino`, ma questa volta l'autore lo leggi con le **quadre**;
  4. il valore di `libroPreferito.editore`. **Prima** di eseguire, scrivi in un commento che cosa ti aspetti;
  5. l'oggetto intero.
- **Come verifichi**:
  - in console le prime tre righe sono identiche a quelle sopra;
  - la quarta riga è `undefined`, senza errori rossi: l'editore non c'è, e chiedere una chiave che non c'è non è un errore;
  - l'ultima riga è `{titolo: 'Il barone rampante', autore: 'Italo Calvino', anno: 1957, pagine: 288}`: `1957` e `288` **senza** virgolette, perché sono numeri;
  - cambia `anno` in 1959 e ricarica: cambiano la prima riga e `Uscito 67 anni fa`. Poi rimettilo com'era.

<details>
<summary>Suggerimento</summary>

Le graffe, e dentro coppie `chiave: valore` separate da virgole. I testi tra apici, i numeri no. Con le quadre il nome della chiave va **tra apici**: senza, JavaScript cercherebbe una variabile con quel nome. Dispensa [Gli oggetti](https://kb-aiwd.andreadev237.workers.dev/lezioni/js-object#sintassi), capitoli 2, 3 e 5.

</details>

### 02 · Il profilo che cambia

*Giulia si trasferisce, si iscrive con la email e toglie il telefono dal profilo.*

Pagina `02-profilo.html`, codice in `js/02-profilo.js`.

- **Obiettivo**: tre passi.
  1. Stampa `Giulia vive a Torino, telefono 333 1234567`, con i valori letti da `profiloUtente`.
  2. Con tre istruzioni: la città diventa `'Bologna'`, si aggiunge la proprietà `email` con `'giulia@esempio.it'`, si toglie la proprietà `telefono`.
  3. Stampa `Giulia vive a Bologna, email giulia@esempio.it`, poi il valore di `profiloUtente.telefono`, poi l'oggetto intero.
- **Come verifichi**:
  - in console le due frasi sono identiche a quelle sopra, e fra le due l'oggetto scritto in alto **non** l'hai toccato;
  - dopo la seconda frase leggi `undefined`: il telefono non c'è più;
  - l'oggetto finale è `{nome: 'Giulia', citta: 'Bologna', annoIscrizione: 2024, email: 'giulia@esempio.it'}`: niente `telefono`, e `email` in fondo;
  - nessun `TypeError: Assignment to constant variable`. Se lo vedi, hai riscritto l'oggetto intero con `profiloUtente = …`: con `const` non si può, ma le singole proprietà si possono cambiare.

<details>
<summary>Suggerimento</summary>

Cambiare e aggiungere si scrivono nello stesso modo: `oggetto.chiave = valore`. Se la chiave c'è, cambia; se non c'è, la crea. Per togliere una proprietà c'è un operatore apposta. Dispensa [Gli oggetti](https://kb-aiwd.andreadev237.workers.dev/lezioni/js-object#cambiare), capitolo 4.

</details>

### 03 · La scheda tecnica

*Sul sito del negozio ogni lavatrice ha la sua scheda: una riga per caratteristica.*

Pagina `03-scheda-tecnica.html`, codice in `js/03-scheda-tecnica.js`.

- **Obiettivo**: con **un solo ciclo** `for...in` stampa ogni proprietà di `lavatriceScelta` su una riga, come `marca: Lavapiù`. Dopo il ciclo stampa quante sono: `Caratteristiche: 5`. Il numero non lo scrivi tu: lo conta il ciclo.
- **Come verifichi**:
  - in console sei righe: `marca: Lavapiù`, `modello: L800`, `capacitaKg: 8`, `giriAlMinuto: 1200`, `classeEnergetica: A`, `Caratteristiche: 5`;
  - nessuna riga con `undefined`;
  - aggiungi nei dati, solo per prova, `rumorositaDb: 52,` e ricarica: compare `rumorositaDb: 52` e il conteggio dice 6, senza cambiare il tuo codice. Poi togli la riga.

<details>
<summary>Suggerimento</summary>

A ogni giro il `for...in` ti dà il **nome** della chiave, in una variabile che chiami tu (`nomeCaratteristica`). Per il valore: se scrivi `lavatriceScelta.nomeCaratteristica`, JavaScript cerca una chiave che si chiama proprio "nomeCaratteristica". Quando la chiave sta in una variabile servono le quadre, **senza** apici. Il conteggio è un contatore come quelli dei cicli. Dispensa [Gli oggetti](https://kb-aiwd.andreadev237.workers.dev/lezioni/js-object#for-in), capitoli 5 e 6.

</details>

### 04 · Il meteo a scelta

*Una pagina del meteo dove scegli tu che cosa vedere.*

Pagina `04-meteo.html`, codice in `js/04-meteo.js`.

- **Obiettivo**: al click su `Mostra` il paragrafo sotto il menu mostra il dato scelto, preso da `meteoMilano`: con `Temperatura` scelta leggi `temperatura: 12 °C`. Il `value` di ogni opzione è già il nome di una chiave dell'oggetto. L'ultima opzione, `Pressione`, nell'oggetto **non c'è**: in quel caso la pagina dice `pressione: dato non disponibile`.
- **Come verifichi**:
  - al caricamento il paragrafo è vuoto;
  - Temperatura → `temperatura: 12 °C`; Vento → `vento: 8 km/h`; Umidità → `umidita: 70%`; Cielo → `cielo: nuvoloso`;
  - Pressione → `pressione: dato non disponibile`. In nessun caso la pagina deve mostrare la parola `undefined`;
  - torna su Temperatura e premi di nuovo `Mostra`: il dato cambia ancora. Nessun errore in console;
  - nel tuo codice c'è **un solo** modo per leggere il dato, che funziona per tutte le opzioni: niente `if` per ogni chiave.

<details>
<summary>Suggerimento</summary>

Il `value` della select lo leggi **dentro** l'ascoltatore, quando l'utente ha scelto. È una chiave dentro una variabile: è il cornetto della lezione con il menu a tendina. Quando una chiave non c'è, l'oggetto ti risponde `undefined`: chiediglielo con un `if`. Dispensa [Gli oggetti](https://kb-aiwd.andreadev237.workers.dev/lezioni/js-object#quadre), capitolo 5, e per il click [Selezionare e modificare il DOM](https://kb-aiwd.andreadev237.workers.dev/lezioni/js-dom-selector#eventi).

</details>

### 05 · La pagella

*Dentro l'oggetto dello studente c'è un array: i voti.*

Pagina `05-pagella.html`, codice in `js/05-pagella.js`.

- **Obiettivo**: stampa in console, in quest'ordine:
  1. `Marco Bianchi (3B)`;
  2. `Voti: 5`, cioè quanti voti ci sono;
  3. `Media: 7.50`, con due decimali;
  4. `Voto più alto: 9`.

  La media e il voto più alto li trovi con **un ciclo** sull'array dei voti, non scrivendo i numeri a mano.
- **Come verifichi**:
  - in console le quattro righe sono identiche a quelle sopra;
  - subito sotto i dati aggiungi, solo per prova, `studentePagella.voti.push(10);` e ricarica: `Voti: 6`, `Media: 7.92`, `Voto più alto: 10`. Poi togli la riga;
  - la media non è `NaN` e non è `0`.

<details>
<summary>Suggerimento</summary>

`studentePagella.voti` è un array come gli altri: ha `length` e si scorre con il `for`. La media è la somma divisa per quanti sono; la somma parte da 0, fuori dal ciclo. Per il voto più alto, parti dal primo voto e a ogni giro chiediti se quello che guardi è più grande. Dispensa [Gli oggetti](https://kb-aiwd.andreadev237.workers.dev/lezioni/js-object#annidati), capitolo 7.

</details>

### 06 · I posti del cinema

*La sala 2 ha tre file da cinque posti: una prenotazione, poi si contano i posti liberi.*

Pagina `06-cinema.html`, codice in `js/06-cinema.js`.

- **Obiettivo**: tre passi.
  1. Prenota il **terzo posto della seconda fila**: con una sola istruzione diventa `'occupato'`. Stampa `Prenotato: fila 2, posto 3`.
  2. Con due cicli `for`, uno dentro l'altro, stampa per ogni fila quanti posti liberi ha: `Fila 1, posti liberi: 3`. Le file si contano da 1, come al cinema.
  3. Alla fine stampa `Totale posti liberi: 7 su 15`. Anche il 15 lo conta JavaScript.
- **Come verifichi**:
  - in console: `Prenotato: fila 2, posto 3`, `Fila 1, posti liberi: 3`, `Fila 2, posti liberi: 1`, `Fila 3, posti liberi: 3`, `Totale posti liberi: 7 su 15`;
  - se la fila 2 ha ancora 2 posti liberi, hai prenotato un posto già occupato: ricontrolla gli indici;
  - aggiungi in fondo, solo per prova, `console.log(salaCinema[1]);`: leggi `(5) ['occupato', 'occupato', 'occupato', 'libero', 'occupato']`. Poi togli la riga.

<details>
<summary>Suggerimento</summary>

`salaCinema[1]` è la seconda fila (un array), `salaCinema[1][2]` il terzo posto di quella fila. Il ciclo esterno scorre le file, quello interno i posti della fila: è la sala del bar della lezione. Il contatore di una fila deve ripartire da 0 a ogni fila: dove lo dichiari? Dispensa [Gli oggetti](https://kb-aiwd.andreadev237.workers.dev/lezioni/js-object#array-array), capitolo 8.

</details>

### 07 · Il carrello della spesa

*Lo scontrino della spesa: ogni prodotto ha prezzo e quantità.*

Pagina `07-carrello.html`, codice in `js/07-carrello.js`.

- **Obiettivo**: stampa in console, in quest'ordine:
  1. una riga per prodotto, con il costo di quella riga (prezzo per quantità) con due decimali: `Pasta x 3: 3.60 €`;
  2. `Totale: 55.60 €`;
  3. `Pezzi: 9`, cioè quanti pezzi ci sono in tutto;
  4. `Sopra i 10 €:` e sotto il nome di ogni prodotto che costa **più di 10 €** al pezzo, uno per riga.
- **Come verifichi**:
  - righe dei prodotti: `Pasta x 3: 3.60 €`, `Olio x 1: 8.90 €`, `Parmigiano x 1: 12.50 €`, `Caffè x 2: 8.60 €`, `Vino x 2: 22.00 €`;
  - poi `Totale: 55.60 €` e `Pezzi: 9`;
  - sopra i 10 €: `Parmigiano` e `Vino`. Il Vino costa 22 € in tutto ma 11 € al pezzo: conta il prezzo del pezzo;
  - aggiungi nei dati, solo per prova, `{ nome: 'Tonno', prezzo: 10, quantita: 4 },` e ricarica: compare `Tonno x 4: 40.00 €`, il totale è `95.60 €`, i pezzi 13, e il Tonno **non** è sopra i 10 €: costa 10 € esatti. Poi togli la riga.

<details>
<summary>Suggerimento</summary>

Ogni elemento del carrello è un oggetto: dentro il ciclo leggi `prodotto.prezzo` e `prodotto.quantita` con il punto, come le pizze di sabato. Il totale e i pezzi sono due accumulatori che partono da 0. Per l'ultimo punto c'è un metodo che tiene solo alcuni elementi. Dispensa [Gli oggetti](https://kb-aiwd.andreadev237.workers.dev/lezioni/js-object#array-oggetti), capitolo 9.

</details>

### 08 · La rubrica

*La rubrica del telefono: scrivi un nome e la pagina ti mostra il contatto.*

Pagina `08-rubrica.html`, codice in `js/08-rubrica.js`.

- **Obiettivo**: all'invio del form, senza ricaricare la pagina, cerca in `rubricaContatti` il contatto con il nome scritto (senza gli spazi intorno) e mostralo nel paragrafo sotto il form: `Anna · 333 1111111 · anna@esempio.it`, con il nome **in grassetto**. Poi tre casi:
  - se il contatto non ha la email, al suo posto scrivi `email non indicata`;
  - se il nome non c'è nella rubrica: `Nessun contatto con il nome Zoe`, con la classe `errore` (rosso);
  - se il campo è vuoto (anche solo spazi): `Scrivi un nome`, con la classe `errore`.

  Dopo un errore, una ricerca giusta toglie il rosso.
- **Come verifichi**:
  - `Anna` → `Anna · 333 1111111 · anna@esempio.it`, con `Anna` in grassetto; la pagina non si ricarica e l'indirizzo non cambia;
  - ` Carla ` (con gli spazi) → il contatto di Carla;
  - `Davide` → `Davide · 339 4444444 · email non indicata`. Nella pagina non c'è mai scritto `undefined`;
  - `Zoe` → `Nessun contatto con il nome Zoe` in rosso; in Elements il paragrafo ha la classe `errore`;
  - poi `Bruno` → il contatto di Bruno, non più rosso: in Elements la classe `errore` non c'è più, `risposta` sì;
  - campo vuoto → `Scrivi un nome` in rosso;
  - `anna` minuscolo → `Nessun contatto con il nome anna`: le maiuscole contano, ed è giusto così.

<details>
<summary>Suggerimento</summary>

È la newsletter di sabato con la ricerca del carrello: `submit` sul form, `preventDefault`, il valore letto dentro l'ascoltatore con `trim`. Per cercare c'è il metodo che restituisce **il primo** elemento che corrisponde, oppure `undefined`. Anche una proprietà che manca vale `undefined`: chiediglielo con un `if` prima di scrivere. Il paragrafo ha già una classe: per aggiungere e togliere `errore` senza perdere `risposta`, `classList`. Dispensa [Gli oggetti](https://kb-aiwd.andreadev237.workers.dev/lezioni/js-object#array-oggetti), capitolo 9, e [Liste e form nel DOM](https://kb-aiwd.andreadev237.workers.dev/lezioni/js-dom#submit).

</details>

---

## Bonus (facoltativi)

Solo se hai finito le tracce. Stesse regole: STEPS, prove, un commit per bonus.

### Bonus 1 · Le zucchine dell'orto

*La raccolta di oggi: dieci zucchine, ognuna con varietà, peso e lunghezza.*

Pagina `bonus-1-zucchine.html`, codice in `js/bonus-1-zucchine.js`.

- **Obiettivo**: stampa in console:
  1. `Zucchine raccolte: 10`;
  2. `Peso totale: 1930 g`;
  3. dividi le zucchine in **due array**: quelle lunghe almeno 15 cm e quelle più corte. Per ognuno stampa quante sono e quanto pesano: `Lunghe (da 15 cm in su): 6, 1270 g` e `Corte (sotto i 15 cm): 4, 660 g`.
- **Come verifichi**:
  - le quattro righe sono identiche a quelle sopra;
  - 1270 + 660 fa 1930: le due parti tornano con il totale;
  - la Genovese da 15 cm esatti è fra le lunghe. Se ne conti 5 lunghe, rileggi "almeno".

<details>
<summary>Suggerimento</summary>

Il peso totale è un accumulatore come il totale del carrello. Per i due gruppi bastano due `filter` con condizioni opposte, poi la stessa somma su ognuno dei due array. Dispensa [Gli oggetti](https://kb-aiwd.andreadev237.workers.dev/lezioni/js-object#array-oggetti), capitolo 9.

</details>

### Bonus 2 · La squadra di calcetto

*Un oggetto con dentro un altro oggetto e un array di oggetti: la squadra intera.*

Pagina `bonus-2-squadra.html`, codice in `js/bonus-2-squadra.js`.

- **Obiettivo**: stampa in console:
  1. `I Fulmini (Bari)`;
  2. `Allenatore: Sara Greco, 6 anni di esperienza`;
  3. una riga per giocatore, come `1 · Rossi, portiere`;
  4. `Attaccanti: 2`, contati da JavaScript;
  5. poi la squadra compra `{ nome: 'Marino', numero: 11, ruolo: 'attaccante' }`: aggiungilo ai giocatori con il tuo codice e stampa `Dopo l'acquisto: 6 giocatori, 3 attaccanti`.
- **Come verifichi**:
  - le righe dei giocatori sono cinque prima dell'acquisto: `1 · Rossi, portiere`, `4 · Esposito, difensore`, `7 · Ferri, attaccante`, `8 · Conti, centrocampista`, `10 · Galli, attaccante`;
  - l'ultima riga è `Dopo l'acquisto: 6 giocatori, 3 attaccanti`, con i numeri contati e non scritti a mano;
  - i dati in alto non li hai toccati: Marino entra con il tuo codice.

<details>
<summary>Suggerimento</summary>

Leggi il percorso un passo alla volta: `squadraCalcetto.allenatore` è un oggetto, quindi ha a sua volta le sue chiavi; `squadraCalcetto.giocatori` è un array. Aggiungere a un array dentro un oggetto è un `push` come gli altri. Dispensa [Gli oggetti](https://kb-aiwd.andreadev237.workers.dev/lezioni/js-object#annidati), capitoli 7 e 9.

</details>

---

## Per ripassare

- Dispensa [Gli oggetti](https://kb-aiwd.andreadev237.workers.dev/lezioni/js-object): sintassi, punto e quadre, `delete`, `for...in`, oggetti annidati, array di array, array di oggetti.
- Dispensa [Metodi degli array](https://kb-aiwd.andreadev237.workers.dev/lezioni/js-array-metodi): `forEach`, `filter`, `find`.
- Dispensa [Liste e form nel DOM](https://kb-aiwd.andreadev237.workers.dev/lezioni/js-dom): per le tracce 04 e 08.
- MDN: [Working with objects](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Working_with_objects), [for...in](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for...in), [delete](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/delete).
- Quando qualcosa non va: stampa il pezzo che stai leggendo, un passo alla volta (`squadraCalcetto`, poi `squadraCalcetto.allenatore`, poi `squadraCalcetto.allenatore.nome`). Il primo `undefined` ti dice dove hai sbagliato strada.

Se usi l'AI, il file `AGENTS.md` la fa lavorare da tutor: ti fa domande e ti indica dove guardare, senza darti la soluzione.
