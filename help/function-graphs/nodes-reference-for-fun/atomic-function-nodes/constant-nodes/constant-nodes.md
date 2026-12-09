---
helpx_url: "https://helpx.adobe.com/it/substance-3d-designer/function-graphs/nodes-reference-for-function-graphs/atomic-function-nodes/constant-nodes.html"
breadcrumb-title: ""
description: Accedere ai nodi costanti nei grafici delle funzioni di Substance 3D Designer per definire valori e parametri costanti.
helpx_creative_field: ""
helpx_description: Designer > Function graphs > Nodes reference for function graphs > Constant
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Costante
user-guide-description: ""
user-guide-title: ""
source-git-commit: 18c89f424367002db13a6cd646228e3795ce3155
workflow-type: tm+mt
source-wordcount: '582'
ht-degree: 0%
---

# Costante

I nodi costanti consentono di creare un valore statico da utilizzare all&#39;interno dei grafici delle funzioni delle Substance. A differenza delle [variabili](../../../../function-graphs/variables/variables.md), non possono essere modificate esternamente.

Inoltre, questa pagina fornisce alcune informazioni aggiuntive per ogni tipo di dati e casi d&#39;uso comuni.

## Interi

Gli interi costanti generano numeri interi e hanno un passo di 1.

[Possono essere convertiti in Virgola mobile,](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/cast-nodes/cast-nodes.md) operazione consigliata quando si eseguono operazioni più complesse di aggiunte, sottrazioni e confronti semplici.

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Icona tipo intero](constant-nodes.resources/fn-constant-integer.png "Icona tipo intero")

</td>
<td width="80%" style="border: 0;" valign="top">

**Numero intero**

Un numero intero ha un singolo componente. È utile come indice per effettuare selezioni quali:

* Selezione di un&#39;opzione presentata all&#39;utente come menu a discesa. (Vedere &#39;Elenco a discesa&#39; in [questa pagina](../../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md))
* Selezione dell&#39;input di un nodo [Multi switch](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/blending/multi-switch/multi-switch.md).

>[!IMPORTANT]
>
> **I numeri interi negativi** nelle funzioni dei parametri *non sono supportati*. Per una soluzione alternativa, vedere [questa pagina](../../../../technical-issues/parameters-not-working/parameters-not-working-as-expected.md) nella sezione &#39;Problemi tecnici&#39;.

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Icona tipo Integer2](constant-nodes.resources/fn-constant-integer2.png "Icona tipo Integer2")

</td>
<td width="80%" style="border: 0;" valign="top">

**Intero2**

Un nodo Integer2 genera un vettore intero statico a 2 componenti con `(X, Y)` componenti.\
Viene utilizzato ad esempio per impostare l&#39;Affiancamento 2D X e Y in un [Tile Generator](../../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/tile-generator/tile-generator.md).

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Icona tipo Integer3](constant-nodes.resources/fn-constant-integer3.png "Icona tipo Integer3")

</td>
<td width="80%" style="border: 0;" valign="top">

**Intero3**

Un nodo Integer3 genera un vettore intero statico a 3 componenti con `(X, Y, Z)` componenti.

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Icona tipo Integer4](constant-nodes.resources/fn-constant-integer4.png "Icona tipo Integer4")

</td>
<td width="80%" style="border: 0;" valign="top">

**Intero4**

Un nodo Integer4 genera un vettore intero statico a 4 componenti con `(X, Y, Z, W)` componenti.

</td>
</tr>
</table>

## Virgole mobili

Le Virgole mobili costanti generano numeri frazionari, non numeri interi, il che significa che avranno sempre dei valori dopo il segno decimale e possono aumentare o diminuire di passi inferiori a 1. (Predefinito: 0,01)

[Le Virgole mobili possono essere convertite in numeri interi](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/cast-nodes/cast-nodes.md), ma verranno arrotondate per eccesso o per difetto al numero intero più vicino, con conseguente perdita di dati e precisione.

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Icona tipo Virgola mobile](constant-nodes.resources/fn-constant-float.png "Icona tipo Virgola mobile")

</td>
<td width="80%" style="border: 0;" valign="top">

**Virgola mobile**

Una Virgola mobile, ha un singolo componente, il (1) è omesso dal nome per brevità. Virgola mobile è molto comune e viene utilizzato per qualsiasi valore che richiede un controllo preciso sotto forma di cursore o angolo.\
Potete trovarlo in quasi tutti i parametri dei nodi. È anche il tipo di dati preferito per un valore in scala di grigi.

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Icona tipo Virgola mobile 2](constant-nodes.resources/fn-constant-float2.png "Icona tipo Virgola mobile 2")

</td>
<td width="80%" style="border: 0;" valign="top">

**Virgola mobile 2**

Un nodo Virgola mobile2 genera un vettore Virgola mobile statico a 2 componenti. I componenti sono denominati `X, Y`.\
Viene utilizzato per [coordinate di campionamento](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/sampler-nodes/sampler-nodes.md) e per [offset di trasformazione](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/transforms/transforms.md)

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Icona tipo Virgola mobile 3](constant-nodes.resources/fn-constant-float3.png "Icona tipo Virgola mobile 3")

</td>
<td width="80%" style="border: 0;" valign="top">

**Virgola mobile 3**

Un nodo Virgola mobile3 genera un vettore Virgola mobile statico a 3 componenti. I componenti sono denominati `X,Y,Z`.\
Viene utilizzato principalmente per rappresentare [coordinate di scala 3D](../../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/cube-3d/cube-3d.md) e come metodo più semplice per memorizzare il colore senza dati Alpha.

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Icona tipo Virgola mobile 4](constant-nodes.resources/fn-constant-float4.png "Icona tipo Virgola mobile 4")

</td>
<td width="80%" style="border: 0;" valign="top">

**Virgola mobile 4**

Una Virgola mobile 4 genera un vettore Virgola mobile statico a 4 componenti. I componenti sono denominati `X,Y,Z,W`.\
Si tratta del metodo preferito per archiviare e impostare [le informazioni sui colori, in cui i dati XYZW rappresentano i valori RGBA.](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/uniform-color/uniform-color.md)

</td>
</tr>
</table>

## Altri

Esistono due tipi di dati aggiuntivi all&#39;interno dei grafici delle funzioni di Substance: booleani e stringhe. In Designer versione 6 sono state introdotte stringhe accanto al nodo [Testo](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/text/text.md).

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Icona tipo booleano](constant-nodes.resources/fn-constant-boolean.png "Icona tipo booleano")

</td>
<td width="80%" style="border: 0;" valign="top">

**Booleano**

Un valore booleano è il tipo di dati più semplice, con due stati: `True` o `False`, `1` o `0`.\
È rappresentata dal colore bianco. Non è possibile effettuare l&#39;interscambio tra valori Boolean e Integer senza [Casting](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/cast-nodes/cast-nodes.md) o utilizzando [nodi logici](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/logical-nodes/logical-nodes.md).

Si tratta di un modo eccellente per controllare il flusso di una funzione o di un grafico, utilizzando un [nodo If/Else](../control-nodes/control-nodes.md#ifelse).

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Icona tipo stringa](constant-nodes.resources/fn-constant-string.png "Icona tipo stringa")

</td>
<td width="80%" style="border: 0;" valign="top">

**Stringa**

Un nodo String genera un elemento String statico, ovvero una parte di testo.\
Generalmente non può essere utilizzato molto insieme ad altri nodi di funzione. Il suo obiettivo principale è quello di funzionare come output finale per il [nodo di testo](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/text/text.md).

</td>
</tr>
</table>
