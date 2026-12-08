---
title: Cono chiuso 2 punti
description: Designer > Substance grafici composizione > Nodi di riferimento per i grafici composizione Substance > Libreria nodi > Funzione SDF > Primitivo > Cono chiuso 2 punti
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '160'
ht-degree: 2%
---

# Cono chiuso 2 punti

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icona Cono chiuso con 2 punti](./3d-sdf-capped-cone-2-points.png "Cono chiuso con 2 punti")

**In:** Funzione SDF > Primitiva

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrizione

Funzione SDF di un cono chiuso definita dalle posizioni della base e della sommità.<br>La base e la parte superiore dispongono di raggi regolabili.

</td>
</tr>
</table>

>[!INFO]
> 
> Per ulteriori informazioni sui concetti e i flussi di lavoro relativi alla Funzione SDF, consulta la pagina dedicata: [Utilizzo della Funzione SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Input

| Nome | Descrizione |
| :--- | :--- |
| **Base posizione** *Virgola mobile 3* | Posizione della base del cono con capping.<br><br><i>Impostazione predefinita: (0, 0, 0)</i> |
| **Posizione superiore** *Virgola mobile 3* | La posizione della parte superiore del cono con capping.<br><br><i>Impostazione predefinita: (0, 0, 1)</i> |
| **Base raggio** *Virgola mobile* | Raggio della base del cono chiuso.<br><br><i>Impostazione predefinita: 0.5</i> |
| **Raggio superiore** *Virgola mobile* | Raggio della parte superiore del cono chiuso.<br><br><i>Impostazione predefinita: 0.2</i> |
| **P** *Virgola mobile 3* | La posizione Trasforma nello spazio mondiale. Utilizza questo input per applicare trasformazioni aggiuntive utilizzando i nodi <b>Offset P</b> e <b>Rotazione P</b>.<br><br><i>Impostazione predefinita: la posizione dello spazio globale non trasformata.</i> |
