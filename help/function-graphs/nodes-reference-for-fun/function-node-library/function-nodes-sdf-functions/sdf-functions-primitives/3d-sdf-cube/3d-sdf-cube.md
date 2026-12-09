---
title: Cubo
description: Designer > Substance grafici composizione > Nodi di riferimento per i grafici composizione Substance > Libreria nodi > Funzione SDF > Di base > Cubo
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '173'
ht-degree: 3%
---

# Cubo

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icona cubo](./3d-sdf-cube.png "Cubo")

**In:** Funzione SDF > Primitiva

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrizione

Funzione SDF per un cubo, con dimensioni XYZ regolabili e arrotondamento dei bordi.

</td>
</tr>
</table>

>[!INFO]
> 
> Per ulteriori informazioni sui concetti e i flussi di lavoro relativi alla Funzione SDF, consulta la pagina dedicata: [Utilizzo della Funzione SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Input

| Nome | Descrizione |
| :--- | :--- |
| **Dimensioni** *Virgola mobile 3* | Dimensione del cubo su X, Y e Z.<br><br><i>Impostazione predefinita: (1, 1, 1)</i> |
| **Arrotondamento** *Virgola mobile* | Raggio degli archi arrotondati applicati ai bordi del cubo.<br><br><i>Nota:</i> bordi rigidi possono apparire nel punto di intersezione dei raggi di arrotondamento.<br><br><i>Impostazione predefinita: 0</i> |
| **Posizione dei punti cardini (locale)** *Virgola mobile 3* | Posizione dello spazio globale del fulcro locale del cubo, in cui (0, 0, 0) posiziona il fulcro al centro del cubo.<br><br><i>Impostazione predefinita: (0, 0, -0.5)</i> |
| **Posizione centrale** *Virgola mobile 3* | Posizione dello spazio globale del fulcro del cubo.<br><br><i>Impostazione predefinita: (0, 0, 0)</i> |
| **P** *Virgola mobile 3* | La posizione Trasforma nello spazio mondiale. Utilizza questo input per applicare trasformazioni aggiuntive utilizzando i nodi <b>Offset P</b> e <b>Rotazione P</b>.<br><br><i>Impostazione predefinita: la posizione dello spazio globale non trasformata.</i> |
