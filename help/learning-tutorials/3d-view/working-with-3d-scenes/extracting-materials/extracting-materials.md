---
helpx_url: "https://helpx.adobe.com/substance-3d-designer/working-with-3d-scenes/extracting-materials-values-and-textures.html"
breadcrumb-title: ""
description: Extrae propiedades de materiales de escenas 3D para utilizarlas en gráficos de Substance en los flujos de trabajo de creación de materiales.
helpx_creative_field: ""
helpx_description: Designer > Working with 3D scenes > Extracting materials values and textures
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Extracción de valores y texturas de materiales
user-guide-description: ""
user-guide-title: ""
source-git-commit: 690c13636931baf27895640648dd4a90b10c5d08
workflow-type: tm+mt
source-wordcount: '853'
ht-degree: 0%
---

# Extracción de valores y texturas de materiales

Las propiedades de los materiales se pueden extraer para utilizarlas en Substance gráficos.

## Nuevo gráfico a partir de texturas

La acción &quot;Crear gráfica a partir de entradas de textura&quot; crea una nueva gráfica de Substance con todas las texturas utilizadas por un material

Al utilizar esta acción, ocurren algunas cosas:

* En la ubicación seleccionada se crea un gráfico de Substance con el nombre del material.
* Se crea un [recurso de mapa de bits](../../../../resources/bitmap-resource/bitmap-resource.md) para cada textura utilizada por el material y se coloca en una carpeta con el nombre del material, en una carpeta &quot;Resources&quot;.
* En el gráfico, se crean [nodos Bitmap](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md) para cada uno de estos recursos de mapa de bits y se conectan automáticamente a los nodos [Output](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md) configurados después de las propiedades de material mediante texturas.
* Si se usa cada canal de una misma textura para controlar diferentes propiedades de materiales (la técnica se denomina [empaquetado de canal](../../../essentials/glossary/glossary.md#channel-packing)), se agregan automáticamente [nodos de conversión en escala de grises](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/grayscale-conversion/grayscale-conversion.md) para seleccionar los canales apropiados.
* El gráfico se conecta automáticamente al material y su aspecto no debe cambiar hasta que no realice modificaciones en el gráfico.

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![Crear gráfico a partir de entradas de textura - Acción en la ventana gráfica de &#39;Vista 3D&#39;](extracting-materials-values-and-textures.resources/createGraphFromTexturesActionViewport.png "Crear gráfico a partir de entradas de textura - Acción en la ventana gráfica de &#39;Vista 3D&#39;"){zoomable="yes"}

*Acción en el puerto de visualización de Vista 3D*

</td>
<td style="border: 0;" valign="top">

![Crear gráfico a partir de entradas de textura - Acción en el menú &#39;Materiales&#39;](extracting-materials-values-and-textures.resources/createGraphFromTexturesActionMaterials.png "Crear gráfico a partir de entradas de textura - Acción en el menú &#39;Materiales&#39;"){zoomable="yes"}

*Acción en el menú Materiales*

</td>
<td style="border: 0;" valign="top">

![Crear gráfico a partir de entradas de textura - Acción en el conjunto acoplado &#39;Propiedades&#39;](extracting-materials-values-and-textures.resources/createGraphFromTexturesActionProps.png "Crear gráfico a partir de entradas de textura - Acción en el conjunto acoplado &#39;Propiedades&#39;"){zoomable="yes"}

*Acción en el conjunto acoplado de propiedades*

</td>
</tr>
</table>

![Resultado de la creación de gráficas a partir de texturas de materiales](extracting-materials-values-and-textures.resources/createGraphFromTexturesResult.png "Resultado de la creación de gráficas a partir de texturas de materiales"){zoomable="yes"}

*Resultado de la creación de gráficos a partir de texturas de materiales*

+++Demostración
![Crear gráfico a partir de entradas de textura - Demostración](extracting-materials-values-and-textures.resources/createGraphFromTextures.gif "Crear gráfico a partir de entradas de textura - Demostración"){zoomable="yes"}



+++

>[!TIP]
>
> Puedes acceder a la acción de forma rápida y directa en la ventana gráfica de Vista 3D, colocando el cursor sobre el objeto y presionando <b>Mayús+LMB</b> para seleccionarlo. a continuación, haga clic en RMB para acceder a un menú contextual que aloje la acción.

>[!NOTE]
>
> Para formatos que usan *texturas incrustadas* (p. ej.: USDZ), las texturas deben extraerse y copiarse en el disco. Esto da como resultado un paso adicional para seleccionar la ubicación en la que se deben extraer las texturas.

## Extraer textura

La acción &quot;Extraer textura a gráfica&quot; crea un nuevo nodo de mapa de bits en una gráfica existente para una textura utilizada por un material.

Al utilizar esta acción, ocurren algunas cosas:

* Se crea un [recurso de mapa de bits](../../../../resources/bitmap-resource/bitmap-resource.md) para la textura utilizada por el material y se coloca en una carpeta con el nombre del material, bajo una carpeta &quot;Resources&quot;.
* En el gráfico seleccionado, se crea un nodo [Bitmap](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md) para ese recurso de mapa de bits y se conecta automáticamente a un nodo [Output](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md) configurado después de la propiedad de material mediante esas texturas.

Si ya existe una salida configurada para la propiedad de material ** en el gráfico, *no se crean nodos* y solo se crea el recurso de mapa de bits.

Por ejemplo: Si se extrae una textura para la propiedad &quot;Color base&quot; a una gráfica que ya alberga un nodo de salida configurado para &quot;Color base&quot;, no se creará ningún nodo en la gráfica.

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![Extraer textura a gráfico - Acción en el muelle Propiedades](extracting-materials-values-and-textures.resources/extractTextureAction.png "Extraer textura a gráfico - Acción en el muelle Propiedades"){zoomable="yes"}

Acción para la propiedad de material en el conjunto acoplado Propiedades

</td>
<td style="border: 0;" valign="top">

![Extraer textura a gráfico: cuadro de diálogo &#39;Seleccionar gráfico de destino&#39;](extracting-materials-values-and-textures.resources/extractTextureSelectGraph.png "Extraer textura a gráfico: cuadro de diálogo &#39;Seleccionar gráfico de destino&#39;"){zoomable="yes"}

Cuadro de diálogo &quot;Seleccionar gráfico de destino&quot;

</td>
<td style="border: 0;" valign="top">



</td>
</tr>
</table>

![Resultado de la extracción de la textura](extracting-materials-values-and-textures.resources/extractTextureResult.png "Resultado de la extracción de la textura"){zoomable="yes"}

Resultado de la extracción de la textura

+++Demostración
![Extraer textura a gráfico - Demostración](extracting-materials-values-and-textures.resources/extractTextureToGraph.gif "Extraer textura a gráfico - Demostración"){zoomable="yes"}



+++

La acción &quot;Extraer textura como recurso&quot; solo crea un recurso de mapa de bits para la textura utilizada por el material y lo coloca en una carpeta con el nombre del material, en una carpeta &quot;Recursos&quot;.

>[!NOTE]
>
> Para formatos que usan *texturas incrustadas* (p. ej.: USDZ), la textura debe extraerse y copiarse en el disco. Esto da como resultado un paso adicional para seleccionar la ubicación en la que se debe extraer la textura.

## Extraer valor

La acción &quot;Extraer valor a gráfico&quot; crea un nuevo nodo [Procesador de valor](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/value-processor/value-processor.md) en un gráfico existente para un valor de propiedad de material.

Al utilizar esta acción, ocurren algunas cosas:

* En el gráfico seleccionado, se crea un nodo [Procesador de valor](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/value-processor/value-processor.md) para ese valor de propiedad y se conecta automáticamente a un nodo [Salida](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md) configurado después de esa propiedad de material.
* En el [gráfico de funciones del Substance](../../../../function-graphs/function-graphs.md) del nodo de Procesador de valor, se crea un [nodo constante](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/constant-nodes/constant-nodes.md) que coincide con el tipo de valor, establecido en el valor extraído como se establece en el resultado del gráfico.

Si ya existe una salida configurada para la propiedad de material ** en el gráfico, *no se crean nodos*.

Por ejemplo: Si se extrae un valor para la propiedad &quot;Nivel de anisotropía&quot; a un gráfico que ya alberga un nodo de salida configurado para &quot;Nivel de anisotropía&quot;, no se creará ningún nodo en el gráfico.

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![Extraer valor al gráfico - Acción en el muelle Propiedades](extracting-materials-values-and-textures.resources/extractValueAction.png "Extraer valor al gráfico - Acción en el muelle Propiedades"){zoomable="yes"}

Acción para la propiedad de material en el conjunto acoplado Propiedades

</td>
<td style="border: 0;" valign="top">

![Extraer valor al gráfico: cuadro de diálogo &#39;Seleccionar gráfico de destino&#39;](extracting-materials-values-and-textures.resources/extractValueSelectGraph.png "Extraer valor al gráfico: cuadro de diálogo &#39;Seleccionar gráfico de destino&#39;"){zoomable="yes"}

Cuadro de diálogo &quot;Seleccionar gráfico de destino&quot;

</td>
<td style="border: 0;" valign="top">

![Extraer valor a gráfico: nodo constante en la función del nodo de Procesador de valor](extracting-materials-values-and-textures.resources/extractValueResult2.png "Extraer valor a gráfico: nodo constante en la función del nodo de Procesador de valor"){zoomable="yes"}

Nodo constante en la función del nodo de Procesador de valor

</td>
</tr>
</table>

![Resultado de la extracción del valor](extracting-materials-values-and-textures.resources/extractValueResult.png "Resultado de la extracción del valor"){zoomable="yes"}

Resultado de la extracción del valor

+++Demostración
![Extraer valor al gráfico - Demostración](extracting-materials-values-and-textures.resources/extractValueToGraph.gif "Extraer valor al gráfico - Demostración"){zoomable="yes"}



+++
