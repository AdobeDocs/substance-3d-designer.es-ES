---
hold: true
title: Importación de archivos de Illustrator
description: Designer > Recursos > Importación de archivos de Illustrator
source-git-commit: 2b17a030b82d3a96f02aa4c0c1bef76c6526df65
workflow-type: tm+mt
source-wordcount: '604'
ht-degree: 0%
---

# Importación de archivos de Illustrator

<table style="border: 0;">
<tr style="border: 0;">
<td width="15%" style="border: 0;" valign="top">

<img src="ai-artboard-resource.resources/ai-filetype-icon.png" alt="Icono de archivo de Adobe Illustrator">

</td>
<td width="85%" style="border: 0;" valign="top">

Designer permite extraer las mesas de trabajo de los archivos de Adobe Illustrator (`.ai`) en [recursos de mapa de bits](../../resources/bitmap-resource/bitmap-resource.md).

[Las mesas de trabajo](https://helpx.adobe.com/es/illustrator/desktop/create-manage-artboards/add-edit-artboards/introduction-to-artboards.html) son los lienzos individuales de un archivo de Illustrator. Cada mesa de trabajo se extrae en un recurso de mapa de bits independiente.

</td>
</tr>
</table>

>[!NOTE]
>
> Esta función no está disponible en Linux.\
> En esa plataforma, `.ai` archivos se importan como recursos genéricos y los paquetes existentes que hacen referencia a mesas de trabajo se cargarán con recursos de mapa de bits que generen `Linked file not found` advertencias.

## Importación de mesas de trabajo

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

La extracción de la mesa de trabajo se puede activar mediante:
* Colocando el archivo `.ai` en un paquete o carpeta en el Explorador
* Colocando el archivo `.ai` en un gráfico del Substance
* Usando la acción **Vínculo > Archivo de Illustrator** en el menú contextual de un paquete o carpeta en el Explorador

Se abrirá el cuadro de diálogo **Seleccionar imágenes**, que le permitirá seleccionar las mesas de trabajo que desea extraer en los recursos de mapa de bits.

>[!INFO]
> 
> La extracción de la mesa de trabajo se realiza mediante una herramienta dedicada llamada `aiserver`. Se llama al cargar un archivo `.ai` por primera vez en una sesión y se mostrará en los procesos en ejecución del sistema.

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="ai-artboard-resource.resources/ai-artboard-import-dialog.png" alt="Extracción de mesas de trabajo en el cuadro de diálogo Seleccionar imágenes">

</td>
</tr>
</table>

<table style="border: 0;">
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### Mesa de trabajo a recurso de mapa de bits

Los recursos de mapa de bits se crearán en una carpeta con el nombre del archivo `.ai` con un icono dedicado y se denominarán según las mesas de trabajo del archivo de Illustrator.

Cada recurso de mapa de bits es una [rasterización](../../learning-tutorials/essentials/glossary/glossary.md#r) de la mesa de trabajo correspondiente, según la resolución de esa mesa de trabajo. Es decir, los vectores se representan en píxeles.

Al usar el recurso en un gráfico de Substance como [nodo Bitmap](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md), puede usar el parámetro **Modo de cambio de tamaño** del nodo para controlar cómo se asigna la mesa de trabajo a una textura en una resolución de potencia de dos.

El nodo Bitmap se crea automáticamente con la menor resolución de potencia de dos que cabe en la mesa de trabajo, y su parámetro **Modo de cambio de tamaño** se establece en `Stretch` de forma predeterminada.

</td>
<td width="30%" style="border: 0;" valign="top">

<img class="modal-image" src="ai-artboard-resource.resources/ai-artboard-explorer.png" alt="Extracción de mesas de trabajo en el cuadro de diálogo Seleccionar imágenes">

</td>
</tr>
</table>

>[!NOTE]
> 
> Si el archivo de Illustrator usa *fuentes* que no están instaladas en el sistema, las mesas de trabajo se rasterizarán con pictogramas que faltan.\
> En ese caso, es posible que deba instalar las fuentes o convertir el texto en contornos en Illustrator antes de importarlo.

### Indexar como identificador

El recurso de mapa de bits señala a la mesa de trabajo en el archivo `.ai` por su índice.\
Esto significa dos cosas:
* Al cambiar el nombre de la mesa de trabajo en el archivo de Illustrator no se cambia el nombre del recurso de mapa de bits en Designer.
* Si se reordenan o eliminan mesas de trabajo en el archivo `.ai`, los recursos de mapa de bits señalarán a diferentes mesas de trabajo, lo que puede hacer que las cosas resulten confusas, ya que los nombres de los recursos de mapa de bits no cambiarán.

Consulta la sección [Actualización automática](#auto-refresh) a continuación para obtener más información sobre cómo gestiona Designer los cambios en el archivo `.ai`.

## Actualización automática

Cuando el archivo de origen `.ai` se edita y se guarda en Illustrator, sus mesas de trabajo se vuelven a extraer automáticamente y los recursos de mapa de bits correspondientes se actualizan automáticamente.

Sin embargo, no se tienen en cuenta los cambios en la cantidad o los nombres de las mesas de trabajo. Más concretamente:
* Los nombres de los recursos de mapa de bits se establecen durante la importación inicial y no se actualizan cuando cambian los nombres de las mesas de trabajo.
* Las mesas de trabajo eliminadas provocan una advertencia de `Linked file not found` en los recursos de mapa de bits correspondientes. El recurso todavía se puede eliminar manualmente.
* Las mesas de trabajo añadidas no se importan automáticamente. Puede volver a importar el archivo `.ai` para extraer las nuevas mesas de trabajo en recursos de mapa de bits.

## Archivos de Illustrator en la biblioteca

Los archivos de Illustrator se pueden mostrar en la biblioteca de Designer cuando están presentes en una ubicación [agregada a la biblioteca](../../interface/preferences-window/project-settings/project-settings.md#library) y se ha [configurado un filtro de biblioteca para que sean detectables](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md).

Las mesas de trabajo del archivo de Illustrator también se muestran si la configuración **Mostrar capas en documentos de Photoshop** está encima de la lista de ubicaciones agregadas en la configuración del proyecto.
