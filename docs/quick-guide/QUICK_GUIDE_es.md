<p align="center"><img src="../img/logo.png" width="96" alt="SmartAstro logo"></p>

<h1 align="center">SmartAstro · Guía rápida</h1>

<p align="center"><b>De una imagen apilada de tu telescopio inteligente a una astrofoto terminada en pocos clics.</b><br>
Ejemplo en toda esta guía: <b>NGC 2237, la nebulosa Roseta</b>, toma de banda dual, terminada con el aspecto Hubble <b>«Soft»</b>.</p>

🌐 [English](README.md) · [Deutsch](QUICK_GUIDE_de.md) · [Español](QUICK_GUIDE_es.md) · [Français](QUICK_GUIDE_fr.md) · [简体中文](QUICK_GUIDE_zh.md)

---

## Contenido

- [1. Antes de empezar](#1-antes-de-empezar)
- [2. Primer inicio](#2-primer-inicio)
  - [2.1 Elige tu idioma](#21-elige-tu-idioma)
  - [2.2 Programas externos](#22-programas-externos)
- [3. Camino 1: el camino rápido (flujo automático)](#3-camino-1-el-camino-rápido-flujo-automático)
  - [3.1 Abre tu imagen](#31-abre-tu-imagen)
  - [3.2 Inicia el flujo automático](#32-inicia-el-flujo-automático)
  - [3.3 Guardar y exportar](#33-guardar-y-exportar)
- [4. Camino 2: paso a paso](#4-camino-2-paso-a-paso)
  - [4.1 Cómo funciona un paso](#41-cómo-funciona-un-paso)
  - [4.2 El último paso: guarda tu resultado](#42-el-último-paso-guarda-tu-resultado)
- [5. Conviene saber](#5-conviene-saber)

---

## 1. Antes de empezar

Descarga el `SmartAstro.exe` más reciente de la página **Releases** de este repositorio e inícialo con un doble clic. No hace falta instalar nada.

> **Windows SmartScreen:** SmartAstro es un programa gratuito y no está firmado con un certificado de pago. En el primer inicio Windows puede mostrar *«Windows protegió su PC»*. Haz clic en **Más información** y después en **Ejecutar de todas formas**. Solo hay que hacerlo una vez.

Lo que necesitas: una imagen apilada de tu telescopio inteligente (FITS, TIFF, PNG o JPG). Un archivo FITS directamente del telescopio (todavía *lineal*, es decir, muy oscuro) da los mejores resultados.

<!-- pagebreak -->

## 2. Primer inicio

En el primer inicio SmartAstro hace dos preguntas breves. Después siempre abre directamente la ventana principal.

### 2.1 Elige tu idioma

<img src="../img/es/first_language.png" align="right" width="340" alt="2.1 Elige tu idioma">

Elige tu idioma en la lista y confirma. Puedes cambiarlo en cualquier momento en **Ajustes › Idioma** (se aplica tras reiniciar).

### 2.2 Programas externos

SmartAstro hace la mayor parte del trabajo por sí mismo. Algunos pasos pueden usar además programas conocidos, gratuitos o de pago. En el primer inicio SmartAstro los busca en tu ordenador y muestra lo que ha encontrado:

<p align="center"><img src="../img/es/first_found.png" width="400" alt="2.2 Programas externos"> <img src="../img/es/tools_dialog.png" width="470" alt="2.2 Programas externos"></p>

- ✓ verde: encontrado y listo para usar.
- ✗ rojo: no encontrado. El enlace **Descargar** abre la página del fabricante. Todos los pasos funcionan también sin estos programas; solo tienes menos herramientas para elegir.
- RC Astro es un producto de pago y totalmente opcional.

Haz clic en **Continuar a los ajustes** y se abre la ventana **Programas externos**. Aquí puedes comprobar o cambiar las rutas. **Buscar** vuelve a buscar, **…** te deja elegir el archivo del programa a mano y **Probar** procesa una pequeña imagen de prueba para que sepas que todo funciona. Puedes volver a abrir esta ventana en cualquier momento en **Ajustes › Programas externos**.

<!-- pagebreak -->

## 3. Camino 1: el camino rápido (flujo automático)

El flujo automático ejecuta todos los pasos por sí solo, siempre con los valores que SmartAstro mide en tu imagen. Es el camino más rápido hacia un buen resultado.

### 3.1 Abre tu imagen

<img src="../img/quick/es/start_page.png" align="right" width="440" alt="3.1 Abre tu imagen">

Simplemente **arrastra tu archivo a la ventana** o haz clic en el gran campo del centro. También puedes usar **Archivo › Abrir imagen(es)** (Ctrl+O).

Las imágenes de banda dual se reconocen por el archivo. El aspecto Hubble se activa entonces automáticamente; para un único archivo de banda dual SmartAstro elige la variante **Soft**.

### 3.2 Inicia el flujo automático

El flujo automático se puede iniciar desde dos lugares:

| Dónde | Botón |
|---|---|
| Barra de menús, siempre visible | <img src="../img/quick/es/btn_auto.png" height="30" alt="3.2 Inicia el flujo automático"> |
| Página de inicio, antes de abrir una imagen | **Iniciar flujo automático** |

<img src="../img/quick/es/auto_dialog.png" align="right" width="440" alt="3.2 Inicia el flujo automático">

Se abre la ventana del flujo automático:

1. **Elegir archivos …** o **Elegir carpeta …**: una imagen o una carpeta entera de archivos FITS. Los archivos del mismo objeto tomados con distintos filtros se combinan en una sola imagen.
2. Elige los ajustes: **Ajustes recomendados** (lo mejor para empezar), **Últimos ajustes** o **Abrir ajustes** para activar o desactivar pasos concretos y elegir herramientas.
3. Para la nebulosa Roseta comprueba que el paso **Aspecto Hubble** usa **Soft**.
4. Opcional: **Conservar todos los pasos intermedios**. Así cada paso se guarda como instantánea y la imagen se abre después en la ventana principal, de modo que aún puedes cambiar pasos concretos.
5. Haz clic en **Aplicar**. SmartAstro muestra el progreso y una estimación del tiempo y del espacio en disco necesarios.

### 3.3 Guardar y exportar

Cuando el flujo automático termina, los resultados están en la carpeta **SmartAstro Ergebnisse** junto a tu imagen: la imagen terminada en **JPG, PNG, TIFF o FITS**, si quieres una imagen **antes/después** (el apilado original junto al resultado) y una **imagen del flujo de trabajo** que muestra cada paso como una pequeña miniatura.

<p align="center"><img src="../img/quick/es/rosette_window.jpg" width="520" alt="La nebulosa Roseta terminada en la ventana principal"> <img src="../img/quick/es/export_dialog.png" width="330" alt="Ventana de exportación"></p>

Si conservaste los pasos intermedios, la imagen está abierta en la ventana principal. Haz clic arriba a la derecha en **Guardar resultado** (Ctrl+E):

<p align="center"><img src="../img/quick/es/btn_save.png" height="34" alt="3.3 Guardar y exportar"></p>

- **Formato**: JPG o PNG para compartir, TIFF para imprimir, FITS para seguir trabajando en otros programas (con coordenadas celestes, sin rótulos).
- **Tamaño**: resolución completa o tamaños habituales como 4K, web y foros, Full HD o Instagram.
- **En la imagen**: nombres de objetos, cuadrícula, escala, tu firma y un cuadro de información pueden dibujarse en archivos JPG y PNG. Se configuran en el menú **Salida**.

<!-- pagebreak -->

## 4. Camino 2: paso a paso

Si quieres ver y decidir cada paso tú mismo, recorre las fases de la izquierda. No necesitas entender cada control deslizante: cada paso se abre con los valores que SmartAstro recomienda para tu imagen.

### 4.1 Cómo funciona un paso

<img src="../img/quick/es/rosette_stretch.jpg" align="right" width="460" alt="4.1 Cómo funciona un paso">

1. **Fases** (arriba a la izquierda): Preparar, Calibrar, Aclarar, Estirar, Color, Pulir. Las pequeñas constelaciones se llenan de estrellas a medida que terminas pasos.
2. Debajo, los **pasos** de la fase elegida.
3. **Opciones** del paso: elige una herramienta y, si quieres, mueve los controles. Las herramientas en vivo muestran cada cambio en la imagen al instante.
4. Haz clic en **Aplicar**. El paso se calcula y te quedas en él, para comparar y ajustar. El botón **Paso siguiente** queda resaltado.
5. Si vuelves a mover un control, **Aplicar** se resalta de nuevo. Cuando estés satisfecho, haz clic en **Paso siguiente**.

Cada resultado se guarda como **instantánea** en la columna de la derecha. Un clic en una instantánea vuelve a mostrar ese estado; **Ctrl+Z** deshace el último paso.

### 4.2 El último paso: guarda tu resultado

<img src="../img/quick/es/rosette_done.jpg" align="right" width="380" alt="4.2 El último paso: guarda tu resultado">

Tras el último paso (**Devolver estrellas**) SmartAstro te indica que tu imagen está terminada:

- **Guardar resultado …** abre la ventana de exportación del apartado 3.3.
- **Sacarle aún más partido**: nombres de objetos, firma, cuadro de información, imagen del flujo de trabajo e imagen antes/después.
- **Volver al último paso** si quieres cambiar algo.

Consejo: **Archivo › Guardar proyecto** (Ctrl+S) conserva todas las instantáneas, para que más tarde puedas seguir exactamente donde lo dejaste.

## 5. Conviene saber

- **Ayudas emergentes**: deja el ratón sobre cualquier botón o control para ver una breve explicación. Se pueden desactivar en **Ver**.
- La **comparación A/B** (Ctrl+B) muestra un deslizador antes/después en la imagen; **A la ventana de comparación** (Ctrl+K) abre un estado en su propia ventana.
- **Flujos de trabajo**: tu propio orden de pasos, herramientas y valores se puede guardar en **Flujo de trabajo › Guardar flujo de trabajo**.
- El manual completo explica cada menú, cada paso y cada control: consulta el [manual](../manual/MANUAL_es.md).

<p align="center"><sub>SmartAstro es software gratuito. Los programas de terceros mencionados (GraXpert, Cosmic Clarity, RC Astro, StarNet) pertenecen a sus fabricantes.</sub></p>
