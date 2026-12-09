---
helpx_url: "https://helpx.adobe.com/it/substance-3d-designer/function-graphs/nodes-reference-for-function-graphs/atomic-function-nodes/get-nodes.html"
breadcrumb-title: ""
description: Accedere Ottieni nodi nei grafici delle funzioni di Substance 3D Designer per recuperare valori e dati delle variabili.
helpx_creative_field: ""
helpx_description: Designer > Function graphs > Nodes reference for function graphs > Variables
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Variabili
user-guide-description: ""
user-guide-title: ""
source-git-commit: 18c89f424367002db13a6cd646228e3795ce3155
workflow-type: tm+mt
source-wordcount: '477'
ht-degree: 1%
---

# Variabili

Le variabili consentono di **archiviare valori** per recuperarli in seguito (**Get**) e/o modificarli (**Set**).

![Substance grafico funzioni - Ottieni grafico a virgola mobile](get-nodes.resources/assign-getfloat.gif "Substance grafico funzioni - Ottieni grafico a virgola mobile"){width="80%" zoomable="yes" align="center"}

In pratica, un nodo Get acquisisce una variabile dinamica e la restituisce dall&#39;output di Get Nodes per utilizzarla in una funzione. Questi nodi Get formano il collegamento tra i parametri di input definiti in [parametri del grafico](../../../../compositing-graphs/graph-parameters/graph-parameters.md) e [funzioni dei parametri](../../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md).

Ogni volta che si utilizza un nodo Get, è necessario selezionare un valore disponibile dal menu a discesa. I nodi Get **acquisiranno un valore del tipo corrispondente**. Ciò significa che vedrai solo opzioni valide nel menu di un nodo Get, non potrai mai selezionare un&#39;opzione non valida. Se una variabile non è disponibile, significa che il tipo non corrisponde

Numerose **variabili incorporate**: variabili speciali predefinite che non è possibile dichiarare. Queste variabili sono molto importanti e per i nodi sottostanti è elencato quali variabili di sistema sono disponibili.

Quando un parametro è [esposto](../../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md), consiste nell&#39;applicare una funzione di parametro su di esso che include solo un nodo Get del tipo corretto.


## Scarica

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Ottieni float2 - Icona](get-nodes.resources/fn_variables_getfloat2.png "Ottieni float2 - Icona"){width="200px"}

</td>
<td width="75%" style="border: 0;" valign="top">

Questi nodi consentono di recuperare il valore di una variabile esistente *nell&#39;ambito corrente*.

Il nome della variabile da recuperare è impostato nel Dock proprietà.

</td>
</tr>
</table>

Nodi &#39;Get&#39; alcune limitazioni di cui è necessario tenere conto:

* **Sono stati digitati**, quindi è necessario assicurarsi che la variabile contenga un valore dello stesso tipo del nodo. Mancata corrispondenza dei tipi segnalata in Console.
* **Non verificano l&#39;esistenza della variabile** nell&#39;ambito corrente. Le variabili non trovate vengono segnalate in Console.
* Nelle funzioni complesse che utilizzano nodi di flusso di controllo come Sequence, prestare attenzione all&#39;**ordine in cui si impostano e si ottengono le variabili**. Quando Designer rileva un caso di &quot;Get before Set&quot; (Scarica prima di impostare), questo viene segnalato in Console.

>[!NOTE]
>
> Diversi nodi &quot;Get&quot; offriranno variabili incorporate per accedere ai valori esistenti in base al contesto corrente, ad esempio: la posizione corrente dei pixel in un Elaboratore pixel, la modalità di Affiancamento corrente di un nodo...
> 
> Tutte le variabili incorporate sono elencate in [questa pagina dedicata](../../../../function-graphs/variables/system-variables/system-variables.md).

### Ottieni nodi

+++ Virgole mobili

<table style="border: 0; table-layout: fixed">
<tr style="border: 0">
<td width="25%" style="border: 0;" valign="top">

![Ottieni float - Icona](get-nodes.resources/fn_variables_getfloat.png "Ottieni float - Icona"){width="200px"}\
**Ottieni Virgola mobile**

</td>
<td width="25%" style="border: 0;" valign="top">

![Ottieni float2 - Icona](get-nodes.resources/fn_variables_getfloat2.png "Ottieni float2 - Icona"){width="200px"}\
**Ottieni Virgola mobile2**

</td>
<td width="25%" style="border: 0;" valign="top">


![Ottieni float3 - Icona](get-nodes.resources/fn_variables_getfloat3.png "Ottieni float3 - Icona"){width="200px"}\
**Ottieni Virgola mobile3**

</td>
<td width="25%" style="border: 0;" valign="top">

![Ottieni float4 - Icona](get-nodes.resources/fn_variables_getfloat4.png "Ottieni float4 - Icona"){width="200px"}\
**Ottieni Virgola mobile4**

</td>
</tr>
</table>

+++

+++ Interi

<table style="border: 0; table-layout: fixed">
<tr style="border: 0">
<td width="25%" style="border: 0;" valign="top">

![Ottieni numero intero - Icona](get-nodes.resources/fn_variables_getint.png "Ottieni numero intero - Icona"){width="200px"}
**Ottieni numero intero**

</td>
<td width="25%" style="border: 0;" valign="top">

![Ottieni numero intero2 - Icona](get-nodes.resources/fn_variables_getint2.png "Ottieni numero intero2 - Icona"){width="200px"}\
**Ottieni Integer2**

</td>
<td width="25%" style="border: 0;" valign="top">

![Ottieni numero intero3 - Icona](get-nodes.resources/fn_variables_getint3.png "Ottieni numero intero3 - Icona"){width="200px"}\
**Ottieni Integer3**

</td>
<td width="25%" style="border: 0;" valign="top">

![Ottieni numero intero4 - Icona](get-nodes.resources/fn_variables_getint4.png "Ottieni numero intero4 - Icona"){width="200px"}\
**Ottieni Integer4**

</td>
</tr>
</table>

+++

+++ Altri

<table style="border: 0; table-layout: fixed">
<tr style="border: 0">
<td width="25%" style="border: 0;" valign="top">

![Ottieni booleano - Icona](get-nodes.resources/fn_variables_getboolean.png "Ottieni booleano - Icona"){width="200px"}\
**Ottieni booleano**

</td>
<td width="25%" style="border: 0;" valign="top">

![Ottieni stringa - Icona](get-nodes.resources/fn_variables_getstring.png "Ottieni stringa - Icona"){width="200px"}\
**Ottieni stringa**

</td>

<td width="25%" style="border: 0;" valign="top">
</td>
<td width="25%" style="border: 0;" valign="top">
</td>
</tr>
</table>

+++

## Set

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Imposta: icona nodo](get-nodes.resources/fn_variables_set.png "Imposta: icona nodo"){width="200px"}

</td>
<td width="75%" style="border: 0;" valign="top">

Descrizione non ancora disponibile.

</td>
</tr>
</table>

## È definita

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![È definito: icona nodo](get-nodes.resources/fn_variables_isdefined.png "È definito: icona nodo"){width="200px"}

</td>
<td width="75%" style="border: 0;" valign="top">

Descrizione non ancora disponibile.

</td>
</tr>
</table>
