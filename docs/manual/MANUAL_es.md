<p align="center"><img src="../img/logo.png" width="96" alt="SmartAstro"></p>

<h1 align="center">SmartAstro · Manual de usuario</h1>

<p align="center"><b>Todos los menús, todas las fases, todos los pasos y todos los controles de SmartAstro explicados.</b><br><sub>SmartAstro 1.12.26a</sub></p>

🌐 [English](MANUAL_en.md) · [Deutsch](MANUAL_de.md) · [Español](MANUAL_es.md) · [Français](MANUAL_fr.md) · [简体中文](MANUAL_zh.md)

---

## Índice

- [1. La ventana del programa](#1-la-ventana-del-programa)
  - [1.1 Barra de título](#11-barra-de-título)
  - [1.2 Barra de menús](#12-barra-de-menús)
- [2. La ventana principal](#2-la-ventana-principal)
  - [2.1 Fases](#21-fases)
  - [2.2 Lista de pasos](#22-lista-de-pasos)
  - [2.3 Opciones](#23-opciones)
  - [2.4 Zona de imagen y barras de herramientas](#24-zona-de-imagen-y-barras-de-herramientas)
  - [2.5 Barra de instantáneas](#25-barra-de-instantáneas)
- [3. Fases y pasos](#3-fases-y-pasos)
  - [3.1 Fase Preparar](#31-fase-preparar)
  - [3.2 Fase Calibrar](#32-fase-calibrar)
  - [3.3 Fase Aclarar](#33-fase-aclarar)
  - [3.4 Fase Estirar](#34-fase-estirar)
  - [3.5 Fase Color](#35-fase-color)
  - [3.6 Fase Pulir](#36-fase-pulir)
- [4. Flujo automático](#4-flujo-automático)
- [5. Menú Salida](#5-menú-salida)
  - [5.1 Exportar](#51-exportar)
  - [5.2 Rótulos de objetos](#52-rótulos-de-objetos)
  - [5.3 Firma](#53-firma)
  - [5.4 Recuadro de información](#54-recuadro-de-información)
  - [5.5 Imagen del flujo](#55-imagen-del-flujo)
  - [5.6 Antes/después](#56-antesdespués)
- [6. Instantáneas](#6-instantáneas)
- [7. Atajos de teclado](#7-atajos-de-teclado)

---


## 1. La ventana del programa

La ventana de SmartAstro tiene cuatro zonas: arriba la barra de título con los menús, a la izquierda la columna con fases, pasos y opciones, en el centro la imagen y a la derecha las instantáneas.

<p align="center"><img src="../img/es/window_full.jpg" alt="La ventana del programa"></p>


### 1.1 Barra de título

<p align="center"><img src="../img/es/titlebar.png" alt="Barra de título"></p>

- **Casa**: elegir la carpeta de trabajo donde SmartAstro guarda imágenes y datos de proyecto.
- **Hoja**: empezar de nuevo con la ventana vacía (como Archivo › Nuevo).
- **Disquete**: guardar el proyecto con todas las instantáneas.
- **Carpeta**: abrir un proyecto guardado.
- **?**: acerca de SmartAstro, versión y licencias.
- **Taza**: apoyar el desarrollo gratuito de SmartAstro.
- A la derecha: el nombre del proyecto abierto y los botones habituales de la ventana.


### 1.2 Barra de menús

Cada menú se muestra abierto a continuación, seguido de lo que hacen sus entradas.


#### 1.2.1 Archivo

<p align="center"><img src="../img/es/menu_0.png" width="520" alt="Archivo"></p>

| Entrada | Función |
|---|---|
| **Nuevo** | Ventana vacía, como tras reiniciar. |
| **Abrir imagen(es)** | Abre una imagen, o dos o tres imágenes de filtro único a la vez. |
| **Guardar proyecto** | Guarda todas las instantáneas como proyecto. |
| **Abrir proyecto** | Abre un proyecto guardado y continúa donde lo dejó. |
| **Mostrar cabecera FITS** | Muestra la cabecera FITS (datos de la toma). |
| **Liberar espacio** | Busca archivos de proyecto antiguos y los mueve a la papelera. |
| **Salir** | Cierra SmartAstro (pregunta antes si hay algo sin guardar). |


#### 1.2.2 Salida

<p align="center"><img src="../img/es/menu_1.png" width="520" alt="Salida"></p>

| Entrada | Función |
|---|---|
| **Exportar** | Guarda la imagen actual como JPG, PNG, TIFF o FITS. |
| **Nombres de objetos** | Nombres de nebulosas, galaxias y cúmulos. |
| **Firma** | Su nombre o logotipo en la imagen. |
| **Cuadro de información** | Recuadro con los datos de la imagen. |
| **Imagen del flujo de trabajo** | Todos los pasos como mosaico en una imagen. |
| **Antes/después** | Apilado original y resultado lado a lado. |


#### 1.2.3 Ver

<p align="center"><img src="../img/es/menu_2.png" width="520" alt="Ver"></p>

| Entrada | Función |
|---|---|
| **A la ventana de comparación** | Abre el estado mostrado en su propia ventana. |
| **Comparación A/B** | Cortina entre el estado A/B y el actual. |
| **Ajustar** | Imagen completa en la ventana. |
| **100 %** | Un píxel de pantalla por píxel de imagen. |
| **Activar/desactivar ayudas emergentes** | Activa o desactiva las explicaciones breves bajo el ratón. |


#### 1.2.4 Flujo de trabajo

<p align="center"><img src="../img/es/menu_3.png" width="520" alt="Flujo de trabajo"></p>

| Entrada | Función |
|---|---|
| **Deshacer el último paso** | Quita el último paso calculado. |
| **Guardar flujo de trabajo** | Guarda el orden, las herramientas y los valores de los pasos. |
| **Cargar flujo de trabajo** | Carga un flujo guardado. |
| **Administrar flujos de trabajo** | Borrar un flujo o marcarlo como favorito (se carga en cada inicio). |
| **Restablecer valores predeterminados** | Volver al flujo estándar. |


#### 1.2.5 Flujo automático

**✦ Flujo automático** es un botón directamente en la barra de menús. Abre la ventana del flujo automático (capítulo 4).


#### 1.2.6 Ajustes

<p align="center"><img src="../img/es/menu_5.png" width="520" alt="Ajustes"></p>

<p align="center"><img src="../img/es/menu_5_sub.png" width="560" alt="Idioma"></p>

| Entrada | Función |
|---|---|
| **Programas externos** | Rutas de GraXpert, Cosmic Clarity, RC Astro y StarNet, con prueba. |
| **Catálogo estelar (sin conexión)** | Catálogo estelar Gaia local opcional: descargar (aprox. 1,1 GB), estado, eliminar. Hace «Encontrar posición» más rápido y utilizable sin conexión. |
| **Idioma** | Idioma del programa (tras reiniciar). |
| **Buscar actualizaciones** | Busca una versión más reciente en GitHub. |


## 2. La ventana principal


### 2.1 Fases

<p align="center"><img src="../img/es/phases.png" width="340" alt="Fases"></p>

Las seis tarjetas arriba a la izquierda son las fases del procesado. Cada una muestra una pequeña constelación que gana estrellas con cada paso terminado y el número de pasos terminados. Un clic en una tarjeta muestra sus pasos. La línea de color sigue un cielo nocturno del anochecer al amanecer: muestra dónde está usted dentro de todo el flujo.


### 2.2 Lista de pasos

<p align="center"><img src="../img/es/steplist.png" width="340" alt="Lista de pasos"></p>

Los pasos de la fase elegida. Estrella llena = hecho, estrella vacía = pendiente, gris = omitido. Los pasos se pueden mover arrastrando dentro de su fase. **+ Insertar función** añade otro paso (también uno que ya existe, por ejemplo una segunda reducción de ruido).


### 2.3 Opciones

<p align="center"><img src="../img/es/options.png" width="340" alt="Opciones"></p>

- **Herramienta**: los métodos disponibles para el paso. **Comparar todo** calcula varios y los muestra lado a lado.
- **Controles deslizantes**: cada control empieza con el valor medido en su imagen. **↺ Auto** junto a un control lo devuelve a ese valor; **Valores recomendados** los devuelve todos.
- **Vista previa en vivo**: las herramientas en vivo muestran cada cambio al instante. Solo se aplica con **Ejecutar**.
- **SmartMask**: limita el paso a la nebulosa o galaxia. **Fuerza de la máscara** 1 = ceñida al objeto, 0 = toda la imagen. **Mostrar máscara** muestra la zona.
- **Ejecutar** calcula el paso. Usted se queda en el paso y **Paso siguiente** queda resaltado. Si vuelve a cambiar un valor, se resalta de nuevo **Ejecutar**.
- **Omitir** salta el paso, **↺** (restablecer) lo deshace. **← Paso anterior** y **Paso siguiente →** cambian de paso sin calcular nada.
- Las herramientas que necesitan un programa externo muestran **⚙ Configurar ruta …** mientras no esté configurado.


### 2.4 Zona de imagen y barras de herramientas

<p align="center"><img src="../img/es/toolbars.png" alt="Zona de imagen y barras de herramientas"></p>

- **Ajustar** muestra toda la imagen, **100 %** un píxel de pantalla por píxel de imagen. La rueda del ratón hace zoom, arrastrar mueve la imagen.
- **Comparación A/B** (Ctrl+B) pone una cortina sobre la imagen: a la izquierda el estado marcado para A/B, a la derecha el actual.
- **A la ventana de comparación** (Ctrl+K) abre el estado actual en su propia ventana. **Vinculado**: zoom y desplazamiento actúan igual en todas las ventanas.
- **Guardar resultado** (Ctrl+E) abre la exportación (capítulo 5.1).
- Fila **Imagen**: **Info** (objeto, campo, exposición, equipo), **Cuadrícula** (coordenadas celestes), **Objetos** (nombres de nebulosas, galaxias y cúmulos), **Escala** (escala y brújula). La posición en el cielo se busca automáticamente cuando hace falta.
- A la derecha de la fila: tamaño de la imagen y si aún es lineal o ya está estirada. La barra de estado inferior muestra el archivo.

<p align="center"><img src="../img/es/ab_compare.jpg" width="420" alt="Comparación A/B: cortina entre dos estados"> <img src="../img/es/layers_on.jpg" width="420" alt="Recuadro de información y nombres de objetos sobre la imagen"><br><sub>Comparación A/B: cortina entre dos estados  ·  Recuadro de información y nombres de objetos sobre la imagen</sub></p>


### 2.5 Barra de instantáneas

Cada paso calculado se guarda como instantánea con una imagen pequeña, la herramienta y los valores usados. El capítulo 6 lo explica todo.

<!-- pagebreak -->

## 3. Fases y pasos

Este capítulo recorre cada paso en el orden del flujo estándar. Cada paso muestra dos ejemplos reales lado a lado: a la izquierda la **galaxia Waterbug (NGC 5033)**, una imagen en color de banda ancha, a la derecha **NGC 7000** con filtro de doble banda, terminada con el look Hubble **Soft**. Cada mitad muestra la columna izquierda de la ventana con las opciones usadas y el resultado en la imagen.


### 3.1 Fase Preparar

*lineal · limpiar*


#### 3.1.1 Recortar

Recorta los bordes irregulares que deja el apilado. Mejor como primer paso, para que los bordes no molesten en los pasos siguientes.  
*Término técnico: SmartCrop*

**Controles:**

- **Ángulo**
- **Quitar bordes vacíos**
- **Mostrar ruido**

<p align="center"><img src="../img/es/step_crop.jpg" alt="Ejemplo · Recortar"></p>


#### 3.1.2 Encontrar posición

Averigua qué parte del cielo aparece en la imagen comparando las estrellas con el catálogo Gaia. La calibración de color, los nombres de objetos y el cuadro de información lo necesitan. Solo hace falta internet la primera vez para esta parte del cielo.  
*Término técnico: Plate solving*

**Catálogo estelar sin conexión (opcional)**

<img src="../img/es/catalog_dialog.png" align="right" width="400" alt="Ajustes › Catálogo estelar (sin conexión)">

Sin más descargas, **Encontrar posición** pide a servidores en línea las estrellas de cada nueva zona del cielo. Opcionalmente se puede descargar una vez un catálogo estelar Gaia DR3 local: así **Encontrar posición** es más rápido y funciona sin internet. En las opciones del paso, el apartado **Catálogo estelar** muestra si está instalado; si no, **Descargar catálogo Gaia** inicia la descarga. Lo mismo está en **Ajustes › Catálogo estelar (sin conexión)**, junto con **Eliminar**.

- Descarga: aprox. 1,1 GB, aprox. 1,5 GB descomprimido, guardado en la carpeta de SmartAstro en `catalog\gaia`.
- El progreso muestra megabytes, velocidad y tiempo restante. **Cancelar** detiene la descarga; al iniciarla de nuevo continúa donde se detuvo. La descarga se ejecuta en segundo plano, puedes seguir trabajando.
- Datos: Gaia DR3 (ESA/Gaia/DPAC), Siril Astrometry Catalogue, licencia CC BY 4.0.

<p align="center"><img src="../img/es/step_solve.jpg" alt="Ejemplo · Encontrar posición"></p>


#### 3.1.3 Quitar píxeles calientes

Encuentra píxeles sueltos demasiado brillantes (calientes, rojos) o demasiado oscuros (fríos, azules) y los sustituye por su entorno. Los valores salen de tu imagen; los núcleos de las estrellas quedan protegidos.  
*Término técnico: Cosmetic Correction*

**Controles:**

- **Píxeles calientes**
- **Píxeles fríos**
- **Mostrar en la imagen**

<p align="center"><img src="../img/es/step_cosmetic.jpg" alt="Ejemplo · Quitar píxeles calientes"></p>


#### 3.1.4 Quitar gradiente

Quita la contaminación lumínica y el brillo desigual del fondo, para que el cielo sea igual de oscuro en todas partes.  
*Término técnico: Background Extraction*

**Herramientas:** **SmartGradient** · **GraXpert** ¹ · **Comparar ambos**

**Controles:**

- **Intensidad**

<p align="center"><img src="../img/es/step_gradient.jpg" alt="Ejemplo · Quitar gradiente"></p>


#### 3.1.5 Neutralizar el fondo

Deja el fondo del cielo en un gris neutro. Automático: SmartAstro encuentra por sí mismo las zonas de cielo más oscuras y sin estrellas (no hace falta ningún rectángulo) e iguala allí los tres canales de color con un desplazamiento. Intensidad 100 % = totalmente neutro; menos conserva algo del tono original del cielo.  
*Término técnico: Background Neutralization*

**Herramientas:** **Automático**

**Controles:**

- **Intensidad**

<p align="center"><img src="../img/es/step_bgneutral.jpg" alt="Ejemplo · Neutralizar el fondo"></p>


### 3.2 Fase Calibrar

*lineal · color*


#### 3.2.1 Calibración de color

Da colores reales: el brillo de cada estrella en rojo, verde y azul se compara con su espectro medido por Gaia, según la cámara y el filtro. Después, una estrella como el Sol es blanca y el cielo gris neutro.  
*Término técnico: SPCC*

**Controles:**

- **Ancho de banda Hα / SII (nm)**
- **Ancho de banda OIII (nm)**

<p align="center"><img src="../img/es/step_spcc.jpg" alt="Ejemplo · Calibración de color"></p>


#### 3.2.2 Quitar dominante verde

Quita una dominante verde. La intensidad se mide en la imagen; normalmente basta con mucho menos de 1, si no el cielo se vuelve rojizo.  
*Término técnico: SCNR*

**Controles:**

- **Intensidad**

<p align="center"><img src="../img/es/step_scnr.jpg" alt="Ejemplo · Quitar dominante verde"></p>


### 3.3 Fase Aclarar

*lineal · nitidez, ruido, estrellas*


#### 3.3.1 Enfocar

Recupera los detalles difuminados por la atmósfera y la óptica. Funciona mejor mientras la imagen aún es lineal.  
*Término técnico: Deconvolution*

**Herramientas:** **BlurXTerminator** ¹ · **GraXpert** ¹ · **Cosmic Clarity** ¹ · **Manual** · **Comparar todos**

**Controles:**

- **Intensidad**

<p align="center"><img src="../img/es/step_sharpen.jpg" alt="Ejemplo · Enfocar"></p>


#### 3.3.2 Reducir ruido

Suaviza el ruido granulado, sobre todo en el fondo oscuro. Demasiado hace que la imagen parezca de cera.  
*Término técnico: Noise Reduction*

**Herramientas:** **NoiseXTerminator** ¹ · **GraXpert** ¹ · **Cosmic Clarity** ¹ · **Manual** · **Comparar todos**

**Controles:**

- **Intensidad**
- **Color**

<p align="center"><img src="../img/es/step_denoise.jpg" alt="Ejemplo · Reducir ruido"></p>


#### 3.3.3 Quitar estrellas

Separa las estrellas de la nebulosa. Así la nebulosa se puede trabajar con más fuerza; las estrellas vuelven al final.  
*Término técnico: Star Removal*

**Herramientas:** **StarXTerminator** ¹ · **StarNet** ¹ · **Comparar todos**

<p align="center"><img src="../img/es/step_starless.jpg" alt="Ejemplo · Quitar estrellas"></p>


### 3.4 Fase Estirar

*tonos*


#### 3.4.1 Estirar

Hace visible la imagen en bruto casi negra aclarando sus partes oscuras. El paso más importante.  
*Término técnico: Stretch*

**Herramientas:** **SmartStretch** · **Estiramiento equilibrado** · **Estiramiento híbrido** · **Estiramiento de medios tonos** · **Comparar todos**

**Controles:**

- **Intensidad**: Estira toda la imagen más (derecha) o menos (izquierda). 0 = medido en la imagen.
- **Brillo del fondo**: Qué tan claro queda el cielo vacío en la imagen terminada. La franja muestra el cielo real de tu imagen en cada posición del regulador. Se aplica a todos los estiramientos a la vez, también a «Comparar todos». «Valores recomendados» devuelve a cada uno su propio valor.
- **Recorte de sombras**: Todo lo más oscuro que este límite se vuelve negro. Más a la derecha: más contraste, pero las nebulosas débiles pueden perderse.
- **Mostrar nebulosa débil**: Hace visible la nebulosa que apenas destaca del cielo, sin aumentar el grano. Con objetos bien visibles el regulador queda en 0.
- **Vista previa en vivo**: Muestra cada cambio en la imagen al instante. Solo se aplica con «Aplicar».
- **Brillo del objeto**
- **Estructura**: A la derecha: más contraste donde el objeto tiene estructura real. A la izquierda: más uniforme.
- **Brillo de los núcleos**: Qué tan claras quedan las partes más brillantes del objeto. A la izquierda se conserva más detalle en el centro.
- **Color en el objeto**: A la derecha más intenso, a la izquierda más suave. El ajuste automático evita que la imagen resulte chillona.
- **Extensiones débiles**: Las partes muy débiles unidas al objeto (colas de marea, brazos exteriores, una pluma tenue) se realzan suavemente como un brillo uniforme. El cielo vacío no cambia. 0 = desactivado.
- **Base lechosa**: Coloca las estructuras de SmartStretch sobre la base suave y lechosa del estirado Hybrid. Solo el brillo a gran escala viene de Hybrid; las estructuras finas, los colores y el grano siguen siendo de SmartStretch. 0 = desactivado, 1 = base igual que Hybrid.
- **Máscara más pequeña / más grande**
- **Mostrar la máscara sobre la imagen**

<p align="center"><img src="../img/es/step_stretch.jpg" alt="Ejemplo · Estirar"></p>


#### 3.4.2 Curvas

Aclara la nebulosa o la galaxia u oscurece un poco el cielo. La curva empieza neutra y no cambia nada. Cinco puntos se colocan en los lugares característicos de tu imagen: cielo, estructuras finas, objeto, estructuras brillantes y núcleos.  
*Término técnico: Curves*

**Controles:**

- **Cielo**
- **Estructuras finas**
- **Objeto**
- **Estructuras brillantes**
- **Núcleos**
- **Intensidad de la máscara**
- **Vista previa en vivo**: Muestra cada cambio en la imagen al instante. Solo se aplica con «Aplicar».
- **Usar SmartMask**
- **Mostrar la máscara sobre la imagen**

<p align="center"><img src="../img/es/step_curves.jpg" alt="Ejemplo · Curvas"></p>


### 3.5 Fase Color

*estirada · dar forma a los colores*


#### 3.5.1 Aspecto Hubble

El hidrógeno se vuelve dorado y el oxígeno azul, como en las conocidas imágenes del Hubble. SmartAstro busca en segundo plano el ajuste más cercano a los colores típicos del Hubble; tú solo eliges la variante. Pensado para imágenes de doble banda y de banda estrecha. Para más paletas y más ajustes de los colores, usa el programa QHC - Quick Hubble Creator.  
*Término técnico: Hubble Palette*

**Herramientas:** **Soft**: Oro y azul suaves · **SHO**: Aspecto Hubble clásico: oro y azul · **HSO**: Como SHO, pero más cálido · **Dinámico**: Suave, de naranja a verde azulado · **Natural**: Hidrógeno rojo, oxígeno azul · **Comparar todos**: Los cinco uno al lado del otro

**Controles:**

- **Cantidad de azul (oxígeno)**: A la derecha: más parte de la nebulosa se vuelve azul; a la izquierda: más oro
- **Cantidad de rojo (azufre)**: A la derecha: más parte de la nebulosa se vuelve rojo óxido; a la izquierda: más oro
- **Intensidad del color**
- **Intensidad del aspecto**
- **Color objetivo oro**: Tono del hidrógeno y del azufre: a la izquierda más rojo, a la derecha más amarillo
- **Color objetivo partes oscuras**: Tono de las partes oscuras y débiles del oro: a la izquierda rojo óxido, a la derecha naranja
- **Color objetivo azul**: Tono del oxígeno: a la izquierda verde azulado, a la derecha azul intenso
- **Intensidad de la máscara**
- **Vista previa en vivo**: Muestra cada cambio en la imagen al instante. Solo se aplica con «Aplicar».
- **Usar SmartMask**
- **Mostrar la máscara sobre la imagen**

> La galaxia Waterbug es una imagen de banda ancha: allí el look Hubble se omite y solo actúa en la imagen de doble banda.

<p align="center"><img src="../img/es/step_hubble.jpg" alt="Ejemplo · Aspecto Hubble"></p>


#### 3.5.2 Desplazar colores

Gira colores sueltos hacia sus vecinos sin cambiar el brillo. Solo ocurre automáticamente después del aspecto Hubble. Las imágenes con colores naturales no cambian.  
*Término técnico: Selective Color*

**Herramientas:** **Desplazar colores**

**Controles:**

- **Rojo**
- **Amarillo**
- **Verde**
- **Cian**
- **Azul**
- **Magenta**
- **Intensidad de la máscara**
- **Vista previa en vivo**: Muestra cada cambio en la imagen al instante. Solo se aplica con «Aplicar».
- **Usar SmartMask**
- **Mostrar la máscara sobre la imagen**

<p align="center"><img src="../img/es/step_colorshift.jpg" alt="Ejemplo · Desplazar colores"></p>


#### 3.5.3 Saturación

Hace los colores más intensos o más tranquilos, todos juntos o cada color por separado.  
*Término técnico: Saturation*

**Controles:**

- **Todos los colores**: 1 = sin cambios
- **Rojo**
- **Amarillo**
- **Verde**
- **Cian**
- **Azul**
- **Magenta**
- **Intensidad de la máscara**
- **Vista previa en vivo**: Muestra cada cambio en la imagen al instante. Solo se aplica con «Aplicar».
- **Usar SmartMask**
- **Mostrar la máscara sobre la imagen**

<p align="center"><img src="../img/es/step_saturation.jpg" alt="Ejemplo · Saturación"></p>


### 3.6 Fase Pulir

*estirada · estrellas de vuelta al final*


#### 3.6.1 Contraste local

Hace que las estructuras de la nebulosa destaquen más, sin aumentar el ruido del fondo.  
*Término técnico: Local Contrast*

**Herramientas:** **Contraste local**

**Controles:**

- **Intensidad**
- **Tamaño de las estructuras**: A la izquierda filamentos finos, a la derecha formas grandes
- **Intensidad de la máscara**
- **Vista previa en vivo**: Muestra cada cambio en la imagen al instante. Solo se aplica con «Aplicar».
- **Usar SmartMask**
- **Mostrar la máscara sobre la imagen**

<p align="center"><img src="../img/es/step_localcontrast.jpg" alt="Ejemplo · Contraste local"></p>


#### 3.6.2 Quitar velo

Quita un velo lechoso de la nebulosa y da más profundidad.  
*Término técnico: Veil*

**Controles:**

- **Intensidad**
- **Intensidad de la máscara**
- **Vista previa en vivo**: Muestra cada cambio en la imagen al instante. Solo se aplica con «Aplicar».
- **Usar SmartMask**
- **Mostrar la máscara sobre la imagen**

<p align="center"><img src="../img/es/step_veil.jpg" alt="Ejemplo · Quitar velo"></p>


#### 3.6.3 Transparencia de nebulosa

Hace que las nebulosas densas parezcan más transparentes, para que se vean mejor sus capas interiores.  
*Término técnico: Nebula Transparency*

**Controles:**

- **Intensidad**
- **Intensidad de la máscara**
- **Vista previa en vivo**: Muestra cada cambio en la imagen al instante. Solo se aplica con «Aplicar».
- **Usar SmartMask**
- **Mostrar la máscara sobre la imagen**

<p align="center"><img src="../img/es/step_transparency.jpg" alt="Ejemplo · Transparencia de nebulosa"></p>


#### 3.6.4 Reducción de ruido fina

Suaviza el grano que queda en la imagen estirada. Cuatro modelos de IA basados en SCUNet trabajan juntos; 0,25 es la intensidad habitual. El cálculo tarda de uno a tres minutos según la imagen; después, cualquier otra intensidad está disponible al instante.  
*Término técnico: SCUNet*

**Herramientas:** **SCUNet Unified Smoothing**: Cuatro modelos de IA en uno

**Controles:**

- **Intensidad**

<p align="center"><img src="../img/es/step_finedn.jpg" alt="Ejemplo · Reducción de ruido fina"></p>


#### 3.6.5 Devolver estrellas

Devuelve las estrellas a la imagen. Tú eliges su tamaño, brillo y color.  
*Término técnico: Reintegrar estrellas*

**Herramientas:** **Devolver estrellas**

**Controles:**

- **Tamaño de las estrellas**: Más pequeño: estrellas finas y discretas, la nebulosa destaca. Más grande: también se ven las estrellas débiles.
- **Brillo de las estrellas**
- **Estrellas rojas**: Intensidad del color de las estrellas rojizas y frías. 1 = color de la calibración, a la izquierda más pálido, a la derecha más intenso.
- **Estrellas amarillas**: Intensidad del color de las estrellas amarillentas, parecidas a nuestro Sol. 1 = color de la calibración, a la izquierda más pálido, a la derecha más intenso.
- **Estrellas azules**: Intensidad del color de las estrellas azuladas y calientes. 1 = color de la calibración, a la izquierda más pálido, a la derecha más intenso.
- **Vista previa en vivo**: Muestra cada cambio en la imagen al instante. Solo se aplica con «Aplicar».

<p align="center"><img src="../img/es/step_stars.jpg" alt="Ejemplo · Devolver estrellas"></p>

¹ GraXpert, Cosmic Clarity, RC Astro, StarNet: Programas externos

<!-- pagebreak -->

## 4. Flujo automático

<p align="center"><img src="../img/es/auto_dialog.png" alt="Flujo automático"></p>

El flujo automático procesa una imagen o todos los archivos FITS de una carpeta con todos los pasos, siempre con los valores que SmartAstro mide en cada imagen. Usa exactamente las mismas funciones que **Ejecutar** en la ventana principal.

- **Elegir archivos …** / **Elegir carpeta …**: las imágenes. Los archivos del mismo objeto con distintos filtros (por ejemplo Ha, OIII, SII) se combinan en una imagen; el filtro de cada archivo se puede comprobar y cambiar en la lista.
- **Ajustes recomendados**, **Últimos ajustes** o **Abrir ajustes**: en la lista cada paso se puede activar o desactivar, elegir herramienta y fijar valores propios (columna derecha).
- **Salida**: tipo de archivo, tamaño y calidad como en la exportación, rótulos en la imagen y además un archivo FITS, la imagen del flujo y la imagen antes/después.
- **Conservar todos los pasos intermedios**: cada imagen se guarda como proyecto con todas las instantáneas. Con una sola imagen, después se abre en la ventana principal.
- Antes de empezar, SmartAstro estima el tiempo y el espacio en disco. Los resultados se guardan en la carpeta *SmartAstro Ergebnisse* junto a las imágenes.


## 5. Menú Salida

<img src="../img/es/menu_1.png" align="right" width="460" alt="Menú Salida">

El menú **Salida** reúne todo lo que convierte la imagen terminada en una imagen para compartir. Los ajustes se conservan y también los usa el flujo automático.


### 5.1 Exportar

<p align="center"><img src="../img/es/export_dialog.png" width="420" alt="Exportar"> <img src="../img/examples/result.jpg" width="300" alt="Ejemplo: imagen terminada de NGC 7000"><br><sub>Ejemplo: imagen terminada de NGC 7000</sub></p>

- **Formato**: JPG, PNG, TIFF o FITS. El FITS conserva las coordenadas celestes y nunca lleva rótulos.
- **Tamaño**: resolución completa o un tamaño habitual (pantalla 4K, web y foros, Full HD, Instagram y mensajería). Se muestra el tamaño de archivo esperado.
- **Calidad** para JPG.
- **En la imagen**: nombres de objetos, cuadrícula, escala, firma y recuadro de información se dibujan en los archivos JPG y PNG.


### 5.2 Rótulos de objetos

<p align="center"><img src="../img/es/deco_objects.png" width="300" alt="Rótulos de objetos"> <img src="../img/es/deco_sign.png" width="300" alt="Firma"> <img src="../img/es/deco_info.png" width="300" alt="Recuadro de información"><br><sub>Rótulos de objetos  ·  Firma  ·  Recuadro de información</sub></p>

Nombra nebulosas, galaxias y cúmulos en la imagen. **Estilo** (mínimo, clásico, carta celeste con colores por tipo), **Como máximo**, **Tamaño del texto**, **Nombres comunes** y **Color**.


### 5.3 Firma

Su nombre o un logotipo en la imagen: **Texto**, **Logotipo**, **Fuente**, **Posición**, **Tamaño del texto**, **Opacidad** y **Color**.


### 5.4 Recuadro de información

Un pequeño recuadro con los datos de la imagen: nombre, números de catálogo, tipo, distancia, brillo y tamaño, equipo y exposición. Cada línea se puede activar o desactivar.


### 5.5 Imagen del flujo

Una imagen que muestra cada paso como mosaico, del apilado bruto al resultado, con título, segunda línea y autor. Se elige qué pasos se muestran y si el resultado aparece grande debajo.

<p align="center"><img src="../img/es/poster_dialog.png" width="420" alt="Imagen del flujo"> <img src="../img/examples/workflow.jpg" width="420" alt="Ejemplo: imagen del flujo"><br><sub>Ejemplo: imagen del flujo</sub></p>


### 5.6 Antes/después

A la izquierda el apilado original, a la derecha el resultado, en la misma zona del cielo. Formatos 16:9, 1:1 o imagen completa; los objetos pequeños se amplían.

<p align="center"><img src="../img/es/beforeafter_dialog.jpg" width="420" alt="Antes/después"> <img src="../img/examples/beforeafter.jpg" width="420" alt="Ejemplo: imagen antes/después"><br><sub>Ejemplo: imagen antes/después</sub></p>


## 6. Instantáneas

<p align="center"><img src="../img/es/snapbar.png" width="200" alt="Instantáneas"></p>

- Cada **Ejecutar** añade una instantánea en la columna derecha: imagen, paso, herramienta y valores.
- **Clic** en una instantánea: muestra ese estado y abre su paso con los valores usados entonces. Puede cambiar los valores y volver a calcular; los estados posteriores se mantienen hasta que ejecute de nuevo un paso (aparecen más pálidos).
- **Doble clic** o **Volver a este estado** (menú del clic derecho): seguir desde ese estado.
- **Usar para comparación A/B** (clic derecho, símbolo de estrella): esta instantánea es el lado izquierdo de la cortina A/B (Ctrl+B).
- **A la ventana de comparación** (clic derecho o Ctrl+K): abre la instantánea en su propia ventana para comparar varios estados lado a lado.
- **Ctrl+Z** (Flujo de trabajo › Deshacer último paso) quita el último paso; **↺** en las opciones deshace el paso mostrado.
- **Archivo › Guardar proyecto** guarda todas las instantáneas en el disco; **Archivo › Abrir proyecto** continúa más tarde exactamente ahí. **Archivo › Limpiar almacenamiento** mueve archivos de proyecto antiguos a la papelera.

<p align="center"><img src="../img/es/compare_window.png" width="620" alt="Ventana de comparación"></p>


## 7. Atajos de teclado

| Teclas | Acción |
|---|---|
| `Ctrl+N` | Nuevo |
| `Ctrl+O` | Abrir imagen(es) |
| `Ctrl+S` | Guardar proyecto |
| `Ctrl+L` | Abrir proyecto |
| `Ctrl+Q` | Salir |
| `Ctrl+E` | Exportar |
| `Ctrl+K` | A la ventana de comparación |
| `Ctrl+B` | Comparación A/B |
| `Ctrl+0` | Ajustar |
| `Ctrl+1` | 100 % |
| `Ctrl+Z` | Deshacer el último paso |

