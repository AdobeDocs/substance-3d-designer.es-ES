---
title: Versión 16.1
description: Consulte las notas de la versión 16.1 de Substance 3D Designer para obtener más información sobre las nuevas funciones, mejoras y correcciones de errores.
source-git-commit: c388146ea8751b2e33126d66a0a7c9543103de0b
workflow-type: tm+mt
source-wordcount: '1737'
ht-degree: 0%
---

# Versión 16.1

Esta versión 16.1 incluye un nuevo diseño de gráfico para facilitar la lectura, una exportación nativa de MaterialX para utilizar los materiales en cualquier tubería compatible y la importación de archivos de Illustrator para reutilizar las ilustraciones vectoriales directamente en los gráficos. También presenta nuevas opciones de cambio de tamaño para mapas de bits.

*Fecha de publicación: 8 de diciembre de 2026*

<img src="./version-16-1.resources/version-16-1-banner.png" alt="Banner de la versión 16.1 de Substance 3D Designer" style="margin-top: 32px; margin-bottom: 32px">


## Nuevo diseño de gráfica

El gráfico se encuentra en el centro de todos los flujos de trabajo de Designer y acaba de obtener un nuevo aspecto.

Los nodos, conectores y colores se han rediseñado para que los gráficos sean **más fáciles de leer**, tanto si eres un usuario experimentado que navega por gráficos grandes como si acabas de empezar a usar Designer. Los materiales de construcción nunca se han sentido tan bien.

<img class="modal-image" style="display: block; margin: auto; margin-top: 32px; margin-bottom: 32px" src="./version-16-1.resources/version-16-1-graph-before-after.png" alt="Diseño de gráficos en Designer 16.0 y 16.1" />

### Un aspecto modernizado

* **Los nodos** ahora tienen esquinas redondeadas, bordes más finos y títulos más claros.
* Se han rediseñado **conectores**, incluidos los conectores contraídos, agrupados y &quot;agregar entrada&quot;.
* Se han rediseñado **los estados de selección y desplazamiento** para que siempre sepas con qué estás interactuando.
* **Los nodos deshabilitados, acoplados y vacíos** tienen un aspecto específico que se debe identificar de un vistazo.
* Una **paleta de colores actualizada** te ayuda a diferenciar rápidamente los tipos de nodos y los colores del estado del elemento permanecen totalmente visibles cuando se aleja el zoom.

El nuevo diseño se aplica a todos los tipos de gráficos: Gráficos de Substance, de funciones y de FX-Map.

<table style="margin-top: 32px; margin-bottom: 32px; table-layout: fixed">
    <tr style="border: 0">
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-graph-substance.png" alt="Nuevo diseño de gráficos de Substance" /><br><i>Gráfico del Substance</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-graph-function.png" alt="Nuevo diseño para gráficos de funciones" /><br><i>Gráfico de funciones</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-graph-fxmap.png" alt="Nuevo diseño para gráficos FX-Map" /><br><i>Gráfico FX-Map</i>
        </td>
    </tr>
</table>

### Interacciones más suaves

La búsqueda también se ha modificado: la [barra de búsqueda](../../interface/the-graph-view/node-finder/node-finder.md) ahora está **siempre a mano** en la esquina superior derecha del gráfico, y la búsqueda difusa devuelve resultados más relevantes.
Algunas mejoras en la calidad de vida también agilizan la edición de gráficos diaria:

* Los nodos agregados con métodos abreviados ahora se crean **en la ubicación del cursor**.
* Los elementos se resaltan al pasar el cursor por encima y los nodos con cursor encima se muestran encima de los nodos superpuestos.
* El marco con la clave `F` ignora las conexiones seleccionadas y se centra en los nodos seleccionados.
* Se pueden crear nuevos marcos con **color aleatorio**.
* Mantener presionado `Alt` al dibujar un cuadro de selección para dejar marcos fuera de la selección.
* La opción **Mostrar nombres de conector** ahora está disponible en gráficos FX-Map.


## Exportación de MaterialX

[MaterialX](https://materialx.org/) es un estándar abierto para representar material enriquecido y contenido de desarrollo de aspectos, ampliamente admitido en DCC, motores de juegos y procesadores, y portátil a través de USD.

Tras la [compatibilidad con el OpenPBR introducida en Designer 16.0](../version-16-0/version-16-0.md#openpbr-support), ahora puedes **exportar los Substance como materiales de MaterialX**. Crea tu material una vez en Designer y, después, llévalo a cualquier tubería de MaterialX con solo unos clics.

<img style="display: block; margin: auto; margin-top: 32px; margin-bottom: 32px" src="./version-16-1.resources/version-16-1-materialx-render.png" alt="Materiales exportados de Designer como MaterialX y procesados en otras aplicaciones" />

### Exportación de un gráfico como MaterialX

<table style="border: 0">
    <tr style="vertical-align: top; border: 0">
        <td width="50%" style="border: 0">
            <p>Haga clic con el botón derecho en un gráfico del Substance en el Explorador y seleccione <b>Exportar como materialX</b>, o abra la nueva pestaña <a href="../../compositing-graphs/export-materialx/export-materialx.md">MaterialX</a> en la ventana 'Exportar resultados'.</p>
            <p>Designer genera un archivo <code>.mtlx</code> junto con todas las texturas del gráfico:</p>
            <ul>
                <li>Elija una <b>carpeta dedicada</b> para los mapas de textura.</li>
                <li>Las salidas se <b> comprueban en relación con el modelo de material </b> del gráfico, por lo que el material exportado es válido.</li>
                <li><b>Se admite el Desplazamiento</b>.</li>
            </ul>
        </td>
        <td width="50%" style="text-align: right; margin-left: 32px; border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-materialx-export-tab.png" alt="Exportar como material X en el menú contextual del Explorador" />
        </td>
    </tr>
</table>

>[!NOTE]
>
>Para dejar espacio a la nueva pestaña, se ha cambiado el nombre de las pestañas existentes de la ventana Exportar salidas: **El gráfico de origen** ahora tiene **Texturas**, y **Lote** tiene **texturas por lotes**.

<img class="modal-image" src="./version-16-1.resources/version-16-1-materialx-comp.png" alt="Materiales exportados de Designer como MaterialX y procesados en otras aplicaciones" />
<i>El material de OpenPBR se procesó en Designer, se exportó como un archivo .matx y luego se procesó en Autodesk Maya con Arnold.</i>


## Importación de archivos de Illustrator

Inserte su ilustración vectorial directamente en Designer. Los archivos de Adobe Illustrator (`.ai`) ahora se pueden [usar como recursos de mapa de bits](../../resources/ai-artboard-resource/ai-artboard-resource.md), al igual que los [documentos de Photoshop](../../resources/psd-resource/psd-resource.md).

Logotipos, pegatinas, etiquetas, motivos... Sigue diseñando en Illustrator y reutiliza tus ilustraciones como punto de partida para un sinfín de variaciones de material.

### Vinculación de archivos de Illustrator

<table style="border: 0">
    <tr style="vertical-align: top; border: 0">
        <td width="60%" style="border: 0">
            <p><a href="../../resources/importing-linking-and-new/importing-linking-and-new-resources.md#linked-resources">Vincular</a> un archivo <code>.ai</code> a través de <b>Vínculo &gt; Archivo de Illustrator</b> en el Explorador, o simplemente arrastrarlo y soltarlo en el Explorador o en el gráfico.</p>
            <p>Si el archivo contiene varias mesas de trabajo, el cuadro de diálogo <b>Seleccionar imágenes</b> te permite elegir las que necesitas. Cada mesa de trabajo se convierte en un recurso propio, anidado bajo su archivo <code>.ai</code> en el Explorador, de la misma manera que ahora lo son las capas de documentos de Photoshop.</p>
            <p>La opción <b>Mostrar capas en documentos de Photoshop</b> de la sección 'Biblioteca' de la configuración del proyecto <a href="../../interface/preferences-window/project-settings/project-settings.md"></a> ahora también se aplica a las mesas de trabajo de Illustrator.</p>
        </td>
        <td width="40%" style="text-align: right; margin-left: 32px; border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-illustrator-explorer.png" alt="Mesas de trabajo de Illustrator en el Explorador" />
        </td>
    </tr>
</table>

<img class="modal-image" style="display: block; margin: auto; margin-top: 32px; margin-bottom: 32px" src="./version-16-1.resources/version-16-1-illustrator-select-artboards.png" alt="Cuadro de diálogo Seleccionar imágenes que muestra las mesas de trabajo de un archivo de Illustrator" />

### Uso de mesas de trabajo en gráficos

Las mesas de trabajo se rasterizan en nodos Bitmap, que se crean con la **resolución nativa** de la mesa de trabajo y se renderizan usando el **formato del nodo**. Combinada con las nuevas [opciones de cambio de tamaño de mapa de bits](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md#parameters), tu ilustración se coloca exactamente como quieras.

A medida que se vincula el archivo `.ai`, los cambios guardados en Illustrator se **vuelven a cargar automáticamente** en Designer, por lo que puedes seguir iterando en tu ilustración sin volver a importarla. Lo mismo ocurre con las capas de documentos de Photoshop.

>[!NOTE]
>
>La importación de archivos de Illustrator solo está disponible en Windows y macOS.


## Opciones de cambio de tamaño de mapa de bits

Los mapas de bits rara vez coinciden con el tamaño del gráfico. El nodo [Bitmap](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md) ahora te da un control total sobre cómo se ajusta un mapa de bits en su salida, por lo que los logotipos, pegatinas y otras imágenes no cuadradas mantienen sus proporciones.

<table style="margin-top: 32px; margin-bottom: 32px; table-layout: fixed">
    <tr style="border: 0">
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-bitmap-stretch.png" alt="Nodo Bitmap: Estirar modo de cambio de tamaño" /><br><i>Estirar</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-bitmap-keep-aspect-ratio.png" alt="Nodo Bitmap: Mantener modo de cambio de tamaño de relación de aspecto" /><br><i>Mantener relación de aspecto</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-bitmap-no-resize.png" alt="Nodo Bitmap: Sin modo de cambio de tamaño" /><br><i>Sin cambio de tamaño</i>
        </td>
    </tr>
</table>
<table style="border: 0">
    <tr style="vertical-align: top; border: 0">
        <td width="60%" style="border: 0">
            <p>Hay nuevos parámetros disponibles en el nodo Mapa de bits:</p>
            <ul>
                <li><b>Modo de cambio de tamaño</b> controla el tamaño del mapa de bits dentro de la salida: <i>Estirar</i> rellena por completo la salida (comportamiento anterior y predeterminado), <i>Mantener la proporción</i> escala el mapa de bits para que se ajuste conservando sus proporciones, y <i>Sin cambio de tamaño</i> mantiene el mapa de bits en su tamaño original.</li>
                <li><b>Alignment</b> coloca el mapa de bits en el <i>centro</i> o en la esquina <i>superior izquierda</i> de la salida cuando no la rellena.</li>
                <li><b>Color de relleno</b> llena el espacio vacío alrededor del mapa de bits.</li>
            </ul>
            <p>El parámetro <b>Resize method</b> todavía te permite elegir entre el filtrado <i>Smooth</i> y <i>Nearest</i>, y se deshabilita cuando no se cambia el tamaño.</p>
        </td>
        <td width="40%" style="text-align: right; margin-left: 32px; border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-fabric.png" alt="Tejidos" />
        </td>
    </tr>
</table>

>[!NOTE]
>
>Los nodos de mapa de bits creados a partir de capas de Photoshop y mesas de trabajo de Illustrator ahora utilizan la potencia de dos resoluciones que coinciden con la resolución nativa de la capa o mesa de trabajo, como ya ocurre con otros mapas de bits.


## Otros cambios

### Edición de gráficos vectoriales

Las [herramientas de edición vectorial](../../resources/vector-graphics-svg-res/vector-editing-tools/vector-editing-tools.md) de los recursos de SVG se han mejorado con generadores de formas y trazados mejorados, nuevos comportamientos de plumilla de construcción, modificadores de formas y trazados perfeccionados, y compatibilidad total para bloquear la proporción de las formas.

### Iconos de gráficos

Ahora se generan iconos de gráficos con nuestros nuevos [procesadores 3D](../../interface/3d-view/3d-renderers/3d-renderers.md) internos para obtener vistas previas más precisas, y al pasar el cursor sobre el icono en Propiedades, se muestra una vista previa más grande.


## Notas de la versión

### 16.1.0

*(Lanzado el 8 de diciembre de 2026)*

### Añadido

* [Vista 3D] Mantenga la escena bajo el cursor del ratón al desplazar la cámara
* [Vista 3D] Cargar archivos de escena con materiales de OpenPBR en lugar de ASM
* [Vista 3D] Cambie el nombre &quot;Trazador de ruta de GPU&quot; por &quot;rastreador de rutas de GPU&quot;
* [Bitmap] Añadir opciones de cambio de tamaño al nodo Bitmap (modo de cambio de tamaño, alineación, color de relleno)
* [Bitmap] Actualizar descripciones de parámetros de nodo de mapa de bits
* [Motor] Actualizar a la versión 9.7.0
* [Exportar] Exportar gráficos de Substance como MaterialX
* [Exportar] Ocultar el cuadro combinado de espacio de color
* [Exportar] Cambie el nombre de la pestaña &quot;Lote&quot; a &quot;texturas por lotes&quot;
* [Exportar] Cambie el nombre de la pestaña &quot;Desde gráfico&quot; a &quot;Texturas&quot;
* [Graph] Modernizar el aspecto y las interacciones de los gráficos
* [Graph] Actualizar aspecto de gráfico del Substance
* [Graph] Actualizar aspecto de gráfico de funciones
* [Graph] Actualizar aspecto de gráfico FX-Map
* [Graph] Añadir nodos en la ubicación del cursor al utilizar métodos abreviados
* [Graph] Permite utilizar un color aleatorio (tono) al crear marcos
* [Gráfico] Visualización del color completo del estado del elemento cuando se aleja el zoom
* [Graph] Mostrar nodos con cursor encima de otros
* [Graph] No incluya marcos en los cuadros de selección al mantener presionada la tecla Alt
* [Graph] Resaltar elementos al pasar el cursor
* [Graph] Omitir las conexiones seleccionadas al encuadrar objetos con la tecla &#39;F&#39;
* [Graph] Barra de búsqueda siempre visible en la parte superior derecha
* [Graph] Active la opción de información de gráfica &#39;Mostrar nombres de conector&#39; para gráficos FX-Map
* [Importar] Importe archivos .ai de Illustrator y rasterice mesas de trabajo en nodos de mapa de bits
* [Import] Usar el formato de nodo al procesar una mesa de trabajo de Illustrator
* [Importar] Hacer coherentes los recursos de mapa de bits de vinculación en la interfaz de usuario
* [Importar] Amplíe el ajuste &quot;Mostrar capas en documentos de Photoshop&quot; a las mesas de trabajo de Illustrator
* [Importar] Mejorar el diseño del Explorador para recursos principales y secundarios (capas de Photoshop, mesas de trabajo de Illustrator)
* [Import] Recarga automática de recursos de la mesa de trabajo de Illustrator y de la capa de Photoshop cuando cambia el archivo de origen
* [Parámetros] Permitir botones en paralelo para parámetros enum
* [Player] Compatibilidad con recursos de Illustrator
* [Propiedades] Añadir información sobre herramientas al icono de gráfico para una previsualización más grande
* [Propiedades] Generar iconos de gráficos con el nuevo procesador de Vista 3D
* [Propiedades] Cambie el nombre del atributo de espacio de color &#39;NormalXYZ&#39; a &#39;DirectX/OpenGL&#39;
* [Buscar] Hacer que las herramientas de búsqueda estén siempre visibles en el gráfico
* [SVG] Comentarios del cursor para el gizmo de transformación
* [SVG] Generador de rutas mejorado
* [SVG] Generador de formas mejorado
* [SVG] Compatibilidad total para bloquear la proporción de las formas
* [ThirdParty] Actualización a Qt 6.8.9
* [USD Export] Utilice el origen de las texturas para asignar un nombre a las texturas exportadas en lugar de un nombre genérico

### Correcciones

* [vista 2D] La opción Mantener zoom no se ha restaurado correctamente
* [vista 2D] Bloqueo al cambiar de UDIM para el conjunto de mapa de bits no disponible
* [Vista 3D] Los valores de &#39;Perfeccionar nivel&#39; de 0 y 1 producen resultados idénticos
* [Vista 3D] Bloqueo al cerrar Designer
* [Vista 3D] Las escenas GLB/GLTF exportadas no funcionan
* [Vista 3D] Los recursos creados a partir de &quot;Crear recurso 3D a partir de la escena actual&quot; no se colocan en &quot;&lt;pkg>/Resources&quot;
* [Vista 3D] La ventana gráfica se dibuja con elementos no utilizados de memoria durante la inicialización en un caso específico
* El mensaje de estado de [Accesibilidad] no se anuncia automáticamente en el cuadro de diálogo Exportar salidas (solo Windows)
* Al botón de menú [Accesibilidad] junto a &quot;Motivo&quot; le falta una etiqueta en el cuadro de diálogo Exportar salidas (solo Windows)
* [Contenido] Extrusión de altura: El parámetro &#39;Formato normal&#39; tiene un tipo de editor incorrecto
* [Bloqueo] bloqueo de inicio al importar módulos integrados de Python (solo Windows)
* Nodo de Fusión [Engine]: HDR. Máscara se fija en motores GPU con área de recorte editada
* [Explorer] &#39;New &lt;resource>&#39; crea el recurso en &#39;Resources&#39; independientemente de la carpeta en la que se haya hecho clic
* El cuadro de diálogo &quot;Exportar salidas&quot; muestra el mensaje &quot;Error de carga&quot; al abrirse
* [Graph] Resultado incorrecto en el nodo de mapa de bits con la potencia de dos recursos cuando el método de cambio de tamaño es &#39;Nearest&#39;
* [Gráfico] Al deshacer el cambio de nombre se puede activar el cuadro de diálogo Actualizar ruta en una instancia fantasma
* [I/O] No hay miniaturas para los archivos .webp y .surface en el cuadro de diálogo Seleccionar imágenes
* [Importar] Las miniaturas no están centradas en el cuadro de diálogo &quot;Seleccionar imágenes&quot; (solo macOS)
* [Biblioteca] bloqueo aleatorio cuando se calculan las miniaturas de gráficos
* [PSD] Los archivos con extensión .PSD (en mayúsculas) no se importan como .psd
* [Resources] Al vincular un paquete como recurso, también se vincula su contenido
* [Buscar] Solucionar problemas de búsqueda aproximada
* [SVG] La vista previa del dibujo de formas y trazados ignora los colores de relleno y trazo actuales
* [UI] El cuadro de diálogo &quot;Administrador de complementos&quot; no tiene barra de título y no se puede mover (solo macOS)
* [UI] Las teclas de curva se bloquean al editar en contexto
