---
title: Auditoría de tablas de datos de comprobaciones
description: Obtenga información acerca de la auditoría Tablas de datos en Comprobación preliminar para AEM Sites Optimizer.
badgePreflightAccessibility: label="Comprobación preliminar - Accesibilidad" type="Caution" url="../accessibility.md" tooltip="Comprobación preliminar - Accesibilidad"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '602'
ht-degree: 0%
---
# Comprobación preliminar: auditoría de tablas de datos

La auditoría **Tablas de datos** comprueba que las celdas de tabla que nombran sus encabezados con el atributo `headers` apuntan a celdas de encabezado en la misma tabla.

## Por qué es importante

Cuando un usuario del lector de pantalla se desplaza por una tabla de datos, anuncia los encabezados de cada celda para que sepa qué significa cada valor. Cuando los encabezados y las celdas no están correctamente asociados, esos anuncios son incorrectos o faltan, y los datos de la tabla se vuelven difíciles de entender.

## Lo que comprueba la auditoría

La auditoría informa de una oportunidad para el siguiente problema:

* **Encabezados que hacen referencia a celdas incorrectas:** celdas cuyo atributo `headers` hace referencia a identificadores que no son celdas de encabezado (`<th>`) en la misma tabla.

La auditoría cubre los siguientes criterios de éxito de WCAG: 1.3.1 Información y relaciones.

## Cómo se comprueba la página

* La auditoría comprueba la página a medida que se procesa sin el editor, en una ventana de explorador de tamaño de escritorio (1920 × 1080 píxeles).
* Se comprueba toda la página, incluido el contenido de la plantilla de página, como el encabezado, la navegación y el pie de página, y el contenido que los scripts agregan a la página, como un banner de cookie.
* El contenido dentro de marcos (`<iframe>`), como vídeos incrustados, formularios y mapas, no está marcado.

## Sugerencias

Cada oportunidad incluye una **descripción** del problema, la **regla WCAG** relacionada, que se vincula a la explicación del W3C del criterio de éxito, y su **nivel WCAG**. Debajo de ellos, una lista como **Corregir cualquiera de los siguientes** explica qué cambiar. La auditoría de tablas de datos no genera sugerencias de IA.

## Limitaciones conocidas

* **Solo comprobaciones automatizadas:** la auditoría encuentra problemas que se pueden detectar automáticamente. Una página sin oportunidades no es necesariamente totalmente accesible, por lo que debe probarla también manualmente, por ejemplo, con un teclado y un lector de pantalla.
* **Celdas de encabezado sin celdas de datos:** Las celdas de encabezado que no describen ninguna celda de datos solo pueden ser confirmadas por una persona y, actualmente, la comprobación preliminar no las informa.
* **Tablas sin encabezados:** las tablas de datos que no tienen celdas de encabezado y los títulos escritos como celdas de tabla no están marcados.
* **Tablas de diseño:** no se comprueba si una tabla se usa para diseño o para datos.
* **Fotogramas:** el contenido dentro de los fotogramas (`<iframe>`) no está marcado.
* **Resalte de editor universal:** aún no se admite el resaltado para esta auditoría. Utilice el texto del elemento o el selector de CSS para localizarlo.

## Cómo resolver

1. En el panel de resultados, expanda **Accesibilidad** y seleccione **Tablas de datos** para revisar sus oportunidades.
1. Revise la descripción, la regla WCAG y la lista de qué corregir. Utilice el navegador de instancias para recorrer cada elemento afectado.
1. Busque el elemento con **Resaltar en la página** o con el texto o el selector de CSS mostrado en la sección **Elemento**.
1. Actualice el contenido, el componente o la plantilla de la página responsable del problema:
   * **Encabezados que hacen referencia a celdas incorrectas:** hacen que cada atributo `headers` haga referencia a los identificadores de las celdas de encabezado de la misma tabla, o bien usan `scope` en las celdas de encabezado en su lugar.
1. Ejecute **Volver a analizar** para volver a comprobar la página después de realizar los cambios.

El funcionamiento de **Resaltar en la página** depende de dónde ejecute la comprobación preliminar:

* **Edge Delivery Services:** cuando la comprobación preliminar encuentra el elemento en la página, se desplaza hasta el elemento y lo describe.
* **Editor de páginas de AEM Sites y Managed Services de Adobe (AMS):** cuando la comprobación preliminar encuentra el elemento en la página, se desplaza al elemento y lo describe. El resaltado requiere **Editar modo**.
* **Editor universal:** aún no se admite el resaltado para esta auditoría. Utilice el texto o el selector de CSS de la sección **Element** para encontrar el elemento.

Para obtener más información, consulte [Resaltar en la página](../../audit-results.md#highlight-on-page).

Para obtener información sobre cómo revisar y resolver oportunidades, consulte [Resultados de auditoría en comprobaciones](../../audit-results.md).
