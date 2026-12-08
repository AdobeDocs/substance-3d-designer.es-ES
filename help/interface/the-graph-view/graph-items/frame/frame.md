---
helpx_url: "https://helpx.adobe.com/es/substance-3d-designer/interface/the-graph-view/graph-items/frame.html"
breadcrumb-title: ""
description: Utilice marcos en la vista gráfica de Substance 3D Designer para organizar y agrupar nodos para una mejor claridad visual.
helpx_creative_field: ""
helpx_description: Designer > Interface > Graph view > Graph items > Frame
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Marco
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '1717'
ht-degree: 1%
---

# Marco

<table>
<tr style="border: 0;">
<td width="25.00%" style="border: 0;" valign="top">

![Elemento de gráfico: Marco](../graph-items.resources/graphatomic_frame.png "Elemento de gráfico: Marco"){width="200px"}

</td>
<td width="75.00%" style="border: 0;" valign="top">

Un marco facilita la legibilidad y la disposición de los gráficos, ya que agrupa visualmente los objetos de ese gráfico y le permite mover fácilmente todos esos objetos juntos.

Por ejemplo, los marcos se pueden nombrar y colorear para que la estructura del gráfico se muestre claramente al realizar una descripción general, lo que resulta de gran ayuda a medida que aumenta la complejidad del gráfico.

También se pueden anotar y así funcionar como una herramienta de documentación para explicar por qué algunos nodos se configuraron de una manera específica.

</td>
</tr>
</table>

## Apariencia

Según la posición del cursor del ratón o si forma parte de una selección, un marco se presenta en diferentes estilos visuales para que sepa si puede interactuar con él y cómo.

+++ Predeterminado

De forma predeterminada, el marco es un rectángulo con esquinas redondeadas rellenas con el color seleccionado en su propiedad **Color de Marco**. En el contorno del marco se aplica un tono más oscuro de ese color.

El título establecido en la propiedad **Title** está en gris en la esquina superior izquierda del marco.

![Marco (estado predeterminado)](frame.resources/graph-frames-default.png "Marco (estado predeterminado)"){width="512px" align="center"}

+++

+++ Desplazamiento del encabezado

Al pasar el cursor por la parte superior del marco, se muestra una barra de encabezado.

El marco se puede mover arrastrando la barra de encabezado o su título.

![Marco (estado de desplazamiento)](frame.resources/graph-frames-hover.png "Marco (estado de desplazamiento)"){width="512px" align="center"}

+++

+++ Seleccionado

Cuando se selecciona, el contorno del marco se resalta en azul. El contorno se vuelve más grueso.

![Marco (estado seleccionado)](frame.resources/graph-frames-selected.png "Marco (estado seleccionado)"){width="512px" align="center"}

+++

## Creación de marcos

Los marcos se pueden añadir en cualquier tipo de gráfica, de cualquiera de las siguientes maneras:

+++ Menú Nodo

Presione **Barra espaciadora** en la vista Gráfica para abrir el **menú Nodo** y seleccione el elemento &quot;Marco&quot; en la lista.

Escriba `frame` en el campo de búsqueda para mostrar el elemento y encontrarlo más rápidamente.

+++

+++ Método abreviado

Si un método abreviado de teclado está asignado al elemento &quot;Marco&quot; en [Preferencias](../../../../interface/preferences-window/preferences-window.md), presione ese método abreviado cuando la vista de gráficos esté seleccionada.

+++

+++ Menú contextual

En la vista de gráficos, presione <b>RMB</b> en cualquier objeto o en espacio vacío y seleccione la opción <b>Agregar Marco</b>.

+++

+++ Barra de herramientas de gráficos

En la barra de herramientas Vista de gráficos, haga clic en el botón &quot;Marco&quot; en la <b>Paleta de nodos</b>.

+++

+++ Biblioteca

En la biblioteca, seleccione la categoría **Elementos de gráfico** y, a continuación, arrastre y suelte el elemento &quot;Marco&quot; en la vista de gráfico.

+++

### Selecciones de encuadre

Si una selección está activa en un gráfico cuando se crea un marco, ese marco se ajustará automáticamente para incluir completamente los objetos seleccionados.

Teniendo esto en cuenta, la creación de marcos mediante un método abreviado de teclado agiliza aún más el marco de contenido en un gráfico.

![Marcos: Selecciones de encuadres](frame.resources/graph-frames_creation.gif "Marcos: Selecciones de marcos"){zoomable="yes" align="center"}

>[!TIP]
>
> Cuando se crea un marco, su propiedad &quot;Title&quot; (Título) gana enfoque automáticamente para que pueda editar inmediatamente el título del marco.

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

### Coloración aleatoria

Cuando se crea un marco, su color se establece en un tono aleatorio de forma predeterminada.

Este comportamiento se puede alternar mediante una opción dedicada en la sección **Graph** de [Preferences](../../../../interface/preferences-window/preferences-window.md#graph): &#39;Usar colores aleatorios al crear nuevos marcos&#39;.

</td>
<td width="40%" style="border: 0;" valign="top">

![graph-marcos-random-colors.gif](frame.resources/graph-frames-random-colors.gif){zoomable="yes"}

</td>
</tr>
</table>


## Manipulación de marcos

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

Los marcos se pueden <b>desplazar</b> arrastrando su título o barra de encabezado, y <b>cambiar de tamaño</b> arrastrando cualquiera de sus bordes o esquinas.

La ilustración resalta las zonas de interacción para la panorámica (azul) y el cambio de tamaño (amarillo).

</td>
<td width="40%" style="border: 0;" valign="top">

![Marcos: Zonas de interacción](frame.resources/graph-frames_interaction-zones.png "Marcos: Zonas de interacción")

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

### Ajuste de cuadrícula

De forma predeterminada, un marco se ajusta a la cuadrícula media cuando se mueve o se cambia de tamaño.

Mantenga presionada la tecla <b>Ctrl</b> (Windows) / <b>Cmd</b> (macOS) para cambiar este ajuste a la cuadrícula pequeña y realizar ajustes más precisos.

</td>
<td width="40%" style="border: 0;" valign="top">

![Marcos: Ajuste de cuadrícula](frame.resources/graph-frames_grid-snapping.gif "Marcos: Ajuste de cuadrícula"){zoomable="yes"}

</td>
</tr>
</table>

## Propiedades

Cuando se selecciona un marco, las siguientes propiedades están disponibles en el conjunto acoplado [Properties](../../../../interface/properties/properties.md):

+++ Título

El **Título** se encuentra en la parte superior izquierda del marco. Su visibilidad del título se puede activar o desactivar mediante la propiedad **Title Visible**.

El tamaño del título se puede bloquear con un tamaño de pantalla mínimo para que sea legible al alejarse del gráfico. Para ello, marca la opción &quot;Títulos de Marco&quot; en el menú desplegable **Información** de la barra de herramientas [Vista de gráfico](../../../../interface/the-graph-view/the-graph-view.md).

![Marcos: Título](frame.resources/graph_frames_title.gif "Marcos: Título"){zoomable="yes"}

+++

+++ Descripción

**Descripción** es un fragmento de texto adicional opcional que se puede usar para anotar el contenido del marco.

Se puede dar formato al texto mediante etiquetas de HTML. Para alternar este formato, haz clic en el botón ![](frame.resources/graph-frames_html-markup-button.png) **marcado de HTML**.

Obtenga más información en la sección Descripción que aparece a continuación.

![Marcos: Descripción](frame.resources/graph-frames_description.gif "Marcos: Descripción"){zoomable="yes"}

+++

+++ Color

El **color de Marco** se usa para rellenar el marco en la vista de gráfico. Cuando se crea el marco, el color se [establece aleatoriamente](#random-coloring) de forma predeterminada.

Utilice el selector de color para editar el color. El canal alfa del color controla la *opacidad* del marco, donde un valor de 0 significa que el marco es totalmente transparente.

![Marcos: Marcos de color](frame.resources/graph-frames_colour.gif ": Color"){zoomable="yes"}

+++

## Descripción

Un marco se puede anotar con un texto que se colocará dentro del marco. El texto se alinea a la izquierda y comienza en la esquina superior izquierda del marco. Utilice la propiedad [Description](#properties) del marco para editar ese texto.

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

### Estándar

<b>Title</b> se muestra en negrita en la parte superior izquierda del marco. La visibilidad del título se puede activar o desactivar.

Su tamaño se puede bloquear con un tamaño de pantalla mínimo para que sea legible al alejar el zoom del gráfico. Para ello, marca la opción &quot;Títulos de Marco&quot; en el menú desplegable <b>Información</b> de la barra de herramientas [Vista de gráfico](../../../../interface/the-graph-view/the-graph-view.md).

</td>
<td width="40%" style="border: 0;" valign="top">

![Marco (descripción predeterminada)](frame.resources/graph-frames-descr.png "Marco (descripción predeterminada)"){zoomable="yes"}

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

### formato de HTML

Se puede dar formato al texto mediante etiquetas de HTML en la propiedad **Description** del marco. El formato debe habilitarse mediante el botón ![](frame.resources/graph-frames_html-markup-button.png) **marcado de HTML** en esa misma propiedad.

</td>
<td width="40%" style="border: 0;" valign="top">

![Marco (descripción con formato de HTML)](frame.resources/graph-frames-descr-html.png "Marco (descripción con formato de HTML)"){zoomable="yes"}

</td>
</tr>
</table>

Puede copiar y pegar esta muestra en la propiedad Descripción del marco para probar esta función por sí mismo:

```
<h2>HTML formatting</h2>

<p>This is a description formatted using <b>HTML markup</b>.</p>

<p>Formattig text makes it more <i>pleasant</i>, <font color="#CC8822">impactful</font> and <code>clearly structured</code> for users.</p>

<p><img src="image_filepath">  Images are also supported! <sup>How nice!</sup></p>
```

A continuación se muestra una lista de etiquetas útiles para dar formato al texto:

+++ Etiquetas de formato de HTML

|                          |                                             |
|--------------------------|---------------------------------------------|
| Negrita | `<b>...</b>` |
| Cursiva | `<i>...</i>` |
| Color | `<font color="#4A567C">...</font>` |
| Párrafo | `<p>...</p>` |
| Salto de línea | `<br>` |
| Títulos | `<h1>...</h1>`, `<h2>...</h2>`, etc. |
| Imagen | `<img src="{path_to_image}">` |
| Superíndice | `<sub>...</sub>` |
| Lista sin ordenar (viñetas) | `<ul>   <li>...</li>   <li>...</li>  </ul>` |
| Lista ordenada (números) | `<ol>   <li>...</li>   <li>...</li>  </ol>` |
| Código | `<code>...</code>` |


+++

## Reglas de inclusión

Un objeto se considera incluido en un marco si cumple su regla de inclusión. Estas reglas varían según el objeto y el caso especial. Se enumeran a continuación.

El símbolo amarillo de cada ilustración representa el punto o área que debe estar completamente dentro de los límites de un marco para que un objeto se incluya en ese marco.

+++ Nodos

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

Se usa el **punto central**.

Las insignias, los conectores y la información que se muestra debajo del nodo se omiten.

</td>
<td width="25%" style="border: 0;" valign="top">

![Inclusión de Marco: nodos](frame.resources/frame_inclusion_node.png "inclusión de Marco: nodos")

</td>
</tr>
</table>

+++

+++ Nodos acoplados

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

Se usa el **punto central** del nodo *host*.

El nodo host es el nodo en el que está acoplado un nodo.

Si hay varios nodos acoplados en una cadena, el nodo host del último nodo acoplado se utiliza para toda la cadena.

</td>
<td width="40%" style="border: 0;" valign="top">

![Inclusión de Marco: nodos acoplados](frame.resources/frame_inclusion_node_docked.png "inclusión de Marco: nodos acoplados")

</td>
</tr>
</table>

+++

+++ Nodos altos

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

Los nodos pueden tener diferentes heightes, dependiendo de su número de conectores de entrada o salida.

A medida que los conectores se muestran, se ocultan, se agregan o se quitan, el height del nodo se ajusta desde su *centro*.

</td>
<td width="25%" style="border: 0;" valign="top">

![Inclusión de Marco: nodos altos](frame.resources/frame_inclusion_node_tall.png "inclusión de Marco: nodos altos")

</td>
</tr>
</table>

+++

+++ Nodos de puntos

Se usa el **punto central** del punto.\
Se omiten los conectores, los iconos del portal y los nombres.

![Inclusión de Marco: Inclusión de nodos de puntos](frame.resources/frame_inclusion_dot.png "Marco: Nodos de puntos")

+++

+++ Comentarios


<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

Se usa el **punto central** del *cuadro delimitador* (contorno amarillo) del comentario.

Los comentarios de los padres no siguen las reglas de inclusión de los comentarios.\
En su lugar, se usa el <b>punto central</b> del nodo *parent*.

Las insignias, los conectores y la información que se muestra debajo del nodo se omiten.

</td>
<td width="50%" style="border: 0;" valign="top">

![Inclusión de Marco: comentarios](frame.resources/frame_inclusion_comment.png "inclusión de Marco: comentarios")

</td>
</tr>
</table>

![Inclusión de Marco: comentarios de los padres](frame.resources/frame_inclusion_comment_parented.png "inclusión de Marco: comentarios patentados"){width="256px"}

+++

+++ Pins

Se usa la **sugerencia** del icono del pin.

![Inclusión de Marco: pin de navegación](frame.resources/frame_inclusion_pin.png "inclusión de Marcos: pin de navegación")

+++

+++ Marcos

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

Se usa el **cuadro delimitador** del marco anidado.

Esto significa que un marco anidado debe estar completamente dentro de los límites de otro marco para que se incluya en este último.

Se omite el título.

</td>
<td width="40%" style="border: 0;" valign="top">

![Inclusión de Marco: marcos anidados](frame.resources/frame_inclusion_frame.png "inclusión de Marco: marcos anidados")

</td>
</tr>
</table>

+++

## Ajustar tamaño al contenido

![Marcos: Ajustar tamaño al contenido](frame.resources/graph-frames_fit-size-to-content.png "Marcos: Ajustar tamaño al contenido")

Al realizar ajustes en el gráfico, es posible que un marco ya no se ajuste correctamente a su contenido. En este caso, es posible ajustar automáticamente la posición y el tamaño del marco para que se ajuste a la extensión de su contenido, con un relleno de una celda de cuadrícula media.

Para ello, haz clic en **RMB** en el título o en la barra de encabezado del marco (consulta [Aspecto](#appearance)) y selecciona la opción <b>Ajustar tamaño al contenido</b> en el menú contextual.

>[!NOTE]
>
> La opción está disponible si al menos *un objeto de gráfico* cumple las [reglas de inclusión](../../../../interface/the-graph-view/graph-items/frame/frame.md) del marco.

<table style="border: 0">
<tr style="border: 0;">
<td style="border: 0;" valign="top">

### Ajuste del texto de descripción

Si el marco tiene una descripción, se ajusta para utilizar cualquier espacio vacío junto a la descripción, si es posible.

Si ningún objeto incluido puede caber en ese espacio, el height del marco se ajusta aún más para acomodar la descripción.

</td>
<td style="border: 0;" valign="top">

![Marcos: Ajustar tamaño al contenido (con descripción)](frame.resources/graph-frames_fit-description.png "Marcos: Ajustar tamaño al contenido (con descripción)")

</td>
</tr>
</table>

+++ Ejemplo

![Marcos: Ajustar tamaño al contenido (GIF)](frame.resources/graph-frames_fit-size-to-content.gif "Marcos: Ajustar tamaño al contenido (GIF)"){width="80%" align="left" zoomable="yes"}

+++

## Expandir automáticamente

![Marcos: Expandir automáticamente](frame.resources/graph-frames_auto-expand.png "Marcos: Expandir automáticamente")

A medida que crece el gráfico, puede ser necesario reorganizar el contenido de los marcos. Es posible que los nodos cambien para dejar espacio para las adiciones o que el contenido deba espaciarse más para facilitar la lectura.

Para facilitar estos ajustes, es posible expandir automáticamente un marco al mover [objetos incluidos](#inclusion-rules): mantén <b>Shift</b> pulsado en cualquier momento mientras mueves un objeto para que los bordes del marco se ajusten automáticamente y mantener ese objeto dentro de sus límites.

Esto también se aplica a las selecciones que pueden incluir varios objetos. En ese caso, el marco de host de cada objeto se ajustará simultáneamente.

Si un objeto no está completamente delimitado por los límites del marco pero sigue cumpliendo su [regla de inclusión](#inclusion-rules), el marco se ajusta para incluirlo completamente con un relleno adicional de una celda de cuadrícula media tan pronto como se presione la tecla <b>Mayús</b>.

>[!NOTE]
>
> Si bien la tecla <b>Mayús</b> se puede presionar o soltar en cualquier momento durante el movimiento para activar o cancelar el ajuste automático del marco, *debe* mantenerse presionada al completar el movimiento para aplicar el ajuste de manera efectiva.

+++ Ejemplo

![Marcos: Expandir automáticamente (GIF)](frame.resources/graph-frames_auto-expand.gif "Marcos: Expandir automáticamente (GIF)"){width="80%" align="left" zoomable="yes"}

+++

## Interacción con marcos y contenido de forma independiente

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

Mantenga presionado `Alt` (Windows, Linux) / `⌥` (macOS) antes de mover un marco para moverlo independientemente de su contenido.
El contenido del marco permanecerá en su lugar mientras se mueva el marco.

</td>
<td width="40%" style="border: 0;" valign="top">

![Marcos: Mover solo marco](frame.resources/graph-frames-move-frame-only.gif "Marcos: Mover solo el marco"){zoomable="yes"}

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

Mantenga presionado `Alt` (Windows, Linux) / `⌥` (macOS) antes de dibujar una selección de recuadro para ignorar el marco de la selección.\
Solo se agregará a la selección el contenido del marco.

</td>
<td width="40%" style="border: 0;" valign="top">

![Marcos: Marquesina selecciona solo contenido](frame.resources/graph-frames-marquee-select-content-only.gif "Marcos: Marcar solo contenido de selección"){zoomable="yes"}

</td>
</tr>
</table>
