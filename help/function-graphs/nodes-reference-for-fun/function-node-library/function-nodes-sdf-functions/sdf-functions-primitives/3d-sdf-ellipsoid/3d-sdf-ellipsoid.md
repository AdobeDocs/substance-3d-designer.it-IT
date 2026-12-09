---
title: Ellissoide
description: Designer > Substance grafici composizione > Nodi di riferimento per i grafici composizione Substance > Libreria nodi > Funzione SDF > Di base > Ellissoide
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '120'
ht-degree: 3%
---

# Ellissoide

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icona Ellipsoid](./3d-sdf-ellipsoid.png "Ellipsoid")

**In:** Funzione SDF > Primitiva

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrizione

Funzione SDF di un ellissoide, una forma arrotondata di raggio tridimensionale regolabile.

</td>
</tr>
</table>

>[!INFO]
> 
> Per ulteriori informazioni sui concetti e i flussi di lavoro relativi alla Funzione SDF, consulta la pagina dedicata: [Utilizzo della Funzione SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Input

| Nome | Descrizione |
| :--- | :--- |
| **Raggio** *Virgola mobile 3* | Raggio dell&#39;ellissoide in X, Y e Z.<br><br><i>Impostazione predefinita: (0,35; 0,35; 0,5)</i> |
| **Posizione centrale** *Virgola mobile 3* | Posizione dello spazio globale del fulcro dell&#39;ellissoide.<br><br><i>Impostazione predefinita: (0, 0, 0)</i> |
| **P** *Virgola mobile 3* | La posizione Trasforma nello spazio mondiale. Utilizza questo input per applicare trasformazioni aggiuntive utilizzando i nodi <b>Offset P</b> e <b>Rotazione P</b>.<br><br><i>Impostazione predefinita: la posizione dello spazio globale non trasformata.</i> |
