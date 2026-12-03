# Incrocio

Generatore di cruciverba in un unico file HTML. Scrivi parole e definizioni, scegli lo stile e Incrocio crea la griglia, i numeri e un foglio pronto da stampare o da risolvere direttamente nel browser (PC e telefono).

Nessun server, nessuna registrazione, nessuna dipendenza da installare: tutto funziona nel browser.

## Funzioni

- **Generazione automatica** della griglia a partire da parole e definizioni (griglia massima 30×30; l'algoritmo prova 40 combinazioni e tiene la migliore).
- **Parole non inserite**: se una parola non riesce a incrociarsi, viene segnalata nell'anteprima.
- **Rimescola** per ottenere una nuova disposizione.
- **Stili**: Classico, Moderno, Blocchi, Colorato, Minimal.
- **Personalizzazione**: carta (bianca, crema, grigia, notte), carattere (sans, serif, mono, manoscritto), dimensione del testo delle definizioni, colore accento, dimensione delle caselle.
- **Opzioni del foglio**: numeri, lunghezza delle parole, lettere maiuscole, riga nome e data.
- **Filigrana** con testo o immagine (diagonale, centro, in basso) e trasparenza regolabile.
- **Stampa / PDF** con le caselle ben distinte e, a scelta, la pagina della soluzione.
- **Risoluzione interattiva** direttamente dall'anteprima.
- **Salvataggio di più progetti** nel browser, con elenco ordinabile per data o nome.
- **Esporta / importa** il progetto come file `.incrocio.json`.

## Come si usa

1. Inserisci le parole nel campo piccolo e la definizione in quello grande. `Invio` aggiunge una nuova riga.
   In alternativa usa **Importa da testo** con righe del tipo `sole: La stella al centro`.
2. Scegli titolo, stile e opzioni. Il pulsante **Esempio** carica un cruciverba di prova.
3. Premi **Genera cruciverba**.
4. Nell'anteprima puoi **Rimescola**, mostrare la **Soluzione**, **Salvare** o **Stampare / PDF**.

Le parole vengono normalizzate: accenti e simboli sono rimossi e le lettere diventano maiuscole. Servono almeno 2 lettere per parola (massimo 24) e almeno 2 parole. Le parole duplicate vengono ignorate.

## Risolvere il cruciverba dal PC o dal telefono

- Tocca una casella: la parola a cui appartiene viene evidenziata. Se tocchi la casella con il numero, si seleziona la parola che parte da lì.
- Scrivi le lettere una dopo l'altra: il cursore passa da solo alla casella successiva.
- Su una casella dove si incrociano due parole, un secondo tocco (o `Spazio` / `Invio`) passa tra orizzontale e verticale.
- `Backspace` su una casella vuota torna indietro e la cancella. Le frecce si spostano tra le caselle.
- Toccando una definizione si seleziona la sua parola.

Le evidenziazioni non compaiono nella stampa.

## Stampa e PDF

**Stampa / PDF** apre la stampa del browser: scegli "Salva come PDF" per ottenere il file. Se l'opzione **Soluzione nel PDF** è attiva, la soluzione viene aggiunta come ultima pagina. Per risultati migliori attiva "Grafica di sfondo" nelle opzioni di stampa se vuoi mantenere i colori di carta e stili.

## Salvataggio dei progetti

Il pulsante **Salva** (nell'anteprima) o **Salva progetto** (nella sezione Progetto) chiede un nome e salva:

- parole e definizioni, titolo e sottotitolo
- stile e opzioni
- filigrana
- la griglia generata
- le lettere inserite (dopo il primo salvataggio si aggiornano da sole mentre scrivi)

**Progetti salvati** mostra l'elenco con nome, data, ora e numero di parole, ordinabile per "Più recenti" o per "Nome". Da lì si può aprire, esportare o eliminare ogni progetto.

> **Attenzione:** i progetti sono salvati nella memoria locale di *questo browser, su questo dispositivo*. Se rimuovi l'account (profilo) del browser dal PC, cancelli la cronologia o i dati di navigazione, oppure usi la navigazione in incognito, **il lavoro salvato viene cancellato**. Per un backup usa **Esporta file**.

## Esporta e importa

- **Esporta file** scarica il progetto corrente come `nome.incrocio.json`. Nell'elenco, **Esporta** scarica un progetto salvato.
- **Importa file** legge un file `.incrocio.json`, lo aggiunge ai progetti salvati e lo apre.

Prima di caricare un file i dati vengono controllati: valori non validi vengono scartati o sostituiti con quelli predefiniti.

## Pubblicazione

È un singolo file `index.html`. Basta caricarlo su un qualsiasi hosting statico (GitHub Pages, Netlify, Vercel) oppure aprirlo direttamente dal computer.

I font (Instrument Sans, Lora, Space Mono, Caveat) sono caricati da Google Fonts; senza connessione il browser usa i font di sistema.

## Note tecniche

- HTML, CSS e JavaScript vanilla nello stesso file, senza librerie.
- Salvataggio con `localStorage`: una chiave per progetto, con prefisso `incrocio.p.`.
- Se la memoria del browser è piena, il salvataggio riprova senza l'immagine della filigrana e avvisa.
- Il vecchio salvataggio singolo (`incrocio.progetto.v1`) viene migrato automaticamente nell'elenco.
- Layout responsive e con supporto alle aree sicure dei telefoni.
- Rispetta `prefers-reduced-motion`.

## Limiti noti

- Griglia massima 30×30.
- Non è garantito che tutte le parole trovino un incrocio: quelle escluse sono elencate nell'anteprima.
- I salvataggi non si sincronizzano tra dispositivi o browser diversi: usa l'esportazione per spostarli.
