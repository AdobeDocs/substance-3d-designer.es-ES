---
helpx_url: "https://helpx.adobe.com/es/substance-3d-designer/resources/importing-linking-and-new-resources.html"
breadcrumb-title: ""
description: Aprenda a importar, vincular y crear nuevos recursos en Substance 3D Designer para sus proyectos de materiales.
helpx_creative_field: ""
helpx_description: Designer > Resources > Importing, linking and new resources
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Importación, vinculación y nuevos recursos
user-guide-description: ""
user-guide-title: ""
source-git-commit: 69c74526c4f4c672e998f67d950ec2a63ada08ae
workflow-type: tm+mt
source-wordcount: '643'
ht-degree: 1%
---

# Importación, vinculación y nuevos recursos

Designer admite tres modos de traer o crear recursos para su uso en proyectos.

Se puede acceder a todos los métodos desde el menú contextual de un paquete o elemento de carpeta en el Explorador.

[Los recursos compatibles](../resources.md#resource-types) también se pueden colocar en un paquete para activar el proceso de importación.
Si se puede importar el recurso, se le pedirá que seleccione el modo de importación. Si no es así, el recurso se vinculará.

Los archivos que no son recursos compatibles o que no admiten [extracción](#extracted-resources) están vinculados como [recursos genéricos](../resources.md#resource-types).


## Nuevos recursos

Crear un nuevo recurso significa que un recurso del paquete se creará desde cero.

Estos incluyen mapas de bits, gráficos vectoriales y recursos de escenas 3D. El nuevo recurso se crea en el paquete y se puede editar en Designer.

Los mapas de bits y gráficos vectoriales creados funcionan de forma idéntica a los recursos importados. Para los mapas de bits, Designer crea un archivo en `<package_name>.resources` junto al paquete.

Los recursos de escena 3D se pueden crear desde la Vista 3D mediante la acción `Scene > Create 3D resource from current scene`.\
Ese recurso sólo se encuentra en los datos del paquete como una descripción de escena, que puede hacer referencia a archivos externos, como escenas y texturas 3D.


## Recursos importados

Importar un recurso significa que el archivo de origen se copia junto al archivo de SBS en una carpeta `<package_name>.resources` (mapas de bits) o se serializa directamente en los datos del paquete (gráficos vectoriales).
A continuación, la copia se utiliza como recurso en el paquete.

Un mapa de bits importado se puede editar en Designer con las [herramientas de pintura de mapas de bits](../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md) de la vista 2D. Lo mismo ocurre con los archivos de SVG importados mediante las [herramientas de edición vectorial](../../resources/vector-graphics-svg-res/vector-editing-tools/vector-editing-tools.md).

Los recursos importados **ya no están vinculados** a sus archivos de origen originales: los cambios realizados en el archivo de origen no se transfieren a la copia importada.

En el caso de [AxF files](../../resources/axf-appearance-exchange/axf-appearance-exchange-format.md), el proceso es un poco más complicado; Los gráficos de Substance y los recursos de mapa de bits se crean a partir del paquete AxF. Sin embargo, todas ellas pueden seguir editándose en sus respectivos editores: Vista de gráfico o Vista 2D.

>[!WARNING]
>
> En el caso de los paquetes nuevos, los recursos importados y nuevos no se guardan en el disco hasta que se guarda el paquete. Hasta entonces, todo vive en una ubicación temporal y se pierde cuando Designer está cerrado.


## Recursos vinculados

La vinculación de un recurso significa que Designer hará referencia al archivo de origen en su ubicación original en el disco. Ese archivo de origen es de **solo lectura**, lo que se indica mediante un icono de candado en el recurso.

Los recursos vinculados se **mantienen sincronizados** con sus archivos de origen: Si se modifica el archivo de origen, Designer volverá a cargar y actualizará automáticamente el recurso del paquete.

Por lo tanto, un mapa de bits que sea edited in Photoshop, gráficos vectoriales que se editen en Illustrator o una escena 3D que se edite en una aplicación 3D se pueden vincular a su paquete y se actualizarán automáticamente en Designer a medida que se guarde el archivo de origen.


## Recursos extraídos

Algunos archivos se pueden importar a Designer y su contenido se puede extraer en recursos que se pueden usar en su paquete.

Estos incluyen:

* [Archivos de Photoshop (PSD)](../../resources/psd-resource/psd-resource.md): Recursos de mapa de bits de capas.
* [Archivos de Illustrator (AI)](../../resources/ai-artboard-resource/ai-artboard-resource.md): Recursos de mapa de bits de mesas de trabajo.
* [Archivos AxF](../../resources/axf-appearance-exchange/axf-appearance-exchange-format.md): Gráficos de Substance y recursos de mapa de bits de datos y texturas de materiales.


## Eliminación de recursos

Al eliminar un recurso de un paquete, se muestra el cuadro de diálogo **Confirmar la eliminación del elemento**. Si otros recursos ** hacen referencia a algún elemento en proceso de eliminación, como [instancias de gráficos](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) y [recursos de mapa de bits](../../resources/bitmap-resource/bitmap-resource.md) utilizados en [gráficos de Substance](../../compositing-graphs/substance-compositing-graphs.md), el cuadro de diálogo incluirá una *advertencia y una lista* de estos elementos.

>[!WARNING]
>
> Designer no puede hacer un seguimiento de las referencias a recursos en otros paquetes que *no están cargados* actualmente.
>
> Por lo tanto, se recomienda tener en cuenta la eliminación de recursos y tomar medidas para evitar que se rompan las dependencias en otros paquetes.
> Estas acciones incluyen *quitar todos los usuarios* de estos recursos antes de la eliminación.

![&#39;Recurso eliminado en uso&#39; advertencia](importing-linking-and-new-resources.resources/confirm-item-removal.png "&#39;Recurso eliminado en uso&#39; advertencia"){width="512px" align="center" zoomable="yes"}
