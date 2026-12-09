---
title: Simmetria
description: Designer > Substance grafici composizione > Nodi riferimento per Substance grafici composizione > Libreria nodi > Funzione SDF > Operatore > Simmetria
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '184'
ht-degree: 3%
---

# Simmetria

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icona Simmetria](./3d-sdf-op-symmetry.png "Simmetria")

**In:** Funzione SDF > Operatore

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrizione

Capovolge e duplica una forma SDF su un piano speculare, quindi restituisce l&#39;unione della forma SDF di base e dei suoi duplicati.<br>La Simmetria può essere applicata contemporaneamente su qualsiasi asse.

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
| **Posizione del piano di simmetria** *Virgola mobile 3* | Posizione dello spazio mondo del centro del piano dello specchio.<br>Questa posizione è condivisa da tutti i piani speculari se la simmetria è applicata su più assi.<br><br><i>Impostazione predefinita: (0, 0, 0)</i> |
| **Asse mirror** *Numero intero3* | Imposta le assi mirrori desiderate.<br><br>Ad esempio, (1, 0, 0) applicherà la simmetria sull&#39;asse X.<br><br><i>Impostazione predefinita: (1, 0, 0)</i> |
| **Capovolgi asse** *Intero3* | Imposta gli assi da capovolgere.<br><br>Ad esempio, (1, 0, 0) capovolgerà la direzione della simmetria sull&#39;asse X.<br><br><i>Impostazione predefinita: (0, 0, 0)</i> |
| **Pre-offset** *Virgola mobile 3* | Scostamento sugli assi X, Y e Z applicato alla forma prima di applicare l&#39;operatore di simmetria. |
