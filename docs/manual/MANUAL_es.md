<p align="center"><img src="../img/logo.png" width="96" alt="SmartAstro"></p>

<h1 align="center">SmartAstro · Manual de usuario</h1>

🌐 [English](MANUAL_en.md) · [Deutsch](MANUAL_de.md) · [Español](MANUAL_es.md) · [Français](MANUAL_fr.md) · [简体中文](MANUAL_zh.md) · [PDF](../pdf/SmartAstro_Manual_ES.pdf)

<p align="center"><b>Del primer inicio a la imagen terminada: todos los menús, todos los pasos, Hubble Studio con su modo Experto, el flujo automático y todas las salidas.</b><br><sub>SmartAstro 1.12.26p</sub></p>

---

## Contenido

- [1. Primeros pasos](#1-primeros-pasos)
  - [1.1 Qué necesitas](#11-qué-necesitas)
  - [1.2 Qué imágenes puedes abrir](#12-qué-imágenes-puedes-abrir)
  - [1.3 Tu primera imagen en siete pasos](#13-tu-primera-imagen-en-siete-pasos)
- [2. La ventana del programa](#2-la-ventana-del-programa)
  - [2.1 Vista general](#21-vista-general)
  - [2.2 Barra de título](#22-barra-de-título)
  - [2.3 Fases y pasos](#23-fases-y-pasos)
  - [2.4 Opciones](#24-opciones)
  - [2.5 Imagen y barras de herramientas](#25-imagen-y-barras-de-herramientas)
  - [2.6 Instantáneas](#26-instantáneas)
  - [2.7 Comparar](#27-comparar)
- [3. Los menús](#3-los-menús)
  - [3.1 Archivo](#31-archivo)
  - [3.2 Salida](#32-salida)
  - [3.3 Ver](#33-ver)
  - [3.4 Flujo de trabajo](#34-flujo-de-trabajo)
  - [3.5 Fundir, flujo automático y YouTube](#35-fundir-flujo-automático-y-youtube)
  - [3.6 Ajustes](#36-ajustes)
- [4. Fases y pasos](#4-fases-y-pasos)
  - [4.1 Fase Preparar](#41-fase-preparar)
  - [4.2 Fase Calibrar](#42-fase-calibrar)
  - [4.3 Fase Aclarar](#43-fase-aclarar)
  - [4.4 Fase Estirar](#44-fase-estirar)
  - [4.5 Fase Color](#45-fase-color)
  - [4.6 Fase Pulir](#46-fase-pulir)
- [5. Hubble Studio](#5-hubble-studio)
  - [5.1 Tres caminos hacia el aspecto Hubble](#51-tres-caminos-hacia-el-aspecto-hubble)
  - [5.2 Modo Sencillo](#52-modo-sencillo)
  - [5.3 Las tres comprobaciones](#53-las-tres-comprobaciones)
  - [5.4 Modo Experto](#54-modo-experto)
  - [5.5 Las doce paletas](#55-las-doce-paletas)
  - [5.6 Conviene saber](#56-conviene-saber)
- [6. El flujo automático](#6-el-flujo-automático)
  - [6.1 Elegir las imágenes](#61-elegir-las-imágenes)
  - [6.2 Ajustar los pasos](#62-ajustar-los-pasos)
  - [6.3 Elegir la salida](#63-elegir-la-salida)
  - [6.4 Mientras trabaja](#64-mientras-trabaja)
  - [6.5 Tus propios flujos y el favorito](#65-tus-propios-flujos-y-el-favorito)
- [7. Guardar los resultados](#7-guardar-los-resultados)
  - [7.1 Exportar](#71-exportar)
  - [7.2 Rotular](#72-rotular)
  - [7.3 Imagen del flujo de trabajo](#73-imagen-del-flujo-de-trabajo)
  - [7.4 Antes/después](#74-antesdespués)
  - [7.5 Processing Clip](#75-processing-clip)
  - [7.6 Fundir](#76-fundir)
- [8. Ajustes y mantenimiento](#8-ajustes-y-mantenimiento)
  - [8.1 Herramientas externas](#81-herramientas-externas)
  - [8.2 Catálogos para trabajar sin internet](#82-catálogos-para-trabajar-sin-internet)
  - [8.3 Idioma y actualizaciones](#83-idioma-y-actualizaciones)
  - [8.4 Proyectos y espacio en disco](#84-proyectos-y-espacio-en-disco)
  - [8.5 Informar de un problema](#85-informar-de-un-problema)
- [9. Ayuda con problemas](#9-ayuda-con-problemas)
- [10. Atajos de teclado](#10-atajos-de-teclado)

---

## 1. Primeros pasos

SmartAstro convierte la imagen apilada de tu telescopio inteligente en una astrofoto terminada. El programa te guía por el procesado en seis fases. Cada paso mide tu imagen y ajusta solo sus controles, así que muchas veces basta con pulsar **Aplicar**. Tu imagen original no se modifica nunca.

### 1.1 Qué necesitas

<img src="../img/manual/es/first_found.jpg" align="right" width="385" alt="Qué necesitas">

SmartAstro es un único archivo EXE para Windows. No hay que instalar nada: pon el archivo en una carpeta propia y ábrelo allí. En el primer inicio eliges tu idioma. Después, SmartAstro busca en tu PC los programas con los que trabaja y muestra lo que ha encontrado.

- **GraXpert** (gratuito) quita gradientes, reduce el ruido y enfoca.
- **StarNet** (gratuito) quita las estrellas para que puedas trabajar la nebulosa por separado.
- **Cosmic Clarity** (gratuito) enfoca y reduce el ruido.
- **SyQon** (cuenta gratuita) enfoca, reduce el ruido y quita estrellas.
- **RC Astro** (de pago, no es necesario) incluye BlurXTerminator, NoiseXTerminator y StarXTerminator.

Lo mejor es descargar al menos GraXpert y StarNet antes de la primera imagen. Sin StarNet, StarXTerminator o SyQon no se pueden quitar las estrellas. En el capítulo 8.1 se explica cómo configurar y probar los programas.

<br clear="right">

### 1.2 Qué imágenes puedes abrir

SmartAstro lee FITS, XISF (PixInsight), TIFF, PNG y JPG. Lo ideal es la imagen apilada lineal, tal como la guarda el telescopio o el programa de apilado. Arrastra los archivos a la ventana o usa **Archivo › Abrir imagen(es)**. SmartAstro reconoce qué archivos van juntos y los alinea con precisión usando las estrellas.

| Lo que abres | Lo que hace SmartAstro |
|---|---|
| **Un archivo** | Una imagen en color o una imagen de doble banda. |
| **Dos archivos de doble banda** (Hα/OIII y SII/OIII) | Una imagen con azufre real para la paleta Hubble. |
| **Dos o tres filtros individuales** (p. ej. Ha, OIII, SII) | Una imagen en color a partir de las líneas de emisión. |
| **Varias imágenes apiladas del mismo objeto** | Una imagen con menos ruido. Las del mismo equipo y filtro cuentan según su tiempo de exposición. |
| **La misma galaxia sin y con filtro de doble banda** (p. ej. Seestar IRCUT y LP) | La imagen natural y, además, las regiones rojas de hidrógeno del segundo archivo (paso **Añadir Hα**, capítulo 4.2). |

<img src="../img/manual/es/filter_dialog.jpg" align="right" width="364" alt="Qué imágenes puedes abrir">

Después de cargar, SmartAstro pregunta por el **filtro de la toma**. Casi siempre está anotado en el archivo y solo tienes que confirmar con **Sí, correcto**. La respuesta es importante: de ella depende cómo se calibran los colores y si se ofrece el aspecto Hubble.

<br clear="right">

### 1.3 Tu primera imagen en siete pasos

1. Arrastra tu imagen a la ventana y confirma el filtro.
2. A la izquierda te espera el primer paso, **Recortar**. Pulsa **Aplicar**.
3. Pulsa **Paso siguiente →** para avanzar paso a paso. **Aplicar** calcula un paso, **Omitir** lo deja fuera.
4. Después de **Estirar** la imagen se aclara y ves lo que realmente contiene.
5. En nebulosas tomadas con filtro de doble banda, elige los colores en el paso **Hubble Studio**.
6. Con **Devolver estrellas** las estrellas vuelven a la imagen y **Reducción de ruido fina** suaviza el último grano.
7. Pulsa **Guardar resultado** arriba a la derecha.

> **¿Tienes prisa?** El botón **Flujo automático** de la barra de menús hace todos los pasos por sí solo, con una imagen o con una carpeta entera (capítulo 6).

<p align="center"><img src="../img/manual/es/start_page.jpg" width="614" alt="Tu primera imagen en siete pasos"><br><sub>La página de inicio: suelta un archivo, abre un proyecto o inicia directamente el flujo automático. Debajo aparecen los proyectos recientes.</sub></p>

## 2. La ventana del programa

### 2.1 Vista general

<p align="center"><img src="../img/manual/es/window_full.jpg" width="100%" alt="Vista general"></p>

1. **Barra de título** con los botones de carpeta y proyectos y todos los menús.
2. **Fases:** las seis etapas del procesado.
3. **Pasos** de la fase elegida.
4. **Opciones** del paso elegido.
5. **Imagen** con las barras de herramientas encima.
6. **Instantáneas:** cada paso calculado como imagen pequeña.
7. **Guardar el resultado** y, debajo, los botones para voltear y girar.

### 2.2 Barra de título

<p align="center"><img src="../img/manual/es/titlebar.jpg" width="100%" alt="Barra de título"></p>

- **Casa:** elegir la carpeta de trabajo. Allí guarda SmartAstro todas las imágenes y los datos del proyecto.
- **Hoja:** vaciar todo y empezar de nuevo.
- **Disquete** y **carpeta:** guardar el proyecto y abrir un proyecto.
- **Menús:** el capítulo 3 explica cada opción.
- **Taza:** versión, contacto y apoyo en Ko-fi.
- **Signo de interrogación:** guía rápida, manual, videotutorial y licencias.

### 2.3 Fases y pasos

<img src="../img/manual/es/phases.jpg" align="right" width="385" alt="Fases y pasos">

Cada tarjeta representa una fase. Su pequeña constelación gana una estrella con cada paso terminado. El número de debajo indica cuántos pasos están hechos. Al pulsar una tarjeta se ven sus pasos.

<br clear="right">

<img src="../img/manual/es/steplist.jpg" align="right" width="385" alt="Fases y pasos">

En la lista de pasos, una estrella dorada significa hecho y una estrella vacía, pendiente. Los pasos omitidos aparecen en gris. Puedes mover los pasos dentro de su fase con el ratón. **+ Insertar función** añade otro paso, por ejemplo **Reducir ruido** por segunda vez.

Unas marcas de color muestran el camino a través de la noche: al principio el cielo tiene el azul del crepúsculo y al final amanece. Así siempre ves en qué punto estás.

<br clear="right">

### 2.4 Opciones

<img src="../img/manual/es/opt_localcontrast.jpg" align="right" width="343" alt="Opciones">

Aquí ajustas el paso elegido. Los valores iniciales se miden en tu imagen.

- **Herramienta**: si hay varios métodos, elige uno aquí. **Comparar todos** los calcula todos y los muestra uno al lado del otro.
- **Controles:** **↺ Auto** devuelve un control al valor medido, **Valores recomendados** los devuelve todos.
- **Vista previa en vivo**: muestra cada cambio al instante en la imagen. Solo se aplica con **Aplicar**.
- **Usar SmartMask**: el paso actúa solo en la nebulosa o la galaxia y el cielo queda tranquilo. **Intensidad de la máscara** 1 se ciñe al objeto, 0 abarca toda la imagen. **Mostrar la máscara sobre la imagen** hace visible la máscara.
- **Aplicar** calcula el paso y crea una instantánea.
- **Omitir** deja fuera el paso, **↺** lo deshace.
- **← Paso anterior** y **Paso siguiente →** solo cambian de paso, sin calcular nada.

Si un programa externo aún no está configurado, junto a la herramienta aparece **⚙ Configurar ruta**. Un clic te lleva directamente a los ajustes.

<br clear="right">

### 2.5 Imagen y barras de herramientas

<p align="center"><img src="../img/manual/es/toolbars.jpg" width="100%" alt="Imagen y barras de herramientas"></p>

- **Ajustar** muestra la imagen entera, **100 %** un píxel de pantalla por píxel de imagen. La rueda del ratón amplía, arrastrar mueve la imagen.
- **Comparación A/B** y **A la ventana de comparación** comparan distintos estados (capítulo 2.7).
- **Info**, **Rejilla**, **Objetos** y **Escala** muestran datos sobre la imagen. Si aún no se conoce la posición en el cielo, SmartAstro la busca automáticamente.
- **Horizontal**, **Vertical** y **90°** voltean y giran la imagen. Todas las instantáneas giran con ella, por eso tarda algo más cuando ya hay muchos pasos.
- A la derecha ves el tamaño de la imagen y su estado: **lineal** (aún oscura, como sale del apilado) o **estirada**.

### 2.6 Instantáneas

<img src="../img/manual/es/snapbar.jpg" align="right" width="218" alt="Instantáneas">

Cada paso calculado se conserva a la derecha como instantánea, con una imagen pequeña, la herramienta y los valores. No se pierde nada y puedes volver atrás cuando quieras.

- **Doble clic:** volver a ese estado. El paso se abre con los valores usados entonces. Las instantáneas posteriores se ven más pálidas y se conservan hasta que vuelvas a aplicar un paso.
- **Clic derecho › Usar para la comparación A/B:** esta instantánea pasa a ser la imagen de «antes». Una estrella la señala.
- **Clic derecho › A la ventana de comparación:** abre la instantánea en su propia ventana.
- **Clic derecho › Editar descripción:** tus propias palabras para la instantánea. También aparecen en la imagen del flujo de trabajo.
- **Añadir imagen propia**: ¿has editado la imagen en otro programa? Aquí la recuperas y sigues en el mismo punto.
- **Ctrl+Z** deshace el último paso.

Las instantáneas están en la carpeta de trabajo. Se conservan de forma permanente cuando guardas el proyecto (capítulo 8.4). Si SmartAstro se cierra alguna vez de forma inesperada, en el siguiente inicio te ofrece continuar donde estabas.

<br clear="right">

### 2.7 Comparar

<p align="center"><img src="../img/manual/es/ab_compare.jpg" width="48%" alt="Comparar"> <img src="../img/manual/es/layers_on.jpg" width="48%" alt="Comparar"><br><sub>A la izquierda, la comparación A/B entre dos estados; a la derecha, información, nombres de objetos y escala sobre la imagen</sub></p>

- **Comparación A/B** (Ctrl+B): una línea divide la imagen. A la izquierda ves el estado marcado como «antes» y a la derecha el actual. Arrastra la línea a un lado y a otro. Una segunda línea en el borde divide la imagen en el otro sentido.
- **A la ventana de comparación** (Ctrl+K): abre tantos estados como quieras en ventanas propias, también en una segunda pantalla. Con **Vinculado** todas las ventanas se amplían y se mueven a la vez.

## 3. Los menús

### 3.1 Archivo

<p align="center"><img src="../img/manual/es/menu_file.jpg" width="260" alt="Archivo"></p>

| Opción | Qué hace |
|---|---|
| **Nuevo** | Lo vacía todo, como tras un nuevo inicio. |
| **Abrir imagen(es)** | Abre una imagen o varios archivos que van juntos. |
| **Guardar proyecto** | Guarda el trabajo con todas las instantáneas. |
| **Abrir proyecto** | Abre un proyecto y sigue exactamente donde estaba. |
| **Mostrar cabecera FITS** | Muestra los datos de la toma del archivo FITS. |
| **Liberar espacio** | Encuentra proyectos antiguos y libera espacio (capítulo 8.4). |
| **Salir** | Cierra SmartAstro y antes pregunta si quieres guardar. |

### 3.2 Salida

<p align="center"><img src="../img/manual/es/menu_output.jpg" width="260" alt="Salida"></p>

| Opción | Qué hace |
|---|---|
| **Exportar** | Guarda la imagen mostrada como JPG, PNG, TIFF o FITS. |
| **Nombres de objetos** | Nombres de nebulosas, galaxias y cúmulos en la imagen. |
| **Firma** | Tu nombre o tu logotipo en la imagen. |
| **Cuadro de información** | Un pequeño cuadro con los datos del objeto. |
| **Imagen del flujo de trabajo** | Todos los pasos como mosaico en una sola imagen. |
| **Antes/después** | Imagen apilada y resultado, uno junto al otro. |
| **Processing Clip** | El camino hasta la imagen final en un vídeo corto. |

El capítulo 7 explica todas las salidas.

### 3.3 Ver

<p align="center"><img src="../img/manual/es/menu_view.jpg" width="250" alt="Ver"></p>

| Opción | Qué hace |
|---|---|
| **A la ventana de comparación** | Abre el estado mostrado en su propia ventana. |
| **Comparación A/B** | Activa o desactiva la comparación entre dos estados. |
| **Ajustar**, **100 %** | Imagen entera o ampliación completa. |
| **Voltear horizontalmente**, **Voltear verticalmente** | Voltea la imagen con todas las instantáneas. |
| **Girar 90° en sentido horario** | Gira la imagen con todas las instantáneas. |
| **Activar/desactivar ayudas emergentes** | Explicaciones breves bajo el ratón y en las opciones. |

### 3.4 Flujo de trabajo

<p align="center"><img src="../img/manual/es/menu_workflow.jpg" width="250" alt="Flujo de trabajo"></p>

| Opción | Qué hace |
|---|---|
| **Deshacer el último paso** | Deshace el último paso calculado. |
| **Guardar flujo de trabajo** | Guarda el orden, las herramientas y los valores de los pasos. |
| **Cargar flujo de trabajo** | Carga un flujo de trabajo guardado. |
| **Administrar flujos de trabajo** | Elegir un favorito, cargar o borrar flujos (capítulo 6.5). |
| **Restablecer valores predeterminados** | Vuelve al flujo de trabajo estándar. |

### 3.5 Fundir, flujo automático y YouTube

Estas tres opciones son botones y se abren directamente.

- **Fundir** mezcla dos instantáneas con una transición suave (capítulo 7.6).
- **Flujo automático** procesa por sí solo una imagen o una carpeta entera (capítulo 6).
- **YouTube** abre en el navegador el canal con los videotutoriales.

### 3.6 Ajustes

<p align="center"><img src="../img/manual/es/menu_settings.jpg" width="260" alt="Ajustes"></p>

| Opción | Qué hace |
|---|---|
| **Programas externos** | Buscar, probar y configurar programas externos. |
| **Catálogo estelar (sin conexión)** | Catálogos estelares para trabajar sin internet. |
| **Idioma** | Cinco idiomas, se aplica al reiniciar. |
| **Buscar actualizaciones** | Busca una versión nueva. |
| **Informar de un problema** | Crea un archivo para informar de un problema. |
| **Abrir archivo de registro** | Abre el registro del programa. |
| **Mostrar carpeta de registros** | Muestra la carpeta con los registros. |

Encontrarás más información en el capítulo 8.

## 4. Fases y pasos

Este capítulo recorre todos los pasos en el orden del flujo de trabajo estándar. Junto al texto ves las opciones y debajo un ejemplo real. Los ejemplos muestran la **nebulosa Norteamérica (NGC 7000)** e **IC 410**, ambas con filtro de doble banda, y las galaxias **M 51** y **M 33** en color natural.

### 4.1 Fase Preparar

Esta fase limpia la imagen apilada. La imagen sigue siendo lineal, SmartAstro solo la aclara para mostrarla.

#### 4.1.1 Recortar

<img src="../img/manual/es/opt_crop.jpg" align="right" width="250" alt="Recortar">

Recorta los bordes irregulares que deja el apilado. Mejor como primer paso, para que los bordes no molesten en los pasos siguientes.<br><i>Término técnico: SmartCrop</i>

Al apilar quedan en los bordes zonas con pocas tomas y mucho ruido. Arrastra el marco por sus tiradores o deja que se coloque solo:

- **✦ Smart Crop** gira la imagen para que el marco conserve la mayor parte posible de la zona con buena señal.
- **Quitar bordes vacíos** solo recorta los bordes negros.
- **Mostrar ruido** colorea las zonas con mucho ruido.
- **Ángulo** gira la imagen a mano, **Proporción** fija una proporción.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_crop_1.jpg" width="48%" alt="Recortar"> <img src="../img/manual/common/step_crop_2.jpg" width="48%" alt="Recortar"><br><sub>Imagen apilada de IC 410 con bordes irregulares y después de Smart Crop</sub></p>

#### 4.1.2 Encontrar posición

<img src="../img/manual/es/opt_solve.jpg" align="right" width="302" alt="Encontrar posición">

Averigua qué parte del cielo aparece en la imagen comparando las estrellas con el catálogo Gaia. La calibración de color, los nombres de objetos y el cuadro de información lo necesitan. Solo hace falta internet la primera vez para esta parte del cielo.<br><i>Término técnico: Plate solving</i>

Normalmente basta con **Aplicar**, la búsqueda tarda unos segundos. Después, SmartAstro muestra las coordenadas, el campo y el giro. Con el catálogo estelar del capítulo 8.2 también funciona sin internet.

<br clear="right">

#### 4.1.3 Quitar píxeles calientes

<img src="../img/manual/es/opt_cosmetic.jpg" align="right" width="302" alt="Quitar píxeles calientes">

Encuentra píxeles sueltos demasiado brillantes (calientes, rojos) o demasiado oscuros (fríos, azules) y los sustituye por su entorno. Los valores salen de tu imagen; los núcleos de las estrellas quedan protegidos.<br><i>Término técnico: Cosmetic Correction</i>

El diagrama muestra cuántos píxeles llaman la atención. Los umbrales se miden en tu imagen. Cuanto menor es el valor, más píxeles se sustituyen. **Mostrar en la imagen** señala los puntos encontrados.

<br clear="right">

#### 4.1.4 Quitar gradiente

<img src="../img/manual/es/opt_gradient.jpg" align="right" width="302" alt="Quitar gradiente">

Quita la contaminación lumínica y el brillo desigual del fondo, para que el cielo sea igual de oscuro en todas partes.<br><i>Término técnico: Background Extraction</i>

- **SmartGradient** sabe dónde hay nebulosas y galaxias en el cielo y las respeta. No necesita ningún programa externo y es la mejor opción para la mayoría de las imágenes.
- **GraXpert** es la alternativa. **Suavizado** determina lo suave que es el modelo del fondo.
- **Comparar ambos** calcula ambos y los muestra uno al lado del otro. Un clic elige, **Usar** convierte esa variante en el resultado.
- **Mostrar gradiente** muestra lo que se ha quitado. Si ahí ves tu nebulosa, ha sido demasiado.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_gradient_1.jpg" width="31%" alt="Quitar gradiente"> <img src="../img/manual/common/step_gradient_2.jpg" width="31%" alt="Quitar gradiente"> <img src="../img/manual/common/step_gradient_3.jpg" width="31%" alt="Quitar gradiente"><br><sub>Nebulosa Norteamérica: antes, el gradiente quitado, después</sub></p>

#### 4.1.5 Neutralizar el fondo

<img src="../img/manual/es/opt_bgneutral.jpg" align="right" width="302" alt="Neutralizar el fondo">

Deja el fondo del cielo en un gris neutro. Automático: SmartAstro encuentra por sí mismo las zonas de cielo más oscuras y sin estrellas (no hace falta ningún rectángulo) e iguala allí los tres canales de color con un desplazamiento. Intensidad 100 % = totalmente neutro; menos conserva algo del tono original del cielo.<br><i>Término técnico: Background Neutralization</i>

<br clear="right">

<p align="center"><img src="../img/manual/common/step_bgneutral_1.jpg" width="48%" alt="Neutralizar el fondo"> <img src="../img/manual/common/step_bgneutral_2.jpg" width="48%" alt="Neutralizar el fondo"><br><sub>M 51: antes y después. Los colores están reforzados aquí para que se vea el efecto.</sub></p>

### 4.2 Fase Calibrar

#### 4.2.1 Calibración de color

<img src="../img/manual/es/opt_spcc.jpg" align="right" width="302" alt="Calibración de color">

Da colores reales: el brillo de cada estrella en rojo, verde y azul se compara con su espectro medido por Gaia, según la cámara y el filtro. Después, una estrella como el Sol es blanca y el cielo gris neutro.<br><i>Término técnico: SPCC</i>

SmartAstro lee la cámara y el filtro del archivo. Revisa la selección si has usado un filtro propio. En los filtros de doble banda puedes indicar los anchos de banda en nanómetros. **Con filtro solo se calibran las estrellas. La nebulosa queda como está**

Los espectros de las estrellas llegan de internet o del catálogo local (capítulo 8.2).

<br clear="right">

<p align="center"><img src="../img/manual/common/step_spcc_1.jpg" width="48%" alt="Calibración de color"> <img src="../img/manual/common/step_spcc_2.jpg" width="48%" alt="Calibración de color"><br><sub>M 51: antes y después. Los colores están reforzados aquí para que se vea el efecto.</sub></p>

#### 4.2.2 Quitar dominante verde

<img src="../img/manual/es/opt_scnr.jpg" align="right" width="302" alt="Quitar dominante verde">

Quita una dominante verde. La intensidad se mide en la imagen; normalmente basta con mucho menos de 1, si no el cielo se vuelve rojizo.<br><i>Término técnico: SCNR</i>

<br clear="right">

<p align="center"><img src="../img/manual/common/step_scnr_1.jpg" width="48%" alt="Quitar dominante verde"> <img src="../img/manual/common/step_scnr_2.jpg" width="48%" alt="Quitar dominante verde"><br><sub>M 51: el tono verde ha desaparecido y los brazos espirales vuelven a ser azulados.</sub></p>

#### 4.2.3 Añadir Hα

<img src="../img/manual/es/opt_halpha.jpg" align="right" width="302" alt="Añadir Hα">

Toma las regiones rojas de hidrógeno de una galaxia de la imagen con filtro de doble banda y las añade a la imagen sin ese filtro. Las estrellas y el cielo conservan su color. 0,25 es suave, 0,5 medio, 1 fuerte, 0 deja la imagen sin cambios.<br><i>Término técnico: Hα de un segundo archivo</i>

Este paso es solo para galaxias. Está bloqueado mientras haya un único archivo abierto y entonces simplemente se omite. Se hace así:

1. Abre juntas las dos imágenes apiladas, por ejemplo IRCUT y LP.
2. SmartAstro pregunta qué quieres hacer. Elige **Añadir Hα**.
3. Procesa la imagen natural como siempre. En este paso se añaden las regiones rojas.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_halpha_1.jpg" width="48%" alt="Añadir Hα"> <img src="../img/manual/common/step_halpha_2.jpg" width="48%" alt="Añadir Hα"><br><sub>M 33: la imagen natural y con Hα añadido</sub></p>

### 4.3 Fase Aclarar

#### 4.3.1 Enfocar

<img src="../img/manual/es/opt_sharpen.jpg" align="right" width="302" alt="Enfocar">

Recupera los detalles difuminados por la atmósfera y la óptica. Funciona mejor mientras la imagen aún es lineal.<br><i>Término técnico: Deconvolution</i>

**Buscar valores recomendados** prueba varias intensidades en tu imagen y comprueba si aparecen ruido o anillos oscuros alrededor de las estrellas. **Manual** no necesita ningún programa externo. GraXpert tiene que cargar una vez sus modelos de enfoque, el botón **⤓ Cargar modelos** explica cómo.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_sharpen_1.jpg" width="48%" alt="Enfocar"> <img src="../img/manual/common/step_sharpen_2.jpg" width="48%" alt="Enfocar"><br><sub>M 51: los brazos espirales y las estrellas ganan finura.</sub></p>

#### 4.3.2 Reducir ruido

<img src="../img/manual/es/opt_denoise.jpg" align="right" width="302" alt="Reducir ruido">

Suaviza el ruido granulado, sobre todo en el fondo oscuro. Demasiado hace que la imagen parezca de cera.<br><i>Término técnico: Noise Reduction</i>

También aquí **Buscar valores recomendados** mide cuánto admite tu imagen. **Color** suaviza el ruido de color por separado del brillo. Es mejor dejar un poco de grano: el último paso, **Reducción de ruido fina**, termina el trabajo más tarde.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_denoise_1.jpg" width="48%" alt="Reducir ruido"> <img src="../img/manual/common/step_denoise_2.jpg" width="48%" alt="Reducir ruido"><br><sub>M 51: el ruido de color del cielo desaparece y la galaxia conserva su estructura.</sub></p>

#### 4.3.3 Quitar estrellas

<img src="../img/manual/es/opt_starless.jpg" align="right" width="302" alt="Quitar estrellas">

Separa las estrellas de la nebulosa. Así la nebulosa se puede trabajar con más fuerza; las estrellas vuelven al final.<br><i>Término técnico: Star Removal</i>

- **Mostrar estrellas** y **Mostrar máscara de estrellas** muestran lo que se ha extraído.
- **Minucioso (tarda más)** ayuda cuando quedan estrellas. La herramienta trabaja entonces con más cuidado y tarda bastante más.
- **Comparar todos** calcula todas las herramientas configuradas y las muestra una al lado de la otra.

> El modelo gratuito de SyQon (Axiom Mini) puede dejar restos y colores falsos. Revisa después la imagen o usa StarNet.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_starless_1.jpg" width="31%" alt="Quitar estrellas"> <img src="../img/manual/common/step_starless_2.jpg" width="31%" alt="Quitar estrellas"> <img src="../img/manual/common/step_starless_3.jpg" width="31%" alt="Quitar estrellas"><br><sub>Con estrellas, sin estrellas y las estrellas extraídas</sub></p>

### 4.4 Fase Estirar

#### 4.4.1 Estirar

<img src="../img/manual/es/opt_stretch.jpg" align="right" width="302" alt="Estirar">

Hace visible la imagen en bruto casi negra aclarando sus partes oscuras. El paso más importante.<br><i>Término técnico: Stretch</i>

Antes del primer estirado, SmartAstro calcula la **SmartMask**. Le dice al programa dónde está tu objeto y dónde está el cielo. Solo ocurre una vez por imagen y en parte se calcula antes en segundo plano.

- **SmartStretch** estira el objeto y el cielo por separado y sirve para casi todas las imágenes.
- **Estiramiento equilibrado** y **Estiramiento híbrido** estiran de manera uniforme y dan un aspecto más suave.
- **Estiramiento de medios tonos** es el método clásico.
- **Comparar todos** muestra los cuatro uno al lado del otro.

Los controles más importantes de **SmartStretch**:

- **Intensidad**: Estira toda la imagen más (derecha) o menos (izquierda). 0 = medido en la imagen.
- **Brillo del fondo**: Qué tan claro queda el cielo vacío en la imagen terminada. La franja muestra el cielo real de tu imagen en cada posición del regulador. Se aplica a todos los estiramientos a la vez, también a «Comparar todos». «Valores recomendados» devuelve a cada uno su propio valor.
- **Estructura**: A la derecha: más contraste donde el objeto tiene estructura real. A la izquierda: más uniforme.
- **Brillo de los núcleos**: Qué tan claras quedan las partes más brillantes del objeto. A la izquierda se conserva más detalle en el centro.
- **Color en el objeto**: A la derecha más intenso, a la izquierda más suave. El ajuste automático evita que la imagen resulte chillona.
- **Extensiones débiles**: Las partes muy débiles unidas al objeto (colas de marea, brazos exteriores, una pluma tenue) se realzan suavemente como un brillo uniforme. El cielo vacío no cambia. 0 = desactivado.
- **Base lechosa**: Coloca las estructuras de SmartStretch sobre la base suave y lechosa del estirado Hybrid. Solo el brillo a gran escala viene de Hybrid; las estructuras finas, los colores y el grano siguen siendo de SmartStretch. 0 = desactivado, 1 = base igual que Hybrid.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_stretch_1.jpg" width="48%" alt="Estirar"> <img src="../img/manual/common/step_stretch_2.jpg" width="48%" alt="Estirar"><br><sub>La nebulosa Norteamérica sin estrellas: lineal (así de oscura es en realidad) y estirada</sub></p>

<p align="center"><img src="../img/manual/es/dock_stretch.jpg" width="650" alt="Estirar"><br><sub>El histograma debajo de la imagen: sube una columna y ese rango de brillo se aclara. Un doble clic la restablece.</sub></p>

#### 4.4.2 Curvas

<img src="../img/manual/es/opt_curves.jpg" align="right" width="302" alt="Curvas">

Aclara la nebulosa o la galaxia u oscurece un poco el cielo. La curva empieza neutra y no cambia nada. Cinco puntos se colocan en los lugares característicos de tu imagen: cielo, estructuras finas, objeto, estructuras brillantes y núcleos.<br><i>Término técnico: Curves</i>

Señala un punto y SmartAstro marca en la imagen dónde actúa. Un doble clic restablece el punto. También hay curvas preparadas: **Suave**, **Fuerte**, **Cielo oscuro** y **Objeto más claro**.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_curves_1.jpg" width="48%" alt="Curvas"> <img src="../img/manual/common/step_curves_2.jpg" width="48%" alt="Curvas"><br><sub>Antes y después: algo más de contraste, el cielo sigue tranquilo.</sub></p>

### 4.5 Fase Color

#### 4.5.1 Hubble Studio

<img src="../img/manual/es/opt_hubble.jpg" align="right" width="302" alt="Hubble Studio">

El hidrógeno se vuelve dorado y el oxígeno azul, como en las conocidas imágenes del Hubble. SmartAstro mide la imagen y lo ajusta todo para obtener los colores Hubble típicos; tú solo eliges la variante. En Hubble Studio puedes ajustar cada paso por separado: paleta, estructura, colores objetivo y banda de color. Pensado para imágenes de banda dual y de banda estrecha.<br><i>Término técnico: Hubble Palette</i>

En imágenes en color sin filtro este paso se omite. El capítulo 5 lo explica todo sobre Hubble Studio y su modo Experto.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_hubble_1.jpg" width="48%" alt="Hubble Studio"> <img src="../img/manual/common/step_hubble_2.jpg" width="48%" alt="Hubble Studio"><br><sub>La nebulosa roja se vuelve dorada y azul, aquí con la paleta Soft.</sub></p>

#### 4.5.2 Desplazar colores

<img src="../img/manual/es/opt_colorshift.jpg" align="right" width="302" alt="Desplazar colores">

Gira colores sueltos hacia sus vecinos sin cambiar el brillo. Solo ocurre automáticamente después del aspecto Hubble. Las imágenes con colores naturales no cambian.<br><i>Término técnico: Selective Color</i>

Cada control gira un color hacia sus vecinos. La franja de color muestra hacia dónde. Así, un amarillo fuerte pasa a naranja o un turquesa a azul.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_colorshift_1.jpg" width="48%" alt="Desplazar colores"> <img src="../img/manual/common/step_colorshift_2.jpg" width="48%" alt="Desplazar colores"><br><sub>Antes y después con los valores automáticos</sub></p>

#### 4.5.3 Saturación

<img src="../img/manual/es/opt_saturation.jpg" align="right" width="302" alt="Saturación">

Hace los colores más intensos o más tranquilos, todos juntos o cada color por separado.<br><i>Término técnico: Saturation</i>

**Todos los colores** cambia toda la imagen, debajo ajustas cada color por separado. Menos suele ser más: los colores demasiado fuertes hacen que las transiciones se vean inquietas.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_saturation_1.jpg" width="48%" alt="Saturación"> <img src="../img/manual/common/step_saturation_2.jpg" width="48%" alt="Saturación"><br><sub>Antes y después con los valores automáticos</sub></p>

### 4.6 Fase Pulir

Los tres primeros pasos vienen ajustados de forma suave a propósito. En los ejemplos llevan valores más fuertes para que se vea bien el efecto.

#### 4.6.1 Contraste local

<img src="../img/manual/es/opt_localcontrast.jpg" align="right" width="302" alt="Contraste local">

Hace que las estructuras de la nebulosa destaquen más, sin aumentar el ruido del fondo.<br><i>Término técnico: Local Contrast</i>

- **Tamaño de las estructuras**: A la izquierda filamentos finos, a la derecha formas grandes.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_localcontrast_1.jpg" width="48%" alt="Contraste local"> <img src="../img/manual/common/step_localcontrast_2.jpg" width="48%" alt="Contraste local"><br><sub>Antes y después con intensidad 0,80</sub></p>

#### 4.6.2 Quitar velo

<img src="../img/manual/es/opt_veil.jpg" align="right" width="302" alt="Quitar velo">

Quita un velo lechoso de la nebulosa y da más profundidad.<br><i>Término técnico: Veil</i>

<br clear="right">

<p align="center"><img src="../img/manual/common/step_veil_1.jpg" width="48%" alt="Quitar velo"> <img src="../img/manual/common/step_veil_2.jpg" width="48%" alt="Quitar velo"><br><sub>Antes y después con intensidad 0,70</sub></p>

#### 4.6.3 Transparencia de nebulosa

<img src="../img/manual/es/opt_transparency.jpg" align="right" width="302" alt="Transparencia de nebulosa">

Hace que las nebulosas densas parezcan más transparentes, para que se vean mejor sus capas interiores.<br><i>Término técnico: Nebula Transparency</i>

<br clear="right">

<p align="center"><img src="../img/manual/common/step_transparency_1.jpg" width="48%" alt="Transparencia de nebulosa"> <img src="../img/manual/common/step_transparency_2.jpg" width="48%" alt="Transparencia de nebulosa"><br><sub>Antes y después con intensidad 0,80</sub></p>

#### 4.6.4 Devolver estrellas

<img src="../img/manual/es/opt_stars.jpg" align="right" width="302" alt="Devolver estrellas">

Devuelve las estrellas a la imagen. Tú eliges su tamaño, brillo y color.<br><i>Término técnico: Reintegrar estrellas</i>

- **Tamaño de las estrellas**: Más pequeño: estrellas finas y discretas, la nebulosa destaca. Más grande: también se ven las estrellas débiles.
- **Nitidez de las estrellas**: Afina el borde de las estrellas; su centro conserva el mismo brillo. 0 = sin enfoque. El límite se comprueba en la imagen para que no aparezcan anillos ni halos oscuros.
- **Atenuar halos**: Reduce el resplandor alrededor de las estrellas brillantes, por ejemplo en tomas con filtro LP. El centro de las estrellas, las nebulosas y las galaxias no cambian. Ninguna estrella queda más oscura que su entorno, así no aparecen huecos. 0 = desactivado.

**Brillo de las estrellas** y los tres controles de color cambian el brillo y el color de las estrellas. Con **Sin estrellas** la imagen se queda sin estrellas, con **Cargar estrellas** usas una imagen de estrellas propia.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_stars_1.jpg" width="48%" alt="Devolver estrellas"> <img src="../img/manual/common/step_stars_2.jpg" width="48%" alt="Devolver estrellas"><br><sub>Sin estrellas y con las estrellas de vuelta</sub></p>

#### 4.6.5 Reducción de ruido fina

<img src="../img/manual/es/opt_finedn.jpg" align="right" width="302" alt="Reducción de ruido fina">

Suaviza el grano que queda en la imagen estirada. Cuatro modelos de IA basados en SCUNet trabajan juntos; 0,25 es la intensidad habitual. El cálculo tarda de uno a tres minutos según la imagen; después, cualquier otra intensidad está disponible al instante.<br><i>Término técnico: SCUNet</i>

Antes de calcular, SmartAstro estima la duración. En equipos lentos puedes elegir menos de cuatro redes de IA, la diferencia casi no se nota.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_finedn_1.jpg" width="48%" alt="Reducción de ruido fina"> <img src="../img/manual/common/step_finedn_2.jpg" width="48%" alt="Reducción de ruido fina"><br><sub>Un trozo de cielo muy ampliado: el grano restante queda suavizado.</sub></p>

## 5. Hubble Studio

El aspecto Hubble no muestra lo que vería el ojo, sino qué gases brillan: hidrógeno (Hα) y azufre (S-II) en dorado y óxido, oxígeno (O-III) en azul. Necesitas una imagen tomada con filtro de doble banda o con filtros individuales de banda estrecha.

### 5.1 Tres caminos hacia el aspecto Hubble

- **Un clic:** elige una paleta en el paso **Hubble Studio** y pulsa **Aplicar**. SmartAstro lo ajusta todo.
- **Sencillo:** **Abrir Hubble Studio** te guía por cinco pasos con pocos controles.
- **Experto:** un clic en el conmutador de la parte superior del estudio. Ofrece doce paletas y todos los ajustes en seis pasos.

<p align="center"><img src="../img/manual/es/studio_window.jpg" width="780" alt="Tres caminos hacia el aspecto Hubble"><br><sub>Hubble Studio en modo Sencillo. La imagen muestra cada cambio al instante.</sub></p>

En todo el estudio se aplica lo mismo:

- Todos los controles empiezan con valores medidos en tu imagen. **↺ Auto** recupera un valor, **Todo automático** lo restablece todo.
- Puedes recorrer los pasos en orden o pulsar directamente una tarjeta de arriba.
- **Aplicar y volver** calcula el aspecto en la imagen y crea una instantánea. Hasta entonces tu imagen no cambia.
- **Cancelar** sale del estudio sin cambiar nada.

### 5.2 Modo Sencillo

<p align="center"><img src="../img/manual/es/st_lines.jpg" width="354" alt="Modo Sencillo"> <img src="../img/manual/es/st_palette.jpg" width="266" alt="Modo Sencillo"><br><sub>Líneas y paleta</sub></p>

- **1 · Líneas:** SmartAstro detecta qué líneas contiene la imagen y resta la luz del hidrógeno que se ha colado en el canal del oxígeno. Aquí ajustas también la SmartMask.
- **2 · Paleta:** **Soft** (dorado y azul delicados), **SHO** (clásica), **HSO** (más cálida), **Dinámico** (suave de naranja a turquesa) o **Natural** (hidrógeno rojo, oxígeno azul).

<img src="../img/manual/es/st_targets.jpg" align="right" width="270" alt="Modo Sencillo">

- **3 · Colores:** los tonos exactos de **Óxido**, **Oro** y **Azul**. Debajo está la **banda de color**: arrastra los tiradores para ensanchar o estrechar un color, o elige **estrecha**, **media** o **ancha**. Los colores de destino y la banda de color actúan en **Soft** y **SHO**.
- **4 · Estruct:** **Estructura** resalta detalles y bordes, **Calma** suaviza el ruido de color en las zonas oscuras.
- **5 · Final:** **Fuerza del color** para todo el conjunto y, además, tres comprobaciones.

<br clear="right">

<p align="center"><img src="../img/manual/es/st_structure.jpg" width="51%" alt="Modo Sencillo"> <img src="../img/manual/es/st_finish.jpg" width="44%" alt="Modo Sencillo"><br><sub>Estructura y final</sub></p>

### 5.3 Las tres comprobaciones

En el último paso SmartAstro mide tu imagen, en los dos modos. Un punto verde significa que todo está bien. Un punto amarillo señala un punto débil. Pasa el ratón por encima para ver el valor medido.

| Comprobación | Qué hacer si se pone amarilla |
|---|---|
| **Las líneas tienen colores claramente distintos** | Vuelve a **Colores**: separa más el dorado y el azul o aumenta la fuerza del color. |
| **El ruido sigue tranquilo** | Activa la SmartMask, sube **Calma** o reduce la estructura y la fuerza del color. |
| **Los núcleos brillantes conservan detalle** | Reduce la estructura. En el modo Experto ayuda la forma de curva **Proteger núcleo**. |

Los puntos son una indicación, no una prohibición. También puedes aplicar el resultado con un punto amarillo.

### 5.4 Modo Experto

<p align="center"><img src="../img/manual/es/expert_window.jpg" width="780" alt="Modo Experto"><br><sub>El modo Experto, paso Paleta</sub></p>

El modo Experto está pensado para trabajar a mano. Toma la paleta del modo Sencillo y empieza con valores recomendados. Cambia solo lo que no te guste. En cada paso, **SmartMask en este paso** decide si el cielo queda protegido.

#### 5.4.1 Paso 1 · Líneas

<img src="../img/manual/es/st_ex_lines.jpg" align="right" width="302" alt="Paso 1 · Líneas">

Aquí se trata de la luz misma, antes de los colores.

- **Reforzar O-III**: Factor sobre el oxígeno, 1 = como se midió.
- **Restar Hα de O-III**: Luz de hidrógeno que se cuela en el canal de oxígeno. La recomendación se mide en tu imagen.
- **Estructura Hα en Hα**: Refuerza el detalle del hidrógeno.
- **Estructura Hα en O-III**: Da al oxígeno débil detalle del hidrógeno.
- **Estructura Hα en S-II**: Da al azufre débil detalle del hidrógeno.
- **S-II desde Hα (a)** y **Separación de S-II (b)**: si tu imagen no contiene azufre medido, SmartAstro lo reconstruye a partir del hidrógeno y el oxígeno. Estos controles determinan su fuerza y cuánto destaca. Con datos reales de S-II aparecen en su lugar **Restar Hα de S-II** y **Restar gradiente residual de S-II**.

<br clear="right">

#### 5.4.2 Paso 2 · Dinámica

<img src="../img/manual/es/st_ex_dynamics.jpg" align="right" width="302" alt="Paso 2 · Dinámica">

¿Qué brillo tienen las partes débiles de una línea frente a los núcleos? La forma de la curva marca la dirección:

- **Suave**: realza con suavidad las partes débiles, adecuada para la mayoría de las imágenes.
- **Envolturas**: saca con fuerza envolturas muy débiles.
- **Lineal**: cambia toda la línea por igual.
- **Proteger núcleo**: contiene los núcleos brillantes para que conserven el detalle.

- **Dinámica O-III**: A la derecha resaltan más las zonas débiles de oxígeno.
- **Dinámica S-II**: A la derecha resaltan más las zonas débiles de azufre.
- **Ecualizador O-III**: A la derecha se aclara la envoltura, a la izquierda el núcleo.
- **Reducir ruido de O-III y S-II**: Suaviza el ruido en las zonas débiles de ambas líneas.

<br clear="right">

#### 5.4.3 Paso 3 · Paleta

<img src="../img/manual/es/st_ex_palette.jpg" align="right" width="302" alt="Paso 3 · Paleta">

Hay doce paletas para elegir. **Mostrar todas las paletas** las muestra una al lado de otra, calculadas a partir de tu propia imagen.

- **Rojo, verde, azul:** la fuerza de cada canal de color. Entre paréntesis se indica de qué línea procede. **Vincular rojo, verde y azul** mueve los tres a la vez.
- **Equilibrar automáticamente**: mide las tres líneas en la nebulosa y las iguala.
- **Ver por separado**: muestra solo un canal de color. Es únicamente para mirar.
- **Separación de canales**: separa mejor el oxígeno y el hidrógeno y da colores más puros.
- **Parecido al Hubble**: 1 da los colores típicos del Hubble, 0 la mezcla pura.

<br clear="right">

#### 5.4.4 Paso 4 · Colores

<img src="../img/manual/es/st_ex_colours.jpg" align="right" width="239" alt="Paso 4 · Colores">

Con **Soft** y **SHO** encuentras aquí los colores de destino y la banda de color, como en el modo Sencillo. Además hay:

- **Protección contra magenta**: Reduce el magenta no deseado. La recomendación depende de cuánto haya en la nebulosa.
- **Desplazar magenta**: Gira solo los tonos magenta: a la derecha hacia rojo, a la izquierda hacia azul.
- **Color de una línea**: elige una línea y cambia **Tono**, **Fuerza del color** y **Brillo** solo donde esa línea predomina.
- **Bordes de color suaves**: suaviza las transiciones entre las bandas de color.

<br clear="right">

#### 5.4.5 Pasos 5 y 6 · Brillo y Final

<img src="../img/manual/es/st_ex_light.jpg" align="right" width="302" alt="Pasos 5 y 6 · Brillo y Final">

Normalmente el brillo queda tal como lo estiraste. También puede venir de una sola línea, los colores no cambian. Hα suele tener el mejor detalle y el menor ruido.

- **Parte de esta línea**: 1 = brillo solo de la línea, 0 = como estirado.
- **Profundidad**: A la derecha la imagen es más oscura y contrastada, a la izquierda más clara. 1 = sin cambios.

En el último paso ajustas **Fuerza del color**, **Calma** y **Intensidad del aspecto**. Ahí están también las tres comprobaciones del capítulo 5.3.

<br clear="right">

### 5.5 Las doce paletas

<p align="center"><img src="../img/manual/es/all_palettes.jpg" width="100%" alt="Las doce paletas"><br><sub>Todas las paletas, calculadas a partir de la misma imagen. Un clic pasa la paleta al estudio.</sub></p>

| Paleta | Rojo · verde · azul | Efecto |
|---|---|---|
| **Soft** | como SHO | Tonos dorados y azules delicados, buena para casi cualquier nebulosa |
| **SHO** | S-II · Hα · O-III | El aspecto Hubble clásico |
| **HSO** | Hα · S-II · O-III | Como SHO, pero más cálida |
| **Dinámico** | mezclado | Suave de naranja a turquesa, según el lugar de la imagen |
| **Natural** | mezclado | Hidrógeno rojizo, oxígeno azul |
| **Natural Oro** | mezclado | Como Natural, con el azufre dorado |
| **HOO** | Hα · O-III · O-III | Rojo y turquesa, ideal para imágenes de doble banda |
| **OSH, OHS, OHH** | primero O-III | Ambientes azules y turquesa para experimentar |
| **HOS, HSS** | primero Hα | Rojo como tono principal, con S-II en azul |

### 5.6 Conviene saber

- Los valores del modo Experto se guardan con tu **proyecto**. No se usan en los archivos de flujo de trabajo ni en el flujo automático, porque solo sirven para esa imagen.
- Los objetos muy pequeños, como la nebulosa del Anillo, pueden quedar grises en el modo **Sencillo** con la paleta SHO si S-II se tomó por separado. Usa entonces el modo **Experto** o la paleta **Soft**.
- ¿El tono aún no es del todo de tu gusto? Los pasos **Desplazar colores** y **Saturación** vienen justo después.

## 6. El flujo automático

El flujo automático procesa por sí solo una imagen o una carpeta entera. Usa las mismas funciones que la ventana principal y vuelve a medir los valores para cada imagen.

<p align="center"><img src="../img/manual/es/auto_dialog.jpg" width="718" alt="El flujo automático"><br><sub>Tres imágenes a partir de cinco archivos: los tres archivos de filtro de M 16 forman una sola imagen.</sub></p>

### 6.1 Elegir las imágenes

- **Imagen actual**: continúa con la imagen abierta en ese momento. Los pasos ya hechos quedan desactivados.
- **Elegir archivos** y **Elegir carpeta**: para imágenes nuevas. Los archivos que van juntos se reconocen y aparecen como una sola imagen. Con varias imágenes apiladas o varias noches puedes elegir si se procesan juntas o por separado.
- **Filtro:** revisa la columna de la derecha. Los archivos marcados en dorado no indican un filtro conocido, ahí SmartAstro ha hecho una suposición.

### 6.2 Ajustar los pasos

<img src="../img/manual/es/auto_steps.jpg" align="right" width="458" alt="Ajustar los pasos">

- **Ajustes recomendados**: todo como lo propone SmartAstro.
- **Últimos ajustes**: como la última vez.
- **Favorito**: aparece cuando has elegido un favorito.
- **Abrir ajustes**: muestra toda la lista de pasos. Aquí activas y desactivas pasos, eliges herramientas y, con un clic en **Valores recomendados**, pones valores propios.

Una marca junto a un control significa que ese valor vale para todas las imágenes. Sin marca se mide de nuevo en cada imagen. SmartAstro omite por sí solo los pasos que una imagen no necesita.

<br clear="right">

### 6.3 Elegir la salida

- **Formato, tamaño y calidad** como al exportar. Por defecto, JPG en resolución completa con calidad 100.
- **En la imagen:** nombres de objetos, firma y cuadro de información.
- **Además:** un archivo FITS, la imagen del flujo de trabajo y una imagen de antes y después.
- **Conservar todos los pasos intermedios**: guarda cada imagen como proyecto con todas las instantáneas. Después puedes seguir trabajándola a mano.

Los resultados quedan en la carpeta **Resultados de SmartAstro** junto a tus imágenes. **Carpeta de destino** cambia el lugar. Debajo, SmartAstro calcula la duración y el espacio necesarios.

### 6.4 Mientras trabaja

Una lista muestra qué imagen se está procesando, qué está terminado y qué se ha omitido. **Detener** detiene el proceso después del paso actual. Al final, **Abrir carpeta** te lleva directamente a los resultados.

### 6.5 Tus propios flujos y el favorito

<img src="../img/manual/es/workflow_dialog.jpg" align="right" width="406" alt="Tus propios flujos y el favorito">

Puedes guardar dos cosas: el flujo de la ventana principal (**Flujo de trabajo › Guardar flujo de trabajo**) y los ajustes del flujo automático (**Guardar flujo automático**). Ambos están en la misma carpeta, que puedes cambiar con **Elegir carpeta**.

En **Flujo de trabajo › Administrar flujos de trabajo** conviertes uno de ellos en **favorito** con **Marcar como favorito**. Cada imagen nueva y el flujo automático empiezan entonces con él. **Restablecer favorito** recupera el estándar, el archivo guardado se conserva.

<br clear="right">

## 7. Guardar los resultados

### 7.1 Exportar

<img src="../img/manual/es/export_dialog.jpg" align="right" width="478" alt="Exportar">

**Guardar resultado** o **Ctrl+E** guarda la imagen que estás viendo. La vista previa muestra exactamente lo que irá al archivo.

- **JPG** ocupa poco y se abre en todas partes, ideal para compartir.
- **PNG** y **TIFF** guardan 16 bits sin pérdida, para imprimir o editar.
- **FITS** está pensado para otros programas de astronomía: con coordenadas del cielo y siempre sin rótulos.
- **Tamaño**: resolución completa o menor, por ejemplo para foros, Full HD o Instagram.
- **En la imagen**: nombres de objetos, cuadrícula, escala, firma y cuadro de información.

Si las estrellas aún no han vuelto a la imagen, SmartAstro te avisa antes de guardar.

<br clear="right">

### 7.2 Rotular

<p align="center"><img src="../img/manual/es/deco_objects.jpg" width="37%" alt="Rotular"> <img src="../img/manual/es/deco_sign.jpg" width="34%" alt="Rotular"> <img src="../img/manual/es/deco_info.jpg" width="24%" alt="Rotular"><br><sub>Objetos, firma y cuadro de información</sub></p>

- **Objetos:** nombra nebulosas, galaxias y cúmulos estelares. Elige estilo, cantidad, tamaño de letra y color. **Carta estelar (color según el tipo)** colorea según el tipo de objeto.
- **Firma:** tu nombre o un logotipo, con letra, posición, tamaño y opacidad.
- **Cuadro de información:** SmartAstro rellena solo el nombre, los números de catálogo, la distancia, el equipo y la exposición. Cada línea se puede cambiar o desactivar. Si no reconoce el objeto, escribe por ejemplo M 51 en el campo **Nombre**.

Estos ajustes valen para todas las salidas y para el flujo automático. En las ventanas de exportar y fundir los abres con **Abrir ajustes de rótulos**.

### 7.3 Imagen del flujo de trabajo

<img src="../img/manual/es/poster_dialog.jpg" align="right" width="478" alt="Imagen del flujo de trabajo">

La imagen del flujo de trabajo muestra todo el camino desde la imagen apilada hasta el resultado, paso a paso y en mosaico.

- El título, la segunda línea y tu nombre se eligen libremente.
- **Mostrar estos pasos**: quita la marca de los pasos que no quieras mostrar.
- **Mostrar el resultado en grande debajo**: la imagen final en grande debajo del mosaico, si quieres con cuadrícula, nombres de objetos y escala.
- **Elegir el recorte en la imagen**: todas las casillas muestran entonces justo ese recorte. Merece la pena con objetos pequeños.

<br clear="right">

### 7.4 Antes/después

<img src="../img/manual/es/beforeafter_dialog.jpg" align="right" width="478" alt="Antes/después">

A la izquierda la imagen apilada, a la derecha tu resultado, con el mismo recorte del cielo.

- **Formato de imagen**: **16:9** para la web y Facebook, **1:1** para Instagram, **4:5** para Reddit y el móvil (aquí las imágenes van una encima de otra) o la imagen entera.
- **Elegir el recorte en la imagen**: elegir tú la zona mostrada.
- **Mostrar en la imagen de después**: nombres de objetos, firma y cuadro de información.

<br clear="right">

### 7.5 Processing Clip

<img src="../img/manual/es/clip_dialog.jpg" align="right" width="478" alt="Processing Clip">

El Processing Clip muestra el procesado en un vídeo corto. Los pasos se funden suavemente unos con otros.

- **Mostrar estos pasos**: al menos dos pasos.
- **Mostrar los nombres de los pasos**: el nombre de cada paso aparece abajo a la izquierda en la imagen.
- **Duración**: de 6 a 14 segundos.
- **MP4 (vídeo)**: todos los colores y archivo pequeño, bueno para Reddit, YouTube, Instagram y Facebook.
- **GIF (animación)**: se repite sin fin en todas partes, pero tiene menos colores y ocupa mucho más.

<br clear="right">

### 7.6 Fundir

<p align="center"><img src="../img/manual/es/blend_dialog.jpg" width="666" alt="Fundir"><br><sub>El núcleo trabajado de la nebulosa (A) en la versión más tranquila después de estirar (B), con transición circular</sub></p>

**Fundir** mezcla dos instantáneas en una imagen nueva. Así puedes colocar, por ejemplo, un núcleo de nebulosa muy trabajado en un cielo tranquilo, o hacer que los colores naturales pasen poco a poco al aspecto Hubble.

1. **Imágenes:** elige la imagen A y la imagen B. **Intercambiar A y B** las intercambia.
2. **Dirección:** la transición viene de un lado, de una esquina o en forma de círculo alrededor de un punto.
3. **Transición:** arrastra la línea en la propia imagen o usa los controles **Posición**, **Borde suave**, **Intensidad** y **Peso B ↔ A**.
4. **Vista:** comprueba la mezcla, cada imagen por separado o la máscara.
5. **Salida:** guarda como JPG, PNG o TIFF, si quieres con firma y cuadro de información.

Tus instantáneas no cambian. Si quieres seguir trabajando con la mezcla, tráela a la barra de instantáneas con **Añadir imagen propia**.

## 8. Ajustes y mantenimiento

### 8.1 Herramientas externas

<img src="../img/manual/es/tools_dialog.jpg" align="right" width="458" alt="Herramientas externas">

**Ajustes › Programas externos** muestra todos los programas con los que trabaja SmartAstro.

- **Buscar** encuentra por sí solo un programa instalado. Con **…** eliges el archivo a mano.
- **Probar** procesa una pequeña imagen de prueba. Si después ves una marca verde, todo funciona.
- **Descargar** abre la página del fabricante.
- **GraXpert calcula con:** **Automático** usa la tarjeta gráfica y pasa al procesador si hay problemas. **Tarjeta gráfica** lo intenta de nuevo tras un fallo.
- **SyQon:** abre SyQon Studio una vez e inicia sesión para que descargue sus modelos de IA.

<br clear="right">

### 8.2 Catálogos para trabajar sin internet

<p align="center"><img src="../img/manual/es/catalog_dialog.jpg" width="395" alt="Catálogos para trabajar sin internet"></p>

Los dos catálogos son opcionales. Sin ellos, SmartAstro obtiene de internet los datos necesarios para cada campo.

| Catálogo | Para qué | Tamaño |
|---|---|---|
| **Catálogo estelar** | **Encontrar posición** | aprox. 1,1 GB |
| **Catálogo de espectros** | **Calibración de color** | 20,9 GB en 48 partes |

La descarga se hace en segundo plano. Puedes cancelarla y continuar más tarde. En el catálogo de espectros, cada parte terminada se usa enseguida. Los archivos están en la carpeta de SmartAstro, en `catalog`.

### 8.3 Idioma y actualizaciones

<img src="../img/manual/es/update_dialog.jpg" align="right" width="364" alt="Idioma y actualizaciones">

SmartAstro habla español, inglés, alemán, francés y chino. El idioma se cambia en **Ajustes › Idioma**.

Una vez al día, SmartAstro busca al iniciarse una versión nueva y muestra qué ha cambiado. Para actualizar, solo tienes que sustituir el EXE antiguo por el nuevo. Los proyectos, los flujos de trabajo y los ajustes se conservan.

<br clear="right">

### 8.4 Proyectos y espacio en disco

Un proyecto contiene todas las instantáneas en calidad completa, así que ocupa fácilmente de uno a cuatro gigabytes. **Archivo › Liberar espacio** muestra todos los proyectos de la carpeta de trabajo con su tamaño:

- **Borrar pasos intermedios**: solo quedan la primera y la última imagen como FITS. Después el proyecto ya no se puede abrir.
- **Borrar por completo**: el proyecto entero va a la papelera de reciclaje.

Tus imágenes originales no se tocan nunca. SmartAstro te avisa al iniciarse cuando los proyectos ocupan mucho espacio. Puedes desactivar ese aviso. La carpeta de trabajo se cambia con la **casa** de la barra de título, por ejemplo a un disco más grande.

### 8.5 Informar de un problema

**Ajustes › Informar de un problema** crea un archivo de texto con datos de tu PC y el registro del programa. Envíalo a la dirección de correo indicada y explica brevemente qué ha pasado. No se envía nada por sí solo. El archivo no contiene imágenes, ni nombre de usuario, ni nombres de tus carpetas. Pueden aparecer nombres de archivos, y puedes abrirlo y leerlo antes.

## 9. Ayuda con problemas

| Lo que ves | Lo que ayuda |
|---|---|
| **La imagen está casi negra.** | Es normal hasta el paso **Estirar**. SmartAstro la aclara para mostrarla, los datos siguen siendo lineales. |
| **El aspecto Hubble se omite.** | Necesita un filtro de doble banda o de banda estrecha. Revisa el filtro en el paso **Calibración de color**. |
| **Añadir Hα está bloqueado.** | El paso necesita dos archivos de la misma galaxia, sin y con filtro de doble banda. Abre los dos juntos. |
| **No se encuentra la posición.** | Comprueba la conexión a internet o descarga el catálogo estelar. Quita las estrellas solo después. |
| **Quedan estrellas después de Quitar estrellas.** | Marca **Minucioso (tarda más)** o compara con otra herramienta. |
| **El cielo tiene manchas o colores.** | Activa la SmartMask y reduce la saturación. En Hubble Studio ayuda **Calma**. |
| **Los núcleos están quemados.** | En el paso **Estirar**, reduce el control **Brillo de los núcleos**. |
| **Un paso tarda mucho.** | Sin una tarjeta gráfica rápida, las herramientas de IA calculan con el procesador. SmartAstro muestra el avance. **Probar** en los ajustes indica si el programa funciona. |
| **Un punto amarillo en Hubble Studio.** | Pasa el ratón por encima y consulta el capítulo 5.3. |
| **SmartAstro se cerró de forma inesperada.** | Ábrelo de nuevo y pulsa **Continuar**. Tus pasos siguen ahí. |

## 10. Atajos de teclado

| Teclas | Función | Teclas | Función |
|---|---|---|---|
| `Ctrl+N` | **Nuevo** | `Ctrl+K` | **A la ventana de comparación** |
| `Ctrl+O` | **Abrir imagen(es)** | `Ctrl+B` | **Comparación A/B** |
| `Ctrl+S` | **Guardar proyecto** | `Ctrl+0` | **Ajustar** |
| `Ctrl+L` | **Abrir proyecto** | `Ctrl+1` | **100 %** |
| `Ctrl+Q` | **Salir** | `Ctrl+Z` | **Deshacer el último paso** |
| `Ctrl+E` | **Exportar** |  |  |

<p align="center"><img src="../img/manual/common/closing.jpg" width="100%" alt="IC 410"><br><sub>¡SmartAstro te desea cielos despejados! Aquí, IC 410, los Renacuajos, procesada con el flujo automático.</sub></p>

