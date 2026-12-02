---
helpx_url: "https://helpx.adobe.com/es/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/pixel-processor.html"
breadcrumb-title: ""
description: Utilice el nodo Procesador de píxeles para procesar píxeles individuales mediante expresiones personalizadas para la manipulación avanzada de texturas.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Pixel processor
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Procesador de píxeles
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '359'
ht-degree: 1%
---

# Procesador de píxeles

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Nodo atómico: Procesador de píxeles](../atomic-nodes.resources/comp_pixelprocessor.png "Nodo atómico: Procesador de píxeles"){width="200px"}

<b>En:</b> nodos atómicos

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

Genera una imagen en la que el valor de cada píxel es el resultado del [gráfico de funciones de Substance](../../../../function-graphs/the-function-graph/the-function-graph.md) especificado.

El Procesador de píxeles le permite ejecutar una función personalizada para cada píxel que se devuelve como salida, en una entrada opcional.

Es, con mucho, el nodo más versátil, ya que permite ejecutar cualquier operación matemática y devolver resultados dentro del gráfico.

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="pixel-processor.resources/pixel-processor-tooltip.gif" alt="información sobre herramientas del procesador de píxeles" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

De forma similar a [FX-Map](../../../../function-graphs/fxmaps/fxmaps.md), es necesario configurar la funcionalidad interna para realizar cualquier cosa. Donde el Procesador de píxeles difiere de FX-Map es que no se centra en colocar patrones, con múltiples funciones que controlan la forma y la colocación del patrón. En su lugar, se ejecuta una sola función en paralelo para cada píxel, donde cada píxel desconoce los resultados de cálculo de sus vecinos.

El Procesador de píxeles es similar al [Procesador de valor](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/value-processor/value-processor.md), que se ejecuta en valores únicos y puede proporcionar una optimización agradable en comparación con el Procesador de píxeles.

Para cualquiera que esté acostumbrado a crear funciones de [sombreador](../../../../learning-tutorials/essentials/glossary/glossary.md#s) en editores basados en nodos, el Procesador de píxeles debe ofrecer un entorno familiar.

>[!TIP]
>
> Consulte la sección [Proyectos de muestra](#sample-projects) que aparece a continuación para empezar a usar Procesadores de píxeles y [gráficos de funciones de Substance](../../../../function-graphs/the-function-graph/the-function-graph.md).
> Trabajar con este tipo de gráfica y realizar operaciones matemáticas es obligatorio para obtener cualquier cosa de este nodo.
>
> El nodo [Procesador de valor](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/value-processor/value-processor.md) también es un buen punto de partida para obtener información sobre .
> 
> También recomendamos estar familiarizados con el concepto de [UV](../../../../learning-tutorials/essentials/glossary/glossary.md#u), [muestreo de textura](../../../../learning-tutorials/essentials/glossary/glossary.md#t) y vectores.


## Parámetros

|  |  |
| --- | --- |
| <b>Modo de color</b> *Booleano* | Alterna entre una imagen de salida en escala de grises y en color. |
| <b>Función por píxel</b> *Flotante/Flotante4* | [Gráfico de funciones de Substance](../../../../function-graphs/the-function-graph/the-function-graph.md) por píxel en la imagen de salida.   Use el nodo [Get Flotante2](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/get-nodes/get-nodes.md) establecido en la variable <b>$pos</b> para tener acceso a la posición [normalizada](../../../../learning-tutorials/essentials/glossary/glossary.md#n) del píxel actual. |

## Conectores de entrada

|  |  |
| --- | --- |
| <b>Imagen de entrada #</b> *Escala de grises/Color* | Use un nodo [Sample color](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/sampler-nodes/sampler-nodes.md) o [Sample grayscale](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/sampler-nodes/sampler-nodes.md) para obtener acceso a los valores de la entrada del índice especificado. |


## Ejemplos

*Próximamente.*


## Proyectos de muestra

<table style="border: 0">
{{sample-pixel-processor}}
{{sample-pixel-processor-convolution}}
{{sample-pixel-processor-loop}}
{{sample-functions-in-sbs-graphs}}
</table>
