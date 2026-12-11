# P-8 · Semi-modular Percussion Synth Simulator

*Simulatore di sintetizzatore percussivo semi-modulare*

*[English](README.md) · Italiano*

Simulatore da browser di un sintetizzatore percussivo semi-modulare con schema ispirato al Behringer Edge: due oscillatori, filtro ladder, tre inviluppi di decay, sequencer a 8 passi e patch bay. Funziona su computer, tablet e telefono, anche **offline** come app installata.

> L'interfaccia parte in inglese: il pulsante **IT** nell'intestazione la passa in italiano (la scelta viene ricordata).

> Progetto non ufficiale e senza alcun legame con Behringer / Music Tribe. "Behringer" ed "Edge" sono marchi dei rispettivi proprietari e sono citati solo per descrivere lo strumento a cui si ispira il layout. Grafica, codice e suoni sono originali.

## Cosa contiene

- **Due oscillatori** (impulso / triangolo) con FM da OSC 1 a OSC 2 e **hard sync**.
- **Rumore** bianco o rosa, con ingresso audio esterno.
- **Filtro ladder 4 poli**: passa-basso e passa-alto, risonanza fino all'auto-oscillazione (casse in stile 808).
- **Tre inviluppi di decay** (pitch, filtro, VCA) con quantità bipolari.
- **Sequencer a 8 passi** con righe PITCH e VELOCITY, tempo da 10 a 10.000 BPM: sopra circa 2.000 BPM diventa un oscillatore udibile.
- **SEQ PITCH MOD** su OSC 1 e 2, nessuno, o solo OSC 2.
- **Clock** interno, esterno (ADV/CLOCK) o MIDI con divisioni da 1/4 a 1/32T (SCALE).
- **Patch bay** completa con collegamenti interni: un cavo nel jack di ingresso sostituisce o si somma al segnale interno, come indicato nella guida.
- **MIDI** in/out tramite Web MIDI (canale, THRU, note; riceve e invia il clock MIDI con start/stop).
- **Tastiera a schermo** e tastiera del computer (A W S E D F …, Z/X per l'ottava, spazio = PLAY).
- **Pedaliera effetti** (pulsante FX, sotto la tastiera): i nove tipi di effetto presenti in Vital — overdrive, compressore, filtro (LP/BP/HP con LFO libero o sincronizzato), EQ, chorus, flanger, phaser, delay (libero o sincronizzato al tempo del sequencer) e riverbero. Si aggiungono dal menu «＋ Aggiungi effetto», si tolgono con ×, si riordinano trascinando il nome o con ◀ ▶; ogni pedale ha interruttore e LED; impostazioni e ordine vengono ricordati.
- **16 preset** di fabbrica (cassa, rullante, hi-hat, tom, cowbell FM, basso acid, drone e patch d'esempio) e **preset personali**, con esportazione e importazione della **sessione completa**.

## Avvio rapido

1. Apri la pagina e tocca **▶ Accendi** (i browser attivano l'audio solo dopo un tocco).
2. Dal menu **PRESET** scegli un suono e premi **PLAY/STOP**.
3. **TRIGGER** suona lo step corrente senza avanzare; **ADVANCE** passa allo step successivo senza suonare.
4. Per collegare un cavo tocca un'**uscita** e poi un **ingresso**. Toccando un ingresso già collegato il cavo si stacca.
5. Il pulsante **?** apre la guida completa.

- Per girare una manopola tieni premuto il tasto (o il dito) e trascina su/giù o destra/sinistra; lascia il tasto per staccarla. Al computer: **Shift** durante il trascinamento per la regolazione fine, funziona anche la rotellina, e il doppio clic riporta la manopola al valore iniziale.

## Controller MIDI e registrazione

- **MIDI LEARN** (computer, Chrome o Edge): apri **MIDI**, premi *Assegna manopole e switch (MIDI LEARN)*, clicca una manopola, uno switch, una manopola di un pedale, un interruttore a pedale o SYNC, poi muovi una manopola/un fader o premi un pulsante del controller. I badge viola mostrano il CC o la nota assegnati. *Togli assegnazione* libera il controllo scelto, *Cancella tutte* le toglie tutte, Esc o *Fine* per uscire. Le assegnazioni si salvano da sole nel browser; *Esporta/Importa assegnazioni* nella finestra MIDI le salva in un file .json, ed *Esporta sessione* le include insieme agli effetti.
- Manopole e fader impostano il valore direttamente; i pulsanti (momentanei o a levetta, CC o nota) commutano gli switch e accendono/spengono i pedali.
- Se il controller ha più modalità, scegli quella utente/custom, in cui le manopole inviano normali messaggi CC; le modalità dedicate a un programma DAW potrebbero non inviare nulla di utilizzabile.
- Il **MONITOR MIDI** nella finestra MIDI mostra le porte collegate e gli ultimi messaggi ricevuti: serve a verificare che il controller stia inviando.
- **● REC** (o il tasto **R**) registra l'uscita finale, effetti compresi, e la salva come file WAV. I file vanno nella cartella Download; in Chrome ed Edge su computer il pulsante **📁** accanto a REC permette di scegliere un'altra cartella, dove le registrazioni vengono poi salvate automaticamente (clicca di nuovo 📁 per cambiarla o tornare a Download).

## Preset e sessioni

Dal menu **PRESET**:

| Voce | Cosa fa |
|---|---|
| ＋ Salva il suono attuale… | Salva manopole, levette, cavi e la sequenza degli 8 passi con un nome (anche col pulsante SALVA) |
| ★ nome | Richiama un tuo preset |
| ✕ Elimina «nome» | Elimina il preset caricato |
| ⇩ Esporta sessione… | Salva un file di sessione con data e ora nel nome (es. `P8-session-2026-11-22-2135.json`). In Chrome ed Edge su computer si apre la finestra *Salva con nome* del sistema per scegliere cartella e nome; altrove puoi modificare il nome e il file va in Download. Una finestra fa scegliere cosa includere (di default tutto): preset utente, suono attuale con sequenza, tempo e scala, effetti, assegnazioni MIDI. All'importazione si ripristinano solo le parti presenti nel file |
| ⇧ Importa sessione o preset | Aggiunge i preset del file e, se confermi, ripristina la sessione |

Tutto viene salvato nel browser. Su iPhone e iPad l'app installata ha una memoria propria, separata da Safari: per passare da una all'altra usa Esporta e Importa.

## Installare l'app e usarla offline

Il simulatore è una PWA: dopo la prima apertura funziona anche senza connessione.

- **iPhone / iPad (Safari)**: apri la pagina, tocca Condividi → **Aggiungi alla schermata Home**.
- **Android (Chrome)**: menu ⋮ → **Installa app**.
- **Computer (Chrome o Edge)**: clicca l'icona di installazione a destra nella barra dell'indirizzo, oppure menu ⋮ → **Installa**. L'app si apre in una finestra propria.

Quando esce una nuova versione, viene scaricata da sola la volta successiva che apri l'app con la connessione attiva.

## Compatibilità

- Audio: Chrome, Edge, Firefox, Safari recenti (AudioWorklet, con ripiego automatico se non disponibile).
- MIDI: Chrome ed Edge su computer e Android. Safari e i browser su iPhone/iPad non supportano Web MIDI.

## Progetti collegati

- **[S-3340](https://github.com/mrtuttle/S3340)**: il synth semi-modulare che lo accompagna (schema in stile Crave).
- **[Banco](https://github.com/mrtuttle/banco-synth)**: S-3340 e P-8 sullo stesso banco, collegabili con i cavi, con case Eurorack, effetti, mixer, MIDI e registrazione. Le sessioni esportate da questa app si caricano nel Banco.

## Crediti

Sviluppato con l'assistenza dell'AI. Scelte progettuali, test e revisione finale a cura dell'autore.
