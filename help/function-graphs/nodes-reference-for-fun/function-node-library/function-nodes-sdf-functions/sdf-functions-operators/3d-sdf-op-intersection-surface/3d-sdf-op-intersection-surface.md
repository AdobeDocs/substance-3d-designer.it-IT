---
title: Superficie di intersezione
description: Designer > Substance grafici composizione > Nodi riferimento per Substance grafici composizione > Libreria nodi > Funzione SDF > Operatore > Superficie di intersezione
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '106'
ht-degree: 3%
---

# Superficie di intersezione

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icona della superficie di intersezione](./3d-sdf-op-intersection-surface.png "Superficie di intersezione")

**In:** Funzione SDF > Operatore

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrizione

Restituisce la superficie della porzione di una forma SDF di base intersecata da un&#39;altra forma SDF, con thickness regolabile.

</td>
</tr>
</table>

>[!INFO]
> 
> Per ulteriori informazioni sui concetti e i flussi di lavoro relativi alla Funzione SDF, consulta la pagina dedicata: [Utilizzo della Funzione SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Input

| Nome | Descrizione |
| :--- | :--- |
| **SDF di base** *Virgola mobile* | Forma SDF su cui è basata la superficie risultante. |
| **SDF intersecante** *Virgola mobile* | La forma SDF che interseca la forma SDF di base. |
| **Thickness** *Virgola mobile* | Thickness della superficie risultante.<br><br><i>Impostazione predefinita: 0.02</i> |
