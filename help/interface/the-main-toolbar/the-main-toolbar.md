---
helpx_url: "https://helpx.adobe.com/es/substance-3d-designer/interface/the-main-toolbar.html"
breadcrumb-title: ""
description: Obtenga más información sobre la barra de herramientas principal de Substance 3D Designer para acceder a herramientas y comandos comunes para el flujo de trabajo.
helpx_creative_field: ""
helpx_description: Designer > Interface > Main toolbar
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Barra de herramientas principal
user-guide-description: ""
user-guide-title: ""
source-git-commit: dc5c3de1463b822490c6c4270642b7f6fcbbafd3
workflow-type: tm+mt
source-wordcount: '876'
ht-degree: 3%
---

# La barra de herramientas principal

![interface-main-toolbar.png](the-main-toolbar.resources/interface-main-toolbar.png)

La barra de herramientas principal de Designer en la parte superior de la ventana principal tiene dos partes: menú principal y botones de acceso rápido. También se puede acceder a todas las funciones del botón de acceso rápido a través de los menús **Archivo** y **Editar**.

>[!NOTE]
>
> En *macOS*, el menú principal se mueve a la barra de menús de macOS.


## Botones de acceso rápido

| Icono | Acción | Descripción |
|:--|:--|:--|
| ![](the-main-toolbar.resources/newsubstance.png) | **Nuevo gráfico de Substance** | Abre la ventana [Nuevo gráfico](../../compositing-graphs/creating-compositing-gra/creating-a-substance-compositing-graph.md). |
| ![](the-main-toolbar.resources/open.png) | **Abrir** | Abra un [paquete de Substance (.SBS, .SBSAR, .SBSASM)](../../before-you-start/overview/overview.md) existente. |
| ![](the-main-toolbar.resources/saveall.png) | **Guardar todo** | Guarda todos los paquetes enumerados en el [Explorador](../../interface/the-explorer-window/the-explorer-window.md). |
| ![](the-main-toolbar.resources/undo.png) | **Deshacer** | Deshacer la última operación. |
| ![](the-main-toolbar.resources/redo.png) | **Rehacer** | Vuelva a hacer la última operación deshecha. |

## Archivo

| Acción | Descripción |
|:--|:--|
| **Nuevo** | Abre un menú secundario para crear un gráfico o un paquete. <ul><li><b>Nuevo gráfico de Substance:</b> Le presenta la ventana <a href="../../compositing-graphs/creating-compositing-gra/creating-a-substance-compositing-graph.md">Nuevo gráfico</a> que le permite configurar un nuevo gráfico de <a href="../../compositing-graphs/substance-compositing-graphs.md">Substance</a></li><li><b>Gráfico de funciones de nuevo Substance:</b> Crea un nuevo paquete con un <a href="../../function-graphs/function-graphs.md">gráfico de funciones</a></li><li><b>Vacío:</b> Crea un paquete vacío.</li></ul> |
| **Abrir** | Abra un [paquete de Substance (.SBS, .SBSAR, .SBSASM)](../../before-you-start/overview/overview.md) existente. |
| **Paquetes recientes** | Muestra una lista de los paquetes abiertos recientemente. Haga clic en una entrada para abrirla. |
| **Abrir los paquetes de la última sesión** | Abre todos los paquetes que estaban abiertos cuando se cerró o finalizó la última sesión. |
| **Guardar todo** | Guarda todos los paquetes abiertos, incluidos los paquetes cargados en segundo plano. |
| **Cerrar todo** | Cierra todos los paquetes abiertos. |
| **Recargar recursos** | Obliga a Designer a volver a cargar [todos los recursos, incluidos los mapas de bits y los datos del SVG](../../resources/importing-linking-and-new/importing-linking-and-new-resources.md). |
| **Salir** | Cierre Substance 3D Designer. |

## Editar

| Acción | Descripción |
|:--|:--|
| **Deshacer** | Deshacer última operación. |
| **Rehacer** | Rehacer la última operación deshecha. |
| **Preferencias** | Abre [Preferencias](../preferences-window/preferences-window.md). |

## Herramientas

| Acción | Descripción |
|:--|:--|
| **Cancelar la representación** | Detiene el funcionamiento actual del motor del Substance. Se puede utilizar para anular operaciones pesadas no deseadas. |
| **Motor de suspensión** | Suspende el motor del Substance. Esto puede acelerar la edición de complejos [gráficos de Substance](../../compositing-graphs/substance-compositing-graphs.md). |
| **Motor de conmutación** | Abre una ventana para seleccionar el motor de procesamiento. Las opciones incluyen:<ul><li><b>Motores GPU:</b> DirectX (Windows) / OpenGL (macOS, Linux).</li><li><b>Motores de CPU:</b> NEON (Apple Silicon) / SSE (Todos los demás)</li></ul> |
| **Substance Player** | Administrar la integración de Designer con Substance Player: <ul><li><b>Localizar Reproductor:</b> Informe a Designer de dónde está instalado el Reproductor.</li><li><b>Descargar el reproductor:</b> Abre la <a href="https://helpx.adobe.com/substance-3d-player/home.html"> página</a> de la documentación del Substance Player, donde se puede descargar el reproductor.</li></ul> |
| **Administrador de complementos** | Abre la ventana [Administrador de complementos](../../scripting/plugin-manager/plugin-manager.md), donde puede instalar, cargar y descargar [complementos de Python para Substance 3D Designer.](../../scripting/scripting.md) |


## Windows

| Acción | Descripción |
|:--|:--|
| **Nuevo Explorador** | Abre un nuevo conjunto acoplado del Explorador. Puede tener abiertos varios muelles del Explorador. |
| **Nuevo Vista 3D** | Abre un nuevo conjunto acoplado de Vista 3D. Puede tener varios muelles de Vista 3D abiertos. |
| **Nueva vista de biblioteca** | Abre un nuevo conjunto acoplado de biblioteca. Puede tener abiertos varios muelles de biblioteca. |
| **Editor de Python** | Abre el Editor de Python usado para [evaluar y crear scripts](../../scripting/scripting.md). |
| **Restablecer diseño** | Restablece el espacio de trabajo al diseño predeterminado. Todas las ventanas se reorganizarán y es posible que algunas ventanas se vuelvan a ocultar. Utilícelo en caso de problemas con el diseño del programa. |
| **Desmaximizar ventana** | Cuando cualquier panel está *maximizado*, esta opción lo desmaximiza y restaura el diseño tal y como estaba *antes* de que se maximizara la ventana |
| **Explorador** | Mostrar u ocultar el [Explorador](../the-explorer-window/the-explorer-window.md). |
| **Gráfico** | Mostrar u ocultar las [ventanas gráficas](../../interface/the-graph-view/the-graph-view.md). |
| **Parámetros** | Mostrar u ocultar las [propiedades](../properties/properties.md). |
| **Consola** | Mostrar u ocultar la ventana de consola. |
| **Vista 3D** | Mostrar u ocultar los [Vista 3D](../../interface/3d-view/3d-view.md). |
| **Administrador de dependencias** | Mostrar u ocultar el [Administrador de dependencias](../../interface/dependency-manager/dependency-manager.md). |
| **Vistas 2D** | Mostrar u ocultar el [vista 2D](../2d-view/2d-view.md). |
| **Biblioteca** | Mostrar u ocultar la [ventana de biblioteca.](../../interface/the-library/the-library.md) |
| **Barra de herramientas principal** | Mostrar u ocultar la barra de herramientas principal (solo botones de acceso rápido). |

>[!NOTE]
>
> Para obtener más información sobre la administración de paneles de Designer, su personalización y las funciones que mejoran el flujo de trabajo, visita la página [Personalización del espacio de trabajo](../../interface/customizing-your-wor/customizing-your-workspace.md)de esta documentación.

## Ayuda

| Acción | Descripción |
|:--|:--|
| **Tutorials** | Abre el sitio web [Substance 3D tutorials](https://substance3d.adobe.com/tutorials/) (anteriormente Substance Academy). |
| **Notas de la versión** | Abre una ventana con el registro de cambios de la última versión. |
| **Requisitos técnicos** | Muestra los requisitos técnicos para ejecutar la aplicación. |
| **Documentación** | Abre el explorador web predeterminado en [esta documentación](https://www.adobe.com/go/Substance-3D-doc-Designer_es). |
| **Documentación de scripts** | Abre el navegador web en los documentos locales de la API de Python. |
| **Foros** | Abre el explorador web en nuestro foro de la [Comunidad de asistencia técnica](https://forum.substance3d.com/) para ponerse en contacto con la comunidad y formular preguntas. |
| **Informar de un error** | Abra la ventana de informes de errores. |
| **Exportar registro** | Exporta los archivos de registro actuales a un archivo comprimido (.zip) para proporcionar asistencia técnica. |
| **Proporcionar comentarios** | Abre el explorador web en la página principal de la [Comunidad de asistencia técnica](https://www.adobe.com/go/Substance-3D-feedback-Designer_es) de Adobe. |
| **Recursos de Substance 3D** | Buscar [contenido 3D premium](https://substance3d.adobe.com/assets) para suscriptores (anteriormente Substance Source). |
| **Recursos de la comunidad de Substance 3D** | Permite examinar [recursos de la comunidad gratuitos](https://substance3d.adobe.com/community-assets/) (anteriormente, Substance share). |
| **Administrar mi cuenta** \* | Abre la página web de su cuenta de Adobe. |
| **Iniciar o cerrar sesión** \* | Permite iniciar o cerrar sesión en la cuenta de Adobe. |
| **Pantalla de inicio** | Muestra el cuadro de diálogo [Pantalla de inicio](../../interface/home-screen/home-screen.md). |
| **Novedades** | Muestra una pantalla que resalta las funciones añadidas a la última versión de Designer |
| **Pantalla de bienvenida** \* | Muestra una pantalla que guía a los nuevos usuarios por el propósito de Designer y su lugar en el [ecosistema de Substance 3D](https://helpx.adobe.com/es/substance-3d.html) |
| **Socios** | Permite acceder a las renuncias de responsabilidad y los avisos de integraciones de terceros de nuestros socios de Designer. |
| **Acerca de Substance 3D Designer** | Muestra información sobre la aplicación y sus componentes, como el número de versión. |

\*: Estas opciones solo están disponibles en la versión de Designer instalada mediante [Adobe Creative Cloud Desktop](https://creativecloud.adobe.com/en/apps/download/creative-cloud), que requiere una [suscripción a Substance 3D](https://www.adobe.com/es/creativecloud/plans.html?amp%3Bplan=individual#filter=3dar).
