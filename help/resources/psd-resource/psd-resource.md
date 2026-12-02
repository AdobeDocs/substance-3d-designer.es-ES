---
hold: true
title: Importación de archivos de Photoshop
description: Designer > Recursos > Importación de archivos de Photoshop
source-git-commit: 2b17a030b82d3a96f02aa4c0c1bef76c6526df65
workflow-type: tm+mt
source-wordcount: '641'
ht-degree: 0%
---

# Importación de archivos de Photoshop

<table style="border: 0;">
<tr style="border: 0;">
<td width="15%" style="border: 0;" valign="top">

<img src="psd-resource.resources/psd-filetype-icon.png" alt="Icono de archivo de Adobe Illustrator">

</td>
<td width="85%" style="border: 0;" valign="top">

Designer admite la extracción del lienzo y las capas de archivos de Adobe Photoshop (`.psd`) en [recursos de mapa de bits](../../resources/bitmap-resource/bitmap-resource.md).

[Las capas](https://helpx.adobe.com/es/photoshop/desktop/create-manage-layers/get-started-layers/layers-overview.html) son el componente individual de una ilustración en un archivo de Photoshop. Cada capa se extrae en un recurso de mapa de bits independiente.

</td>
</tr>
</table>


## Importación de capas

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

La extracción de capas se puede activar mediante una de las opciones siguientes:
* Colocando el archivo `.psd` en un paquete o carpeta en el Explorador
* Colocando el archivo `.psd` en un gráfico del Substance
* Mediante la acción **Vínculo > Mapa de bits** en el menú contextual de un paquete o carpeta en el Explorador

Se abrirá el cuadro de diálogo **Seleccionar imágenes**, que le permitirá seleccionar las capas que desea extraer en los recursos de mapa de bits.\
El elemento superior del archivo de Photoshop es el lienzo, que es la versión acoplada de la ilustración. Los otros elementos son las capas individuales.

La opción **marco completo** permite extraer las capas dentro de los límites del lienzo completo, en lugar de su cuadro delimitador discreto.\
Esto resulta útil para conservar las posiciones relativas de las capas que llegan a los límites del lienzo.

>[!INFO]
> 
> La extracción de capas se realiza mediante una herramienta dedicada llamada `psdparse`. Se llama al cargar un archivo `.psd` y se mostrará en los procesos en ejecución del sistema.

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="psd-resource.resources/psd-layer-import-dialog.png" alt="Extracción de capas en el cuadro de diálogo Seleccionar imágenes">

</td>
</tr>
</table>

<table style="border: 0;">
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### Recurso de capa a mapa de bits

Los recursos de mapa de bits se crearán en una carpeta con el nombre del archivo `.psd` con un icono dedicado y se denominarán según las capas del archivo de Photoshop.

Cada recurso de mapa de bits es una [rasterización](../../learning-tutorials/essentials/glossary/glossary.md#r) de la capa correspondiente, con la resolución de esa capa. Es decir, los vectores y el texto se representan en píxeles.\
Esto también se aplica al lienzo acoplado, que recibe el nombre del archivo `.psd`.

Al usar los recursos de mapas de bits en un gráfico de Substance como [nodos de mapa de bits](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md), puede usar el parámetro **Modo de cambio de tamaño** de los nodos para controlar cómo se asignan las capas a las texturas en resoluciones de potencia de dos.

El nodo Bitmap se crea automáticamente con la menor resolución de potencia de dos que cabe en la capa, y su parámetro **Resize mode** se establece en `Stretch` de forma predeterminada.

</td>
<td width="30%" style="border: 0;" valign="top">

<img class="modal-image" src="psd-resource.resources/psd-layer-explorer.png" alt="Extracción de capas en el cuadro de diálogo Seleccionar imágenes">

</td>
</tr>
</table>

>[!NOTE]
> 
> Si el archivo de Photoshop usa *fuentes* que no están instaladas en el sistema, las capas se rasterizarán con pictogramas que faltan.\
> En ese caso, es posible que deba instalar las fuentes o rasterizar el texto a píxeles en Photoshop antes de importarlo.

### Archivo de capa como identificador

El recurso de mapa de bits señala a la versión rasterizada de la capa por su nombre de archivo. E.g. el recurso de mapa de bits hace referencia a una capa `my_layer` con la ruta de acceso `<psd_file_path>/my_layer.png`.

Esto significa que estos recursos funcionan igual que los recursos de mapa de bits normales y reordenar las capas en el archivo `.psd` no rompe el vínculo con sus recursos de mapa de bits correspondientes.

Consulta la sección [Actualización automática](#auto-refresh) a continuación para obtener más información sobre cómo gestiona Designer los cambios en el archivo `.psd`.


## Actualización automática

Cuando el archivo de origen `.psd` se edita y se guarda en Photoshop, sus capas se vuelven a extraer automáticamente y los recursos de mapa de bits correspondientes se actualizan automáticamente.

Sin embargo, no se tienen en cuenta los cambios en la cantidad o los nombres de las capas. Más concretamente:
* Los nombres de los recursos de mapa de bits se establecen durante la importación inicial y no se actualizan cuando cambian los nombres de las capas.
* Las capas eliminadas o renombradas dan como resultado una advertencia de `Linked file not found` en los recursos de mapa de bits correspondientes. El recurso todavía se puede eliminar manualmente.
* Las capas añadidas no se importan automáticamente. Puede volver a importar el archivo `.psd` para extraer las nuevas capas en recursos de mapa de bits.

## Archivos de Photoshop en la biblioteca

Los archivos de Photoshop se pueden mostrar en la biblioteca de Designer cuando están presentes en una ubicación [agregada a la biblioteca](../../interface/preferences-window/project-settings/project-settings.md#library) y se ha [configurado un filtro de biblioteca para que sean detectables](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md).

Las capas del archivo Photoshop también se muestran si la configuración **Mostrar capas en documentos de Photoshop** está encima de la lista de ubicaciones agregadas en la configuración del proyecto.
