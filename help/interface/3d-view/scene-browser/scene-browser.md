---
helpx_url: "https://helpx.adobe.com/es/substance-3d-designer/interface/3d-view/scene-browser.html"
breadcrumb-title: ""
description: Utilice el Explorador de escenas para navegar y administrar los elementos, materiales y objetos de la escena 3D en la ventana gráfica.
helpx_creative_field: ""
helpx_description: Designer > Interface > 3D view > Scene browser
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Explorador de escena
user-guide-description: ""
user-guide-title: ""
source-git-commit: 5dace66171739a8e00f6272f2698c3e293365bb1
workflow-type: tm+mt
source-wordcount: '789'
ht-degree: 1%
---

# Explorador de escena

El explorador de escenas de la vista 3D enumera todos los elementos de la escena y su jerarquía.

Ofrece controles para seleccionar objetos, cambiar su visibilidad y seleccionar qué material debe [reemplazar un material de escena](../../../learning-tutorials/workflows/working-with-3d-scenes/overriding-scene-materials/overriding-scene-materials.md).

Dado que Designer utiliza [USD](https://openusd.org/release/index.html) para describir y administrar sus escenas, su terminología y conceptos se encuentran en ese árbol de escenas.

Se muestra al hacer clic en su botón de alternancia dedicado ![](scene-browser.resources/sceneBrowser-toggleButton.png) en la [barra de herramientas de escena de vista 3D](../../../interface/3d-view/3d-view.md).

![Explorador de escenas: escena 3D cargada](scene-browser.resources/loaded3DScene.png "Explorador de escenas: escena 3D cargada"){zoomable="yes"}

## Árbol de escenas

<table>
<tr style="border: 0;">
<td width="70.00%" style="border: 0;" valign="top">

El explorador de escenas muestra una lista de objetos organizados en un árbol jerárquico.

Los objetos se asocian a otros objetos, hasta la raíz de la escena. Un objeto principal tiene un botón de flecha que se utiliza para expandir o contraer la lista de sus elementos secundarios.

Algunos objetos tienen propiedades que se pueden mostrar y editar en el conjunto acoplado [Properties](../../../interface/properties/properties.md) cuando se seleccionan: Entorno, cámara, luces, `Mesh` objetos y material [overrides](../../../learning-tutorials/workflows/working-with-3d-scenes/overriding-scene-materials/overriding-scene-materials.md).

</td>
<td width="30.00%" style="border: 0;" valign="top">

![Explorador de escenas - Árbol de escenas](scene-browser.resources/sceneBrowser-sceneTree.png "Explorador de escenas - Árbol de escenas"){zoomable="yes"}

</td>
</tr>
</table>

Deje el cursor en cualquier elemento del árbol durante un par de segundos para mostrar información sobre herramientas con la siguiente información:

* <b>Ruta:</b> Ruta de acceso completa del objeto en la escena.
* <b>TypeName:</b> Tipo de USD del objeto.
* <b>Documentación:</b> Información detallada sobre el objeto como elemento de escena USD.

Las mallas tienen información adicional: Recuento de vértices, recuento de caras y recuento de UV.

### Objetos añadidos por Designer

<table>
<tr style="border: 0;">
<td width="70.00%" style="border: 0;" valign="top">

Designer añade algunos objetos a cualquier escena cargada. Los objetos agregados por Designer se etiquetan en <b>bold</b>.

Cuando se utiliza &#39;Editar ...&#39; acción en los menús Luces, Cámara y Entorno, estos son los objetos que se están editando, independientemente de que haya otras luces, cámaras o entornos en la escena.

Estos objetos se incluyen en la escena cuando [se exportan](../../../learning-tutorials/workflows/working-with-3d-scenes/exporting-scenes/exporting-scenes.md).

</td>
<td width="30.00%" style="border: 0;" valign="top">

![Explorador de escenas: los objetos agregados por Designer aparecen en negrita](scene-browser.resources/sceneBrowser-addedByDesigner.png "Explorador de escenas: los objetos agregados por Designer aparecen en negrita"){zoomable="yes"}

</td>
</tr>
</table>

* <b>Cámara:</b> La cámara predeterminada de la escena. Esta es la única cámara con la que puedes interactuar en Designer. Cualquier cámara incluida en una escena cargada se añade como ajuste preestablecido para la cámara predeterminada.
* <b>Entorno:</b> El entorno predeterminado de la escena. Cualquier textura aplicada al entorno de la escena se aplicará únicamente a dicho entorno. Del mismo modo, la rotación del entorno solo afecta a dicho entorno.\
  Cuando una escena cargada incluye una o más luces ambientales ([DomeLight](https://openusd.org/release/user_guides/schemas/usdLux/DomeLight.html) en USD), el entorno predeterminado se deshabilita automáticamente para no interferir con la iluminación del entorno de la escena.
* <b>Luz puntual #:</b> Si alguna de las luces puntuales de Designer está habilitada en Luces > Editar propiedades, cada luz puntual se agrega a la escena.

## Alternancia de objetos en la escena

### Todos los tipos

Cualquier objeto se puede activar y desactivar en la escena. Cuando está desactivado, un objeto ya no contribuye a la escena: no proyecta sombras, no emite ni refleja la luz.

El estado de un objeto principal se transfiere a sus elementos secundarios, por lo que al deshabilitar un objeto principal también se deshabilitan sus elementos secundarios.

La visibilidad de un objeto se puede alternar haciendo clic en su botón de ojo ![](scene-browser.resources/sceneBrowser-eyeButton.png) o desde su menú contextual. El menú ofrece algunas acciones más para administrar la visibilidad de los objetos de escena:

* <b>Ocultar:</b> Deshabilita el objeto seleccionado.
* <b>Mostrar:</b> Habilite el objeto seleccionado.

Algunas acciones afectan específicamente a la visibilidad de las mallas:

* <b>Mostrar solo:</b> Deshabilita todas las mallas excepto la seleccionada y sus secundarias.
* <b>Mostrar todo:</b> Habilitar todas las mallas.

Los objetos principales tienen estas acciones adicionales:

* <b>Ocultar elementos secundarios:</b> Deshabilite recursivamente todos los elementos secundarios del objeto seleccionado.
* <b>Mostrar elementos secundarios:</b> Habilite todos los elementos secundarios del objeto seleccionado de forma recursiva.
* <b>Expandir todos los elementos secundarios:</b> Expanda recursivamente todas las listas de elementos secundarios bajo el objeto seleccionado.
* <b>Contraer todos los elementos secundarios:</b> Contraer todas las listas de elementos secundarios del objeto seleccionado, de forma recursiva.

![Explorador de escenas: cambiar la visibilidad del objeto](scene-browser.resources/sceneBrowser-toggleVisibility.gif "Explorador de escenas: cambiar la visibilidad del objeto"){zoomable="yes"}

### Entornos

La visibilidad de cualquier luz ambiental (DomeLight) se puede activar y desactivar del mismo modo que otros objetos.

Cuando una luz ambiental está desactivada, su aporte de luz a la escena también se desactiva.

Si hay más de una luz ambiental habilitada, sus aportaciones de iluminación se *agregan acumulativamente*.

![Explorador de escenas: alternando la visibilidad del entorno](scene-browser.resources/sceneBrowser-toggleEnvLights.gif "Explorador de escenas: alternando la visibilidad del entorno"){zoomable="yes"}

### Luces

Lo mismo ocurre con las luces de la escena: cada uno se puede alternar individualmente.

![Explorador de escenas: cambiar la visibilidad de la luz](scene-browser.resources/sceneBrowser-toggleLights.gif "Explorador de escenas: cambiar la visibilidad de la luz"){zoomable="yes"}

## Materiales conectados

El explorador de escenas también le permite conectar cualquier material modificado a otro material enumerado por Designer en el [menú Materiales](../../../interface/3d-view/3d-view.md) de la vista 3D.

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

Los materiales enumerados por Designer son los objetos materiales del árbol de escenas utilizados en al menos una malla.

Al [reemplazar](../../../learning-tutorials/workflows/working-with-3d-scenes/overriding-scene-materials/overriding-scene-materials.md) cualquiera de estos materiales, Designer crea una copia con un sufijo numérico.

Un material modificado ofrece un elemento adicional en su menú contextual: el submenú &#39;[Material conectado](../../../learning-tutorials/workflows/working-with-3d-scenes/overriding-scene-materials/overriding-scene-materials.md)&#39; muestra todos los demás materiales disponibles que se pueden usar para reemplazar este material.

</td>
<td style="border: 0;" valign="top">

![Explorador de escenas: material conectado](scene-browser.resources/sceneBrowser-connectedMaterial.png "Explorador de escenas: material conectado"){zoomable="yes"}

</td>
</tr>
</table>
