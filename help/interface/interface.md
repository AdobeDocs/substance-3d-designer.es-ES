---
helpx_url: "https://helpx.adobe.com/es/substance-3d-designer/interface.html"
breadcrumb-title: ""
description: Obtenga más información sobre la interfaz del espacio de trabajo de Substance 3D Designer, incluidas las vistas, los paneles y las opciones de personalización.
helpx_creative_field: ""
helpx_description: Designer > Workspace
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Workspace
user-guide-description: ""
user-guide-title: ""
source-git-commit: 68f4e265ed6bfff47965698b9cee1dfe444bc5b6
workflow-type: tm+mt
source-wordcount: '528'
ht-degree: 1%
---

# Workspace

El área de trabajo se divide en áreas separadas llamadas <b>muelles</b>, que se pueden [redimensionar, mover y desacoplar](../interface/customizing-your-wor/customizing-your-workspace.md) de la ventana principal de Designer en un muelle flotante.

El diseño de conexión predeterminado de Designer es el siguiente:

![Ventana principal de Substance 3D Designer](interface.resources/interface-main-window.jpg "Ventana principal de Substance 3D Designer")

>[!NOTE]
>
> Escala de interfaz
> 
> Designer adquiere la escala específica de los elementos de la interfaz de usuario *del sistema operativo*. Por lo tanto, cualquier ajuste en la escala de la interfaz de usuario debe realizarse en la configuración de visualización del sistema operativo.
> 
> Para sistemas Windows: Para garantizar que la configuración de visualización se aplique correctamente en Designer, *cierre sesión* de la sesión de usuario del sistema operativo y vuelva a iniciar sesión después de cambiar esta configuración.

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

## Menú principal y barra de herramientas

La barra de herramientas principal te permite acceder a menús adicionales, como la [ventana de preferencias](../interface/preferences-window/preferences-window.md) y tiene algunos botones para crear rápidamente un nuevo gráfico y paquete de Substance.

</td>
<td style="border: 0;" valign="top">

![Menú principal y barra de herramientas](interface.resources/interface-main-toolbar.png "Menú principal y barra de herramientas")

</td>
</tr>
</table>

* <b>Archivo: </b>Le permite crear nuevos paquetes y recursos, así como guardar y cerrar los paquetes en los que esté trabajando actualmente. Las funciones de este menú también están disponibles como botones rápidos en esta barra de herramientas.
* <b>Editar: </b>Proporciona funciones para deshacer y rehacer (disponibles como botones rápidos a continuación), así como acceso a [Preferencias](../interface/preferences-window/preferences-window.md), para la personalización en profundidad.
* <b>Herramientas:</b> controla el Substance Engine y te permite acceder al Administrador de complementos.
* <b>Windows:</b> Permite ocultar o mostrar cualquiera de las ventanas (algunas están ocultas de forma predeterminada) y permite restablecer el diseño de la ventana a los valores predeterminados.
* <b>Ayuda: </b>Proporciona acceso a información adicional y recursos en línea, como la Academia Substance o este sitio web de documentación.

## Menú principal y barra de herramientas

![Menú principal y barra de herramientas](interface.resources/interface-main-toolbar.png "Menú principal y barra de herramientas")

La barra de herramientas principal es el punto de acceso para varias características, configuraciones e información como [Preferencias](../interface/preferences-window/preferences-window.md).

También ofrece algunos botones para funciones básicas:
* Creación de un nuevo gráfico de Substance
* Cargar un paquete
* Guardar todos los paquetes
* Deshacer y rehacer acciones con pilas de historial desplegables

>[!NOTE]
>
>En **macOS**, el menú principal se mueve a la barra de menús de macOS.

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

## Explorer

![Explorador](interface.resources/interface-explorer.png "Explorador"){zoomable="yes"}

La ventana del Explorador es la forma principal de administrar [paquetes](../before-you-start/overview/what-is-a-3d-file/what-is-a-substance-3d-file.md) y sus [recursos](../resources/resources.md). Aquí es donde comienza y termina cada sesión de trabajo.

[Más información →](the-explorer-window/the-explorer-window.md)

</td>
<td width="50%" style="border: 0;" valign="top">

## Biblioteca

![Biblioteca](interface.resources/interface-library.png "Biblioteca"){zoomable="yes"}

El conjunto acoplado de la biblioteca proporciona acceso a todo el contenido incluido en la biblioteca de Designer de forma predeterminada, así como a tu [contenido personalizado](../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md).

[Más información →](the-library/the-library.md)

</td>
</tr>
</table>


## Vista de gráfico

El conjunto acoplado de la vista de gráfico es la ventana más importante de Substance 3D Designer. Muestra las redes nodales de cualquier tipo de gráfica disponible en Designer ([gráficas de Substance](../compositing-graphs/substance-compositing-graphs.md), [gráficas de funciones de Substance](../function-graphs/function-graphs.md), [gráficas FX-Map](../function-graphs/fxmaps/fxmaps.md)) y le permite crearlas y editarlas.

[Más información →](the-graph-view/the-graph-view.md)

![Vista de gráfico](interface.resources/interface-graph-view.png "Vista de gráfico")

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

## Vista 2D

La vista 2D es una ventana gráfica para ver el resultado de nodos y recursos de mapa de bits. Ofrece varios modos de visualización y herramientas de inspección.

[Más información →](2d-view/2d-view.md)

![vista 2D](interface.resources/interface-2d-view.png "vista 2D"){zoomable="yes"}

</td>
<td width="50%" style="border: 0;" valign="top">

## Vista 3D

La vista 3D aloja una visualización de una escena 3D para previsualizar materiales, con entornos intercambiables para diferentes condiciones de iluminación. Incluye nuestros renderizadores 3D internos.

[Más información →](3d-view/3d-view.md)

![Vista 3D](interface.resources/interface-3d-view.png "Vista 3D"){zoomable="yes"}

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

## Propiedades

El conjunto acoplado Propiedades es una lista sensible al contexto de atributos, parámetros ajustables y datos sin procesar para inspeccionar y editar las propiedades del contenido en el Explorador, la vista Gráfica y la vista 3D.

[Más información →](properties/properties.md)

</td>
<td width="30%" style="border: 0;" valign="top">

![Propiedades](interface.resources/interface-properties.png "Propiedades"){zoomable="yes"}

</td>
</tr>
</table>
