---
title: Arrotondamento intersezione
description: Designer > Substance grafici composizione > Nodi di riferimento per i grafici composizione Substance > Libreria nodi > Funzione SDF > Operatore > Arrotondamento intersezione
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '116'
ht-degree: 3%
---

# Arrotondamento intersezione

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icona di smusso dell&#39;intersezione](./3d-sdf-op-intersection-smooth.png "Smussato dell&#39;intersezione")

**In:** Funzione SDF > Operatore

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrizione

Restituisce il volume comune a due forme SDF, in pratica il volume creato quando due forme si sovrappongono, con l&#39;arrotondamento regolabile dei bordi della loro intersezione.

</td>
</tr>
</table>

>[!INFO]
> 
> Per ulteriori informazioni sui concetti e i flussi di lavoro relativi alla Funzione SDF, consulta la pagina dedicata: [Utilizzo della Funzione SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Input

| Nome | Descrizione |
| :--- | :--- |
| **SDF 1** *Virgola mobile* | La prima forma SDF. |
| **SDF 2** *Virgola mobile* | La seconda forma SDF. |
| **Smoothness** *Virgola mobile* | Smoothness dei bordi in corrispondenza dell&#39;intersezione delle due forme SDF.<br><br><i>Nota:</i> bordi rigidi possono apparire nel punto in cui i raggi di arrotondamento si intersecano.<br><br><i>Impostazione predefinita: 0</i> |
