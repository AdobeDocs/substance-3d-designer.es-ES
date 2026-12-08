---
title: Intersección suave
description: Designer > Gráficos de composición de Substance > Referencia de nodos para Substance de composición > Biblioteca de nodos > Función SDF > Operador > Suavizado de intersección
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '116'
ht-degree: 3%
---

# Intersección suave

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Icono de intersección suave](./3d-sdf-op-intersection-smooth.png "Intersección suave")

**En:** Función SDF > Operador

</td>
<td width="70%" style="border: 0;" valign="top">

## Descripción

Devuelve el volumen común a dos formas SDF, de hecho el volumen creado donde se superponen dos formas, con suavizado ajustable de los bordes de su intersección.

</td>
</tr>
</table>

>[!INFO]
> 
> Para obtener más información sobre conceptos y flujos de trabajo que implican Funciones SDF, vaya a la página dedicada: [Trabajando con Funciones SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nombre | Descripción |
| :--- | :--- |
| **SDF 1** *Flotante* | La primera forma de SDF. |
| **SDF 2** *Flotante* | La segunda forma SDF. |
| **Smoothness** *Flotante* | El smoothness de los bordes en la intersección de las dos formas SDF.<br><br><i>Nota:</i> bordes duros pueden aparecer donde se cruzan los radios de suavizado.<br><br><i>Valor predeterminado: 0</i> |
