---
helpx_url: "https://helpx.adobe.com/es/substance-3d-designer/interface/the-graph-view/graph-items/dot-node.html"
breadcrumb-title: ""
description: Utilice nodos de puntos y nodos de portal en Substance 3D Designer para crear puntos de conexión y organizar el flujo de gráficos.
helpx_creative_field: ""
helpx_description: Designer > Interface > Graph view > Graph items
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Nodo de punto (también Portal)
user-guide-description: ""
user-guide-title: ""
source-git-commit: a1a8bdb1edb8783023191adc10e4351c7e510782
workflow-type: tm+mt
source-wordcount: '567'
ht-degree: 0%
---

# Nodo de punto (también Portal)

<table>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Elemento de gráfico: Nodo de puntos (también Portal)](../graph-items.resources/graphatomic_dot.png "Elemento de gráfico: Nodo punto (también Portal)"){width="200"}

</td>
<td width="75%" style="border: 0;" valign="top">

El nodo **Dot** es un ayudante que te permite simplificar y limpiar gráficos redireccionando y agrupando conexiones. Resulta especialmente útil para gráficos con muchas conexiones largas que se ejecutan sobre otras conexiones o nodos.

Un par de nodos Dot se pueden usar como **portales** para ocultar una conexión que se extiende a larga distancia, o en lugares donde el enrutamiento de la conexión sería difícil.

</td>
</tr>
</table>

## Creación de nodos Punto

Los nodos de punto se pueden añadir en cualquier tipo de gráfico, de cualquiera de las siguientes maneras:

+++ Insertar en vínculo

Mantenga presionada la tecla **Alt** mientras pasa el ratón sobre una conexión para mostrar la vista previa del nodo Punto y, a continuación, haga clic en LMB para agregar un nodo Punto en la conexión de esa ubicación.

![Insertando un nodo de punto](dot-node.resources/dot-node-insert-optim.gif "Insertando un nodo de punto"){zoomable="yes" align="center"}

+++

+++ Conector de nodo

Presione la tecla **Alt** mientras arrastra una nueva conexión desde un conector de nodo para insertar un nodo Punto en esa ubicación.

Puede continuar arrastrando la nueva conexión y repetir la operación para enrutar esa conexión como desee.

![Punto: Creando desde el conector](dot-node.resources/graph-dot_create-from-connector.gif "Punto: Creando desde el conector"){width="80%" zoomable="yes" align="center"}

+++

+++ Menú Nodo

Presione **Barra espaciadora** para mostrar el **menú Nodo** y, a continuación, seleccione el elemento &quot;Punto&quot; o escriba `dot` en el campo de búsqueda para que aparezca el elemento y lo encuentre más rápidamente.

![Nodo punto en el menú Nodo](dot-node.resources/dot-node-insert-menu.png "Nodo punto en el menú Nodo"){width="80%" zoomable="yes" align="center"}

+++

>[!TIP]
>
> Cuando se crea un nodo de punto, su propiedad &#39;Name&#39; adquiere el enfoque automáticamente para que pueda editar inmediatamente el nombre del nodo.

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

## Combinación de vínculos

Mantenga presionada la tecla **Alt** mientras mueve un nodo de punto sobre los vínculos que se originan en el mismo origen que el nodo de punto para combinarlos.

</td>
<td width="40%" style="border: 0;" valign="top">

![Combinando vínculos](dot-node.resources/dot-node-congrenate-links-optim.gif "Combinando vínculos"){zoomable="yes"}

</td>
</tr>
</table>

## Portales

<table style="border: 0">
<tr style="border: 0;">
<td width="15%" style="border: 0;" valign="top">

![Nodo de punto como portal - icono](dot-node.resources/dot-node-portal.png "Nodo de punto como portal - icono")

</td>
<td width="85%" style="border: 0;" valign="top">

Los nodos de puntos se pueden usar como **portales** para enviar datos a una larga distancia en el gráfico sin tener un enlace largo y engorroso que perjudique la legibilidad. Esto oculta de forma efectiva el vínculo entre los nodos Dot.

</td>
</tr>
</table>

![Nodo de punto como portal](dot-node.resources/dot-node-portal-demo.gif "Nodo de punto como portal"){width="80%" zoomable="yes" align="center"}

### Creación de portales

Se crea automáticamente un portal entre dos nodos Punto (un transmisor y un receptor) cuando se denomina el nodo Punto transmisor. Para asignar un nombre a un nodo de punto, se establece un identificador único en su propiedad **Name**.

Cuando en un gráfico existen uno o más nodos Punto con nombre, cualquier nodo Punto se puede conectar a él como receptor mediante:

* Crear un enlace entre la entrada del receptor y la salida de un transmisor;
* Seleccionando el nombre del transmisor en la propiedad **Portal de entrada** del receptor.

La duplicación o copia de receptores mantiene su conexión al transmisor como un portal.

### Identificación de portales

Los nodos de puntos utilizados como portales tienen un icono de señal inalámbrica situado junto al conector utilizado como portal.

Al seleccionar cualquier nodo de punto utilizado como portal, se muestran sus conexiones ocultas a otros portales como una línea discontinua.

### Eliminación de portales

Un portal se elimina cuando se borra el **Nombre** del transmisor, o cuando se borra la conexión oculta:

* Seleccionar un portal, seleccionar la conexión oculta y eliminarla;
* Seleccionando el receptor y presionando el botón **X** junto al menú desplegable **Portal de entrada** en las propiedades.

>[!IMPORTANT]
>
> El uso de nodos de puntos como portales no se admite en [gráficos FX-Map](../../../../function-graphs/fxmaps/fxmaps.md).

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

### Tutorial

Hemos creado un tutorial dedicado sobre los nodos de puntos como portales, haga clic en la miniatura para verlo en YouTube.

</td>
<td width="50%" style="border: 0;" valign="top">

[![dot-node-portal-tutorial.jpg](dot-node.resources/dot-node-portal-tutorial.jpg)](https://www.youtube.com/watch?v=n8ihB3YBRPo)

</td>
</tr>
</table>
