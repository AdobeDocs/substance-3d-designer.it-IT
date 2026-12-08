---
title: Toroide
description: Designer > Substance grafici composizione > Nodi di riferimento per i grafici composizione Substance > Libreria nodi > Funzione SDF > Primitivo > Toro
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '160'
ht-degree: 3%
---

# Toroide

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icona Toro](./3d-sdf-torus.png "Toro")

**In:** Funzione SDF > Primitiva

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrizione

Una Funzione SDF per un toro, che è una forma formata spazzando un cerchio minore lungo un cerchio maggiore.<i>Entrambi i cerchi hanno raggi regolabili.

</td>
</tr>
</table>

>[!INFO]
> 
> Per ulteriori informazioni sui concetti e i flussi di lavoro relativi alla Funzione SDF, consulta la pagina dedicata: [Utilizzo della Funzione SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Input

| Nome | Descrizione |
| :--- | :--- |
| **Raggio principale** *Virgola mobile* | Raggio del cerchio lungo il quale viene effettuata la sweep del disco secondario per formare la superficie del toro.<br><br><i>Impostazione predefinita: 0.5</i> |
| **Raggio minore** *Virgola mobile* | Raggio del cerchio trascinato lungo il cerchio principale per formare la superficie del toro.<br><br><i>Impostazione predefinita: 0.2</i> |
| **Posizione centrale** *Virgola mobile 3* | Posizione dello spazio globale del perno del toro.<br><br><i>Impostazione predefinita: (0, 0, 0)</i> |
| **P** *Virgola mobile 3* | La posizione Trasforma nello spazio mondiale. Utilizza questo input per applicare trasformazioni aggiuntive utilizzando i nodi <b>Offset P</b> e <b>Rotazione P</b>.<br><br><i>Impostazione predefinita: la posizione dello spazio globale non trasformata.</i> |
