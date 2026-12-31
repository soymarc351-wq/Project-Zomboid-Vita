Project Zomboid Vita

Port nativo experimental de Project Zomboid para PlayStation Vita.

Project Zomboid Vita es un proyecto independiente que busca llevar Project Zomboid a PlayStation Vita, tomando como base el proyecto "Project Zomboid 3DS" (https://github.com/Nookitlicious/Project-Zomboid-3DS), desarrollado originalmente por Nookitlicious.

El desarrollo comenzó ejecutando y adaptando el port de Nintendo 3DS en PS Vita. Esta primera etapa permitió contar con una interfaz y controles propios de la consola, un personaje tridimensional y la representación de objetos equipados, inicialmente limitados a un bate y un hacha, aunque con problemas en sus texturas.

A partir de esa base, el proyecto ha evolucionado hacia una adaptación más amplia de los sistemas de juego, renderizado, recursos y mecánicas de supervivencia.

El objetivo es construir una experiencia de Project Zomboid en formato portátil, aprovechando los controles físicos, la pantalla táctil y las capacidades de hardware de PlayStation Vita.

Estado actual del proyecto

El port ya cuenta con un prototipo funcional que permite realizar diferentes acciones básicas dentro del entorno del juego.

Características implementadas

- Renderizado mediante libvita2d.
- Movimiento del personaje.
- Controles adaptados a PlayStation Vita.
- Interacción con puertas.
- Posibilidad de beber agua.
- Funcionamiento de escaleras.
- Sistema básico de saqueo (loot).
- Lectura y utilización de datos externos.
- Adaptación de recursos de Project Zomboid Build 41.
- Ejecución de un entorno de juego funcional.

Desarrollo en curso

- Implementación de modelos 3D del personaje.
- Integración de esqueletos y huesos para los modelos.
- Mejoras en la interfaz de usuario.
- Adaptación de ventanas y menús.
- Mejoras en el renderizado.
- Optimización del rendimiento.
- Adaptación de más sistemas de supervivencia.

Características del proyecto de referencia

El proyecto original de Nintendo 3DS cuenta con una adaptación de diferentes sistemas y elementos de Project Zomboid. Estas características sirven como referencia para estudiar qué sistemas pueden trasladarse o reconstruirse en la versión de PS Vita.

Gráficos y renderizado

- Zombis tridimensionales.
- Objetos representados en el suelo.
- Árboles y rocas procedentes de recursos de Build 42.
- Ciclo de día y noche.
- Iluminación nocturna.
- Lluvia y nieve.
- Charcos y efectos ambientales.
- Ropa visible en los personajes.
- Animaciones basadas en Build 42.
- Fuentes similares a la versión de PC.
- Mayor rango de zoom.

Interfaz y menús

- Menú principal.
- Ventanas con estilo similar a PC.
- Menú de pausa.
- Mapa con notas y posibilidad de dibujar.
- Descubrimiento progresivo del mapa.
- Soporte para ocho idiomas.
- Sistema de múltiples partidas guardadas.

Sistema de personajes

- Profesiones.
- Rasgos positivos y negativos.
- Habilidades.
- Moodles y estados del personaje.
- Heridas.
- Infección.
- Quemaduras.
- Comida perecedera.
- Posibilidad de sentarse y dormir.

Combate

- Diferentes armas cuerpo a cuerpo.
- Armas de fuego.
- Disparo en ráfaga con M16.
- Cócteles molotov y explosivos.
- Sistema de fuego.
- Uso de almádena.

Zombis

- Generación de hordas.
- Mejoras en la inteligencia artificial.
- Zombis capaces de dañar vehículos.
- Fosas y cadáveres.

Vehículos

- Diferentes tipos de vehículos.
- Remolques.
- Sistema de llaves.
- Puenteo de vehículos.
- Mecánica y reparación.
- Maleteros.
- Sirenas.
- Daños individuales por piezas.
- Combustible limitado.
- Posibilidad de empujar vehículos con otros.

Mundo y entorno

- Loot dependiendo del tipo de mueble y establecimiento.
- Ventanales que pueden romperse.
- Televisores y radios.
- Eventos del mundo.
- Sistema meteorológico.
- Cortes de electricidad.
- Cortes de suministro de agua.

Supervivencia

- Construcción.
- Recolección de agua de lluvia.
- Búsqueda de recursos.
- Pesca.
- Pesca con redes.
- Agricultura.
- Uso de fertilizantes.
- Plagas en cultivos.
- Fogatas.
- Construcción de tiendas de campaña.
- Animales.

Modo Sandbox

- Modo Dios.
- Generación y obtención de objetos.
- Herramientas de construcción ilimitada.

Nota: estas características corresponden a la referencia y a los sistemas que se busca estudiar o adaptar. No representan una lista de funciones actualmente disponibles en el port de PS Vita.

Datos y compatibilidad

El proyecto utiliza recursos de Project Zomboid, principalmente de Build 41, y se encuentra en proceso de adaptación de datos y estructuras del juego.

Los recursos deben prepararse mediante herramientas de conversión para que puedan utilizarse en el entorno de PlayStation Vita.

Descarga del DATA

"Descargar Project Zomboid Vita DATA (Google Drive)" (https://drive.google.com/file/d/1NgTBKI6FI_pOvkFBlJIh7MHZ4o2Poqqe/view?usp=drivesdk)

Ubicación de los archivos

Los datos deben colocarse en:

"ux0:data/zomboidvita/"

Entre los recursos utilizados se encuentran:

- "world12"
- "assets"
- "actors25.pzh"
- Archivos de mapas disponibles.
- Otros recursos necesarios para la ejecución.

Instalación

Requisitos

- PlayStation Vita con HENkaku o Ensō.
- VitaShell.
- Espacio disponible en la tarjeta de memoria.
- Archivo "zomboidvita.vpk".
- DATA preparado para el port.

Paso 1. Instalar el VPK

1. Descarga "zomboidvita.vpk".
2. Transfiérelo a tu PS Vita mediante USB o FTP.
3. Abre VitaShell.
4. Localiza el archivo.
5. Presiona X para instalarlo.

Paso 2. Copiar los datos

1. Descarga el DATA.
2. Extrae los archivos si están comprimidos.
3. Copia los recursos a "ux0:data/zomboidvita/".
4. Comprueba que se conserve la estructura de carpetas.

Paso 3. Ejecutar

Regresa al LiveArea y abre Project Zomboid Vita.

Importante: instalar el VPK no instala automáticamente todos los datos externos.

Próximos objetivos

Las siguientes etapas de desarrollo se centran en:

1. Terminar la integración de modelos 3D del personaje y sus esqueletos.
2. Mejorar la interfaz para hacerla más cómoda y funcional.
3. Seguir desarrollando los sistemas de interacción.
4. Mejorar el renderizado y la representación del mundo.
5. Ampliar progresivamente las mecánicas de supervivencia.
6. Investigar la adaptación de sistemas adicionales del proyecto original.

Créditos y agradecimientos

- Nookitlicious: creador del proyecto original Project Zomboid 3DS, utilizado como base de esta adaptación.
- The Indie Stone: desarrolladores de Project Zomboid y propietarios de sus recursos originales.
- devkitPro / VitaSDK: herramientas de desarrollo para PlayStation Vita.
- libvita2d: biblioteca gráfica utilizada para el renderizado.

Project Zomboid Vita es una adaptación independiente y no está afiliado oficialmente con The Indie Stone.

Aviso legal

Project Zomboid es propiedad de The Indie Stone.

Este proyecto no pretende distribuir copias comerciales del juego ni apropiarse de sus recursos originales. Cada usuario debe proporcionar sus propios archivos del juego obtenidos legalmente.

Las contribuciones, reportes de errores y sugerencias son bienvenidos.