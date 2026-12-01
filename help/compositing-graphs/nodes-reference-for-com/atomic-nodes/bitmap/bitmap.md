---
helpx_url: "https://helpx.adobe.com/es/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/bitmap.html"
breadcrumb-title: ""
description: Utilice el nodo Mapa de bits para importar y utilizar imágenes de mapa de bits como texturas en los gráficos de composición de Substance.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Bitmap
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Mapa de bits
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '656'
ht-degree: 0%
---

# Mapa de bits

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Nodo atómico: Bitmap](../atomic-nodes.resources/comp_bitmap.png "Nodo atómico: Bitmap"){width="200px"}

<b>En:</b> nodos atómicos

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

Carga un [recurso de mapa de bits](../../../../resources/bitmap-resource/bitmap-resource.md) en el gráfico.

Este nodo se utiliza para importar un [mapa de bits](../../../../learning-tutorials/essentials/glossary/glossary.md#b) en el gráfico o para crear un nuevo mapa de bits para su uso con las [herramientas de pintura de mapas de bits](../../../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md).

Hay varias formas de crear este nodo, y todas ellas requieren que entiendas[&#x200B; la diferencia entre vincular e importar recursos.](../../../../resources/importing-linking-and-new/importing-linking-and-new-resources.md)

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="bitmap.resources/bitmap-tooltip.gif" alt="información sobre herramientas de mapa de bits" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

Puede crear el nodo desde cero o soltando un [mapa de bits](../../../../learning-tutorials/essentials/glossary/glossary.md#b) en un formato compatible en la vista de gráficos.

>[!TIP]
>
> Los mapas de bits de 8 bits generados o importados se pueden pintar usando las [herramientas de pintura de mapas de bits](../../../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md) del conjunto acoplado [Vista 2D](../../../../interface/2d-view/2d-view.md).

>[!IMPORTANT]
>
> Este nodo depende de un recurso externo, por lo que hay algunos puntos que se deben tener en cuenta al trabajar con ellos:
> 
> * Los nodos de mapa de bits pueden devolver color o escala de grises, pero el valor predeterminado es color aunque el recurso sea un mapa de bits en escala de grises. Esto puede afectar al rendimiento y la complejidad del gráfico, así que asegúrese siempre de cambiar al [modo de color](#parameters) de escala de grises si es necesario.
> * Al eliminar un nodo de mapa de bits no se elimina el [recurso de mapa de bits](../../../../resources/bitmap-resource/bitmap-resource.md) en el [paquete](../../../../learning-tutorials/essentials/glossary/glossary.md#p); debe hacerlo manualmente en el [Explorador](../../../../interface/the-explorer-window/the-explorer-window.md).
> * Por otro lado, tenga cuidado al eliminar un [recurso de mapa de bits](../../../../resources/bitmap-resource/bitmap-resource.md) en el Explorador: seguirá funcionando en el gráfico de esa sesión, ya que se guarda en la caché, pero el recurso se marcará como ausente la próxima vez que cargue el [paquete](../../../../learning-tutorials/essentials/glossary/glossary.md#p).
> * Cuando un gráfico de Substance está [preparado](../../../../learning-tutorials/essentials/glossary/glossary.md#c), la resolución del mapa de bits se fija en su resolución dentro del gráfico y no se basa en su tamaño original. Se recomienda asegurarse de que el &#39;Tamaño de salida&#39; [parámetro base](../../../../learning-tutorials/essentials/glossary/glossary.md#b) de un nodo de mapa de bits usa el [método de herencia](../../../../learning-tutorials/essentials/glossary/glossary.md#i) &#39;Absoluto&#39;, y el nodo va seguido de un nodo [Transformar 2D](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/transformation-2d/transformation-2d.md) establecido en &#39;Relativo al principal&#39; (es decir, la resolución del gráfico del host).


## Parámetros

|  |  |
| --- | --- |
| <b>Modo de color</b><br>Boolean | Determina el tipo de salida del nodo, para que se devuelva en color o en escala de grises. |
| <b>Ruta de recurso PKG</b><br>Cadena | Ruta de acceso al [recurso Bitmap](../../../../resources/bitmap-resource/bitmap-resource.md) al que hace referencia el nodo.   Se recomienda no escribir manualmente, pero copiar un recurso del explorador y pegarlo en el campo de texto del parámetro, o arrastrar y soltar un recurso de mapa de bits directamente desde el [Explorador](../../../../interface/the-explorer-window/the-explorer-window.md) al nodo Mapa de bits del gráfico. |
| <b>Modo de cambio de tamaño</b><br>Entero | Controla el tamaño del mapa de bits dentro del lienzo de salida:<ul><li><b>Estirar:</b> Estire el mapa de bits para rellenar el lienzo por completo.</li><li><b>Mantener relación de aspecto:</b> Escale la imagen para que se ajuste al lienzo, conservando la relación de aspecto original.</li><li><b>Sin cambio de tamaño:</b> No escale el mapa de bits. Esto recorta el mapa de bits si es más grande que el lienzo.</li></ul> |
| <b>Método Resize</b><br>Integer | Método de filtrado del mapa de bits cuando se cambia de tamaño:<ul><li><b>Suavizado:</b> Aplica filtros bilineales para interpolar píxeles con sus vecinos, de modo que el aspecto sea más suave y borroso.</li><li><b>Más cercano:</b> Aplica el valor del píxel más cercano tal cual, lo que da como resultado un aspecto más nítido pero suavizado.</li></ul> |
| <b>Alineación</b><br>Entero | Método para colocar el mapa de bits en el lienzo de salida cuando no lo rellena:<ul><li><b>Centrado:</b> Alinea el mapa de bits con el centro del lienzo de salida</li><li><b>Parte superior izquierda:</b> Alinee el mapa de bits con la esquina superior izquierda del lienzo de salida</li></ul><i>Nota:</i> Este parámetro se omite cuando <b>Modo de cambio de tamaño</b> está establecido en <code>Estirar</code>. |
| <b>Color de relleno</b><br>Flotante4 | Color usado para rellenar el espacio vacío cuando el mapa de bits no cubre toda la salida.<br><br><i>Nota:</i> Este parámetro se omite cuando <b>Modo de cambio de tamaño</b> está establecido en <code>Estirar</code>. |


## Funciones adicionales

### Herramientas de pintura de mapa de bits

Los mapas de bits se pueden editar en Designer. Obtenga más información sobre las herramientas de edición en [esta sección](../../../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md).

### contexto de UDIM

Cuando se trabaja en un gráfico de Substance en un contexto de UDIM, los nodos de mapa de bits que hacen referencia a recursos de mapa de bits configurados como plantillas de UDIM seleccionan automáticamente la imagen correcta para el mosaico UDIM actual.


## Ejemplos

<table style="table-layout:fixed">
    <tr style="border: 0;">
        <td style="border: 0;">
            <img src="bitmap.resources/bitmap-stretch.png" class="modal-image" alt="Modo de cambio de tamaño: Estirar" />
            <i>Modo de cambio de tamaño: Estirar</i>
        </td>
        <td style="border: 0;">
            <img src="bitmap.resources/bitmap-keep-aspect-ratio.png" class="modal-image" alt="Modo de cambio de tamaño: Mantener relación de aspecto" />
            <i>Modo de cambio de tamaño: Mantener relación de aspecto</i>
        </td>
        <td style="border: 0;">
            <img src="bitmap.resources/bitmap-no-resize.png" class="modal-image" alt="Modo de cambio de tamaño: Sin cambio de tamaño" />
            <i>Modo de cambio de tamaño: Sin cambio de tamaño</i>
        </td>
    </tr>
</table>
