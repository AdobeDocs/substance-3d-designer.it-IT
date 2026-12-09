---
title: Capovolgi
description: Designer > Substance grafici composizione > Nodi riferimento per Substance grafici composizione > Libreria nodi > Funzione SDF > Trasforma > Capovolgi
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '121'
ht-degree: 4%
---

# Capovolgi

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Inverti icona](./3d-sdf-transform-flip.png "Inverti")

**In:** Funzione SDF > Trasforma

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrizione

Applica un Trasforma speculare alla forma SDF di input.<br>Esegue essenzialmente una scala negativa sugli assi selezionati.

</td>
</tr>
</table>

>[!INFO]
> 
> Per ulteriori informazioni sui concetti e i flussi di lavoro relativi alla Funzione SDF, consulta la pagina dedicata: [Utilizzo della Funzione SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Input

| Nome | Descrizione |
| :--- | :--- |
| **SDF** *Virgola mobile* | Forma SDF di input. |
| **Asse mirror** *Numero intero3* | Utilizzare un valore Integer3 per impostare l&#39;asse mirror desiderata.<br>Ad esempio (1, 0, 0) rifletterà l&#39;asse X.<br><br><i>Impostazione predefinita: (1, 0, 0)</i> |
| **P** *Virgola mobile 3* | La posizione Trasforma nello spazio mondiale. Utilizza questo input per applicare trasformazioni aggiuntive utilizzando i nodi <b>Offset P</b> e <b>Rotazione P</b>.<br><br><i>Impostazione predefinita: la posizione dello spazio globale non trasformata.</i> |
