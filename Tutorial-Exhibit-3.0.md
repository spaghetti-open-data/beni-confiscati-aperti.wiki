http://simile-widgets.org/exhibit3/
# Cos'è Exhibit
Exhibit consente di creare facilmente pagine web con funzionalità avanzate di filtraggio e ricerca testuale, con mappe interattive, timelines e altre visualizzazioni. Questa versione 3.0 ha due modalità distinte: una _Scripted_ per costruire piccoli Exhibits funzionanti direttamente nel browser, e una _Staged_ per creare Exhibits server-based.
Noi utilizziamo la modalità _Scripted_.
n.b.: la versione 3.0 è attualmente in fase di sviluppo e alcune funzionalità non sono completamente implementate (vedi [qui](https://github.com/simile-widgets/exhibit/wiki/Previous-Release-Comparison))
# Prerequisiti
La versione _scripted_ si appoggia alle librerie javascript fornite dal progetto, quindi non è necessario installare nulla, basta richiamare lo script della libreria dal codice html della pagina
L'unica nota: sembra che se eseguito da un html in locale (_file_ o anche _localhost_) la libreria non si carica. E` quindi indispensabile pubblicare la pagina html in un server web accessibile da un URL (es. www.nomesito.com/nomepagina.html)
Tutta l'elaborazione dati avviene quindi da browser senza alcuna elaborazione lato server.
# Utilizzo
Le note che seguono permettono di realizzare velocemente una pagina con Exhibit funzionante. E` una base che può essere integrata facilmente, anche prendendo esempio dal codice di siti esistenti che usano Exhibit.
## Dati
Exhibit 3.0 legge nativamente dati in formato JSON. Nella sezione Tools trovate alcuni software che permettono di creare files Json a partire dai formati più diffusi, come Excel o csv. Exhibit in questa sua nuova versione è molto rigido nella validazione del file in ingresso, che quindi per funzionare deve essere perfettamente aderente agli standard.
Altro punto fondamentale: i dati devono avere un campo "type" che distinguerà le varie tipologie di dati (potrebbe essere, ad esempio: "persona", "cosa", "animale").
Quindi, una volta caricato il file di dati nel webserver, nella sezione `<head>` del codice html della pagina va inserito il codice che lo richiama:
`<link href="dati/beni_confiscati.json" type="application/json" rel="exhibit-data" />`
## Librerie Javascript
Per un utilizzo immediato, basta riferirsi alla libreria ospitata dal progetto (a regime si potrebbe ospitare le librerie nel proprio spazio web). Bisogna inserire il codice seguente nella sezione `<head>` del codice html della pagina. Se si vogliono visualizzare viste particolari (ad esempio, le mappe) bisogna indicare il riferimento anche alle specifiche librerie.
`<!-- caricamento motore Exhibit -->
    <script src="http://api.simile-widgets.org/exhibit/current/exhibit-api.js"></script>
<!-- di seguito eventuali estensioni necessarie -->
    <link rel="exhibit-extension" href="http://api.simile-widgets.org/exhibit/current/extensions/map/map-extension.js"/>`

## Implementazione viste
A questo punto, nella sezione <body> dell'html, è possibile richiamare direttamente le viste disponibili.
La più semplice è la TabularView, inseribile così:
`<div data-ex-role="exhibit-view"
data-ex-label="Tabella"
data-ex-view-class="Exhibit.TabularView"
data-ex-columns=".COD_REG, .COD_PRO, .comune, .tipo_scr"
data-ex-column-labels="Regione, Provincia, Comune, Categoria"
data-ex-paginate="true"
></div>`
nel dettaglio:
* `data-ex-role="exhibit-view"` definisce che il <div> deve essere interpretato come un elemento di Exhibit
* `data-ex-view-class="Exhibit.TabularView"` dice che il tipo di vista è una Tabella
* `data-ex-label="Tabella"` è l'etichetta/titolo che vogliamo appaia
* `data-ex-columns=".COD_REG, .COD_PRO, .comune, .tipo_scr"` indica i campi (colonne) come sono registrate nel file di dati 
* `data-ex-column-labels="Regione, Provincia, Comune, Categoria"` assegna dei nomi "leggibili" alle colonne di cui sopra
* `data-ex-paginate="true"` per database molto corposi, imposta una visualizzazione a pagine per non avere elenchi lunghissimi.

Salvando il file html così ottenuto nel webserver, potrà essere aperto con un normale browser per avere una prima semplice pagina funzionante con Exhibit.