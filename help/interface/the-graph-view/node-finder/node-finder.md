---
helpx_url: "https://helpx.adobe.com/it/substance-3d-designer/interface/the-graph-view/node-finder.html"
breadcrumb-title: ""
description: Utilizzare Ricerca nodi per individuare e cercare rapidamente i nodi nei grafici Substance per una navigazione efficiente.
helpx_creative_field: ""
helpx_description: Designer > Interface > The graph view > Node finder
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Ricerca nodi
user-guide-description: ""
user-guide-title: ""
source-git-commit: e211d53716b280fb2d5681d7802047294efff6a8
workflow-type: tm+mt
source-wordcount: '1286'
ht-degree: 0%
---

# Ricerca nodi

![Barra degli strumenti Ricerca nodi](node-finder.resources/node-finder-toolbar.png "Barra degli strumenti Ricerca nodi")

Lo strumento Ricerca nodi consente di eseguire una **ricerca di nodi e variabili** mediante una query di testo.\
Tutti i nodi che non corrispondono alla query vengono disattivati per rendere visibili i risultati.

La query può soddisfare uno qualsiasi dei seguenti criteri:

* **identificatore di un grafico** a cui fa riferimento un nodo di istanza
* **identificatore di una variabile o di un parametro esposto** utilizzato in una funzione di parametro di nodo
* **UID** di un nodo (identificatore univoco)
* **etichetta** di un nodo

La ricerca può attraversare [istanze del grafico](../../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) in modo ricorsivo, in modo da poter trovare nodi e variabili in [grafici secondari](../../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md).\
Se non si è certi del termine esatto da cercare, è disponibile un&#39;opzione di ricerca non definita per applicare una tolleranza alla query.

## Interfaccia

Nella vista Grafico, il Nodo Finder si trova all’estrema destra della barra degli strumenti principale.\
Premi **Ctrl+F** (Windows) / **Cmd+F** (macOS) per attivare il campo query della barra degli strumenti Ricerca nodi e iniziare a cercare.

**Esegue la ricerca nei grafici incrociati**. In altre parole, una ricerca rimane attiva quando si aprono grafici tramite queste azioni:

* Nodo istanza: apri riferimento nel contesto (Ctrl+E/Cmd+E) (*Nota:* la modifica del grafico nel contesto deve essere abilitata in Modifica > Preferenze > Grafico)
* Elaboratore pixel: Modifica funzione (Ctrl+E/Cmd+E)
* Processore di valori: Modifica funzione (CTRL+E/Cmd+E)
* FX-Map: Modifica grafico FX-Map (Ctrl+E/Cmd+E)
* Parametri nodo: funzione Modifica

![Ricerca nodi: esplorazione grafici durante la ricerca](node-finder.resources/node-finder-traversal.gif "Ricerca nodi: esplorazione grafici durante la ricerca"){zoomable="yes" align="center"}

### Query

![Campo query di ricerca nodi](node-finder.resources/node-finder-query-field.png "Campo query di ricerca nodi")

I termini di ricerca possono essere digitati in questo campo e il pulsante freccia apre un elenco di suggerimenti di query che includono alcune delle variabili disponibili nel contesto corrente.

Ulteriori informazioni sulle query che è possibile eseguire nella sezione [Query di ricerca](#search-query) seguente.

### Tipo di nodo

![Tipo di nodo](node-finder.resources/node-finder-node-types.png "Tipo di nodo") Questo pulsante consente di filtrare i risultati della ricerca in modo da mantenere solo un tipo specifico di nodi.

Si noti che tutti i nodi di istanza sono dello *stesso tipo* di nodo, ovvero del tipo &#39;instance&#39;, mentre i nodi atomici sono del proprio tipo.

+++ Tipi di grafici

L’elenco è contestuale al tipo di grafico corrente.

<table>
<tr style="border: 0;">
<td width="40%" style="border: 0;" align="center">

![Tipi di nodo (composizione)](node-finder.resources/node-finder-types-compositing.png "Tipi di nodo (composizione)"){align="center"}

*Tipi di nodo per la composizione dei grafici*

</td>
<td width="40%" style="border: 0;" align="center">

![Tipi di nodo (funzione)](node-finder.resources/node-finder-types-function.png "Tipi di nodo (funzione)"){align="center"}

*Tipi di nodo per i grafici delle funzioni*

</td>
<td width="20%" style="border: 0;" align="center">
</td>
</tr>
</table>

+++

+++ Ricerca per tipo di nodo

![Ricerca nodi: ricerca per tipo &#39;Livelli&#39; (composizione)](node-finder.resources/node-finder-compositing-levels.png "Ricerca nodi: ricerca per tipo &#39;Livelli&#39; (composizione)"){zoomable="yes"}\
*Ricerca del tipo di nodo &#39;Livelli&#39; in un grafico a Substance*

![Ricerca nodi: ricerca per tipo &#39;Swizzle float 3&#39; (funzione)](node-finder.resources/node-finder-functions-swizzle.png "Ricerca nodi: ricerca per tipo &#39;Swizzle float 3&#39; (funzione)"){zoomable="yes"}\
*Ricerca del tipo di nodo &#39;Swizzle float 3&#39; in un grafico della funzione Substance*

+++

### Opzioni di ricerca

<table>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

Il pulsante <b>Opzioni di ricerca ![](node-finder.resources/node-finder-search-options.png)</b> consente di aprire un elenco delle impostazioni utilizzate per la ricerca che è possibile attivare e disattivare.

Ulteriori informazioni su queste opzioni sono disponibili nella sezione Opzioni di ricerca riportata di seguito.

</td>
<td width="30%" style="border: 0;" valign="top">

![Opzioni di ricerca Node Finder](node-finder.resources/node-finder-search-options-open.png "Opzioni di ricerca Node Finder"){zoomable="yes"}

</td>
</tr>
</table>

## Query di ricerca

Per trovare i nodi, una query di testo viene confrontata con le proprietà dei nodi elencate di seguito.

>[!NOTE]
>
> La query deve essere digitata tenendo presente le seguenti avvertenze:
> 
> * La ricerca non fa distinzione tra maiuscole e minuscole. Ad esempio, &#39;etichetta nodo personale&#39; e &#39;etichetta nodo personale&#39; restituiscono gli stessi risultati.
> * Gli spazi prima e dopo la query vengono ignorati.
> * Non è possibile eseguire più query contemporaneamente nello stesso grafico. Ad esempio, &quot;sfocatura livelli&quot; non corrisponderà a entrambi i nodi &quot;Livelli&quot; e &quot;Sfocatura&quot;. Analogamente, gli operatori logici non sono supportati.

<table>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### Identificatori del grafico dell’istanza

È possibile trovare [nodi di istanza](../../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) utilizzando l&#39;<b>identificatore</b> dei grafici a cui fanno riferimento.

</td>
<td width="30%" style="border: 0;" valign="top">

![Ricerca nodi: ricerca per identificatore grafico](node-finder.resources/node-finder-functions-identifier.png "Ricerca nodi: ricerca per identificatore grafico"){zoomable="yes"}\
*Fare clic sull&#39;immagine per ingrandirla*

</td>
</tr>
</table>

+++ Identificatore in Esplora risorse

I grafici sono elencati in base ai relativi identificatori in Esplora risorse.

![Esplora risorse: contenuto pacchetto](node-finder.resources/explorer-package-simple.png "Esplora risorse: contenuto pacchetto"){zoomable="yes"}

+++

+++ Identificatore nella descrizione comando del nodo dell&#39;istanza

La descrizione dei nodi di istanza include l&#39;identificatore del relativo grafico di riferimento.

![identificatore di grafico nella descrizione del nodo dell&#39;istanza](node-finder.resources/node-finder-compositing-identifier.png "identificatore di grafico nella descrizione del nodo dell&#39;istanza"){zoomable="yes"}

+++

<table>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### Parametri e variabili esposti

La ricerca può essere eseguita direttamente nell&#39;identificatore di [parametri esposti](../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md) o in qualsiasi altra variabile.

</td>
<td width="30%" style="border: 0;" valign="top">

![Ricerca nodi: variabili nodo](node-finder.resources/node-finder-compositing-variable.png "Ricerca nodi: variabili nodo"){zoomable="yes"}\
*Fare clic sull&#39;immagine per ingrandirla*

</td>
</tr>
</table>

+++ Suggerimenti per query

Il campo di query può essere espanso per visualizzare un elenco di suggerimenti.

<table>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

Queste includono [variabili incorporate](../../../function-graphs/variables/system-variables/system-variables.md) disponibili per il tipo di grafico corrente, nonché identificatori dei parametri esposti del grafico.

</td>
<td width="30%" style="border: 0;" valign="top">

![Suggerimenti per le query di ricerca nodi](node-finder.resources/node-finder-available-query-suggestions.png "Suggerimenti per le query di ricerca nodi"){zoomable="yes" align="center"}\
*Fare clic sull&#39;immagine per ingrandirla*

</td>
</tr>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

L&#39;identificatore di parametri esposti può anche essere copiato o modificato direttamente nelle [proprietà del grafico Substance](../../../compositing-graphs/graph-parameters/graph-parameters.md).

</td>
<td width="30%" style="border: 0;" valign="top">

![Ricerca nodi: parametri esposti](node-finder.resources/node-finder-compositing-exposed-parameter.png "Ricerca nodi: parametri esposti"){zoomable="yes"}\
*Fare clic sull&#39;immagine per ingrandirla*

</td>
</tr>
</table>

+++

+++ Ricerca di una variabile da un avviso/errore della console

Quando un grafico presenta errori o avvisi generati da una <b>variabile</b> utilizzata da un nodo, passare a <b>Windows > Console</b> per visualizzare il messaggio di errore/avviso completo che includerà la variabile. È quindi possibile copiare e incollare questa variabile nel campo di query Node Finder per individuare rapidamente il nodo che causa il problema.

Le variabili possono anche essere copiate direttamente dai dati XML nel file SBS utilizzando qualsiasi editor di testo.

![Ricerca nodi: ricerca variabile da avviso/errore console](node-finder.resources/node-finder-console-identifier.png "Ricerca nodi: ricerca variabile da avviso/errore console"){zoomable="yes" align="center"}

+++

+++ Ottieni/Imposta nodi

Quando si cerca una variabile in un grafico, inclusi i parametri esposti, la ricerca evidenzierà tutti i nodi in cui un nodo [Get](../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/get-nodes/get-nodes.md) o [Set](../../../function-graphs/fxmaps/using-functions-in-fxmaps/using-the-set-sequence/using-the-set-sequence-nodes.md) utilizza tale variabile in una qualsiasi delle funzioni dei parametri del nodo.

![Ricerca nodi: ricerca di una variabile corrisponde a Recupero nodi che la utilizzano](node-finder.resources/node-finder-exposed-parameter-01.gif "Ricerca nodi: ricerca di una variabile corrisponde Recupero nodi che la utilizzano"){zoomable="yes" align="center"}

+++

<table>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### UID nodo

Ogni nodo di un grafico ha un numero di identificatore univoco (UID) che può essere utilizzato per cercare quel nodo.

</td>
<td width="30%" style="border: 0;" valign="top">

![Ricerca nodi: ricerca per UID](node-finder.resources/node-finder-compositing-uid-search.png "Ricerca nodi: ricerca per UID"){zoomable="yes"}\
*Fare clic sull&#39;immagine per ingrandirla*

</td>
</tr>
</table>

+++ Copia dell&#39;UID di un nodo

L&#39;UID di un nodo può essere copiato negli Appunti dal relativo menu di scelta rapida.

L&#39;azione copia l&#39;UID in questo formato: `uid=1234567890`

![Ricerca nodi: azione UID del nodo di copia](node-finder.resources/node-finder-compositing-uid-copy.png "Ricerca nodi: azione UID del nodo di copia"){zoomable="yes"}

+++

+++ Ricerca di un UID nodo da un avviso/errore della console

Quando un grafico presenta errori o avvisi generati da un nodo, accedete a Windows > Console per visualizzare il messaggio di errore/avviso completo che includerà l&#39;<b>UID</b> del nodo. Puoi quindi copiare e incollare questo UID nel campo di query Trova nodi per individuare rapidamente il nodo che causa il problema.

Gli UID dei nodi possono anche essere copiati direttamente dai dati XML nel file SBS utilizzando qualsiasi editor di testo.

![Ricerca nodi: ricerca dell&#39;UID del nodo dalla console](node-finder.resources/node-finder-console-uid.png "Ricerca nodi: ricerca dell&#39;UID del nodo dalla console"){zoomable="yes" align="center"}

+++

### Etichetta nodo

I nodi possono essere trovati anche utilizzando le relative etichette.

La ricerca di nodi specifici è particolarmente efficace quando si utilizza l&#39;etichetta esatta con la ricerca fuzzy disattivata.

## Opzioni di ricerca

<table>
<tr style="border: 0;">
<td width="100.00%" style="border: 0;" valign="top">

Il pulsante <b>Opzioni di ricerca ![](node-finder.resources/node-finder-search-options.png)</b> consente di attivare/disattivare le modalità <b>ricorsiva</b> e <b>sfocata</b> per la ricerca dei nodi.

Entrambe le opzioni possono essere attivate contemporaneamente.

</td>
<td width="33.33%" style="border: 0;" valign="top">

![Opzioni di ricerca Node Finder](node-finder.resources/node-finder-search-options-open.png "Opzioni di ricerca Node Finder"){zoomable="yes"}

</td>
</tr>
</table>

### Modalità ricorsiva

Abilita questa opzione affinché le ricerche attraversino [istanze del grafico](../../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) per includere i risultati da [grafici secondari](../../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md).

Questa opzione può essere essenziale quando si eseguono operazioni di risoluzione dei problemi grafici, se è necessario trovare un nodo in base all&#39;UID acquisito da un messaggio di avviso o di errore nella Console.

![Ricerca nodi: ricerca ricorsiva](node-finder.resources/node-finder-recursion-01.png "Ricerca nodi: ricerca ricorsiva"){zoomable="yes" align="center"}

*La query a destra evidenzia il nodo di istanza sottostante perché il grafico a cui fa riferimento a sinistra contiene corrispondenze per la query*

+++ Esempio 1

![Ricerca nodi: esempio di ricerca ricorsiva 1](node-finder.resources/node-finder-recursion-01.gif "Ricerca nodi: esempio di ricerca ricorsiva 1"){zoomable="yes"}

Un nodo di istanza fa riferimento a un grafico in cui più nodi corrispondono alla query.

+++

+++ Esempio 2

![Ricerca nodi: esempio di ricerca ricorsiva 2](node-finder.resources/node-finder-recursion-02.gif "Ricerca nodi: esempio di ricerca ricorsiva 2"){zoomable="yes" align="center"}

Se si abilita l&#39;opzione &#39;Recursive search&#39;, viene evidenziato il nodo di istanza che fa riferimento a un grafico in cui un nodo di Elaboratore pixel utilizza una variabile che corrisponde alla query.

+++

### Modalità fuzzy

In caso di dubbi sull&#39;ortografia esatta di una query, questa opzione consente di attivare una <b>tolleranza</b> nei risultati.

Si noti che l&#39;utilizzo di questa opzione può causare corrispondenze indesiderate.

![Ricerca nodi: modalità fuzzy](node-finder.resources/node-finder-functions-fuzzy.png "Ricerca nodi: modalità fuzzy"){zoomable="yes" align="center"}
