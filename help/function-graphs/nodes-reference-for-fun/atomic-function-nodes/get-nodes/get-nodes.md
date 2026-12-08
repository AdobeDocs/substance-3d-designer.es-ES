---
helpx_url: "https://helpx.adobe.com/es/substance-3d-designer/function-graphs/nodes-reference-for-function-graphs/atomic-function-nodes/get-nodes.html"
breadcrumb-title: ""
description: Acceso Obtén nodos en los gráficos de funciones de Substance 3D Designer para recuperar datos y valores variables.
helpx_creative_field: ""
helpx_description: Designer > Function graphs > Nodes reference for function graphs > Variables
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Variables
user-guide-description: ""
user-guide-title: ""
source-git-commit: 18c89f424367002db13a6cd646228e3795ce3155
workflow-type: tm+mt
source-wordcount: '477'
ht-degree: 1%
---

# Variables

Las variables son una forma de **almacenar valores** para buscarlos más tarde (**Obtener**) o modificarlos (**Establecer**).

![Substance function graph - Get float](get-nodes.resources/assign-getfloat.gif "Substance function graph - Get float"){width="80%" zoomable="yes" align="center"}

Lo que hace un nodo Get esencialmente es capturar una variable dinámica y devolverla de la salida de los nodos Get para utilizarla en una función. Estos nodos Get forman el vínculo entre los parámetros de entrada definidos en los [parámetros de gráfico](../../../../compositing-graphs/graph-parameters/graph-parameters.md) y las [funciones de parámetro](../../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md).

Cada vez que utilice un nodo Get, debe elegir un valor disponible en el menú desplegable. Los nodos de obtención **tomarán un valor del tipo correspondiente**. Eso significa que solo verá opciones válidas en el menú de un nodo Get, nunca podrá elegir una opción no válida. Si una variable no está disponible, significa que el tipo no coincide

Hay varias **variables integradas**: variables especiales predefinidas que no se pueden declarar. Estos son muy importantes, y para los nodos a continuación se enumera qué variables del sistema están disponibles.

Cuando un parámetro está [expuesto](../../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md), consiste en aplicarle una función de parámetro que solo incluye un nodo Get del tipo correcto.


## Obtener

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Obtener float2 - Icono](get-nodes.resources/fn_variables_getfloat2.png "Obtener float2 - Icono"){width="200px"}

</td>
<td width="75%" style="border: 0;" valign="top">

Estos nodos permiten obtener el valor de una variable que existe *en el ámbito actual*.

El nombre de la variable que se va a obtener se establece en el conjunto acoplado Propiedades.

</td>
</tr>
</table>

&#39;Obtener&#39; nodos algunas limitaciones que debe tener en cuenta:

* **Se escriben**, por lo que debe asegurarse de que la variable contiene un valor del mismo tipo que el nodo. Los desajustes de tipo se notifican en la Console.
* **No comprueban la existencia de la variable** en el ámbito actual. Las variables no encontradas se registran en la Console.
* En funciones complejas que utilizan nodos de flujo de control como Secuencia, tenga en cuenta el **orden en el que se establecen y obtienen las variables**. Cuando Designer detecta un caso de &quot;Obtener antes de establecer&quot;, se informa de él en la Consola.

>[!NOTE]
>
> Varios nodos &#39;Get&#39; ofrecerán variables integradas para acceder a los valores existentes de acuerdo con el contexto actual, por ejemplo: la posición actual en píxeles de un Procesador de píxeles, el modo de mosaico actual de un nodo, ...
> 
> Todas las variables integradas se enumeran en [esta página dedicada](../../../../function-graphs/variables/system-variables/system-variables.md).

### Obtener nodos

+++ Flotante

<table style="border: 0; table-layout: fixed">
<tr style="border: 0">
<td width="25%" style="border: 0;" valign="top">

![Obtener float - Icono](get-nodes.resources/fn_variables_getfloat.png "Obtener float - Icono"){width="200px"}\
**Obtener Flotante**

</td>
<td width="25%" style="border: 0;" valign="top">

![Obtener float2 - Icono](get-nodes.resources/fn_variables_getfloat2.png "Obtener float2 - Icono"){width="200px"}\
**Obtener Flotante2**

</td>
<td width="25%" style="border: 0;" valign="top">


![Obtener float3 - Icono](get-nodes.resources/fn_variables_getfloat3.png "Obtener float3 - Icono"){width="200px"}\
**Obtener Flotante3**

</td>
<td width="25%" style="border: 0;" valign="top">

![Obtener float4 - Icono](get-nodes.resources/fn_variables_getfloat4.png "Obtener float4 - Icono"){width="200px"}\
**Obtener Flotante4**

</td>
</tr>
</table>

+++

+++ Enteros

<table style="border: 0; table-layout: fixed">
<tr style="border: 0">
<td width="25%" style="border: 0;" valign="top">

![Obtener entero - Icono](get-nodes.resources/fn_variables_getint.png "Obtener entero - Icono"){width="200px"}
**Obtener entero**

</td>
<td width="25%" style="border: 0;" valign="top">

![Obtener entero2 - Icono](get-nodes.resources/fn_variables_getint2.png "Obtener entero2 - Icono"){width="200px"}\
**Obtener entero2**

</td>
<td width="25%" style="border: 0;" valign="top">

![Obtener entero3 - Icono](get-nodes.resources/fn_variables_getint3.png "Obtener entero3 - Icono"){width="200px"}\
**Obtener entero3**

</td>
<td width="25%" style="border: 0;" valign="top">

![Obtener entero4 - Icono](get-nodes.resources/fn_variables_getint4.png "Obtener entero4 - Icono"){width="200px"}\
**Obtener entero4**

</td>
</tr>
</table>

+++

+++ Otros

<table style="border: 0; table-layout: fixed">
<tr style="border: 0">
<td width="25%" style="border: 0;" valign="top">

![Obtener booleano - Icono](get-nodes.resources/fn_variables_getboolean.png "Obtener booleano - Icono"){width="200px"}\
**Obtener booleano**

</td>
<td width="25%" style="border: 0;" valign="top">

![Obtener cadena - Icono](get-nodes.resources/fn_variables_getstring.png "Obtener cadena - Icono"){width="200px"}\
**Obtener cadena**

</td>

<td width="25%" style="border: 0;" valign="top">
</td>
<td width="25%" style="border: 0;" valign="top">
</td>
</tr>
</table>

+++

## Establecer

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Conjunto: Icono de nodo](get-nodes.resources/fn_variables_set.png "Establecer: Icono de nodo"){width="200px"}

</td>
<td width="75%" style="border: 0;" valign="top">

Descripción aún no disponible.

</td>
</tr>
</table>

## Está definido

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![&#x200B; está definido: El icono de nodo](get-nodes.resources/fn_variables_isdefined.png " está definido: Icono de nodo"){width="200px"}

</td>
<td width="75%" style="border: 0;" valign="top">

Descripción aún no disponible.

</td>
</tr>
</table>
