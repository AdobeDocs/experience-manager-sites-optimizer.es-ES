---
title: Comprobación preliminar de medios y auditoría de movimiento
description: Obtenga información acerca de la auditoría de medios y movimiento en Comprobación preliminar para AEM Sites Optimizer.
badgePreflightAccessibility: label="Comprobación preliminar - Accesibilidad" type="Caution" url="../accessibility.md" tooltip="Comprobación preliminar - Accesibilidad"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '635'
ht-degree: 0%
---
# Comprobación preliminar: auditoría de medios y movimiento

La auditoría **Medios y movimiento** identifica el contenido que se mueve, parpadea o actualiza por sí solo.

## Por qué es importante

El contenido parpadeante distrae a las personas con discapacidades cognitivas y de atención, y puede ser difícil de leer. Una página que se actualiza o redirige con un temporizador puede alejar a las personas antes de que terminen de leer y puede hacer que los usuarios del lector de pantalla pierdan su lugar.

## Lo que comprueba la auditoría

La auditoría informa de una oportunidad para cada uno de los problemas siguientes:

* **Texto parpadeante y desplazable:** `<blink>` y `<marquee>` elementos.
* **Actualización temporizada:** un elemento `<meta http-equiv="refresh">` que vuelve a cargar la página o redirige a otra página después de un retraso.

La auditoría cubre los siguientes criterios de éxito WCAG: 2.2.1 Tiempo ajustable; 2.2.2 Pausar, parar, ocultar.

## Cómo se comprueba la página

* La auditoría comprueba la página a medida que se procesa sin el editor, en una ventana de explorador de tamaño de escritorio (1920 × 1080 píxeles).
* Se comprueba toda la página, incluido el contenido de la plantilla de página, como el encabezado, la navegación y el pie de página, y el contenido que los scripts agregan a la página, como un banner de cookie.
* El contenido dentro de marcos (`<iframe>`), como vídeos incrustados, formularios y mapas, no está marcado.

## Sugerencias

Cada oportunidad incluye una **descripción** del problema, la **regla WCAG** relacionada, que se vincula a la explicación del W3C del criterio de éxito, y su **nivel WCAG**. Debajo de ellos, una lista como **Corregir cualquiera de los siguientes** explica qué cambiar. La auditoría de medios y movimiento no genera sugerencias de IA.

## Limitaciones conocidas

* **Solo comprobaciones automatizadas:** la auditoría encuentra problemas que se pueden detectar automáticamente. Una página sin oportunidades no es necesariamente totalmente accesible, por lo que debe probarla también manualmente, por ejemplo, con un teclado y un lector de pantalla.
* **Subtítulos:** si los vídeos tienen subtítulos, necesita que los revise una persona y, actualmente, la comprobación preliminar no lo comunica. Las descripciones de audio y las transcripciones tampoco se comprueban.
* **Reproducción automática de audio:** `<video>` y `<audio>` elementos que reproducen sonido automáticamente solo pueden ser confirmados por una persona, y la comprobación preliminar no los informa actualmente. Asegúrese de que las personas puedan detener o silenciar el audio que se reproduce durante más de 3 segundos.
* **Animaciones y carruseles:** las animaciones CSS, las imágenes animadas, los carruseles de avance automático y otro contenido en movimiento no están marcados. Asegúrese de que las personas puedan pausarlo, detenerlo u ocultarlo.
* **Fotogramas:** reproductores multimedia incrustados en fotogramas (`<iframe>`), como vídeos incrustados, no están marcados.
* **Resalte de editor universal:** aún no se admite el resaltado para esta auditoría. Utilice el texto del elemento o el selector de CSS para localizarlo.

## Cómo resolver

1. En el panel de resultados, expanda **Accesibilidad** y seleccione **Medios y movimiento** para revisar sus oportunidades.
1. Revise la descripción, la regla WCAG y la lista de qué corregir. Utilice el navegador de instancias para recorrer cada elemento afectado.
1. Busque el elemento con **Resaltar en la página** o con el texto o el selector de CSS mostrado en la sección **Elemento**.
1. Actualice el contenido, el componente o la plantilla de la página responsable del problema:
   * **Texto parpadeante y desplazable:** reemplaza a `<blink>` y `<marquee>` con contenido estático o con movimiento que las personas puedan pausar.
   * **Actualización temporizada:** quitar la actualización retrasada. En su lugar, redirija en el servidor o permita que las personas elijan cuándo continuar.
1. Ejecute **Volver a analizar** para volver a comprobar la página después de realizar los cambios.

El funcionamiento de **Resaltar en la página** depende de dónde ejecute la comprobación preliminar:

* **Edge Delivery Services:** cuando la comprobación preliminar encuentra el elemento en la página, se desplaza hasta el elemento y lo describe.
* **Editor de páginas de AEM Sites y Managed Services de Adobe (AMS):** cuando la comprobación preliminar encuentra el elemento en la página, se desplaza al elemento y lo describe. El resaltado requiere **Editar modo**.
* **Editor universal:** aún no se admite el resaltado para esta auditoría. Utilice el texto o el selector de CSS de la sección **Element** para encontrar el elemento.

Para obtener más información, consulte [Resaltar en la página](../../audit-results.md#highlight-on-page).

Para obtener información sobre cómo revisar y resolver oportunidades, consulte [Resultados de auditoría en comprobaciones](../../audit-results.md).
