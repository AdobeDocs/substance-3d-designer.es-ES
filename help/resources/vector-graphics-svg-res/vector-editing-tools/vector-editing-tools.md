---
helpx_url: "https://helpx.adobe.com/es/substance-3d-designer/resources/vector-graphics-svg-resource/vector-editing-tools.html"
breadcrumb-title: ""
description: Utilice las herramientas de edición vectorial para crear y modificar SVG en Substance 3D Designer para texturas procedimientas.
helpx_creative_field: ""
helpx_description: Designer > Resources > Vector graphics (SVG) resource > Vector editing tools
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Herramientas de edición de vectores
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '1866'
ht-degree: 1%
---

# Herramientas de edición de vectores

Esta página describe las herramientas de edición disponibles en el panel [vista 2D](https://docs.substance3d.com/display/SDDOC/2D+view) para los gráficos vectoriales compatibles.


## Información general

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

El panel [vista 2D](https://docs.substance3d.com/display/SDDOC/2D+view) ofrece herramientas básicas de edición de vectores que te permiten crear o editar gráficos vectoriales *manualmente* directamente en [Substance 3D Designer](https://www.adobe.com/es/products/substance3d-designer.html). Estas herramientas son especialmente útiles, por ejemplo, para crear rápidamente *máscaras* o *patrones*.

Las herramientas admiten la entrada de lápiz. Para aprovechar las pantallas de lápiz, puedes [desacoplar](https://docs.substance3d.com/display/SDDOC/Customizing+your+workspace) el panel [Vista 2D](https://docs.substance3d.com/display/SDDOC/2D+view) y, a continuación, colocarlo y redimensionarlo en cualquier configuración que te resulte más cómoda para pintar.

Las ediciones se pueden *deshacer individualmente* y todas las demás características del panel vista 2D están *disponibles* mientras editas la imagen vectorial, como el panel [Histograma](https://docs.substance3d.com/display/SDDOC/2D+view#id-2Dview-Histogram), la [visualización en mosaico](https://docs.substance3d.com/display/SDDOC/2D+view#id-2Dview-Viewport) y la [imagen de fondo](https://docs.substance3d.com/display/SDDOC/2D+view#id-2Dview-Backgroundimage).

</td>
<td style="border: 0;" valign="top">

![](vector-editing-tools.resources/2dview-vectorediting-main.png){zoomable="yes"}

</td>
</tr>
</table>

>[!IMPORTANT]
>
> Solo puede editar [recursos de gráficos vectoriales](../../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md) [nuevos o importados](https://docs.substance3d.com/display/SDDOC/Importing%2C+Linking+and+New+Resources).

>[!TIP]
>
> Los usuarios con acceso a **Adobe Illustrator** pueden crear gráficos vectoriales en Illustrator e importar los archivos de Illustrator (`.ai`) en Designer para usar las mesas de trabajo del archivo directamente en gráficos como mapas de bits rasterizados.
>
> Obtenga más información en la página dedicada: [Importando archivos de Illustrator](../../ai-artboard-resource/ai-artboard-resource.md)


## Activación de las herramientas de edición de vectores

Las herramientas de edición de vectores se habilitarán automáticamente en el panel [Vista 2D](https://docs.substance3d.com/display/SDDOC/2D+view) cuando se cumplan los siguientes criterios con respecto a una imagen de gráficos vectoriales:

* La imagen de gráficos vectoriales es un recurso [nuevo o importado](https://docs.substance3d.com/display/SDDOC/Importing%2C+Linking+and+New+Resources)
* El mapa de bits se muestra en el panel [Vista 2D](https://docs.substance3d.com/display/SDDOC/2D+view)

Las imágenes de *nuevos* gráficos vectoriales se pueden crear de las siguientes maneras:

* En el panel [Explorador](https://docs.substance3d.com/display/SDDOC/The+Explorer+Window), haz clic en RMB en un *paquete SBS* o en una *carpeta* dentro de un paquete para abrir su menú contextual, luego abre el submenú **Nuevo** y selecciona la opción **SVG**
* En un [gráfico](https://docs.substance3d.com/display/SDDOC/The+Graph+view), cree un [nodo SVG](../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/svg/svg.md) y seleccione el nuevo recurso **De...Opción** en el menú contextual

Se abrirá la ventana **Nuevos datos vectoriales**, que te permitirá establecer el *nombre* y la *resolución* del nuevo recurso gráficos vectoriales.

>[!TIP]
>
> Para obtener el mejor rendimiento con las herramientas de edición vectorial, se recomienda utilizar imágenes de gráficos vectoriales con resoluciones que sean *potencias de dos*, por ejemplo, 128, 256, 512, 1024, ...

### Exportación de gráficos vectoriales desde otro software

Designer *solo* admite gráficos vectoriales con el formato de archivo **SVG**.

Para obtener la mejor compatibilidad y confiabilidad en Designer y sus herramientas de edición, asegúrese de que todos los objetos se convierten en *contornos* y se desagrupan en *objetos independientes* mediante *colores planos*, de modo que *no quede ninguno de los siguientes*:

* **Texto**
* **Degradados**
* **Patrones** (para rellenos y contornos de trazo)
* **Estilos**

Los usuarios de **Adobe Illustrator** pueden consultar la imagen adjunta para ver la configuración de exportación del SVG *recomendada.*

+++ Opciones de exportación de Adobe Illustrator

![Opciones de exportación de Illustrator para el SVG](vector-editing-tools.resources/demo-svg.png "Opciones de exportación de Illustrator para el SVG"){width="80%" align="center" zoomable="true"}

+++

>[!NOTE]
>
> Para obtener más información sobre las limitaciones de los SVG, la exportación desde otro software y propiedades de SVG en Designer, consulta la sección [Recursos (SVG) de Gráficos vectoriales](../../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md).


## Herramientas

Las herramientas y opciones de pintura están organizadas en *barras de herramientas* dentro del panel [Vista 2D](https://docs.substance3d.com/display/SDDOC/2D+view). Estas barras de herramientas se pueden reubicar en *cualquier lado* del panel o como *barra de herramientas flotante*, haciendo clic y manteniendo presionada la tecla **LMB** en su *controlador*, que se muestra como una línea triple, y luego liberando **LMB** en la ubicación deseada.

Se muestran dos barras de herramientas cuando las herramientas de edición vectorial están activadas:

* **Selección de herramientas** **toolbar**: te permite *seleccionar una herramienta*, así como los *colores de relleno/contorno*, y se coloca en el lado *izquierdo* del panel vista 2D de forma predeterminada
* **Barra de herramientas de opciones**: permite establecer las *opciones* de la *herramienta seleccionada actualmente* y se coloca en la parte *superior* del panel vista 2D de forma predeterminada

Los métodos abreviados de teclado le permiten acceder a las herramientas rápidamente y se marcan entre paréntesis después del nombre de la herramienta o función:

+++ Selección de color

![](vector-editing-tools.resources/2dview-paintingtools-icon-colors-primary.png)![](vector-editing-tools.resources/2dview-paintingtools-icon-colors-secondary.png) La **selección de color** *miniaturas* te permite definir un color de *relleno* y *contorno* para las formas vectoriales. Puede abrir el **Editor de color** para cada uno de estos colores de las siguientes maneras:

* **Color de relleno:** Haz clic en la miniatura de color de *relleno* (superior) o haz doble clic en LMB en el lienzo

* **Color del contorno:** Haz clic en la miniatura de color del *contorno* (abajo) o *mantén pulsado Ctrl* y haz doble clic en LMB en el lienzo

Los colores establecidos se aplicarán a las *formas seleccionadas*.

Si el color actual del *contorno* es *negro*, es decir, luminancia 0 o RGB (0, 0, 0), *no* se aplicará a las formas seleccionadas hasta que *hagas clic en la miniatura del color del contorno*.

+++

+++ Transformación

![Herramienta de transformación](vector-editing-tools.resources/2dview-vectorediting-transformation.png "Herramienta de transformación"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icon-transformation.png) La herramienta **Transformación** (V) puede seleccionar formas que se incluirán en un gizmo de transformación.\
Este gizmo le permite realizar las siguientes acciones:

| Acción | Descripción |
| :-- | :-- |
| **Mover** | Mantenga pulsado LMB *dentro* del gizmo. |
| **Escala** | Mantén pulsado LMB en cualquiera de los *controles cuadrados* a lo largo del gizmo para *escalar* el objeto horizontal, verticalmente o ambos. De forma predeterminada, la escala se realiza en relación con el identificador en el lado *opuesto* del gizmo. Mantenga presionada la tecla Alt para aplicar la escala con relación al *centro* del gizmo y mantenga presionada la tecla Mayús para *bloquear* la anchura o el height del gizmo *ratio*. |
| **Rotar** | Mantenga pulsado LMB junto a cualquiera de los *controladores cuadrados* del gizmo, *fuera* del gizmo. |

+++

+++ Nodo

![Herramienta Nodo](vector-editing-tools.resources/2dview-vectorediting-node.png "Herramienta Nodo"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icon-node.png) La herramienta **Node** (A) le permite seleccionar vértices individuales (es decir, nodos) de la forma seleccionada y editar su posición y controladores, así como agregar y quitar vértices. Una vez seleccionada una forma, se pueden realizar las siguientes acciones:

| Acción | Descripción |
| :-- | :-- |
| **Agregar vértice** | Ctrl+LMB en el contorno de la forma |
| **Quitar vértice** | Ctrl+LMB en el vértice |
| **Mover vértice** | Mantener LMB en el vértice |
| **Mover controladores de vértices** | Mantener LMB en el mango |
| **Mover el identificador de vértice independientemente** | Mantenga presionado Alt+LMB en el controlador. Tenga en cuenta que los identificadores se *desvincularán* después de este punto hasta que se *restablezcan* |
| **Restablecer identificadores** | Haga clic en Alt+LMB en el vértice. Los identificadores se restablecerán a la *posición de vértice* |
| **Mover controladores de vértices restablecidos** | Mantenga presionado Alt+LMB en el vértice. Aparecerán *identificadores vinculados* |

+++

+++ Forma

![Herramienta Forma](vector-editing-tools.resources/2dview-vectorediting-main.png "Herramienta Forma"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icons-shape.png) La herramienta **Formas** (M) ofrece un conjunto de formas simples, usando el color *fill* actual, que se puede crear y editar:

* Rectángulo
* Elipse
* Rectángulo redondeado: Los ángulos redondeados tienen un radio bloqueado.
* Polígono: Crea un octogón.

Para dibujar un objeto primitivo, mantén LMB en cualquier parte del lienzo desde cualquiera de sus *esquinas*. Mantenga presionado Alt+LMB para dibujar la forma desde su *centro*.

+++

+++ Pluma

![Herramienta Pluma](vector-editing-tools.resources/2dview-vectorediting-pen.png "Herramienta Pluma"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icon-pen.png) La herramienta **Pluma** (P) te permite dibujar una nueva forma personalizada, usando el color actual de *relleno*. Hay dos modos disponibles: **Ruta** y **A mano alzada**.

**RUTA**

La forma se dibuja un vértice cada vez. Están disponibles los siguientes controles:

| Acción | Descripción |
| :-- | :-- |
| **Agregar vértice de entrada/salida recto** | Haga clic en LMB |
| **Agregar vértice de entrada/salida de curva** (tangentes alineadas) | Mantener presionado LMB y arrastrar |
| **Agregar vértice de entrada/salida de curva** (tangentes sin alinear) | Mantener presionado LMB y arrastrar, y mantener presionado Alt+LMB |
| **Agregar curva hacia dentro/hacia fuera del vértice** | Igual que el vértice de entrada/salida de curva (tangentes sin alinear), pero la línea de salida debe colocarse *encima del nuevo vértice* |
| **Agregar vértice de entrada/salida recto** | Mantener presionado Alt+LMB y arrastrar |
| **Cerrar forma en el siguiente vértice** | Mantener presionado Ctrl |
| **Cerrar forma en el vértice actual** | Presione Intro o haga clic en LMB en el *primer vértice* de la forma actual |

**A MANO ALZADA**

Permite dibujar formas directamente arrastrando el lápiz por el lienzo mientras se sujeta la LMB.

Los vértices se *colocan automáticamente* a lo largo del trazo para que la ruta resultante coincida lo más posible con el trazo. La forma se *cierra automáticamente* cuando finaliza el trazo, lo que conecta el primer vértice con el último del trazo.

+++

+++ Extrusión

![Herramienta de extrusión](vector-editing-tools.resources/2dview-vectorediting-extrude.png "Herramienta de extrusión"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude.png) La herramienta **Extruir** (E) *agrega* una forma de *diámetro de conjunto*, dibujada a lo largo de una ruta usando el *modo de dibujo* seleccionado, y aplica el resultado en el lienzo siguiendo el *modo de combinación* establecido en la barra de herramientas de opciones.

Están disponibles los siguientes modos de dibujo:

| Modo de dibujo | Descripción |
| :-- | :-- |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-freeformpng.png) **Forma libre** | Dibuja la forma *directamente arrastrando* el lápiz por el lienzo mientras se mantiene presionada la tecla LMB.<br>La forma se agrega cuando finaliza el trazo. |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-polygonal.png) **Poligonal** | Dibuja la forma *una cara cada vez* haciendo clic en LMB para agregar un ángulo.<br>La forma se agrega al presionar la tecla Intro.<br><br>La forma dibujada se puede controlar mediante estos parámetros:<ul><li><b>Tamaño</b>: Controla el diámetro de la forma radial dibujada en la ubicación del cursor.</li><li><b>Smoothness</b>: Controla la cantidad en que la forma dibujada debe *suavizarse y simplificarse* cuando se agrega al final del trazo.</li></ul> |

Una vez completado el dibujo, la forma se agrega y se combina con la forma seleccionada actualmente mediante uno de estos *modos de combinación* disponibles:

| Modo de combinación | Descripción |
| :-- | :-- |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-nomerge.png) **No se combina** | La forma se dibuja *encima* de la forma seleccionada como *objeto independiente*. |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-union.png) **Unión** | La forma se *agregó* a la forma seleccionada. |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-subtract.png) **Resta** | La forma está *recortada* de la forma seleccionada. |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-intersection.png) **Intersección** | Solo quedan las *partes superpuestas* de la forma nueva y la seleccionada. |

+++


## Operaciones de forma

![Operaciones de formas](vector-editing-tools.resources/2dview-vectorediting-shape-operations.png "Operaciones de formas"){zoomable="yes"}

Además de las herramientas enumeradas anteriormente, se pueden realizar varias operaciones en *formas seleccionadas*, utilizando el menú contextual disponible al hacer clic en RMB. Estas operaciones casi todas tienen un método abreviado de teclado (entre paréntesis a continuación) se organizan en las siguientes categorías:

+++ Adición y eliminación de formas

| Acción | Método abreviado | Descripción |
| :-- | :-- | :-- |
| **Copiar selección** | Ctrl + C | Copiar las formas seleccionadas en el portapapeles |
| **Cortar selección** | Ctrl + X | Copie las formas seleccionadas en el portapapeles y *quite* las formas |
| **Pegar** | Ctrl + V | Cree la forma copiada actualmente en el portapapeles, en la *ubicación del cursor* |
| **Pegar en contexto** | Ctrl + Mayús + V | Cree la forma copiada actualmente en el portapapeles, en la *ubicación de la forma copiada* |
| **Eliminar selección** | Eliminar | Quitar las formas seleccionadas |

+++

+++ Organización de formas

Las formas se organizan en una *pila*, que establece el *orden* de las formas en el lienzo, es decir, que está encima de ellas. De forma predeterminada, se crean nuevas formas *en la parte superior* del lienzo, y los siguientes controles le permiten cambiar esta disposición:

| Acción | Método abreviado | Descripción |
| :-- | :-- | :-- |
| **Traer al frente** | Inicio | *Eleva* las formas seleccionadas a la *parte superior* de la pila de formas |
| **Traer adelante** | Re Pág | *Eleva* las formas seleccionadas en *un nivel* en la pila de formas |
| **Enviar hacia atrás** | Av Pág | *Reduce* las formas seleccionadas en *un nivel* en la pila de formas |
| **Enviar al fondo** | Fin | *Baja* las formas seleccionadas al *fondo* de la pila de formas |

+++

+++ Enviar a nueva imagen de SVG

Puedes usar formas en la imagen actual para crear un *nuevo [recurso de SVG](../../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md)* en el [paquete](../../../before-you-start/overview/overview.md) actual. A ese respecto, se dispone de las siguientes medidas:

| Acción | Descripción |
| :-- | :-- |
| **Copiar selección en nuevo SVG** | Crea un nuevo recurso de SVG y copia las formas seleccionadas *en el lugar* de esta nueva imagen. |
| **Cortar selección a nuevo SVG** | Crea un nuevo recurso de SVG, copia las formas seleccionadas *en el lugar* de esta nueva imagen y *las quita* de la *imagen actual*. |

+++
