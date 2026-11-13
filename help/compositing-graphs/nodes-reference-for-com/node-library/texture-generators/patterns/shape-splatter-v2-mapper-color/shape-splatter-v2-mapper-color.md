---
title: Color del asignador de salpicaduras de formas v2
description: Designer > Gráficos de composición de Substance > Referencia de nodos para gráficos de composición de Substance > Biblioteca de nodos > Generador > Patrón > Color del asignador de salpicaduras de formas v2
source-git-commit: c3acf6cdb931126827d2a35dec1135800788ed81
workflow-type: tm+mt
source-wordcount: '1948'
ht-degree: 0%
---

# Color del asignador de salpicaduras de formas v2

<table>
<tr style="border: 0;">
<td width="33.33%" style="border: 0;" valign="top">

![Icono de color del asignador de salpicaduras de formas v2](shape-splatter-v2-mapper-color.resources/shape-splatter-v2-mapper-color.png "Color del asignador de salpicaduras de formas v2")

<b>En:</b> Generador > Patrón

</td>
<td width="100.00%" style="border: 0;" valign="top">

## Descripción

Asigna imágenes de color en formas generadas y dispersas mediante el nodo [Shape splatter v2](../shape-splatter-v2/shape-splatter-v2.md) , utilizando los datos adicionales proporcionados por el nodo.<br><br>Las imágenes se proporcionan como entradas de patrones independientes o se empaquetan en un atlas de cuadrícula, y se pueden aplicar a las formas mediante la asignación UV, la proyección triplanar o la asignación personalizada.<br><br>Las formas se pueden teñir y sus colores se pueden ajustar de manera uniforme o aleatoria por forma.

Consulte también [Escala de grises del asignador de salpicaduras de formas v2](../shape-splatter-v2-mapper-grayscale/shape-splatter-v2-mapper-grayscale.md).

</td>
</tr>
</table>

>[!INFO]
>
> Este nodo requiere datos de entrada generados por el nodo [Shape splatter v2](../shape-splatter-v2/shape-splatter-v2.md).
> 
> Otros nodos de la familia Shape splatter v2:
> * [Salpicadura de forma v2 para enmascarar](../shape-splatter-v2-to-mask/shape-splatter-v2-to-mask.md)
>
> Los nodos [color de Atlas de cuadrícula](../grid-atlas-color/grid-atlas-color.md) te permiten empaquetar imágenes en un atlas de tamaño personalizado, hasta 16 patrones en celdas de 4*4.

>[!TIP]
> 
> La muestra de material [**&#39;Rusty bolt&#39;**](../../../../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/working-with-sdf-functions.md#material-sample) está disponible para comenzar con los nodos Shape splatter v2.
> 
> Para obtener más información sobre conceptos y flujos de trabajo que implican Funciones SDF, vaya a la página dedicada: [Trabajando con Funciones SDF](../../../../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/working-with-sdf-functions.md)

<a name="inputs"></a>

## Entradas

|                                 |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
|:--------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <b>Entrada de Atlas de cuadrícula</b> *Color* | Imagen en color de motivos agrupados en un diseño de cuadrícula.<br><br>El tamaño de cuadrícula debe coincidir con el que usa el nodo [Shape splatter v2](../shape-splatter-v2/shape-splatter-v2.md).<br><br>Usa el nodo [Atlas de cuadrícula color](../grid-atlas-color/grid-atlas-color.md) para empaquetar patrones independientes en un atlas de cuadrícula. |
| <b>Entrada de patrón 1</b> *Color* | La imagen de color para el patrón #1 que está asignado a las formas.<br><br><i>Sugerencia:</i> Utilice una resolución cercana al tamaño máximo que puede tener el patrón cuando está disperso. |
| <b>Entrada de patrón 2</b> *Color* | La imagen de color para el patrón #2 que está asignado a las formas.<br><br><i>Sugerencia:</i> Utilice una resolución cercana al tamaño máximo que puede tener el patrón cuando está disperso. |
| <b>Entrada de patrón 3</b> *Color* | Imagen de color para el patrón #3 que está asignado a las formas.<br><br><i>Sugerencia:</i> Utilice una resolución que esté cerca del tamaño máximo que puede tener el patrón cuando está disperso. |
| <b>Entrada de patrón 4</b> *Color* | La imagen de color para el patrón #4 que está asignado a las formas.<br><br><i>Sugerencia:</i> Utilice una resolución cercana al tamaño máximo que puede tener el patrón cuando está disperso. |
| <b>Entrada de patrón 5</b> *Color* | La imagen de color para el patrón #5 que está asignado a las formas.<br><br><i>Sugerencia:</i> Utilice una resolución cercana al tamaño máximo que puede tener el patrón cuando está disperso. |
| <b>Entrada de patrón 6</b> *Color* | La imagen de color para el patrón #6 que está asignado a las formas.<br><br><i>Sugerencia:</i> Utilice una resolución cercana al tamaño máximo que puede tener el patrón cuando está disperso. |
| <b>Entrada de patrón 7</b> *Color* | La imagen de color para el patrón #7 que está asignado a las formas.<br><br><i>Sugerencia:</i> Utilice una resolución cercana al tamaño máximo que puede tener el patrón cuando está disperso. |
| <b>Entrada de patrón 8</b> *Color* | La imagen de color para el patrón #8 que está asignado a las formas.<br><br><i>Sugerencia:</i> Utilice una resolución cercana al tamaño máximo que puede tener el patrón cuando está disperso. |
| <b>Entrada en segundo plano</b> *Color* | La imagen de color utilizada como fondo para las formas asignadas. |
| <b>Entrada de color</b> *Color* | Imagen en color utilizada para teñir las formas asignadas según su posición de pivote.<br><br>Use el parámetro <b>Opacidad de entrada de color</b> para ajustar la intensidad de la contribución de estos colores al color de las formas. |
| <b>Normal</b> *Color* | Las normales calculadas para las formas dispersas, enmascaradas según la fusión con el height de fondo.<br><br> Si el <b>tipo de forma</b> es &#39;Atlas de cuadrícula&#39;, las normales proporcionadas a la entrada <b>normal de Atlas de cuadrícula</b> se utilizan directamente. |
| <b>Splatter UVW</b> *Color* | <b>R</b> - Componente U de las UV de las formas.<br><b>G</b> - Componente V de las UV de las formas.<br><b>B</b> - height de las formas. (W)<br><b>A</b> - Datos empaquetados:<br> - <i>Parte entera:</i> El identificador único de las formas. (Id.)<br> - <i>Parte fraccional:</i> Depende del <b>tipo de forma</b>: Id. de material si SDF/primitivo, id. de patrón* si entrada/atlas de cuadrícula de patrón.<br><br><b>*:</b> El id. de patrón es el índice de la forma en la lista/atlas. |
| <b>Datos de salpicaduras 1</b> *Color* | <b>R</b> - Componente X de la posición en la superficie de la forma, en el espacio de objetos.<br><b>G</b> - Componente Y de la posición en la superficie de la forma, en el espacio de objetos.<br><b>B</b> - Componente Z de la posición en la superficie de la forma, en el espacio de objetos.<br><b>A</b> - Datos empaquetados:<br> - <i>Componente entero:</i> Componente U de las coordenadas UV para los datos de las formas en las salidas de datos 2/3.<br> - <i>Parte fraccional:</i> componente V de las coordenadas UV para los datos de las formas en las salidas de datos 2/3.<br> - <i>Firmar:</i> Máscara binaria para la fusión de las formas con el height de fondo. |
| <b>Datos de salpicaduras 2</b> *Color* | <b>R</b> - Componente X de la rotación 3D de las formas.<br><b>G</b> - Componente Y de la rotación 3D de las formas.<br><b>B</b> - Componente Z de la rotación 3D de las formas.<br><b>A</b> - Rotación de las formas en torno a su normal.<br><br>Todas las rotaciones se definen en número de vueltas. |
| <b>Datos de salpicaduras 3</b> *Color* | <b>R</b> - Componente X de la posición de las formas.<br><b>G</b> - Componente Y de la posición de las formas.<br><b>B</b> - Desplazamiento de las formas a lo largo de su posición normal.<br><b>A</b> - Datos empaquetados:<br> - <i>Parte entera:</i> El identificador de la forma.<br> - <i>Parte fraccional:</i>El índice del patrón de las formas en su atlas de origen. (Si se utiliza un tipo de patrón de atlas de cuadrícula) |
| <b>Datos de salpicaduras 4</b> *Color* | <i>Píxel 1</i><br><b>R</b> - Tamaño X de las imágenes de salida de datos 2/3.<br><b>G</b> - Tamaño Y de las imágenes de salida de datos 2/3.<br><b>B</b> - Tamaño X de la imagen de salida de datos 4.<br><b>A</b> - Tamaño Y de la imagen de salida de datos 4.<br><br><i>Píxel 2</i><br><b>R</b>: el tipo de forma. (E.g. Cubo, cilindro, ...)<br><b>G</b> - Datos empaquetados:<br> - <i>Valor absoluto:</i> Número de entrada del patrón.<br> - <i>Firmar:</i> Formato normal del mapa de normales de salida. (Positivo: DirectX / Negativo: OpenGL)<br><b>B</b>: tamaño X del atlas de cuadrícula. (Es decir, la cantidad de columnas)<br><b>A</b>: tamaño Y del atlas de cuadrícula. (Es decir, la cantidad de filas) |

<a name="outputs"></a>

## Salidas

|               |                     |
|:--------------|:--------------------|
| <b>Salida</b> | Las formas coloreadas. |

<a name="parameters"></a>

## Parámetros

|                                            |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
|:-------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <b>Modo de proyección</b> *Entero* | Método para proyectar las imágenes de entrada en las formas:<br><br>- <b>UV de salpicaduras:</b> Utilice las UV proporcionadas por el nodo &#39;Shape splatter v2&#39;.<br>- <b>Triplanar:</b> Utilice la proyección triplanar para asignar las imágenes en los ejes locales XYZ de las formas.<br>- <b>Función personalizada:</b> Cree un gráfico de funciones para definir la asignación de las imágenes a las formas. |
| <b>Función personalizada</b> *Flotante4* | Especifica el color RGBA por píxel de las formas como Flotante4.<br><br>Están disponibles las siguientes variables:<br>- <code>shape.position.os</code> (Flotante3) Posición de la superficie de la forma en el espacio de objetos.<br>- <code>shape.position.ws</code> (Flotante3) Posición de la superficie de forma en el espacio de entorno*.<br>- <code>shape.normal.os</code> (Flotante3) Valores normales de la superficie de la forma en el espacio de objetos.<br> - <code>shape.normal.ws</code> (Flotante3) Valores normales de la superficie de forma en el espacio de entorno*.<br>- <code>shape.id</code> (Flotante) El identificador único de la forma.<br>- <code>material.id</code> (Flotante) Identificador de material de la superficie de forma, definido por el nodo &#39;Shape splatter v2&#39;.<br><br>*: El espacio de mundo de la forma se centra en su giro y no tiene en cuenta el height de la forma. Esto significa que la única diferencia con el espacio del objeto es la orientación.<br><br>Si se necesita muestrear las entradas del nodo &#39;Shape splatter v2 mapper color&#39;, se pueden usar estas ranuras de entrada de nodo <b>Sample color</b>:<br>- 0: Atlas de cuadrícula<br>-1-8: Entrada de patrón 1-8 |
| <b>Es mapa de normales</b> *Booleano* | Especifica si las imágenes proporcionadas a la <b>entrada de Atlas de cuadrícula</b> o a la <b>entrada de patrón #</b> son mapas de normales.<br><br>Esto es necesario para habilitar el procesamiento necesario para controlar correctamente los vectores normales y aplicarlos a las formas. |
| <b>Introducir formato normal</b> *Entero* | El formato de los mapas de normales proporcionados a la <b>entrada de Atlas de cuadrícula</b> o a la <b>entrada de patrón #</b>.<br><br>Invierte eficazmente el canal verde.<br><br>- <b>DirectX:</b> El eje Y señala hacia arriba.<br>- <b>OpenGL:</b> El eje Y señala hacia abajo. |
| <b>Contraste de fusión</b> *Flotante* | La nitidez de las transiciones entre las proyecciones planas, donde 1 significa que no hay degradado de transición. |
| <b>Proyección de imágenes</b> *Entero* | Cantidad de imágenes <b>Pattern input #</b> distribuidas en las proyecciones planas que contribuyen a la asignación triplanar.<br><br>Para cubrir todos los lados de una forma, se realiza una proyección plana frontal (+) y posterior (-) en cada eje, con un total de 6 proyecciones.<br><br>- <b>1 imagen:</b> La entrada de patrón 1 se usa para todas las proyecciones planas.<br>- <b>3 imágenes:</b> Se usa una entrada de patrón independiente para la proyección +/- de cada eje.<br>- <b>6 imágenes:</b> Cada proyección usa una entrada de patrón independiente.<br>- <b>1 imagen por material ID:</b> entrada por ID de material, donde cada imagen se utiliza para todas las proyecciones planas. |
| <b>Centro de proyección</b> *Flotante3* | Desplaza la proyección triplanar por eje, en el espacio del objeto.<br><br>El desplazamiento se aplica a <i>todo el espacio de proyección</i>, por lo que un desplazamiento en un eje afectará a la posición de las texturas proyectadas en los <i>otros dos</i> ejes. |
| <b>Escala de proyección</b> *Flotante* | Ajusta la escala de las texturas proyectadas en <i>todos los ejes</i>, según el factor especificado. |
| <b>Modo de selección de entrada</b> *Entero* | El método para seleccionar las imágenes de entrada que se deben asignar a las formas.<br><br>El <b>tipo de forma</b> seleccionado en el nodo de origen &#39;Shape splatter v2&#39; cambia la forma de asignar imágenes a las formas:<br><br>- <b>Atlas de cuadrícula</b> significa que las imágenes se obtienen en la &#39;entrada de Atlas de cuadrícula&#39; mediante índices de cuadrícula coincidentes (ambos atlas deben usar el mismo tamaño de cuadrícula)<br>- <b>Entrada de patrón</b> significa que las imágenes se obtienen en las entradas de &#39;Entrada de patrón #&#39; mediante índices coincidentes.<br>- <b>Otros tipos de formas:</b> imágenes se asignan haciendo coincidir los índices con el material de la forma ID.<br><br>Los métodos disponibles para seleccionar los índices son:<br>- <b>De datos de salpicaduras:</b> Coincidir los índices de las imágenes de &#39;Entrada de patrón #&#39; o &#39;Entrada de Atlas de cuadrícula&#39; con los índices de las formas asignadas por el nodo &#39;Salpicadura de forma v2&#39;.<br>- <b>Manual:</b> Usar el índice especificado por el parámetro &#39;Índice de imagen&#39;.<br>- <b>Aleatorio:</b> Usar un índice aleatorio en el rango especificado parámetro de rango de om&#39;. |
| <b>Número de entrada de patrón</b> *Entero* | Cantidad de imágenes de entrada <b>Pattern input #</b> que se deben asignar a las formas. |
| <b>Índice de imagen</b> *Entero* | Índice del patrón de entrada de <b>Patrón de entrada #</b> o <b>entrada de Atlas de cuadrícula</b> que se debe asignar a las formas. |
| <b>Intervalo aleatorio</b> *Entero2* | Intervalo de índices de <b>entrada de patrón #</b> o <b>entrada de Atlas de cuadrícula</b> en los que el patrón se debe seleccionar aleatoriamente para asignarlo a las formas. |
| <b>Ajuste de HSL</b> *Flotante3* | Un desplazamiento aplicado uniformemente al tono, la saturación y la luminancia (HSL) de todas las formas. |
| <b>HSL aleatorio</b> *Flotante3* | Desplazamiento aleatorio positivo o negativo aplicado al tono, la saturación y la luminancia (HSL) de las formas, hasta los valores especificados. |
| <b>Opacidad de entrada de color</b> *Flotante* | Intensidad de la contribución de <b>Color input</b> a los colores de las formas, según el <b>modo de fusión de entrada de color</b> seleccionado. |
| <b>Modo de fusión de entrada de color</b> *Entero* | Operación de fusión de color utilizada para combinar las imágenes de primer plano y de fondo.<br><br>Estas operaciones son idénticas a sus equivalentes en el nodo <b>Fusión</b>.<br><br>Modos disponibles:<br>- <b>Copiar</b><br>- <b>Agregar (sobreexposición lineal)</b><br>- <b>Restar</b><br>- <b>Multiplicar</b><br>- <b>Superposición</b> |
| <b>Ángulo normal aleatorio</b> *Flotante* | Un vector de dirección se genera desde el origen del vector normal hasta un punto aleatorio en la base de un cono alrededor del vector normal, a continuación, el vector normal se fusiona con ese vector de dirección aleatoria.<br><br>Este parámetro ajusta el <i>ángulo del cono</i>, donde 1 es un hemisferio y 0 significa que el vector de dirección es igual al vector normal. |
| <b>Modo de segmentación</b> *Entero* | Ejes a lo largo de los cuales se debe repetir la textura:<br> - <b>Sin mosaico</b><br> - <b>Mosaico horizontal</b><br> - <b>Mosaico vertical</b><br> - <b>Mosaico H y V</b>: Mosaico combinado horizontal y vertical. |
| <b>Mosaico UV</b> *Flotante* | Ajusta el mosaico global de las imágenes asignadas a las formas<br><br>Los valores más altos dan como resultado más repeticiones. |
| <b>Escala de UV</b> *Flotante2* | Ajusta el mosaico de las imágenes asignadas a las formas según el factor especificado, con controles independientes para la escala U y V. Los valores más altos producen más repeticiones. |
| <b>Desplazamiento de UV</b> *Flotante2* | Aplica un desplazamiento a la asignación de imágenes entre las formas, lo que permite un ajuste preciso de la posición de las imágenes en las formas.<br><br>Este desplazamiento se agrega al <b>desplazamiento aleatorio</b>, si lo hay. |
| <b>Desplazamiento aleatorio</b> *Flotante* | Aplica una cantidad aleatoria de desplazamiento positivo o negativo <i>por forma</i> a la asignación de imágenes entre las formas, hasta el valor especificado.<br><br>Este desplazamiento se agrega al <b>Desplazamiento de UV</b>, si lo hay. |

## Ejemplos

<table style="margin-top: 32px; margin-bottom: 32px; border: none">
    <tr style="border: 0; background: transparent">
        <td style="width: 33%; border: 0; background: transparent">
            <img src="./shape-splatter-v2-mapper-color.resources/shape-splatter-v2-mapper-color-triplanar-02.gif" /><br><i>Asignación triplanar</i>
        </td>
        <td style="width: 33%; border: 0; background: transparent">
            <img src="./shape-splatter-v2-mapper-color.resources/shape-splatter-v2-mapper-color-normal.gif" /><br><i>Asignación normal</i>
        </td>
        <td style="width: 33%; border: 0; background: transparent">
            <img src="./shape-splatter-v2-mapper-color.resources/shape-splatter-v2-mapper-color-matID-02.jpg" /><br><i>Asignación por ID de material de formas SDF</i>
        </td>
    </tr>
    <tr style="border: 0; background: transparent">
        <td style="width: 33%; border: 0; background: transparent">
            <img src="./shape-splatter-v2-mapper-color.resources/shape-splatter-v2-mapper-color-tiling.gif" /><br><i>Ajuste de segmentación con asignación triplanar</i>
        </td>
        <td style="width: 33%; border: 0; background: transparent">
            <img src="./shape-splatter-v2-mapper-color.resources/shape-splatter-v2-mapper-color-matID-01.jpg" /><br><i>Asignación por id. de material desde forma de cilindro</i>
        </td>
        <td style="width: 33%; border: 0; background: transparent">
            <img src="./shape-splatter-v2-mapper-color.resources/shape-splatter-v2-mapper-color-graph.png" /><br><i>Nodo en contexto de un gráfico</i>" /&gt;
        </td>
    </tr>
</table>

