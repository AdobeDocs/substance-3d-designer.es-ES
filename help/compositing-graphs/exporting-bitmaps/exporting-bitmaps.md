---
helpx_url: "https://helpx.adobe.com/es/substance-3d-designer/substance-compositing-graphs/exporting-bitmaps.html"
breadcrumb-title: ""
description: Aprenda a exportar texturas y mapas de bits desde Substance que componen gráficos para utilizarlos en aplicaciones y flujos de trabajo externos.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Exporting Bitmaps
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Exportación de mapas de bits
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '601'
ht-degree: 2%
---

# Exportación de mapas de bits

<table style="table-layout: fixed; border: 0;">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

Esta página explica cómo Substance 3D Designer puede exportar varios formatos de archivo de mapa de bits y cómo exportar varios mosaicos UV por lotes.Si desea [exportar a archivos de PSD](../exporting-psd-files/exporting-psd-files.md), hay una página dedicada independiente para esto.

</td>
<td width="70%" style="border: 0;" valign="top">

![Exportación simplificada](exporting-bitmaps.resources/exportflow.png "Exportación simplificada")

</td>
</tr>
</table>


## Exportación de conceptos

Conviene tener en cuenta lo siguiente al exportar un mapa de bits:

* **Exporta desde un gráfico**, no desde un paquete. Un paquete no genera contenido de imagen por sí mismo.
* El número (y la resolución) de mapas de bits exportados viene determinado por las **Salidas** de un gráfico.
* Filetype se establece para todos los mapas de bits/salidas.
* La exportación es diferente de la [publicación](../publishing-asset-files/publishing-substance-3d-asset-files-sbsar.md), asegúrate de que entiendes bien la diferencia.

## Visualización del cuadro de diálogo &quot;Exportar salidas&quot;

Una vez que esté listo para exportar, hay dos formas de acceder al cuadro de diálogo Exportar:

<table style="table-layout: fixed; border: 0;">
<tr style="border: 0;">
<td style="border: 0;" valign="top">

En la ventana [Explorador](../../interface/the-explorer-window/the-explorer-window.md), haga clic con el botón derecho en el gráfico que desea exportar y seleccione **&quot;Exportar salidas como mapas de bits&quot;**

![](exporting-bitmaps.resources/export-explorer.gif){zoomable="yes"}

</td>
<td style="border: 0;" valign="top">

En la [vista de gráficos](../../interface/the-graph-view/the-graph-view.md), haciendo clic en el botón Herramientas ![](exporting-bitmaps.resources/tools-button.png) y eligiendo **&quot;Exportar salidas...&quot;**

![](exporting-bitmaps.resources/export-graph.gif){zoomable="yes"}

</td>
</tr>
</table>

## Exportar texturas

El cuadro de diálogo &quot;Exportar salidas&quot; se abre de forma predeterminada en la ficha &quot;Texturas&quot;, lo que le permite exportar la salida de las texturas en el gráfico.
Le presenta opciones para personalizar su exportación.

1. **Destino:** Ubicación para guardar todos los archivos.
2. **Formato:** Tipo de archivo usado para todos los archivos exportados.
3. **Motivo:** Método genérico para generar tipos de archivo basados en palabras clave de metadatos. A continuación, se muestra un ejemplo de nombre de archivo basado en el primer resultado, para su verificación.\
   A continuación se muestran todas las opciones disponibles:
   * `$(graph)` - nombre del gráfico actual
   * `$(identifier)` - identificador de la salida actual
   * `$(description)`: descripción del resultado actual
   * `$(label)` - etiqueta de salida actual
   * `$(user\_data)`: datos de usuario personalizados del resultado actual
   * `$(group)` - grupo de salida de salida actual
   * `$(colorspace)` - espacio de color de la salida actual (solo disponible para los modos *OCIO* y *Adobe ACE* [administración de color](../../color-management/color-management.md))
4. **Salidas:** Active o desactive salidas y grupos de salida específicos del gráfico. Los botones activan o desactivan todo. Resulta útil cuando sólo ha cambiado un mapa de bits.
5. **Exportación automática:** Botón de alternancia para habilitar la reexportación automática de salidas de gráficos tan pronto como se realice un cambio. Solo para el gráfico actual. Puede ser pesado y lento dependiendo de la configuración.
6. **Exportar:** Exporta con la configuración actual o cierra el cuadro de diálogo.

![Cuadro de diálogo Exportar salidas](exporting-bitmaps.resources/fromgraph-1.png "Cuadro de diálogo Exportar salidas"){align="center"}

>[!INFO]
> 
> Las texturas se exportan con la resolución calculada en el gráfico, que a menudo heredará de la resolución principal del gráfico. Ve a la página [Tamaño de salida](../../compositing-graphs/output-size/output-size.md) para obtener más información sobre cómo se calcula la resolución de la imagen en los gráficos del Substance.

## Texturas por lotes

Cuando se trabaja con mallas de mosaico UV en Designer, el cuadro de diálogo Exportar se puede utilizar de una forma ligeramente diferente que permita la exportación por lotes de varios mosaicos UV a la vez. Asegúrate de que entiendes este flujo de trabajo y has asignado correctamente un [gráfico de Substance](../../compositing-graphs/substance-compositing-graphs.md) a uno o más mosaicos UV.\
La ficha por lotes también es una forma más rápida de exportar el gráfico a una resolución diferente a la resolución de trabajo (principal).

Inicie el diálogo con los mismos métodos que se detallan anteriormente, simplemente asegúrese de hacer clic con el botón derecho en *en el gráfico asignado a UV-Tile en el Explorador*, o de que ha *abierto el gráfico asignado a UV-Tile* específico en la vista del gráfico al utilizar el botón Herramientas.

1. **texturas por lotes:** Asegúrese de seleccionar esta ficha en lugar de la ficha estándar **Texturas**; de lo contrario, las opciones 2-3 no estarán disponibles.
2. **Mosaicos de UV:** Al igual que con las salidas, le permite activar o desactivar la exportación de Mosaicos de UV específicos.
3. **[Tamaño de salida](../../compositing-graphs/output-size/output-size.md):** Anula la resolución de exportación, lo que te permite trabajar de forma más pequeña y eficiente al exportar a tamaño máximo.

![Cuadro de diálogo Resultados de exportación por lotes](exporting-bitmaps.resources/batch.png "Cuadro de diálogo Resultados de exportación por lotes"){align="center"}

## MaterialX

Ve a la [página dedicada](../export-materialx/export-materialx.md) para obtener información sobre cómo exportar salidas de gráficos a [MaterialX](../../learning-tutorials/essentials/glossary/glossary.md#m).
