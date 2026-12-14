# Novena di Natale 2026: «Fa’ come Dio, diventa uomo!»

Pagina web della Novena di Natale 2026 dell’Unità pastorale SS. Salvatore - S. Paolo di Nicosia, con riferimenti all’Enciclica "Magnifica Humanitas" di Papa Leone XIV. La novena si tiene dal 16 al 24 dicembre 2026 nella chiesa di San Francesco di Paola (sabato 19 nella chiesa di San Paolo). La pagina permette di viverla anche a casa: ogni giorno, all’ora della novena in chiesa, si scopre la parola di quel giorno.

Indirizzi della pagina:
- su GitHub Pages (indirizzo da condividere): https://san-francesco-nicosia.github.io/Novena-2026/
- su claude.ai: https://claude.ai/artifact/F3WetnDCxzugXVg9naHkgf

## Indice

1. [Cos’è, in breve](#cosè-in-breve)
2. [Cosa trova chi apre la pagina](#cosa-trova-chi-apre-la-pagina)
3. [I file del progetto](#i-file-del-progetto)
4. [Come funziona](#come-funziona)
5. [Come pubblicarla su GitHub Pages](#come-pubblicarla-su-github-pages)
6. [Come modificare i contenuti](#come-modificare-i-contenuti)
7. [Le scelte fatte e le alternative](#le-scelte-fatte-e-le-alternative)
8. [Fonti dei testi](#fonti-dei-testi)
9. [Cose ancora aperte](#cose-ancora-aperte)
10. [Diritti](#diritti)

## Cos’è, in breve

La novena segue due sussidi della Conferenza Episcopale Pugliese:

- **per i giovani**: «In Gesù Cristo magnifica umanità siamo», della Commissione Regionale di Pastorale Sociale e del Lavoro;
- **per bambini e ragazzi**: «In Gesù Cristo, una meravigliosa umanità», della Commissione regionale per la dottrina della fede, l’annuncio e la catechesi.

Entrambi accompagnano i nove giorni con brani della "Magnifica Humanitas", la prima enciclica di Papa Leone XIV, sulla custodia della persona umana.

Il segno della novena è una **grotta fatta di pietre**. Ogni sera si posa una pietra, e ogni pietra è un atteggiamento che Gesù ci insegna facendosi uomo: umiltà, fragilità, ascolto e così via. Il 24 dicembre si posa in cima la pietra di Gesù e la grotta è completa.

La pagina porta questo segno nelle case. In chiesa si posa la pietra e nello stesso momento, all’ora della novena, sulla pagina si colora la stessa pietra.

## Cosa trova chi apre la pagina

**In alto**
- Logo e nome dell’Unità pastorale.
- Titolo «Fa’ come Dio, diventa uomo!», sotto «Novena di Natale 2026 con riferimenti all’Enciclica "Magnifica Humanitas" di Papa Leone XIV» e «Dal 16 al 24 dicembre».
- **La grotta**: nove pietre grigie con la data e la parola del sussidio dei giovani. Quando la parola del sussidio dei ragazzi è diversa, compare sotto in un’etichetta gialla (per esempio Fragilità e *Fiducia*). In cima c’è la pietra di Gesù, dorata, sopra la stella, dentro Maria, Giuseppe e Gesù nella mangiatoia.
- **La Novena**: la presentazione.
- **Ci incontriamo**: giorni, orari e chiese.

**Ogni giorno**, toccando la sua pietra:
1. la data («I giorno - Mercoledì 16 dicembre»);
2. una piccola pietra con la parola chiave;
3. il titolo grande e il sottotitolo;
4. lo spazio per **l’audio** di una storia della comunità (per ora vuoto);
5. **la Parola** del giorno, per intero;
6. il brano della **"Magnifica Humanitas"**, sempre visibile;
7. **la preghiera**: tre invocazioni «Vieni, Signore Gesù…» e il Padre nostro;
8. **un piccolo impegno** da vivere in casa;
9. il riquadro **Per i ragazzi** (vedi sotto);
10. il pulsante **Condividi su WhatsApp**, che manda il link diretto a quel giorno.

**Per i ragazzi** (pensato fino ai 10 anni circa), dentro ogni giorno:
- il titolo e la frase della pietra dal sussidio dei ragazzi, con la parola chiave in un’etichetta gialla;
- una **vignetta da colorare** toccando il disegno, con una nuvoletta in cui scrivere;
- la storia di oggi e **il gesto** del sussidio dei ragazzi, in grassetto ed evidenziato;
- un riassunto semplice del **Vangelo**;
- un **quiz a punti** di 6 domande: 3 sui testi del giorno e 3 su come comportarsi. I punti si sommano giorno dopo giorno.

## I file del progetto

| File | Cosa contiene |
|---|---|
| `index.html` | La pagina principale: grotta, presentazione, orari e i nove giorni con tutti i testi. |
| `bambini-16.html` … `bambini-24.html` | La sezione «Per i ragazzi» di ogni giorno: vignetta, gesto, Vangelo, quiz. Si apre dentro la pagina principale. |
| `grotta-stilizzata.html` | La grotta da sola, con un cursore che simula le sere dal 16 al 24 e un pulsante che mostra tutta la novena in pochi secondi. Serve per presentarla, per esempio proiettata in chiesa. |
| `anteprima.jpg` | L’immagine che compare quando si condivide il link (vedi «L’anteprima del link»). |
| `musica/dal-tronco-di-jesse.mp3` | Base di «Dal tronco di Jesse», versione breve (1:33). |
| `musica/astro-del-ciel.mp3` | Base strumentale di «Astro del ciel» (3:59). |
| `audio/` | Cartella per gli audio dei nove giorni (`giorno-16.mp3` … `giorno-24.mp3`), da aggiungere man mano. Le istruzioni sono in `audio/LEGGIMI.md`. |
| `README.md` | Questo documento. |
| `.gitignore` | Esclude dal repository i file di sistema (per esempio `.DS_Store`). |

La grotta e le vignette sono disegnate direttamente nel codice e il logo è incluso dentro `index.html`; l’unica immagine separata è `anteprima.jpg`. I caratteri (Lora, Source Sans 3, Bangers, Comic Neue) vengono caricati da Google Fonts.

## Come funziona

### L’apertura dei giorni
Ogni giorno si apre **all’ora della novena in chiesa di quel giorno**:

| Giorno | Ora | Chiesa |
|---|---|---|
| Mercoledì 16 | 19:30 | San Francesco di Paola |
| Giovedì 17 | 19:30 | San Francesco di Paola |
| Venerdì 18 | 19:30 | San Francesco di Paola |
| Sabato 19 | 18:00 | San Paolo |
| Domenica 20 | 18:00 | San Francesco di Paola |
| Lunedì 21 | 19:30 | San Francesco di Paola |
| Martedì 22 | 19:30 | San Francesco di Paola |
| Mercoledì 23 | 19:30 | San Francesco di Paola |
| Giovedì 24 | 23:30 | San Francesco di Paola |

Prima del 16 dicembre la pagina mostra quanti giorni mancano «all’inizio della Novena 2026» e l’elenco dei nove giorni con ora e chiesa. Se qualcuno tocca una pietra ancora chiusa compare un messaggio, per esempio «Questa parola si apre Sabato 19 dicembre alle 18:00». Se la pagina è aperta all’ora della novena, la pietra nuova si apre da sola e compare il messaggio «È stata scoperta la parola di oggi».

Gli orari sono nella lista `const ORA={ … }` di `index.html`, le chiese in `const LUOGO={ … }`.

L’ora è quella del telefono di chi legge. Chi cambia l’ora a mano può aprire prima i giorni: per una novena è un limite accettabile.

### L’anteprima per gli organizzatori
Aggiungendo `#anteprima` alla fine del link compare una tendina che simula le date e permette di vedere tutti i giorni in anticipo. Con la pagina pubblica, chiunque abbia questo link può usarla.

### Colori, punti e salvataggi
I colori delle vignette e i punti del quiz restano salvati **nel browser del telefono** di chi gioca, non su un server. Quindi:
- se il ragazzo usa sempre lo stesso telefono, i punti si sommano per tutta la novena;
- con telefoni diversi i punti restano divisi;
- cancellando i dati del browser o usando la navigazione in incognito si perdono.

Non c’è una classifica tra ragazzi e non si raccolgono nomi o dati personali.

### La musica di sottofondo
I telefoni e i browser non lasciano partire la musica appena si apre un link, quindi parte **al primo tocco sulla pagina**. I due brani della cartella `musica` vanno uno dopo l’altro, in ciclo, al 40% del volume.

In basso ci sono due pulsanti tondi:
- **a sinistra** il pulsante della musica (altoparlante): la accende e la spegne. Se qualcuno la spegne, la pagina se lo ricorda e alla visita successiva non la fa ripartire;
- **a destra** il pulsante per tornare in cima alla pagina, che compare quando si scorre verso il basso.

Quando si cambia app o si blocca il telefono la musica si ferma, e riprende quando si torna sulla pagina.

Per cambiare i brani basta mettere i nuovi MP3 nella cartella `musica` e scrivere i loro nomi nella lista `const BRANI=[ … ]` in fondo a `index.html`. Nella stessa riga `VOL=0.4` è il volume (da 0 a 1).

### Il link del pulsante WhatsApp
Il pulsante usa l’indirizzo della pagina stessa quando è pubblicata su GitHub Pages o su un altro sito, altrimenti quello di claude.ai.

## Come pubblicarla su GitHub Pages

Con GitHub Pages la pagina si apre da sola, **senza la barra di claude.ai** (quella con «Accedi» e l’avviso «Il contenuto è generato dagli utenti e non verificato»), e ha un indirizzo più corto, comodo da condividere e da mettere in un QR code.

1. Il repository deve essere **pubblico** (GitHub Pages gratuito funziona con i repository pubblici).
2. Vai in **Settings → Pages**.
3. In «Build and deployment» scegli **Deploy from a branch**, poi il ramo `main` e la cartella `/ (root)`, e salva.
4. Dopo uno o due minuti la pagina è online all’indirizzo indicato in quella schermata: `https://san-francesco-nicosia.github.io/Novena-2026/`.

Nell’indirizzo maiuscole e minuscole contano: `Novena-2026` va scritto così, con la N maiuscola.

Per provarla sul computer senza pubblicarla: apri un terminale nella cartella e scrivi `python3 -m http.server`, poi apri `http://localhost:8000` nel browser. Aprendo direttamente `index.html` con un doppio clic la sezione dei ragazzi potrebbe non caricarsi.

## L’anteprima del link

Quando si incolla il link su WhatsApp, Telegram o Facebook compare un riquadro con un’immagine, un titolo e una descrizione. Questi dati sono scritti in `index.html`, nelle righe `<meta property="og:…">` subito dopo `<title>` (si chiamano tag «Open Graph»).

| Cosa | Valore |
|---|---|
| Immagine | `anteprima.jpg`, 1060×990 pixel, circa 100 KB |
| Titolo | Fa’ come Dio, diventa uomo! Novena di Natale 2026 |
| Descrizione | Dal 16 al 24 dicembre. Unità pastorale SS. Salvatore - S. Paolo, Nicosia. Ogni giorno si scopre una nuova parola. |
| Indirizzo | https://san-francesco-nicosia.github.io/Novena-2026/ |

Cose da sapere:
- l’anteprima funziona solo con l’indirizzo di GitHub Pages, non con quello di claude.ai;
- l’indirizzo dell’immagine deve essere completo, per questo nei tag c’è `https://san-francesco-nicosia.github.io/Novena-2026/anteprima.jpg`; se il repository cambia nome o account, vanno cambiati anche `og:url` e `og:image`;
- WhatsApp conserva le anteprime per un po’: se il link era già stato condiviso prima dei tag, può mostrare ancora la versione vecchia. Per controllare l’anteprima si può usare il Sharing Debugger di Facebook (https://developers.facebook.com/tools/debug/), che legge gli stessi tag.

## Come modificare i contenuti

**I testi dei nove giorni** sono in `index.html`, nella lista `const D=[ … ]`. Ogni giorno ha questi campi:

| Campo | Cosa contiene |
|---|---|
| `n` | Giorno del mese (16 … 24) |
| `ord` | Numero romano del giorno (I … IX) |
| `t` | Parola chiave (Umiltà, Fragilità…) |
| `h` | Titolo grande |
| `s` | Sottotitolo |
| `ref`, `v` | Riferimento e testo della Parola |
| `mh`, `m` | Numero e testo della "Magnifica Humanitas" |
| `l` | Le tre invocazioni della preghiera, scritte per intero |
| `c` | Il piccolo impegno |

**La parola dei ragazzi sulle pietre** è nella lista `const KN={ … }` di `index.html`.

**La sezione dei ragazzi** è in `bambini-NN.html`. I testi si trovano nell’intestazione (titolo e frase della pietra), nel riquadro «La storia di oggi» e nel riquadro «Il Vangelo di oggi». Le domande del quiz sono nella lista `const Q=[ … ]`: per ogni domanda `src` è l’etichetta, `q` la domanda, `o` le tre risposte, `a` la posizione di quella giusta (0, 1 o 2) e `w` la spiegazione.

**L’audio delle storie** non c’è ancora. Quando ci saranno i file MP3, basta aggiungerli alla cartella e sostituire nel codice il riquadro «La storia del giorno» con un lettore audio.

## Le scelte fatte e le alternative

Per ogni scelta sono elencate tutte le opzioni considerate. Quella scelta è segnata con ✅.

### Dove pubblicare la pagina
- ✅ **GitHub Pages**, per togliere la barra e l’avviso che claude.ai aggiunge alle pagine pubbliche e avere un indirizzo più corto.
- Pagina con link condivisibile su claude.ai. È stata la prima pubblicazione: comoda da aggiornare, ma con la barra di claude.ai in alto.
- WordPress su un sito della parrocchia. Scartata: non viene usato WordPress.

### L’indirizzo della pagina
- ✅ **Uno spazio GitHub dedicato, `san-francesco-nicosia`, con il repository `Novena-2026`**: indirizzo `https://san-francesco-nicosia.github.io/Novena-2026/`. Il nome richiama la chiesa e non dipende dall’account personale di nessuno.
- Il repository sull’account personale (`ludoberi.github.io/novena-natale-2026`), eventualmente rinominato in `novena` per accorciarlo. Più rapido da preparare, ma legato a un account personale.
- Un dominio proprio (per esempio un indirizzo della parrocchia). Indirizzo più corto, ma costa e va rinnovato ogni anno.
- Un accorciatore come Bitly. Scartato perché la versione gratuita può mostrare pubblicità prima di aprire la pagina.

### L’immagine dell’anteprima del link
- ✅ **L’intestazione della pagina** (logo, «Fa’ come Dio, diventa uomo!», sottotitolo e date), fornita come `anteprima.jpg`. È quasi quadrata: WhatsApp la mostra bene, Facebook la ritaglia un po’ ai lati.
- Un’immagine 1200×630 preparata apposta, con la grotta, il logo e il titolo. È il formato consigliato da Facebook e non viene ritagliata, ma andava creata da zero.

### Quando si aprono i giorni
- ✅ **All’ora della novena in chiesa di ciascun giorno** (vedi la tabella sopra), secondo il volantino.
- Ogni giorno alle 19:30. Seconda versione, prima che arrivassero gli orari definitivi.
- A mezzanotte («ogni mattina»). Prima versione.
- Tutti visibili da subito. Permette di prepararsi, ma toglie l’attesa.

### La presentazione
- ✅ **Testo scritto da Ludovica**, intitolato «La Novena», seguito dalla sezione «Ci incontriamo» con giorni, orari e chiese.
- Prima versione scritta da Claude, con «Ascolta, Prega, Vivi».

### La Parola
- ✅ **Testo completo, come nel sussidio.**
- Solo un versetto con il riferimento. Più leggero da leggere sul telefono.

### Il segno e l’impegno
- ✅ **Un solo riquadro, «Un piccolo impegno»**, con l’impegno «A casa» del sussidio dei giovani, in un riquadro compatto.
- Due riquadri separati, «Il segno» (il gesto in chiesa con la pietra) e «A casa». Era la prima versione.

### La preghiera
- ✅ **Frasi complete, una per riga, riviste da Ludovica giorno per giorno** («Vieni, Signore Gesù, e aiutaci a dare dignità a ogni uomo.»). Si leggono bene anche da soli o in famiglia.
- Le invocazioni del sussidio unite a «Vieni, Signore Gesù, a…», con alcune correzioni grammaticali. Versione precedente.
- Forma litanica («Vieni, Signore Gesù, a…» seguito dall’elenco). Ha bisogno di qualcuno che guida e di altri che rispondono.
- Una preghiera in prosa scritta da zero. Scartata perché si sarebbe allontanata dal sussidio.

### I titoli dei giorni
- ✅ **Titoli e sottotitoli del sussidio dei giovani, con alcune modifiche di Ludovica**: II giorno «La forza nella debolezza» / «Forti insieme a Gesù»; III giorno «Un cuore che sa amare» / «Quanto siamo preziosi per Dio»; VIII giorno «Che meraviglia!».
- I titoli del sussidio senza modifiche.

### La "Magnifica Humanitas"
- ✅ **Sempre visibile**, come citazione con la linea dorata, e scritta **tra virgolette** in tutta la pagina.
- Nascosta, visibile solo con un clic. Era la prima versione.
- Titolo in corsivo invece che tra virgolette. Versione precedente.

### La grotta in alto
- ✅ **Grotta stilizzata e moderna disegnata da zero**, con pietre grigie, la pietra di Gesù dorata in cima, la stella, e dentro solo **Maria, Gesù e Giuseppe**.
- Arco a spicchi, come la chiave di volta di un arco vero. Prima versione.
- Pietre azzurre disegnate come quelle del sussidio dei ragazzi, con un cuore per Gesù.
- L’illustrazione del sussidio dei ragazzi, prima in trasparenza, poi sfocata, poi con le pietre grigie, che si colorava pietra dopo pietra. Scartata anche perché sulle pietre c’erano i nomi del sussidio dei ragazzi, diversi da quelli dei giorni.
- Una versione realistica generata con l’intelligenza artificiale (per esempio con Canva). Scartata: risultato poco controllabile e scritte di solito sbagliate.
- Personaggi: la Santa Famiglia con due bambini. Scartata, sono rimasti solo Maria, Gesù e Giuseppe.
- Pietra di Gesù: ✅ **pietra dorata**. In alternativa c’era il cuore dorato, come nel sussidio dei ragazzi.

### I nomi sulle pietre
- ✅ **Tutte e due le parole**: quella del sussidio dei giovani e, sotto, quella dei ragazzi quando è diversa, in un’etichetta gialla come il riquadro «Per i ragazzi».
- La parola dei ragazzi in corsivo grigio. Versione precedente.
- Solo le parole dei giovani (Fragilità, Ricomporre, Custodia, Comunione, Meraviglia).
- Solo le parole dei ragazzi (Fiducia, Perdono, Cura, Unità, Stupore).

### L’intestazione di ogni giorno
- ✅ **Data, piccola pietra con la parola chiave, titolo grande, sottotitolo.**
- Parola chiave grande come titolo, poi data e sottotitolo. Prima versione.
- Parola chiave in un’etichetta gialla in stile fumetto.
- Parola chiave piccola in grigio sopra il titolo.

### Il titolo della pagina
- ✅ **«Fa’ come Dio, diventa uomo!»**, con sotto «Novena di Natale 2026 con riferimenti all’Enciclica "Magnifica Humanitas" di Papa Leone XIV».
- «In Gesù Cristo magnifica umanità siamo», il titolo del sussidio dei giovani. Era il titolo iniziale.
- Altre proposte considerate: «In Gesù Cristo, una meravigliosa umanità»; «Gesù si fa uomo, noi diventiamo più umani»; «Una pietra al giorno, fino a Gesù»; «Costruiamo insieme la grotta di Betlemme»; «Il Natale che bussa alla tua porta»; «Nove sere per fare spazio a Gesù».

### La sezione dei ragazzi
- Nome: ✅ **«Per i ragazzi»**. Prima era «Per i bambini».
- Età: ✅ **fino a 10 anni**.
- Stile: ✅ **fumetto, ispirato al linguaggio dell’iniziativa ACR 2026-2027 «Wow, che tratto!»**, con disegni originali e senza logo né personaggi dell’ACR.
- Intestazione: ✅ **titolo grande del sussidio dei ragazzi, parola chiave in un’etichetta gialla con la frase della pietra, data piccola**.
- Colorare: ✅ **toccando le zone del disegno**. In alternativa c’era il disegno libero con il dito, scomodo su uno schermo piccolo.
- Il gesto: ✅ **quello del sussidio dei ragazzi** («Impegno per casa»), in grassetto ed evidenziato. Prima era un gesto scritto apposta.
- Quiz: ✅ **6 domande, 3 sui testi e 3 sugli atteggiamenti**. In alternativa solo domande sui testi, oppure solo sugli atteggiamenti.
- Punti: ✅ **10 al primo tentativo, 5 al secondo, punteggio personale salvato sul telefono**. Una classifica tra ragazzi è stata scartata: avrebbe richiesto dati condivisi e la gestione dei nomi di minori.
- Traguardo finale (un attestato con il punteggio il 24): proposto, non scelto.

### Il Vangelo nella sezione dei ragazzi
- ✅ **Dal 16 al 23 il Vangelo della messa del giorno; il 24 lo stesso brano della pagina dei giovani** (Lc 2,8-12), con un riassunto semplice.
- Il Vangelo della messa del mattino anche il 24 (Lc 1,67-79). Versione precedente: la novena del 24 è alle 23:30, prima della messa della notte.
- La stessa Parola del sussidio per tutti i giorni, come nel sussidio dei ragazzi.
- Aggiungere il Vangelo del giorno anche nella pagina dei giovani.

### Le date
- ✅ **Giorno della settimana con l’iniziale maiuscola** («Mercoledì 16 dicembre»), in tutta la pagina.
- Minuscola, come vorrebbe l’uso italiano dentro una frase.

### Commenti dei lettori
- Non inseriti. Uno spazio commenti dentro la pagina su claude.ai non funziona per chi non ha un account Claude. Alternative proposte e non ancora scelte: un modulo esterno (per esempio Microsoft Forms) con un pulsante «Lascia un pensiero»; un pulsante verso il WhatsApp della parrocchia; alcuni pensieri scelti pubblicati il giorno dopo.

### Musica di sottofondo
Quando parte:
- ✅ **Al primo tocco sulla pagina**, con un pulsante tondo in basso a sinistra per spegnerla e riaccenderla.
- Solo con un pulsante «Ascolta la musica», senza partenza al tocco.
- Con un riquadro all’apertura: «Entra con la musica» oppure «Entra senza musica».
- Partenza davvero automatica all’apertura del link: non possibile, perché telefoni e browser la bloccano.

Quali brani:
- ✅ **«Dal tronco di Jesse» e «Astro del ciel», uno dopo l’altro, in ciclo**.
- «Dal tronco di Jesse» dal 16 al 23 e «Astro del ciel» la sera del 24.
- Un solo brano in ciclo.

Volume:
- ✅ **40%**, come sottofondo mentre si legge e si prega (scelta provvisoria, da confermare).
- Volume pieno, come nel file originale.

Da dove vengono le basi:
- ✅ **Per ora le due basi ricevute**, che sono pubblicate da altri (quella di «Astro del ciel» viene da un canale di karaoke). Mettendole su una pagina pubblica vengono ridistribuite: vanno sostituite appena possibile.
- Una registrazione fatta dalla comunità (per esempio il coro). È la soluzione prevista per i prossimi giorni.
- Un brano con licenza libera.

Pulsante per tornare su:
- ✅ **Aggiunto**, tondo e piccolo, in basso a destra, come quello della musica.

### Coinvolgere chi è a casa (idee proposte)
- Il link portato di persona dai giovani, con due righe proprie.
- Un kit per le famiglie con il QR code.
- La storia del giorno raccontata con le voci della comunità.
- Un canale WhatsApp per il contenuto del giorno e gli Stati dei giovani per rilanciarlo.

## Fonti dei testi

- **Parola, brani della "Magnifica Humanitas" e impegni dei giorni**: sussidio dei giovani «In Gesù Cristo magnifica umanità siamo».
- **Titoli e sottotitoli**: sussidio dei giovani, con le modifiche di Ludovica indicate sopra.
- **Preghiere**: invocazioni del sussidio dei giovani, riviste e riscritte da Ludovica.
- **Presentazione**: scritta da Ludovica.
- **Titoli, frasi delle pietre, parole e gesti della sezione ragazzi**: sussidio dei ragazzi «In Gesù Cristo, una meravigliosa umanità».
- **Vangeli** (sezione ragazzi), controllati sul calendario liturgico 2026:

| Data | Vangelo |
|---|---|
| Mer 16 dicembre | Lc 7,19-23 (mercoledì della III settimana di Avvento) |
| Gio 17 dicembre | Mt 1,1-17 |
| Ven 18 dicembre | Mt 1,18-24 |
| Sab 19 dicembre | Lc 1,5-25 |
| Dom 20 dicembre | Lc 1,26-38 (IV domenica di Avvento, anno B) |
| Lun 21 dicembre | Lc 1,39-45 |
| Mar 22 dicembre | Lc 1,46-56 |
| Mer 23 dicembre | Lc 1,57-66 |
| Gio 24 dicembre | Lc 2,8-12 (lo stesso brano della pagina dei giovani) |

**Testi scritti da Claude per questa pagina**, da far rileggere al parroco:
- le storie della sezione ragazzi;
- i riassunti dei Vangeli;
- le 54 domande del quiz con le spiegazioni;
- la frase della pietra del 24 nella sezione ragazzi («È la pietra più importante: tiene insieme tutte le altre, come tiene insieme anche la nostra vita»), che sostituisce «È la nostra pietra d’angolo».

## Cose ancora aperte

- **Audio delle storie**: da registrare e inserire.
- **Frase dei ragazzi del 23**: la frase del sussidio è un’istruzione («lasciamo libero il posto al centro dell’arco»).
- **Anteprima**: decidere se togliere la tendina `#anteprima` dalla versione pubblica.
- **Musica**: sostituire le due basi con una registrazione della comunità; confermare il volume.

## Diritti

Il codice della pagina e i disegni (grotta e vignette) sono stati realizzati per questo progetto.

I testi dei sussidi appartengono alla Conferenza Episcopale Pugliese. I testi biblici sono tratti dai sussidi. Il testo della "Magnifica Humanitas" appartiene alla Santa Sede. Il logo appartiene all’Unità pastorale SS. Salvatore - S. Paolo. Le basi musicali nella cartella `musica` non sono state realizzate per questo progetto e appartengono a chi le ha registrate.

Per questo il repository non ha una licenza libera: prima di riusare i testi altrove, chiedere il permesso a chi ne detiene i diritti.
