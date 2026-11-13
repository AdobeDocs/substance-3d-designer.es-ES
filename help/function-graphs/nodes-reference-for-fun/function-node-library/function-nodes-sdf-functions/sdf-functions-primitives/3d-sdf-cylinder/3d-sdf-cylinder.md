---
title: Cilindro
description: Designer > Substance > Referencia de nodos para Substance > Biblioteca de nodos > Función SDF > Primitiva > Cilindro
source-git-commit: 3f5ca55e459e04f5b81755565c6f674dbc3c845c
workflow-type: tm+mt
source-wordcount: '177'
ht-degree: 2%
---

# Cilindro

<table>
<tr style="border: 0;">
<td width="33.33%" style="border: 0;" valign="top">

![Icono del cilindro](./3d-sdf-cylinder.png "Cilindro")

<b>En:</b> Función SDF > Primitiva

</td>
<td width="100.00%" style="border: 0;" valign="top">

## Descripción

Una Función SDF para un cilindro de height ajustable, radio y redondeo de bordes.

</td>
</tr>
</table>

<a name='inputs'></a>

>[!INFO]
> 
> Para obtener más información sobre conceptos y flujos de trabajo que implican Funciones SDF, vaya a la página dedicada: [Trabajando con Funciones SDF](../../../../../../learning-tutorials/nodes/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

|  |  |
| :--- | :--- |
| <b>Height</b> *Flotante* | El height Z-up del cilindro desde su base.<br><br><i>Valor predeterminado: 1</i> |
| <b>Radio</b> *Flotante* | El radio del cilindro.<br><br><i>Valor predeterminado: 0,5</i> |
| <b>Redondeo</b> *Flotante* | El radio de los arcos redondeados aplicados a los bordes del cilindro.<br><br><i>Nota:</i> los bordes duros pueden aparecer donde se cruzan los radios de redondeo.<br><br><i>Valor predeterminado: 0</i> |
| <b>Posición de pivote (local)</b> *Flotante3* | Posición del espacio mundial del pivote local del cilindro, donde (0, 0, 0) coloca el pivote en el centro del cilindro.<br><br><i>Valor predeterminado: (0, 0, -0,5)</i> |
| <b>Posición central</b> *Flotante3* | Posición del espacio de entorno del pivote del cilindro.<br><br><i>Valor predeterminado: (0, 0, 0)</i> |
| <b>P</b> *Flotante3* | La posición espacial mundial transformada. Utilice esta entrada para aplicar transformaciones adicionales mediante los nodos <b>Desplazamiento P</b> y <b>Rotar P</b>.<br><br><i>Valor predeterminado: La posición espacial mundial sin transformar.</i> |
