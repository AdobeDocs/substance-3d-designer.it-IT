---
title: Cilindro 2 punti
description: Designer > Substance grafici composizione > Nodi di riferimento per i grafici composizione Substance > Libreria nodi > Funzione SDF > Primitivo > Cilindro 2 punti
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '135'
ht-degree: 2%
---

# Cilindro 2 punti

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icona Cilindro 2 punti](./3d-sdf-cylinder-2-points.png "Cilindro 2 punti")

**In:** Funzione SDF > Primitiva

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrizione

Funzione SDF per un cilindro di raggio regolabile definito dalle posizioni dei dischi iniziale e finale.

</td>
</tr>
</table>

>[!INFO]
> 
> Per ulteriori informazioni sui concetti e i flussi di lavoro relativi alla Funzione SDF, consulta la pagina dedicata: [Utilizzo della Funzione SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Input

| Nome | Descrizione |
| :--- | :--- |
| **Inizio** *Virgola mobile 3* | Posizione del disco iniziale del cilindro.<br><br><i>Impostazione predefinita: (0, 0, 0)</i> |
| **Fine** *Virgola mobile 3* | Posizione del disco finale del cilindro.<br><br><i>Impostazione predefinita: (0, 0, 1)</i> |
| **Raggio** *Virgola mobile* | Raggio del cilindro.<br><br><i>Impostazione predefinita: 0.25</i> |
| **P** *Virgola mobile 3* | La posizione Trasforma nello spazio mondiale. Utilizza questo input per applicare trasformazioni aggiuntive utilizzando i nodi <b>Offset P</b> e <b>Rotazione P</b>.<br><br><i>Impostazione predefinita: la posizione dello spazio globale non trasformata.</i> |
