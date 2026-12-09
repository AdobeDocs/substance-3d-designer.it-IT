---
title: Unione uniforme
description: Designer > Substance grafici composizione > Nodi di riferimento per i grafici composizione Substance > Libreria nodi > Funzione SDF > Operatore > Uniforma unione
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '103'
ht-degree: 3%
---

# Unione uniforme

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icona Unione uniforme](./3d-sdf-op-union-smooth.png "Unione uniforme")

**In:** Funzione SDF > Operatore

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrizione

Restituisce i volumi aggiunti di due forme SDF, con arrotondamento regolabile dei bordi della relativa intersezione.

</td>
</tr>
</table>

>[!INFO]
> 
> Per ulteriori informazioni sui concetti e i flussi di lavoro relativi alla Funzione SDF, consulta la pagina dedicata: [Utilizzo della Funzione SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Input

| Nome | Descrizione |
| :--- | :--- |
| <b>SDF 1</b> *Virgola mobile* | La prima forma SDF. |
| <b>SDF 2</b> *Virgola mobile* | La seconda forma SDF. |
| **Smoothness** *Virgola mobile* | Raggio di arrotondamento, a partire dai bordi dell&#39;intersezione.<br><br><i>Impostazione predefinita: 0</i><br><br><i>Nota:</i> bordi rigidi possono apparire nel punto di intersezione dei raggi di arrotondamento. |
