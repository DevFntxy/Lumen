<div align="center">

<p>
  <img align="left" src="./assets/dimatrek_logo_oscuro.png" width="110" alt="Dimatrek Services"/>
  <img align="right" src="./assets/logoflutter.png" width="75" alt="LUMEN: Crónicas de una Ciudad Olvidada"/>
</p>

<br clear="all" />

# LUMEN: CRÓNICAS DE UNA CIUDAD OLVIDADA
**EXPLORACIÓN 3D · ESTÉTICA RETRO PSX · CIENCIA FICCIÓN**

<br>

<img src="https://img.shields.io/badge/ESTUDIO-DIMATREK_SERVICES-1F2937?style=for-the-badge" />
<img src="https://img.shields.io/badge/UNITY-6-000000?style=for-the-badge&logo=unity&logoColor=white" />
<img src="https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white" />
<img src="https://img.shields.io/badge/FASTAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
<img src="https://img.shields.io/badge/REACT-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
<img src="https://img.shields.io/badge/FLUTTER-02569B?style=for-the-badge&logo=flutter&logoColor=white" />
<img src="https://img.shields.io/badge/DOCKER-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
<img src="https://img.shields.io/badge/FMOD-STUDIO-000000?style=for-the-badge" />

<br><br>

### EXPLORA · REPARA · SOBREVIVE

<br>

## BIENVENIDO A LAS RUINAS DE LUMEN
**"Una aventura post-humana de exploración, puzzles y narrativa en las ruinas automatizadas de una metrópoli olvidada."**

</div>

---

<a id="indice"></a>

## Índice
Selecciona cualquier sección para ir directamente a ella.
1. [Identidad del estudio y proyecto](#identidad)
2. [Descripción general](#descripción-general)
3. [Problemática](#problemática)
4. [Justificación](#justificación)
5. [Objetivos](#objetivos)
6. [Público objetivo](#público-objetivo)
7. [Propuesta de valor](#propuesta-de-valor)
8. [Solución propuesta y funcionamiento](#solución-propuesta)
9. [Alcance de la primera versión](#alcance)
10. [Tecnologías utilizadas](#tecnologías-utilizadas)
11. [Requerimientos funcionales](#requerimientos-funcionales)
12. [Requerimientos no funcionales](#requerimientos-no-funcionales)
13. [Historias de usuario](#historias-de-usuario)
14. [Reglas de negocio](#reglas-de-negocio)
15. [Modelos y arquitectura del sistema](#modelos)
16. [Gestión y planificación del proyecto](#gestión-planificación)
17. [Roles de usuario](#roles-usuario)
18. [Interfaces y diseño UI/UX](#interfaces)
19. [Diagramas interactivos](#diagramas)
20. [Evaluación del proyecto](#evaluación-del-proyecto)
21. [Conclusión](#conclusión)
22. [Equipo de desarrollo y organigrama](#equipo-de-desarrollo)

---

<a id="identidad"></a>

<div align="center">

## 1. Identidad del estudio y proyecto

### Logotipos de Dimatrek Services

<table>
  <tr>
    <th align="center">Logo Oscuro</th>
    <th align="center">Logo Claro</th>
  </tr>
  <tr>
    <td align="center"><img src="./assets/dimatrek_logo_oscuro.png" alt="Logo Oscuro Dimatrek" height="120"></td>
    <td align="center"><img src="./assets/dimatrek_logo_claro.png" alt="Logo Claro Dimatrek" height="120"></td>
  </tr>
</table>

<br>

### Portada oficial del videojuego

<img src="./assets/game/Portada.jfif" alt="LUMEN Logo / M-4" width="380" />

<br><br>

### Paleta de colores

<p>
  La identidad visual de LUMEN combina tonos industriales apagados, metálicos y acentos luminosos de alto contraste para reforzar su atmósfera post-humana y estética retro PSX.
</p>

<img src="./assets/paleta/Paletadecolores.png" alt="Paleta de colores de LUMEN" width="750" />

<br><br>

[Volver al índice](#indice)

</div>

---

<a id="descripción-general"></a>

## 2. Descripción general
**LUMEN: Crónicas de una Ciudad Olvidada** es un videojuego de aventura, exploración y acción en tercera dimensión que combina una ambientación de ciencia ficción con una narrativa centrada en el misterio y la supervivencia dentro de una ciudad industrial abandonada.

El jugador controla a **M-4**, un androide que explora las ruinas de Lumen, interactúa con personajes, descubre registros del pasado, repara mecanismos y se enfrenta a unidades hostiles. A través de la exploración y la resolución de desafíos, el jugador descubre fragmentos de la historia de la ciudad y de los acontecimientos que provocaron su abandono.

El proyecto busca ofrecer una experiencia narrativa inmersiva mediante escenarios de estilo retro, modelos tridimensionales de baja complejidad geométrica y efectos visuales inspirados en los videojuegos de la era PlayStation original.

La solución contempla tres productos principales:

- **Videojuego de escritorio para Windows:** diseñado para vivir la experiencia narrativa inmersiva, explorar las ruinas de Lumen, reparar mecanismos y enfrentarse a unidades hostiles.

- **Aplicación web progresiva (PWA) Terminal Codex:** orientada a consultar información sincronizada con el videojuego.

- **Aplicación móvil:** diseñada para brindar acceso portátil a los registros, avances e información sincronizada del universo de LUMEN.

Estos productos se conectarán mediante una **API REST**, que gestionará la lógica del sistema y la sincronización de los datos entre el videojuego, la aplicación web y la aplicación móvil.

[Volver al índice](#indice)

---

<a id="problemática"></a>

## 3. Problemática
Los videojuegos de aventura pueden presentar historias lineales que limitan la exploración y el descubrimiento autónomo por parte del jugador. Asimismo, los sistemas de interacción, los combates y la resolución de obstáculos pueden resultar poco integrados cuando no existe una relación clara entre las mecánicas y la narrativa.

Además, los jugadores suelen carecer de herramientas externas que les permitan consultar registros, estadísticas o avances del mundo del juego fuera de la sesión principal en escritorio.

LUMEN propone abordar estas necesidades mediante una experiencia que combina exploración, combate, reparación de mecanismos e investigación narrativa dentro de un entorno de ciencia ficción, complementada con aplicaciones web y móviles para extender el acceso a la información del juego.

La aceptación de estas mecánicas y la utilidad de las herramientas complementarias deberán validarse con jugadores durante las pruebas del proyecto.

[Volver al índice](#indice)

---

<a id="justificación"></a>

## 4. Justificación
El desarrollo de LUMEN busca ofrecer una experiencia interactiva que conecte directamente las acciones del jugador con el descubrimiento de la historia, utilizando una ambientación retro PSX y escenarios industriales que construyen una identidad visual reconocible.

A nivel técnico, el proyecto permite integrar diversas áreas de la ingeniería de software y el desarrollo de videojuegos —como programación de mecánicas, inteligencia artificial para enemigos, persistencia de datos e integración de servicios web mediante una API REST— separando las responsabilidades entre el cliente de escritorio, el backend y las aplicaciones complementarias.

La propuesta integra tres pilares principales:

- **Inmersión narrativa:** exploración libre, diálogos y registros ambientales que permiten reconstruir progresivamente la historia de la ciudad.
- **Ecosistema conectado:** sincronización de datos entre el videojuego, la PWA Terminal Codex y la aplicación móvil mediante una API REST.
- **Integración tecnológica:** aplicación práctica de arquitectura de software, desarrollo 3D, diseño de interfaces y servicios en la nube.

El funcionamiento, la usabilidad y el rendimiento de estas soluciones deberán verificarse mediante pruebas técnicas y sesiones de evaluación con usuarios.

[Volver al índice](#indice)

---

<a id="objetivos"></a>

## 5. Objetivos
### Objetivo general
Desarrollar un ecosistema interactivo integrado por un videojuego de aventura y exploración en tercera dimensión, una aplicación web progresiva (PWA) y una aplicación móvil, que permita al jugador investigar una ciudad industrial abandonada, resolver desafíos, enfrentarse a enemigos y descubrir su historia mediante mecánicas interactivas, narrativa ambiental y sincronización de datos.

### Objetivos específicos
1. Implementar el control y movimiento del protagonista **M-4** en un entorno tridimensional con estética retro PSX.
2. Diseñar escenarios que permitan explorar diferentes áreas de la ciudad industrial de Lumen.
3. Incorporar interacciones con objetos, personajes secundarios y mecánicas de reparación para superar obstáculos del entorno.
4. Implementar un sistema de combate contra enemigos controlados por inteligencia artificial.
5. Integrar diálogos, registros narrativos e interfaces dentro del juego para consultar el inventario, el Codex y el estado de la partida.
6. Implementar mecanismos de guardado local para conservar el progreso del jugador.
7. Desarrollar una **API REST** que permita intercambiar y sincronizar información entre el videojuego, la aplicación web y la aplicación móvil.
8. Desarrollar la aplicación web progresiva (**Terminal Codex**) y la **aplicación móvil** para consultar registros, avances e información sincronizada del proyecto.
9. Evaluar el rendimiento, la estabilidad, la usabilidad y la integración de todos los componentes mediante pruebas técnicas y con usuarios.

[Volver al índice](#indice)

---

<a id="público-objetivo"></a>

## 6. Público objetivo

| Público | Participación en el proyecto |
|---|---|
| **Jugadores de videojuegos de aventura** | Explorar el entorno, resolver desafíos y descubrir la narrativa. |
| **Aficionados a la ciencia ficción** | Experimentar una ambientación tecnológica y una historia de misterio. |
| **Jugadores interesados en la estética retro** | Disfrutar de escenarios low-poly y efectos visuales inspirados en la era PSX. |
| **Usuarios de Terminal Codex** | Consultar la información del juego que esté disponible mediante la aplicación complementaria. |
| **Desarrolladores y evaluadores** | Comprobar el funcionamiento de las mecánicas, los servicios y la integración entre componentes. |

[Volver al índice](#indice)

---

<a id="propuesta-de-valor"></a>

## 7. Propuesta de valor
LUMEN: Crónicas de una Ciudad Olvidada ofrece una experiencia diferenciada mediante la combinación de:

- **Estética retro PSX con diseño moderno:** modelos low-poly, texturas pixeladas y filtro CRT configurable que evocan la era clásica de los videojuegos 3D con controles y fluidos actuales.
- **Narrativa integrada en las mecánicas:** cada mecanismo reparado, diálogo y registro encontrado aporta piezas clave para comprender el abandono de la metrópoli.
- **Experiencia multiplataforma conectada:** sincronización de progreso y archivos del Codex entre el videojuego de escritorio, la PWA y la aplicación móvil.
- **Diseño sonoro inmersivo:** música adaptativa y efectos ambientales integrados dinámicamente mediante FMOD Studio.

[Volver al índice](#indice)

---

<a id="solución-propuesta"></a>

## 8. Solución propuesta y funcionamiento

### Videojuego de escritorio (Windows)
Desarrollado en **Unity 6 y C#**, permite al jugador:
- Controlar a M-4 en escenarios tridimensionales interconectados.
- Explorar zonas industriales, interactuar con personajes secundarios y recolectar objetos.
- Resolver acertijos ambientales mediante la reparación de circuitos y mecanismos.
- Enfrentar unidades hostiles gobernadas por inteligencia artificial.
- Consultar el inventario y el Codex interno, además de guardar el progreso localmente y sincronizarlo con el servidor.

### Aplicación web progresiva (PWA) — Terminal Codex
Desarrollada en **React**, permite al usuario:
- Acceder desde navegadores de escritorio o móviles sin necesidad de instalación tradicional.
- Consultar registros narrativos, fichas de personajes, enemigos y avances sincronizados desde la partida.
- Visualizar información detallada del universo de LUMEN fuera de las sesiones de juego.

### Aplicación móvil
Desarrollada en **Flutter y Dart**, permite al usuario:
- Llevar un seguimiento portátil del progreso de exploración y los registros desbloqueados en el Codex.
- Consultar información sincronizada en tiempo real mediante conexión con la API REST.

### Flujo de uso previsto
1. El jugador inicia su partida en el videojuego de escritorio y explora las áreas de Lumen.
2. Al interactuar con objetos, reparar mecanismos o descubrir registros, el sistema actualiza el progreso local.
3. Cuando existe conexión, el videojuego envía los datos de avance a la **API REST en FastAPI**.
4. La API valida y almacena la información, poniéndola a disposición de **Terminal Codex (PWA)** y la **aplicación móvil**.
5. El usuario consulta sus registros y avances desde cualquiera de las plataformas complementarias.

[Volver al índice](#indice)

---

<a id="alcance"></a>

## 9. Alcance de la primera versión

| Elemento | Alcance previsto |
|---|---|
| **Plataforma principal** | Videojuego 3D para Windows 10 y Windows 11 (64 bits). |
| **Protagonista y mecánicas** | Control de M-4, exploración, combate, esquive e interacción con objetos. |
| **Puzzles** | Mecánicas de reparación de circuitos y mecanismos del entorno. |
| **Narrativa** | Sistema de diálogos con NPCs, registros ambientales e interfaz de Codex. |
| **Dirección artística** | Estética low-poly retro PSX con efecto CRT activable/desactivable. |
| **Ecosistema web y móvil** | API REST, PWA Terminal Codex y aplicación móvil para consulta sincronizada. |
| **Persistencia** | Guardado local de partida y sincronización de registros con el backend. |

### Funciones fuera del alcance inicial
Salvo que el equipo decida ampliar los objetivos, se propone excluir de la primera versión:

- Modo multijugador en línea o cooperativo local.
- Versiones nativas para consolas.
- Sistemas de compras integradas o microtransacciones.
- Funciones de inteligencia artificial generativa en tiempo real.
- Compatibilidad garantizada con todas las configuraciones de hardware.
- Funciones adicionales de Terminal Codex o la app móvil que no estén definidas en los contratos de la API.

Estas exclusiones son propuestas de alcance y deberán validarse con el equipo responsable del proyecto.

[Volver al índice](#indice)

---

<a id="tecnologías-utilizadas"></a>

## 10. Tecnologías utilizadas

| Tecnología | Badge | Uso previsto |
|---|:---:|---|
| **Unity 3D / Unity 6** | <img src="https://img.shields.io/badge/Unity-6-000000?logo=unity&logoColor=white" alt="Unity 6"> | Motor para construir el videojuego tridimensional. |
| **C#** | <img src="https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white" alt="C#"> | Programación de mecánicas, interacciones, estados y sistemas del juego. |
| **Node.js / Express / FastAPI** | <img src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white" alt="FastAPI"> <img src="https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white" alt="Node.js"> | Entorno de ejecución del backend y desarrollo de endpoints y servicios HTTP. |
| **React** | <img src="https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB" alt="React"> | Desarrollo de la aplicación web progresiva complementaria (**Terminal Codex**). |
| **Flutter y Dart** | <img src="https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white" alt="Flutter"> <img src="https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white" alt="Dart"> | Desarrollo de la aplicación móvil complementaria. |
| **API REST y HTTPS** | <img src="https://img.shields.io/badge/API-REST-0284C7" alt="API REST"> | Comunicación segura e intercambio de datos entre el videojuego y los servicios web. |
| **FMOD Studio** | <img src="https://img.shields.io/badge/FMOD-Studio-000000" alt="FMOD Studio"> | Gestión de música, efectos y audio ambiental. |
| **Docker** | <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white" alt="Docker"> | Contenedorización y despliegue de servicios del backend. |
| **Git y GitHub** | <img src="https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white" alt="Git"> <img src="https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white" alt="GitHub"> | Control de versiones y colaboración durante el desarrollo. |

Las tecnologías y sus responsabilidades deberán contrastarse con los archivos de configuración y el código actual del repositorio.

[Volver al índice](#indice)

---

<a id="requerimientos-funcionales"></a>

## 11. Requerimientos funcionales

| ID | Requerimiento |
|---|---|
| **RF-01** | El sistema permitirá controlar el movimiento del protagonista M-4. |
| **RF-02** | El jugador podrá explorar los escenarios disponibles. |
| **RF-03** | El sistema permitirá interactuar con objetos y mecanismos habilitados. |
| **RF-04** | El jugador podrá reparar los mecanismos definidos por el juego. |
| **RF-05** | El sistema permitirá combatir contra enemigos. |
| **RF-06** | Los enemigos ejecutarán los comportamientos definidos para cada tipo de unidad. |
| **RF-07** | El jugador podrá interactuar con personajes secundarios. |
| **RF-08** | El sistema permitirá consultar diálogos y registros narrativos. |
| **RF-09** | El jugador podrá consultar las interfaces de inventario y Codex disponibles. |
| **RF-10** | El sistema permitirá guardar y recuperar el progreso local. |
| **RF-11** | El videojuego podrá intercambiar información con el backend mediante la API REST. |
| **RF-12** | Terminal Codex podrá consultar y mostrar la información expuesta por la API. |
| **RF-13** | El sistema reproducirá los recursos de audio configurados. |
| **RF-14** | El jugador podrá desactivar el efecto CRT cuando la opción esté disponible. |

[Volver al índice](#indice)

---

<a id="requerimientos-no-funcionales"></a>

## 12. Requerimientos no funcionales

| ID | Requerimiento |
|---|---|
| **RNF-01** | El videojuego deberá buscar un objetivo de rendimiento de 60 FPS en equipos compatibles. |
| **RNF-02** | La versión de escritorio deberá orientarse a Windows 10 y Windows 11 de 64 bits, sujeto a validación. |
| **RNF-03** | El código deberá organizarse de forma modular para facilitar su mantenimiento. |
| **RNF-04** | Las comunicaciones con el backend deberán utilizar HTTPS en producción. |
| **RNF-05** | El sistema deberá validar los datos recibidos por la API. |
| **RNF-06** | Los errores de comunicación deberán gestionarse sin bloquear innecesariamente las funciones locales. |
| **RNF-07** | El guardado local deberá conservar de manera coherente el progreso que se haya definido como persistente. |
| **RNF-08** | La interfaz deberá proporcionar información comprensible sobre las acciones y los estados del juego. |
| **RNF-09** | Los recursos audiovisuales deberán mantener coherencia con la dirección artística definida. |
| **RNF-10** | La API y Terminal Codex deberán utilizar contratos de comunicación documentados. |
| **RNF-11** | Las credenciales y los secretos de configuración no deberán exponerse en el repositorio. |
| **RNF-12** | Los componentes deberán someterse a pruebas de funcionamiento, integración y compatibilidad. |

[Volver al índice](#indice)

---

<a id="historias-de-usuario"></a>

## 13. Historias de usuario

### HU-01. Controlar al protagonista
Como jugador, quiero controlar a M-4 mediante el teclado, para explorar los escenarios y avanzar en la aventura.

**Criterios de aceptación:**
- El personaje responde a los controles configurados.
- El movimiento respeta los límites del escenario.
- Las acciones de movimiento no bloquean las interacciones disponibles.

### HU-02. Explorar la ciudad
Como jugador, quiero explorar las ruinas de Lumen, para descubrir lugares, objetos e información narrativa.

**Criterios de aceptación:**
- El jugador puede recorrer las áreas habilitadas.
- Los objetos interactivos pueden utilizarse cuando se cumplen sus condiciones.
- Los elementos narrativos disponibles pueden consultarse.

### HU-03. Reparar mecanismos
Como jugador, quiero reparar circuitos y mecanismos, para superar obstáculos y avanzar.

**Criterios de aceptación:**
- El sistema identifica los mecanismos reparables.
- La interacción respeta las condiciones definidas.
- Una reparación válida actualiza el estado correspondiente.

### HU-04. Enfrentar enemigos
Como jugador, quiero combatir y esquivar ataques, para sobrevivir a los enfrentamientos.

**Criterios de aceptación:**
- Las acciones de combate disponibles responden a los controles.
- Los enemigos ejecutan sus comportamientos programados.
- El resultado del enfrentamiento actualiza el estado del juego cuando corresponda.

### HU-05. Descubrir la narrativa
Como jugador, quiero consultar diálogos y registros, para comprender la historia de Lumen.

**Criterios de aceptación:**
- Los diálogos se muestran cuando se inicia una interacción válida.
- Los registros disponibles pueden consultarse.
- El contenido mostrado corresponde a los datos definidos por el juego.

### HU-06. Guardar el progreso
Como jugador, quiero conservar mi progreso, para continuar la partida posteriormente.

**Criterios de aceptación:**
- El sistema guarda el estado definido para la partida.
- Los datos pueden recuperarse al reiniciar.
- Los errores de guardado se notifican correctamente.

### HU-07. Consultar información en Terminal Codex
Como usuario de Terminal Codex, quiero consultar la información sincronizada con el videojuego, para acceder a los registros disponibles desde una aplicación web.

**Criterios de aceptación:**
- La aplicación consulta los endpoints definidos.
- La información recibida se muestra correctamente.
- Los errores de comunicación se presentan de manera comprensible.

### HU-08. Ajustar los efectos gráficos
Como jugador, quiero desactivar el efecto CRT, para adaptar la experiencia a las capacidades de mi equipo.

**Criterios de aceptación:**
- La opción de configuración está disponible.
- El efecto deja de aplicarse cuando se desactiva.
- Las demás funciones del videojuego continúan operando.

[Volver al índice](#indice)

---

<a id="reglas-de-negocio"></a>

## 14. Reglas de negocio

| ID | Regla |
|---|---|
| **RN-01** | M-4 será el protagonista controlado directamente por el jugador. |
| **RN-02** | Las interacciones solo podrán ejecutarse cuando se cumplan las condiciones definidas para cada objeto o personaje. |
| **RN-03** | Un mecanismo solo se considerará reparado cuando la operación se complete correctamente. |
| **RN-04** | Las acciones de combate deberán respetar las reglas de estado y comportamiento establecidas para el jugador y los enemigos. |
| **RN-05** | Los registros narrativos se mostrarán según su disponibilidad en el juego. |
| **RN-06** | El progreso deberá actualizarse de acuerdo con los eventos y objetivos definidos. |
| **RN-07** | Los datos guardados deberán representar un estado válido de la partida. |
| **RN-08** | La sincronización deberá limitarse a la información definida por los contratos de la API. |
| **RN-09** | Un error de comunicación no deberá notificarse como una sincronización exitosa. |
| **RN-10** | Las funciones locales que no dependan de servicios remotos deberán seguir disponibles sin conexión. |
| **RN-11** | La API deberá validar las solicitudes antes de procesar operaciones que modifiquen datos. |
| **RN-12** | Los datos protegidos deberán estar disponibles únicamente para los componentes o usuarios autorizados. |

[Volver al índice](#indice)

---

<a id="modelos"></a>

## 15. Modelos y arquitectura del sistema

### Canvas del proyecto
<div align="center">
  <img src="assets/modelos/canvas.png" alt="Canvas del proyecto LUMEN" width="900" />
</div>

### Diagrama de arquitectura
<div align="center">
  <img src="assets/modelos/diagramaArquitectura.png" alt="Diagrama de arquitectura de LUMEN" width="900" />
</div>

### Diagrama de roles
<div align="center">
  <img src="assets/modelos/diagramaRoles.png" alt="Diagrama de roles de LUMEN" width="900" />
</div>

[Volver al índice](#indice)

---

<a id="gestión-planificación"></a>

## 16. Gestión y planificación del proyecto
Esta sección reúne los recursos de organización, gobernanza y planificación temporal utilizados por **Dimatrek Services** para dar seguimiento al desarrollo de LUMEN.

### Diagrama de Workflow
Representa el flujo de trabajo del equipo, mostrando las etapas de desarrollo, integración de assets, programación y pruebas de calidad.

- **Enlace:** [Ver Diagrama de Work Flow en GitHub Pages](https://devfntxy.github.io/Lumen/models/workflow/lumen_workflow.html)

<div align="center">
  <img src="./assets/modelos/workflow.png" alt="Diagrama de Workflow de LUMEN" width="850" />
</div>

### Diagrama de Gantt
Visualiza la planificación temporal del proyecto, incluyendo las actividades programadas, fechas de entrega y organización por sprints.

<div align="center">
  <img src="assets/modelos/diagramaGantt.png" alt="Diagrama de Gantt de LUMEN" width="850" />
</div>

[Volver al índice](#indice)

---

<a id="roles-usuario"></a>

## 17. Roles de usuario
El diagrama de roles permite visualizar los perfiles que interactuarán con LUMEN y los permisos asignados a cada uno dentro del ecosistema.

- **Estatus:** Completado
- **Enlace:** [Ver Diagrama de Roles Interactivo](https://devfntxy.github.io/Lumen/models/role/AFTERLIGHT%20%C2%B7%20Diagrama%20de%20roles%20y%20permisos.html)

<div align="center">
  <img src="./assets/modelos/rolesdeusuario.png" alt="Diagrama de roles de usuario" width="900" />
</div>

[Volver al índice](#indice)

---

<a id="interfaces"></a>

## 18. Interfaces y diseño UI/UX
Esta sección presenta la evolución visual de las interfaces del videojuego, la PWA Terminal Codex y la aplicación móvil antes y durante su implementación.

### Sketches de la aplicación
Bocetos iniciales de las pantallas, HUD del jugador y flujos de navegación entre vistas.

- **Estatus:** Completado
- **Enlace:** [Ver Diagrama de Navegación de Sketches](https://devfntxy.github.io/Lumen/models/diagrama%20de%20frecuencia/DiagramaDeSketchesLumen.html)

<div align="center">
  <img src="./assets/modelos/diagrama_de_sketches.png" alt="Sketches de LUMEN" width="850" />
</div>

### Wireframes
Esquema estructural que define la distribución del contenido, la jerarquía visual y la navegación de las interfaces de usuario.

- **Estatus:** Completado
- **Enlace:** [Ver Wireframes Interactivos](https://devfntxy.github.io/Lumen/Interfaces/wireframes/index.html)

<div align="center">
  <img src="assets/pantallas/wireframes.png" alt="Wireframes de LUMEN" width="850" />
</div>

### Diseño en Figma / Prototipo UI
Propuesta visual de alta fidelidad que define los componentes, tipografías y estilos aplicados en las interfaces del proyecto.

<div align="center">
  <img src="assets/pantallas/figma.png" alt="Diseño en Figma de LUMEN" width="850" />
</div>

[Volver al índice](#indice)

---

<a id="diagramas"></a>

## 19. Diagramas interactivos

### Business Model Canvas Interactivo
- **Descripción:** Modelo de negocio estructurado en nueve bloques clave que define la propuesta de valor, segmentos, canales y estructura operativa de LUMEN.
- **Estatus:** Completado
- **Enlace:** [Ver Canvas Interactivo](https://devfntxy.github.io/Lumen/models/canvas/proyecto_lumen_business_model_canvas.html)

---

### Diagrama de Roles de Usuario
- **Descripción:** Diagrama interactivo de roles de usuario y permisos dentro del ecosistema del proyecto.
- **Estatus:** Completado
- **Enlace:** [Ver Diagrama de Roles](https://devfntxy.github.io/Lumen/models/role/AFTERLIGHT%20%C2%B7%20Diagrama%20de%20roles%20y%20permisos.html)

---

### Diagrama de Navegación de Sketches
- **Descripción:** Mapa interactivo de frecuencias y transiciones entre los bocetos iniciales de las pantallas del proyecto.
- **Estatus:** Completado
- **Enlace:** [Ver Diagrama de Sketches](https://devfntxy.github.io/Lumen/models/diagrama%20de%20frecuencia/DiagramaDeSketchesLumen.html)

---

### Diagrama RACI
- **Descripción:** Modelo conceptual que establece la gobernanza, ejecución y canalización de avances entre los 4 integrantes del equipo de desarrollo de LUMEN.
- **Estatus:** Completado
- **Enlace:** [Ver Diagrama RACI](https://devfntxy.github.io/Lumen/models/RACI/Diagrama-raci.html)

[Volver al índice](#indice)

---

<a id="evaluación-del-proyecto"></a>

## 20. Evaluación del proyecto
Para comprobar el funcionamiento de LUMEN se propone evaluar los siguientes aspectos:

- **Mecánicas:** verificar el movimiento, las interacciones, las reparaciones y el combate.
- **Inteligencia artificial:** comprobar que los enemigos ejecuten los comportamientos previstos.
- **Narrativa:** verificar la presentación de diálogos y registros.
- **Persistencia:** comprobar que el progreso se guarde y recupere correctamente.
- **Integración:** verificar el intercambio de información entre el videojuego, la API y Terminal Codex.
- **Rendimiento:** medir los FPS, los tiempos de carga y el consumo de recursos en equipos de prueba.
- **Usabilidad:** evaluar la claridad de los controles, las interfaces y las indicaciones del sistema.
- **Compatibilidad:** probar el funcionamiento en los entornos de Windows previstos.

Los resultados de las pruebas permitirán identificar errores y determinar si los requisitos de calidad se cumplen.

[Volver al índice](#indice)

---

<a id="conclusión"></a>

## 21. Conclusión
LUMEN: Crónicas de una Ciudad Olvidada es un proyecto que integra el desarrollo de videojuegos tridimensionales con mecánicas de exploración, combate, reparación e investigación narrativa. Su propuesta combina una identidad visual retro con una arquitectura que contempla la comunicación entre una aplicación de escritorio y una aplicación web complementaria.

La documentación establece una base para definir los objetivos, el alcance, los requisitos funcionales y no funcionales, las historias de usuario y las reglas de negocio del proyecto.

Antes de utilizarla como especificación definitiva, se deberán verificar las funcionalidades implementadas, los endpoints disponibles, los datos sincronizados y las características técnicas reales de la versión actual.

[Volver al índice](#indice)

---

<a id="equipo-de-desarrollo"></a>

## 22. Equipo de desarrollo y organigrama

| Integrante | Rol | Principales responsabilidades | Perfil |
|---|---|---|---|
| **Erick Matias** | Project Manager / Compositor musical secundario | Gestión del backlog en Jira y composición musical en LMMS/Cakewalk, diseño de SFX y mezcla en FMOD. | [@EMATIAS](https://github.com/EMATIAS230045) |
| **Derek Sesni** | Lead Programmer / Game Designer | Arquitectura en C#, mecánicas de juego, integración de FMOD y sincronización con la PWA. | [@DevFntxy](https://github.com/DevFntxy) |
| **Diego Rivera** | Artista 2D / 3D / Compositor musical principal | Modelado low-poly en Blender, animaciones, texturizado PSX, interfaz visual y composición musical en LMMS/Cakewalk, diseño de SFX y mezcla en FMOD. | [@DiegoMiguel04](https://github.com/DiegoMiguel04) |
| **José García** | Documentador principal / Tester QA | Creación de documentos guía para el desarrollo, pruebas de calidad y control de riesgos. | [@ppyo1234](https://github.com/ppyo1234) |

### Organigrama del estudio

<div align="center">
  <img src="assets/Organigrama.png" alt="Organigrama de Dimatrek Services" width="850" />
</div>

[Volver al índice](#indice)

---

<div align="center">

### LUMEN: CRÓNICAS DE UNA CIUDAD OLVIDADA
**EXPLORA · REPARA · SOBREVIVE**

**"En las ruinas del silencio, cada circuito reparado devuelve un fragmento de memoria."**

<br>

**DESARROLLADO POR DIMATREK SERVICES**

<sub>UNITY 6 · C# &nbsp; | &nbsp; FASTAPI · REACT &nbsp; | &nbsp; FLUTTER · DART</sub>

<br>

<sub>© 2026 Dimatrek Services · Todos los derechos reservados.</sub>

</div>