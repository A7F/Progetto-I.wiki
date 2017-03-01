Il programma è stato progettato con architettura MVC (model-view-controller).
Il controller è la classe `restaurant.Restaurant.java` mentre le viste sono tutte definite nel package `graphics`. Il modello si trova nel package `restaurant`.

Il controller è di tipo Observable in modo da notificare al modello i cambiamenti di stato, quindi fra i pattern utilizzati c'è anche l' Observer: è stato usato anche il pattern Singleton per aumentare la sicurezza del programma ed istanziare una sola volta la procedura di login, oltre che per altre classi.

Il programma è stato progettato per operare localmente dunque la base di dati non utilizza connessioni remote.

##Formattazione dei file
Il **file json** contenente le configurazioni ha la segente struttura:
```json
{
    "app_name": "app name",
    "this_path": "./data/appConfig.json",
    "exit_state": 0,
    "snapshot_seconds": 5000,
    "table_number": 5,
    "menu_path": "./data/menu.txt",
    "def_dbuser": "root",
    "def_dbpw": "",
    "def_dburl": "jdbc:mysql://localhost:3306/ristorante?relaxAutoCommit=true",
    "def_lang": "IT",
    "restaurant_name": "restaurant name"
}
```
_app_name_: il nome dell' applicazione

_this_path_: percorso del file di configurazione stesso

_exit_state_: stato di uscita dell' applicazione. 0 se chiusa correttamente.

_snapshot_seconds_: delay fra salvataggi di backup

_table_number_: numero dei tavoli da istanziare all' avvio dell' applicazione

_menu_path_: percorso del file menu

_def_dbuser_: nome utente default per la connessione al database locale

_def_dbpw_: password default per la connessione al database locale

_def_dburl_: url default di connessione al database

_def_lang_: lingua di default

_restaurant_name_: nome del ristorante


Il **file di menu** ha la seguente struttura:

`menuelement_name    prezzo    tipo    descrizione`

Gli spazi indicano una tabulazione `\t`. Una riga valida può essere:

`Pasta alla Carbonara	7	PRIMO	Spaghetti con uovo e pancetta.`