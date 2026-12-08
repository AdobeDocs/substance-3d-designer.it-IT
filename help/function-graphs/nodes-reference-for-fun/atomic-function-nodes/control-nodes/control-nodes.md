---
helpx_url: "https://helpx.adobe.com/it/substance-3d-designer/function-graphs/nodes-reference-for-function-graphs/atomic-function-nodes/control-nodes.html"
breadcrumb-title: ""
description: Accesso ai nodi di controllo nei grafici delle funzioni di Substance 3D Designer per controllare il flusso e la logica di esecuzione.
helpx_creative_field: ""
helpx_description: Designer > Function graphs > Nodes reference for function graphs > Control
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Controllo
user-guide-description: ""
user-guide-title: ""
source-git-commit: 18c89f424367002db13a6cd646228e3795ce3155
workflow-type: tm+mt
source-wordcount: '502'
ht-degree: 1%
---

# Nodi di controllo

Questa pagina descrive i nodi di [grafici di funzione](../../../../function-graphs/the-function-graph/the-function-graph.md) che controllano il *flusso di esecuzione*.

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![If...Else node](../../../../assets/IfElse_Node.jpg "If...Else node")

</td>
<td width="75%" style="border: 0;" valign="top">

## If...Else

Analogamente ai linguaggi di programmazione, l&#39;If... In caso contrario, il nodo introduce la possibilità di filtrare il risultato in base a condizioni predefinite.

</td>
</tr>
</table>

Questo nodo verrà utilizzato insieme ai [nodi logici](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/logical-nodes/logical-nodes.md) e ai [nodi di confronto](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/comparison-nodes/comparison-nodes.md) che consentono di creare la condizione da controllare.

+++ Connettori di ingresso

**Condizione** *Booleano*\
Condizione che controlla l&#39;output del nodo.

**Se** *Tipo di variabile*\
Il valore generato dal nodo se **Condizione** è *Vero*.

**Altro** *Tipo di variabile*\
Il valore generato dal nodo se **Condizione** è *Falso*.

+++

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Nodo sequenza](../../../../assets/Sequence_Node.jpg "Nodo sequenza")

</td>
<td width="75%" style="border: 0;" valign="top">

## Sequenza

Assicura che una parte del grafico venga calcolata prima di un’altra.

</td>
</tr>
</table>

Questo è fondamentale per controllare lo stato delle variabili quando vengono create, lette e aggiornate.

Ulteriori informazioni sul nodo Sequenza sono disponibili nella pagina [Utilizzo dei nodi Set/Sequenza](../../../../function-graphs/fxmaps/using-functions-in-fxmaps/using-the-set-sequence/using-the-set-sequence-nodes.md) di questa documentazione.

+++ Connettori di ingresso

**In** *Tipo di variabile*\
Porzione del grafico da calcolare per prima

**Ultimo** *Tipo di variabile*\
Parte del grafico da calcolare per ultima

+++

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Nodo Whle Loop](../../../../assets/WhileLoop-Node.jpg "Nodo Whle Loop")

</td>
<td width="75%" style="border: 0;" valign="top">

## Loop while

Esegue una volta il ramo **Init**, quindi esegue un&#39;iterazione sul **Cond di uscita** e **Corpo ciclo** diramazioni fino al **Cond. uscita** branch restituisce *True*.

Una volta completato il ciclo, il nodo genera il risultato dell&#39;ultima iterazione del **corpo del ciclo**.

</td>
</tr>
</table>

I loop hanno un numero massimo implicito di iterazioni che può essere disattivato impostandolo su -1.

Le variabili conservano il valore nelle varie iterazioni e sono accessibili nella condizione di uscita (Cond. uscita).\
Ciò significa che potete aggiungere a un valore indice ogni iterazione e controllarne il valore nella condizione di uscita per controllare il numero di loop necessari.

>[!IMPORTANT]
>
> Nodi connessi al nodo **uscita** e **Le diramazioni del corpo del ciclo** non possono essere collegate ad altre diramazioni del grafico.

+++ Connettori di ingresso

**Inizio.** *Tipo di variabile*\
La porzione del grafico che viene calcolata prima della prima iterazione, ovvero l’inizio del ciclo.

**Esci da Cond.** *Booleano*\
Condizione che deve essere vera affinché il ciclo si arresti. Viene ricalcolato su ogni iterazione.\
*Nota:* il numero massimo di iterazioni è ancora limitato al parametro **iterazioni massime**.

**Corpo ciclo** *Tipo variabile*\
Grafico che beneficia del ciclo. Viene ricalcolato su ogni iterazione.

+++

+++ Parametri

**Max. iterazioni** *Numero intero*\
Numero massimo di iterazioni eseguite dal nodo.\
Il nodo interrompe l&#39;iterazione quando viene soddisfatto per primo uno dei seguenti criteri: questo numero massimo viene raggiunto o la condizione di uscita diventa vera.\
Questo valore massimo può essere disabilitato impostando il valore su *-1*. A questo punto, solo la condizione di uscita può interrompere le iterazioni.

Impostazione di &#39;Max. iterazioni a -1 migliorano le prestazioni in loop di piccole dimensioni poiché è disponibile un contatore in meno per tenere traccia e aggiornare.

Tuttavia, tieni presente che il nodo è configurato in quanto è possibile produrre un **ciclo infinito** che potrebbe causare la mancata risposta di Designer.

+++
