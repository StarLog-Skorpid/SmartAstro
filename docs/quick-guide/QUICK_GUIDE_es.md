<p align="center"><img src="../img/logo.png" width="96" alt="SmartAstro"></p>

<h1 align="center">SmartAstro · Guía rápida</h1>

🌐 [English](README.md) · [Deutsch](QUICK_GUIDE_de.md) · [Español](QUICK_GUIDE_es.md) · [Français](QUICK_GUIDE_fr.md) · [简体中文](QUICK_GUIDE_zh.md) · [PDF](../pdf/SmartAstro_Quick_Guide_ES.pdf)

<p align="center"><b>De la imagen apilada de tu telescopio inteligente a la astrofoto terminada en pocos clics.</b><br><sub>SmartAstro 1.12.26p</sub></p>

---

## Contenido

- [1. Antes de empezar](#1-antes-de-empezar)
  - [1.1 Descargar e iniciar](#11-descargar-e-iniciar)
  - [1.2 Programas adicionales](#12-programas-adicionales)
  - [1.3 Tu imagen](#13-tu-imagen)
- [2. El camino rápido: flujo automático](#2-el-camino-rápido-flujo-automático)
- [3. El camino detallado: paso a paso](#3-el-camino-detallado-paso-a-paso)
  - [3.1 Las seis fases](#31-las-seis-fases)
  - [3.2 El aspecto Hubble](#32-el-aspecto-hubble)
- [4. Guardar y compartir](#4-guardar-y-compartir)
- [5. Conviene saber](#5-conviene-saber)

---

## 1. Antes de empezar

### 1.1 Descargar e iniciar

Descarga la última versión de `SmartAstro.exe` en la página **Releases** de GitHub, ponla en una carpeta propia y ábrela con doble clic. No hay que instalar nada. En el primer inicio eliges tu idioma.

> **Windows SmartScreen:** SmartAstro es gratuito y no está firmado con un certificado de pago. Por eso Windows puede mostrar «Windows protegió su PC» en el primer inicio. Haz clic en **Más información** y después en **Ejecutar de todas formas**.

### 1.2 Programas adicionales

<img src="../img/manual/es/first_found.jpg" align="right" width="364" alt="Programas adicionales">

En el primer inicio, SmartAstro busca en tu PC los programas con los que trabaja. Para empezar bastan dos gratuitos:

- **GraXpert** reduce el ruido, enfoca y quita gradientes.
- **StarNet** quita las estrellas para que puedas trabajar la nebulosa por separado.

También son compatibles Cosmic Clarity, SyQon y RC Astro (de pago), pero no son necesarios. En **Ajustes › Programas externos**, **Descargar** te lleva a la página del fabricante. **Probar** comprueba con una imagen pequeña que todo funciona.

<br clear="right">

### 1.3 Tu imagen

<img src="../img/manual/es/filter_dialog.jpg" align="right" width="364" alt="Tu imagen">

Lo ideal es la imagen apilada lineal, tal como la guarda tu telescopio. Todavía se ve muy oscura. SmartAstro lee FITS, XISF, TIFF, PNG y JPG. **Arrastra el archivo a la ventana** o usa **Archivo › Abrir imagen(es)**. Abre juntos los archivos de un mismo objeto.

Después, SmartAstro pregunta por el filtro de la toma. Casi siempre está anotado en el archivo y solo tienes que confirmar con **Sí, correcto**.

<br clear="right">

## 2. El camino rápido: flujo automático

El flujo automático procesa por sí solo una imagen o una carpeta entera. Mide cada imagen y elige los valores adecuados.

1. Pulsa **Flujo automático** arriba, en la barra de menús.
2. Elige tus imágenes con **Elegir archivos** o **Elegir carpeta**. Si ya hay una imagen abierta, usa **Imagen actual**.
3. Deja seleccionado **Ajustes recomendados** y revisa el filtro en la columna de la derecha.
4. ¿Quieres cambiar algo más tarde? Entonces marca **Conservar todos los pasos intermedios**.
5. Pulsa **Iniciar**. Encima se indica cuánto tardará aproximadamente.

<p align="center"><img src="../img/manual/es/auto_dialog.jpg" width="728" alt="El camino rápido: flujo automático"><br><sub>Tres imágenes a partir de cinco archivos: SmartAstro reconoce qué archivos van juntos.</sub></p>

Las imágenes terminadas están en la carpeta **Resultados de SmartAstro**, junto a tus tomas. En las nebulosas tomadas con filtro de doble banda, el aspecto Hubble ya está incluido.

## 3. El camino detallado: paso a paso

Aquí decides tú. Cada paso se abre con los valores que SmartAstro recomienda para tu imagen, así que no hace falta entender todos los controles.

<p align="center"><img src="../img/manual/es/window_full.jpg" width="100%" alt="El camino detallado: paso a paso"><br><sub>1 Menús · 2 Fases · 3 Pasos · 4 Opciones · 5 Imagen · 6 Instantáneas · 7 Guardar el resultado</sub></p>

1. Arriba a la izquierda ves las seis **fases** y, debajo, los **pasos** de la fase elegida.
2. Pulsa **Aplicar**. El paso se calcula y ves el resultado en la imagen.
3. ¿No te gusta? Mueve un control y pulsa otra vez **Aplicar**. **↺ Auto** recupera el valor recomendado.
4. Con **Paso siguiente →** sigues adelante, con **Omitir** dejas fuera un paso.

Cada paso calculado queda a la derecha como **instantánea**. Con un doble clic vuelves a ella y **Ctrl+Z** deshace el último paso. Tu imagen original no se modifica nunca.

### 3.1 Las seis fases

| Fase | Qué ocurre |
|---|---|
| **Preparar** | Recortar los bordes, encontrar la posición en el cielo, quitar píxeles calientes, el gradiente y el tinte del fondo |
| **Calibrar** | Colores naturales a partir de las estrellas, quitar la dominante verde y, en galaxias, añadir Hα si quieres |
| **Aclarar** | Enfocar, reducir el ruido y separar las estrellas |
| **Estirar** | La imagen oscura se aclara, después las curvas afinan el contraste |
| **Color** | Aspecto Hubble, desplazar colores y saturación |
| **Pulir** | Contraste local, quitar el velo, devolver las estrellas y suavizar el último grano |

<p align="center"><img src="../img/manual/common/step_stretch_1.jpg" width="48%" alt="Las seis fases"> <img src="../img/manual/common/step_stretch_2.jpg" width="48%" alt="Las seis fases"><br><sub>El momento más importante: al estirar se ve lo que contiene la imagen.</sub></p>

### 3.2 El aspecto Hubble

<img src="../img/manual/es/opt_hubble.jpg" align="right" width="260" alt="El aspecto Hubble">

Para nebulosas tomadas con filtro de doble banda o de banda estrecha existe el paso **Hubble Studio**. Colorea el hidrógeno y el azufre en dorado y el oxígeno en azul.

- Lo más fácil: elige **Soft** y pulsa **Aplicar**.
- Con más control: **Abrir Hubble Studio** te guía en cinco pasos por la paleta, los colores y la estructura.
- Para usuarios con experiencia: el modo **Experto** ofrece doce paletas y todos los ajustes.

En las imágenes en color normales este paso se omite.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_hubble_1.jpg" width="48%" alt="El aspecto Hubble"> <img src="../img/manual/common/step_hubble_2.jpg" width="48%" alt="El aspecto Hubble"><br><sub>Antes y después con la paleta Soft</sub></p>

## 4. Guardar y compartir

<img src="../img/manual/es/export_dialog.jpg" align="right" width="458" alt="Guardar y compartir">

Pulsa **Guardar resultado** arriba a la derecha o usa **Ctrl+E**.

- **JPG** para compartir, **PNG** o **TIFF** para imprimir y editar, **FITS** para otros programas de astronomía.
- **Tamaño**: resolución completa o menor, por ejemplo para foros o Instagram.
- **En la imagen**: nombres de objetos, firma, cuadro de información y más.

<br clear="right">

<img src="../img/manual/es/beforeafter_dialog.jpg" align="right" width="458" alt="Guardar y compartir">

En el menú **Salida** hay todavía más:

- **Antes/después**: la imagen apilada y el resultado, uno junto al otro.
- **Imagen del flujo de trabajo**: todos los pasos en mosaico en una sola imagen.
- **Processing Clip**: el camino hasta la imagen final en un vídeo corto.

<br clear="right">

## 5. Conviene saber

- Continuar más tarde: **Archivo › Guardar proyecto** (Ctrl+S) guarda todas las instantáneas.
- Comparar: **Comparación A/B** (Ctrl+B) divide la imagen en antes y después.
- Explicaciones: deja el ratón quieto sobre un botón o un control.
- Tu propio flujo: **Flujo de trabajo › Guardar flujo de trabajo** recuerda pasos, herramientas y valores.
- ¿Algo no funciona? **Ajustes › Informar de un problema** crea un archivo que puedes enviar a la dirección indicada.
- Leer más: el **signo de interrogación** de arriba a la derecha abre el manual completo y los videotutoriales.

<p align="center"><img src="../img/manual/common/closing.jpg" width="100%" alt="IC 410"><br><sub>IC 410, procesada con SmartAstro</sub></p>

---

📖 **[Todos los pasos y controles en detalle: el manual completo](../manual/MANUAL_es.md)**

