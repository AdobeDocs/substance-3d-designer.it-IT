---
title: Imposta materiale
description: Impostate il colore di base, la ruvidità e la metallizzazione del materiale di una scena SDF.
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '113'
ht-degree: 7%
---

# Imposta materiale

<table style="border: 0">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Imposta icona materiale](set-material.png "Imposta materiale")

<b>Ingresso:</b> Funzione 3D > Materiale

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrizione

Impostate il colore di base, la ruvidità e la metallizzazione del materiale di una scena SDF.

Questi valori possono quindi essere recuperati per tutte le forme SDF suddivise negli output dello splatter [Forma v2](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md).

</td>
</tr>
</table>

>[!INFO]
> 
> Per ulteriori informazioni sui concetti e i flussi di lavoro relativi alla Funzione SDF, consulta la pagina dedicata: [Utilizzo della Funzione SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Input

| Nome | Descrizione |
|----------------------------|----------------------------------|
| **Scena SDF** *Virgola mobile* | Scena SDF di input. |
| **Colore di base** *Virgola mobile 3* | Il valore del colore di base di RGB da impostare. |
| **Metallicità** *Virgola mobile* | Valore di metallizzazione da impostare. |
| **Rugosità** *Virgola mobile* | Valore di rugosità da impostare. |
