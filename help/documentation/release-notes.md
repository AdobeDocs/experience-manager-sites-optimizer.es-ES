---
title: Notas de la versión
description: Obtenga información sobre las últimas funciones, mejoras y correcciones de errores en Adobe Experience Manager Sites Optimizer.
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 82dab18ce2ef5c3886ef134ad93f639a9c99c9ae
workflow-type: tm+mt
source-wordcount: '6715'
ht-degree: 1%
---

# Notas de la versión

Esta página documenta las últimas actualizaciones, nuevas funciones y mejoras de Adobe Experience Manager Sites Optimizer.

Las características marcadas **(acceso anticipado)** están disponibles bajo petición; póngase en contacto con el equipo de su cuenta o con el ingeniero de éxito del cliente para habilitarlas en su organización.

## Del 7 al 9 de diciembre de 2026 {#december-7-9-2026}

### Mejoras

- **Clasificación de problema de accesibilidad**: identifique los resultados de las prácticas recomendadas y los problemas que requieren revisión manual cuando los resultados están disponibles, con etiquetas coherentes en los detalles, informes y exportaciones del problema.
- **Detalles de validación de etiquetas ARIA**: antes de la implementación, vea cuándo se comprobaron las etiquetas propuestas en el sitio sin cambiarlas, en lugar de hacerlo en una copia.
- **Cobertura de tráfico de agente personal (acceso anticipado)**: revise el tráfico de agente Claude cuando esté disponible y vea cuándo comenzó el recuento, sin tratar los días no medidos anteriores como tráfico cero.
- **Contabilidad de tráfico de protocolo de agente personal (acceso anticipado)**: los totales de tráfico, las tasas de éxito y los detalles del gráfico ahora incluyen comprobaciones de archivos de protocolo de los agentes cuando se cuentan esas solicitudes, con explicaciones cuando solo contribuyen las comprobaciones de algunos agentes.

### Correcciones de errores

- Se han restaurado las acciones **Ver** para la directiva de seguridad de contenido, los permisos de sitios web, las vulnerabilidades de sitios web y los problemas de scripts entre sitios.
- Ahora, las conclusiones de los permisos del informe de perspectivas muestran a los usuarios afectados, las rutas y los permisos recomendados, y los resultados de la Política de seguridad de contenido y Core Web Vitals muestran recomendaciones más claras.
- Los proyectos que solo contienen sitios a los que ya no puede acceder ahora están ocultos antes de abrir el selector de proyectos o de que seleccione un valor predeterminado.
- Un error temporal de conexión o de servidor ya no quita un elemento de navegación de optimización del agente personal disponible para el resto de la sesión.
- La preparación para agente personal conserva las comprobaciones cuando no se puede llegar a un sitio y distingue los problemas de conexión o certificado de los tiempos de espera y las solicitudes bloqueadas.
- La preparación personal del agente ya no muestra fechas de prueba siguientes sin confirmar ni promete un programa de prueba semanal.
- La optimización del agente personal mantiene el tráfico oculto cuando no hay ninguna actividad compatible disponible y muestra sus pestañas sin cambiar la selección después de la carga. Las vistas de tareas, los filtros y los detalles de implementación ya no provocan saltos de página ni espacios vacíos grandes.
- Personal Agent Site comprueba los encabezados y los recuentos de comprobaciones bloqueadas ahora se pueden leer con anchos reducidos.
- El tráfico de agentes personales ahora retiene el período de registro disponible completo cuando una fuente incluida en la muestra no agrega agentes medidos, en lugar de acortar innecesariamente la ventana de creación de informes.

## Del 30 de noviembre al 6 de diciembre de 2026 {#november-30-december-6-2026}

### Nuevas funciones

- **Vista previa de informes de perspectivas de Sites Optimizer (acceso anticipado)**: los usuarios de prueba pueden abrir un informe desde Inicio para revisar oportunidades de optimización adicionales, clasificadas por el valor anual proyectado, con indicadores de prioridad claros y resúmenes de valor compactos.
- **Actualización del contenido**: compare el contenido original con las actualizaciones sugeridas, edite el texto de reemplazo e implemente las actualizaciones elegibles después de una comprobación de acceso a la edición. Revise las sugerencias omitidas y las actualizaciones implementadas en las pestañas dedicadas.
- **Seguimiento del progreso del problema (acceso anticipado)**: efectúe el seguimiento de los problemas restantes y resueltos con el progreso general y los desgloses de categoría. Los totales se mantienen estables cuando cambia de tipo de oportunidad.
- **Recorrido de implementación de vínculos rotos (acceso anticipado)**: siga un tutorial interactivo de selección de correcciones, revisión de dónde escribe la implementación los cambios y búsqueda de correcciones implementadas.

### Mejoras

- **Acceso al perfil del sitio**: el perfil del sitio y su arquitectura, el procesamiento en el lado del cliente, la inserción de contenido y las vistas de resolución de imagen ya están disponibles para los sitios de AEM as a Cloud Service y Edge Delivery Services, sujetos a los permisos de acceso.
- **Revisión de la implementación de texto alternativo**: revise los cambios de contenido específicos planeados para cada corrección de texto alternativo seleccionada antes de la implementación, incluidos los campos afectados, los recursos y los cambios de herencia cuando estén disponibles.
- **Organización de corrección de etiquetas de ARIA (acceso anticipado)**: céntrese en las etiquetas listas para corregirse, distinga los problemas que necesitan un desarrollador y expanda las filas compactas para revisar las correcciones de código ya confirmadas en directo.
- **Implementación de Call-to-action en el Administrador de varios sitios de AEM (acceso anticipado)**: al implementar una corrección para un call to action que falta sobre el pliegue, elija la página de origen o la copia local y revise las consecuencias de herencia y los permisos de destino.
- **Disponibilidad de configuración de comprobaciones**: ahora la configuración solo muestra las auditorías de comprobaciones habilitadas para el sitio seleccionado, para que pueda centrarse en las comprobaciones que se ejecutarán.
- **Solicitudes de acceso completo de agente personal**: los usuarios de prueba pueden solicitar acceso de optimización de agente personal completo incluso después de ponerse en contacto con ventas para obtener información sobre otra funcionalidad y ver quién solicitó acceso y cuándo.
- **Revisión de correcciones del agente personal (acceso anticipado)**: abra la oportunidad relevante a partir de un hallazgo de preparación y vea si las sugerencias se aplican a sus páginas, a otras páginas o a correcciones que esperan una nueva prueba.
- **Guía de corrección para agentes personales (acceso anticipado)**: obtenga instrucciones específicas para las barreras de consentimiento de cookies y el contenido que los agentes no pueden leer sin JavaScript.
- **Diagnósticos de protocolo de agente personal (acceso anticipado)**: identifique la dirección del archivo de protocolo que ha fallado y a la que una redirección ha enviado la solicitud.
- **Comprobaciones de preparación bloqueadas (acceso anticipado)**: distingue las comprobaciones que el sitio rechazó de las que no se han ejecutado, con detalles que le ayudarán a resolver el problema de acceso.

### Correcciones de errores

- El tráfico de agente personal ahora conserva las mediciones de los días de registro completos cuando otros días están incompletos, identifica los días excluidos y hace accesibles las advertencias de datos mediante clic, toque o teclado.
- Tráfico de agente personal ya no informa de una tendencia ascendente o descendente impulsada por un solo día inusualmente ocupado y explica cuándo hay demasiadas pocas visitas disponibles para mostrar la ruta de una tarea.
- Las correcciones válidas de los vínculos rotos ya no se bloquean incorrectamente de la implementación en Dispatcher.
- Las páginas de los sitios de un proyecto ya no desaparecen detrás de una pantalla de carga cuando se actualiza la lista de proyectos.
- Las ediciones de actualización de contenido ahora se vuelven a abrir con el texto guardado actual, evitan falsas advertencias de conflicto y restauran correctamente la reescritura de IA cuando revierte una edición.
- La documentación del Centro de ayuda y los vínculos de las notas de la versión ahora se abren en el idioma seleccionado cuando Experience League los admite.
- Las etiquetas de estado de ámbito de auditoría ahora se ajustan en lugar de cortarse.

## 23-29 de noviembre de 2026 {#november-23-29-2026}

### Nuevas funciones

- **Comprobación gratuita de agente personal**: Los usuarios de prueba pueden revisar las comprobaciones seleccionadas del sitio y el resultado de la tarea de un agente personal, con indicadores claros de lo que se desbloquea el acceso completo. El progreso y los resultados se actualizan automáticamente mientras se ejecuta la comprobación.

### Mejoras

- **Exploración de informes de accesibilidad (acceso anticipado)**: explore todas las páginas auditadas, inspeccione los resultados de nivel de elemento, exporte los detalles del problema y revise las explicaciones de los cambios en los informes de accesibilidad actualizados. La guía de gráficos de tendencias distingue los cambios en las páginas auditadas de los cambios en los problemas en páginas comparables.
- **Edición de tareas de agente personal (acceso anticipado)**: las instrucciones y notificaciones de longitud de tarea acerca de las ediciones conflictivas le ayudan a guardar tareas que puede utilizar la siguiente prueba de preparación.
- **Detalles de búsqueda del agente personal (acceso anticipado)**: los detalles de ejecución de preparación ahora enumeran las búsquedas realizadas en el sitio junto con las búsquedas web cuando están disponibles.
- **Directrices de parches de código de Core Web Vitals**: los parches de código ahora llevan una etiqueta **Beta** con instrucciones para revisarlos con los desarrolladores y probarlos fuera de la producción antes de implementarlos.
- **Áreas de oportunidad sin nuevos problemas**: los clientes de pago pueden revisar las áreas de oportunidad sin nuevas optimizaciones en lugar de hacer que desaparezcan de la lista.
- **Guía de tamaño de tickets de Jira**: antes de crear un ticket, comprueba cuándo su descripción supera el límite de Jira y si debes acortar las descripciones o seleccionar menos problemas.
- **Revisión del ámbito de la configuración de comprobación preliminar**: revise la configuración específica del sitio junto con la configuración de la organización heredada, cambie los ámbitos autorizados en los cuadros de diálogo de edición e identifique las adiciones no guardadas.

### Correcciones de errores

- **Marcar como implementado** ahora actualiza las sugerencias aptas que anteriormente permanecían sin cambios después de la acción, y las correcciones completadas manualmente se identifican correctamente en las vistas implementadas y exportaciones.
- La cobertura de auditoría en Configuración ahora se carga cuando los resultados de la auditoría incluyen solo una fecha de última ejecución y ya no enumera las comprobaciones de Encabezados obsoletas.
- Las descripciones de cobertura de auditoría ahora aclaran que las auditorías se ejecutan automáticamente en una programación recurrente y dependen de fuentes de datos conectadas.
- La optimización de agentes personales ya no le pide que conecte registros que ya están conectados.
- El tráfico de agente personal ya no cuenta las redirecciones como solicitudes de página correctas, identifica las páginas de error 404 detectadas y aclara qué comprobaciones de protocolo se excluyen de los totales de página.
- El tráfico de agentes personales ahora explica que las solicitudes de agentes sin firmar pueden llevar a una infrautilización en lugar de sugerir que faltan todas las visitas.
- Tráfico de agente personal conserva las últimas mediciones de registro completo disponibles cuando no se han leído registros más recientes, con fechas que dejan clara su antigüedad.
- Los informes de accesibilidad ahora utilizan el ámbito real de página auditada y evitan mostrar un cambio porcentual cuando los períodos de los informes no son comparables.
- Los vínculos de informes de accesibilidad identifican claramente las correcciones de Texto alternativo y Contraste de color, y las anotaciones de gráficos de tendencias ya no se cortan en los bordes del gráfico.
- Las oportunidades de accesibilidad ahora indican correctamente si sus problemas contribuyen al informe de accesibilidad.
- Las advertencias de implementación de texto alternativo ya no se superponen con sus encabezados ni repiten la guía de permisos.
- Las listas de oportunidades de prueba ya no anuncian las comprobaciones de tasa de clics obsoletas como funciones bloqueadas.

## 16-22 de noviembre de 2026 {#november-16-22-2026}

### Nuevas funciones

- **Preparación personal del agente (acceso anticipado)**: revise la puntuación de preparación del sitio, los resultados de las tareas probadas y las mejoras prioritarias para los agentes de IA personales cuando haya resultados disponibles.

### Mejoras

- **Exportación de correcciones implementadas**: exporte correcciones de la ficha **Implementadas** a CSV con fechas de implementación, incluidos los nombres de archivo de imagen y las direcciones URL para las correcciones de texto alternativo.
- **Tasas de conversión de tráfico de pago (acceso anticipado)**: consulte las tasas de conversión de Adobe Analytics por página en el informe Tráfico de pago y su exportación a CSV cuando haya datos de conversión disponibles para el período seleccionado.
- **Perspectivas de prueba**: las tarjetas de métricas de prueba ahora se adaptan a pantallas más pequeñas y explican que la actualización desbloquea perspectivas adicionales de accesibilidad y estado del sitio.
- **Conexión de Jira Cloud**: la configuración ahora identifica explícitamente a Jira Cloud en la tarjeta de conexión y en la acción, aclarando a qué servicio Jira puede conectarse.
- **Implementación de etiquetas ARIA**: implemente correcciones de etiquetas ARIA aptas y verificadas al autor de AEM desde la oportunidad de accesibilidad, en lugar de aplicar cada etiqueta manualmente.
- **Detalles de la tarea de tráfico del agente personal (acceso anticipado)**: revise las tareas en una lista con las páginas en las que se encontraron los agentes y los errores, junto con rutas de páginas más claras y datos de la página principal de los registros de tráfico completos cuando estén disponibles.

### Correcciones de errores

- El Monitor de estado del sitio ahora conserva los resultados existentes cuando se deshabilita una auditoría y utiliza la idoneidad de la auditoría coherente para las puntuaciones y las pestañas de problemas.
- Las puntuaciones de categoría del Monitor de estado del sitio permanecen alineadas en las filas de la página, incluso cuando faltan algunas puntuaciones o las etiquetas se ajustan en otros idiomas.
- Las sugerencias canónicas ya no recomiendan cambiar una asignación que parece intencionada sin explicar la opción de revisión, y las directrices ahora recomiendan en lugar de requerir direcciones URL absolutas.
- Las correcciones de código de accesibilidad confirmadas ahora muestran **Activo** en lugar de **Parche listo** y ya no le piden que confirme la implementación.
- Texto alternativo **Detalles** ya no muestra controles de selección o de acción masiva cuando no hay disponibles correcciones automáticas ni creación de tickets Jira.
- Los mosaicos de recuento de perfiles del sitio ya no incluyen la palabra en inglés &quot;of&quot; cuando se selecciona otro idioma.
- Las fechas de **Última rastreada** ahora se muestran correctamente en todos los idiomas en Core Web Vitals, el Informe de accesibilidad en equipos de escritorio y el Análisis de tráfico de pago.
- Las etiquetas de problema de metadatos de la revisión de la implementación de AEM Multi-Site Manager ahora utilizan el idioma seleccionado y se ajustan sin superponerse a la información adyacente.
- La implementación de vínculos rotos ahora explica de forma consistente los requisitos de actualización o bloquea la implementación cuando la configuración del sitio está incompleta.
- Los botones **Implementar** deshabilitados en las tablas de oportunidad de prueba ahora explican por qué la implementación no está disponible.
- Los filtros de texto alternativo ahora distinguen el texto alternativo que falta del texto alternativo vacío y los mensajes de estado vacío describen correctamente la pestaña seleccionada.

## Del 9 al 15 de noviembre de 2026 {#november-9-15-2026}

### Nuevas funciones

- **Oportunidades de accesibilidad adicionales (acceso anticipado)**: encuentre el acceso mediante el teclado, el idioma y título de la página, la tabla de datos, los medios y el movimiento, y los problemas de espaciado y tamaño de destino como oportunidades de accesibilidad independientes, cada una con su propia página de detalles.
- **Tráfico de agente personal (acceso anticipado)**: revise el tráfico estimado de los agentes de inteligencia artificial personal, incluida la actividad diaria y las páginas que solicitan con mayor frecuencia, cuando las mediciones de tráfico están disponibles para su sitio.

### Mejoras

- **Panel de elementos de comprobación preliminar** — La sección **Elemento** muestra ahora una miniatura de imagen o texto legible en lugar de un selector CSS cuando puede, y le permite copiar el texto del elemento o el selector CSS.
- **Comprobación canónica de comprobaciones de HTTPS**: La auditoría canónica ahora marca una URL canónica que usa `http://` en lugar de `https://`, en lugar de marcar una URL canónica cuyo protocolo difiere del de la página.
- **Priorización de correcciones de Core Web Vitals**: la pestaña **Actual** ahora enumera los problemas de Core Web Vitals con las revisiones de código más exhaustivas probadas primero, para que pueda empezar con las correcciones más fiables.
- **Directrices de Core Web Vitals**: las sugerencias solo de orientación ahora identifican la métrica afectada y el tipo de corrección, lo que facilita la comprensión de los cambios recomendados cuando no hay disponible ningún parche de código.
- **Vínculos internos rotos en el Administrador de varios sitios de AEM (acceso anticipado)**: al implementar una corrección para un vínculo interno roto heredado al Autor de AEM, elija si corregir la página de origen o la copia local.
- **Acciones de optimización de agentes personales (acceso anticipado)**: las oportunidades vinculadas ahora distinguen las correcciones listas para implementar de los parches de código que necesitan revisión y muestran recuentos de correcciones listas e implementadas cuando están disponibles.
- **Exclusiones de informes de accesibilidad**: los informes ahora identifican cuántos problemas omitidos excluyen cuando esa información está disponible. Los mensajes de omisión y reversión explican que los cambios se aplican al siguiente informe de accesibilidad.
- **Informes de tráfico de pago de Adobe Analytics (acceso anticipado)**: cambie entre la supervisión de usuarios reales y Adobe Analytics en el Informe de tráfico de pago cuando los datos de tráfico de pago de Adobe Analytics estén disponibles durante el período seleccionado.

### Correcciones de errores

- Se ha corregido un problema que podía ocultar una oportunidad en las fichas **Actual** e **Implementado**.
- El vínculo Directrices del usuario de IA en la información de IA ahora se abre en el idioma seleccionado.
- Los anuncios de Novedades ahora se muestran en chino simplificado y tradicional en lugar de en inglés.
- Se ha corregido un problema que impedía a los usuarios con la función Sugerencia automática editar sugerencias de vínculos rotos, texto alternativo y metadatos.
- Core Web Vitals ahora deshabilita **Select all** cuando no se pueden seleccionar sugerencias y explica por qué, incluso cuando los parches solo están disponibles para descargar.
- Los cuadros de diálogo de implementación ahora permanecen abiertos mientras se procesa una solicitud de implementación, en lugar de cerrarse inmediatamente.
- La implementación de texto alternativo ahora explica cuándo no se puede determinar la página original y cuándo el destino **Source** no está disponible.
- La cobertura de auditoría en Configuración ahora enumera las comprobaciones de cadena de redireccionamiento habilitadas en lugar de las comprobaciones de página de error 404 y describe la sección como una vista de solo lectura de las auditorías disponibles.

## Del 2 al 8 de noviembre de 2026 {#november-2-8-2026}

### Nuevas funciones

- **Correcciones de código de etiquetas de ARIA (acceso anticipado)**: revise y descargue parches de código de nivel de componente para problemas de etiquetas de ARIA admitidos, vea qué etiquetas requieren un cambio de código primero e identifique los problemas que necesitan un desarrollador.
- **Oportunidades para agentes (acceso anticipado)**: vea el rendimiento de su sitio para los agentes de IA que exploran en nombre de los visitantes, con oportunidades para las herramientas de los agentes, accesibilidad legible por los agentes, y estabilidad y capacidad de detección del sitio.

### Mejoras

- **Cobertura de valor estimada (acceso anticipado)**: el valor estimado ya está disponible para Vínculos rotos, Vínculos internos rotos, Datos canónicos estructurados, Etiquetas de Meta, Consentimiento de cookies y oportunidades de conversión de formularios cuando hay datos de soporte disponibles. Las oportunidades de Hreflang también pueden mostrar un ahorro de mano de obra estimado de una sola vez.
- **Detalles del valor estimado (acceso anticipado)**: las tarjetas de oportunidad y las páginas de detalles ahora muestran una sola estimación de titular, con intervalos y explicaciones más claras en el desglose. Los ahorros de mano de obra de Core Web Vitals se identifican como ahorros únicos en lugar de ahorros mensuales.
- **Entradas de Jira para Core Web Vitals (acceso anticipado)**: cree tickets de Jira para páginas seleccionadas con problemas de equipos de escritorio y móviles, recomendaciones y parches de código disponibles, incluso cuando una página no tenga un parche implementable.
- **Entradas de Jira para usuarios de prueba**: Los usuarios de prueba pueden conectar Jira y crear entradas para los problemas de texto alternativo, vínculos rotos, vínculos internos rotos, Core Web Vitals, accesibilidad, contraste de color y accesibilidad del formulario.
- **Revisión de texto alternativo por primera vez con imágenes** — La ficha Texto alternativo **Actual** ahora enumera sugerencias por imagen, muestra todas las páginas afectadas y agrega un panel de detalles para editar e implementar. Para los sitios de AEM Multi-Site Manager, elija si desea aplicar una corrección en el origen o localmente en el mismo flujo de implementación.
- **Confirmación de implementación de corrección de código (acceso anticipado)**: Confirme desde una tarjeta de corrección de código de etiqueta ARIA si el cambio implementado está activo.
- **Estados de oportunidad de prueba** — Las tarjetas de texto alternativo, vínculos de retorno rotos y Core Web Vitals permanecen disponibles cuando no se encuentran problemas actuales y sus páginas de detalles distinguen una lista de problemas vacía de una cuota de optimización mensual completada.
- **Sugerencias de accesibilidad**: las sugerencias con parches de código descargables aparecen primero, lo que facilita la búsqueda de correcciones listas para usar.
- **Guía de implementación de formularios de terceros**: ahora, las vistas de formularios de gran tamaño y las oportunidades de bajas conversiones explican cuándo un formulario no se ha creado en AEM y no se puede implementar automáticamente, así como la deshabilitación de la implementación para esos formularios.
- **Recomendaciones de formularios específicas**: las oportunidades de formularios ya no muestran recomendaciones incompletas, como las que no tienen una variación utilizable o una corrección implementable, o sus variaciones de prueba vinculadas.

### Correcciones de errores

- Los informes de accesibilidad móvil ahora utilizan los resultados del análisis móvil en lugar de las correcciones de escritorio en los detalles del problema y las exportaciones de CSV. Los informes unificados ya no se vinculan a un informe detallado reemplazado.
- Se ha corregido un problema que podía ocultar las recomendaciones de Core Web Vitals para páginas de tráfico de pago.
- Las tarjetas Velocidad del sitio y Tiempo medio de carga del Monitor de estado del sitio y del Hogar ahora muestran la unidad de segundos en el idioma seleccionado.
- Los errores genéricos al agregar miembros en Permisos ahora se muestran en el idioma seleccionado.
- Las tarjetas de oportunidad Hreflang ya no muestran una etiqueta de subtipo redundante.
- La incorporación de prueba ahora explica por qué no se puede agregar un dominio en lugar de mostrar un error genérico.
- Las oportunidades de texto alternativo ya no enumeran las imágenes identificadas como decorativas.
- El marcador de posición &quot;NA&quot; de la página de inicio ahora se muestra en el idioma seleccionado.

## Del 26 de octubre al 1 de noviembre de 2026 {#october-26-november-1-2026}

### Nuevas funciones

- **Cobertura de auditoría en la configuración** — La configuración ahora incluye una sección de **Cobertura de auditoría** que enumera las auditorías que se ejecutan para su sitio, agrupadas por categoría como SEO, Accesibilidad, Seguridad y Conversión y participación, incluidas las comprobaciones habilitadas para páginas de error 404, scripts entre sitios y consentimiento de cookies.
- **Valor estimado (acceso anticipado)**: Core Web Vitals, texto alternativo, accesibilidad, contraste de color, accesibilidad del formulario y oportunidades de seguridad ahora muestran un valor estimado, como la mano de obra ahorrada o el riesgo evitado, para ayudarle a priorizar las correcciones. La mano de obra guardada para correcciones de accesibilidad y seguridad se muestra como un valor único, y las oportunidades de mapa del sitio y de Hreflang muestran cuántos problemas se han marcado.

### Mejoras

- **Entradas de Jira para texto alternativo (acceso anticipado)**: cree entradas de Jira para uno o más problemas de texto alternativo, con la dirección URL de la página, la dirección URL de la imagen y el texto alternativo sugerido incluidos en cada entrada.
- **Detalles de corrección de contraste de color**: en los sitios admitidos, revise una fila independiente para cada página y causa raíz, con una corrección compartida para los elementos afectados y una explicación del impacto de cada elemento en el usuario.
- **Contexto de implementación de Cloud Manager**: La cronología de alertas del sitio ahora identifica **Implementaciones de Cloud Manager** y explica qué implementaciones de producción aparecen.
- **Implementación de etiquetas de Meta**: cuando la información de relación de páginas está disponible, el cuadro de diálogo de implementación se abre sin una conexión adicional con AEM Author, lo que hace más confiable elegir si corregir la página de origen o una copia local en AEM Multi-Site Manager.
- **Auditorías de comprobaciones que no se pudieron completar**: una auditoría que no se pudo completar ahora muestra el motivo en lugar de aparecer como superada. Cuenta como no pasado en la figura **% pasado**, y las exportaciones CSV y PDF siempre lo enumeran.
- **Progreso de texto alternativo de comprobación preliminar**: mientras la comprobación de IA de una imagen sigue ejecutándose, su oportunidad de texto alternativo aparece con un indicador **Generando sugerencia**. La vista de detalles de la oportunidad también permanece en la oportunidad que está viendo cuando cambian los resultados.
- **Motivos de los vínculos externos de comprobación preliminar**: la auditoría de vínculos externos ahora explica más tipos de errores, incluidos errores de servidor, bucles de redireccionamiento, vínculos que requieren inicio de sesión y vínculos no disponibles por motivos legales. Los vínculos que agotan el tiempo de espera o bloquean las comprobaciones automatizadas ahora le piden que las confirme manualmente.
- **Detalles de Lorem Ipsum de comprobación preliminar**: los resultados de Lorem Ipsum ahora identifican dónde aparece el texto de marcador de posición, explican cómo corregirlo y muestran el texto dentro de su etiqueta HTML.
- **Captura de página de comprobación preliminar**: ahora la comprobación preliminar espera hasta 30 segundos a que se cargue una página lenta antes de analizar la página, fuera del Editor universal.

### Correcciones de errores

- El historial de eventos de alertas del sitio ahora muestra la métrica y el valor de Core Web Vitals correctos para cada incidente, las caídas de rendimiento se etiquetan como **Degradación** de forma consistente en todas las alertas del sitio y los vínculos de sugerencias abren una sugerencia disponible en lugar de una obsoleta.
- Se ha corregido un problema que podía impedir la reversión de las correcciones de oportunidades implementadas.

## 19-25 de octubre de 2026 {#october-19-25-2026}

### Nuevas funciones

- **Informe de accesibilidad unificado (acceso anticipado)**: El informe de accesibilidad ahora reúne todos los resultados en un informe, con información general sobre los problemas y un desglose por tipo de problema, grupo de páginas y página. Abra un panel lateral para obtener instrucciones de correcciones de nivel de elemento y exporte el informe como archivo CSV.
- **Configuración de vínculos de exploración del sitio de comprobación preliminar**: elija si la auditoría de vínculos internos comprueba los vínculos dentro de los menús de exploración del sitio. La configuración está desactivada de manera predeterminada, por lo que las auditorías finalizan más rápido y **Volver a analizar** muestra cuándo aún no se ha aplicado una configuración modificada.
- **Filtros de instancia de comprobación preliminar**: en las páginas de detalles Vínculos internos y Vínculos externos, filtre las instancias por **Rotos** o **Necesita verificación**.

### Mejoras

- **Redirecciones de Dispatcher de vínculos rotos (acceso anticipado)**: en los sitios de AEM as a Cloud Service donde Sites Optimizer implementa redirecciones a través de Dispatcher, las correcciones de vínculos rotos ahora se etiquetan como implementadas en Dispatcher en lugar de en AEM Author y puede revertir una redirección implementada.
- **Estado de auditoría del monitor de estado del sitio**: las puntuaciones de estado ahora reflejan las auditorías habilitadas para el sitio. Las auditorías deshabilitadas están ocultas, las auditorías que deben configurarse se muestran con una explicación y ninguna cuenta para las puntuaciones de categoría.
- **Sin CTA sobre las propuestas de plegado** — Ahora las sugerencias de plegado sobre no CTA muestran una propuesta estructurada de call-to-action con capturas de pantalla de **Control** y **Propuesta** en paralelo, y las oportunidades aparecen solamente cuando ambas capturas de pantalla están disponibles.
- **Permisos de grupo (acceso anticipado)**: conceda acceso al sitio a grupos de usuarios de su organización, no solo a personas individuales, y vea un distintivo de **Usuario inactivo** para los miembros que ya no se encuentren en el directorio de su organización.
- **Omisiones de datos estructurados restaurables** — Los problemas de datos estructurados omitidos ahora aparecen en una ficha **Omitido**, donde puede restaurarlos.
- **Sugerencias de datos estructurados de preguntas más frecuentes**: las sugerencias de preguntas más frecuentes ahora muestran exactamente los pares de pregunta y respuesta que se implementarán. Los pares individuales ya no se pueden eliminar de la tabla.
- **Progreso de auditoría de comprobación preliminar**: el medidor de preparación ahora muestra el porcentaje de auditorías que se superaron y cada categoría muestra cuándo se siguen ejecutando las auditorías, con un recuento &quot;superado hasta el momento&quot; hasta que los resultados sean finales.
- **Comprobación preliminar de la cobertura de los vínculos internos**: la auditoría de vínculos internos ahora comprueba todos los vínculos válidos del mismo host en la página, incluidos los vínculos de componentes repetidos, como las listas de tarjetas. Los vínculos de navegación del sitio se incluyen solamente cuando se selecciona **Mostrar vínculos de navegación del sitio**. Primero se enumeran los vínculos fuera de la navegación del sitio y Comprobación preliminar informa claramente cuando una página tiene demasiados vínculos para protegerse a tiempo.
- **Acciones de encabezado de comprobación preliminar** — **Volver a analizar** y **Cerrar** siempre permanecen visibles en el encabezado de comprobación preliminar, y **Exportar** y **Configuración** se mueven al menú **Más acciones** cuando el espacio es limitado.
- **Reintentos de vínculos internos de comprobación preliminar**: la auditoría de vínculos internos ahora reintenta los vínculos que fallan temporalmente, por lo que es menos probable que una interrupción breve se comunique como un vínculo roto.
- **Indicadores de progreso de comprobación preliminar**: los indicadores de procesamiento ahora aparecen solamente en las auditorías que aún se están ejecutando, no en sus categorías.
- **Detalles de oportunidad de comprobación preliminar**: las oportunidades ya no muestran distintivos de gravedad y las exportaciones de CSV y PDF ya no incluyen gravedad.

### Correcciones de errores

- La búsqueda de oportunidades ahora devuelve resultados coherentes independientemente de las mayúsculas y minúsculas de las letras, los acentos, los guiones o los espacios adicionales, incluso al pegar un nombre de oportunidad.
- El Monitor de estado del sitio ya no enumera los documentos de PDF como páginas.
- **Más información** los vínculos del cuadro de diálogo Conectar con AEM Sites, las etiquetas de gravedad compuesta y las tarjetas de métrica de inicio de prueba ahora se muestran correctamente en todos los idiomas compatibles.
- Las direcciones URL largas en los detalles de la oportunidad de comprobación preliminar ahora se ajustan en lugar de ampliar la tarjeta.

## Del 12 al 18 de octubre de 2026 {#october-12-18-2026}

### Mejoras

- **Tickets masivos de Jira para accesibilidad (acceso anticipado)** — Problemas de accesibilidad múltiple de Select, contraste de color y accesibilidad de formularios y cree un ticket de Jira con un título agrupado y un único archivo adjunto combinado de corrección de código.
- **Métricas del monitor de mantenimiento del sitio**: el monitor de mantenimiento del sitio ya no utiliza la métrica de tasa de pulsaciones (CTR) retirada en su lógica de mantenimiento o panel.
- **Comprobación preliminar de coincidencia de sitios**: cuando una página coincide con más de un sitio incorporado, Comprobación preliminar explica el problema y le permite continuar con uno de los sitios coincidentes.
- **Sugerencias de texto alternativo de comprobación preliminar**: las oportunidades de texto alternativo muestran el texto alternativo sugerido como una sugerencia lista para usar, seguida del motivo de la sugerencia cuando hay una disponible.
- **Detalles de Lorem Ipsum de comprobación preliminar**: cuando se encuentra texto de marcador de posición en un atributo, como el texto alternativo de una imagen, la oportunidad muestra qué atributo coincide.

### Correcciones de errores

- Las oportunidades con sugerencias obsoletas ahora muestran un estado coherente en la lista de oportunidades y en las páginas de detalles.

## Del 5 al 11 de octubre de 2026 {#october-5-11-2026}

### Nuevas funciones

- **Preguntas más frecuentes sobre la vista implementada de datos estructurados (acceso anticipado)**: una vista **implementada** enumera las preguntas más frecuentes sobre las correcciones de datos estructurados implementadas, y muestra la página donde se aplicó cada corrección con un vínculo para abrirla en AEM.

### Mejoras

- **Alertas del sitio y Core Web Vitals (acceso anticipado)** — Muévase entre alertas del sitio y sugerencias de Core Web Vitals con un solo clic. Los incidentes de alerta enlazan a correcciones disponibles y las filas de Core Web Vitals muestran un distintivo **Alerta** cuando la página tiene una alerta de sitio.
- **Comprobaciones en el editor universal**: las auditorías en el editor universal ahora usan el contenido procesado de la página, lo que las hace más rápidas y fiables.
- **Detalles del vínculo de comprobación preliminar**: los vínculos rotos marcados por el verificador de vínculos de AEM ahora muestran el texto visible del vínculo en lugar de un selector CSS.

### Correcciones de errores

- La conexión de una cuenta de Google Ads desde Experience Cloud ahora se realiza de forma fiable, el selector de cuentas ya no se vuelve a abrir después de guardar la selección y la tarjeta de conexión se actualiza después de la desconexión.
- **Implementar** en una fila de datos estructurados de preguntas más frecuentes individual ahora abre el cuadro de diálogo Administrador de varios sitios para que pueda elegir si desea actualizar la página de origen o solo la página local.

## Del 28 de septiembre al 4 de octubre de 2026 {#september-28-october-4-2026}

### Nuevas funciones

- **Oportunidades para agentes de IA personal (acceso anticipado)**: filtre las oportunidades que ayudan a los agentes de IA personal a leer su sitio e interactuar con él, con insignias y directrices que explican los beneficios.

### Mejoras

- **Implementación de vínculo interno interrumpida (acceso anticipado)**: proporcione una URL de reemplazo para un vínculo que no se puede corregir automáticamente e implemente la actualización validada.
- **Estado de publicación de texto alternativo**: vea cuándo se confirma un cambio de texto alternativo activo en la página publicada mientras se conservan los estados de error y redetección claros.
- **Parches de código Core Web Vitals**: revise los parches de archivo por archivo con números de línea y adiciones y eliminaciones resaltadas.
- **Implementación de código Core Web Vitals (acceso anticipado)**: envíe parches de código aptos como solicitud de extracción en el repositorio de código configurado.

### Correcciones de errores

- Las oportunidades de accesibilidad de Forms ahora admiten la creación de problemas de Jira.
- Los vínculos de seguimiento de la implementación ahora abren el repositorio de código configurado.
- Los informes detallados de accesibilidad ahora se abren y muestran su contenido en lugar de redirigirlos a la página principal o aparecer en blanco.
- Los recuentos y grupos de fechas implementados de texto alternativo ahora coinciden con las correcciones mostradas, sin grupos de implementación fallidos vacíos.
- La restauración de las sugerencias de mapas del sitio omitidos y Core Web Vitals ahora actualiza su estado de forma fiable.

## Del 21 al 27 de septiembre de 2026

### Mejoras

- **Preguntas más frecuentes sobre la implementación de datos estructurados (acceso anticipado)**: para las páginas administradas con el Administrador de varios sitios de AEM, elija si desea aplicar actualizaciones de datos estructurados a la página de origen o solo a la página local.
- **Implementación de formulario**: implemente de forma fiable la corrección asociada con la variación de formulario seleccionada.
- **Experiencias localizadas**: Las etiquetas de permisos y el contenido de tabla truncado son más claros en los idiomas compatibles.

### Correcciones de errores

- Las descargas de parches de Core Web Vitals están disponibles siempre que existe un parche.
- Las exportaciones de CSV ahora conservan los caracteres localizados en Excel.
- Las métricas de rendimiento ya no permanecen atascadas al cargarse cuando los datos de origen están incompletos.

## Del 14 al 20 de septiembre de 2026

### Mejoras

- **Permisos granulares**: los administradores pueden otorgar a los miembros acceso a los tipos de oportunidades seleccionados mientras administran los permisos de todo el sitio por separado.

### Correcciones de errores

- La implementación de metadatos ahora restaura la advertencia que se muestra al corregir una página local interrumpe la herencia.

## Del 7 al 13 de septiembre de 2026

### Nuevas funciones

- **Exclusiones de ubicación de Google Ads**: revise los riesgos de ubicación de las cuentas de Google Ads conectadas y descargue listas de exclusión específicas del sitio para campañas automatizadas y Máximo rendimiento.

### Mejoras

- **Guía de errores de implementación**: los mensajes de error ahora explican si una actualización de contenido necesita acceso a la conexión, un nuevo análisis o soporte técnico.

### Correcciones de errores

- Los valores y diseños del informe de accesibilidad ahora se muestran más claramente en los distintos idiomas admitidos.
- El canal de tráfico de pago y los totales de plataforma ahora incluyen tráfico no clasificado anteriormente.
- Los recuentos implementados de vínculos secundarios rotos ahora coinciden con las filas mostradas, incluidos los estados de implementación revertidos y rellenados.
- Los sitios de Edge Delivery Services aptos ya no están bloqueados incorrectamente de la implementación de vínculos rotos.

## Del 31 de agosto al 6 de septiembre de 2026

### Mejoras

- **Conexiones de contenido de AEM**: ahora, la configuración reconoce las configuraciones de Edge Delivery Services creadas por AEM, conserva los detalles de su origen y bloquea las direcciones URL de origen no admitidas antes de guardar.
- **Incorporación de prueba**: la entrada de dominio ahora explica los requisitos del sitio de producción admitidos antes de que se agregue un sitio de prueba.

### Correcciones de errores

- Los selectores y las etiquetas de mes de tráfico de pago ahora se muestran correctamente en los distintos idiomas admitidos.
- Las exportaciones de CSV ahora utilizan la dirección URL de la página correcta de cada problema de accesibilidad.
- Los sitios de Edge Delivery Services aptos ya no están bloqueados incorrectamente de la implementación de texto alternativo.

## 20-27 de agosto de 2026

### Nuevas funciones

- **Vista de alertas**: revise una cronología de 90 días de incidentes de mantenimiento del sitio detectados automáticamente, correlacione cambios con implementaciones y actualizaciones de contenido e inspeccione las páginas afectadas y las métricas de rendimiento en un solo lugar.
- **Informes y ganancias**: utilice la sección Informes para revisar el historial de optimización, las tendencias de rendimiento y las ganancias del antes y después que le ayudarán a comunicar el impacto de su trabajo de optimización.
- **Novedades y Centro de ayuda**: descubra las funciones lanzadas recientemente, abra la documentación del producto y acceda a las notas de la versión directamente desde el Centro de ayuda en la aplicación.
- **Conexión de Google Ads (acceso anticipado)**: conecte una cuenta de Google Ads para incorporar datos de rendimiento de tráfico de pago a las oportunidades y recomendaciones de Sites Optimizer.

### Mejoras

- **Controles de lista de oportunidades**: filtre y ordene oportunidades por dirección URL, estado de estrella, prioridad o actualización, guarde vistas en la dirección URL para compartirlas y exporte los datos de sugerencias al archivo CSV.
- **Controles del flujo de trabajo de sugerencias**: edite las sugerencias generadas por IA antes de la implementación, ignore las sugerencias individuales, omita las oportunidades completas y restaure las oportunidades omitidas cuando vuelvan a ser relevantes.
- **Historial de implementación**: revise el historial de implementación por fecha, distinga las implementaciones automáticas de los cambios marcados como implementados manualmente y siga los vínculos de solicitud de extracción para las correcciones basadas en código.
- **Integraciones de marcas y Slack**: Select y la marca Adobe GenStudio para la generación de contenido sin marca y comparten actualizaciones de optimización relevantes con un canal de Slack configurado.

## 6-19 de agosto de 2026

### Nuevas funciones

- **Comprobación preliminar en el editor de páginas de AEM Sites**: si su entorno de creación ejecuta AEM 2026.7.0 o posterior, puede abrir Comprobación preliminar directamente desde la barra de herramientas del editor de páginas para analizar la página actual sin abandonar el flujo de trabajo de creación.
- **Opciones de exportación de comprobaciones**: exporte los resultados de las comprobaciones como CSV o PDF, con opciones para incluir la ejecución de metadatos y las auditorías que se superaron, lo que facilita el uso compartido de conclusiones y el seguimiento de la preparación.

### Mejoras

- **Detalles de la sesión de comprobaciones**: cuando continúa una sesión de auditoría anterior, la comprobación preliminar muestra cuándo se realizó la ejecución y facilita la identificación de los elementos afectados mostrando texto legible o un selector CSS.

## Del 1 al 19 de julio de 2026

### Nuevas funciones

- **Administración de permisos (acceso anticipado)**: los usuarios con la capacidad Administrar usuarios ahora pueden controlar el acceso al sitio desde una nueva ficha Permisos. Busque personas por nombre o correo electrónico y conceda o revoque capacidades específicas. Las acciones que un usuario no puede realizar aparecen deshabilitadas con información sobre herramientas que explica cómo solicitar acceso.
- **Insignias de estado de implementación**: las correcciones marcadas como implementadas manualmente ahora muestran el distintivo &quot;Marcado como implementado&quot; en la vista Implementado, lo que facilita la identificación de las actualizaciones manuales, excepto las implementaciones automáticas.

### Mejoras

- **Corrección automática para GitHub (Cloud Manager)**: La corrección automática de revisión de código para oportunidades como Core Web Vitals, Seguridad y Accesibilidad de formularios ahora puede generar solicitudes de extracción en repositorios de Git propios alojados en GitHub de Cloud Manager, que coinciden con la compatibilidad existente con GitLab, Bitbucket y Azure DevOps. Una nueva opción de configuración permite controlar la confirmación de configuración única del sitio.
- **Corrección automática mediante rama (Cloud Manager Standard)**: La corrección automática mediante rama ya está disponible para los repositorios estándar de Cloud Manager cuando está habilitada para su sitio.
- **Vista implementada: realizada por** — La vista implementada ahora muestra quién marcó cada corrección como implementada y cuándo se actualizó por última vez su estado, a través de las nuevas columnas &quot;Realizado por&quot; y &quot;Última actualización de estado&quot;.
- **Comentarios sobre la desconexión de Google Ads**: al desconectar una cuenta de Google Ads en Configuración ahora se muestra el estado &quot;Desconectando...&quot;, con un mensaje de error que se puede omitir si la desconexión falla y se puede reintentar.

### Correcciones de errores

- La oportunidad Corregir etiquetas ARIA ahora muestra la dirección URL de página correcta en el cuadro de diálogo Detalles cuando una corrección abarca varias páginas.
- El mensaje de información del cuadro de diálogo Omitir ahora se muestra correctamente, con el texto correctamente alineado, en coreano, chino simplificado y chino tradicional.
- Los cuadros de diálogo de páginas relacionadas para Texto alternativo y Metadatos no válidos o que faltan ahora se cargan de forma fiable, y la vista implementada de Metadatos no válidos o que faltan y las correcciones de metaetiquetas ahora funcionan correctamente con el formato de sugerencia más reciente.

## 11-22 de mayo de 2026

### Nuevas funciones

- **Informe de alertas del sitio (acceso anticipado)**: un nuevo informe de alertas del sitio de 90 días proporciona una vista trimestral del estado del sitio, usando bloques diarios con códigos de colores para resaltar períodos de alertas elevadas, de modo que pueda identificar e investigar rápidamente las tendencias a lo largo del tiempo.
- **Incorporación de telemetría operativa**: Los sitios que aún no tienen datos de telemetría operativa conectados ahora reciben un banner persistente en la página de inicio y un cuadro de diálogo de incorporación guiada para completar la configuración, lo que garantiza una visibilidad completa del rendimiento del usuario real.
- **Texto alternativo: reconocimiento del administrador de varios sitios**: al generar correcciones de texto alternativo para sitios que usan AEM Multi-Site Manager o Language Copy, Sites Optimizer ahora comprueba si las correcciones se pueden aplicar de forma segura a cada variante de idioma antes de sugerirlas.

### Mejoras

- **Precisión de texto alternativo**: las sugerencias de texto alternativo ahora se basan en la señal de auditoría más reciente y los problemas detectados de nuevo aparecen en las pestañas Problemas actuales e Implementados para obtener una imagen completa.

### Correcciones de errores

- El estado del botón Implementar ahora refleja correctamente si se puede implementar una corrección.
- El tema oscuro ahora se aplica correctamente al actualizar la página.
- Los informes muestran las fechas en la configuración regional del usuario.
- Las preferencias regionales para el idioma y el formato de número/fecha ahora se pueden configurar de forma independiente.
- El texto alternativo de imagen interrumpida ahora es accesible para los lectores de pantalla.

## Del 21 de abril al 10 de mayo de 2026

### Nuevas funciones

- **No hay ningún estado de integración en el sitio**: los clientes que aún no hayan agregado un sitio verán un mensaje claro y procesable en la página principal para comenzar rápidamente.
- **Documentación en el Centro de ayuda**: ahora se puede acceder directamente a la documentación de AEM Sites Optimizer en Experience League desde el Centro de ayuda en la aplicación, sin salir del producto.

### Correcciones de errores

- Los sitios sin sugerencias activas ahora muestran correctamente un cuadro de diálogo Acción necesaria.
- Las sugerencias omitidas ahora aparecen en la pestaña Ignorado como se espera.
- Los desplegables del selector Tráfico de pago ya no truncan el texto traducido.
- El tamaño del selector de página de mapa del sitio ahora es correcto.

## Del 13 de marzo al 20 de abril de 2026

### Nuevas funciones

- **Incorporación de pruebas**: los nuevos usuarios de prueba ahora experimentan un flujo de configuración guiada: ingresa tu dominio, espera a análisis y luego explora tus primeras oportunidades, no se requiere configuración para comenzar.
- **Página de oportunidades de prueba**: los usuarios de prueba pueden buscar, ordenar y filtrar oportunidades, con tres sugerencias desbloqueadas y las restantes mostradas en una vista previa bloqueada con un mensaje de actualización.
- **Progreso de optimización mensual**: una barra de progreso en la página de inicio hace un seguimiento de cuántas acciones de optimización ha realizado este mes, lo que le ayuda a mantenerse al día con respecto a los objetivos de mantenimiento del sitio.
- **Auditar direcciones URL de destino (acceso anticipado)**: en Configuración, puede especificar hasta 100 direcciones URL personalizadas para garantizar que esas páginas se incluyan siempre en las auditorías.
- **Configuración del tipo de envío**: la configuración ahora le permite especificar el tipo de envío del sitio (Edge Delivery Services, AEM Cloud Service o AEM Managed Services) y conectar con su proveedor de contenido.
- **Rediseño de Core Web Vitals**: la oportunidad de Core Web Vitals se ha rediseñado con vinculación Jira, descarga de CSV y compatibilidad con selecciones múltiples para acciones por lotes.
- **Tabla unificada de vínculos rotos**: los vínculos rotos de todas las fuentes ahora se muestran en una sola tabla unificada, con la capacidad de exportar directamente las reglas de redireccionamiento de CDN.
- **No hay CTA sobre el pliegue: implementar para el autor**: las correcciones para la oportunidad No hay CTA sobre el pliegue ahora se pueden implementar directamente en el autor de AEM.
- **Implementación de correcciones automáticas de Forms**: las correcciones de oportunidades de Forms ahora se pueden implementar directamente en AEM Author.
- **Compatibilidad con AEM Multi-Site Manager**: las oportunidades que afectan a varias copias de idioma de un sitio ahora indican en qué sitio raíz se aplicó la corrección, usando la columna &quot;Fijo en&quot;.
- **Omitir correcciones con errores**: ahora puede omitir las correcciones individuales que hayan fallado en la implementación y mantener el flujo de trabajo desbloqueado.
- **Abrir en el editor de AEM**: las sugerencias de oportunidad ahora incluyen un vínculo directo para abrir la página afectada en el editor visual de AEM para realizar ediciones rápidas en línea.

## Del 28 de febrero al 13 de marzo de 2026

### Nuevas funciones

- **Oportunidad de discrepancia de intenciones de anuncios**: Un nuevo tipo de oportunidad identifica las páginas de aterrizaje de tráfico de pago que no se convierten, que muestran tasa de salida hacia otro sitio, costo por clic y métricas de tráfico para ayudarle a priorizar las mejoras de la página de aterrizaje.
- **Sin CTA encima del pliegue**: esta oportunidad es ahora un tipo de primera clase con su propia página de detalles y filtrado, lo que facilita el seguimiento y la priorización de las mejoras de conversión.
- **Sugerencias de URL de mapa del sitio**: La oportunidad de mapa del sitio ahora sugiere URL de reemplazo para las páginas que devuelven errores 404, lo que facilita la corrección de las entradas de mapa del sitio rotas.
- **Vínculos rotos rediseñados**: la página de detalles Vínculos rotos se ha rediseñado para mejorar la claridad y facilidad de uso.

### Mejoras

- **Páginas de búsqueda orgánica principales V2**: Los datos del tráfico orgánico ahora provienen de un conjunto de datos de 30 días de Ahrefs, lo que proporciona perspectivas de rendimiento de búsqueda más completas y procesables.
- **Vulnerabilidades de seguridad: árbol de dependencias**: los detalles de la vulnerabilidad de seguridad ahora incluyen una visualización del árbol de dependencias para que pueda comprender el impacto total de una vulnerabilidad en todo el proyecto.

## 14-27 de febrero de 2026

### Nuevas funciones

- **Páginas de búsqueda orgánica principales**: el Monitor de estado del sitio ahora incluye una pestaña dedicada que muestra las páginas de tráfico orgánico principales del sitio, lo que le da visibilidad sobre qué contenido genera la mayor cantidad de tráfico de búsqueda.
- **Corrección automática de texto alternativo V2** — Antes de implementar una corrección de texto alternativo, puede ejecutar una evaluación de &quot;Corrección de comprobación&quot; previa al vuelo para verificar que la corrección se pueda aplicar correctamente al contenido.
- **Vista implementada para texto alternativo**: ahora las correcciones de texto alternativo aparecen en una ficha Implementado, lo que le ofrece un historial completo de mejoras de accesibilidad junto con los problemas pendientes actuales.
- **Puerta de implementación de organización externa**: al implementar correcciones en un sitio administrado externamente, ahora se requiere un paso de confirmación explícito para evitar cambios accidentales.

### Mejoras

- **Exenciones de URL de etiquetas de Meta**: ahora se pueden excluir URL específicas de la validación de etiquetas de Meta mediante la configuración, lo que reduce los falsos positivos para títulos intencionalmente cortos o no estándar.
- **Filtrado de URL avanzado**: las listas de oportunidades ahora admiten la coincidencia de prefijos de subruta al filtrar por dirección URL, lo que facilita el enfoque en secciones específicas del sitio.
- **Gráficos de tendencias mejorados**: Los gráficos de tendencias de tráfico ahora administran correctamente los datos año tras año, lo que elimina las caídas engañosas en los límites de los años.

## 6-13 de febrero de 2026

### Nuevas funciones

- **Modo de mantenimiento**: Sites Optimizer ahora gestiona correctamente las ventanas de mantenimiento planificadas, mostrando un mensaje de estado claro en lugar de datos incompletos o engañosos durante el tiempo de inactividad.
- **Vista implementada para vínculos de fondo rotos**: los vínculos de fondo fijos ahora se rastrean en una ficha Implementada, agrupados por fecha, para que pueda ver el historial de corrección de un vistazo.
- **Sin CTA sobre la oportunidad de plegado**: un nuevo tipo de oportunidad muestra páginas en las que no se ve un call-to-action claro sobre el pliegue, lo que le ayuda a identificar y mejorar páginas con bajo potencial de conversión.
- **Integración de Jira para accesibilidad y contraste de color (acceso anticipado)**: las oportunidades de accesibilidad de Forms y Contraste de color ahora se pueden vincular directamente a los tickets de Jira para optimizar el seguimiento de problemas dentro del flujo de trabajo existente.

### Mejoras

- **Vistas implementadas para etiquetas y seguridad de Meta**: las oportunidades de etiquetas y seguridad de Meta ahora incluyen fichas implementadas agrupadas por fecha, coherentes con otros tipos de oportunidades.
- **Seguimiento de implementación de texto alternativo** — &quot;Marcar como implementado&quot; ya está disponible para correcciones de texto alternativo y el texto alternativo editado manualmente se conserva durante las ejecuciones de reanálisis.

## Del 26 de enero al 6 de febrero de 2026

### Nuevas funciones

- **Vista implementada para Canonical y Hreflang**: los cambios en las oportunidades Canonical y Hreflang ahora se agrupan por fecha de implementación en una ficha Implementado, lo que le proporciona un historial claro de lo que se ha corregido y cuándo.
- **Exportación de CSV**: ahora puede exportar a CSV los datos de oportunidad para las oportunidades de High Organic Low CTR y Forms para el análisis y la creación de informes sin conexión.
- **Oportunidades favoritas**: inicia cualquier oportunidad desde el encabezado para agregarla a tus favoritos, lo que hace que sea más rápido volver a las oportunidades en las que estás trabajando activamente.
- **Vista implementada para cadenas de redireccionamiento**: ahora las correcciones de cadenas de redireccionamiento se pueden marcar como Implementadas directamente desde la página de detalles.

### Mejoras

- **Estimaciones de costos de banners de cookies mejoradas** — Los cálculos de costos para la oportunidad de Banner de cookies se han refinado para lograr una mayor precisión.

## 16-23 de enero de 2026

### Nuevas funciones

- **Monitor de estado del sitio (disponibilidad general)**: el Monitor de estado del sitio ya está disponible para todos los clientes y proporciona una vista continua del estado de rendimiento del sitio. Los nuevos sitios se configuran automáticamente al incorporarse.
- **Compatibilidad con sitios de subrutas**: los sitios con ámbitos de subrutas de URL específicas ahora son totalmente compatibles con el Monitor de estado del sitio.

### Mejoras

- **Avisos de suficiencia de datos procesables**: las oportunidades de tráfico de pago con menos de 1000 vistas de página ahora muestran un aviso de suficiencia de datos, lo que le ayuda a enfocar los esfuerzos de optimización donde los datos de tráfico tienen significado estadístico.
- **Validación flexible de títulos de Meta**: se ha reducido el requisito mínimo de caracteres para los metatítulos, lo que le proporciona más flexibilidad para crear títulos de páginas concisos.
- **Diálogo localizado de novedades**: el cuadro de diálogo de anuncios de funciones en la aplicación ahora se muestra en su idioma preferido.
- **Insignia publicada**: las variaciones en la oportunidad de CTR baja y orgánica alta que se han implementado ahora muestran una insignia &quot;Publicada&quot;, lo que facilita distinguir los cambios activos de los pendientes.
- **Vínculos de solicitud de extracción en Accesibilidad**: la ficha Implementada de la oportunidad de accesibilidad ahora muestra la dirección URL de solicitud de extracción asociada para cada corrección, lo que facilita el seguimiento de los cambios en el historial de control de código fuente.
