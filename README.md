# Project-Zomboid-Vita
Port nativo de Project Zomboid para PlayStation Vita, basado en el proyecto Project Zomboid 3DS de Nookitlicious. Adaptación del motor, controles, gráficos y sistemas de supervivencia para hardware PS Vita.
# Project Zomboid Vita

**Un proyecto experimental para llevar Project Zomboid a PlayStation Vita.**

Project Zomboid Vita es una adaptación nativa del proyecto [Project Zomboid 3DS](https://github.com/Nookitlicious/Project-Zomboid-3DS), utilizando VitaSDK y libvita2d para trasladar su motor y sistemas de juego al hardware de PlayStation Vita.

El objetivo es adaptar la experiencia de supervivencia, exploración e interacción del juego a una consola portátil con controles físicos y pantalla táctil.

## Características

- Renderizado mediante libvita2d.
- Controles adaptados a PlayStation Vita.
- Movimiento e interacción con el entorno.
- Sistema de inventario e interacción.
- Modelos y animaciones 3D en desarrollo.
- Carga de datos externos desde la tarjeta de memoria.
- Herramienta gráfica para preparar los archivos del juego.
- Compatibilidad con datos de Project Zomboid Build 41.

## Instalación

### Requisitos

- PlayStation Vita con HENkaku o Ensō.
- VitaShell instalado.
- Espacio disponible en la tarjeta de memoria.


### Paso 1. Instalar el juego

1. Descarga `zomboidvita.vpk`.
2. Copia el archivo a tu PS Vita mediante USB o FTP.
3. Abre VitaShell.
4. Localiza el archivo VPK.
5. Presiona X para instalarlo.
  
descarga el data en https://drive.google.com/file/d/1NgTBKI6FI_pOvkFBlJIh7MHZ4o2Poqqe/view?usp=drivesdk

### Paso 2. Copiar los datos a PS Vita

Copia el contenido generado a:

`ux0:data/zomboidvita/`

La estructura debe contener los recursos necesarios, incluyendo `world12`, `assets`, `actors25.pzh` y los archivos de mapa disponibles.

### Paso 3. Ejecutar

Regresa al LiveArea y abre Project Zomboid Vita.

**Importante:** instalar el VPK no instala automáticamente todos los datos del juego. Es necesario preparar y copiar los recursos externos.

## Desarrollo

El proyecto continúa en desarrollo. Algunas funciones, animaciones, modelos, interfaces y sistemas pueden estar incompletos o presentar errores.

Las contribuciones, reportes de errores y sugerencias son bienvenidos.

## Créditos y agradecimientos

- **Nookitlicious:** creador y mantenedor de Project Zomboid 3DS, proyecto original del que parte esta adaptación.
- **The Indie Stone:** creadores de Project Zomboid y propietarios de sus recursos originales.
- **devkitPro / VitaSDK:** herramientas de desarrollo para plataformas homebrew.
- **libvita2d:** biblioteca gráfica utilizada en la adaptación para PS Vita.

Este proyecto es una adaptación independiente y no está afiliado oficialmente con The Indie Stone.

## Aviso legal

Project Zomboid es propiedad de The Indie Stone. Este repositorio no pretende distribuir copias del juego ni recursos comerciales protegidos.

Cada usuario debe proporcionar sus propios archivos originales obtenidos legalmente.
