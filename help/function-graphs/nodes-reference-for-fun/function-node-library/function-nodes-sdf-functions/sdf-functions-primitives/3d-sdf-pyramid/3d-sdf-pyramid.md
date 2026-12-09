---
title: Piramide
description: Designer > Substance grafici composizione > Nodi di riferimento per i grafici composizione Substance > Libreria nodi > Funzione SDF > Di base > Piramide
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '131'
ht-degree: 4%
---

# Piramide

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icona piramide](./3d-sdf-pyramid.png "Piramide")

**In:** Funzione SDF > Primitiva

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrizione

Una Funzione SDF per una piramide di height regolabile, dimensioni di base e posizione di base.

</td>
</tr>
</table>

>[!INFO]
> 
> Per ulteriori informazioni sui concetti e i flussi di lavoro relativi alla Funzione SDF, consulta la pagina dedicata: [Utilizzo della Funzione SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Input

| Nome | Descrizione |
| :--- | :--- |
| **Height** *Virgola mobile* | Height Z-up dell&#39;apice della piramide dalla base.<br><br><i>Impostazione predefinita: 1</i> |
| **Dimensioni base** *Virgola mobile 2* | Dimensione della base della piramide in X e Y.<br><br><i>Impostazione predefinita: (1, 1)</i> |
| **Posizione di base** *Virgola mobile 3* | Posizione nello spazio globale della base della piramide.<br><br><i>Impostazione predefinita: (0, 0, 0)</i> |
| **P** *Virgola mobile 3* | La posizione Trasforma nello spazio mondiale. Utilizza questo input per applicare trasformazioni aggiuntive utilizzando i nodi <b>Offset P</b> e <b>Rotazione P</b>.<br><br><i>Impostazione predefinita: la posizione dello spazio globale non trasformata.</i> |
