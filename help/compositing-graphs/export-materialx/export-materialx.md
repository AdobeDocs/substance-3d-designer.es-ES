---
title: Exportar a MaterialX
description: Designer > Gráficos de composición de Substance > Exportar a MaterialX
source-git-commit: 6f3e9950e0e1c167d959d40cd07d9994c03c0f8a
workflow-type: tm+mt
source-wordcount: '1372'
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

El material se define en la rama `surfaceshader` de un elemento raíz `surfacematerial`.

Esa rama usa un nodo `SurfaceShader_ND_open_pbr_surface_surfaceshader` para describir un material de OpenPBR.\
El desplazamiento está definido en una rama `displacementshader` dedicada del mismo elemento raíz `surfacematerial`, [consulte a continuación](#displacement).

+++ Ejemplo de raíz de material de superficie

```
<surfacematerial name="Material" type="material">
  <input name="surfaceshader" type="surfaceshader" nodename="SurfaceShader_ND_open_pbr_surface_surfaceshader" />
  <input name="displacementshader" type="displacementshader" nodename="geometry_height_displacement" />
</surfacematerial>
```

+++

### Texturas y valores

Las salidas del gráfico están conectadas a las entradas de ese nodo según su [uso](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md#attributes). (Consulte [esta página](../../interface/3d-view/material-properties/material-properties.md#openpbr) para obtener la lista de asignaciones entre usos y propiedades de materiales de OpenPBR.)

Si la salida del gráfico se proporciona con una *textura*, esa entrada está conectada a un nodo `UsdUVTexture` en un subgráfico `SurfaceShader_ND_open_pbr_surface_surfaceshader` que hace referencia a esa textura.

+++ Ejemplo de entrada de textura

```
<open_pbr_surface name="SurfaceShader_ND_open_pbr_surface_surfaceshader" type="surfaceshader" nodedef="ND_open_pbr_surface_surfaceshader">
  <input name="base_color" type="color3" output="rgb" nodename="base_color_ImageTexture" />
  <input name="base_metalness" type="float" output="r" nodename="base_metalness_ImageTexture" />
  <input name="geometry_coat_tangent" type="vector3" nodename="geometry_coat_tangent_tangentmap" />
  <input name="geometry_normal" type="vector3" nodename="geometry_normal_normalmap" />
  <input name="geometry_tangent" type="vector3" nodename="geometry_tangent_tangentmap" />
  <input name="specular_roughness" type="float" output="r" nodename="specular_roughness_ImageTexture" />
</open_pbr_surface>
```

+++

Si la salida del gráfico se proporciona con un *valor sin formato*, esa entrada se proporciona directamente con una constante.

+++ Ejemplo de entrada de valor

```
<open_pbr_surface name="SurfaceShader_ND_open_pbr_surface_surfaceshader" type="surfaceshader" nodedef="ND_open_pbr_surface_surfaceshader">
  <input name="base_metalness" type="float" value="0.65" />
  <input name="geometry_coat_normal" type="vector3" value="0.5, 0.5, 1" />
</open_pbr_surface>
```

+++

### Desplazamiento

Si un gráfico tiene una salida con el uso `height` y su valor es una *textura*, el &#39;Material&#39; `surfacematerial` utilizará su entrada `displacementshader` para describir el desplazamiento.

Esa entrada está conectada a un nodo `geometry_height_displacement` (definición: `ND_displacement_float`), que proporciona los gráficos **Height** (uso:`height`) y **escala de Height** (uso: `heightScale`).
Estos resultados están conectados a las entradas `displacement` y `scale` del nodo, respectivamente.

+++ Ejemplo de entradas de desplazamiento

```
<displacement name="geometry_height_displacement" type="displacementshader" nodedef="ND_displacement_float">
  <input name="displacement" type="float" nodename="geometry_height_subtract" />
  <input name="scale" type="float" value="2.5" />
</displacement>
```

+++

La entrada `displacement` (textura de height) está conectada a un nodo `geometry_height_subtract` (definición: `ND_subtract_float`), que resta la salida de **nivel de Height** (uso:`heightLevel`) del gráfico a la textura de height.
Si en el gráfico no hay ninguna salida con ese uso, se utiliza el valor predeterminado de 0,5.

+++ Ejemplo de resta de height

```
<subtract name="geometry_height_subtract" type="float" nodedef="ND_subtract_float">
  <input name="in1" type="float" output="r" nodename="geometry_height_ImageTexture" />
  <input name="in2" type="float" value="0.5" />
</subtract>
```

+++

>[!INFO]
> 
> Mientras el gráfico tenga una salida de &#39;Height&#39;, la rama `displacementshader` estará presente en el archivo de MaterialX.
> 
> Sin embargo, las salidas &quot;escala de Height&quot; y &quot;nivel de Height&quot; *no son necesarias* para el desplazamiento que se va a exportar.\
> En estos casos se utilizarán valores predeterminados de 1,0 y 0,5, respectivamente:
>
> * El gráfico no tiene resultados con un uso de `heightScale` / `heightLevel`.
> * El gráfico tiene salidas con los usos esperados, pero su valor es una *textura*, que no se admite actualmente.

A continuación se muestra un ejemplo de resultados de gráficos que establecen explícitamente la configuración de desplazamiento mediante los usos `height`, `heightScale` y `heightLevel`:

![materialx-export-height-outputs.png](export-materialx.resources/materialx-export-height-outputs.png){align="center" width="80%" zoomable="yes"}\
*Tenga en cuenta que el uso de `heightScale` está configurado en la salida &quot;Escala de Height&quot;.*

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
