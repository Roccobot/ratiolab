# AGENTS.md: le regole di `Roccobot/ratiolab`

> **Cos'è questo file.** Quello che ogni agente legge all'avvio in questo repo: Codex lo legge
> da sé, Claude Code lo importa da `CLAUDE.md`. Contiene due blocchi: il
> **nucleo universale**, copiato da `rules/Core.md` di `Roccobot/tools` e da modificare solo là,
> e il **nucleo del repo**, cioè le sue regole in una riga col rimando a `Rules.md`, che ne dà il
> testo completo e il perché.
> ⚠️ **`Rules.md` non si carica da sé, su nessuna piattaforma** (dal 2026-10-10): si legge per
> intero prima di lavorare su una cosa di cui parla, e le righe qui sotto dicono in quale sezione.

<!-- core:begin (generated from rules/Core.md: edit there, never here) -->

# Core.md: cartello d'avvio e salvagente universale

> **Versione**: 3.44
>
> **Cos'è questo file.** L'ingresso snello che ogni agente riceve in `AGENTS.md` tramite
> `core-sync`: indirizza alla fonte unica delle regole in **One AI Memory (OAM)** e conserva solo
> il salvagente non derogabile nel caso raro in cui OAM sia irraggiungibile. Si modifica **qui**
> (`Roccobot/tools/rules/Core.md`), mai negli `AGENTS.md` dei repo, e la sua copia in OAM
> (`regole-condivise/nucleo.md`) si allinea nello stesso giro.

## 📜 Niente cronistoria nei file di regole

- **I file di regole e la documentazione operativa dei progetti dicono come stanno le cose adesso
  e perché, in poche righe.** Niente date di rilascio, storia delle versioni, formule come `fino
  al` o `dalla`, racconto di chi ha chiesto che cosa e quando, sigle di scelte, bug superati, e
  niente versioni di siti, app o script.
- **Un dato che cambia non si scrive: si dice dove si legge** (lo script, la configurazione, il
  manifest). Un valore normativo vive una volta sola, nella fonte che lo stabilisce; i documenti a
  uso interno riportano solo i numeri che servono alla loro funzione.
- **La storia vive in git, in `rules/Changelog.md` e in `docs/Removed.md`**; le copie storiche in
  `archive/` di `tools` si consultano quando servono e restano fuori dalle letture di avvio.

## 🧭 Avvio obbligatorio (One AI Memory)

- L'utente è **Rocco Casadei, a.k.a. Roccobot**: graphic designer e fotografo, con nozioni di
  sviluppo ma non programmatore. In chat gli si dà del **tu**.
- **Fonte unica delle regole**: One AI Memory (`https://one-ai-memory.roccobot-b90.workers.dev/mcp`).
  Prima di toccare un repo chiama `memory_context` con `project` uguale al nome del repository,
  leggi la scheda `progetti/<repo>.md` e apri con `memory_read` le note integrali pertinenti
  ([Mappa delle regole](https://one-ai-memory.roccobot-b90.workers.dev/memory/regole-condivise/dove-trovare-le-regole.md),
  guida piattaforme in `avvio-dei-progetti/piattaforme.md`, regole integrali in
  `regole-condivise/universali.md`).
- **Le regole si modificano solo in OAM**: una regola nuova o cambiata va nella sua nota, con
  `memory_edit` e la `version` letta. Fanno eccezione questo nucleo e gli script e le
  configurazioni dei repo. Nei repo dei progetti `Rules.md` è un rimando con i titoli delle
  sezioni; `Rules.md` dell'hub e di `tools` e `rules/Roccobot.md` sono copie generate ogni giorno
  dall'Action `oam-copies` di `tools` e non si toccano: per avere subito una regola in una copia
  si lancia l'Action a mano.
- **Ripiego senza OAM**: se la connessione MCP non è disponibile, usa le copie generate (anche
  via `rules-proxy`) e i file del repo, e segnalalo. Il brief trans-repo vive in
  `Roccobot/tools/.memo/LATEST.md`; un progetto con una nota in `consegne/` di OAM tiene lì la sua
  consegna.
- **Skill**: in `.agents/skills/` (con `.claude/skills` come collegamento); quelle di casa nascono
  in `tools`, quelle di terzi vivono nell'hub.

## ⚖️ Priorità

1. Le istruzioni esplicite dell'utente nella sessione corrente.
2. Le regole del repo in cui si lavora (scheda e note in OAM, più il nucleo del repo sotto).
3. Le regole universali (`regole-condivise/universali.md`).

Un file più specifico vince **dove parla**, e il suo silenzio non è una deroga.

## 🔒 Salvagente non derogabile (vale sempre, anche senza OAM)

- **Segreti solo lato server**: mai password, token o PAT nel sorgente, nel client, nel
  `localStorage`, in base64, nelle note OAM o in chat. `RULES_PASSWORD` e `ONE_AI_MEMORY_TOKEN`
  si leggono a runtime e non si stampano mai.
- **Mai `innerHTML`**: il testo nel DOM si scrive con `textContent` o componendo nodi.
- **Asset dell'utente intoccabili**: ciò che Rocco mette in `res/` e il suo logo personale non si
  toccano; icone e immagini restano originali.
- **Allineamento al remoto prima di toccare un file**: `git -C <repo> fetch origin <principale>`,
  poi a sé `git -C <repo> rev-list --left-right --count origin/<principale>...HEAD`; col primo
  numero sopra zero ci si allinea. Si lavora sul ramo principale (`main`, o `master` nell'hub),
  senza force-push né operazioni distruttive a albero sporco.
- **Conferma esplicita per l'alto impatto**: infrastruttura, segreti, admin, breaking change,
  modifiche strutturali e main release.
- **Fonti alla lettera**: ciò che non è attestato non si scrive, e un'affermazione non è una
  verifica.

## 🗣️ Lingua, caratteri e controlli prima della scrittura

- **Tutto ciò che l'utente legge è in italiano** (chat, descrizioni degli strumenti, domande,
  artefatti, commit e PR), registro preciso e non formale, senza calchi dall'inglese né formule
  colloquiali. Critica prima dell'accordo, fonti citate, niente spoiler.
- **Caratteri vietati**: niente em-dash né en-dash (usa due punti, virgola, parentesi, punto o
  trattino breve `-`), solo apice dritto `'`, niente caporali salvo deroghe registrate, tre punti
  `...`, accenti veri anche maiuscoli (`È`), numeri all'italiana e fuso di Roma.
- **Controlli solo prima della scrittura (mai sulle risposte in chat)**:
  - **Claude Code**: automatico a monte tramite `PreToolUse` (`hooks.py`), incluse le scritture
    MCP di OAM (`memory_write`, `memory_edit`, `memory_append`).
  - **Antigravity e Codex**: routine pre-scrittura con `refcheck.py` (`.memo/scripts/` dell'hub)
    su regole, `--diff`, `--text` e `--oam ai-memory`, più `.githooks/` attivi.
  - **Agenti senza script**: applicano il nucleo anti-errore di questa sezione prima di scrivere.
- **Autonomia e cancello**: **Claude Code** e **Antigravity** hanno la stessa autonomia operativa
  (conferma solo su richieste ambigue, esito incerto, modifiche strutturali/estetiche non ordinate
  e main release); gli altri agenti chiedono prima di modificare. Ogni commit include `Agent: <nome>`
  e il lavoro su più passi si registra prima nel brief o nella consegna OAM.

<!-- core:end -->

## 🧭 Il nucleo di `ratiolab`

- **Che cos'è**: RatioLab, una pagina sola (`index.html`, senza build e senza dipendenze
  committate) che riduce due numeri al loro rapporto, lo confronta coi formati standard e ne
  disegna il riquadro. La pubblica Pages all'indirizzo
  [roccobot.github.io/ratiolab](https://roccobot.github.io/ratiolab/), lo stesso di quando era
  una cartella dell'hub (`Rules.md` § '🧭 Che cos'è').
- **Tutto avviene nel browser**: nessun dato lascia la pagina e non si scrive niente da nessuna
  parte (niente `localStorage`, niente cookie), nemmeno il tema, che la scorciatoia nascosta `T`
  rovescia per la sola visita (`Rules.md` § '🧭 Che cos'è').
- **Che cosa è pesante qui**, oltre all'elenco universale: una memoria qualunque (sarebbe la
  prima del progetto) o un dato che lascia la pagina, perché cambia la proprietà qui sopra. Si
  concorda prima di farla (`Rules.md` § '🧭 Che cos'è').
- **Ramo `main`, SlimVer `x.xx`**, con la fonte unica nella costante `VERSIONE` in testa allo
  script: la pagina scrive il numero da sé sotto il titolo, e **prima** del collegamento a
  roccobot.me, per istruzione dell'utente dalla `1.01`, o si leggerebbe come la versione di quel
  sito (`Rules.md` § '🔢 Versione del progetto').
- **Verifica di pubblicazione**: un `curl` su `https://roccobot.github.io/ratiolab/index.html`
  cercando `const VERSIONE`. La sonda è l'HTML, che può restare nella cache davanti a Pages anche
  a deploy arrivato: il `curl` si fa con `-H 'Cache-Control: no-cache'`, come prescrivono le
  regole dell'hub (`Rules.md` § '🔢 Versione del progetto').
- **La pagina è dell'utente**: entrando qui sono cambiati solo i tre `innerHTML`, diventati nodi
  composti (`separatorNodes`, `writeNumber`, `writeCopyable`, che fino alla `1.02` si chiamava
  `copyableNumber`), la versione in pagina e un commento sbagliato; il resto è come l'ha scritto
  lui. Correggere un solo commento non bumpa la versione, per sua istruzione (`Rules.md` § '📥 Il
  file arriva dall'utente, e tre cose sono cambiate entrando qui').
- **La tilde compare solo sul rapporto approssimato**, e la decide lo stesso test della
  percentuale, `isExactMatch` (scarto arrotondato a due decimali), mai un secondo confronto. La
  riga dei dettagli si nasconde solo quando le tre diciture sono la stessa stringa (un rapporto
  intero), e nascosta tiene il suo posto (`Rules.md`, la sezione della tilde, che viene subito
  dopo § '📥 Il file arriva dall'utente, e tre cose sono cambiate entrando qui').
- **Il risultato aspetta 330 ms dall'ultimo tasto**, valore scelto dall'utente sui dati
  (l'intervallo medio fra due tasti su telefono). Il campo si aggiorna subito; lo scambio e il
  cambio di separatore ridisegnano all'istante e annullano prima il ricalcolo in attesa
  (`Rules.md` § '⏱️ Il risultato aspetta la fine della digitazione, e chi entra o esce sfuma').
- **Dissolvenze di 50 ms, con due modi di sparire**: il blocco del risultato e la riga dei
  dettagli tengono lo spazio (`visibility`), la pastiglia della percentuale lascia il flusso. I
  quattro pezzi della riga sono nodi fissi che si riscrivono, anche a riga nascosta; fra il
  rientro nel flusso e l'opacità serve un reflow; la durata vive nel foglio di stile e nello
  script, e le due copie vanno cambiate insieme (`Rules.md` § '⏱️ Il risultato aspetta la fine
  della digitazione, e chi entra o esce sfuma').
- **La scala è una riga sola**, il corpo di radice
  `clamp(16px, min(100vw / 34, 100vh / 48.5), 48px)`, perché Tailwind misura in `rem`. I due
  divisori si rimisurano **a pagina piena**, col risultato in scena: misurati a campi vuoti fanno
  traboccare la finestra di 107 pixel su un desktop. Il vincolo è l'altezza, quindi il tetto si
  raggiunge di rado (1,22x su 1920x950) e non è un difetto (`Rules.md` § '🔍 La pagina cresce
  con lo spazio che ha').
- **Il glifo Roccobot nel logo non si tocca mai**: il tracciato è identico a quello di
  `ic_tian.xml` di AIV, il `viewBox` è il riquadro misurato dell'inchiostro (la centratura ottica
  è per costruzione), il colore è quello del fondo pagina al 30% di opacità e `fill-rule` resta
  `evenodd` (`Rules.md` § '✒️ Il glifo personale dentro il logo').
- **Il `:` fra i campi si centra sull'inchiostro**, con un `transform` in em misurato a runtime
  (`measureText` su un canvas) e chiamato subito e su `load`: nessuna `line-height` lo corregge, e
  una costante varrebbe per un font solo, perché la pagina usa il font del dispositivo (`Rules.md`
  § '📏 Il `:` fra i due campi, e perché la sua misura si fa a runtime').
- **UI in italiano, deroga dichiarata di questo solo progetto** (le frasi le ha scritte
  l'utente); i commenti del codice restano in inglese (`Rules.md` § '🗣️ Lingua della UI:
  italiano, ed è una deroga dichiarata').
- **Tailwind arriva da `cdn.tailwindcss.com`**, col tema in linea, e dal 2026-09-22 il
  contenitore di una sessione lo raggiunge: un banco misura la resa vera, e uno che impone a mano
  le misure di Tailwind è superato. Senza quella risposta la pagina funziona ma non ha grafica
  (`Rules.md` § '🎨 Tailwind arriva da un CDN').
- **I gesti**: il tocco su un numero lo copia (riconoscimento delegato al documento, che legge
  `data-copy`); Tab gira fra i due campi e basta (`tabindex="-1"` sui comandi accessori); il menu
  del tasto destro e `-webkit-touch-callout` sono disattivati; il cambio di separatore converte
  quello che è già scritto (`Rules.md` § '⌨️ I gesti, e perché sono quelli').
