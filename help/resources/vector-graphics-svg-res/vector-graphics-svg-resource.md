---
helpx_url: "https://helpx.adobe.com/es/substance-3d-designer/resources/vector-graphics-svg-resource.html"
breadcrumb-title: ""
description: Importa y utiliza gráficos vectoriales de SVG como recursos en Substance 3D Designer para la creación procedimienta de materiales.
helpx_creative_field: ""
helpx_description: Designer > Resources > Vector graphics (SVG) resource
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Recurso de gráficos vectoriales (SVG)
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '792'
ht-degree: 1%
---

# Recurso de gráficos vectoriales (SVG)

Substance 3D Designer admite un tipo y un conjunto de funciones de gráficos vectoriales limitados mediante el formato de SVG (Gráficos vectoriales escalables). Los archivos de SVG se pueden incorporar como recursos externos o se pueden crear directamente en Designer.

Cuando se importan o crean, sus datos se serializan directamente en los datos del paquete, por lo que no se necesitan archivos externos. Luego se pueden editar en la vista 2D con las [herramientas de edición de vectores](../../resources/vector-graphics-svg-res/vector-editing-tools/vector-editing-tools.md).

Los gráficos vectoriales se pueden usar en Substance como a través del [nodo SVG](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/svg/svg.md) que los [rasteriza](../../learning-tutorials/essentials/glossary/glossary.md#r) en píxeles.

>[!TIP]
>
> Se pueden importar **archivos de Adobe Illustrator** (`.ai`) en Designer. Consulte [Recursos de mapa de bits de archivos de Illustrator](#bitmap-resources-from-illustrator-files) a continuación.


## Atributos

Los recursos de SVG de un paquete tienen una serie de atributos que puede personalizar. La mayoría de los atributos no tienen un propósito principal y son para filtros de biblioteca, pero una minoría afecta a la calidad de procesamiento.

| Nombre del atributo | Propósito |
| :-- | :-- |
| **Identificador** | Se utiliza para hacer referencia al recurso SVG en un paquete, debe ser único. |
| **Ruta de archivo** | Ruta de acceso en el disco del archivo de SVG al que hace referencia el recurso. |
| **Descripción** | La descripción que se muestra en la información sobre herramientas de [Explorer](../../interface/the-explorer-window/the-explorer-window.md) y [Library](../../interface/the-library/the-library.md) para este recurso. |
| **Categoría** | Se usa para [ordenar y seleccionar el recurso](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) en la [biblioteca](../../interface/the-library/the-library.md). |
| **Etiqueta** | Se usa para [ordenar y seleccionar el recurso](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) en la [biblioteca](../../interface/the-library/the-library.md). |
| **Autor** | Se usa para [ordenar y seleccionar el recurso](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) en la [biblioteca](../../interface/the-library/the-library.md). |
| **URL de autor** | Se usa para [ordenar y seleccionar el recurso](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) en la [biblioteca](../../interface/the-library/the-library.md). |
| **Etiquetas** | Se usa para [ordenar y seleccionar el recurso](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) en la [biblioteca](../../interface/the-library/the-library.md). |
| **Datos de usuario** | Datos adicionales opcionales, no se utilizan en gráficos vectoriales. |
| **Mostrar en biblioteca** | Determina si el recurso SVG debe estar oculto en [la vista Biblioteca.](../../interface/the-library/the-library.md) |
| **Calidad de Gráficos vectoriales** | Afecta a la calidad de procesamiento. El rango no es lineal y la mejor calidad se alcanza en 0,5. |


## Creación de SVG

Dado que Designer solo admite un conjunto limitado de funciones, debe tener en cuenta las funciones visuales que se utilizan.

En general, lo siguiente es cierto:

* Solo se garantiza que las formas simples y simples y los trazados se dibujen correctamente
* Los trazos son compatibles, pero solo producen un trazo de 1 píxel de ancho y se omite el estilo de trazo
* Los estilos de línea discontinua se romperán definitivamente
* El texto debe convertirse en trazados o contornos para que se pueda representar
* Las siguientes funciones no son compatibles:
  * [Trazados compuestos](https://helpx.adobe.com/ie/illustrator/desktop/manage-objects/reshape-transform-objects/create-compound-paths.html)
  * Funciones avanzadas como los degradados
  * Elementos de estilo para propiedades CSS


## Opciones de exportación recomendadas

Las opciones de exportación son ligeramente diferentes para cada aplicación:

<table style="border: 0">
<tr style="border: 0">
<td width="70%" style="border: 0" valign="top">

### Adobe Illustrator

[Adobe Illustrator](https://www.adobe.com/es/products/illustrator.html) te ofrece el máximo control sobre las exportaciones de tu SVG si prestas atención a las siguientes opciones.

* **Guardar como**, *no* &#39;Exportar como&#39;!
* **Los trazos** no son compatibles; usa `Object > Path > Outline Stroke` para mostrarlos de manera fiable.
* **Perfil de SVG** no importa mucho, aunque el perfil `Tiny` utilizará (principalmente) la configuración predeterminada que sea definitivamente correcta
* **Fuentes**: Convertir en contorno
* **Propiedades CSS:** Cualquier opción *distinta de* &#39;Elementos de estilo&#39;
* **Conservar capacidades de edición de Illustrator**: Desmarcado
* **Interactivo**: Desmarcado

La imagen de la derecha muestra las opciones de exportación recomendadas.

>[!IMPORTANT]
>
> Las mesas de trabajo pueden afectar al resultado del archivo de SVG generado. Algunas plantillas de archivo de Illustrator presentan varias mesas de trabajo.\
> Intente tener solo una mesa de trabajo correctamente recortada y selecciónela en la ventana de la mesa de trabajo al guardarla como SVG.

</td>
<td width="30%" style="border: 0" valign="top">

![Opciones de exportación del SVG de Illustrator](vector-graphics-svg-resource.resources/svg-export-options-ai.jpg "Opciones de exportación del SVG de Illustrator"){zoomable="yes" align="center"}
*Haga clic para ampliar*

</td>
</tr>
</table>

### Inkscape

Inkscape guarda de forma nativa como SVG, pero con menos control sobre el formato de archivo. Los archivos de Inkscape funcionarán principalmente de forma nativa en la aplicación, pero con algunas limitaciones:

* Los trazos solo se muestran con un ancho de 1 px en Substance 3D Designer. Usa **Ruta > Trazo a trazado** para que funcionen.
* El texto no funcionará. Usa **Ruta > Objeto a ruta** para que el texto funcione.

### Adobe Photoshop

Photoshop tiene un exportador de SVG muy limitado (`File > Export > Export as..`) que actualmente no puede producir resultados correctos para Substance 3D Designer. Puede obtener información sobre la forma y la ruta, pero Style siempre se guarda como Elements, lo que no es compatible.

Se puede usar para máscaras de formas simples en blanco y negro, donde una solución es extraer el Alpha del SVG usando [Alpha Split](../../compositing-graphs/nodes-reference-for-com/node-library/filters/channels/alpha-split/alpha-split.md).

Como alternativa, un SVG exportado por Photoshop puede ser [Importado](../../resources/importing-linking-and-new/importing-linking-and-new-resources.md), lo que le permite [editar la información de estilo de forma nativa dentro de la aplicación.](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/svg/svg.md)

>[!TIP]
>
> Se pueden importar **archivos de Photoshop** (`.psd`) en Designer y las capas que contienen se extraen y se convierten en [recursos de mapa de bits](../bitmap-resource/bitmap-resource.md).\
> Los gráficos vectoriales presentes en las capas se rasterizan.
>
> Obtenga más información en la página dedicada: [Importando archivos de Photoshop](../psd-resource/psd-resource.md).



## Recursos de mapa de bits de archivos de Illustrator

<table style="border: 0;">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![ai-filetype-icon.png](vector-graphics-svg-resource.resources/ai-filetype-icon.png){width="64"}

</td>
<td width="70%" style="border: 0;" valign="top">

Los archivos de Adobe Illustrator (`.ai`) se pueden importar en Designer. Las mesas de trabajo incluidas en estos archivos se extraen, rasterizan y convierten en recursos de mapa de bits.

Este método implica rasterizar las mesas de trabajo con todas las características visuales intactas (degradados, trazos, motivos, efectos, etc.) al coste de descartar la información del vector.

Obtenga más información en la página dedicada: [Importando archivos de Illustrator](../ai-artboard-resource/ai-artboard-resource.md)

</td>
</tr>
</table>
