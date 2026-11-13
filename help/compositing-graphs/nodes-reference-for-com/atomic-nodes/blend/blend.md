---
helpx_url: "https://helpx.adobe.com/es/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/blend.html"
breadcrumb-title: ""
description: Utilice el nodo Fusión para fusionar dos texturas mediante distintos modos de fusión para crear efectos compuestos.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Blend
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Fusión
user-guide-description: ""
user-guide-title: ""
source-git-commit: 690c13636931baf27895640648dd4a90b10c5d08
workflow-type: tm+mt
source-wordcount: '329'
ht-degree: 8%
---

# Fusión

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Nodo atómico: Fusión](blend.resources/comp_blend_1.png "Nodo atómico: Fusión"){width="100%"}

<b>En:</b> nodos atómicos

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

Combina dos imágenes con un modo de fusión especificado y una máscara opcional.

Es el nodo más útil de todos los nodos atómicos, casi cualquier gráfico que se genere en [Substance 3D Designer](https://www.adobe.com/es/products/substance3d-designer.html) utilizará este nodo.

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="blend.resources/blend-tooltip.gif" alt="información sobre herramientas de blend" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

Su funcionalidad es similar a tener dos capas una encima de la otra en [Substance 3D Painter](https://www.adobe.com/es/products/substance3d-painter.html) o [Photoshop](https://www.adobe.com/ch_fr/products/photoshop/landpa.html), que se mezclan por el modo de fusión establecido en la capa superior.

>[!TIP]
>
> Obtenga información sobre los modos de fusión disponibles en el nodo de Fusión en [esta página dedicada](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/blend/blending-modes-des/blending-modes-description.md).



## Parámetros

|  |  |
| --- | --- |
| <b>Opacidad</b> *Flotante* | Opacidad de la capa frontal que se fusiona con el fondo. Funciona independientemente de la entrada Opacidad y actúa como un multiplicador adicional a la misma. |
| <b>Modo de fusión</b> *Entero* [Estático](../../../../learning-tutorials/essentials/glossary/glossary.md#static-parameter) | Define la operación de fusión que se va a utilizar.   Consulte la [página dedicada sobre los modos de fusión](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/blend/blending-modes-des/blending-modes-description.md). |
| <b>Mezcla alfa</b> *Entero* [Estático](../../../../learning-tutorials/essentials/glossary/glossary.md#static-parameter) | Determina el comportamiento de fusión cuando las entradas de color tienen canales alfa:<ul data-preserve-html="true"> <li data-preserve-html="true">Utilizar alfa de origen</li> <li data-preserve-html="true">Ignorar alfa</li> <li data-preserve-html="true">Fusión de alfa recto</li> <li data-preserve-html="true">Mezcla alfa premultiplicada</li> </ul> |
| <b>Área de recorte</b> *Flotante4* [Estático](../../../../learning-tutorials/essentials/glossary/glossary.md#static-parameter) | Permite definir una región de recorte personalizada que se comporte como una máscara de opacidad adicional. Cualquier área recortada muestra solo el fondo. |

## Conectores de entrada

|  |  |
| --- | --- |
| <b>Primer plano</b> *Escala de grises/Color* | Capa superior o frontal de la operación de Fusión. |
| <b>Fondo</b> *Escala de grises/Color* PRINCIPAL | Capa inferior o de fondo de la operación de fusión. |
| <b>Opacidad</b> *Escala de grises* | Entrada opcional de máscara de Alpha. |

>[!IMPORTANT]
>
> Los nodos de Fusión tienen entradas dinámicas que cambian entre Escala de grises y Color en función de sus conexiones.<b> Un nodo de Fusión solo puede mezclar dos entradas del mismo tipo: </b>.
> 
> Si se conecta una entrada de color y escala de grises al primer plano y al fondo, se producirá una línea de conexión roja discontinua, lo que indica un error de cálculo.
> 
> Esta es la razón número uno por la que los nuevos usuarios tienen problemas con las conexiones en color o en escala de grises: asegúrese de que ambas conexiones son del mismo tipo.


## Ejemplos

*Próximamente.*
