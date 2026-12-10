---
helpx_url: "https://helpx.adobe.com/es/substance-3d-designer/interface/the-graph-view/link-creation-modes.html"
breadcrumb-title: ""
description: Obtenga más información sobre los modos de creación de vínculos en la vista gráfica de Substance 3D Designer para conectar nodos de forma eficaz.
helpx_creative_field: ""
helpx_description: Designer > Interface > The graph view > Link creation modes
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Modos de creación de vínculos
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4bc8119f74d46907451904f1824a73608cec762c
workflow-type: tm+mt
source-wordcount: '424'
ht-degree: 0%
---

# Modos de creación de vínculos

En los gráficos de Substance, puede conectar nodos mediante uno de estos tres modos:

<table style="table-layout:fixed">
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![Modo de creación de vínculos: estándar](link-creation-modes.resources/link-creation-mode-standard.gif "Modo de creación de vínculos: estándar"){zoomable="yes"}\
*Haga clic para ampliar*

</td>
<td style="border: 0;" valign="top">

![Modo de creación de vínculos: material](link-creation-modes.resources/link-creation-mode-material.gif "Modo de creación de vínculos: material"){zoomable="yes"}\
*Haga clic para ampliar*

</td>
<td style="border: 0;" valign="top">

![Modo de creación de vínculos: material compacto](link-creation-modes.resources/link-creation-mode-compact-material.gif "Modo de creación de vínculos: material compacto"){zoomable="yes"}\
*Haga clic para ampliar*

</td>
</tr>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![](link-creation-modes.resources/link-creation-mode-icon-standard.png) **Estándar** (1)

No se aplican condiciones.

</td>
<td style="border: 0;" valign="top">

![](link-creation-modes.resources/link-creation-mode-icon-material.png) **Material** (2)

Las entradas y salidas se emparejan en función de sus usos.

Si sólo uno de los dos tiene un uso, la conexión se realiza como en el modo Estándar.

</td>
<td style="border: 0;" valign="top">

![](link-creation-modes.resources/link-creation-mode-icon-compact.png) **Material compacto** (3)

Igual que Material.

Las entradas y salidas que pertenecen al mismo *grupo* están contraídas.

</td>
</tr>
</table>

Puedes cambiar de modo en cualquier momento en la barra de herramientas gráfica haciendo clic en el botón ![](link-creation-modes.resources/link-creation-mode.png) **Modo de creación de vínculos** o con los métodos abreviados de teclado indicados anteriormente.

En los modos **Material** y **Material compacto**, las conexiones entre entradas y salidas con *usos no coincidentes* están prohibidas.

## Los modos

|                 | ![link-creation-mode-icon-standard.png](link-creation-modes.resources/link-creation-mode-icon-standard.png)<br>Standard | ![link-creation-mode-icon-material.png](link-creation-modes.resources/link-creation-mode-icon-material.png)<br>Material | ![link-creation-mode-icon-compact.png](link-creation-modes.resources/link-creation-mode-icon-compact.png)<br>Material compacto |
|-----------------|-------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| **Entradas** | Todas las entradas son visibles. | Todas las entradas son visibles | Solo 1 entrada por grupo |
| **Salidas** | Todas las salidas son visibles. | Todas las salidas son visibles | Solo 1 salida por grupo |
| **Vínculos** | Todos los vínculos son visibles. | Todos los vínculos son visibles | Solo 1 enlace por grupo (verde) |
| **Conexiones** | Se conectan vínculos uno a uno. | Puede conectar vínculos como un grupo de materiales de varios vínculos basado en usos coincidentes.<br>Cuando hay un uso en un extremo, la conexión es estándar. | Los vínculos se conectan como un grupo de materiales de un solo vínculo. |

{style="table-layout:fixed"}

## Asignación de grupos

<table>
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

Debe asignar grupos a los nodos **Input** y **Output** del gráfico para usar los modos **Material** y **Compact material**.

Para asignar un grupo en los parámetros **Attributes** del nodo, rellene el nombre del grupo en la propiedad **Group**. Un grupo puede ser cualquier valor de cadena y los vínculos se agruparán si comparten el nombre de grupo *exacto igual*, con distinción entre mayúsculas y minúsculas.

Las entradas y salidas agrupadas de un gráfico se indican visualmente al estar *encerrado en una cápsula oscura* en instancias de nodo que hacen referencia a ese gráfico.

</td>
<td width="25%" style="border: 0;" valign="top">

![Cápsula de grupo en nodo](link-creation-modes.resources/link-creation-mode-group-node.png "Cápsula de grupo en nodo"){zoomable="yes"}

</td>
</tr>
</table>

![Atributo de grupo](link-creation-modes.resources/link-creation-mode-group.png "Atributo de grupo"){zoomable="yes" align="center"}\
*Haga clic para ampliar*

## Vincular coincidencia con uso

Una vez agrupados los vínculos, las entradas individuales deben coincidir con las salidas. Esto se hace mediante el atributo **Usage** de los nodos **Input** y **Output**. Si el uso entre la entrada y la salida *coincide con*, se creará un vínculo. Si no se encuentra ningún uso coincidente, no se crea ningún vínculo.

![Atributo de uso](link-creation-modes.resources/link-creation-mode-usage.png "Atributo de uso"){zoomable="yes" align="center"}\
*Haga clic para ampliar*
