---
helpx_url: "https://helpx.adobe.com/es/substance-3d-designer/resources/bitmap-resource.html"
breadcrumb-title: ""
description: Aprenda a importar, crear y utilizar recursos de mapa de bits en Substance 3D Designer para la creación de materiales basados en texturas.
helpx_creative_field: ""
helpx_description: Designer > Resources > Bitmap resource
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Recurso de mapa de bits
user-guide-description: ""
user-guide-title: ""
source-git-commit: 321f200d947104d22d1df19522750b4cb060bbf0
workflow-type: tm+mt
source-wordcount: '545'
ht-degree: 1%
---

# Recurso de mapa de bits

Un recurso de mapa de bits es un recurso en un [paquete](../../learning-tutorials/essentials/glossary/glossary.md#p).

Se puede usar en Substance gráficos a través del [nodo Bitmap](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md), insertado como entrada en los [bakeres](../../bakers/bakers.md), aplicados directamente como textura en la [Vista 3D](../../interface/3d-view/3d-view.md), ...


## Almacenamiento

Los mapas de bits suelen ser el recurso más grande con el que Designer trata. Es por eso que es bueno que entiendas cómo maneja Designer estos archivos con sus dos tipos de archivo principales.

### En archivos de Substance 3D (SBS)

El modo en que se almacenan los mapas de bits en SBS depende de si los [vincula o los importa](../../resources/importing-linking-and-new/importing-linking-and-new-resources.md), asegúrese de que está familiarizado con el concepto primero.\
Los mapas de bits creados o importados se pueden editar con las [herramientas de pintura de mapas de bits](../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md).

A diferencia de los recursos de SVG (Gráficos vectoriales), los mapas de bits siempre se almacenan externamente:
* Se hace referencia a los mapas de bits **vinculados** en contexto en su ubicación actual en el disco, y Designer mantiene una referencia a esa ubicación en los datos del paquete.
* **Se han creado o importado** mapas de bits en paquetes nuevos que se mantienen en una ubicación temporal hasta que el archivo del paquete se guarda en el disco. Una vez guardados en el disco, los mapas de bits se almacenan en una carpeta `<package_name>.resources` junto al paquete.

### En Substance 3D Assets (SBSAR)

En [archivos SBSAR](../../compositing-graphs/publishing-asset-files/publishing-substance-3d-asset-files-sbsar.md), los mapas de bits que participan activamente en el resultado de los gráficos se *incrustan* en el archivo. Esto significa que tienen un gran impacto en el tamaño del archivo SBSAR final.

>[!TIP]
>
> Puede obtener más información sobre este impacto en la página [Directrices de reducción de tamaño de archivo](../../learning-tutorials/essentials/best-practices/filesize-reduction-gui/filesize-reduction-guidelines.md) en la sección [Prácticas recomendadas](../../learning-tutorials/essentials/best-practices/best-practices.md).\
> La página ofrece recomendaciones para minimizar el tamaño de archivo de los mapas de bits incrustados en los archivos SBSAR.


## Tipo de archivo, modo de color y resolución

Aunque se admiten muchos tipos de archivos de imagen, elija el que mejor se adapte a su caso de uso.\
Entre los criterios pertinentes se incluyen:
* **Compresión:** Sin pérdida o con pérdida, y el efecto en el tamaño del archivo.
* **Profundidad de bits:** Compatibilidad con degradados suaves, precisión de punto flotante e imágenes HDR.
* **Modo de color:** RGB, RGBA, escala de grises.


## Atributos

Los recursos de mapa de bits de un paquete tienen una serie de atributos que puede personalizar.\
La mayoría de los atributos no tienen un propósito principal y son para filtros de biblioteca, aunque una minoría afecta al tamaño de archivo.

| Nombre | Descripción |
| :-- | :-- |
| **Identificador** | Se utiliza para hacer referencia al recurso de mapa de bits en un paquete, debe ser único. |
| **Ruta de archivo** | Ruta de acceso en disco del mapa de bits al que hace referencia el recurso. |
| **Descripción** | La descripción que se muestra en la información sobre herramientas de [Explorer](../../interface/the-explorer-window/the-explorer-window.md) y [Library](../../interface/the-library/the-library.md) para este recurso. |
| **Categoría** | Se usa para [ordenar y seleccionar el recurso](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) en la [biblioteca](../../interface/the-library/the-library.md). |
| **Etiqueta** | Se usa para [ordenar y seleccionar el recurso](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) en la [biblioteca](../../interface/the-library/the-library.md). |
| **Autor** | Se usa para [ordenar y seleccionar el recurso](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) en la [biblioteca](../../interface/the-library/the-library.md). |
| **URL de autor** | Se usa para [ordenar y seleccionar el recurso](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) en la [biblioteca](../../interface/the-library/the-library.md). |
| **Etiquetas** | Se usa para [ordenar y seleccionar el recurso](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) en la [biblioteca](../../interface/the-library/the-library.md). |
| **Datos de usuario** | Datos adicionales opcionales, no utilizados en mapas de bits. |
| **Mostrar en biblioteca** | Determina si el mapa de bits debe estar oculto en [la vista de biblioteca.](../../interface/the-library/the-library.md) |
| **Formato de mapa de bits** | Tanto RAW como Jpeg, tienen un gran efecto en el tamaño de archivo SBSAR. Consulta nuestras [directrices de reducción de tamaño de archivo](../../learning-tutorials/essentials/best-practices/filesize-reduction-gui/filesize-reduction-guidelines.md) para obtener más información. |
| **Calidad de compresión de mapa de bits** | Solo tiene un efecto con la compresión JPEG y determina el equilibrio calidad/tamaño de archivo. |


## Recursos de mapa de bits de archivos de Photoshop y Illustrator

<table style="border: 0;">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![psd-filetype-icon.png](bitmap-resource.resources/psd-filetype-icon.png){width="64"}
![ai-filetype-icon.png](bitmap-resource.resources/ai-filetype-icon.png){width="64"}

</td>
<td width="70%" style="border: 0;" valign="top">

Los archivos de Adobe Photoshop (`.psd`) y Adobe Illustrator (`.ai`) se pueden importar en Designer. Las capas y mesas de trabajo incluidas en estos archivos se extraen y se convierten en recursos de mapa de bits.

Más información en las páginas dedicadas:
* [Importación de archivos de Photoshop](../psd-resource/psd-resource.md)
* [Importación de archivos de Illustrator](../ai-artboard-resource/ai-artboard-resource.md)

</td>
</tr>
</table>
