# Banco · S-3340 + P-8

*Due synth semi-modulari nel browser, da collegare con i cavi come su una scrivania vera: un synth in stile Crave e un synth percussivo in stile Edge, con case Eurorack, effetti, mixer, MIDI e registrazione. Gratuito, funziona anche offline.*

*[English](README.md) · Italiano*

> **Anteprima.** Il Banco è in sviluppo: questa versione contiene già i due strumenti completi (anche in due copie), i cavi tra loro, il case Eurorack con il CLOCK, il mixer con mandate e ritorni, la tastiera, le scene, annulla/ripeti e nove effetti (FILTER, DELAY, REVERB, OVERDRIVE, COMPRESSOR, EQ, CHORUS, FLANGER, PHASER), il MIDI e la registrazione.

Il **Banco** è un banco di lavoro modulare virtuale che gira nel browser, senza installare niente. È pensato per chi ha un Crave o un Edge e vuole provare un collegamento prima di toccare i cavi veri, per chi sta decidendo se comprarne uno e per chi vuole imparare la sintesi modulare facendo: una guida integrata con i pulsanti **Prova** monta ogni esempio sul banco.

Il Banco mette sullo stesso tavolo i due simulatori **S-3340** (schema ispirato al Behringer Crave) e **P-8** (schema ispirato al Behringer Edge) e li fa suonare insieme, a tempo, con i cavi che vanno da uno strumento all'altro come su una scrivania vera. I pannelli sono gli stessi delle app singole, con tutte le loro funzioni.

> Progetto non ufficiale e senza alcun legame con Behringer / Music Tribe. "Behringer", "Crave" ed "Edge" sono marchi dei rispettivi proprietari e sono citati solo per descrivere gli strumenti a cui si ispirano i layout. Grafica, codice e suoni sono originali.

## Cosa contiene

- **S-3340 e P-8 completi**: oscillatori, filtri, inviluppi, sequencer, arpeggiatore, Poly Chain, preset e pattern, come nelle app singole.
- **Moduli**: con **+ MODULO** aggiungi uno strumento (fino a due copie di ciascuno, ognuna con i suoi suoni e pattern) o un modulo per il case. Ogni modulo ha nella testata la maniglia ⠿ per spostarlo, **?** per l'aiuto e **×** per toglierlo (con conferma; i suoi cavi si staccano). Gli strumenti si possono comprimere con **▴** a una striscia con tutti i loro jack, ancora collegabili.
- **Case Eurorack (84 HP)**: i moduli piccoli stanno in un case, uno accanto all'altro, con lo spazio libero indicato; si riordinano trascinando ⠿.
- **CLOCK**: modulo da 8 HP con TEMPO e SWING che tiene a tempo gli strumenti senza bisogno di cavi, e sei uscite collegabili (RUN, RESET, 1/4, 1/8, 1/16, 24 PPQN). Si può togliere: gli strumenti passano al loro tempo interno e si sincronizzano solo con i cavi.
- **Cavi tra strumenti**: qualsiasi uscita in qualsiasi ingresso, anche da uno strumento all'altro. Passano anche i segnali audio: per esempio l'oscillatore dell'S-3340 può entrare nell'EXT AUDIO del P-8. I cavi hanno il colore del tipo di segnale: rosso-arancio audio, verde acqua CV, giallo gate/trigger, viola clock.
- **Effetti nel case**: **FILTER** (multimodo 12 dB con uscite LP, BP e HP insieme, risonanza fino all'auto-oscillazione, CV 1 V/ottava con CV AMT ±, DRIVE), **DELAY** (libero da 10 ms a 2 s o a tempo con le divisioni 1/16 … 1/2, segue il CLOCK o un cavo in CLOCK, FEEDBACK, TONE, MIX, MONO o PING-PONG, TIME CV) e **REVERB** (stereo, SIZE, DAMP, PRE-DELAY, MIX, FREEZE con pulsante o gate). Si collegano in linea, per esempio strumento → FILTER → mixer, o in mandata. Quando aggiungi un DELAY o un REVERB il banco chiede se collegarlo alla mandata A o B: se scegli una mandata mette lui i tre cavi, porta il MIX al 100 % e, se nessun canale la usava, alza al 30 % la mandata dei canali con uno strumento. Le copie le decide lo spazio libero nel case.
- **Altri effetti**: **OVERDRIVE** (6 HP: DRIVE fino a +40 dB con CV, CLIP morbido o duro, TONE, LEVEL), **COMPRESSOR** (stereo: THRESH, RATIO, ATTACK, RELEASE, MAKEUP, MIX parallelo, indicatore GR, ingresso **SIDECHAIN** per il pompaggio a tempo di cassa e uscita GR OUT in CV), **EQ** (tre bande ±15 dB, campana dei medi da 200 Hz a 8 kHz con FREQ CV a 1 V/ottava), **CHORUS**, **FLANGER** (con FEEDBACK positivo o negativo e MANUAL CV) e **PHASER** (4 o 8 stadi). Tutti stereo tranne l'OVERDRIVE; se IN R è vuoto prendono IN L. Il case è da 84 HP: tutti e nove gli effetti insieme non ci stanno, come in un case vero si sceglie.
- **Colonna laterale** (si comprime con «Comprimi ▸», su schermi stretti si apre come un cassetto con «◂ PANNELLO»):
  - **Cavo selezionato**: tocca un cavo a metà e vedi da dove a dove va, che segnale porta e a cosa serve, con il pulsante per staccarlo.
  - **Collegamenti rapidi**: ricette pronte da collegare con un tocco (e staccare con un altro). Tra gli strumenti: l'S-3340 suona il P-8, l'inviluppo del P-8 sul filtro dell'S-3340, il VCO dell'S-3340 nel P-8, il P-8 a ottavi, la stessa melodia sui due strumenti. Con gli effetti: riverbero in mandata A, delay in mandata B, pompaggio a tempo di cassa, filtro che segue la tastiera. Se serve un effetto che non c'è, lo aggiungono al case.
  - **Tipi di segnale**: la legenda dei colori dei cavi.
- **MIXER**: quattro canali con livello, pan, due mandate (SEND A e SEND B, dopo il livello), mute (M) e solo (S); uscite SEND A/B e ritorni stereo RETURN A/B (L e R, con il livello del ritorno), e un master con limiter. Gli strumenti arrivano già collegati ai primi canali liberi; un cavo nell'ingresso li sostituisce. M e S ci sono anche nella testata di ogni strumento.
- **TASTIERA**: un modulo come gli altri, a schermo e con i tasti del computer. Suona lo strumento che scegli e ha le uscite **CV** (1 V/ottava), **GATE** e **VEL** da collegare con i cavi. Con 📌 resta fissa in alto mentre scorri; senza, è una riga che sposti dove vuoi. Se la togli, i tasti del computer continuano a suonare.

## Avvio rapido

Al primo avvio un breve giro di sette passi mostra le zone del banco (si può saltare). Il pulsante **?** nella barra apre la guida a capitoli: ognuno ha un pulsante **Prova** che monta l'esempio sul banco, e con ↶ si torna com'era.


1. Apri la pagina e tocca **⏻ AUDIO** (o un punto qualsiasi del banco): i browser attivano l'audio solo dopo un tocco.
2. Premi **▶ PLAY** nella barra in alto: S-3340 e P-8 partono insieme, a tempo con il CLOCK.
3. Cambia il tempo con **TEMPO** (− / +, oppure trascina il numero in su o in giù).
4. Per collegare un cavo tocca un'**uscita** e poi un **ingresso**, anche su un altro strumento, oppure trascina da un jack all'altro (la pagina scorre da sola vicino ai bordi). Toccando un ingresso già collegato il cavo si stacca.

- Mentre scegli un'uscita, gli ingressi dello stesso tipo di segnale si illuminano.
- **CAVI: Visibili / Trasparenti / Nascosti** aiuta a raggiungere le manopole sotto i cavi; **STACCA TUTTI** toglie tutti i cavi.
- Per girare una manopola tieni premuto il tasto (o il dito) e trascina su/giù o destra/sinistra; lascia il tasto per staccarla. Al computer: **Shift** per la regolazione fine, la rotellina, doppio clic per il valore iniziale. Le manopole di case e mixer mostrano il valore accanto mentre le giri; sul touch, tenendo il dito fermo mezzo secondo prima di muoverlo la regolazione diventa fine; dopo averne toccata una, le frecce della tastiera del computer la regolano.
- L'indicatore accanto a STACCA TUTTI mostra il livello in uscita; i messaggi lunghi scorrono lentamente per poter essere letti per intero.

## Tempo e sincronia

Ogni strumento ha nella sua testata la scelta **CLOCK**:

| Scelta | Da dove prende il tempo |
|---|---|
| Banco | Dal CLOCK del banco, senza cavi: PLAY li avvia insieme |
| Interno | Dalla propria manopola TEMPO (l'unica scelta se il CLOCK non c'è) |

- **Il cavo vince da solo**: un cavo nell'ingresso di clock dello strumento (TEMPO sull'S-3340, ADV/CLK sul P-8) lo fa seguire quel cavo; staccandolo torna alla scelta di prima. Nella testata compare «cavo · automatico».
- Sul P-8 la levetta **CLOCK** del pannello cambia la stessa scelta (MIDI = Banco, INT/EXT = Interno). Sull'S-3340 lo fa la pagina 3 delle impostazioni, **CLOCK TYPE** (1 o 4 = Interno, 5 = Banco).
- La manopola **SCALE** del P-8 divide il clock del banco come sull'Edge con il clock MIDI; con un cavo in ADV/CLK ogni impulso è uno step, come sullo strumento vero.
- **Esempio**: S-3340 su Interno, uscita ASSIGN impostata su clock (impostazioni, pagina 2, valore 2), cavo **ASSIGN → ADV/CLK** del P-8: il P-8 segue il tempo e lo swing dell'S-3340. Con i valori 3 e 4 va a metà o a un quarto della velocità.
- PLAY e STOP della barra comandano tutti gli strumenti. Mentre il banco suona, il PLAY/STOP di uno strumento è indipendente: lo ferma subito e lo fa rientrare all'inizio della battuta successiva; finché aspetta, il suo PLAY lampeggia.

## Tastiera e tasti del computer

La tastiera sta in alto, sotto la barra, fissata con **📌**: toccandolo diventa una riga del banco da spostare con ⠿, per esempio subito sopra lo strumento che suoni. **SUONA** sceglie lo strumento (con due copie: #1 e #2), **Tutti** o **Solo jack**: in quest'ultimo caso le note escono solo dai jack CV, GATE e VEL. Esempio: CV → OSC CV e GATE → ENV GATE dell'S-3340, oppure CV → OSC1 CV e GATE → TRIGGER del P-8 (0 V = Do centrale, C4; con più tasti premuti vale l'ultimo). Le note entrano nel pannello come dalla sua tastiera, quindi funzionano anche la programmazione degli step, la registrazione e l'arpeggiatore. **▴** la porta a una sola riga quando serve spazio; **×** la toglie (i tasti del computer continuano a suonare lo strumento scelto) e si rimette con + MODULO.

| Tasti | Funzione |
|---|---|
| A W S E D F T G Y H U J K … | Note |
| Z / X | Ottava giù / su (nelle impostazioni dell'S-3340: pagina precedente / successiva) |
| Maiusc | SHIFT dell'S-3340, finché è premuto |
| Q | HOLD/REST dell'S-3340, finché è premuto |
| Maiusc o Q + A … K | Pad 1–8 dell'S-3340 (W E T Y U: i pad scuri). Esempio: Maiusc + Q + K = SHIFT + HOLD/REST + pad 8, apre e chiude le impostazioni |
| Spazio | PLAY / STOP di tutto il banco |

Nelle impostazioni e nella scelta di pattern e banco dell'S-3340 i tasti A … K premono i pad anche senza Maiusc, come sullo strumento. Il pulsante **IMPOSTAZIONI** accanto a SAVE nel pannello dell'S-3340 entra ed esce con un tocco.

## Scene, stati degli strumenti, annulla

- **SCENE** (nella barra) apre due schede.
  - **Banco intero**: salva una *scena*, cioè la fotografia di tutto il banco (moduli e ordine, cavi, CLOCK, mixer, tastiera e lo stato completo di ogni strumento: suono, 64 pattern, impostazioni). Le scene hanno un nome e si possono richiamare, sovrascrivere, rinominare, eliminare, esportare in un file e importare.
  - **Strumenti**: salva lo stato di **un solo** strumento (scegli cosa: suono, pattern, impostazioni) e caricalo su quello o su un'altra copia dello stesso tipo. Il pulsante **💾** nella testata di ogni strumento apre direttamente questa scheda.
- I file degli strumenti hanno lo stesso formato di *Esporta sessione* delle app S-3340 e P-8: un file esportato dall'app singola si importa sullo strumento del banco, e viceversa.
- **↶ ↷** (oppure Ctrl/Cmd+Z e Ctrl/Cmd+Maiusc+Z o Ctrl+Y) annullano e ripetono le ultime 50 modifiche: manopole e levette dei pannelli, pattern, cavi, moduli, mixer, clock, scene e stati richiamati. Note e PLAY/STOP non contano come modifiche. L'elenco si azzera ricaricando la pagina.
- Scene e stati salvati restano nel browser; per sicurezza, o per passarli a un altro computer, esportali in un file.
- I preset utente (menu PRESET) restano separati per ogni copia, come due strumenti distinti.

## MIDI

Premi **MIDI** nella barra (Chrome o Edge; il pulsante lampeggia quando arrivano messaggi).

- **Porte**: l'ingresso (uno o tutti) e l'uscita per il clock.
- **Canali**: ogni strumento ascolta il suo canale. Le copie nuove prendono da sole il primo canale libero (1, 2, 3…). Puoi mettere anche la **tastiera del banco** su un canale: suona come i tasti a schermo (uscite CV/GATE/VEL e strumenti scelti in SUONA).
- **Clock**: il CLOCK del banco può seguire il clock MIDI in ingresso (il tempo viene misurato, START e STOP li comanda il sequencer esterno) e può mandare clock, START e STOP all'uscita.
- **MIDI LEARN**: tocca una manopola di un pannello, del mixer, di un effetto, del CLOCK oppure PLAY, poi muovi un controllo del controller. Ogni CC comanda una sola cosa: se lo riassegni, lascia la vecchia. **Togli assegnazione** libera il controllo toccato, **Fine** o Esc chiude. Le etichette CC compaiono sui controlli assegnati mentre sei in LEARN.
- Canali e assegnazioni sono salvati nelle scene e seguono annulla/ripeti; con **Esporta…/Importa…** li porti su un altro banco. Le porte invece restano legate al computer.
- Dentro claude.ai il browser può bloccare il MIDI: usa la versione offline in Chrome o Edge.

## Registrare

**● REC** avvia e ferma la registrazione; **▾** apre le opzioni.

- File **WAV a 32 bit float**: i picchi sopra 0 dB non vengono tagliati, il livello lo sistemi dopo.
- A richiesta, insieme all'uscita, le **4 tracce del mixer** (una per canale, mono, dopo il fader e prima di pan e MASTER), allineate al campione: si importano nel programma di registrazione una sotto l'altra. Le tracce mute non vengono salvate.
- Sul computer (Chrome o Edge) puoi scegliere una **cartella**: con le tracce, i file vanno in una sottocartella con data e ora. Altrimenti finiscono in Download.
- Dentro claude.ai si registra solo l'uscita, in formato WebM.

## Salvataggi

Il banco ricorda da solo moduli e loro ordine, strumenti compressi, cavi, tempo, swing, mixer, scelte di clock e tastiera. Suoni, pattern e preset dei due pannelli sono salvati separatamente da quelli delle app singole: aprire il Banco non modifica le app S-3340 e P-8. Solo la lingua (IT/EN) è condivisa.

## Usarlo sul computer, online e offline

- **Sul computer, senza installare niente**: apri il file `index.html` con un doppio clic, preferibilmente in Chrome o Edge. Funziona anche senza connessione. Se un altro browser non fa partire i pannelli, usa la pagina online.
- **Come app installata**: dalla pagina online, iPhone/iPad (Safari) Condividi → **Aggiungi alla schermata Home**; Android (Chrome) menu ⋮ → **Installa app**; computer (Chrome o Edge) icona di installazione nella barra dell'indirizzo. Dopo la prima apertura funziona anche offline; una nuova versione viene scaricata da sola la volta successiva che apri l'app con la connessione attiva.

## Cosa manca in questa anteprima

- Disposizione dedicata a iPad e telefono: funziona, ma è ancora quella del computer.

## Compatibilità

- Audio: Chrome, Edge, Firefox, Safari recenti (AudioWorklet, con ripiego automatico se non disponibile).
- Consigliato uno schermo largo: i due pannelli completi sono impilati e si scorre in verticale.

## Progetti collegati

I due strumenti esistono anche come app singole, ognuna nel suo repository:

- **[S-3340](https://github.com/mrtuttle/S3340)**: synth semi-modulare (schema in stile Crave).
- **[P-8](https://github.com/mrtuttle/P8)**: synth percussivo semi-modulare (schema in stile Edge).

Suoni e sessioni esportati dalle app singole si caricano nel Banco, e viceversa.

## Crediti

Sviluppato con l'assistenza dell'AI. Scelte progettuali, test e revisione finale a cura dell'autore.
