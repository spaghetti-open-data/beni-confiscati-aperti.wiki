Exhibit può leggere e visualizzare sorgenti di dati di vari tipi. Per questa alpha noi usiamo una tabella salvata su Google Spreadsheet, ottenuta facendo un scraping del sito dell'Agenzia Nazionale dei Beni Sequestrati e Confiscati, e arricchita manualmente con alcuni campi extra. 

Se decidi di leggere i dati da un Google Spreadsheet diverso dal nostro (magari perché decidi di arricchire ulteriormente il dataset) segui [questo tutorial](http://simile.mit.edu/wiki/Exhibit/How_to_make_an_exhibit_from_data_fed_directly_from_a_Google_Spreadsheet) per collegare il codice al tuo dataset.

Attenzione: se modifichi il data model, cioè l'organizzazione della tabella in colonne, Exhibit si rompe. Per rimediare dovrai modificare il codice HTML nel file index.html.