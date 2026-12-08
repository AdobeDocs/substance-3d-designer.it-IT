---
helpx_url: "https://helpx.adobe.com/it/substance-3d-designer/function-graphs/nodes-reference-for-function-graphs/atomic-function-nodes/function-nodes.html"
breadcrumb-title: ""
description: Accedere ai nodi delle funzioni nei grafici delle funzioni di Substance 3D Designer per richiamare ed eseguire grafici delle funzioni personalizzati.
helpx_creative_field: ""
helpx_description: Designer > Function graphs > Nodes reference for function graphs > Function
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Funzione
user-guide-description: ""
user-guide-title: ""
source-git-commit: 18c89f424367002db13a6cd646228e3795ce3155
workflow-type: tm+mt
source-wordcount: '408'
ht-degree: 0%
---

# Nodi funzione

I nodi di funzione Trasforma il valore di input in base alla funzione matematica che rappresentano.

Sebbene i connettori di input non siano in genere tipizzati, non supportano tutti i tipi di valore.

## Elenco nodi

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Icona nodo di flusso](function-nodes.resources/Pow_Node.jpg "Icona nodo di flusso")

</td>
<td width="75%" style="border: 0;" valign="top">

**Poa**

Restituisce il primo input generato alla potenza del secondo input: `X^Y`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Icona nodo 2Pow](function-nodes.resources/2Pow_Node.jpg "Icona nodo 2Pow")

</td>
<td width="75%" style="border: 0;" valign="top">

**2Pow**

Restituisce 2 alla potenza del valore di input: `2^X`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Icona nodo radice quadrata](function-nodes.resources/SquareRoot_Node.jpg "Icona nodo radice quadrata")

</td>
<td width="75%" style="border: 0;" valign="top">

**Radice quadrata**

Restituisce la radice quadrata del valore di input: `√X`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Icona nodo esponenziale](function-nodes.resources/Exponential_Node.jpg "Icona nodo esponenziale")

</td>
<td width="75%" style="border: 0;" valign="top">

**Esponenziale**

Restituisce il valore esponenziale del relativo valore di input: `e^X`\
`e` è approssimativamente uguale a 2.7182818.

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Icona nodo logaritmo](function-nodes.resources/Logarithm_Node.jpg "Icona nodo logaritmo")

</td>
<td width="75%" style="border: 0;" valign="top">

**Logaritmo**

Restituisce il logaritmo naturale del valore di input: `ln(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Icona nodo Logaritmo Base 2](function-nodes.resources/LogarithmBase2_Node.jpg "Icona nodo Logaritmo Base 2")

</td>
<td width="75%" style="border: 0;" valign="top">

**Base logaritmica 2**

Restituisce il logaritmo in base 2 del relativo valore di input: `log2(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Icona nodo assoluto](function-nodes.resources/Absolute_Node.jpg "Icona nodo assoluto")

</td>
<td width="75%" style="border: 0;" valign="top">

**Assoluto**

Restituisce il valore assoluto del relativo input: `abs(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Icona nodo Ceil](function-nodes.resources/Ceil_Node.jpg "Icona nodo Ceil")

</td>
<td width="75%" style="border: 0;" valign="top">

**Ceil**

Arrotonda per eccesso il valore di input. Restituisce il valore intero più piccolo, non minore di X: `ceil(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Icona nodo di Floor](function-nodes.resources/Floor_Node.jpg "Icona nodo di Floor")

</td>
<td width="75%" style="border: 0;" valign="top">

**Floor**

Arrotonda per difetto il valore di input. Restituisce il valore intero più grande non maggiore di X: `floor(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Icona nodo di interpolazione lineare](function-nodes.resources/LinearInterpolation_Node.jpg "Icona nodo di interpolazione lineare")

</td>
<td width="75%" style="border: 0;" valign="top">

**Interpolazione lineare**

Restituisce l&#39;interpolazione lineare tra due valori in funzione di un valore mobile: `(1 - X) * A + X * B`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Icona nodo minimo](function-nodes.resources/Minimum_Node.jpg "Icona nodo minimo")

</td>
<td width="75%" style="border: 0;" valign="top">

**Minimo**

Restituisce il valore più basso tra i due valori di input: `min(A, B)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Icona nodo massimo](function-nodes.resources/Maximum_Node.jpg "Icona nodo massimo")

</td>
<td width="75%" style="border: 0;" valign="top">

**Massimo**

Restituisce il più alto dei due valori di input: `max(A, B)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Icona nodo coseno](function-nodes.resources/Cosine_Node.jpg "Icona nodo coseno")

</td>
<td width="75%" style="border: 0;" valign="top">

**Coseno**

Restituisce il coseno del relativo valore di input in radianti: `cos(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Icona nodo sinusoidale](function-nodes.resources/Sine_Node.jpg "Icona nodo sinusoidale")

</td>
<td width="75%" style="border: 0;" valign="top">

**Sinusoidale**

Restituisce il seno del valore di input in radianti: `sin(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Icona nodo tangente](function-nodes.resources/Tangent_Node.jpg "Icona nodo tangente")

</td>
<td width="75%" style="border: 0;" valign="top">

**Tangente**

Restituisce la tangente del valore di input in radianti: `tan(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Arcotangente icona nodo 2](function-nodes.resources/ArcTangent2_Node.jpg "Arcotangente icona nodo 2")

</td>
<td width="75%" style="border: 0;" valign="top">

**Arco tangente 2**

Restituisce l&#39;angolo tra il vettore 2D di input e l&#39;orizzontale.

È il reciproco della funzione **Cartesiana**.\
Non è necessario cambiare i componenti X e Y del vettore di input come nella normale funzione `atan2`.

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Icona nodo assoluto](function-nodes.resources/Absolute_Node.jpg "Icona nodo assoluto")

</td>
<td width="75%" style="border: 0;" valign="top">

**Cartesiano**

Converte le coordinate polari in coordinate cartesiane.

È il reciproco della funzione **Arco tangente 2**: `Length * Float2(cos(Angle), sin(Angle))`\
Le coordinate polari sono una distanza dall&#39;origine e un angolo in radianti rispetto all&#39;orizzontale.

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Icona nodo casuale](function-nodes.resources/Random_Node.jpg "Icona nodo casuale")

</td>
<td width="75%" style="border: 0;" valign="top">

**Casuale**

Restituisce un valore casuale compreso tra 0 e il valore di input `X`

</td>
</tr>
</table>
