*A cura di capitan Andrea Borruso*

"Confiscati bene" è il nome geniale (coniato da [Superman](https://lh6.googleusercontent.com/-Vr2tn9-9VdY/Uz1AiWO3QuI/AAAAAAAAFrE/KBRDp_OeEJs/s600-no/2014-04-03)) del lavoro cominciato all'hackathon di #SOD14 denominato "Gli OpenData per liberare l'Energia Potenziale dei beni confiscati alle mafie".

Ho avuto il grande piacere e l'opportunità di guidare questo tavolo - che ha continuato a riempirsi virtualmente nelle settimane successive - in cui si sono seduti: Giulia Annovi, Lorenzo Bragaglia, Alberto Cottica, Cristina Da Rold, Daniele Del Pinto, Vincenzo Errante, Sergio Farruggia, Patrick Hausmann, Cristiano Longo, Gianluca Macaluso, Andrea Nelson Mauro, Giuseppe Misurelli, Lucia Morganti, Piero "Piersoft" Paolicelli, Massimo Santi e Ilaria Vitellio.

Tra questi alcuni si sono uniti in corsa a Bologna cambiando tavolo (ad esempio Ilaria), altri sono venuti successivamente al tavolo del "bar dietro al router" per il piacere e la voglia di partecipare (come Nelson, Piersoft e Patrick). 

E' stato un lavoro con delle grosse oscillazioni di impegno: degli alti in cui in orari improbabili abbiamo creato coroplete e fatto strani join tra tabelle, e dei lunghi bassi i cui abbiamo lasciato un po' tutto in stand-by. I lavori sono ancora in corso, e non siamo riusciti a terminare il percorso che avevamo immaginato, né a definire per bene tutto. Ma abbiamo valutato non fosse il caso di aspettare ancora e quindi iniziamo a uscire.

Tutto nasce dallo scraping dei dati] presenti sul sito  dell'"Agenzia nazionale per l'amministrazione e la destinazione dei beni sequestrati e confiscati alla criminalità organizzata". Si tratta di un processo realizzato con import.io, documentato [qui](https://github.com/spaghetti-open-data/beni-confiscati-aperti/wiki/Tutorial-scraping).

La pulizia dei dati è stata realizzata essenzialmente con OpenRefine e [SpatiaLite-gui](https://www.gaia-gis.it/fossil/spatialite_gui/index). Il primo non ha bisogno di presentazione, il secondo è un'interfaccia per l'estensione spaziale di sqlite; c'era bisogno di un db relazione per fare un po' di JOIN, e c'era bisogno di farli anche con oggetti spaziali (limiti amministrativi di Comuni, Province e Regioni).

I dataset che abbiamo prodotto sono stati archiviati in CSV e JSON, e abbiamo colto l'occasione per scoprire anche il mondo dei [Data Packages](http://data.okfn.org/doc/data-package) di OKFN ed applicarlo. Il db dei beni immobili si può visualizzare come Data Package.

Per la parte di presentazione abbiamo scelto, per questa prima uscita, di pesare tutto lato client, e non usiamo niente di più di HTML/CSS/Javascript. Il tutto un po' deriva dalla scelta fatta a Bologna di utilizzare le faccette di Simile Exhibit 3 per sfogliare il dataset, decisione presa per un po' di esperienza che c'era sul tavolo e con la benedizione di fratello Matteo Brunati. Il maestro d'ascia di Exhibit è stato Massimo. [Qui](https://github.com/spaghetti-open-data/beni-confiscati-aperti/wiki/Tutorial-Exhibit-3.0) c'è la documentazione dell'uso di Exhibit.

Sempre lato client un altro strumento utilizzato è stato Leaflet, che abbiamo scelto per renderizzare delle classiche coroplete a partire dal tutorial ufficiale. 

Gianluca si è occupato di mettere insieme la presentazione del progetto, facendo un bel lavoro sia dal punto di vista estetico che cercando di alleggerire tutta questa roba buttata lato client. Ci teneva che il tutto fosse anche "sexy".

L'ambiente di lavoro condiviso è stato GITHUB, che si è confermato un grande strumento; Massimo, uno dei redattori principali del wiki, ci ha scritto un'altro piccolo tutorial. Oltre a essere il luogo di condivisione del codice, è anche - tramite le gh-pages - lo spazio di hosting dell'attuale dimostratore.

La documentazione del lavoro è quasi tutta in questo wiki in cui segnalo altre tre pagine: la pagina su [Perché Confiscati Bene](https://github.com/spaghetti-open-data/beni-confiscati-aperti/wiki/Perch%C3%A9-Confiscati-Bene), quella già citata su Exhibit e quella di Alberto sull'[Energia potenziale dei beni confiscati](https://github.com/spaghetti-open-data/beni-confiscati-aperti/wiki/Energia-potenziale-dei-beni-confiscati).

Questa concetto nasce da uno stimolo di Chiara Ciociola (grazie), che poi abbiamo sviluppato in una discussione sulle issues di GitHub (soprattutto Alberto) e che ha portato alla realizzazione di due mappe coroplete ([ecco quelle per provincia](http://blog.spaziogis.it/static/confiscatibene/epbc-province.html#5/42.138/12.832)). Come vedete dall'URL esterno, questo è un lavoro ancora in costruzione e che dobbiamo finire di documentare ed esporre in termini di dati. Per fare questa cosa abbiamo utilizzati i dati censimento ISTAT 2011 per il settore non-profit.

Per affinare il calcolo di questa Energia Potenziale abbiamo pensato di metterci dentro anche il valore dei beni e Nelson ha scovato un PDF denominato "Territorialità del livello delle quotazioni immobiliari". Ne abbiamo fatto lo scraping e lo trovate qui. Ad oggi non siamo ancora riusciti ad utilizzarlo, ma lo consideriamo un bel frutto di questo lavoro.

A proposito di ISTAT, un grazie a Vincenzo Patruno che ho disturbato più volte. Sia perché non ero buono io a fare certe cose, sia per qualche piccola lacuna sui dataset originali; Vinc è stato sempre di grande aiuto, e ISTAT si è dimostrata molto in ascolto.

A proposito di lavori in corso:
* Piersoft si è speso molto per fare delle mappe dinamiche (avrete visto i suoi tweet) a "pallini". Per il momento abbiamo pubblicato nell'interfaccia ufficiale soltanto le coroplete; essenzialmente per motivi di organizzazione e tempo. Ora che è tutto finalmente abbozzato in modo presentabile, metteremo tutto in ordine.
* Patrick ha preparato un accesso REST al dataset dei beni. Dobbiamo aggiornarlo alla versione utile del dataset e poi ve ne daremo notizia
* Cristiano produrrà la versione RDF dei due dataset
dobbiamo pubblicare dati sulle aziende confiscate (al momento soltanto i beni immobili)

Il sito dell'ANBSC è un sito al momento quasi "morto" e che espone dati non di grandissima qualità. Questo un po' lo abbiamo anche ereditato. Il tema dell'agenzia è un tema caldissimo e per ora ne trovate traccia sul web. Cristina e Lucia stanno raccogliendo un po' di rassegna stampa qui (faremo l'embed di tutto questo).

Tutto il gruppo di lavoro a Bologna si è speso anche per costruire un datamodel per un sito che contenesse molti più dettagli sul singolo bene confiscato. Questa parte di lavoro è un po' più indietro, ma è qualcosa che nessuno di noi vuole abbandonare.

Nei prossimi giorni, inizieremo a dare diffusione della cosa e a dialogare con tutti quelli che fanno già da tempo cose meritorie su questo tema di importanza enorme. Vorremmo provare sia ad essere un po' da stimolo per l'Agenzia, che d'aiuto per chi ci mette già tempo e la faccia.

Grazie al team di lavoro per il lavoro fatto e per l'energia che ha messo in circolo, grazie ad Alberto per avermi proposto di gestire questo hackathon e grazie a SOD per essere un incubatore di occasioni come queste.
