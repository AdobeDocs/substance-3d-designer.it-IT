---
title: Ruota P
description: Designer > Substance grafici composizione > Nodi riferimento per Substance grafici composizione > Libreria nodi > Funzione SDF > Trasforma > Ruota P
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '304'
ht-degree: 1%
---

# Ruota P

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icona Ruota P](./3d-sdf-transform-rotate-p.png "Ruota P")

**In:** Funzione SDF > Trasforma

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrizione

Ruota lo spazio globale attorno a un asse con un angolo regolabile.<br>La posizione del mondo Trasforma di output può essere collegata all&#39;input <b>P</b> della maggior parte delle Funzioni SDF per definirle in questo spazio del mondo Trasforma.<br><br>Utilizzare l&#39;helper <b>Trasforma pivot</b> di <b>Visualizzatore 3D</b> per visualizzare la rotazione eseguita.<br><br><i>Suggerimento:</i> Trasforma P possono essere concatenati, ma tenete presente che i risultati dipendono dall&#39;ordine delle operazioni.

</td>
</tr>
</table>

>[!INFO]
> 
> Per ulteriori informazioni sui concetti e i flussi di lavoro relativi alla Funzione SDF, consulta la pagina dedicata: [Utilizzo della Funzione SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Input

| Nome | Descrizione |
| :--- | :--- |
| **Angolo** *Virgola mobile* | L&#39;angolo, a rotazione, a cui ruota lo spazio mondiale.<br><br>L&#39;angolo viene visualizzato da un cerchio nell&#39;helper <b>Trasforma pivot</b> del <b>Visualizzatore 3D</b>. Allineate la fotocamera in modo da visualizzare la freccia <b>Asse</b> come centro di questo cerchio per visualizzare chiaramente l&#39;angolo di rotazione come frazione di una curva. |
| **Asse** *Virgola mobile 3* | Vettore normalizzato che definisce l&#39;asse attorno al quale viene ruotato lo spazio globale.<br>Ad esempio (0, 1, 0) ruoterà lo spazio globale attorno all’asse Y del punto fulcro.<br><br>L&#39;asse è visualizzato da una freccia nell&#39;helper <b>Trasforma pivot</b> del <b>Visualizzatore 3D</b>. Il colore della freccia è mappato sui componenti XYZ di questo vettore.<br><br><i>Impostazione predefinita: (0, 1, 0)</i> |
| **Posizione dei punti cardini** *Virgola mobile 3* | Posizione dello spazio globale del perno che definisce l&#39;origine della rotazione.<br><br>Il punto pivot viene visualizzato dall&#39;inizio della freccia nell&#39;helper <b>Trasforma pivot</b> del <b>Visualizzatore 3D</b>. |
| **P** *Virgola mobile 3* | La posizione Trasforma nello spazio mondiale. Utilizza questo input per applicare trasformazioni aggiuntive utilizzando i nodi <b>Offset P</b> e <b>Rotazione P</b>.<br><br><i>Impostazione predefinita: la posizione dello spazio globale non trasformata.</i> |
