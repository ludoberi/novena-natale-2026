# Novena di Natale 2026: «Fa’ come Dio, diventa uomo!»

Pagina web della Novena di Natale 2026 dell’Unità pastorale SS. Salvatore - S. Paolo di Nicosia. La novena si tiene dal 16 al 24 dicembre 2026, ogni sera alle 19:30, nella chiesa di San Francesco di Paola. La pagina permette di viverla anche a casa: ogni sera, alla stessa ora, si apre il giorno nuovo.

Pagina pubblicata: https://claude.ai/artifact/F3WetnDCxzugXVg9naHkgf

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

Entrambi accompagnano i nove giorni con brani della *Magnifica Humanitas*, la prima enciclica di papa Leone XIV, sulla custodia della persona umana.

Il segno della novena è una **grotta fatta di pietre**. Ogni sera si posa una pietra, e ogni pietra è un atteggiamento che Gesù ci insegna facendosi uomo: umiltà, fiducia, ascolto e così via. Il 24 dicembre si posa in cima la pietra di Gesù e la grotta è completa.

La pagina porta questo segno nelle case. In chiesa si posa la pietra, e nello stesso momento, alle 19:30, sulla pagina si colora la stessa pietra.

## Cosa trova chi apre la pagina

**In alto**
- Logo e nome dell’Unità pastorale.
- Titolo «Fa’ come Dio, diventa uomo!» e riferimento alla *Magnifica Humanitas*.
- Date, ora e luogo della novena.
- **La grotta**: nove pietre grigie con la data e la parola del giorno. Quando la parola dei due sussidi è diversa, sotto c’è anche quella dei ragazzi in corsivo (per esempio *Fragilità* e *Fiducia*). In cima c’è la pietra di Gesù, sopra la stella, dentro Maria, Giuseppe e Gesù nella mangiatoia.
- **Presentazione** della novena.

**Ogni giorno**, toccando la sua pietra:
1. la data («I giorno - Mercoledì 16 dicembre»);
2. una piccola pietra con la parola chiave;
3. il titolo grande e il sottotitolo del sussidio dei giovani;
4. lo spazio per **l’audio** di una storia della comunità (per ora vuoto);
5. **la Parola** del giorno, per intero;
6. il brano della **Magnifica Humanitas**, sempre visibile;
7. **la preghiera**: tre invocazioni «Vieni, Signore Gesù…» e il Padre nostro;
8. **un piccolo impegno** da vivere in casa;
9. il riquadro **Per i ragazzi** (vedi sotto);
10. il pulsante **Condividi su WhatsApp**, che manda il link diretto a quel giorno.

**Per i ragazzi** (pensato fino ai 10 anni circa), dentro ogni giorno:
- il titolo e la frase della pietra dal sussidio dei ragazzi, con la parola chiave evidenziata;
- una **vignetta da colorare** toccando il disegno, con una nuvoletta in cui scrivere;
- la storia di oggi e **il gesto** del sussidio dei ragazzi, evidenziato;
- un riassunto semplice del **Vangelo del giorno**;
- un **quiz a punti** di 6 domande: 3 sui testi del giorno e 3 su come comportarsi. I punti si sommano giorno dopo giorno.

## I file del progetto

| File | Cosa contiene |
|---|---|
| `index.html` | La pagina principale: grotta, presentazione, i nove giorni con tutti i testi. |
| `bambini-16.html` … `bambini-24.html` | La sezione «Per i ragazzi» di ogni giorno: vignetta, gesto, Vangelo, quiz. Si apre dentro la pagina principale. |
| `grotta-stilizzata.html` | La grotta da sola, con un cursore che simula le sere dal 16 al 24 e un pulsante che mostra tutta la novena in pochi secondi. Serve per presentarla, per esempio proiettata in chiesa. |
| `README.md` | Questo documento. |
| `.gitignore` | Esclude dal repository i file di sistema (per esempio `.DS_Store`). |

Non ci sono immagini separate: la grotta e le vignette sono disegnate direttamente nel codice, e il logo è incluso dentro `index.html`. I caratteri (Lora, Source Sans 3, Bangers, Comic Neue) vengono caricati da Google Fonts.

## Come funziona

### L’apertura dei giorni alle 19:30
Ogni giorno si apre **alle 19:30 della sua data**, insieme alla novena in chiesa. Prima del 16 dicembre la pagina mostra un conto alla rovescia e il calendario dei nove temi. Se qualcuno tocca una pietra ancora chiusa, compare un messaggio con il giorno e l’ora in cui si aprirà. Se la pagina è aperta alle 19:30, la pietra nuova si apre da sola.

L’ora è quella del telefono di chi legge. Chi cambia l’ora a mano può aprire prima i giorni: per una novena è un limite accettabile.

### L’anteprima per gli organizzatori
Aggiungendo `#anteprima` alla fine del link compare una tendina che simula le date e permette di vedere tutti i giorni in anticipo. Con la pagina pubblica, chiunque abbia questo link può usarla.

### Colori, punti e salvataggi
I colori delle vignette e i punti del quiz restano salvati **nel browser del telefono** di chi gioca, non su un server. Quindi:
- se il ragazzo usa sempre lo stesso telefono, i punti si sommano per tutta la novena;
- con telefoni diversi i punti restano divisi;
- cancellando i dati del browser o usando la navigazione in incognito si perdono.

Non c’è una classifica tra ragazzi e non si raccolgono nomi o dati personali.

### Il link del pulsante WhatsApp
Il pulsante usa l’indirizzo della pagina stessa quando è pubblicata su GitHub Pages o su un altro sito, altrimenti quello di claude.ai.

## Come pubblicarla su GitHub Pages

GitHub Pages dà alla pagina un indirizzo più corto, del tipo `nomeutente.github.io/novena-natale-2026`, comodo da condividere e da mettere in un QR code.

1. Crea su GitHub un repository nuovo, per esempio `novena-natale-2026`, **pubblico** (GitHub Pages gratuito funziona con i repository pubblici).
2. Carica tutti i file di questa cartella nella radice del repository.
3. Vai in **Settings → Pages**.
4. In «Build and deployment» scegli **Deploy from a branch**, poi il ramo `main` e la cartella `/ (root)`, e salva.
5. Dopo uno o due minuti la pagina è online all’indirizzo indicato in quella schermata.

Per provarla sul computer senza pubblicarla: apri un terminale nella cartella e scrivi `python3 -m http.server`, poi apri `http://localhost:8000` nel browser. Aprendo direttamente `index.html` con un doppio clic la sezione dei ragazzi potrebbe non caricarsi.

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
| `mh`, `m` | Numero e testo della *Magnifica Humanitas* |
| `l` | Le tre invocazioni della preghiera, già scritte per intero |
| `c` | Il piccolo impegno |

**La parola dei ragazzi sulle pietre** è nella lista `const KN={ … }` di `index.html`.

**La sezione dei ragazzi** è in `bambini-NN.html`. I testi si trovano nell’intestazione (titolo e frase della pietra), nel riquadro «La storia di oggi» e nel riquadro «Il Vangelo di oggi». Le domande del quiz sono nella lista `const Q=[ … ]`: per ogni domanda `src` è l’etichetta, `q` la domanda, `o` le tre risposte, `a` la posizione di quella giusta (0, 1 o 2) e `w` la spiegazione.

**L’audio delle storie** non c’è ancora. Quando ci saranno i file MP3, basta aggiungerli alla cartella e sostituire nel codice il riquadro «La storia del giorno» con un lettore audio.

## Le scelte fatte e le alternative

Per ogni scelta sono elencate tutte le opzioni considerate. Quella scelta è in **grassetto** e segnata con ✅.

### Dove pubblicare la pagina
- ✅ **Pagina con link condivisibile su claude.ai.** Pronta subito, si aggiorna in un attimo.
- WordPress su un sito della parrocchia. Scartata: non viene usato WordPress.
- GitHub Pages. Possibile in futuro con questo repository: dà un indirizzo più corto e non dipende da claude.ai.

### Come si aprono i giorni
- ✅ **Uno alla volta, alle 19:30 di ogni giorno**, insieme alla novena in chiesa.
- Uno alla volta a mezzanotte (o «ogni mattina»). Era la prima versione, poi cambiata per allinearla alla chiesa.
- Tutti visibili da subito. Permette di prepararsi, ma toglie l’attesa.

### La Parola
- ✅ **Testo completo, come nel sussidio.**
- Solo un versetto con il riferimento. Più leggero da leggere sul telefono.

### Il segno e l’impegno
- ✅ **Un solo riquadro, «Un piccolo impegno»**, con l’impegno «A casa» del sussidio dei giovani.
- Due riquadri separati, «Il segno» (il gesto in chiesa con la pietra) e «A casa». Era la prima versione.

### La preghiera
- ✅ **Frasi complete, una per riga** («Vieni, Signore Gesù, a ridarci dignità filiale.»), scritte per intero nel codice. Si leggono bene anche da soli o in famiglia, e le parole restano quelle che si dicono in chiesa. Nell’unire «Vieni, Signore Gesù, a…» alle invocazioni sono stati corretti alcuni errori («ad amare», «e aiutaci a…»).
- Forma litanica («Vieni, Signore Gesù, a…» seguito dall’elenco). Ha bisogno di qualcuno che guida e di altri che rispondono.
- Una preghiera in prosa scritta da zero. Scartata perché si sarebbe allontanata dal sussidio.

### La *Magnifica Humanitas*
- ✅ **Sempre visibile**, come citazione con la linea dorata.
- Nascosta, visibile solo con un clic. Era la prima versione.

### La grotta in alto
- ✅ **Grotta stilizzata e moderna disegnata da zero**, con pietre grigie, la pietra di Gesù dorata in cima, la stella, e dentro solo **Maria, Gesù e Giuseppe**.
- Arco a spicchi, come la chiave di volta di un arco vero. Prima versione.
- Pietre azzurre disegnate come quelle del sussidio dei ragazzi, con un cuore per Gesù.
- L’illustrazione del sussidio dei ragazzi, prima in trasparenza, poi sfocata, poi con le pietre grigie, che si colorava pietra dopo pietra. Scartata anche perché sulle pietre c’erano i nomi del sussidio dei ragazzi, diversi da quelli dei giorni.
- Una versione realistica generata con l’intelligenza artificiale (per esempio con Canva). Scartata: risultato poco controllabile e scritte di solito sbagliate.
- Personaggi: la Santa Famiglia con due bambini. Scartata, sono rimasti solo Maria, Gesù e Giuseppe.
- Pietra di Gesù: ✅ **pietra dorata**. In alternativa c’era il cuore dorato, come nel sussidio dei ragazzi.

### I nomi sulle pietre
- ✅ **Tutte e due le parole**: quella del sussidio dei giovani e, sotto in corsivo, quella dei ragazzi quando è diversa.
- Solo le parole dei giovani (Fragilità, Ricomporre, Custodia, Comunione, Meraviglia).
- Solo le parole dei ragazzi (Fiducia, Perdono, Cura, Unità, Stupore).

### L’intestazione di ogni giorno
- ✅ **Data, piccola pietra con la parola chiave, titolo grande, sottotitolo.**
- Parola chiave grande come titolo, poi data e sottotitolo. Prima versione.
- Parola chiave in un’etichetta gialla in stile fumetto.
- Parola chiave piccola in grigio sopra il titolo.

### Il titolo della pagina
- ✅ **«Fa’ come Dio, diventa uomo!»**, con sotto «Novena di Natale 2026, con riferimenti alla *Magnifica Humanitas* di papa Leone XIV».
- «In Gesù Cristo magnifica umanità siamo», il titolo del sussidio dei giovani. Era il titolo iniziale.
- Altre proposte considerate: «In Gesù Cristo, una meravigliosa umanità»; «Gesù si fa uomo, noi diventiamo più umani»; «Una pietra al giorno, fino a Gesù»; «Costruiamo insieme la grotta di Betlemme»; «Il Natale che bussa alla tua porta»; «Nove sere per fare spazio a Gesù».

### La sezione dei ragazzi
- Nome: ✅ **«Per i ragazzi»**. Prima era «Per i bambini».
- Età: ✅ **fino a 10 anni**.
- Stile: ✅ **fumetto, ispirato al linguaggio dell’iniziativa ACR 2026-2027 «Wow, che tratto!»**, con disegni originali e senza logo né personaggi dell’ACR.
- Colorare: ✅ **toccando le zone del disegno**. In alternativa c’era il disegno libero con il dito, scomodo su uno schermo piccolo.
- Il gesto: ✅ **quello del sussidio dei ragazzi** («Impegno per casa»), in grassetto ed evidenziato. Prima era un gesto scritto apposta.
- Quiz: ✅ **6 domande, 3 sui testi e 3 sugli atteggiamenti**. In alternativa solo domande sui testi, oppure solo sugli atteggiamenti.
- Punti: ✅ **10 al primo tentativo, 5 al secondo, punteggio personale salvato sul telefono**. Una classifica tra ragazzi è stata scartata: avrebbe richiesto dati condivisi e la gestione dei nomi di minori.
- Traguardo finale (un attestato con il punteggio il 24): proposto, non scelto.
- Vangelo del giorno: ✅ **un riassunto semplice**, perché si possa rispondere anche senza essere stati a messa.

### Le date
- ✅ **Giorno della settimana con l’iniziale maiuscola** («Mercoledì 16 dicembre»), in tutta la pagina.
- Minuscola, come vorrebbe l’uso italiano dentro una frase.

### Commenti dei lettori
- Non inseriti. Uno spazio commenti dentro la pagina non funziona per chi non ha un account Claude. Alternative proposte e non ancora scelte: un modulo esterno (per esempio Microsoft Forms) con un pulsante «Lascia un pensiero»; un pulsante verso il WhatsApp della parrocchia; alcuni pensieri scelti pubblicati il giorno dopo.

### Musica di sottofondo
- Non inserita. La partenza davvero automatica è bloccata da telefoni e browser: al massimo la musica può partire al primo tocco, con un pulsante per fermarla. Non si può usare l’audio di un video di YouTube, perché la registrazione è protetta. Strade possibili: una registrazione strumentale fatta dalla comunità, un brano con licenza libera, oppure un canto tradizionale antico registrato da voi.

### Coinvolgere chi è a casa (idee proposte)
- Il link portato di persona dai giovani, con due righe proprie.
- Un kit per le famiglie con il QR code.
- La storia del giorno raccontata con le voci della comunità.
- Un canale WhatsApp per il contenuto del giorno e gli Stati dei giovani per rilanciarlo.

## Fonti dei testi

- **Parola, titoli, sottotitoli, brani della *Magnifica Humanitas*, invocazioni e impegni dei giorni**: sussidio dei giovani «In Gesù Cristo magnifica umanità siamo».
- **Titoli, frasi delle pietre, parole e gesti della sezione ragazzi**: sussidio dei ragazzi «In Gesù Cristo, una meravigliosa umanità».
- **Vangeli del giorno** (sezione ragazzi), controllati sul calendario liturgico 2026:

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
| Gio 24 dicembre | Lc 1,67-79 (messa del mattino) |

**Testi scritti per questa pagina** e da far rileggere al parroco:
- le storie della sezione ragazzi;
- i riassunti dei Vangeli;
- le 54 domande del quiz con le spiegazioni;
- la prima parte della presentazione.

## Cose ancora aperte

- **Audio delle storie**: da registrare e inserire.
- **Vangelo del 24**: se alle 19:30 si celebra la messa della Vigilia di Natale, il Vangelo è diverso da quello del mattino.
- **Frasi dei ragazzi del 23 e del 24**: il 23 la frase del sussidio è un’istruzione («lasciamo libero il posto al centro dell’arco»); il 24 è stato usato il sottotitolo «è la nostra pietra d’angolo».
- **Anteprima**: decidere se togliere la tendina `#anteprima` dalla versione pubblica.
- **Presentazione**: nell’ultimo paragrafo «un bel esercizio» andrebbe scritto «un bell’esercizio», e «che possiamo dedicarci» andrebbe scritto «a cui possiamo dedicarci».

## Diritti

Il codice della pagina e i disegni (grotta e vignette) sono stati realizzati per questo progetto.

I testi dei sussidi appartengono alla Conferenza Episcopale Pugliese. I testi biblici sono tratti dai sussidi. Il testo della *Magnifica Humanitas* appartiene alla Santa Sede. Il logo appartiene all’Unità pastorale SS. Salvatore - S. Paolo.

Per questo il repository non ha una licenza libera: prima di riusare i testi altrove, chiedere il permesso a chi ne detiene i diritti.
