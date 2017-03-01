Il database MySQL "Ristorante" ha il seguente schema (disegnato con [questa webapp](http://ondras.zarovi.cz/sql/demo/)):

![](https://github.com/claudio-unipv/Progetto-I/blob/master/Progetto-I/image/SchemaSql.PNG)

La table Impiegati può essere popolata automaticamente con valori di default per testare il funzionamento del programma nei vari casi d'uso. Al termine della procedura di popolamento automatico avrà queste tuple:

Username | Password | Ruolo | Status
---------|----------|-------|---------
cuoco1 | passwordcuoco1 | CUOCO | false
cuoco2 | passwordcuoco2 | CUOCO | false
cameriere1 | passwordcameriere1 | CAMERIERE | false
cameriere2 | passwordcameriere2 | CAMERIERE | false
cassa1 | passwordcassa1 | CASSA | false
principale1 | passwordcapo1 | CAPO | false

Tenendo presente che le variabili di tipo boolean in MySQL sono di tipo bit (0=false, valore di default).
