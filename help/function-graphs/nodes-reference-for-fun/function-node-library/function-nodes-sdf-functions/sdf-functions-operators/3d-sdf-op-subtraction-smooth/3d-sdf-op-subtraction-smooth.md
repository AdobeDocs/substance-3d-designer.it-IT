---
title: 'Sottrazione uniforme '
description: 'Designer > Substance grafici composizione > Nodi di riferimento per i grafici composizione Substance > Libreria nodi > Funzione SDF > Operatore > Sottrazione uniforme '
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '118'
ht-degree: 3%
---

# Sottrazione uniforme

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icona Sfumatura sottrazione](./3d-sdf-op-subtraction-smooth.png "Sfumatura sottrazione ")

**In:** Funzione SDF > Operatore

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrizione

Sottrae il volume della forma SDF 1 dalla forma SDF 2, con un arrotondamento regolabile applicato all&#39;intersezione delle due forme.

</td>
</tr>
</table>

>[!INFO]
> 
> Per ulteriori informazioni sui concetti e i flussi di lavoro relativi alla Funzione SDF, consulta la pagina dedicata: [Utilizzo della Funzione SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Input

| Nome | Descrizione |
| :--- | :--- |
| <b>SDF 1</b> *Virgola mobile* | Forma SDF da cui viene sottratta. |
| <b>SDF 2</b> *Virgola mobile* | La forma SDF viene sottratta dalla forma SDF 1. |
| **Smoothness** *Virgola mobile* | Attenuazione applicata all&#39;intersezione delle due forme.<br><br><i>Nota:</i> i bordi netti possono apparire nel punto di intersezione dei raggi di attenuazione. |
