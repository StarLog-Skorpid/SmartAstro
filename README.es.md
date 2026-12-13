# SmartAstro

**Convierte paso a paso las imágenes apiladas de tu telescopio inteligente en astrofotos terminadas, con un solo clic si quieres. Un programa gratuito para Windows.**

[Descarga (Releases)](../../releases/latest) · [Apoyo en Ko-fi](https://ko-fi.com/skorpid) · Contacto: starlog.developer@gmail.com

🌐 [English](README.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · **Español** · [中文](README.zh-CN.md)

![Nebulosa Roseta antes y después de SmartAstro](images/rosette_before_after.jpg)
*Nebulosa Roseta (NGC 2237): a la izquierda el apilado del telescopio, a la derecha los mismos datos después de SmartAstro. 2 h 30 min de exposición.*

---

## ¿Para qué sirve SmartAstro?

Los telescopios inteligentes como el ZWO Seestar o el DWARF entregan una imagen apilada tras una noche bajo las estrellas. Contiene mucho más de lo que muestra la pequeña vista previa del móvil, pero para sacarlo normalmente hay que aprender grandes programas de astrofotografía con cientos de funciones.

SmartAstro te guía en un orden fijo y lógico. Abres tu archivo apilado y el programa te lleva desde la limpieza hasta la imagen final. Cada paso mide tu imagen y propone sus propios valores, así que casi siempre basta con un clic en **Aplicar**. Si quieres más control, tienes todos los deslizadores, puedes comparar, deshacer u omitir cada paso y cambiar el orden.

¿Poco tiempo? El **flujo automático** procesa por sí solo una imagen o una carpeta entera con los valores recomendados.

## La interfaz

![Ventana principal de SmartAstro](images/ui_main.jpg)
*Ventana principal: a la izquierda las fases con sus pasos y opciones, en el centro la imagen, a la derecha una instantánea de cada paso. Aquí se ha abierto un recorte en su propia ventana de comparación.*

![Galaxia de Andrómeda procesada con SmartAstro](images/m31_andromeda.jpg)
*Galaxia de Andrómeda (M31), DWARF 3, 3 h 07 min. Si quieres, SmartAstro añade el nombre del objeto y sus datos.*

## ¿Qué puede hacer SmartAstro?

**Preparar** (datos lineales)
- **SmartCrop** encuentra y elimina por sí solo los bordes irregulares de un apilado, con rotación y formatos de imagen
- **Buscar posición** (plate solving) con su propio solver, sin otro programa
- **Eliminar píxeles calientes**, con límites medidos automáticamente
- **Eliminar gradiente** con **SmartGradient**, mi propio método que sabe dónde están las galaxias y nebulosas en el cielo, o con GraXpert. «Comparar ambos» los muestra uno al lado del otro.
- **Neutralizar el fondo**

**Calibrar**
- **Calibración de color** según los colores estelares medidos del catálogo Gaia, con las curvas de sensor y filtro de los telescopios inteligentes habituales
- **Eliminar dominante verde**, con la intensidad medida en tu imagen

**Aclarar**
- **Enfocar**, **reducir ruido** y **eliminar estrellas** con los programas instalados o con los métodos propios de SmartAstro
- **Comparar todos** ejecuta cada herramienta instalada con sus valores recomendados y muestra los resultados uno al lado del otro

**Estirar, color y pulir**
- **Estirado con SmartMask**: el brillo se estira según el objeto, de forma distinta para galaxias y nebulosas débiles que para nebulosas de emisión brillantes
- **Curvas**, **saturación**, **desplazamiento de color** y un **look Hubble** para datos de doble banda y banda estrecha
- **Contraste local**, **eliminar velo**, **transparencia de nebulosa**
- **Reducción fina de ruido** con modelos de IA integrados
- **Devolver estrellas**, con su propio tamaño y brillo

**Salida**
- Exportar como **JPG**, **PNG (16 bits)**, **TIFF (16 bits)** o **FITS (32 bits)**
- **Imagen antes / después** e **imagen del flujo de trabajo** con todos los pasos, listas para compartir
- Nombres de objetos, cuadrícula de coordenadas, escala y un cuadro de información se pueden dibujar en la imagen

**En todas partes**
- Una **instantánea** tras cada paso, **comparación A/B**, **ventanas de comparación** separadas con zoom enlazado
- **Flujo automático** para una imagen, varios archivos o carpetas enteras. Los archivos de filtro que van juntos se convierten en una sola imagen.
- Guarda tus propios **flujos de trabajo** y elige un favorito
- Funciona **sin conexión**. Solo la búsqueda de posición y la calibración de color necesitan Internet.
- Interfaz en **inglés, alemán, francés, español y chino**

## ¿Por qué SmartAstro?

| Forma habitual | Con SmartAstro |
|---|---|
| Varios programas, cada uno con su propio manejo | Un programa, un camino claro del apilado a la exportación |
| Hay que saber qué paso va cuándo | Seis fases en un orden lógico, cada paso explicado |
| Valores a ojo | Cada paso mide tu imagen y propone sus valores |
| Solo al final ves si un paso empeoró la imagen | Instantánea tras cada paso, comparación A/B, deshacer |
| Probar varias herramientas lleva una eternidad | «Comparar todos»: cada herramienta con sus mejores valores, lado a lado |
| Cada imagen a mano | Flujo automático para una carpeta entera |

## Cómo se usa

1. **Abre** tu imagen apilada (FITS, TIFF, PNG o JPG). Se pueden abrir juntos varios archivos de filtro del mismo objeto.
2. Recorre las fases **Preparar → Calibrar → Aclarar → Estirar → Color → Pulir**. En cada paso haz clic en **Aplicar**, o en **Omitir** si tu imagen no lo necesita.
3. ¿No te convence un paso? Cambia el deslizador y vuelve a aplicarlo, o haz clic en una instantánea anterior para volver atrás.
4. Haz clic en **Guardar resultado** arriba a la derecha, o usa el menú **Salida** para las imágenes antes/después y del flujo de trabajo.

O haz clic en **✦ Flujo automático** en la barra de menús, elige archivos o una carpeta y deja que SmartAstro lo haga todo.

## Programas adicionales recomendados

SmartAstro funciona por sí solo. Si uno de los siguientes programas está instalado, SmartAstro lo encuentra en el primer inicio y lo ofrece como herramienta adicional en los pasos correspondientes (**Ajustes → Programas externos**):

| Programa | Para qué | Precio |
|---|---|---|
| [GraXpert](https://github.com/Steffenhir/GraXpert/releases) | Eliminar gradiente, reducir ruido, enfocar | gratis |
| [RC Astro](https://www.rc-astro.com) (BlurXTerminator, NoiseXTerminator, StarXTerminator) | Enfocar, reducir ruido, eliminar estrellas | de pago |
| [Cosmic Clarity](https://www.setiastro.com/cosmic-clarity) | Enfocar, reducir ruido | gratis |
| [StarNet](https://www.starnetastro.com) | Eliminar estrellas | gratis |

Estos programas no forman parte de SmartAstro y no se incluyen. Se aplican sus propias licencias.

## Requisitos del sistema

- **Windows 10 u 11, 64 bits**
- **Memoria:** se recomiendan 16 GB
- **Pantalla:** se recomienda 1600 × 900 o más
- **Entrada:** imágenes apiladas de un telescopio inteligente o de cualquier otra cámara: RGB, doble banda, doble-doble banda o archivos de filtro separados
- **Internet:** solo para buscar la posición y para la calibración de color

## Instalación

1. Descarga la última versión en [Releases](../../releases/latest)
2. Inicia `SmartAstro.exe`. No hace falta instalar nada.
3. En el primer inicio elige tu idioma. Después SmartAstro busca por sí solo los programas adicionales.

> Windows muestra a veces un aviso de SmartScreen con programas nuevos. «Más información → Ejecutar de todas formas» inicia SmartAstro.

SmartAstro comprueba cada pocos días si hay una versión nueva. En **Ajustes → Buscar actualizaciones** puedes comprobarlo cuando quieras.

## Licencia

SmartAstro es **gratuito**, pero **no es de código abierto**. Todos los derechos pertenecen a Benjamin Bender. El programa publicado puede usarse gratis para uso propio y no comercial. Copiar, modificar, redistribuir o vender el programa o su código no está permitido sin mi autorización. Detalles: [LICENSE.txt](LICENSE.txt). Componentes de terceros utilizados: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Las imágenes que crees con SmartAstro son tuyas.

## Apoyo y contacto

En este programa hay innumerables tardes y fines de semana y mucho dinero propio. Si SmartAstro te ayuda con tus imágenes, me alegrará tu apoyo para este y mis otros proyectos:

[![Support me on Ko-fi](images/kofi.png)](https://ko-fi.com/skorpid)

Comentarios, ideas e informes de errores: **starlog.developer@gmail.com** o como [issue](../../issues) aquí en GitHub.

También mío: [Quick Hubble Creator (QHC)](https://github.com/StarLog-Skorpid/Quick-Hubble-Creator---QHC), de datos de banda estrecha al look Hubble.

*SmartAstro, de Benjamin Bender*
