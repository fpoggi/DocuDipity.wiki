# Descrizione generale

* **Crezione di regole** : l'utente loggato avrà la possibilità di creare le sue regole nella pagina principale e vederne il riscontro sul Sunbrust. In questa sezione sarà possibile lavorare con una regola (js e css) alla volta. Le regole possono essere private (se ancora in via di sviluppo) o pubbliche, cioè visibili a tutti e con la possibilità di essere editate e utilizzate da un altro utente. In questa sezione Le regole potranno essere salvate (sempre come private o pubbliche) e testate. Un menu a sinistra permetterà di passare dalla sezione di gestione delle regole a questa e viceversa.

* **Caricamento dinamico dei documenti** : i documenti saranno divisi in gruppi. Ogni documento apparterrà ad un gruppo (in base a cosa?) in modo tale che anche la ricerca sia più organizzata. 

* **Gestione regole da parte degli utenti (Registrazione utenti)** : In questa sezione un utente potrà registrarsi e , una volta loggato, avrà la possibilità di avere uno storico delle proprie regole private e pubbliche. Ognuna di queste può essere modificata o cancellata. Quelle private possono essere rese pubbliche. 
Si avrà anche la possibilità di avere uno storico di tutte e regole pubbliche di tutti gli utenti. Queste regole potranno essere editate da chiunque, utilizzate e salvate (con un altro nome e chiaramente un altro autore). 
Le regole potranno essere cercate, magari filtrate. Qualcosa di intuitivo e semplice collegherà questa parte di gestione con la pagina principale. (i.e. scelta un regola pubblica dallo storico da editare questa verrà caricata nella pag. principale con la possibilità di essere editata e salvata).
 
# Note su architettura

Layout modulare (bootstrap).
Il layout prevedere una pagina principale per la visualizzazione/modifica di una regola su un documento e una toolbar (o menu o altri widget da decidere) per la gestione e navigazione delle regole.

Si potrebbe usare un menu a sinistra che permette di passare dalla sezione di gestione delle regole alla finestra principale e viceversa.
Si potrebbe usare anche un campo per la ricerca delle regole. 


# Elenco preliminare requisiti

* l'utente si registra
* l'utente sceglie il documento su cui sperimentare le regole
* l'utente crea una nuova regola
* l'utente salva la sua regola come privata
* l'utente vede l'applicazione di una regola al documento corrente
* l'utente modifica una sua regola, ossia il JS e CSS
* l'utente modifica i metadati della regola, es. titolo, descrizione breve, etc.
* l'utente cambia una sua regola da privata a pubblica
* l'utente cancella una sua regola
* l'utente ha a disposizione uno storico delle proprie regole private e pubbliche
* l'utente ha a disposizione le regole pubbliche di tutti
* l'utente ricerca le regole
* l'utente visualizza la regola
* l'utente edita la regola e la salva con un altro nome

DA COMPLETARE.

# Entità principali

Ogni regola è descritta da alcune informazioni, che l'interfaccia permette di visualizzare e modificare. Potrebbero essere estese ma sicuramente prevediamo:
* Identificatore univoco della regola
* Titolo breve
* Descrizione
* Autore
* Data di creazione
* Stato: pubblica, privata

Potremmo poi pensare di aggiungere categorie o tag (folksonomie).



# Domande

* Nella pagina principale ci sarà anche li possibilità di avere tutte le regole (private e pubbliche proprie e pubbliche comuni) in modo tale da essere editate direttamente? Se si allora la parte di gestione (a parte per la cancellazione di regole e registrazione) a cosa serve se tutto il resto sarà fattibile anche la pagina principale ?

* Un possibile menu a tendina a sinistra nella principale, a parte per il login e il passaggio da un'eventuale pagina di gestione a questa e viceversa, a cosa serve?

* L'utente può caricare documenti scientifici ? o può solo visualizzarli ?