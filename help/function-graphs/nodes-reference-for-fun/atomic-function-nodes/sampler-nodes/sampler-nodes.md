---
helpx_url: "https://helpx.adobe.com/es/substance-3d-designer/function-graphs/nodes-reference-for-function-graphs/atomic-function-nodes/sampler-nodes.html"
breadcrumb-title: ""
description: Acceda a nodos de muestra en gráficos de funciones de Substance 3D Designer para muestrear texturas y extraer valores de color.
helpx_creative_field: ""
helpx_description: Designer > Function graphs > Nodes reference for function graphs > Samplers
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Samplers
user-guide-description: ""
user-guide-title: ""
source-git-commit: 18c89f424367002db13a6cd646228e3795ce3155
workflow-type: tm+mt
source-wordcount: '386'
ht-degree: 1%
---

# Nodos de Sampler

Estos nodos muestrean un valor en una imagen de entrada en las coordenadas 2D proporcionadas:

**Gris de muestra** muestra un valor de luminancia en la entrada **Posición** en una imagen de escala de grises y lo muestra como un valor **Flotante**.

**Sample Color** muestrea un valor RGBA en la entrada **Position** de una imagen de color y lo emite como un valor **Flotante4** donde los componentes R, G, B y A se asignan a los componentes X, Y, Z y W respectivamente.

![Nodos de Sampler](sampler-nodes.resources/image2016-1-12-14-45-43.png "Nodos de Sampler"){width="80%" zoomable="yes" align="center"}

<table style="border: 0">
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

Las coordenadas comienzan desde la esquina superior izquierda de una entrada y oscilan entre 0 y 1 horizontal y verticalmente.

Las posiciones fuera de este intervalo se controlan según el **modo de direccionamiento** seleccionado (véase a continuación).

</td>
<td width="30%" style="border: 0;" valign="top">

![Coordenadas de píxeles](sampler-nodes.resources/samplercoords.png "Coordenadas de píxeles")

</td>
</tr>
</table>

>[!NOTE]
>
> La entrada **Position** debe ser un valor Flotante2 en el que las coordenadas X e Y de la imagen se asignan a los componentes X e Y del valor respectivamente

## Parámetros

+++ Imagen de entrada

Permite seleccionar la entrada de nodo que se utilizará para el muestreo.

La lista se adapta dinámicamente a las entradas conectadas actualmente. Esto significa que las entradas se añaden a medida que se conectan las entradas de nodo.

La numeración de las entradas comienza en 0, de modo que una imagen conectada a la primera entrada del nodo aparece como *Imagen de entrada 0*.

+++

+++ Modo de filtrado

Permite definir cómo gestionar la interpolación cuando los píxeles de la imagen muestreada no se asignan exactamente a la imagen de salida, debido a las diferencias de resolución.

**Más cercano**\
El píxel se asignará al destino *tal cual* en la coordenada coincidente. Si el objetivo es de baja resolución, el píxel puede ignorarse por completo. Si el objetivo es de mayor resolución; se asignará a todos los píxeles que cubran su alcance. El resultado es *más nítido* y tendrá un aspecto ligeramente *suavizado*.

**Filtrado bilineal**\
Se aplica un proceso de filtrado a la imagen de origen para que sus píxeles se asignen a la resolución de destino de forma que *suavice* las transiciones entre píxeles. El resultado es *más suave* y se verá ligeramente *borroso*.

+++

+++ Modo de direccionamiento

Controla cómo se controlan los valores de posición fuera del intervalo `[0;1]`.

**Repetir**\
Realiza un bucle en el intervalo `[0;1]` a medida que aumenta el valor.\
Por ejemplo: 3,4 es 0,4, -1,7 es 0,3.

**Ajustar a Edge**\
Ajusta valores fuera del intervalo `[0;1]` a su límite más cercano.\
Por ejemplo: .3.4 es 1, -1.7 es 0.

+++
