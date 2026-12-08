---
title: Auditoría de acceso de teclado de comprobación preliminar
description: Obtenga información acerca de la auditoría de acceso al teclado en Comprobación preliminar para AEM Sites Optimizer.
badgePreflightAccessibility: label="Comprobación preliminar - Accesibilidad" type="Caution" url="../accessibility.md" tooltip="Comprobación preliminar - Accesibilidad"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '622'
ht-degree: 0%
---
# Comprobación preliminar - Auditoría de acceso al teclado

La auditoría de **Acceso mediante teclado** identifica las áreas desplazables que las personas que usan un teclado no pueden alcanzar ni desplazarse.

## Por qué es importante

Muchas personas navegan por la web con un teclado en lugar de un ratón, incluidas las personas con deficiencias motoras, las personas que utilizan lectores de pantalla y las personas que utilizan dispositivos de conmutación. Se desplazan por una página con las teclas de tabulación y flecha, de modo que el contenido que no puede recibir el foco del teclado es contenido que no puede utilizarse.

## Lo que comprueba la auditoría

La auditoría informa de una oportunidad para el siguiente problema:

* **Áreas de desplazamiento sin acceso de teclado:** un área con su propia barra de desplazamiento que no puede recibir el enfoque y que no contiene nada enfocable, de modo que los usuarios del teclado no pueden desplazarse por ella.

La auditoría cubre los siguientes criterios de éxito WCAG: 2.1.1 Teclado.

## Cómo se comprueba la página

* La auditoría comprueba la página a medida que se procesa sin el editor, en una ventana de explorador de tamaño de escritorio (1920 × 1080 píxeles).
* Se comprueba toda la página, incluido el contenido de la plantilla de página, como el encabezado, la navegación y el pie de página, y el contenido que los scripts agregan a la página, como un banner de cookie.
* El contenido dentro de marcos (`<iframe>`), como vídeos incrustados, formularios y mapas, no está marcado.

## Sugerencias

Cada oportunidad incluye una **descripción** del problema, la **regla WCAG** relacionada, que se vincula a la explicación del W3C del criterio de éxito, y su **nivel WCAG**. Debajo de ellos, una lista como **Corregir cualquiera de los siguientes** explica qué cambiar. La auditoría de acceso al teclado no genera sugerencias de IA.

## Limitaciones conocidas

* **Solo comprobaciones automatizadas:** la auditoría encuentra problemas que se pueden detectar automáticamente. Una página sin oportunidades no es necesariamente totalmente accesible, por lo que debe probarla también manualmente, por ejemplo, con un teclado y un lector de pantalla.
* **Comprobaciones que deben revisarse:** algunos problemas sólo pueden ser confirmados por una persona y, actualmente, la comprobación preliminar no los comunica: si la página ofrece un vínculo omitido, puntos de referencia o encabezados para evitar bloques repetidos, e imágenes que utilizan un mapa de imagen del lado del servidor (el atributo `ismap`), cuyos vínculos sólo funcionan con un mouse (ratón).
* **Orden de enfoque, enfoque visible y trampas para el teclado:** estas no se comprueban automáticamente. Pruébelos desplazándose por la página con el tabulador.
* **Fotogramas:** el contenido dentro de los fotogramas (`<iframe>`) no está marcado, por lo que no se informa de ningún fotograma con `tabindex="-1"` que mantenga su contenido enfocable fuera del orden de tabulación.
* **Resalte de editor universal:** aún no se admite el resaltado para esta auditoría. Utilice el texto del elemento o el selector de CSS para localizarlo.

## Cómo resolver

1. En el panel de resultados, expanda **Accesibilidad** y seleccione **Acceso mediante teclado** para revisar sus oportunidades.
1. Revise la descripción, la regla WCAG y la lista de qué corregir. Utilice el navegador de instancias para recorrer cada elemento afectado.
1. Busque el elemento con **Resaltar en la página** o con el texto o el selector de CSS mostrado en la sección **Elemento**.
1. Actualice el contenido, el componente o la plantilla de la página responsable del problema:
   * **Área de desplazamiento:** haga que el área sea enfocable, por ejemplo, con `tabindex="0"` y un nombre accesible, o asegúrese de que contenga contenido enfocable.
1. Ejecute **Volver a analizar** para volver a comprobar la página después de realizar los cambios.

El funcionamiento de **Resaltar en la página** depende de dónde ejecute la comprobación preliminar:

* **Edge Delivery Services:** cuando la comprobación preliminar encuentra el elemento en la página, se desplaza hasta el elemento y lo describe.
* **Editor de páginas de AEM Sites y Managed Services de Adobe (AMS):** cuando la comprobación preliminar encuentra el elemento en la página, se desplaza al elemento y lo describe. El resaltado requiere **Editar modo**.
* **Editor universal:** aún no se admite el resaltado para esta auditoría. Utilice el texto o el selector de CSS de la sección **Element** para encontrar el elemento.

Para obtener más información, consulte [Resaltar en la página](../../audit-results.md#highlight-on-page).

Para obtener información sobre cómo revisar y resolver oportunidades, consulte [Resultados de auditoría en comprobaciones](../../audit-results.md).
