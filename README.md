<p align="center"><img src="docs/img/nimblu.jpg" width="220" alt="Nimblu, un piccolo axolotl blu con le branchie corallo, seduto su una ninfea con una lente d’ingrandimento"></p>

# Nimblu

**Un’estensione per Chrome che controlla UX, SEO, GEO e AEO (le risposte delle AI e dei motori di risposta) e accessibilità di qualsiasi pagina web, anche come si vede da telefono. E intanto ci vive sopra.**

Nimblu è una mascotte (un axolotl) che cammina sulle pagine che visiti. Quando glielo chiedi, controlla la pagina e ti dice cosa migliorare: ogni problema ha un voto, una spiegazione e un clic che ti porta dritto all’elemento da sistemare. Nelle pause gioca: fa a botte con l’omino del jetpack, corre come i gatti, insegue la pallina e mangia le lettere (poi le ridà).

🌐 **Sito:** [dalpuntoweb.it/nimblu](https://www.dalpuntoweb.it/nimblu/) · ▶ **Provalo senza installare niente:** [pagina demo](https://95luida.github.io/nimblu/demo/) · 📄 [Presentazione in PDF](docs/Nimblu-presentazione.pdf)

> Interfaccia e testi in italiano.

<p align="center"><img src="docs/img/pagina.png" alt="Pagina demo di una residenza: Nimblu è seduto sulla foto principale e dice che quattro cose si possono migliorare"></p>

## Il controllo della pagina

Clicca Nimblu → **🔍 Controlla la pagina** (oppure usa i bottoni in cima al pannellino dell’icona dell’estensione). Si apre un pannello con sei schede (UX, SEO, Velocità, GEO, AEO e Non vedenti), ognuna con il suo voto da 0 a 100 e le barre per categoria. In cima scegli se controllare la pagina com’è sul **🖥 computer** o sul **📱 telefono**. Le regole sono più di 100, fisse, e girano tutte nel browser (la scheda GEO legge anche `robots.txt` e `llms.txt` del sito).

Con **📄 Report**, in alto nel pannello, scarichi tutto in un file: **pagina web, PDF, Word (.docx) o testo**. Dentro ci sono i voti, gli avvisi e i consigli di tutte le schede (e di PageSpeed, se l’hai chiesto) dal più importante, gli elementi da sistemare (con il selettore CSS per ritrovarli) e i testi pronti da incollare. Il file si crea nel browser: la pagina non viene mandata da nessuna parte.

| UX e conversione | SEO | Non vedenti |
|---|---|---|
| <img src="docs/img/pannello-ux.png" width="260" alt="Scheda UX con voto 88 e barre per categoria"> | <img src="docs/img/pannello-seo.png" width="260" alt="Scheda SEO con voto 71 e anteprima del risultato su Google"> | <img src="docs/img/pannello-non-vedenti.png" width="260" alt="Scheda Non vedenti con consigli e testi pronti"> |

**UX e conversione**
- *Funziona:* immagini e file che non si caricano, popup che coprono la pagina, scroll laterale, link vuoti, testo segnaposto.
- *Leggibilità:* contrasto del testo, caratteri troppo piccoli, bottoni piccoli da toccare, pagina pronta per il telefono.
- *Velocità:* tempo del contenuto principale (LCP) e stabilità mentre carica (CLS), misurati dal browser; immagini troppo pesanti.
- *Accessibilità:* immagini senza descrizione, bottoni senza nome, campi senza etichetta, titolo H1.
- *Conversione:* call to action visibile subito, testi dei bottoni, form brevi, contatti, recensioni e garanzie.

**SEO**, con l’anteprima del risultato su Google
- title e meta description (presenza, lunghezza, che non siano uguali);
- titoli H1–H6: un solo H1, livelli in ordine, titoli vuoti, ripetuti o troppo lunghi;
- testi: quantità, leggibilità con l’indice Gulpease, parola chiave e dove compare;
- immagini e link: testi alternativi, nomi dei file, link interni, link generici;
- tecnica: noindex/nofollow, canonical, lingua, HTTPS, indirizzo, favicon;
- social e dati: Open Graph e dati strutturati schema.org.

**GEO** (Generative Engine Optimization): farsi trovare e citare da ChatGPT, Perplexity, Gemini e dai riassunti AI di Google
- *Accesso AI:* il `robots.txt` lascia entrare i bot delle risposte (OAI-SearchBot, ChatGPT-User, PerplexityBot, Claude-SearchBot, Bingbot, Googlebot)? Il testo si legge anche senza JavaScript? Niente `nosnippet`? C’è un `llms.txt`?
- *Risposte:* riassunto iniziale chiaro, titoli scritti come domande, FAQ, elenchi e tabelle, dati concreti (m², €, %, date), paragrafi brevi;
- *Fiducia:* chi parla (azienda o autore), data di aggiornamento, fonti esterne citate, contatti;
- *Dati strutturati:* JSON-LD presente, azienda riconoscibile (Organization con i profili social in `sameAs`), BreadcrumbList.

<p align="center"><img src="docs/img/pannello-geo.png" width="300" alt="Scheda GEO con voto 64: barre Accesso AI, Risposte, Fiducia, Dati strutturati e la tabella segnale per segnale con il JSON-LD pronto da copiare"></p>

Tutto finisce in una **tabella segnale per segnale**: cosa c’è sulla pagina, come migliorarlo, quanti punti vale e, dove si può, il testo pronto da copiare (righe per il `robots.txt`, JSON-LD FAQPage costruito dalle domande della pagina, Organization con i social trovati, bozza di `llms.txt`).

**AEO** (Answer Engine Optimization): le risposte dirette nei riquadri in evidenza di Google, in «Le persone chiedono anche» e negli assistenti vocali
- *Risposte brevi:* sotto ogni domanda una risposta di 40-60 parole che parte dalla risposta (senza «Ecco…», «In questo articolo…»), una definizione chiara «X è…»;
- *Domande:* titoli scritti come domande intere, come le fa la gente, e un blocco di domande correlate;
- *Formati:* passaggi numerati per le procedure, tabelle per prezzi e confronti, elenchi brevi;
- *Voce e schema:* frasi brevi da leggere ad alta voce, JSON-LD FAQPage già riempito con le domande della pagina, Speakable, LocalBusiness con indirizzo, telefono e orari per le domande vocali «vicino a me».

<p align="center"><img src="docs/img/pannello-aeo.png" width="300" alt="Scheda AEO: barre Risposte brevi, Domande, Formati, Voce e schema e la tabella segnale per segnale"></p>

Anche qui una tabella segnale per segnale, con il testo pronto da copiare.

**Non vedenti** (per chi usa lo screen reader)

Non dice solo cosa manca: propone il testo da scrivere, ricavato dalla pagina (titolo della card, didascalia, nome del file, indirizzo del link). Sono proposte da rileggere prima di usarle.

```html
alt="Bilocale con terrazzo"                          <!-- foto senza descrizione -->
aria-label="Instagram"                               <!-- icona social senza nome -->
<label> La tua email [email* your-email] </label>    <!-- campo di Contact Form 7 -->
```

Cliccando un esempio, la pagina scorre fino all’elemento, Nimblu ci salta sopra e il testo viene copiato negli appunti. Se riconosce WordPress, Elementor o Contact Form 7, ti dice anche dove incollarlo.

<p align="center"><img src="docs/img/esempio-copiato.png" width="520" alt="L’icona di Instagram evidenziata e Nimblu che dice: Prova così aria-label Instagram. Copiato!"></p>

<p align="center"><img src="docs/img/pannello-velocita.png" width="300" alt="Scheda Velocità: riquadro PageSpeed di Google e barre Metriche, Immagini, Codice e caricamento, Rete e server"></p>

**Velocità**, come PageSpeed
- *Misurata qui:* sul caricamento vero della pagina, nel tuo browser e senza mandare niente a nessuno: LCP (con l’elemento), CLS, FCP, TTFB, INP sui clic fatti e blocchi del thread principale;
- *Immagini:* più grandi di come si vedono, in JPG/PNG invece di WebP/AVIF, sopra i 200 KB, lontane ma caricate subito, senza larghezza e altezza, immagine principale in lazy o senza `fetchpriority`;
- *Codice e caricamento:* file che bloccano il primo disegno, file di testo non compressi, peso della pagina e del JavaScript, richieste, elementi HTML, caratteri senza `font-display`;
- *Rete e server:* siti esterni, HTTP/1.1, redirect, preconnect mancanti.

In cima alla scheda c’è **PageSpeed di Google** (mobile o computer): i quattro voti di Lighthouse, i dati reali degli utenti degli ultimi 28 giorni (Chrome UX Report), le metriche di laboratorio e cosa migliorare con i risparmi stimati; cliccando un avviso che indica un elemento, Nimblu ti porta lì. Serve una chiave API gratuita di Google da incollare nel pannellino dell’estensione (abilita *PageSpeed Insights API* in [Google Cloud](https://console.cloud.google.com/apis/library/pagespeedonline.googleapis.com) e crea una chiave in *Credenziali*). A Google arriva solo l’indirizzo della pagina, che deve essere pubblica; la chiamata parte dal service worker dell’estensione, così la chiave non passa dalla pagina.

**Da telefono** (dal menu di Nimblu **📱 Controlla come si vede da telefono**, oppure *Telefono* in cima al pannello)

Nimblu scarica la stessa pagina e la apre in una cornice larga 390 px, come un iPhone: il sito mostra il suo layout mobile e i controlli di tutte le schede girano lì, con le misure del telefono (cosa si vede nella prima schermata, scroll laterale, bottoni da toccare). La cornice resta accanto al pannello come anteprima: cliccando un problema scorre fin lì e lo evidenzia. In più c’è la categoria *Telefono*:
- campi del form con il testo sotto i 16 px, che su iPhone fanno zoomare la pagina;
- email e telefono in campi di testo normali, che aprono la tastiera sbagliata;
- header, banner e barre fisse che coprono più di un quarto dello schermo;
- numero di telefono scritto ma non cliccabile (manca il link `tel:`).

La copia è aperta senza JavaScript: non conta visite in più in Analytics o Clarity, ma non vede neanche quello che fa solo il JavaScript (menu, slider, banner dei cookie); se manca troppo testo Nimblu lo dice. La velocità (LCP e CLS) si misura solo nella vista computer.

<p align="center"><img src="docs/img/pannello-telefono.png" width="520" alt="Pannello in vista Telefono con la categoria Telefono a 84 e, accanto, l’anteprima della pagina larga 390 px con il campo Nome e cognome evidenziato"></p>

### Come nasce il voto

Ogni controllo vale dei punti in base a quanto pesa (la meta description 12, un noindex 25). Se è a posto li prende tutti; altrimenti una parte: *consiglio* 70%, *da migliorare* 35%, *da sistemare* 0%.

```
voto = punti presi ÷ punti in palio × 100
```

Lo stesso calcolo vale per ogni categoria. Accanto a ogni consiglio c’è quanti punti guadagni sistemandolo.

### Con l’AI (facoltativa)

Su Chrome 138 o successivo Nimblu può usare **Gemini Nano**, il modello integrato in Chrome: gira sul computer (se lo supporta), senza chiavi e senza server. Riceve una scheda della pagina con i problemi trovati e risponde con 3–5 consigli scritti per quella pagina, ognuno collegato al punto da sistemare. Si attiva dal pannellino dell’estensione. Senza AI i controlli funzionano lo stesso.

## Pensato per chi lavora sui siti

- **Non rovina le pagine di lavoro:** negli editor (WordPress, Elementor, Divi, Webflow, Google Docs, Canva, ActiveCampaign e altri) e nei campi di testo le funzioni che toccano la pagina sono spente.
- **Si fa da parte:** «Nascondi su questo sito», modalità Calmo o Angolo, chiacchiere e consigli automatici da spegnere.
- **I controlli anche senza mascotte:** dall’icona dell’estensione, **🔍 Controlla la pagina** e **📱 Controlla come si vede da telefono** aprono il pannello anche dove Nimblu è nascosto o spento; chiuso il pannello, la pagina torna pulita.
- **Barra di WordPress:** quando sei loggato può togliere la barra nera dall’anteprima del sito, e la rimette quando glielo chiedi.
- **Tutto resta sul computer:** impostazioni, memoria e cronologia della chat sono salvate in Chrome.

## Installazione su Chrome

1. Scarica **`estensione-nimblu.zip`** dalla pagina [Releases](https://github.com/95luida/nimblu/releases/latest).
2. Estrai lo zip: ottieni la cartella `estensione-nimblu`.
3. Apri `chrome://extensions` e attiva **Modalità sviluppatore** (in alto a destra).
4. Premi **Carica estensione non pacchettizzata** e scegli la cartella estratta.
5. Fissa l’icona di Nimblu dal pezzo di puzzle accanto alla barra degli indirizzi.

**Per aggiornare:** scarica la nuova versione, sostituisci la cartella e premi ↻ su Nimblu in `chrome://extensions`.

Nimblu non è sul Chrome Web Store, per questo serve la modalità sviluppatore. I permessi sono `storage`, `activeTab` e `offscreen` (per l’AI); lo script gira su tutte le pagine perché Nimblu ci deve camminare sopra.

## Altri modi per provarlo

- **Demo:** [95luida.github.io/nimblu/demo](https://95luida.github.io/nimblu/demo/), una landing inventata con errori lasciati apposta.
- **Segnalibro:** dalla [pagina del progetto](https://95luida.github.io/nimblu/) trascina «💧 Nimblu» nei preferiti; un clic e compare sul sito che stai guardando (non funziona sui siti che bloccano gli script esterni).

## E nelle pause

<p align="center"><img src="docs/img/rissa.png" width="560" alt="Nimblu colpisce con un getto d’acqua l’omino del jetpack: SPLASH! Una bella doccia!"></p>

Fa a botte con l’omino del jetpack (lo puoi comandare tu col mouse: pugni, pistola, fiamme, raggi e granate), si arrampica, corre come i gatti, insegue la pallina, nuota e mangia le lettere. Alla fine della rissa la pagina torna com’era.

## Come è fatto

```
mascot.js            tutto Nimblu: disegno su canvas, movimento, chat, controlli UX / SEO / GEO / AEO / non vedenti, vista telefono
estensione-nimblu/   estensione Chrome (Manifest V3): content script, popup, service worker, offscreen per l’AI, caratteri in fonts/
nimblu-app/          versione «animaletto da tasca» per il telefono (PWA)
demo/                pagina demo con errori lasciati apposta
index.html           pagina del progetto con i segnalibri
stickman.js          l’omino distruttore da solo, come segnalibro
docs/                presentazione in PDF e immagini
```

Un solo file, `mascot.js` (circa 7.000 righe di JavaScript, nessuna dipendenza), usato da estensione, demo e segnalibro. I controlli sono sei funzioni (`audit`, `seoAudit`, `perfAudit`, `geoAudit`, `aeoAudit`, `a11yAudit`) con lo stesso schema: ogni controllo dichiara categoria e peso, poi aggiunge un risultato con il suo punteggio. Per la vista telefono le stesse funzioni girano sul documento della cornice: `inMode()` punta per un attimo `document` e le misure dello schermo sulla copia larga 390 px.

Se modifichi `mascot.js`, copialo anche in `estensione-nimblu/` e `nimblu-app/`.

## Problemi e idee

Una pagina dove Nimblu sbaglia, un controllo che manca, un’idea: apri una [issue](https://github.com/95luida/nimblu/issues).

## Licenza

[MIT](LICENSE): puoi usare, modificare e ridistribuire il codice, citando l’autore.

I caratteri dell’interfaccia, Fredoka e Nunito, sono in `estensione-nimblu/fonts/` con la loro licenza [SIL Open Font License](estensione-nimblu/fonts/OFL-Nunito.txt): stanno dentro l’estensione, così Nimblu non chiama Google Fonts dalle pagine che visiti.
