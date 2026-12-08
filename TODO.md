---
source-git-commit: 47c41fe42fd87d402ccf62160887ac33a1d6395f
workflow-type: tm+mt
source-wordcount: '585'
ht-degree: 0%
---
# TODO


## General

### Herramientas

* [ Plantillas de ] para páginas de directorio + script para actualizar páginas según la jerarquía actual
* [ ] Actualizar las páginas de nodo existentes a una plantilla proporcionada

### Adiciones

* [ ] Leyenda de gráfico
* [ ] vínculos de tutorial (bucle While, ...)
* [ ] accesos directos: Añadir métodos abreviados de panel táctil para macOS
* [ ] puntos de entrada para la documentación de la API de Python en AdobeDocs
* [ Ejemplos de ] en la página &quot;Documentación emergente&quot;
* [ ] Problemas técnicos > La aplicación no se inicia: Instalar VC Redist manualmente en Windows
* [ Glosario de ]:
  * [ ] HDR.
  * [ ] Metálico / Metálico
  * [ ] HDR.
  * [ specular ]
  * [ Mapa de altura de ]
  * [ Opacidad de ]
  * [ ] Frustum
  * [ Espacio tangente ]
  * [ ] semilla / semilla aleatoria
  * [ FX-Map ]
  * [ procesador de píxeles ]
  * [ Ajuste preestablecido de ]
  * [ Rasterización de ]
* [ ] Actualizar AGENTS.md y aptitudes para administrar:
  * [ ] imágenes: centrar, ampliar o reducir
  * [ ] tablas: diseño automático/fijo, alineación de texto
* [ ] DESIGNER-12465: El parámetro `Refine level` es inerte cuando el mapa de altura está ausente o plano
* [ ] DESIGNER-12652: Guía de solución de problemas de rendimiento para el procesador OpenGL para los usuarios
* [ ] DESIGNER-1866: Funciones de asignación de tonos
* [ ] DESIGNER-1065: Añadir ejemplos + referencias a proyectos de muestra para Procesador de píxeles y FX-Maps

### Cambios

* [ ] Reestructurar [Trabajar con splines](help/learning-tutorials/workflows/working-with-path-and-splines/working-with-path-and-spline-tools.md) para dar prioridad a las splines
* [ ] Actualizar la página `values-in-compositing-graphs` para tener en cuenta los nuevos nodos de valor constante (y quitar la mención del esquema amarillo)
* [X] Actualizar elementos visuales de conectores de nodos en [legacy-in-substance-compositing-graphs.md](/help/compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md)
* [ ] Decida si desea repetir el gif del pin de navegación en las páginas [navigation-pin.md](help/interface/the-graph-view/graph-items/navigation-pin/navigation-pin.md) y [the-graph-view.md](help/interface/the-graph-view/the-graph-view.md) o mostrarlo solo en una de ellas.
  * [ ] Una vez hecho esto, quita el [gif antiguo](help/interface/the-graph-view/graph-items/navigation-pin/navigation-pin.resources/graph-pin_jumping.gif) de la página del Pin.
* [ ] Actualice la página [3d-scene-resource.md](help\resources\3d-scene-resource\3d-scene-resource.md) (archivos gif antiguos, escenas llamadas mallas, información obsoleta sobre el estado del UDIM de la escena)
* [ ] Actualice la página [working-with-sdf-functions.md](help\learning-tutorials\workflows\working-with-sdf-functions.md) en la sección &#39;The &#39;P&#39; input&#39;, donde el GIF ha cambiado y la descripción debe actualizarse en consecuencia
* [ ] En las páginas de referencia de nodos, actualice los elementos visuales del panel (no los nodos), no son mecánicamente obsoletos pero parecen muy obsoletos (especialmente Degradado y Niveles, por ejemplo)

### Correcciones

* [ ] Solucionar el tamaño de los iconos en [overview.md](help/getting-started/overview/overview.md)
* [ ] Corregir imagen rota en la página `BnW spots 2`
* [ ] Fijar vínculo para la primera imagen de ejemplo en páginas de nodo (p. ej. nuevos ruidos)
* [X] Confirme si se supone que la columna vacía debe estar al final de [manage-parameters.md](help/compositing-graphs/manage-parameters/manage-parameters.md)

### Investigar

* [ Componente ] Antes/Después


## Versión 16.1

### Rediseño de gráficos

* [X] Gráficos de composición
  * [X] nodos atómicos
  * [ ] Páginas relacionadas
* [ Gráficos de funciones ]:
  * [ ] nodos atómicos
  * [ ] Colores de categoría
* [ ] FX-Maps
* [X] Imágenes de la vista de gráfico
* [X] Elementos de gráficos
* Buscador de nodos [X]

### Centro de aprendizaje ( rama `learning`)

- [X] Entender qué bloquea la descarga de archivos SBS (Preguntado [aquí](https://adobe-3di.slack.com/archives/CMF1JGMLY/p1790005804708379))
- [X] Entiende cómo podemos probar páginas en vivo sin que sean públicas o se incluyan en las Condiciones de uso:
  - Página: Agregar `hold: true` a la materia principal
  - Ac: Agregar etiqueta `{hide-from-toc}` en elementos de índice
- [X] Explore las opciones de filtrado para la lista de ejemplos: ¿Microsite? ([Ejemplo](https://experienceleague.adobe.com/es/tools/campaign-error-codes))
  - Evaluar la existencia de una biblioteca en la aplicación
- [ ] Automatizar elemento de muestra de creación
  - [ ] Ingestar metadatos desde archivo (JSON, YAML, ...) —> Usar información de SBS (usar atributos de gráfico + metadatos si están presentes)
  - [ ] Rellenar la versión principal de SBS versión
    - [ ] Configurar y consultar referencia para SBS versión por versión de Designer
  - [X] miniatura en línea (haga clic para ampliar)
  - Marcador [X] `Beginner-friendly`
- [ ] Proporcionar a los autores de ejemplos SBS herramienta de validación
- [X] Mencione archivos de SBS descargables desde activos 3D (con suscripción activa)

#### Adiciones

* Página de destino de [X]

¿Micrositio para glosario?

### Importar `.ai` archivos

* [X] Agregar página de recursos `.ai`
* [X] Agregar página de recursos `.psd`
* Página [X] de actualización `bitmap-resource`
* Página [X] de actualización `vector-graphics`
* Página [X] de actualización `resources`

### Exportación de MaterialX

* [X] Agregar `export-materialx` página
* Página [X] de actualización `exporting-bitmaps`
* Página [X] de actualización `glossary`
* [X] Detalla el control de los espacios de color

### Otros

* [X] Actualizar `bitmap` página de nodo atómico para incluir nuevos parámetros
* [X] Actualizar la página `frame` con un nuevo modificador para omitir los marcos en la selección de recuadro
* [X] Agregar vínculos a contenido nuevo en la página `version-16-1`
* [X] Nueva opción en Preferencias para el color de marco aleatorio
* [ ] Actualizar `vector-editing-tools` elementos visuales de página con nuevas visualizaciones de interacción
* [X] Cambiar el nombre &quot;Trazador de ruta de GPU&quot; por &quot;rastreador de ruta de GPU&quot;
