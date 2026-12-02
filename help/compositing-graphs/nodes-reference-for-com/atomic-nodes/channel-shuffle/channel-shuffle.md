---
helpx_url: "https://helpx.adobe.com/es/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/channel-shuffle.html"
breadcrumb-title: ""
description: Utilice el nodo Mezcla de canales para reorganizar los canales de color en las texturas para crear efectos de color e intercambiar canales.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Channels shuffle
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Orden aleatorio de canales
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '267'
ht-degree: 7%
---

# Orden aleatorio de canales

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Nodo atómico: Reorganización de canales](../atomic-nodes.resources/comp_shuffle.png "Nodo atómico: Mezcla de canales"){width="200px"}

<b>En:</b> nodos atómicos

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

Reorganiza los canales de color de una o dos imágenes de entrada en la imagen de salida.

Es decir, toma dos entradas y le permite devolver una salida donde cualquiera de los canales Rojo, Verde, Azul y Alfa se intercambian o se establecen en cualquiera de los canales de la entrada.

Básicamente, te permite empaquetar e intercambiar canales de RGB de cualquier forma posible. Las entradas de escala de grises se tratan como si fueran de color: El rojo, el verde, el azul y el Alpha devuelven los mismos valores.

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="channel-shuffle.resources/channels-shuffle-tooltip.gif" alt="información sobre herramientas de reorganización de canales" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

El Mezcla de canales tiene opciones básicas, pero en la mayoría de los casos de empaquetado de canales o de eliminación y configuración de canales alfa es más rápido usar [Combinación RGBA](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/channels/rgba-merge/rgba-merge.md), [División RGBA](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/channels/rgba-split/rgba-split.md), [Combinación de Alpha](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/channels/alpha-merge/alpha-merge.md) y [División de Alpha](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/channels/alpha-split/alpha-split.md). Están configurados para realizar acciones predeterminadas que no requieren cambiar varios parámetros y convertir a escala de grises posteriormente. Si buscas una versión más avanzada con más opciones de fusión, consulta [Mezclador de canales](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/adjustments/channel-mixer/channel-mixer.md).



## Parámetros

|  |  |
| --- | --- |
| <b>Canal rojo</b> *Entero* | Elija el canal de origen que se insertará en el canal rojo de la imagen de salida. |
| <b>Canal verde</b> *Entero* | Elija el canal de origen que se insertará en el canal verde de la imagen de salida. |
| <b>Canal azul</b> *Entero* | Elija el canal de origen que se insertará en el canal azul de la imagen de salida. |
| <b>Canal alfa</b> *Entero* | Elija el canal de origen que se insertará en el canal alfa de la imagen de salida. |

## Conectores de entrada

|  |  |
| --- | --- |
| <b>Entrada 1</b> *Color/Escala de grises* PRINCIPAL | Imagen de entrada principal. |
| <b>Entrada 2</b> *Color/Escala de grises* | Imagen de entrada secundaria. |


## Ejemplos

*Próximamente.*
