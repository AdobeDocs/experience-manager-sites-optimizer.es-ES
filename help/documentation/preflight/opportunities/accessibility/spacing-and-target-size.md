---
title: Espaciado de comprobación preliminar y auditoría de tamaño de destino
description: Obtenga información acerca de la auditoría de espaciado y tamaño de destino en Comprobación preliminar para AEM Sites Optimizer.
badgePreflightAccessibility: label="Comprobación preliminar - Accesibilidad" type="Caution" url="../accessibility.md" tooltip="Comprobación preliminar - Accesibilidad"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '750'
ht-degree: 0%
---
# Comprobación preliminar: auditoría de espaciado y tamaño de destino

La auditoría **Espaciado y tamaño de destino** comprueba que las personas pueden ajustar el espaciado del texto y ampliar la página, y que los destinos táctiles son lo suficientemente grandes o tienen espacio suficiente alrededor de ellos.

## Por qué es importante

Las personas con visión reducida aumentan o aumentan el tamaño del texto, y las personas con dislexia a menudo aumentan el espaciado entre letras, palabras o líneas para leer más fácilmente. Las personas con deficiencias motoras, y cualquier persona que utilice una pantalla táctil, necesitan controles lo suficientemente grandes como para activarlos sin golpear a un control vecino por error.

## Lo que comprueba la auditoría

La auditoría informa de una oportunidad para cada uno de los problemas siguientes:

* **Espaciado de texto bloqueado por estilos en línea:** `letter-spacing`, `word-spacing` o `line-height` establecido con `!important` en el atributo `style` de un elemento a menos que el WCAG de espaciado indica que las personas deben poder aplicarlo (espaciado de letras 0,12 veces el tamaño de fuente, espaciado de palabras 0,16 veces y alto de línea 1,5 veces), lo que impide que las personas lo aumenten con su propia hoja de estilos. El alto de línea sólo se comprueba en el texto que se ajusta a más de una línea.
* **Zoom deshabilitado:** un elemento de la ventanilla `<meta>` con `user-scalable=no` o `maximum-scale` debajo de , lo cual impide el zoom.
* **Destinos de contacto pequeño:** botones, vínculos y otros controles de menos de 24 por 24 píxeles CSS que no tienen espacio suficiente alrededor. Se aplican excepciones WCAG, como vínculos dentro de una frase.

La auditoría cubre los siguientes criterios de éxito de WCAG: 1.4.4 Cambiar el tamaño del texto; 1.4.12 Espaciado del texto; 2.5.8 Tamaño de destino (mínimo).

## Cómo se comprueba la página

* La auditoría comprueba la página a medida que se procesa sin el editor, en una ventana de explorador de tamaño de escritorio (1920 × 1080 píxeles).
* Se comprueba toda la página, incluido el contenido de la plantilla de página, como el encabezado, la navegación y el pie de página, y el contenido que los scripts agregan a la página, como un banner de cookie.
* El contenido dentro de marcos (`<iframe>`), como vídeos incrustados, formularios y mapas, no está marcado.
* Los tamaños de destino se miden con el tamaño de la ventana del escritorio de 1920 × 1080 píxeles.

## Sugerencias

Cada oportunidad incluye una **descripción** del problema, la **regla WCAG** relacionada, que se vincula a la explicación del W3C del criterio de éxito, y su **nivel WCAG**. Debajo de ellos, una lista como **Corregir cualquiera de los siguientes** explica qué cambiar. La auditoría de espaciado y tamaño de destino no genera sugerencias de IA.

## Limitaciones conocidas

* **Solo comprobaciones automatizadas:** la auditoría encuentra problemas que se pueden detectar automáticamente. Una página sin oportunidades no es necesariamente totalmente accesible, por lo que debe probarla también manualmente, por ejemplo, con un teclado y un lector de pantalla.
* **Solo tamaño de escritorio:** los diseños de móviles y tabletas no están marcados, por lo que no se informa de los controles que son más pequeños en pantallas pequeñas.
* **No se informa del espaciado en las hojas de estilo:** el espaciado bloqueado con `!important` en una hoja de estilo, en lugar de en un atributo `style` en línea.
* **Cambio de tamaño del texto y de reflujo:** no se comprueba cómo se desplaza la página a niveles de zoom altos o con texto ampliado.
* **Fotogramas:** el contenido dentro de los fotogramas (`<iframe>`) no está marcado.
* **Resalte de editor universal:** aún no se admite el resaltado para esta auditoría. Utilice el texto del elemento o el selector de CSS para localizarlo.

## Cómo resolver

1. En el panel de resultados, expanda **Accesibilidad** y seleccione **Espaciado y tamaño de destino** para revisar sus oportunidades.
1. Revise la descripción, la regla WCAG y la lista de qué corregir. Utilice el navegador de instancias para recorrer cada elemento afectado.
1. Busque el elemento con **Resaltar en la página** o con el texto o el selector de CSS mostrado en la sección **Elemento**.
1. Actualice el contenido, el componente o la plantilla de la página responsable del problema:
   * **Espaciado del texto:** quita `!important` de los estilos en línea `letter-spacing`, `word-spacing` y `line-height`, o establece al menos los valores WCAG.
   * **Zoom:** quita `user-scalable=no` y cualquier `maximum-scale` debajo de 2 del elemento de la ventanilla `<meta>`.
   * **Destinos de pequeño contacto:** hacen que el control tenga al menos 24 por 24 píxeles CSS, o agregan espacio a su alrededor para que su destino no se superponga a uno vecino.
1. Ejecute **Volver a analizar** para volver a comprobar la página después de realizar los cambios.

El funcionamiento de **Resaltar en la página** depende de dónde ejecute la comprobación preliminar:

* **Edge Delivery Services:** cuando la comprobación preliminar encuentra el elemento en la página, se desplaza hasta el elemento y lo describe.
* **Editor de páginas de AEM Sites y Managed Services de Adobe (AMS):** cuando la comprobación preliminar encuentra el elemento en la página, se desplaza al elemento y lo describe. El resaltado requiere **Editar modo**.
* **Editor universal:** aún no se admite el resaltado para esta auditoría. Utilice el texto o el selector de CSS de la sección **Element** para encontrar el elemento.

Para obtener más información, consulte [Resaltar en la página](../../audit-results.md#highlight-on-page).

Para obtener información sobre cómo revisar y resolver oportunidades, consulte [Resultados de auditoría en comprobaciones](../../audit-results.md).
