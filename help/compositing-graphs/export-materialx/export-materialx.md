---
title: Exportar a MaterialX
description: Designer > Gráficos de composición de Substance > Exportar a MaterialX
source-git-commit: 9df21860b983579a237f73a2de3cf3cec43f02e5
workflow-type: tm+mt
source-wordcount: '1243'
ht-degree: 1%
---

# Exportar a MaterialX


<table style="border: 0;">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

Designer puede exportar las salidas de gráficas de Substance a archivos de MaterialX.

MaterialX es un estándar para describir el aspecto de una superficie o volumen en un formato portátil intercambiable que deben consumir los procesadores 3D para sombreado.\
El aspecto se define mediante un gráfico con una biblioteca estándar de nodos que se pueden expandir.

Utiliza el formato [XML](../../learning-tutorials/essentials/glossary/glossary.md#x) y es compatible con muchas aplicaciones y procesadores, como Autodesk Maya, Pixar RenderMan y NVIDIA Omniverse.

Más información: [Sitio web oficial](https://materialx.org/)

</td>
<td width="25%" style="border: 0;" valign="top">

![Logotipo de MaterialX](export-materialx.resources/materialx-logo.png){width="256"}

</td>
</tr>
</table>


## Cómo exportar a MaterialX

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

La exportación a MaterialX se realiza desde el cuadro de diálogo [Exportar salidas](../exporting-bitmaps/exporting-bitmaps.md#displaying-the-export-outputs-dialog).\
Se puede tener acceso directamente a la ficha `MaterialX` desde una acción dedicada en el Explorador.

Las salidas de gráficos seleccionadas se incluirán en el archivo MaterialX exportado, siempre que cumplan *todos* de estos requisitos:

1. La salida está activada
2. La salida está conectada a un nodo del gráfico
3. La salida tiene al menos un uso definido que se incluye en la definición de material de destino
4. El resultado proporciona un valor cuyo tipo es compatible con su uso en la definición de material de destino

Se generan advertencias para las salidas activadas que no cumplen estos requisitos. Coloque el cursor sobre una advertencia para obtener más información sobre el problema.

Los requisitos 3 y 4 se explican con más detalle en la sección siguiente.

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-export-explorer.png" alt="Opción de exportación de MaterialX en el Explorador" />

</td>
</tr>
</table>

### Cuadro de diálogo Exportar

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

La pestaña `MaterialX` del cuadro de diálogo **Exportar salidas** le permite configurar la exportación de las salidas de gráficos seleccionadas a un archivo de MaterialX.

Las opciones de exportación se enumeran a continuación.

La sección `Outputs` muestra las salidas de gráficos, anidadas bajo su grupo.\
Cada salida se muestra por su identificador, y cualquier salida que no cumpla los requisitos mencionados anteriormente tendrá un icono de advertencia junto a ella. Pase el ratón sobre el icono para obtener más información sobre el problema.

Si no se comprueba ninguna salida o ninguna salida cumple los requisitos, el botón `Export MaterialX` se deshabilitará.

De forma similar a las fichas `Textures` y `Batch textures`, la configuración se guarda en el archivo de SBS que aloja el gráfico, por lo que las opciones de exportación se conservan en todas las sesiones y sistemas.

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-export-dialog.png" alt="Cuadro de diálogo Exportar de MaterialX" />

</td>
</tr>
</table>

| Opción | Descripción |
|:--|:--|
| **Archivo MaterialX** | Ruta de acceso al archivo de MaterialX que se va a exportar.<br><br>El campo se puede editar manualmente y genera un error si la ruta de acceso no es válida y deshabilita el botón `Export MaterialX`.<br>La extensión `.mtlx` se agrega automáticamente al nombre de archivo. |
| **Carpeta Maps** | Nombre de la carpeta a la que se exportarán los mapas de textura.<br>Si se deja vacío, de forma predeterminada se le asigna el nombre del archivo MaterialX.<br><br>Esta ruta es *relativa* y admite los siguientes operadores:<br>`/` para bajar por la jerarquía de carpetas,<br>`../` para subir por la jerarquía de carpetas,<br>`.` para especificar la ubicación actual.<br><br>Si la ubicación especificada no existe actualmente, se crea automáticamente.<br>Una ruta de acceso no válida genera un error y deshabilita el botón `Export MaterialX`. |
| **Formato** | El formato de archivo de los mapas de textura exportados. Asegúrese de seleccionar un formato que admita la precisión necesaria para la textura. |
| **Patrón** | Patrón utilizado para asignar un nombre a los mapas de textura exportados.<br><br>Las macros están disponibles haciendo clic en el botón de flecha del campo.<br><br>La macro `{usages}` establecida de forma predeterminada anexa todos los usos de salida, separados por un carácter de subrayado `_`.<br><br>El campo **Patrón** que aparece a continuación proporciona una vista previa del nombre de la textura exportada sin extensión. Seleccione una salida para mostrar la vista previa del nombre de archivo. |

## Adhesión a la definición de materiales de destino

Para garantizar la compatibilidad con el procesador de destino, el archivo MaterialX exportado debe definir propiedades de material que se ajusten a una definición de material especificada.

Esto se aplica comprobando lo siguiente para cada salida:

>[!INFO]
>
>Actualmente, Designer *solo* admite [OpenPBR](../../learning-tutorials/essentials/glossary/glossary.md#o) como definición de material para la exportación de MaterialX.

### Usos

<table style="border: 0;">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

[Los nodos de salida](../nodes-reference-for-com/atomic-nodes/output/output.md) tienen un atributo `Usages` que define a qué propiedades de material deben conectarse los resultados.

Para el OpenPBR, los identificadores de uso de estas propiedades se enumeran [aquí](../../interface/3d-view/material-properties/material-properties.md#openpbr).

Por ejemplo, para que una salida se conecte a la propiedad &#39;anisotropía de la rugosidad del Specular&#39; de un material de OpenPBR, debe tener el uso `specularRoughnessAnisotropy`.

</td>
<td width="50%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-output-usages.png" alt="Usos de salida en el cuadro de diálogo de exportación de MaterialX" />

</td>
</tr>
</table>

Si una salida tiene *varios* usos admitidos, se conectará a todas las propiedades correspondientes en el archivo MaterialX exportado, siempre que el tipo de su valor sea compatible. (Véase más adelante)\
Si una salida tiene *no* usos admitidos, la salida estará totalmente ausente en el archivo MaterialX exportado.

Si varias salidas tienen el *mismo* uso, solo la *primera* se conectará a la propiedad correspondiente en el archivo MaterialX exportado.\
El orden de los resultados se define en las [propiedades de gráfica](../graph-parameters/graph-parameters.md#outputs).

### Tipos de valor

<table style="border: 0;">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

El valor de una salida se define por el nodo al que está conectada.

El tipo de este valor debe ser *compatible* con el tipo de las propiedades de material a las que está conectada la salida.\
Para el OpenPBR, estos tipos se enumeran [aquí](../../interface/3d-view/material-properties/material-properties.md#openpbr).

Para las imágenes, los valores se pueden asignar a estos tipos:
* Color: `float3`, `vector3`
* Escala de grises: `float`

Para valores sin formato (p. ej., de un nodo [Constant](../nodes-reference-for-com/node-library/values/constant.md)), el tipo se aplica estrictamente tal cual.

</td>
<td width="50%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-output-value-type.png" alt="Tipos de valor de salida en la exportación de MaterialX" />
<i>Tipos de valor de salida en la exportación de MaterialX: <code>Color</code> se puede asignar al tipo de Color base, <code>float</code> coincide con el tipo de Metalness, <code>Color</code> no se puede asignar al tipo de rugosidad del Specular y genera una advertencia.</i>

</td>
</tr>
</table>


## Especificaciones técnicas

Designer usa MaterialX **versión 1.38**.

El material se define usando un &#39;Material&#39; `surfacematerial` con una &#39;Superficie&#39; `surfaceshader` como entrada.\
Ese sombreador tiene un `SurfaceGraph` dedicado como entrada, que contiene las salidas exportadas.

### Texturas y valores

Para cada salida de gráfico, se agrega un `input` al objeto `surfaceshader` y se escribe según la propiedad de material.

Si la salida del gráfico se proporciona con una *textura*, esa entrada está conectada a un nodo `UsdUVTexture` en un subgráfico `SurfaceShader_ND_open_pbr_surface_surfaceshader` que hace referencia a esa textura.

+++ Ejemplo de entrada de textura

```
<open_pbr_surface name="Surface" type="surfaceshader">
    <input name="base_color" type="color3" output="base_color_rgb" nodegraph="SurfaceShader_ND_open_pbr_surface_surfaceshader" />
</open_pbr_surface>
<nodegraph name="SurfaceShader_ND_open_pbr_surface_surfaceshader">
<UsdUVTexture name="base_color_ImageTexture" type="multioutput" nodedef="ND_UsdUVTexture_23">
    <input name="file" type="filename" value="openpbr_coat/baseColor.png" />
    <input name="st" type="vector2" nodename="base_color_PrimvarReader" />
</UsdUVTexture>
<geompropvalue name="base_color_PrimvarReader" type="vector2" nodedef="ND_geompropvalue_vector2">
    <input name="geomprop" type="string" value="st" />
</geompropvalue>
<output name="base_color_rgb" type="color3" output="rgb" nodename="base_color_ImageTexture" />
```

+++

Si la salida del gráfico se proporciona con un *valor sin formato*, esa entrada se proporciona directamente con una constante.

+++ Ejemplo de entrada de valor

```
<open_pbr_surface name="Surface" type="surfaceshader">
    <input name="base_metalness" type="float" value="0.65" />
</open_pbr_surface>
```

+++

### Desplazamiento

Si un gráfico tiene una salida con el uso de `height` y su valor es una *textura*, el &#39;Material&#39; `surfacematerial` tendrá una entrada adicional de &#39;Geometría&#39; `displacementshader`.\
Ese sombreador tiene un `DisplacementGraph` dedicado como entrada, que contiene las salidas exportadas con el uso `height`.

+++ Ejemplo DisplacementGraph

```
  <displacement name="Geometry" type="displacementshader" nodedef="ND_displacement_float">
    <input name="displacement" type="float" output="displacement_out" nodegraph="DisplacementGraph" />
  </displacement>
  <nodegraph name="DisplacementGraph">
    <subtract name="geometry_height_subtract" type="float" nodedef="ND_subtract_float">
      <input name="in2" type="float" value="0.5" />
      <input name="in1" type="float" output="r" nodename="geometry_height_ImageTexture" />
    </subtract>
    <UsdUVTexture name="geometry_height_ImageTexture" type="multioutput" nodedef="ND_UsdUVTexture_23">
      <input name="file" type="filename" value="openpbr_coat/height.png" />
      <input name="st" type="vector2" nodename="geometry_height_Place2d" />
    </UsdUVTexture>
    <place2d name="geometry_height_Place2d" type="vector2" nodedef="ND_place2d_vector2">
      <input name="offset" type="vector2" value="0, 0" />
      <input name="pivot" type="vector2" value="0, 0" />
      <input name="rotate" type="float" value="0" />
      <input name="scale" type="vector2" value="1, 1" />
      <input name="texcoord" type="vector2" nodename="geometry_height_PrimvarReader" />
    </place2d>
    <texcoord name="geometry_height_PrimvarReader" type="vector2" nodedef="ND_texcoord_vector2" />
    <output name="displacement_out" type="float" nodename="geometry_height_subtract" />
  </nodegraph>
```

+++

>[!NOTE]
>
>La propiedad `Height scale` del material, utilizada para controlar la intensidad del efecto de desplazamiento, no se exporta actualmente a MaterialX. Consulte [Limitaciones](#limitations) más abajo.

### Gestión de colores

Para garantizar la coherencia visual entre los procesadores, los archivos de MaterialX exportados por Designer definen espacios de color para texturas y valores.

#### Espacio de color de trabajo

Se define en el encabezado y se utiliza para todas las entradas que no especifican un espacio de color explícito.

```
<materialx version="1.38" colorspace="lin_rec709_scene">
```

#### Espacios de color para texturas y valores

En la mayoría de los casos, las entradas definirán un atributo `colorspace` para especificar el espacio de color del valor o la textura.\
Este atributo anula el espacio de color de trabajo definido en el encabezado.

Para **texturas**, se define en el nivel de entrada `UsdUVTexture` junto a la ruta de acceso del archivo.

```
# Base color
<UsdUVTexture name="base_color_ImageTexture" type="multioutput" nodedef="ND_UsdUVTexture_23">
  <input name="file" type="filename" value="openPBRCoat/baseColor.tif" colorspace="srgb_rec709_scene" />
  <input name="st" type="vector2" nodename="base_color_PrimvarReader" />
(...)
# Metalness
<UsdUVTexture name="base_metalness_ImageTexture" type="multioutput" nodedef="ND_UsdUVTexture_23">
      <input name="file" type="filename" value="openPBRCoat/metalness_metallic.tif" colorspace="raw" />
      <input name="st" type="vector2" nodename="base_metalness_PrimvarReader" />
    </UsdUVTexture>
```

Para **valores**, se define en el nivel de entrada `surfaceshader` junto al valor constante y para *solo colores representados*. (Es decir, se omite el espacio de color `raw`.)

```
<open_pbr_surface name="Surface" type="surfaceshader">
  <input name="base_color" type="color3" value="0.2, 0.35, 0.6" colorspace="srgb_rec709_scene" />
  <input name="base_metalness" type="float" value="0.65" />
```

#### Espacios de color y sistemas de gestión de color

Se utilizan dos espacios de color principales para las texturas y los valores, dependiendo de si representan *datos sin procesar* (por ejemplo, normal, rugosidad, metalidad) o *colores procesados* (por ejemplo, color base, color de emisión).\
Aunque `raw` siempre se usa para datos sin procesar, el espacio de color para los colores procesados depende del sistema de administración de color (CMS) usado en Designer.

Resumen de espacios de color utilizados en los archivos MaterialX exportados:

| CMS | Espacio de color de trabajo | Entradas de datos | Entradas de color |
|:--|:--|:--|:--|
| **Heredado** | `lin_rec709_scene` | `raw` | `srgb_rec709_scene` |
| **OCIO** | Desde archivo de configuración | `raw` | Desde archivo de configuración |


### Limitaciones

**escala de Height**

Si un gráfico define una salida con el uso de `heightScale`, Designer no puede exportar este valor a la entrada `scale` de la &quot;Geometría&quot; `displacementshader`.\
Por lo tanto, por el momento, este valor debe establecerse manualmente en el archivo o en el editor de gráficos de MaterialX que lo consume.
