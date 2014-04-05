# Perché questo tutorial
Al tavolo sui Beni Confiscati di #SOD14 bisognava condividere informazioni e prototipi tra i partecipanti, a loro volta divisi in sottogruppi. Si è usato Google Drive per i documenti ed i DB di partenza, ma poi serviva un sistema per prototipare il sito e condividere le modifiche.
Così è nato questo repository su GitHub. Ed è anche emerso che diversi partecipanti (programmatori o meno) non avevano mai usato questo strumento. Usiamo questa pagina per inserire un po' di informazioni pratiche sull'utilizzo di GitHub.
# Cos'è GitHub
In generale, Git è un sistema per gestire le modifiche al codice sorgente da parte di singoli o gruppi di lavoro anche grandi. Il software tiene traccia di ogni modifica fatta al codice permettendo di avere uno storico e di ritornare, se necessario, sui propri passi. Poi ci sono funzioni ulteriori, come ad esempio il _fork_ che permette di prendere un repository di partenza e partire da lì per creare un software anche del tutto diverso e distinto.
# Pronti a partire!
Un canovaccio da seguire per essere subito operativi con GitHub. No frills!
## Windows
Riporto 3 punti per l'installazione (tradotti da [qui](https://help.github.com/articles/getting-started-with-github-for-windows))
1. Si scarica e si installa il client: [windows.github.com](https://windows.github.com/)
2. Quando fai partire l'app, potrai scegliere se usare un account GitHub esistente o crearne uno nuovo.
3. A sinistra trovi il tuo account GitHub, e le organizzazioni di cui fai parte. Cliccando su un nome ti mostra i repository disponibili. Cliccando su _clone_ scarica la repository nel tuo PC.
4. Nel caso di Confiscati Bene, per prima cosa devi chiedere a qualcuno di Spaghetti Open Data

A questo punto si è operativi. Una volta trovato il repository _spaghetti-open-data_/_beni-confiscati-aperti_ questo va clonato. Il programma crea (di solito in Documenti/GitHub) una cartella che clona quanto è nel repository online.
Nel caso di _beni-confiscati-aperti_ bisogna aver cura, in alto a destra, di scegliere la branch giusta, ovvero attualmente si lavora su _gh-pages_ che è la branch che permette di vedere i files all'URL pubblico: [http://spaghetti-open-data.github.io/beni-confiscati-aperti/](http://spaghetti-open-data.github.io/beni-confiscati-aperti/)
### Commit
Attenzione: da ora in poi ogni modifica che fate sui files nella cartella clonata, viene monitorata da GitHub.
Se siete sicuri di aver completato una modifica ad un file, dovete mandare il commit.
Per far questo ci sono 2 passaggi:
1. Sulla sinistra, in alto è indicato che ci sono delle modifiche ancora da confermare. Bisogna indicare un titolo descrittivo della modifica e una breve descrizione opzionale, e poi confermare. Ma non basta!
2. Bisogna sincronizzare col repository remoto. Questo si fa cliccando sul pulsante Sync in alto a destra.
Fatto questo, tutto sarà sincronizzato e non dovrebbero più risultare modifiche _uncommitted_.

*Attenzione!* se non siete sicuri di volere "scrivere" direttamente sul branch principale, createvi un vostro branch. Questo permette di fare qualunque modifica senza toccare il codice su cui stanno lavorando gli altri. Quando avete una modifica che vorreste vedere incorporata nel codice del ramo principale (detto "master"), potete fare una richiesta di pull dal sito gitbub.com. Dal punto di vista tecnico non cambia niente, ma si dà un grado di controllo in più allo sviluppatore principale del progetto. 


## Mac
> 1. Si scarica e si installa il client: [mac.github.com](https://mac.github.com/)
> 2. Quando lanci l'app, devi agganciarla a un account su github.com. Questo si fa cliccando su GitHub (nel menu) => Preferenze => Account.
> 3. A sinistra trovi il tuo account GitHub, e le organizzazioni di cui fai parte. Cliccando su un'organizzazione, la finestra principale (a sinistra) ti mostra i repository disponibili. Il tasto su _Clone to computer_ crea un duplicato della repository in locale sul Mac.
## Linux
TO DO
