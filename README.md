# BatallonChocoboyo_LaUltimaMigaja

## Caracteristicas Principales e Interfaz de Usuario (UI)
- Escenarios Vectoriales Multicapa: Fondos disenados en CorelDRAW con separacion de planos para generar profundidad visual y ambientacion acorde al universo del juego.
- Personajes y Activos 3D: Modelos creados y texturizados en Blender integrados directamente en la escena jugable.

## Sistema de Interfaz (HUD):
- Pantalla de Inicio: Presentacion del titulo, boton para iniciar partida y acceso a la vista de controles.
- HUD en Partida: Indicadores superiores con contador de puntaje o recoleccion, estado del jugador y progreso del nivel.
- Pantallas de Estado: Vistas de pausa, victoria y derrota con opcion de reinicio inmediato sin recargar la pagina.

## Qué incluye el archivo
- Selección de personajes: Tres personajes jugables con retratos en <canvas> y atributos temáticos: Dona (Glaseado y chispas), Pan de muerto (Tradición y valor) y Panqué (Crema y coraje).
## Armas y sabores:
- Manga glaseadora: disparo rápido de glaseado, con tres sabores iniciales a elegir: Fresa (rápida), Chocolate (equilibrada) y Vainilla (potente).
- Bachurro: caramelo explosivo con mayor daño y menor cadencia.
- Objetos y mecánicas: Café (rapidez), Pastel (+1 vida), Migajas (monedas) y Charola (escudo), en una estructura indicada de dos niveles, cinco vidas y dos armas.
- Controles y HUD: Movimiento con A / ← y D / →, doble salto con W / ↑ / Z, agacharse con S / ↓, disparar con X, pausa con Esc, además de botones superiores de sonido y pausa, cuadro de diálogo inferior y pantallas superpuestas (#overlay).
- Geometría 3D: Incluye un objeto ORIGINAL_MESHES (con datos codificados para donut, entre otros) destinado a renderizar los modelos 3D en el lienzo.

## Tabla de Integrantes y Aportaciones
| Integrante | Aportacion en Arte 2D (CorelDRAW) | Aportacion en Modelado 3D (Blender) | Aportacion en Codigo (`index.html`) | Ubicacion en el Repositorio |
| :--- | :--- | :--- | :--- | :--- |
| **Brenda Jimenez Garcia (Lider)** | Diseno del fondo principal y elementos graficos de la interfaz | Modelado del personaje protagonista | Arquitectura base de `index.html`, bucle principal de renderizado, revision de Pull Requests e integracion final en `main` | `index.html` (Estructura base y Render Loop), carpetas de fondos y modelos |
| **Jose Enrique Arroyo Sanchez** | Ilustracion de fondos secundarios y capas de profundidad | Modelado de obstaculos y elementos de colision | Logica de fisicas, deteccion de colisiones y sistema de iluminacion | `index.html` (Colisiones e iluminacion), carpetas de fondos y modelos |
| **Montserrat** | Diseno de paleta ambiental y elementos vectoriales de apoyo | Modelado de personajes secundarios y enemigos | Programacion de la interfaz (HUD), contadores, estados de victoria/derrota y captura de eventos | `index.html` (UI/HUD y Event Listeners), carpetas de fondos y modelos |
| **Emerson** | Diseno de elementos decorativos y detalles de escenario | Modelado de objetos recolectables y utileria | Sistema de carga de recursos (assets), animaciones y sincronizacion de estados | `index.html` (Cargador de activos y animaciones), carpetas de fondos y modelos |
| **Uriel** | Composicion de pantallas de inicio, pausa y cierre | Modelado de entorno base y optimizacion de mallas | Controladores de camara, transformaciones espaciales y optimizacion de rendimiento | `index.html` (Camara y transformaciones), carpetas de fondos y modelos |

## Errores Conocidos
- Ejecucion directa mediante protocolo local (file://): Abrir index.html con doble clic directamente desde el explorador de archivos provoca errores de bloqueo CORS en el navegador al intentar cargar modelos 3D o vectores externos. Se soluciona ejecutando el proyecto mediante servidor local.
- Adaptabilidad en resoluciones bajas: La interfaz y distribucion del canvas estan optimizadas para pantallas de escritorio (1280x720 o superior). En ventanas muy reducidas algunos elementos del HUD pueden superponerse.
- Tiempo de carga inicial: Dependiendo del peso de las mallas exportadas desde Blender, el primer renderizado puede tardar entre 1 y 2 segundos en completarse.

## Documentacion, Pruebas y Evidencias
- Game Design Document (GDD): https://app.notion.com/p/GDD-inicial-Game-Design-Document-3d6603ce90658098bd40ed3c0991e7f9?source=copy_link

## Evidencia del Juego
- Antes
<img width="1355" height="756" alt="image" src="https://github.com/user-attachments/assets/be8f17c0-599b-4d80-b8f1-4878b27d1e4e" />


<img width="1347" height="760" alt="image" src="https://github.com/user-attachments/assets/559f1292-fb93-466a-81f6-b325d2d0c3c6" />


<img width="790" height="585" alt="image" src="https://github.com/user-attachments/assets/879b0a66-7b43-4cf5-98f2-582c287b771e" />


<img width="1362" height="757" alt="image" src="https://github.com/user-attachments/assets/aaa2c95c-a82f-4e45-ba92-6491161c8de9" />




- Despues
<img width="1530" height="852" alt="image" src="https://github.com/user-attachments/assets/266b0c1a-296f-49fd-8087-b43e77f3d2d7" />


<img width="1517" height="842" alt="image" src="https://github.com/user-attachments/assets/76c06356-f0cc-47bd-8fdf-d4489e00a54e" />


<img width="880" height="608" alt="image" src="https://github.com/user-attachments/assets/639e1caf-96db-437e-9830-89593b810302" />


<img width="1528" height="848" alt="image" src="https://github.com/user-attachments/assets/9b6d7eed-2423-46bd-a52d-50e13334fcdd" />





