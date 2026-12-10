---
title: Repetir rango de espejo
description: Designer > Gráficos de composición de Substance > Referencia de nodos para Substance > Biblioteca de nodos > Función SDF > Operador > Repetir rango de duplicación
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '248'
ht-degree: 1%
---

# Repetir rango de espejo

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icono de intervalo de duplicación de repetición](./3d-sdf-op-repeat-mirror.png "Intervalo de duplicación de repetición")

**En:** Función SDF > Operador

</td>
<td width="70%" style="border: 0;" valign="top">

## Descripción

Refleja y duplica una forma SDF un número indeterminado de veces con un espaciado regular en los ejes X, Y y Z positivos o negativos.<br>Cada vez que este operador repite una forma, también la refleja. Esto produce visualmente una alternancia entre la orientación original de la forma y una copia volteada.

</td>
</tr>
</table>

>[!INFO]
> 
> Para obtener más información sobre conceptos y flujos de trabajo que implican Funciones SDF, vaya a la página dedicada: [Trabajando con Funciones SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nombre | Descripción |
| :--- | :--- |
| **SDF** *Flotante* | Forma SDF de entrada. |
| **Cantidad +** *Entero3* | Cantidad de duplicaciones a lo largo de los ejes X, Y, Z positivos.<br><br><i>Valor predeterminado: (2, 0, 0)</i> |
| **Cantidad -** *Entero3* | Cantidad de duplicaciones a lo largo de los ejes X, Y, Z negativos.<br><br><i>Valor predeterminado: (2, 0, 0)</i> |
| **Espaciado</b> *Flotante3* | Espacio de mundo entre cada duplicado.<br><br>El espaciado se visualiza mediante un ayudante cúbico, cuyo tamaño es el espacio entre duplicados en las direcciones X, Y y Z. El espaciado comienza en la <b>posición de origen** y se incrementa simétricamente a partir de ella.<br><br><i>Valor predeterminado: (2, 2, 2)</i> |
| **Posición de origen** *Flotante3* | Define el centro de la forma SDF que se duplicará.<br><br>La posición de origen se visualiza mediante la posición central del ayudante cúbico.<br><br><i>Valor predeterminado: (0, 0, 0)</i> |
| **P** *Flotante3* | La posición espacial mundial transformada. Utilice esta entrada para aplicar transformaciones adicionales mediante los nodos <b>Desplazamiento P</b> y <b>Rotar P</b>.<br><br><i>Valor predeterminado: La posición espacial mundial sin transformar.</i> |
