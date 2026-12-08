---
title: Comprobación preliminar de auditoría de etiquetas ARIA
description: Obtenga información acerca de la auditoría de etiquetas ARIA en Comprobación preliminar para AEM Sites Optimizer.
badgePreflightAccessibility: label="Comprobación preliminar - Accesibilidad" type="Caution" url="../accessibility.md" tooltip="Comprobación preliminar - Accesibilidad"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '999'
ht-degree: 0%
---
# Comprobación preliminar - Auditoría de etiquetas ARIA

La auditoría **etiquetas ARIA** identifica elementos que las tecnologías de asistencia no pueden identificar ni anunciar correctamente: controles y vínculos sin un nombre accesible, campos de formulario sin etiqueta, marcado ARIA no válido y listas que no están estructuradas correctamente.

## Por qué es importante

Los lectores de pantalla y otras tecnologías de asistencia anuncian cada elemento por su nombre, función y estado. Un botón que muestra solo un icono, un vínculo sin texto o un campo de formulario sin una etiqueta se anuncia como &quot;botón&quot;, &quot;vínculo&quot; o &quot;editar texto&quot;, para que las personas no puedan decir lo que hace. El marcado de ARIA no válido puede ser peor que ninguno: puede anunciar la función incorrecta u ocultar contenido de tecnologías de asistencia por completo. Los nombres y la estructura correctos permiten a todos comprender y utilizar la página.

## Lo que comprueba la auditoría

La auditoría informa de una oportunidad para cada uno de los siguientes tipos de problemas:

* **Faltan nombres accesibles:** botones, vínculos, botones de imagen, listas de selección, `<summary>` elementos, marcos, `<object>` elementos, áreas de mapa de imagen y widgets de ARIA como pestañas, información sobre herramientas, toggles, medidores y barras de progreso que no tienen nombre que las tecnologías de asistencia puedan anunciar.
* **Campos de formulario:** campos sin etiqueta y `autocomplete` valores que no son válidos.
* **Marcado ARIA no válido:** roles que no existen o que están obsoletos; atributos mal escritos, con valores no válidos, no permitidos para el elemento o su rol o que faltan cuando el rol los requiere; y roles utilizados sin los roles principal o secundario que requieren.
* **Contenido oculto de tecnologías de asistencia:** `aria-hidden="true"` en el cuerpo de la página y elementos ocultos que aún pueden recibir el foco del teclado.
* **Estructura de lista y control:** listas (`<ul>`, `<ol>` y `<dl>`) que contienen elementos que no deberían, elementos de lista fuera de una lista y controles interactivos anidados dentro de otros controles interactivos.

La auditoría cubre los siguientes criterios de éxito de WCAG: 1.1.1 Contenido no textual; 1.3.1 Información y relaciones; 1.3.5 Identificar propósito de entrada; 2.4.4 Objetivo de vínculo (en contexto); 4.1.2 Nombre, función, valor.

## Cómo se comprueba la página

* La auditoría comprueba la página a medida que se procesa sin el editor, en una ventana de explorador de tamaño de escritorio (1920 × 1080 píxeles).
* Se comprueba toda la página, incluido el contenido de la plantilla de página, como el encabezado, la navegación y el pie de página, y el contenido que los scripts agregan a la página, como un banner de cookie.
* El contenido dentro de marcos (`<iframe>`), como vídeos incrustados, formularios y mapas, no está marcado.

## Sugerencias

Cada oportunidad incluye una **descripción** del problema, la **regla WCAG** relacionada, que se vincula a la explicación del W3C del criterio de éxito, y su **nivel WCAG**. Debajo de ellos, una lista como **Corregir cualquiera de los siguientes** explica qué cambiar. La auditoría de etiquetas de ARIA no genera sugerencias de IA.

## Si un elemento marcado le parece correcto

Si una oportunidad no coincide con lo que espera, suele ser por una de las siguientes razones:

* **El elemento forma parte de la plantilla de página o es un componente compartido.** Los elementos del encabezado, la navegación y el pie de página se comprueban junto con el contenido. La corrección de la plantilla o el componente resuelve el problema en todas las páginas que lo utilizan.
* **El elemento proviene de un script de terceros.** También se comprueban los titulares de cookies y otro contenido que los scripts agregan a la página, a menos que esté dentro de un marco. Soluciónelos en la configuración de la herramienta o póngase en contacto con su proveedor.
* **El nombre se muestra visualmente, pero no está disponible para las tecnologías de asistencia.** Un icono, una fuente de icono o el texto de una imagen de fondo CSS no asignan un nombre a un elemento. Agregue texto que puedan leer las tecnologías de asistencia, como una etiqueta de accesibilidad.

## Limitaciones conocidas

* **Solo comprobaciones automatizadas:** la auditoría encuentra problemas que se pueden detectar automáticamente. Una página sin oportunidades no es necesariamente totalmente accesible, por lo que debe probarla también manualmente, por ejemplo, con un teclado y un lector de pantalla.
* **Calidad del nombre:** la auditoría comprueba que un elemento tiene un nombre, no que el nombre sea significativo. No se informa de ningún botón denominado &quot;Haga clic aquí&quot;. Revise los nombres manualmente.
* **Comprobaciones que deben revisarse:** algunos problemas sólo pueden ser confirmados por una persona y, actualmente, la comprobación preliminar no los comunica: campos de formulario con más de una etiqueta, identificadores utilizados por atributos ARIA y etiquetas que no son únicas, marcos con el mismo título y atributos de `aria-braille` sin un equivalente que no sea en braille.
* **Fotogramas:** el contenido dentro de los fotogramas (`<iframe>`) no está marcado.
* **Resalte de editor universal:** aún no se admite el resaltado para esta auditoría. Utilice el texto del elemento o el selector de CSS para localizarlo.

## Cómo resolver

1. En el panel de resultados, expanda **Accesibilidad** y seleccione **etiquetas ARIA** para revisar sus oportunidades.
1. Revise la descripción, la regla WCAG y la lista de qué corregir. Utilice el navegador de instancias para recorrer cada elemento afectado.
1. Busque el elemento con **Resaltar en la página** o con el texto o el selector de CSS mostrado en la sección **Elemento**.
1. Actualice el contenido, el componente o la plantilla de la página responsable del problema:
   * **Falta un nombre accesible:** agregue texto visible o un nombre accesible como la etiqueta de accesibilidad del componente, `aria-label` o `aria-labelledby`. El nombre debe describir lo que hace el control o a dónde va el vínculo.
   * **Campo de formulario:** asocie el campo con un `<label>` visible y use un valor `autocomplete` válido.
   * **ARIA no válida:** corrige o quita el rol o atributo. Los elementos nativos de HTML, como `<button>` y `<nav>`, a menudo no necesitan ningún ARIA.
   * **Contenido enfocable oculto:** quitar `aria-hidden="true"` o hacer que los elementos ocultos no se puedan enfocar.
   * **Estructura:** mantiene solamente elementos de lista directamente dentro de listas, coloca elementos de lista dentro de una lista y no anida controles interactivos.
1. Ejecute **Volver a analizar** para volver a comprobar la página después de realizar los cambios.

El funcionamiento de **Resaltar en la página** depende de dónde ejecute la comprobación preliminar:

* **Edge Delivery Services:** cuando la comprobación preliminar encuentra el elemento en la página, se desplaza hasta el elemento y lo describe.
* **Editor de páginas de AEM Sites y Managed Services de Adobe (AMS):** cuando la comprobación preliminar encuentra el elemento en la página, se desplaza al elemento y lo describe. El resaltado requiere **Editar modo**.
* **Editor universal:** aún no se admite el resaltado para esta auditoría. Utilice el texto o el selector de CSS de la sección **Element** para encontrar el elemento.

Para obtener más información, consulte [Resaltar en la página](../../audit-results.md#highlight-on-page).

Para obtener información sobre cómo revisar y resolver oportunidades, consulte [Resultados de auditoría en comprobaciones](../../audit-results.md).
