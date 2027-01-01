# Visita Autoguidata e Audioguida — Cimitero Monumentale di Bonaria (Cagliari)

> 🎧 **Ascolta subito l'audioguida dal browser o smartphone (GitHub Pages):** [https://tepepaz.github.io/audioguida-cimitero-bonaria/](https://tepepaz.github.io/audioguida-cimitero-bonaria/)

> **Un museo a cielo aperto tra mare, pietra calcarea e memoria.**
> Questo documento analizza il portale ufficiale del Cimitero Monumentale di Bonaria e propone un **percorso autoguidato ad anello in 12 tracce audio** (~1,1 km, 95–110 minuti), calibrato sulle coordinate GPS reali delle sepolture e arricchito con ricerche storiche, artistiche e aggiornamenti recenti (fino al 2024–2026) assenti sul sito originale.

---

## Mappa Interattiva Leaflet, Percorsi BRouter & GPS Live

La web-app pubblicata su **GitHub Pages** ([tepepaz.github.io/audioguida-cimitero-bonaria](https://tepepaz.github.io/audioguida-cimitero-bonaria/)) integra una **mappa interattiva Leaflet** (OpenStreetMap / Satellite / Mappa Chiara) con **posizionamento GPS in tempo reale**, **rilevamento automatico della tappa più vicina**, **profilo altimetrico**, **export GPX**, tutti i **55 monumenti ufficiali** cliccabili (più i *Proiettili in pietra* del 1324, il *Cubicolo di Giona* e la Cappella D'Arcais di *Gigi Riva*) e **3 percorsi calcolati con [BRouter](https://brouter.de/)** con partenza e rientro dal varco reale su **Viale Bonaria** (`39.209771, 9.124120`):

| Percorso (BRouter) | Distanza | Dislivello | Sovrapposizioni | Monumenti entro 22 m | Profilo BRouter |
| :--- | :-: | :-: | :-: | :-: | :-: |
| **1. Anello Audioguida (12 Tracce)** | **1.178 m** | **+40 m** | **0 m interni** *(1,6% solo varco)* | **39 / 55** | `hiking-beta` |
| **2. Gran Tour «Vedi Tutto»** | **1.769 m** | **+43 m** | **0 m interni** *(1,1% solo varco)* | **51 / 55** | `hiking-beta` |
| **3. Accessibile (Senza Scalinate)** | **830 m** | **+3 m** | **9,0%** | **34 / 55** | `trekking` |

I tracciati GeoJSON pre-calcolati con BRouter e il catalogo completo dei monumenti sono disponibili in [`data/routes_brouter.json`](data/routes_brouter.json) e [`data/monuments_55.json`](data/monuments_55.json); direttamente dall'app è inoltre possibile ricalcolare i percorsi live tramite BRouter o scaricare il file `.gpx`.

---

## 1. Analisi del Sito `cimiterobonaria.it`

Il sito ufficiale ([cimiterobonaria.it](https://www.cimiterobonaria.it/)) è un progetto di valorizzazione digitale del **Comune di Cagliari** (ideato da Nicola Atzori in collaborazione con *Audio Cultura*, piattaforma *JanasMemory*, con testi scientifici firmati dall'archeologo e storico **Mauro Dadea**).

### Struttura e punti di forza
* **Quadro storico (`/cimitero-di-bonaria/`):** ricostruisce con chiarezza la genesi del camposanto dall'epidemia del 1816 e dall'editto napoleonico di Saint-Cloud (1804) fino al progetto del capitano del Genio Militare **Luigi Damiano** (1828), alla benedizione dell'arcivescovo Nicolò Navoni (28 dicembre 1828), alla prima sepoltura (1° gennaio 1829), agli ampliamenti di **Gaetano Cima** (i *Gradoni Cima*), alla chiusura alle nuove concessioni ordinarie (1968) e al riconoscimento ministeriale di **Cimitero Monumentale** (marzo 2011).
* **Database di 55 schede (`/schede/`, ID `b00001`–`b00055`):** ciascuna scheda contiene una biografia dettagliata e filologicamente accurata (con trascrizioni epigrafiche latine e italiane), traduzioni in inglese e spagnolo, galleria fotografica, **coordinate GPS esatte** della sepoltura e collegamento ai QR-code / tag NFC presenti fisicamente nel cimitero.
* **Informazioni di servizio (`/servizi/`):** riporta indirizzo, recapito telefonico, linee bus CTM e calendario di apertura (aggiornato fino alle aperture straordinarie di Ognissanti 2026).

### Limiti individuati e integrazioni della nostra ricerca
1. **Assenza di un vero percorso spaziale:** nonostante la sezione si chiami *Percorsi*, le 55 schede sono elencate **esclusivamente in ordine alfabetico** (da *Ara Ciarella* a *Umana*). Un visitatore sul posto che le seguisse in ordine farebbe continui zig-zag in salita e discesa sul colle. La presente guida riorganizza le tappe in un **anello topografico continuo** basato sulle coordinate GPS estratte dal sito.
2. **Stile enciclopedico e sintesi vocale grezza:** il sito affida la lettura a uno script automatico (*ResponsiveVoice*) su testi concepiti per la lettura accademica, lunghi e privi di indicazioni visive o transizioni spaziali. Qui offriamo veri **copioni da audioguida immersiva**, scritti per l'ascolto in movimento.
3. **Mancanza di aggiornamenti post-2017/2018:** il portale non include tappe divenute oggi centrali per la memoria collettiva — prima fra tutte la **tomba di Gigi Riva** nella Cappella D'Arcais (2024) — né alcuni grandi approfondimenti biografici e contestuali (come la misteriosa scomparsa in mare di **Giuseppe Sartorio** nel 1922, il legame con l'antica chiesa demolita di **San Bardilio / Santa Maria de Portu Gruttis** o il raccordo con la sovrastante **Basilica di Nostra Signora di Bonaria** e il parco archeologico del colle).

---

## 2. Informazioni Pratiche per la Visita

| Voce | Dettaglio |
| :--- | :--- |
| **Indirizzo (Ingresso principale)** | **Viale Bonaria** (varco accanto ai *Proiettili in pietra* del 1324, [39.20977, 9.12412](https://www.google.com/maps/search/?api=1&query=39.209771,9.124120), lato Piazza Cimitero / Viale Cimitero; ingresso secondario sul retro da Via Ravenna, lato Basilica di Bonaria) |
| **Orari ordinari** | **Mercoledì, Sabato, Domenica:** 08:00 – 13:00 · **Giovedì:** 14:30 – 17:30 (ora solare) / 14:30 – 18:00 (ora legale) · **Lunedì, Martedì, Venerdì:** Chiuso *(ultimo ingresso 15 minuti prima della chiusura; verificare aperture straordinarie sul sito del Comune o chiamando lo 070 300205)* |
| **Come arrivare (CTM Cagliari)** | Linee bus **5, 6, 7, 30, 31, 5-11, 30-R** (fermate lungo Viale Bonaria / Viale Cimitero) |
| **Lunghezza e durata del percorso** | **~1,1 km** (anello con salita graduale fino alla sommità del colle) · **95–110 minuti** (di cui ~27 minuti di ascolto audio complessivo) |
| **Difficoltà e accessibilità** | **Media** nella parte alta (scalinate dei *Gradoni Cima* e viali in pendenza); **Facile/pianeggiante** nei settori inferiori (*Vecchio Camposanto*, *Campo San Bardilio* e *Campo Palme*). Consigliate scarpe comode e acqua |
| **Luce migliore** | **Mattina presto (08:30–10:30)** per la luce radente sui marmi di Sartorio e Ciusa e per il panorama dalla sommità verso il Golfo degli Angeli |

---

## 3. Mappa Concettuale e Tabella del Percorso

```mermaid
flowchart TD
    T0["0. Ingresso Viale Bonaria<br/>(Proiettili in pietra 1324 e Origini 1829)"]
    T1["1. Efisino Devoto & Cappella Pernis<br/>(Vecchio Camposanto - Muro Ovest)"]
    T2["2. Elisabetta Cappai Arnoux<br/>(La lapide più antica, 1834)"]
    T3["3. Cappella Nurchis: Amina & Jenny<br/>(Margine Sud Vecchio Camposanto)"]
    T4["4. Arcate di Lusso: Todde & Bacaredda<br/>(Campo San Bardilio)"]
    T5["5. Cubicolo di Munazio Ireneo<br/>(Ipogeo paleocristiano, IV sec.)"]
    T6["6. Felice Sanna Manunta<br/>(Angelo di Francesco Ciusa)"]
    T7["7. Francesca Crobu Warzée<br/>(L'ultimo bacio - Viale Carlo Sanna)"]
    T8["8. Gaetano Cima & Gradoni Cima<br/>(Seconda Terrazza)"]
    T9["9. Sommità: Cappella Onnis Devoto<br/>& Edmondo De Magistris"]
    T10["10. Orto delle Palme: Acattolici,<br/>Tarquinio Sini & Gigi Riva"]
    T11["11. Ritorno: Giovanni Spano<br/>& Mario De Candia"]

    T0 --> T1 --> T2 --> T3 --> T4 --> T5 --> T6 --> T7 --> T8 --> T9 --> T10 --> T11 --> T0
```

### Riepilogo Tappe, GPS e Riferimenti

| # | Tappa | Settore | Coordinate GPS (Google Maps) | Scheda Ufficiale | Audio |
| :-: | :--- | :--- | :--- | :--- | :-: |
| **0** | **Ingresso Viale Bonaria e Genesi del Camposanto** | Viale Bonaria (Proiettili in pietra) | [39.20977, 9.12412](https://www.google.com/maps/search/?api=1&query=39.209771,9.124120) | [Storia](https://www.cimiterobonaria.it/cimitero-di-bonaria/) | ~2'15" |
| **1** | **Efisino Devoto e Cappella Pernis** *(G. Sartorio)* | Vecchio Camposanto (Ovest) | [39.21079, 9.12331](https://www.google.com/maps/search/?api=1&query=39.210794,9.123309) | [b00014](https://www.cimiterobonaria.it/scheda/b00014/) · [b00034](https://www.cimiterobonaria.it/scheda/b00034/) | ~2'45" |
| **2** | **Elisabetta Cappai Arnoux** *(1834)* | Vecchio Camposanto (4° Quadr.) | [39.21076, 9.12367](https://www.google.com/maps/search/?api=1&query=39.210758,9.123671) | [b00005](https://www.cimiterobonaria.it/scheda/b00005/) | ~2'00" |
| **3** | **Amina e Jenny Nurchis** *(Celi & Sartorio)* | Vecchio Camposanto (Sud) | [39.21047, 9.12380](https://www.google.com/maps/search/?api=1&query=39.210471,9.123799) | [b00031](https://www.cimiterobonaria.it/scheda/b00031/) · [b00032](https://www.cimiterobonaria.it/scheda/b00032/) | ~2'30" |
| **4** | **Giuseppe Todde e Ottone Bacaredda** | Campo San Bardilio (Arcate di lusso) | [39.21045, 9.12339](https://www.google.com/maps/search/?api=1&query=39.210453,9.123389) | [b00049](https://www.cimiterobonaria.it/scheda/b00049/) · [b00002](https://www.cimiterobonaria.it/scheda/b00002/) | ~2'30" |
| **5** | **Cubicolo di Munazio Ireneo** *(IV sec. d.C.)* | Settore Sud (lato Basilica) | [39.21002, 9.12443](https://www.google.com/maps/search/?api=1&query=39.210016,9.124432) | [b00030](https://www.cimiterobonaria.it/scheda/b00030/) | ~2'15" |
| **6** | **Felice Sanna Manunta** *(Angelo di F. Ciusa)* | Salita versante nord del Colle | [39.21003, 9.12471](https://www.google.com/maps/search/?api=1&query=39.210031,9.124709) | [b00039](https://www.cimiterobonaria.it/scheda/b00039/) | ~2'00" |
| **7** | **Francesca Crobu Warzée** *("L'ultimo bacio")* | Viale Generale Carlo Sanna | [39.21022, 9.12496](https://www.google.com/maps/search/?api=1&query=39.210222,9.124956) | [b00010](https://www.cimiterobonaria.it/scheda/b00010/) · [b00038](https://www.cimiterobonaria.it/scheda/b00038/) | ~2'15" |
| **8** | **Gaetano Cima e i Gradoni Cima** | Seconda Terrazza | [39.21068, 9.12537](https://www.google.com/maps/search/?api=1&query=39.210676,9.125372) | [b00008](https://www.cimiterobonaria.it/scheda/b00008/) | ~2'15" |
| **9** | **Cappella Onnis Devoto e "Don Mondinu"** | Sommità del Colle | [39.21023, 9.12585](https://www.google.com/maps/search/?api=1&query=39.210225,9.125854) | [b00013](https://www.cimiterobonaria.it/scheda/b00013/) · [b00041](https://www.cimiterobonaria.it/scheda/b00041/) | ~2'45" |
| **10** | **Orto delle Palme: Acattolici, Sini e Gigi Riva** | Settore Nord / Campo Palme | [39.21129, 9.12483](https://www.google.com/maps/search/?api=1&query=39.211291,9.124829) | [b00044](https://www.cimiterobonaria.it/scheda/b00044/) · [b00043](https://www.cimiterobonaria.it/scheda/b00043/) *(+ ricerca)* | ~2'45" |
| **11** | **Giovanni Spano e Mario De Candia** | Cappella Centrale e Lato Nord | [39.21076, 9.12477](https://www.google.com/maps/search/?api=1&query=39.210765,9.124765) | [b00046](https://www.cimiterobonaria.it/scheda/b00046/) · [b00028](https://www.cimiterobonaria.it/scheda/b00028/) | ~2'30" |

---

## 4. Il Percorso Autoguidato — Descrizioni Audio Tappa per Tappa

> [!TIP]
> **Come usare le tracce audio:** ogni sezione include le indicazioni di orientamento, il testo narrativo ottimizzato per la lettura ad alta voce (o tramite sintesi vocale / player HTML allegato) e un box di approfondimento che integra il sito ufficiale con dettagli storici e artistici aggiuntivi.

---

### Traccia 0 — Introduzione: Alle porte della città dei silenzi
* **Posizione:** Ingresso principale su Viale Bonaria, accanto ai *Proiettili in pietra* del 1324 ([Apri in Maps](https://www.google.com/maps/search/?api=1&query=39.209771,9.124120))
* **Durata audio stimata:** ~2 minuti e 15 secondi · **Tono:** evocativo, posato, introduttivo

#### 🎧 Descrizione Audio
> Benvenuti al Cimitero Monumentale di Bonaria, uno dei luoghi più intensi, luminosi e sorprendenti di Cagliari. Prima ancora di varcare l'ingresso lungo Viale Bonaria, date uno sguardo proprio accanto al cancello: noterete alcune caratteristiche sfere di pietra. Sono antichi **proiettili in pietra** scagliati dalle truppe aragonesi dell'Infante Alfonso durante il celebre assedio ai Pisani del 1324, quando l'esercito si accampò sul colle di Bonaria per bombardare Castello e Villanova.
>
> Fermatevi un istante ad ascoltare il contrasto intorno a voi: alle vostre spalle scorre Viale Bonaria; davanti a voi si arrampica sulla pietra calcarea bianca un giardino di cipressi, palme, marmi e memorie che custodisce più di due millenni di storia. Proprio nell'area verso Piazza Cimitero, fino ai primi decenni del Novecento, sorgeva una chiesetta romanico-pisana del XII secolo: Santa Maria de Portu Gruttis, nota ai cagliaritani come San Bardilio. Quel nome medievale — *Portu Gruttis*, "il porto delle grotte" — era un indizio prezioso: questo colle era traforato da centinaia di camere funerarie puniche, romane e paleocristiane, come i cubicoli che vedrete a pochi passi da questo stesso ingresso.
>
> Quando nel 1816 una terribile epidemia colpì una Cagliari di appena dodicimila abitanti, uccidendo quasi seicento persone in quattro mesi, l'antica usanza di seppellire i morti nelle chiese cittadine divenne insostenibile. Sull'onda dell'editto napoleonico di Saint-Cloud, il progetto del nuovo camposanto fu affidato al capitano del Genio Militare Luigi Damiano: una pianta regolare divisa in quattro grandi quadrati. Il 28 dicembre 1828 l'arcivescovo Nicolò Navoni benedisse il recinto; quattro giorni dopo, il 1° gennaio 1829, vi fu sepolto il primo defunto, il commerciante Lorenzo Basciu.
>
> Da allora il cimitero non smise di crescere, scalando il colle fino al 1968, quando fu chiuso alle nuove concessioni ordinarie, per poi diventare ufficialmente Cimitero Monumentale nel 2011. Oggi compiremo un anello ottimizzato sui viali reali senza ripassare sugli stessi sentieri: incontreremo gli ipogei paleocristiani, i capolavori di Giuseppe Sartorio e Francesco Ciusa, i celebri Gradoni di Gaetano Cima fino al panorama sulla città, l'Orto delle Palme e le tombe di grandi cagliaritani, antichi e contemporanei. Mettetevi comodi, rallentate il passo e varcate la soglia: il viaggio comincia.

---

### Traccia 1 — Efisino Devoto e la Cappella Pernis: l'universo di Giuseppe Sartorio
* **Posizione:** Muro di cinta occidentale del Vecchio Camposanto, subito a destra e a sinistra lungo la cortina d'ingresso
* **Coordinate:** Efisino Devoto [39.21079, 9.12331](https://www.google.com/maps/search/?api=1&query=39.210794,9.123309) · Cappella Pernis [39.21115, 9.12334](https://www.google.com/maps/search/?api=1&query=39.211148,9.123344)
* **Come arrivare:** Entrati dal cancello principale, costeggiate il muro occidentale del Vecchio Camposanto: a una quindicina di metri troverete la Cappella della famiglia Devoto e, poco più a nord (circa 40 metri), la scenografica Cappella Pernis.
* **Durata audio stimata:** ~2 minuti e 45 secondi

#### 🎧 Descrizione Audio
> Pochi passi oltre l'ingresso e siamo già faccia a faccia con il vero protagonista artistico di Bonaria: Giuseppe Sartorio, scultore piemontese nato in Valsesia nel 1854, che i giornali dell'epoca ribattezzarono "il Michelangelo dei morti". Arrivò in Sardegna nel 1885 per inaugurare il monumento a Quintino Sella a Iglesias e rimase folgorato dall'isola — e l'isola da lui. Aprì bottega a Cagliari, in via Sassari, e per quasi trent'anni tradusse in marmo i sogni, l'orgoglio e i dolori della borghesia sarda.
>
> Affacciatevi ora alla Cappella Devoto. Accanto alla grande statua di Giovanni Devoto scolpita dal genovese Giovanni Battista Villa, il vostro sguardo sarà calamitato da una figura minuscola e disarmante: il piccolo Efisino Devoto, scolpito da Sartorio nel 1887. Efisino aveva vissuto appena trentatré mesi. Sartorio lo ritrae nei suoi vestiti della festa, seduto su una sedia come se si fosse appena addormentato dopo aver giocato: la testolina abbandonata sul petto, le gambine incrociate, un braccino penzoloni, e stretto nella mano il suo cavallino di legno. È la traduzione in marmo di una fotografia post-mortem, usanza diffusa nell'Ottocento, ma resa così viva da spezzare il cuore. Abbassate gli occhi sul basamento e leggete le sei parole incise dai genitori, Gerolamo e Agostina: *"Cattivo! Perché non ti risvegli?!"*. Un rimprovero pieno d'amore che trasforma il dolore privato di una famiglia del 1887 in un sentimento universale.
>
> Se proseguite di pochi metri lungo la stessa parete verso nord, incontrerete la prima grande opera cagliaritana di Sartorio, firmata nel 1886: la Cappella Pernis. Qui lo scultore rompe ogni schema classico e costruisce una grotta artificiale in trachite scura, simbolo del ritorno alla terra, illuminata al centro dal bianco purissimo di una fanciulla inginocchiata in preghiera. Il committente ha una storia da romanzo d'avventura: Josias Pernis, nato in Svizzera nei Grigioni nel 1797, nel 1816 fece naufragio davanti alle coste di Santa Caterina di Pittinuri mentre navigava da Genova a Londra. Aveva diciannove anni, decise di non ripartire più, sposò una giovane vedova cagliaritana che si occupava di forniture navali e costruì un impero commerciale tra sale, vino e navi proprie, fino a diventare presidente della Camera di Commercio.
>
> Prima di lasciare questa tappa, portate con voi un ultimo enigma su Giuseppe Sartorio: nella notte tra il 19 e il 20 settembre 1922, a sessantasette anni, s'imbarcò da Olbia sul piroscafo *Tocra* diretto a Civitavecchia. All'arrivo in porto non c'era più. Disgrazia, rapina o suicidio? Il suo corpo non fu mai ritrovato. Per una straordinaria ironia del destino, l'artista che ha regalato a centinaia di persone la tomba più memorabile della loro storia è rimasto per sempre senza sepoltura.

> [!NOTE]
> **Oltre il sito:** la frase *"Cattivo! Perché non ti risvegli?!"* colpì talmente la sensibilità cittadina da essere imitata pochi mesi dopo su una lapide tra Prima e Seconda Terrazza per il piccolo Ettore Manunta (16 mesi): *"Ingrato! Perché dal 22 luglio più non ci sorridi?"*.

---

### Traccia 2 — Elisabetta Cappai Arnoux: la pietra più antica del cimitero (1834)
* **Posizione:** Lato settentrionale del quarto quadrato, Vecchio Camposanto ([Apri in Maps](https://www.google.com/maps/search/?api=1&query=39.210758,9.123671))
* **Come arrivare:** Dalla Cappella Devoto/Pernis addentratevi verso est nei viali geometrici del Vecchio Camposanto (circa 45–50 metri) fino al margine nord del quarto quadrato.
* **Durata audio stimata:** ~2 minuti

#### 🎧 Descrizione Audio
> Lasciamo per un momento la teatralità romantica del tardo Ottocento e facciamo un salto indietro di mezzo secolo, alle origini sobrie e neoclassiche di questo camposanto. Davanti a voi c'è una semplice lapide trapezoidale in marmo: è il monumento funebre più antico oggi conservato nel Cimitero di Bonaria.
>
> Quando il cimitero aprì il 1° gennaio 1829, la prima tomba — quella di Lorenzo Basciu — ebbe probabilmente solo una croce di legno, presto dissolta dal tempo. La prima lapide in pietra di cui abbiamo notizia, annotata dal canonico Giovanni Spano, apparteneva a una bambina di nove anni, Caterina Lostia di Santa Sofia, morta nel 1830, ma quel marmo è andato perduto. Così il primato della memoria spetta a questa stele del 1834, dedicata a Elisabetta Cappai Arnoux dai suoi dodici figli.
>
> Osservate la compostezza tutta ottocentesca dell'epitaffio, che loda le virtù domestiche esercitate *"nel silenzio, con modestia e singolare costanza"*. E se aguzzate lo sguardo sulla data di nascita, scoprirete un piccolo, delizioso errore umano rimasto scolpito per sempre: lo scalpellino incise *"nata in Cagliari nel 1870, morta il 18 novembre 1834"* — invertendo le cifre del 1780!
>
> Ma non fermatevi al fronte: fate il giro e guardate il retro della stele. È un piccolo manuale illustrato di simbologia funeraria tra mondo classico e fede cristiana. Vi sono scolpiti un vaso lacrimatoio e due fiaccole capovolte, a indicare la fiamma della vita che si spegne, sotto il versetto del Libro di Giobbe: *Breves dies hominis sunt*, "brevi sono i giorni dell'uomo". Più in basso, accanto alle parole dell'Apocalisse — *"Beati coloro che muoiono nel Signore"* — compare un serpente che si morde la coda: l'antico *uroboro*, simbolo di eternità e di rinascita ciclica. In meno di un metro di marmo, la Cagliari del 1834 aveva già fuso insieme Bibbia, filosofia antica e affetto filiale.

---

### Traccia 3 — La Cappella Nurchis: Amina e Jenny, due sorelle nell'Ottocento sardo
* **Posizione:** Margine meridionale del Vecchio Camposanto ([Apri in Maps](https://www.google.com/maps/search/?api=1&query=39.210471,9.123799))
* **Come arrivare:** Dalla lapide Cappai Arnoux scendete verso sud attraverso i quadrati del Vecchio Camposanto per circa 35 metri, fino alla fila di cappelle gentilizie lungo il lato meridionale.
* **Durata audio stimata:** ~2 minuti e 30 secondi

#### 🎧 Descrizione Audio
> Fermatevi davanti alla Cappella Nurchis: dentro questo spazio ristretto convivono le storie di due sorelle, Amina e Jenny, scomparse entrambe giovanissime a due anni di distanza l'una dall'altra. Messe l'una accanto all'altra, le loro tombe raccontano le due facce — la conquista e la fragilità — della condizione femminile nella Sardegna di fine Ottocento.
>
> Guardate prima il monumento ad Amina Nurchis Nonnis, scolpito da Ambrogio Celi, uno scultore di Massa Carrara molto attivo a Cagliari: un angelo piangente sotto la croce, forse non memorabile per tecnica — un critico dell'epoca lo stroncò con sarcasmo — ma fondamentale per ciò che sta scritto sotto. Amina morì a diciassette anni nel febbraio del 1884. L'epigrafe proclama con orgoglio che *"a quindici anni, compagna ed emula dell'amata sorella, meritò la licenza ginnasiale, primo esempio in Sardegna di quanto possano negli studi mente e cuore di donna"*. Pensate a cosa significava nel 1882 varcare la porta di un ginnasio maschile: Amina e sua sorella aprirono letteralmente la strada dell'istruzione superiore a tutte le donne dell'isola.
>
> Ora spostate lo sguardo sul ritratto a figura intera di Jenny Nurchis, morta ventunenne nel 1886 e scolpita da Giuseppe Sartorio tra il 1888 e il 1890. L'attesa in città per questa statua fu tale che per due anni restò esposto in cappella il modello in gesso prima che arrivasse il marmo definitivo. Guardate la posa drammatica di Jenny: inginocchiata accanto a una grande croce, tende le mani giunte al cielo in un gesto di supplica. Ai suoi piedi, sparsi alla rinfusa sulla pietra, giacciono il violino e gli spartiti che amava suonare.
>
> Leggete l'amaro epitaffio voluto dalla madre, Giuseppina Nonnis: *"Buona e confidente, Jenny, spenta anzi tempo da crudeli disinganni, ti sia refrigerio nella tomba sconsolata l'affetto immenso ed inestinguibile di chi non può mentire: la madre"*. Dietro quel grido materno c'è una delusione amorosa, una promessa tradita che in un'epoca in cui il matrimonio rappresentava l'orizzonte sociale obbligato di una giovane donna poté spezzare un'esistenza sensibile. Due sorelle, due lapidi: una celebra la forza pionieristica dell'intelletto femminile, l'altra denuncia la crudeltà delle convenzioni del proprio tempo.

---

### Traccia 4 — Le "Arcate di Lusso": Giuseppe Todde e Ottone Bacaredda
* **Posizione:** Varco tra Vecchio Camposanto e Campo San Bardilio, lungo le *Arcate di lusso*
* **Coordinate:** Giuseppe Todde [39.21045, 9.12339](https://www.google.com/maps/search/?api=1&query=39.210453,9.123389) · Ottone Bacaredda [39.21039, 9.12408](https://www.google.com/maps/search/?api=1&query=39.210395,9.124082)
* **Come arrivare:** Dalla Cappella Nurchis uscite nel varco che mette in comunicazione il Vecchio Camposanto con il Campo San Bardilio; sulla testata ovest del grande colombario bicromo (le *Arcate di lusso*) incontrate il monumento Todde, poi percorrete il portico verso est per circa 60 metri fino alla lapide di Ottone Bacaredda.
* **Durata audio stimata:** ~2 minuti e 30 secondi

#### 🎧 Descrizione Audio
> Eccoci nel punto di cerniera tra il nucleo originario del cimitero e il Campo San Bardilio, delimitato a nord da questo elegante colombario neoromanico a fasce bicrome chiamato sin dall'Ottocento le *Arcate di lusso*.
>
> Proprio sulla testata occidentale vi attende uno dei virtuosismi più sorprendenti di Giuseppe Sartorio: il monumento all'economista e giurista villacidrese Giuseppe Todde, realizzato nel 1894 quando il professore era ancora vivo e in grado di supervisionare il proprio sepolcro. È un vero "quadro vivente" di marmo: la moglie Luigia Oppo è scolpita a grandezza naturale mentre fa visita alla tomba del marito, il cui busto riposa idealizzato dentro l'edicola. Ma avvicinatevi e abbassate lo sguardo sul pavimento dell'ingresso del sacello: quello che sembra un pesante tappeto tessuto a fiorami, con le pieghe e le frange morbide, è interamente scolpito nel marmo! È il trionfo del verismo borghese: la vedova appartiene al mondo reale e dolente dei vivi, il defunto al piano sereno della memoria.
>
> Proseguite ora sotto le arcate bicrome fino a una lapide sorprendentemente spoglia, quasi ascetica, che reca soltanto un nome e due date in numeri romani: *Ottone Baccaredda, MDCCIIL – MCMXXI* (1848–1921). Niente statue, niente retorica, eppure qui riposa l'uomo che ha disegnato il volto moderno di Cagliari.
>
> Nato a Stampace, giornalista brillante, avvocato e polemista anticlericale, Bacaredda fu sindaco a più riprese per oltre trent'anni a partire dal 1889. Il suo motto era la "casa di vetro": trasparenza assoluta dei conti comunali. Grazie a una storica causa vinta dal Municipio contro lo Stato nel 1897, ebbe le risorse per trasformare una città ancora stretta nelle sue vecchie fortificazioni in una capitale borghese mediterranea: a lui si devono il Palazzo Civico neogotico di via Roma, la monumentale Passeggiata Coperta del Bastione di Saint Remy, le scuole di piazza del Carmine. Ma la sua carriera non fu solo trionfi: nel maggio del 1906 dovette affrontare il tragico "Maggio rosso", una sanguinosa rivolta popolare contro il carovita. Quando morì nella sua modesta casa di via San Giovanni il giorno di Santo Stefano del 1921, lasciò un'impronta così profonda che per i cagliaritani non è mai stato *un* sindaco, ma semplicemente *il* Sindaco.

> [!NOTE]
> **Deviazione facoltativa (+2 minuti):** lungo il muro sud dello stesso Campo San Bardilio ([39.21004, 9.12361](https://www.google.com/maps/search/?api=1&query=39.210041,9.123608)) si trova il colombario che custodisce **Patrizio Gennari** (1820–1897), patriota della Repubblica Romana del 1849, rettore dell'Università di Cagliari e fondatore del meraviglioso **Orto Botanico** cittadino, accanto allo storico **Pietro Martini** e al sindaco **Emanuele Ravot**.

---

### Traccia 5 — Il Cubicolo di Munazio Ireneo: 1.700 anni scavati nella roccia
* **Posizione:** Settore meridionale, ai piedi del versante del colle a ridosso della Basilica di Bonaria ([Apri in Maps](https://www.google.com/maps/search/?api=1&query=39.210016,9.124432))
* **Come arrivare:** Dalla lapide di Bacaredda proseguite verso sud-est per circa 50 metri, puntando verso la parete calcarea del colle in direzione della Basilica di Bonaria.
* **Durata audio stimata:** ~2 minuti e 15 secondi

#### 🎧 Descrizione Audio
> Preparatevi al salto temporale più vertiginoso della nostra visita. Finora abbiamo camminato tra gli anni Trenta dell'Ottocento e il primo Novecento; qui, invece, scendiamo di colpo al quarto secolo dopo Cristo, all'epoca dell'imperatore Costantino.
>
> Nel 1888, mentre gli operai scavavano la roccia calcarea per ampliare il cimitero verso la Basilica di Bonaria, i picconi aprirono il varco su tre camere sepolcrali intatte: i cubicoli paleocristiani di Giona, del Buon Pastore e di Munazio Ireneo. Il Comune ebbe la lungimiranza di proteggerli e renderli visitabili, salvando una testimonianza rarissima della necropoli che dal IX secolo avanti Cristo fino all'età romana aveva bucherellato l'intero colle.
>
> Il più ampio di questi ambienti è proprio il cubicolo di Munazio Ireneo: una camera a pianta centrale interamente scavata nella pietra, con nicchie ad arco — gli arcosoli — lungo tutte le pareti e fosse nel pavimento. Quando fu scoperto, le pareti raccontavano una storia a colori vivaci. Sul fondo dell'arcosolio centrale spiccavano due pavoni variopinti, antico simbolo d'immortalità perché gli antichi credevano che le carni del pavone non si corrompessero mai; sulla volta erano dipinti miracoli di Cristo immersi in un giardino rigoglioso di uccelli e fiori — l'immagine del Paradiso — accompagnati da un saluto dipinto in rosso: *Pax tecum sit in aeternum cum tuis*, "La pace sia con te in eterno, assieme ai tuoi cari". Sebbene l'umidità abbia attenuato nei secoli gran parte degli affreschi, recenti restauri conservativi ne tutelano le tracce.
>
> Ma il dettaglio più commovente è l'epitaffio marmoreo trovato sul fondo, oggi custodito al Museo Archeologico Nazionale di Cagliari. La lastra fu incisa due volte, su entrambi i lati, perché la prima versione aveva qualche errore di grammatica latina e la famiglia volle correggerla con cura. In entrambi i testi, la moglie Perpetua e il figlio Ireneo ricordano Munazio Ireneo, *"uomo buono, integerrimo e incomparabile"*, precisando con struggente esattezza quanto fosse durato il suo passaggio sulla terra: *"visse in Cristo quarantasei anni, otto mesi, diciotto giorni e cinque ore"*. Diciassette secoli ci separano da quella famiglia romana di *Karalis*, eppure contare perfino le ore della vita di chi si ama ci parla una lingua che non è mai invecchiata.

---

### Traccia 6 — Felice Sanna Manunta: l'Angelo Secessionista di Francesco Ciusa
* **Posizione:** Lungo il viale in salita sul versante del colle ([Apri in Maps](https://www.google.com/maps/search/?api=1&query=39.210031,9.124709))
* **Come arrivare:** Dal Cubicolo di Munazio Ireneo iniziate la salita verso est per appena 25 metri lungo il viale che risale il colle.
* **Durata audio stimata:** ~2 minuti

#### 🎧 Descrizione Audio
> Iniziamo la nostra ascesa verso la parte alta del cimitero, e bastano venticinque metri per cambiare completamente secolo e linguaggio artistico. Fermatevi davanti alla tomba dei coniugi Felice Sanna Manunta e Antonietta Manconi, innalzata nel 1914. Alzate lo sguardo verso la figura di marmo bianco che domina il monumento: è un *Angelo con la spada*.
>
> Confrontatelo mentalmente con le sculture di Giuseppe Sartorio che abbiamo visto laggiù nel Vecchio Camposanto. Qui non ci sono più pizzi di marmo, lacrime facili, tappeti ricamati o pose da melodramma ottocentesco. Al loro posto c'è un volume compatto, severo, geometrico, quasi ieratico: le ali serrate, le linee verticali pure, lo sguardo immobile e solenne. È lo stile della Secessione e del Simbolismo europeo, ma filtrato da un'anima profondamente sarda.
>
> L'autore è **Francesco Ciusa** (1883–1949), il più grande scultore sardo del Novecento. Nato a Nuoro, studiò all'Accademia di Belle Arti di Firenze grazie a una borsa di studio del suo municipio e nel 1907, a soli ventiquattro anni, conquistò l'Italia intera vincendo il primo premio alla Biennale di Venezia con il capolavoro *La madre dell'ucciso*. Trasferitosi a Cagliari per scolpire le decorazioni del nuovo Palazzo Civico di via Roma — proprio quello voluto da Ottone Bacaredda! — Ciusa firmò nello stesso periodo questo angelo custode austero e monumentale.
>
> In Ciusa il dolore non si sfoga più nel pianto: diventa silenzio, massa, dignità arcaica. Tenete a mente questa purezza di linee quando più avanti passerete lungo i Gradoni Cima e l'Orto delle Palme, dove altre due lastre — una *Resurrezione* in bronzo per Antonino Calvia e il compianto per Giuseppina Zani Dettori — richiamano da vicino la sua mano e quella del grande simbolista Leonardo Bistolfi. Con questo Angelo, Bonaria entra a pieno titolo nella modernità del Novecento.

---

### Traccia 7 — Francesca Crobu Warzée: *"L'ultimo bacio"* su Viale Generale Carlo Sanna
* **Posizione:** A metà altezza di Viale Generale Carlo Sanna, margine sud della Prima Terrazza ([Apri in Maps](https://www.google.com/maps/search/?api=1&query=39.210222,9.124956))
* **Come arrivare:** Dall'Angelo di Ciusa salite di circa 30 metri in direzione nord-est fino a immettervi su Viale Generale Carlo Sanna.
* **Durata audio stimata:** ~2 minuti e 15 secondi

#### 🎧 Descrizione Audio
> Ci troviamo a metà altezza del Viale Generale Carlo Sanna, uno degli assi più scenografici del cimitero, affacciato sul versante soleggiato della Prima Terrazza. Qui vi attende quella che molti considerano la creazione più celebre e toccante di Giuseppe Sartorio: *"L'ultimo bacio"*, scolpita nel 1894 per Francesca Crobu Warzée.
>
> Francesca era una giovane donna nata a Iglesias, scomparsa a soli trentasette anni; aveva sposato un facoltoso imprenditore minerario belga, testimone di quella stagione di grandi capitali europei legati alle miniere del Sulcis-Iglesiente. Per lei, Sartorio immagina una tomba completamente a cielo aperto — una "cappella che ha per volta il cielo" — priva di croci, angeli o simboli religiosi tradizionali.
>
> Guardate la geniale intuizione compositiva dello scultore: il centro emotivo della scena non è la morte, ma chi resta vivo. Francesca giace composta sul sarcofago come immersa in un sonno quieto, avvolta in una coltre di pietra. In piedi accanto al letto funebre c'è il suo figlio adolescente, impeccabile nella sua elegante divisa alla marinara. Con un gesto pieno di pudore e strazio, il ragazzo solleva il velo funebre dal volto della madre e si china per posarle sulle labbra l'ultimo bacio.
>
> Avvicinatevi per osservare la precisione quasi ipnotica dei dettagli: il colletto e il nodo del vestito alla marinara, la caduta morbida del drappo, la tensione delle spalle del ragazzo. Non c'è trascendenza, non c'è promessa di paradiso: c'è soltanto l'istante sospeso di un addio terreno, congelato nella luce mediterranea.
>
> Prima di riprendere la salita, lanciate uno sguardo fino in fondo al viale: a chiudere la prospettiva si erge l'ara classica in granito rosso con serto d'alloro in bronzo progettata dal pittore **Filippo Figari** per il **Generale Carlo Sanna** (1859–1928), nato a Senorbì e amato dai suoi fanti della gloriosa **Brigata Sassari** come *"Babbu Mannu"*, il "Grande Padre". Un omaggio fiero e sobrio ai oltre quindicimila sassarini caduti, feriti o dispersi nella Grande Guerra.

---

### Traccia 8 — Gaetano Cima e i suoi Gradoni: l'architetto nella sua creatura
* **Posizione:** Colombari orientali della Seconda Terrazza, ai piedi dei *Gradoni Cima* ([Apri in Maps](https://www.google.com/maps/search/?api=1&query=39.210676,9.125372))
* **Come arrivare:** Da *"L'ultimo bacio"* salite verso nord-est per circa 60 metri raggiungendo la Seconda Terrazza, proprio davanti alla monumentale scalinata e ai cinque ripiani dei Gradoni Cima.
* **Durata audio stimata:** ~2 minuti e 15 secondi

#### 🎧 Descrizione Audio
> Fermatevi qui, riprendete fiato e alzate lo sguardo davanti a voi. Quello che vedete salire lungo il fianco del colle come un gigantesco anfiteatro di pietra è il capolavoro urbanistico di questo camposanto: i celebri **Gradoni Cima**.
>
> Negli anni Cinquanta dell'Ottocento il cimitero originario era ormai saturo e l'espansione verso il colle sembrava un'impresa disperata, perché questo versante era sfigurato da un'antica cava di calcare disordinata e scoscesa. Il Comune si rivolse allora al più grande architetto della Sardegna dell'epoca: **Gaetano Cima** (1805–1878). Nato a Cagliari da una famiglia di origine svizzera, formato all'Università di Torino e perfezionato all'Accademia di San Luca a Roma, Cima era il maestro indiscusso dell'architettura purista e neoclassica nell'isola.
>
> Tra il 1854 e il 1868, e in particolare con il progetto del 1860, Cima trasformò il problema in scenografia: appoggiò alla vecchia cava cinque lunghissime schiere di loculi disposte a terrazze ascendenti, cucite insieme da rampe monumentali. Una soluzione razionale, igienica e al tempo stesso maestosa, che ancora oggi orienta lo sguardo dal basso verso il cielo di Bonaria.
>
> E guardate proprio qui, nei colombari orientali della Seconda Terrazza: per decreto del Municipio, che volle seppellirlo a spese pubbliche nel 1878, Gaetano Cima riposa letteralmente ai piedi della propria creatura. Leggete l'epigrafe incisa sul suo loculo — è una delle più nobili di tutta Cagliari: *"Sappiano i forestieri che qui riposano le spoglie mortali di Gaetano Cima, celebrato architetto. I Cagliaritani suoi concittadini non hanno bisogno di questo ricordo, perché egli rimase vivo nella insigne sua opera: l'Ospedale Civile"*. Il riferimento è al maestoso Ospedale San Giovanni di Dio, nel cuore della città, che insieme al piano regolatore dei quartieri di Marina e Stampace testimonia l'idea di architettura di Cima: non lusso fine a sé stesso, ma servizio civile, ordine e bellezza per tutta la comunità.

---

### Traccia 9 — La Sommità del Colle: la Cappella Onnis Devoto e "Don Mondinu"
* **Posizione:** Cima dei Gradoni Cima e terrazza sommitale del colle
* **Coordinate:** Cappella Onnis Devoto [39.21023, 9.12585](https://www.google.com/maps/search/?api=1&query=39.210225,9.125854) · Edmondo De Magistris [39.21124, 9.12585](https://www.google.com/maps/search/?api=1&query=39.211244,9.125854)
* **Come arrivare:** Salite la scenografica scalinata dei cinque ripiani dei Gradoni Cima fino alla prima grande cappella in vetta (Cappella Onnis Devoto, ~65 metri); poi percorrete il viale sommitale verso nord per circa 110 metri godendovi il panorama fino al sepolcro aereo di Edmondo De Magistris.
* **Durata audio stimata:** ~2 minuti e 45 secondi

#### 🎧 Descrizione Audio
> Ce l'abbiamo fatta: siamo sulla sommità del Colle di Bonaria! Prima di tutto, voltatevi e lasciate correre lo sguardo oltre i cipressi: i tetti di Cagliari, il porto, il profilo del mare e la luce abbagliante del Golfo degli Angeli. È uno dei belvedere più segreti e commoventi della città.
>
> Proprio qui, in cima alla lunga scalinata dei Gradoni Cima, sorge la prima cappella monumentale costruita sul culmine del colle: la **Cappella Onnis Devoto**, interamente progettata — architettura e sculture — da Giuseppe Sartorio tra il 1896 e il 1897, in marmi bianchi e grigi. Affacciatevi all'interno, inondato dalla luce che piove dall'ampio lucernario. La scena che si apre davanti a voi, rialzata su tre gradini e circondata da un vortice baroccheggiante di angeli e nuvole, nasconde la vicenda reale forse più tragica dell'intero cimitero.
>
> Nell'ottobre del 1894, Salvatore Onnis fu stroncato improvvisamente da un infarto. Sua moglie, Caterina Devoto — una donna già piegata dalla perdita atroce dei suoi tre bambini — non resse l'ultimo colpo e scelse di togliersi la vita con il veleno proprio accanto al letto di morte del marito. Sartorio, che di solito velava la morte con pudore, qui cede a un verismo bruciante: scolpisce Caterina senza più lacrime, il volto impietrito, mentre si aggrappa convulsamente al corpo senza vita dello sposo. Le nuvole e gli angeli attorno furono quasi un compromesso per rendere accettabile al perbenismo borghese un dolore così assoluto — tanto che nel 1907 lo scultore sardo Cosimo Fadda criticò scherzosamente le "troppe nuvole e scogli" del rivale piemontese. Ma al centro di quella scena resta una forza tragica da poema antico.
>
> Ora camminate per un centinaio di metri lungo il crinale verso nord: passiamo dal dramma privato alla santità laica e quotidiana. Qui in alto, in un sepolcro affacciato come una vedetta su Cagliari, riposa **Edmondo De Magistris** (1873–1959), che i vecchi cagliaritani ricordano ancora con commozione come **Don Mondinu**, il "medico dei poveri". Figlio di conti piemontesi e sardi, formatosi presso i salesiani di don Bosco e specializzato tra Napoli, Firenze e Torino, rinunciò alla carriera accademica per fare il medico di base nella sua città d'adozione, dove parlava abitualmente in sardo con tutti. Entrava nei palazzi aristocratici e nei tuguri più miserabili con la stessa bonomia; ai poveri non chiedeva una lira e, quando mancavano i soldi per le medicine o il pane di una famiglia indigente, arrivava — soffrendone nel suo riserbo — a chiedere un anticipo dell'onorario ai pazienti ricchi per donarlo a chi non aveva nulla. Riposa qui in alto, come se da questo colle continuasse a vegliare sulla salute della sua Cagliari.

---

### Traccia 10 — L'Orto delle Palme: il Cimitero degli Acattolici, Tarquinio Sini e Gigi Riva
* **Posizione:** Versante settentrionale — Vecchio Orto delle Palme / Campo Palme
* **Coordinate:** Joseph Smith [39.21129, 9.12483](https://www.google.com/maps/search/?api=1&query=39.211291,9.124829) · Tarquinio Sini [39.21208, 9.12465](https://www.google.com/maps/search/?api=1&query=39.212082,9.124650) · Cappella D'Arcais (Gigi Riva) nell'area storica di Campo Palme
* **Come arrivare:** Dalla sommità scendete lungo il versante nord verso il verde monumentale delle palme (circa 90 metri) fino al **Cimitero degli Acattolici** (colonna di Joseph Smith). Chi desidera visitare la cappella di Tarquinio Sini può allungare di circa 85 metri verso il fondo del Vecchio Orto delle Palme; poi ci si dirige nella vicina zona del Campo Palme verso la **Cappella D'Arcais** (facilmente indicata sul posto dal personale o dai fiori costanti dei visitatori).
* **Durata audio stimata:** ~2 minuti e 45 secondi

#### 🎧 Descrizione Audio
> Scendendo dal crinale nel settore settentrionale, il paesaggio cambia ancora: i cipressi cedono il passo alle grandi palme che danno il nome all'**Orto delle Palme**, annesso al cimitero alla fine dell'Ottocento. Qui si intrecciano tre anime diversissime di Cagliari: la città cosmopolita, la città ferita del Novecento e la passione popolare contemporanea.
>
> Fermatevi prima nel piccolo, suggestivo **Cimitero degli Acattolici**, creato nel 1895 traslando qui le lapidi del vecchio *"Cimiterino degli Inglesi"* che sorgeva ai margini dell'orto agrario di *Sa Butanica*, vicino a via XX Settembre. Al centro spicca una colonna neoclassica sormontata da un'urna: è la tomba di **Joseph Smith**, giovane segretario della Legazione britannica presso la corte dei Savoia, allora rifugiata a Cagliari per sfuggire a Napoleone. Morì a trentun anni il 24 novembre 1813 a bordo della fregata *The Unite*. Essendo anglicano, non poteva essere sepolto nei cimiteri parrocchiali cattolici: dovette intervenire di persona re Vittorio Emanuele I per concedergli un giardino fuori le mura. Curiosità da veri osservatori: leggete le due lunghe iscrizioni volute dal suo capo e amico William Hill — quella latina indica correttamente la morte nel 1813, mentre quella inglese riporta un altro bizzarro refuso dello scalpellino, *"1816"*!
>
> Poco più in fondo nel Vecchio Orto delle Palme, nella Cappella Murgia-Tanda, riposa uno degli artisti più originali e ironici della Sardegna moderna: **Tarquinio Sini** (1891–1943). Illustratore, cartellonista cinematografico a Torino e Milano, autore della celebre serie *Contrasti* — dove metteva a confronto con guizzo futurista e Art Déco eleganti signorine alla moda e anziani in costume tradizionale sardo — morì nel giorno più buio di Cagliari: il 17 febbraio 1943, falciato dal primo bombardamento a tappeto alleato mentre correva verso il rifugio della grotta di Santa Restituta a Stampace.
>
> E poi, in questo stesso settore del Campo Palme, c'è una tappa che non troverete sul sito del 2017 ma che oggi è il cuore pulsante di Bonaria: la sobria **Cappella D'Arcais**, dove dal gennaio 2024 riposa **Gigi Riva**, *Rombo di Tuono* (1944–2024). Nato sul Lago Maggiore e diventato il più sardo dei sardi, capocannoniere eterno della Nazionale e condottiero del leggendario Scudetto del Cagliari nel 1970, rifiutò i miliardi delle squadre del Nord per fedeltà a questa terra. Sulla sua lapide, accanto all'immagine con la maglia dello scudetto e tra sciarpe rossoblù e fiori sempre freschi, brillano le sue stesse parole: *"La Sardegna mi ha dato affetto e continua a darmene, la gente è vicina come se ancora andassi in campo e questa per me è una cosa che non ha prezzo!"*. È la prova più bella che questo cimitero non è solo passato: è memoria viva di una comunità intera.

---

### Traccia 11 — Il Ritorno al Cuore Antico: Giovanni Spano e Mario De Candia
* **Posizione:** Retro della Cappella Cimiteriale Centrale e lato settentrionale del Vecchio Camposanto
* **Coordinate:** Giovanni Spano [39.21076, 9.12477](https://www.google.com/maps/search/?api=1&query=39.210765,9.124765) · Mario De Candia [39.21118, 9.12434](https://www.google.com/maps/search/?api=1&query=39.211178,9.124344)
* **Come arrivare:** Dall'area di Joseph Smith / Campo Palme rientrate verso sud-ovest nel Vecchio Camposanto (circa 60 metri) fino al retro della chiesetta neoclassica centrale (tomba di Giovanni Spano); infine costeggiate il margine nord del Vecchio Camposanto verso l'uscita (circa 60 metri) fermandovi davanti alla cappella De Candia.
* **Durata audio stimata:** ~2 minuti e 30 secondi

#### 🎧 Descrizione Audio
> Stiamo chiudendo il nostro anello, rientrando nel cuore del Vecchio Camposanto, proprio alle spalle della chiesetta cimiteriale neoclassica. Qui vi aspetta forse il gesto più coerente e geniale di tutto il percorso: la tomba del canonico **Giovanni Spano** (1803–1878).
>
> Nato a Ploaghe, rettore dell'Università di Cagliari, senatore del Regno, linguista e autore del primo grande vocabolario sardo, Giovanni Spano è considerato il padre dell'archeologia moderna in Sardegna — e fu perfino il primo storico di questo stesso cimitero! Nel 1869 il Comune gli donò gratuitamente questo spazio in segno di riconoscenza. E cosa fece l'archeologo, ancora vivo, per prepararsi la propria ultima dimora? Fece issare su quattro colonne un autentico **sarcofago romano** che aveva appena scoperto proprio nei dintorni del colle!
>
> Guardate la fronte del sarcofago: vedrete convivere due vite a distanza di oltre millecinquecento anni. L'iscrizione antica ricorda un cittadino romano, *Lucius Aurelius Graptus*, uomo buono vissuto circa cinquant'anni; sul lato e in basso, Spano aggiunse la propria dedica e il suo sobriissimo epitaffio finale, coronato dal busto attribuito a Giovanni Pandiani: *Patriam dilexit, laboravit* — "Amò la Patria e fu sempre operoso". Un archeologo che sceglie di riposare dentro la Storia che ha dedicato la vita a salvare.
>
> Proseguite ora per una sessantina di metri lungo il lato settentrionale del Vecchio Camposanto, in direzione dell'uscita, fino a una sobria cappella del 1844 in marmi bianchi e neri. Qui riposa una rockstar ante litteram dell'Ottocento europeo: **Giovanni Matteo De Candia**, nato a Cagliari nel 1810, conosciuto in tutti i grandi teatri del mondo semplicemente come **"Mario"**. Tenore dalla voce incantevole, bello, nobile e patriota mazziniano, fu idolatrato a Parigi, Londra e San Pietroburgo — dove cantava spesso al fianco della compagna di vita e di scena Giulia Grisi. Quando morì a Londra nel 1883, rispettando le sue volontà, le sue spoglie furono riportate a casa, accanto al padre. Dopo decenni di abbandono denunciati già nel 1929 sulle pagine dell'Unione Sarda, il Comune ha avviato il ripristino filologico di questo scrigno.
>
> Pochi passi ancora verso sinistra e sarete di nuovo al cancello di Piazza Cimitero. Speriamo che, uscendo oggi da Bonaria, non portiate con voi tristezza, ma uno sguardo nuovo su Cagliari: perché le strade, i teatri, i palazzi e persino gli scudetti della città che ritroverete fuori da questo cancello hanno qui, tra questi marmi illuminati dal sole, le loro radici più profonde. Grazie per aver camminato con noi.

---

## 5. Mini-Percorsi Alternativi ed Estensioni Consigliate

Se disponete di meno tempo o volete approfondire un tema specifico, potete modulare la visita così:

* **Percorso Express — "I Capolavori di Sartorio e Ciusa" (45 minuti):** Tappe `0 → 1 (Efisino & Pernis) → 3 (Jenny Nurchis) → 4 (Todde) → 6 (Angelo di Ciusa) → 7 (L'ultimo bacio) → 9 (Onnis Devoto)`.
* **Percorso "Cagliari al Femminile" (50 minuti):** integra le tappe `2 (Elisabetta Cappai Arnoux)`, `3 (Amina & Jenny Nurchis)`, `7 (Francesca Crobu Warzée)` e `9 (Caterina Devoto)` con la tomba della scrittrice **Cenza Thermes** ([b00048](https://www.cimiterobonaria.it/scheda/b00048/)), della poetessa **Teresa Mundula** ([b00009](https://www.cimiterobonaria.it/scheda/b00009/)), della nutrice della Beata Maria Cristina di Savoia **Speranza Murru** ([b00051](https://www.cimiterobonaria.it/scheda/b00051/)) e della religiosa vincenziana **Suor Teresa Tambelli** ([b00047](https://www.cimiterobonaria.it/scheda/b00047/)).
* **Altre schede notevoli del sito da abbinare lungo il cammino:**
  * **Piero Schiavazzi** ([b00040](https://www.cimiterobonaria.it/scheda/b00040/)), grande tenore verista cagliaritano amico di Mascagni (lato orientale del cimitero).
  * **Enrico Serpieri** ([b00042](https://www.cimiterobonaria.it/scheda/b00042/)), patriota mazziniano e pioniere dell'industria mineraria sarda, monumento di Sisto Galavotti (viale centrale del Vecchio Camposanto).
  * **Eulalia Cheirasco Loy** ([b00007](https://www.cimiterobonaria.it/scheda/b00007/)), monumento dello scultore sardo Cosimo Fadda (margine nord del Vecchio Camposanto).
  * **Stefano Efisio Gramignano** ([b00018](https://www.cimiterobonaria.it/scheda/b00018/)), uno dei Mille di Garibaldi.
  * **Alexandre Charles Perregaux** ([b00035](https://www.cimiterobonaria.it/scheda/b00035/)), maresciallo di campo francese morto a Cagliari nel 1837 (Orto delle Palme).
* **Estensione fuori dal cancello (Via Ravenna / Colle di Bonaria):** uscendo o risalendo verso il colle adiacente, completate l'esperienza visitando il **Santuario e la Basilica di Nostra Signora di Bonaria** (patrona massima della Sardegna, con la trecentesca chiesetta aragonese e il Museo degli ex-voto marinari) e gli ipogei della necropoli punico-romana visibili nel **Parco del Colle di Bonaria**.
