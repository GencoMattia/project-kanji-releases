# Novità

Cosa cambia in ogni versione di Kakō, dalla più recente.

## [0.9.0] - 2026-11-30

### Aggiunto
- In Altro → Dati si possono esportare i progressi in un file e ripristinarli
  da lì: ripassi e schede a intervalli, risultati, serie, sigilli e record,
  liste, quaderno delle frasi, piano di studio e impostazioni. Il file si
  salva dove si vuole (anche su Drive), così i progressi sopravvivono a una
  reinstallazione o a un cambio di telefono. Prima di ripristinare l'app
  mostra di quando è la copia e cosa contiene, e chiede conferma.
- Studio dei kana: in Studia c'è la scheda «Kana», con hiragana e katakana
  divisi in suoni base (46), con dakuten e handakuten (25) e suoni contratti
  (33). Ogni tabella si scrive a memoria partendo dal rōmaji, con lo stesso
  controllo dei tratti dei kanji, e si legge (a scelta o scrivendo il
  rōmaji). Toccando un kana si vedono l'ordine dei tratti e il kana
  corrispondente dell'altro alfabeto. I risultati entrano nel ripasso.
- Nel piano di studio, «Prima i kana»: il ripasso presenta hiragana e
  katakana prima di kanji e parole, con un ritmo a parte («Kana al giorno»,
  10 di partenza, il doppio del ritmo regolare), poi prosegue da solo con il
  resto.
- Il primo avvio è una breve guida, che si può saltare: benvenuto e lingua,
  da quale livello JLPT cominciare (con kanji, vocaboli o entrambi), quanto
  studiare al giorno con il promemoria, e un giro dell'app. Le scelte vanno
  nel piano di studio, che si cambia sempre da Oggi. Chi usava già l'app non
  la vede. Dopo «Azzera i dati» la guida riparte (senza richiedere la lingua).

### Modificato
- I progressi ora sono salvati in un database SQLite sul telefono invece che
  in file JSON. Ogni risposta scrive una riga sola invece di riscrivere tutto,
  e all'avvio l'app legge solo i riepiloghi dello storico, non ogni risposta
  data: resta veloce anche dopo anni di ripassi. Al primo avvio dopo
  l'aggiornamento i dati esistenti vengono spostati nel database una volta
  sola; le copie già esportate si possono ancora ripristinare.

## [0.8.2] - 2026-11-29

### Aggiunto
- In Altro → Dati c'è «Azzera i dati»: cancella ripassi, risultati, serie,
  sigilli, liste, quaderno delle frasi e piano di studio (con i promemoria già
  programmati) per ripartire da zero. Chiede una conferma esplicita e non si
  può annullare. Lingua, tema e le altre impostazioni restano.

### Corretto
- Il ripasso di oggi non si blocca più dopo aver scelto solo on'yomi o solo
  kun'yomi negli esercizi: le domande di lettura dei kanji che non hanno
  quel tipo di lettura aspettano finché la scelta lo permette di nuovo.
- «Riprova» dopo aver scritto un kanji o una parola è solo esercizio: non dà
  un secondo voto al ripasso e non conta di nuovo nei risultati della
  sessione e nei sigilli.
- Scrivere «nn» per ん nelle risposte e nella ricerca non dà più due ん
  («honn» è ほん, «sennsei» è せんせい).
- I promemoria non si sovrappongono più quando si cambiano in fretta le
  impostazioni del piano: resta sempre l'ultima scelta.
- Nei giorni del passaggio all'ora legale o solare, il grafico degli ultimi
  30 giorni, la data del prossimo ripasso e il sigillo del ritorno contano
  i giorni giusti.
- Se il telefono si spegne mentre l'app salva una risposta o una pagina del
  quaderno, la risposta successiva non va più persa.

## [0.8.1] - 2026-11-26

### Aggiunto
- Un tema nuovo, Dab: nuvole morbide, cielo azzurro e rosa.

### Cambiato
- Altro e Piano di studio sono più ordinati: ogni gruppo di impostazioni ha la
  sua carta con un titolo, i testi hanno una gerarchia più chiara e le
  opzioni che dipendono da un'altra stanno in un riquadro sotto di essa.
  Lettura raccoglie lo stile delle letture e i suoi esercizi; la difficoltà
  sta in Scrittura.
- La previsione del piano è divisa in righe (oggi e un gruppo per set) con il
  numero in evidenza.
- I giorni di studio mostrano il nome del giorno; quelli di riposo sono
  tratteggiati, con 休.
- I chip scelti hanno un cerchio a pennello al posto della spunta.

### Corretto
- Nel Piano di studio e nei filtri, le scelte attive (esercizi, giorni,
  liste) avevano il testo nero su fondo nero: ora si leggono in tutti i temi.
- Con la carta washi accesa l'app andava a scatti: lo sfondo veniva
  ridisegnato a ogni movimento della schermata. Ora è un'immagine calcolata
  una volta e tenuta in un livello a parte, che non si ridisegna.

## [0.8.0] - 2026-11-26

### Aggiunto
- In prova: scrittura nelle frasi. Si accende in Altro → Funzioni in prova e
  poi si apre da Studia. Non cambia niente del ripasso a intervalli: le frasi
  non creano schede e non spostano scadenze.
- Parole nelle frasi: scrivi a mano i kanji di una parola che stai studiando
  dentro una delle sue frasi d'esempio, con il significato, la lettura e la
  traduzione come aiuto. Si apre anche dalla scheda della parola.
- Frase intera: quando hai studiato tutti i kanji di una frase (la loro
  scrittura è almeno "In apprendimento"), la frase si sblocca e la scrivi
  carattere per carattere. Ogni carattere finito vola al suo posto nella
  frase; alla fine la frase compare con il furigana e la voce la legge, se una
  persona ne ha controllato le letture. Di base scrivi solo i kanji: con
  "Scrivi anche i kana" scrivi ogni carattere.
- Il numero di frasi sbloccate, un avviso a fine ripasso quando ne sblocchi di
  nuove, un quaderno con le frasi scritte con i tuoi tratti e quattro sigilli
  per le frasi.
- 844 frasi d'esempio in più, con soli kanji N5 e N4, per avere frasi da
  scrivere già all'inizio.

### Corretto
- La carta washi sullo sfondo non compariva su alcuni telefoni: ora la grana
  è disegnata in modo più semplice e compatibile, e dovrebbe vedersi ovunque.

## [0.7.1] - 2026-11-26

### Corretto
- La carta washi sullo sfondo ora si vede: la grana e le fibre erano quasi
  trasparenti (2-6% di opacità) e sparivano sullo schermo. Ora sono
  leggibili ma discrete, in tutte le palette, chiare e scure; le carte, la
  barra in basso e il pad restano lisci.

## [0.7.0] - 2026-11-26

### Aggiunto
- Nella scheda dei kanji c'è la sezione "Composizione": le parti di cui è
  fatto, disegnate dentro il kanji, con il loro significato. Le forme dei
  radicali (氵, 亻, 艹…) mostrano il kanji da cui vengono e il suo significato.
  Tocca una parte per aprire la sua scheda.
- Indizio per la lettura: quando una parte si legge come il kanji intero
  (校 contiene 交, entrambi コウ), la scheda lo dice.
- Origine di circa 1.600 kanji: pittogramma, segno astratto, unione di
  significati o parte del significato più parte del suono, con le parti in
  gioco. Compare solo dove Wiktionary in inglese e in giapponese concordano;
  per le forme semplificate (国 da 國) racconta la storia della forma
  tradizionale.
- L'app parla anche inglese, in tutta l'interfaccia: schermate, notifiche,
  sigilli e piano di studio. La prima volta che la apri ti chiede la lingua
  (è già scelta quella del telefono; se non è l'italiano, è l'inglese) e
  puoi cambiarla in Altro. I progressi non cambiano. Le note delle versioni
  restano in italiano.
- Frasi d'esempio: nella scheda di una parola compaiono fino a tre frasi che
  mostrano come si usa, con la traduzione inglese. Vengono da Tatoeba e sono
  solo quelle segnate come buoni esempi controllati. Quando una persona ha
  controllato le letture, la frase ha il furigana e si può ascoltare.
- In Studia → Vocaboli ci sono le frasi per livello, da N5 a N1: leggi la
  frase, prova a capirla e poi guarda la traduzione. Il livello è una stima
  dalle liste JLPT dei vocaboli e non tiene conto della grammatica; le frasi
  senza un livello sicuro restano solo nella scheda delle parole.

## [0.6.1] - 2026-11-25

### Corretto
- Le barre di avanzamento dei gruppi si leggono a colpo d'occhio: i kanji
  iniziati hanno un tono pieno e ben visibile su ogni tema, gli imparati sono
  in inchiostro pieno. Prima i kanji appena visti erano quasi invisibili.

## [0.6.0] - 2026-11-25

### Aggiunto
- Nuovo aspetto "a inchiostro" su tutti i temi: riquadri con il contorno a
  pennello e l'ombra netta, titoli in kanji scritti a pennello, kanji in stile
  da quaderno giapponese e la grana della carta washi sullo sfondo (si spegne
  in Altro).
- Barra in basso con quattro schede: Oggi (solo cosa fare adesso), Studia
  (tutti i gruppi, una categoria alla volta), Progressi (numeri, sigilli e
  inchiostri) e Altro (impostazioni).
- Giorni di fila in primo piano, dentro un ensō, con la settimana giorno per
  giorno. I giorni di riposo del tuo piano non interrompono la serie.
- Sigilli: i traguardi diventano timbri hanko, con alcuni nuovi e giocosi
  (Primo tratto, Mano ferma, Gufo, Allodola, Di nuovo qui). Quando ne ottieni
  uno, compare a tutta pagina a fine esercizio.
- Inchiostri del pennello: 30, 100 e 365 giorni di fila sbloccano i tratti in
  rosso shu, blu ai e oro. Si scelgono in Progressi.
- Nuova icona dell'app: un ensō con il sigillo 書. Sui telefoni che lo
  supportano si adatta anche alle icone a tema.
- Piano di studio: scegli cosa studiare (solo kanji, solo vocaboli o
  entrambi, con la proporzione), l'ordine e il gruppo da cui partire, le tue
  liste da fare per prime, gli esercizi per i kanji e per i vocaboli, quanti
  nuovi al giorno, un limite ai ripassi, la lunghezza delle sessioni e i giorni
  della settimana in cui studi. Tre ritmi pronti (Leggero, Regolare, Intenso)
  come punto di partenza, e una stima di quando finisci il gruppo in corso.
- Con "Entrambi", una parola arriva solo quando hai già incontrato i suoi
  kanji (si può disattivare).
- Promemoria: una notifica all'ora che scegli, nei giorni di studio, con
  quanti ripassi e nuovi ti aspettano. Se hai già finito il ripasso del giorno
  non arriva.

### Modificato
- I livelli dei kanji sono ora sfumature d'inchiostro: più lo conosci, più la
  tessera è scura. Si distinguono anche senza vedere i colori. Quelli
  imparati hanno un hanamaru, il fiore che i maestri giapponesi disegnano sui
  compiti fatti bene.
- Nei gruppi i pulsanti sono Scrivi, Leggi e Mescola; la legenda dei livelli
  è dietro il pulsante (i).
- Il tema Washi si chiama ora Sumi; i colori di tutti i temi sono stati
  rivisti perché ogni testo resti leggibile.
- Le statistiche sono in Progressi, alla voce "Grafici, livelli e record".
- Le scelte del ripasso di oggi sono passate dalle impostazioni al piano di
  studio, che si apre anche da Oggi. Le scelte fatte finora restano.

### Rimosso
- La sezione "In arrivo" in fondo alla home: il ripasso che annunciava è
  arrivato con la 0.5.0.
- La pagina a parte del ripasso di oggi: si comincia direttamente da Oggi.

## [0.5.0] - 2026-11-25

### Aggiunto
- Ripasso di oggi: in home trovi cosa ripassare oggi e alcuni kanji nuovi
  (5 al giorno, si cambia nelle impostazioni). L'app ti ripropone ogni kanji e
  parola quando stai per dimenticarlo: all'inizio dopo pochi giorni, poi dopo
  settimane e mesi. Scrittura, lettura e significato hanno ciascuno il proprio
  ritmo.
- Livelli di ogni kanji e parola: Visto, In apprendimento, Superficiale,
  Medio, Imparato. Dipendono da quanto a lungo l'app stima che lo ricorderai,
  non da quante volte l'hai ripetuto. Un errore può farlo scendere.
- Statistiche: giorni di fila, risposte al giorno, quanto ricordi nei ripassi,
  livelli di kanji e parole, record personali e traguardi.
- Record di velocità per ogni kanji, che vale solo se lo scrivi a memoria
  senza errori né aiuti; record di precisione e di perfetti di fila alla fine
  della pratica.

### Modificato
- La griglia dei kanji e le liste mostrano il livello di ogni elemento con un
  colore, dal più tenue al verde di "Imparato". Al posto del contatore degli
  imparati c'è una barra divisa per livello.
- Nella scrittura, la prima volta con la traccia non conta come ripasso. Se
  compare la guida completa, usi un aiuto, guardi l'esempio o fai 3 o più
  errori, il kanji conta come non ricordato e torna presto.

### Corretto
- Se scegli Ricalco o Memoria a mano, la scelta vale solo per quel kanji: col
  successivo, se non l'hai mai scritto, tornano la traccia e l'animazione
  d'esempio.

## [0.4.4] - 2026-11-25

### Modificato
- Il pulsante "Esempio" è sempre disponibile durante la scrittura: puoi rivedere
  ordine e direzione dei tratti di qualsiasi kanji, anche quando la traccia è
  già sparita.

## [0.4.3] - 2026-11-24

### Corretto
- Quando la traccia è visibile (la prima volta o con Ricalco) parte
  l'animazione d'esempio con ordine e direzione dei tratti, e col pulsante
  "Esempio" puoi rivederla.

## [0.4.2] - 2026-11-24

### Modificato
- Quando sbagli due volte lo stesso tratto vedi come si scrive quel tratto,
  come prima. Se succede su due tratti diversi dello stesso kanji, compare la
  guida completa fino alla fine del kanji, e la volta dopo ritrovi la traccia
  da ricalcare.

## [0.4.1] - 2026-11-24

### Modificato
- Nella scrittura la traccia da ricalcare si vede solo la prima volta che
  scrivi un kanji (o un kana dentro una parola); dopo sparisce da sola, così
  devi ricordarlo. Il suggerimento animato dopo due errori sullo stesso tratto
  resta. In Ricalco/Memoria puoi comunque cambiare a mano, e nelle
  impostazioni scegli "Solo la prima volta", "Sempre" o "Mai".

## [0.4.0] - 2026-11-24

### Aggiunto
- Esercizi di lettura e significato per kanji, parole e liste personali: vedi
  il kanji o la parola e scegli la lettura o il significato tra quattro
  risposte, oppure scrivi la lettura in kana o in romaji. Alla fine vedi gli
  errori e puoi ripeterli.
- Nelle impostazioni scegli come vedere le letture: kana (on'yomi in
  katakana e kun'yomi in hiragana, come nei dizionari), solo hiragana, kana
  con romaji o solo romaji.
- Negli esercizi puoi chiedere solo le letture on'yomi o solo le kun'yomi,
  andare avanti da solo dopo una risposta giusta e partire da quello che hai
  sbagliato l'ultima volta.
- Tema chiaro e scuro che segue il telefono: scegli un tema per il giorno e
  uno per la sera.
- Numero di versione e schermata "Novità" nelle impostazioni; dopo un
  aggiornamento le novità si aprono da sole la prima volta.
- Aggiornamento dall'app: all'apertura controlla se c'è una versione nuova,
  mostra le novità e con un tocco scarica l'APK e apre l'installazione.

### Modificato
- L'APK è firmato sempre con la stessa chiave, così gli aggiornamenti si
  installano sopra la versione precedente. Questa versione va installata
  dopo aver disinstallato quella vecchia (una volta sola).
- L'APK contiene solo la versione per processori a 64 bit (arm64), quindi
  è molto più leggero. Non si installa più sui telefoni a 32 bit.
- Le letture on'yomi dei kanji ora sono in katakana. Per tornare all'hiragana
  c'è "Solo hiragana" nelle impostazioni.

## [0.2.0] - 2026-11-24

### Aggiunto
- Studio in sequenza: nella scheda kanji si scorre tra i kanji del gruppo e
  "Scrivi da qui in poi" fa esercitare sul resto del gruppo, in ordine o mescolato.
- Pronuncia delle letture con la sintesi vocale del telefono.
- Precisione di ogni tratto in percentuale e slider di difficoltà (50-90%)
  che decide la precisione minima per accettare un tratto.
- Vocaboli: 22.662 parole comuni da JMdict, raggruppate per livello dei kanji.
  Si scrivono carattere per carattere, con l'opzione di scrivere anche i kana.
- Ricerca unica per kanji, kana, romaji e significato inglese.
- Liste personali che possono contenere sia kanji sia parole.

## [0.1.0] - 2026-11-24

### Aggiunto
- Prototipo: canvas di scrittura con correzione offline dei tratti (numero,
  ordine, verso, forma e posizione) basata su KanjiVG.
- Gruppi JLPT N5-N1 (stime della comunità) e anni scolastici Jōyō.
- Scheda kanji con animazione dell'ordine dei tratti.
- Cinque temi, pennello o penna, progressi salvati sul telefono.
