Ad oggi un numero crescente di applicazioni utilizzano i **webhook** ovvero delle pagine dinamiche appositamente create per interagire con altre applicazioni.

Un esempio su tutti sono i Bot di [Telegram](https://web.telegram.org/) che servono per automatizzare messaggi provenienti da altre fonti come Twitter; Facebook; etc...

**Trimgle** offre la possibilità di inviare un ping ad uno di questi webhook oppure più semplicemente ad una qualsiasi pagina web, per aggregare le informazioni utilizza dei marker : 

* **{%l} {%t}** 
    + Rispettivamente per l'url e il titolo del link sottoposto a monitoraggio
* **{%p}** 
    + Per il testo sottoposto a monitoraggio

Se ad esempio volessimo inviare le informazioni raccolte ad una pagina web di nostro interesse potremmo inserire uno o più link di questo tipo : 

`http://miodominio/miapagina.php?link={%l}&titolo={%t}` oppure per il testo `http://miodominio/miapagina.php?testo={%p}`

L'invio del ping verrà effettuato per ogni nuova informazione ricevuta per ogni link inserito ( _uno per riga_ )


