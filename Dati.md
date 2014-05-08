I dati di base utilizzati da questo sito dimostrativo sono raccolti nella cartella `dati/` del [branch gh-pages](https://github.com/spaghetti-open-data/beni-confiscati-aperti/tree/gh-pages)

I files effettivamente utilizzati dalla pagina sono nella cartella `js/data/` sempre del _branch gh-pages_.

# Accesso tramite REST API

<pre>
###################################################################
Ci sono tre 'views' per accentrare i dati

- countCategoria
- countSottocategoria
- statobySottocategoria

###################################################################
##            Cloudant-DB 'beni-confiscati-aperti'
###################################################################

# primi 10 documenti
https://opps.cloudant.com/beni-confiscati-aperti/_all_docs?include_docs=true&limit=10

###################################################################
##         View 'countCategoria'
###################################################################

function(doc) {
  emit([doc.Categoria, doc.NOME_REG, doc.NOME_PRO, doc.NOME_COM], 1);
}

# reduce 'sum'

# doc.Categoria, doc.NOME_REG, doc.NOME_PRO, doc.NOME_COM
https://opps.cloudant.com/beni-confiscati-aperti/_design/stat/_view/countCategoria?group_level=4
https://opps.cloudant.com/beni-confiscati-aperti/_design/stat/_view/countCategoria?group=true

# doc.Categoria - doc.NOME_REG - doc.NOME_PRO
https://opps.cloudant.com/beni-confiscati-aperti/_design/stat/_view/countCategoria?group_level=3

# doc.Categoria - doc.NOME_REG
https://opps.cloudant.com/beni-confiscati-aperti/_design/stat/_view/countCategoria?group_level=2

# doc.Categoria
https://opps.cloudant.com/beni-confiscati-aperti/_design/stat/_view/countCategoria?group_level=1

https://opps.cloudant.com/beni-confiscati-aperti/_design/stat/_view/countCategoria


###################################################################
##         View 'countSottocategoria'
###################################################################

function(doc) {
  emit([doc.Sottocategoria, doc.NOME_REG, doc.NOME_PRO, doc.NOME_COM], 1);
}

# reduce 'sum'

# dito da 'countCategoria'


###################################################################
##         View 'statobySottocategoria'
###################################################################

function(doc) {
  emit([doc.stato, doc.Sottocategoria, doc.NOME_REG, doc.NOME_PRO,
doc.NOME_COM], 1);
}

# reduce 'sum'

https://opps.cloudant.com/beni-confiscati-aperti/_design/stat/_view/statobySottocategoria

https://opps.cloudant.com/beni-confiscati-aperti/_design/stat/_view/statobySottocategoria?group=true

https://opps.cloudant.com/beni-confiscati-aperti/_design/stat/_view/statobySottocategoria?group_level=3

https://opps.cloudant.com/beni-confiscati-aperti/_design/stat/_view/statobySottocategoria?group_level=2&startkey=[%22In%20gestione%22]&endkey=[%22Non%20confiscati%20in%20via%20autonoma%22,{}]

####################################################################
</pre>