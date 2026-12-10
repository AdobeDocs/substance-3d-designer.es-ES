---
title: Roca
description: Designer > Gráficos de composición de Substance > Referencia de nodos para Substance de composición > Biblioteca de nodos > Función SDF > Primitiva > Roca
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '179'
ht-degree: 2%
---

# Roca

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icono de roca](./3d-sdf-rock.png "Roca")

**En:** Función SDF > Primitiva

</td>
<td width="70%" style="border: 0;" valign="top">

## Descripción

Una Función SDF para una forma de roca paramétrica y aleatoria, construida con Funciones SDF.

</td>
</tr>
</table>

>[!INFO]
> 
> Para obtener más información sobre conceptos y flujos de trabajo que implican Funciones SDF, vaya a la página dedicada: [Trabajando con Funciones SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nombre | Descripción |
| :--- | :--- |
| <b>Máx. facetas</b> *Entero* | Número máximo de facetas de la roca (hasta 32).<br><br><i>Valor predeterminado: 8</i> |
| **Smoothness** *Flotante* | El radio de los arcos redondeados aplicados a los bordes de la roca.<br><br><i>Valor predeterminado: 0</i> |
| **Aleatoriedad** *Flotante* | Variación de la orientación de las caras y la distancia al centro.<br>Como resultado, los valores mayores dan como resultado una roca más pequeña.<br><br><i>Valor predeterminado: 0</i> |
| **Raíz** *Flotante* | Raíz para el parámetro <b>Randomness</b>.<br><br><i>Predeterminado: 0</i> |
| **Escala** *Flotante* | Escala global de la forma de la roca.<br>Aplicado después de <b>Aleatoriedad</b> y antes del <b>Smoothness</b>.<br><br><i>Valor predeterminado: 0,5</i> |
| **Posición central** *Flotante* | Posición espacial mundial del pivote de la roca.<br><br><i>Predeterminado: (0, 0, 0,5)</i> |
| **P** *Flotante3* | La posición espacial mundial transformada. Utilice esta entrada para aplicar transformaciones adicionales mediante los nodos <b>Desplazamiento P</b> y <b>Rotar P</b>.<br><i>Valor predeterminado: La posición espacial mundial sin transformar.</i> |
