**Pagina analisi consumi: https://jumpjack.github.io/electric-sources/enel-analyzer.html**

***


Da un po' di  tempo il sito Enel Energia offre una nuova interessante funzionalità:

![image](https://user-images.githubusercontent.com/1620953/190139818-2006c174-dfda-4587-b4ef-8793663450c2.png)

E' possibile leggere i dati di consumo degli ultimi mesi:

![image](https://user-images.githubusercontent.com/1620953/190139909-13264eb0-084c-42fd-8306-9e14af6d983a.png)

La cosa interessante è che sono disponibili non solo i consumi mensili e giornalieri, ma anche i consumi orari:

![image](https://user-images.githubusercontent.com/1620953/190140045-f3dbb835-dfd5-46a2-83de-2396d1d209f9.png)

Questo permette di rendersi ben conto di come e quando si hanno i consumi più alti.

La pagina è però ancora un po' "acerba", per cui, ad esempio, il valore massimo dell'asse Y varia a seconda del massimo valore visualizzato, rendendo impossibile un confronto con gli altri giorni. In più non c'è un modo per esportare i dati.

Anzi sì, c'è ma non si vede. :-)

Dopo aver effettuato l'accesso al sito, infatti, diventa funzionante questo link (che si appoggia ai cookies creati al momento dell'accesso):

    https://www.enel.it/bin/areaclienti/auth/aggregateConsumption?pod=CODICE_POD&userNumber=NUMERO_UTENZA&validityFrom=INIZIO(GGMMAAA)&validityTo=FINE(GGMMAAA)&_=TIMESTAMP

E' quindi sufficiente completarlo con codice POD e numero utenza (presi dalla bolletta) per scaricare tutte le letture orarie, anche di molti mesi: basta specificare data di inizio e fine in formato GGMMAAA, e aggiungere alla fine un valore casuale: normalmente estrapolato dall'orario, probabilmente serve ad evitare di ricevere valori vecchi presenti in cache.

I codici da usare si trovano qui:

![image](https://user-images.githubusercontent.com/1620953/190141442-bace43fb-5424-42de-b9a3-8530aade0771.png)

(Cancellare gli spazi dal numero utenza).

Inserendoli in [questa pagina](https://jumpjack.github.io/electric-sources/enel-analyzer.html), insieme alla data di inizio e fine, è possibile creare automaticamente il link; bisognerà poi incollare nella pagina stessa i dati ricevuti, e cliccare su ELABORA per ottenere grafici e dati numerici:

![image](https://user-images.githubusercontent.com/1620953/190144052-74cd0c2a-2325-4991-b281-f70722e00e49.png)

Modificando a mano il valore medio si può anche calcolare rapidamente come cambierebbero i consumi mensili ed annuali.

# Dati solari medi

L'Unione Europea mette a disposizione un tool ufficiale per calcolare i possibili rendimenti di un impianto solare, con o senza accumulo:

Per quello ad accumulo selezionare "FV autonoma":

![image](https://user-images.githubusercontent.com/1620953/191217769-885104a7-541b-485e-9e32-e45663f585f2.png)

Cliccare poi sul pulsante "mostra risultati" e sulla tab "Stato batteria":
![image](https://user-images.githubusercontent.com/1620953/191217887-df6644b0-76a8-4f6b-a92b-9696959d0e25.png)

Il grafico a barre risultante indica con che probabilità si arriverà a quel livello percentuale di batteria a fine giornata. Nella figura qui riportata era stato impostato un livello minimo di batteria del 40%; la prima barra indica ad esempio un 38% di probabilità che, nel corso dell'anno, a fine giornata la batteria abbia una carica tra il 40 e il 46%.



# Spiegazione tecnica

Utilizzando il suddetto link si ottiene un lungo file in formato JSON, così strutturato:

![image](https://user-images.githubusercontent.com/1620953/190141877-abd49951-326f-47d7-bd5f-d5bc454c20a1.png)

Esplodendolo:

![image](https://user-images.githubusercontent.com/1620953/190142995-9ee0c159-796b-4185-8a6e-fbae96c97aa5.png)

I valori veri e propri si trovano quindi al percorso **data.aggregationResult.aggregations[0].results[NUMERO GIORNO].binValules[NUMERO ORA].value** . 

