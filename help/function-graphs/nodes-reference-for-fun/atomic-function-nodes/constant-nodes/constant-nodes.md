---
helpx_url: "https://helpx.adobe.com/es/substance-3d-designer/function-graphs/nodes-reference-for-function-graphs/atomic-function-nodes/constant-nodes.html"
breadcrumb-title: ""
description: Acceda a nodos constantes en los gráficos de funciones de Substance 3D Designer para definir parámetros y valores constantes.
helpx_creative_field: ""
helpx_description: Designer > Function graphs > Nodes reference for function graphs > Constant
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Constante
user-guide-description: ""
user-guide-title: ""
source-git-commit: 18c89f424367002db13a6cd646228e3795ce3155
workflow-type: tm+mt
source-wordcount: '582'
ht-degree: 0%
---

# Constante

Los nodos constantes son una forma de crear un valor estático para utilizarlo dentro de las gráficas de funciones de Substance. A diferencia de [variables](../../../../function-graphs/variables/variables.md), no se pueden modificar externamente.

Además, esta página proporciona información adicional para cada tipo de datos y casos prácticos habituales.

## Enteros

Los enteros constantes generan números enteros y tienen un paso de 1.

[Se pueden convertir en Flotante,](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/cast-nodes/cast-nodes.md) lo que se recomienda hacer al realizar cualquier operación más compleja que las adiciones, las resta y las comparaciones simples.

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Icono de tipo entero](constant-nodes.resources/fn-constant-integer.png "Icono de tipo entero")

</td>
<td width="80%" style="border: 0;" valign="top">

**Entero**

Un entero tiene un solo componente. Resulta útil como índice para realizar selecciones, como:

* Seleccionar una opción presentada al usuario como menú desplegable. (Consulte &#39;Lista desplegable&#39; en [esta página](../../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md))
* Seleccionando la entrada de un nodo [Multi switch](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/blending/multi-switch/multi-switch.md).

>[!IMPORTANT]
>
> **Los enteros negativos** en las funciones de parámetro *no se admiten*. Consulte [esta página](../../../../technical-issues/parameters-not-working/parameters-not-working-as-expected.md) en la sección &quot;Problemas técnicos&quot; para obtener una solución alternativa.

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Integer2 type icon](constant-nodes.resources/fn-constant-integer2.png "Integer2 type icon")

</td>
<td width="80%" style="border: 0;" valign="top">

**Entero2**

Un nodo Integer2 genera un vector entero estático de 2 componentes con `(X, Y)` componentes.\
Se utiliza, por ejemplo, para establecer mosaicos X e Y 2D en un [Tile Generator](../../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/tile-generator/tile-generator.md).

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Integer3 type icon](constant-nodes.resources/fn-constant-integer3.png "Integer3 type icon")

</td>
<td width="80%" style="border: 0;" valign="top">

**Entero3**

Un nodo Integer3 genera un vector entero estático de 3 componentes con `(X, Y, Z)` componentes.

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Icono de tipo entero4](constant-nodes.resources/fn-constant-integer4.png "Icono de tipo entero4")

</td>
<td width="80%" style="border: 0;" valign="top">

**Entero4**

Un nodo Integer4 genera un vector entero estático de 4 componentes con `(X, Y, Z, W)` componentes.

</td>
</tr>
</table>

## Flotante

Los Flotante constantes generan números fraccionarios, no números enteros, lo que significa que siempre tendrán valores después del signo decimal y pueden aumentar o reducir en pasos menores que 1. (Valor predeterminado: 0,01)

[Los Flotante se pueden convertir a enteros](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/cast-nodes/cast-nodes.md), pero se redondearán hacia arriba o hacia abajo al entero más cercano, lo que significa que se pierden los datos y la precisión.

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![icono de tipo de Flotante](constant-nodes.resources/fn-constant-float.png "icono de tipo de Flotante")

</td>
<td width="80%" style="border: 0;" valign="top">

**Flotante**

Un Flotante, tiene un solo componente, el (1) se omite en el nombre por brevedad. Flotante es muy común y se utiliza para cualquier valor que requiera un control preciso en forma de regulador o ángulo.\
Puede encontrarlo en casi todos los parámetros de Node. También es el tipo de datos preferido para un valor de escala de grises.

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![icono de tipo Flotante2](constant-nodes.resources/fn-constant-float2.png "icono de tipo Flotante2")

</td>
<td width="80%" style="border: 0;" valign="top">

**Flotante2**

Un nodo Flotante2 genera un vector Flotante estático de 2 componentes. Los componentes se denominan `X, Y`.\
Se utiliza para [coordenadas de muestreo](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/sampler-nodes/sampler-nodes.md) y para [desplazamientos de transformación](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/transforms/transforms.md)

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![icono de tipo Flotante3](constant-nodes.resources/fn-constant-float3.png "icono de tipo Flotante3")

</td>
<td width="80%" style="border: 0;" valign="top">

**Flotante3**

Un nodo Flotante3 genera un vector Flotante estático de 3 componentes. Los componentes se denominan `X,Y,Z`.\
Se usa principalmente para representar [coordenadas de escala 3D](../../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/cube-3d/cube-3d.md) y como una forma más sencilla de almacenar color sin datos de Alpha.

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![icono de tipo Flotante4](constant-nodes.resources/fn-constant-float4.png "icono de tipo Flotante4")

</td>
<td width="80%" style="border: 0;" valign="top">

**Flotante4**

Un Flotante4 genera un Flotante estático de 4 componentes Vector.Los componentes se denominan `X,Y,Z,W`.\
Es la forma preferida de almacenar y establecer la información de [color, donde los datos XYZW representan valores RGBA.](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/uniform-color/uniform-color.md)

</td>
</tr>
</table>

## Otros

Existen dos tipos de datos adicionales en los gráficos de funciones de Substance: booleanos y cuerdas. Se introdujeron cadenas junto al nodo [Text](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/text/text.md) en la versión 6 de Designer.

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Icono de tipo booleano](constant-nodes.resources/fn-constant-boolean.png "Icono de tipo booleano")

</td>
<td width="80%" style="border: 0;" valign="top">

**Booleano**

Un valor booleano es el tipo de datos más simple que existe, ya que sólo conoce dos estados: `True` o `False`, `1` o `0`.\
Está representado por el color blanco. No es posible intercambiar entre Boolean y Integer sin [Casting](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/cast-nodes/cast-nodes.md) o mediante [nodos lógicos](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/logical-nodes/logical-nodes.md).

Es una forma excelente de controlar el flujo de una función o gráfico mediante un nodo [If/Else](../control-nodes/control-nodes.md#ifelse).

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Icono de tipo de cadena](constant-nodes.resources/fn-constant-string.png "Icono de tipo de cadena")

</td>
<td width="80%" style="border: 0;" valign="top">

**Cadena**

Un nodo String genera un objeto String estático, es decir, un fragmento de texto.\
Generalmente no se puede usar mucho en conjunción con otros nodos de función. Su objetivo principal es funcionar como salida final para el [nodo de texto](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/text/text.md).

</td>
</tr>
</table>
