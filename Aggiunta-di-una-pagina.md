**Trimgle** a differenza di altre [applicazioni simili](https://alternativeto.net/software/trimgle/) non utilizza le immagini per determinare se qualcosa sia cambiato, utilizza le informazioni presenti nella pagina di nostro interesse, sempre a differenza di altri non utilizza un timer per ogni singolo monitoraggio ma ne utilizza solo 4 ( _5/15/30/60 minuti_ ) per ridurre l'impatto sulle prestazioni del browser risultando più veloce e snello.

Ad ogni interazione effettua un ping alla pagina da monitorare e ne filtra il contenuto in base alle informazioni che ci servono e alle regole che noi abbiamo impostato.

### _Aggiunta di una pagina_
I comandi per interagire con **Trimgle** risiedono nelle opzioni di pagina, ovvero cliccando con il tasto destro del mouse

![Opzioni](https://i.imgur.com/NmLrwqC.png)

* **Link univoco**
    + Un link specifico in una specifica posizione, ogni elemento html viene nidificato in altri elementi, il percorso che parte dal tag `<html>` a quel specifico elemento ne determina la sua unicità, utile se si vuole monitore oltre che al contenuto anche la struttura di un documento
* **Link generico**
    + In una lista ordinata ci sono elementi simili come ad esempio i risultati di una ricerca su Google, questa opzione è utile se si vogliono monitorare i risultati in una unica azione senza scegliere ogni volta un link per volta e se non interessa monitorare la struttura del documento
* **Testo univoco e Testo generico**
    + Identici ai precedenti con la differenza che anziché monitorare dei link si sceglie di monitorare solo il testo
* **JSON**
    + Questa scelta è rivolta agli utenti con conoscenze informatiche avanzate, utile per monitorare i risultati in formato JSON di un servizio REST API
* **Esperto**
    + Senza utilizzare il mouse per scegliere un elemento con questo comando si può inserire un [selettore jQuery](https://www.google.it/search?q=selettore+jQuery&oq=selettore+jQuery&aqs=chrome..69i57&sourceid=chrome&ie=UTF-8) personalizzato
* **Cache**
    + Molti siti non consento di inserire parametri aggiuntivi alle richieste GET, **Trimgle** utilizza un meccanismo che consente di avere sempre i dati aggiornati, questo meccanismo aggiunge nei parametri `trimgle=<timestamp>` ogni volta con valore diverso, questo comando comunica a **Trimgle** di non adottare questo meccanismo, in sintesi aggiunge in questo caso un hash `#trimgle` all'url della pagina


Utilizzeremo uno scenario dove la pagina che contiene le informazioni che ci servono sia [questa](https://www.google.it/search?safe=off&q=Trimgle&oq=Trimgle&gs_l=psy-ab.3..35i39k1j0i13k1l3.460914.461848.0.462198.7.7.0.0.0.0.271.1352.0j4j3.7.0....0...1.1.64.psy-ab..0.7.1344...0j0i131k1j0i10k1.0.snNyzByZFag) ovvero una ricerca su Google, vogliamo raccogliere i link restituiti per sapere se ne verranno aggiunti di nuovi, quindi, impartiamo un comando **Link generico**

![Opzioni](https://i.imgur.com/WEelLH2.png)

**Trimgle** prepara la pagina per metterci in condizione di selezionare le informazioni necessarie, questo passaggio è molto importante, bisogna sapere che altre estensioni aggiungono contenuti a seconda della pagina ad esempio [WOT](https://chrome.google.com/webstore/detail/wot-web-of-trust-website/bhmmomiinigofkjcapegjjndpbikblnp) aggiunge una icona per far sapere all'utente se un link ha un feedback positivo o meno, queste modifiche al sorgente della pagina potrebbero compromettere il corretto funzionamento di **Trimgle** per fronteggiare questo problema si prepara la pagina rimuovendo tutte quelle informazioni che non c'entrano nulla con la pagina portandolo al sorgente originale in oltre rimuove anche altri oggetti che non potrebbero essere monitorati per questioni di sicurezza come gli `<iframe>`

![Scegliere i links](https://i.imgur.com/alsWLKL.png)

**Muovendo il mouse** si evidenziano le informazioni aggregate automaticamente per aiutarci a scegliere con chiarezza cosa vogliamo monitorare, una volta posizionato il mouse sui contenuti che desideriamo possiamo fare click per selezionarli, **Trimgle** effettuerà dei test per verificare che la scelta sia idonea al servizio di monitoraggio e in fine ci avverte dell'esito, in questo caso aggiungerà la pagina con i nostri comandi nella scaletta di monitoraggio con una frequenza iniziale di 30 minuti