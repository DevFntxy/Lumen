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

> **"Una aventura post-humana de exploración, puzzles y narrativa en las ruinas automatizadas de una metrópoli olvidada."**

<br>
</div>

---

<a id="indice"></a>

## Índice de Contenidos

| # | Sección | # | Sección |
| :-: | :--- | :-: | :--- |
| **01** | [Identidad del estudio y proyecto](#identidad) | **12** | [Requerimientos del sistema](#requerimientos) |
| **02** | [Descripción general](#descripción-general) | **13** | [Historias de usuario](#historias-de-usuario) |
| **03** | [Problemática](#problemática) | **14** | [Reglas de negocio](#reglas-de-negocio) |
| **04** | [Justificación](#justificación) | **15** | [Roles de usuario](#roles-usuario) |
| **05** | [Objetivos](#objetivos) | **16** | [Gestión, planificación y arranque](#gestión-planificación) |
| **06** | [Público objetivo](#público-objetivo) | **17** | [Interfaces y diseño UI/UX](#interfaces) |
| **07** | [Propuesta de valor](#propuesta-de-valor) | **18** | [Diagramas interactivos y modelos](#diagramas) |
| **08** | [Solución propuesta y funcionamiento](#solución-propuesta) | **19** | [Repositorios de código y prototipos](#repositorios-codigo) |
| **09** | [Alcance de la primera versión](#alcance) | **20** | [Calidad (QA), monitoreo y cierre](#qa-monitoreo-cierre) |
| **10** | [Arquitectura del sistema](#arquitectura) | **21** | [Equipo de desarrollo y organigrama](#equipo-de-desarrollo) |
| **11** | [Tecnologías utilizadas](#tecnologías-utilizadas) | **22** | [Matriz maestra de entregables](#entregables-rubrica) |

---

<a id="identidad"></a>

## 1. Identidad del estudio y proyecto

<div align="center">

### Logotipos de Dimatrek Services

<table>
  <tr>
    <th align="center">Versión Oscura</th>
    <th align="center">Versión Clara</th>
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
  La identidad visual de <strong>LUMEN</strong> combina tonos industriales apagados, metálicos y acentos luminosos de alto contraste para reforzar su atmósfera post-humana y estética retro PSX.
</p>

<img src="./assets/paleta/Paletadecolores.png" alt="Paleta de colores de LUMEN" width="750" />

</div>

<div align="right"><a href="#indice">Volver al índice</a></div>

---

<a id="descripción-general"></a>

## 2. Descripción general

**LUMEN: Crónicas de una Ciudad Olvidada** es un videojuego de aventura, exploración y acción en tercera dimensión que combina una ambientación de ciencia ficción con una narrativa centrada en el misterio y la supervivencia dentro de una ciudad industrial abandonada.

El jugador controla a **M-4**, un androide que explora las ruinas de Lumen, interactúa con personajes, descubre registros del pasado, repara mecanismos y se enfrenta a unidades hostiles. A través de la exploración y la resolución de desafíos, el jugador reconstruye fragmentos de la historia de la ciudad y los acontecimientos que provocaron su abandono.

La solución integra **tres productos principales** conectados mediante una **API REST**:

* **Videojuego de escritorio (Windows):** Experiencia narrativa inmersiva en 3D con estética retro PSX, exploración, reparación de mecanismos y combate.
* **Aplicación Web Progresiva (PWA) — Terminal Codex:** Portal multiplataforma orientado a consultar registros narrativos y avances sincronizados.
* **Aplicación Móvil:** *Companion app* diseñada para brindar acceso portátil a estadísticas, perfil de M-4 y registros del universo de LUMEN.

<div align="right"><a href="#indice">Volver al índice</a></div>

---

<a id="problemática"></a>

## 3. Problemática

Los videojuegos de aventura tradicionales suelen presentar estructuras lineales que limitan la exploración y el descubrimiento autónomo. Asimismo, los sistemas de interacción, combate y resolución de obstáculos pierden impacto cuando no existe una conexión orgánica entre las mecánicas y la narrativa.

Por otro lado, los jugadores carecen frecuentemente de herramientas externas que les permitan consultar registros, estadísticas o avances del mundo del juego fuera de su sesión principal en escritorio. **LUMEN** aborda estas necesidades integrando exploración, reparación de circuitos e investigación narrativa con un ecosistema web y móvil sincronizado.

<div align="right"><a href="#indice">Volver al índice</a></div>

---

<a id="justificación"></a>

## 4. Justificación

El desarrollo de **LUMEN** ofrece una experiencia interactiva que vincula directamente las acciones del jugador con el descubrimiento de la historia, apoyándose en una estética retro PSX y escenarios industriales con identidad propia.

A nivel de ingeniería de software, el proyecto integra programación de mecánicas 3D, inteligencia artificial para enemigos, persistencia local/remota y arquitectura de servicios web desacoplados bajo **tres pilares**:

1. **Inmersión narrativa:** Exploración libre, diálogos y registros ambientales que permiten reconstruir la historia de la ciudad.
2. **Ecosistema conectado:** Sincronización de datos en tiempo real entre el videojuego, *Terminal Codex (PWA)* y la aplicación móvil.
3. **Integración tecnológica:** Aplicación práctica de arquitectura distribuida, diseño UI/UX, contenedorización y observabilidad en la nube.

<div align="right"><a href="#indice">Volver al índice</a></div>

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

<div align="right"><a href="#indice">Volver al índice</a></div>

---

<a id="público-objetivo"></a>

## 6. Público objetivo

| Segmento | Participación en el ecosistema |
| :--- | :--- |
| **Jugadores de aventura y exploración** | Recorrer los sectores de Lumen, resolver acertijos y descubrir la narrativa oculta. |
| **Aficionados a la ciencia ficción** | Experimentar una ambientación post-humana y tecnológica centrada en el misterio. |
| **Entusiastas de la estética retro** | Disfrutar de modelos *low-poly*, texturas pixeladas y filtro CRT inspirado en la era PSX. |
| **Usuarios de Terminal Codex** | Consultar archivos desbloqueados y estadísticas de progreso desde web o móvil. |
| **Desarrolladores y evaluadores** | Auditar la arquitectura distribuida, mecánicas de juego e integración entre servicios. |

<div align="right"><a href="#indice">Volver al índice</a></div>

---

<a id="propuesta-de-valor"></a>

## 7. Propuesta de valor

* **Estética retro PSX con jugabilidad moderna:** Modelos *low-poly*, texturas pixeladas y filtro CRT configurable combinados con controles fluidos y responsivos.
* **Narrativa integrada en las mecánicas:** Cada circuito reparado, diálogo y registro encontrado aporta piezas clave para comprender el abandono de la metrópoli.
* **Experiencia multiplataforma conectada:** Sincronización continua del progreso y archivos del Codex entre escritorio, web (PWA) y móvil.
* **Diseño sonoro inmersivo:** Música adaptativa y efectos ambientales integrados dinámicamente mediante **FMOD Studio**.

<div align="right"><a href="#indice">Volver al índice</a></div>

---

<a id="solución-propuesta"></a>

## 8. Solución propuesta y funcionamiento

| Componente | Tecnología | Función principal |
| :--- | :--- | :--- |
| **Videojuego de Escritorio** | `Unity 6` · `C#` · `FMOD` | Control de M-4, exploración 3D, combate con IA, reparación de circuitos, guardado local y envío de telemetría. |
| **Terminal Codex (PWA)** | `React` | Consulta web multiplataforma (con soporte *offline*) de registros narrativos, fichas de personajes y avances. |
| **Aplicación Móvil** | `Flutter` · `Dart` | Seguimiento portátil del progreso de exploración, perfil robótico y consulta sincronizada del Codex. |
| **Backend Central** | `FastAPI` · `REST` | Validación de lógica de negocio, autenticación y sincronización de estado entre todas las plataformas. |

### Flujo de operación
1. El jugador inicia su partida en el videojuego de escritorio y explora las áreas de Lumen.
2. Al interactuar con objetos, reparar mecanismos o descubrir registros, el sistema actualiza el estado local.
3. Con conexión activa, el cliente envía los datos de avance a la **API REST en FastAPI**.
4. La API valida y persiste la información, habilitándola al instante en **Terminal Codex (PWA)** y la **App Móvil**.

<div align="right"><a href="#indice">Volver al índice</a></div>

---

<a id="alcance"></a>

## 9. Alcance de la primera versión

| Elemento | Alcance incluido en v1.0 |
| :--- | :--- |
| **Plataforma principal** | Videojuego 3D para Windows 10 y Windows 11 (64 bits). |
| **Protagonista y mecánicas** | Control de M-4, exploración, combate, esquive e interacción con objetos. |
| **Puzzles** | Mecánicas de reparación de circuitos y mecanismos del entorno. |
| **Narrativa** | Sistema de diálogos con NPCs, registros ambientales e interfaz de Codex. |
| **Dirección artística** | Estética *low-poly* retro PSX con efecto CRT activable/desactivable. |
| **Ecosistema conectado** | API REST, PWA *Terminal Codex* y aplicación móvil para consulta sincronizada. |
| **Persistencia** | Guardado local de partida y sincronización de registros con el backend. |

<details>
<summary><strong>Ver exclusiones fuera del alcance inicial (v1.0)</strong></summary>
<br>

* Modo multijugador en línea o cooperativo local.
* Versiones nativas para consolas (PlayStation, Xbox, Nintendo Switch).
* Sistemas de compras integradas o microtransacciones.
* Funciones de inteligencia artificial generativa en tiempo real.
* Compatibilidad garantizada con configuraciones de hardware fuera de los requisitos mínimos.
</details>

<div align="right"><a href="#indice">Volver al índice</a></div>

---

<a id="arquitectura"></a>

## 10. Arquitectura del sistema

La solución está diseñada bajo una **arquitectura distribuida y desacoplada** que conecta múltiples clientes (escritorio, web y móvil) con un núcleo de servicios centralizados, permitiendo mantener una identidad y progreso sincronizado a través de todo el ecosistema.

<div align="center">
  <img src="./assets/modelos/diagramaArquitectura.png" alt="Diagrama de arquitectura de LUMEN" width="900" />
</div>

* **Diagrama de Arquitectura (Vista en Alta Resolución):** [Ver Diagrama de Arquitectura](./assets/modelos/diagramaArquitectura.png)
* **Registros de Decisión de Arquitectura (ADR):** [Consultar Registros ADR (PDF)](./docs/Registros%20de%20Decisión%20de%20Arquitectura%20LUMEN.pdf)

### Capas de la arquitectura

* **Capa de Clientes (Frontends):**
  * **Videojuego Principal (Unity 6):** Experiencia 3D *Low-Poly* con estética retro PSX, soporte para teclado/ratón y mando, encargada de ejecutar mecánicas locales y emitir eventos de progreso.
  * **Terminal Codex (PWA en React):** Aplicación web progresiva multiplataforma que permite consultar el archivo narrativo sin instalación y con soporte *offline*.
  * **Aplicación Móvil (Flutter):** *Companion app* para Android/iOS enfocada en el seguimiento portátil de estadísticas, perfil de M-4 y notificaciones.
* **Núcleo de Servicios (Backend en FastAPI):** API RESTful sobre HTTPS (JSON) que centraliza la lógica de negocio, valida el estado de reparaciones y coordina la sincronización.
* **Gestión de Identidad (Keycloak):** Autenticación centralizada (SSO mediante OAuth 2.0 / OIDC) que emite tokens JWT verificados mediante JWKS.
* **Capa de Persistencia y Caché:**
  * **PostgreSQL:** Base de datos relacional para usuarios, estado de la unidad M-4, partidas guardadas e inventario.
  * **MongoDB:** Almacenamiento documental para registros de telemetría, bitácoras de exploración y eventos.
  * **Redis:** Caché en memoria para sesiones activas y control de tasa de peticiones (*rate limiting*).
* **Observabilidad e Infraestructura:** Stack con **Prometheus**, **Loki** y **Grafana**, desplegado mediante contenedores **Docker** orquestados con **Docker Compose / Kubernetes**.

<div align="right"><a href="#indice">Volver al índice</a></div>

---

<a id="tecnologías-utilizadas"></a>

## 11. Tecnologías utilizadas

| Tecnología | Badge | Uso en el proyecto |
| :--- | :---: | :--- |
| **Unity 3D / Unity 6** | <img src="https://img.shields.io/badge/Unity-6-000000?logo=unity&logoColor=white" alt="Unity 6"> | Motor gráfico y de físicas para el videojuego tridimensional. |
| **C#** | <img src="https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white" alt="C#"> | Programación de mecánicas, estados, IA y sistemas del juego. |
| **FastAPI / Node.js** | <img src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white" alt="FastAPI"> <img src="https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white" alt="Node.js"> | Desarrollo de endpoints HTTP, lógica de negocio y servicios REST. |
| **React** | <img src="https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB" alt="React"> | Desarrollo de la aplicación web progresiva (**Terminal Codex**). |
| **Flutter y Dart** | <img src="https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white" alt="Flutter"> <img src="https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white" alt="Dart"> | Desarrollo de la aplicación móvil complementaria. |
| **PostgreSQL / MongoDB / Redis** | <img src="https://img.shields.io/badge/PostgreSQL-316192?logo=postgresql&logoColor=white" alt="PostgreSQL"> <img src="https://img.shields.io/badge/MongoDB-4EA94B?logo=mongodb&logoColor=white" alt="MongoDB"> <img src="https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white" alt="Redis"> | Persistencia relacional, registros documentales y caché en memoria. |
| **FMOD Studio** | <img src="https://img.shields.io/badge/FMOD-Studio-000000" alt="FMOD Studio"> | Gestión de música adaptativa, efectos y audio ambiental. |
| **Docker** | <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white" alt="Docker"> | Contenedorización y despliegue de servicios del backend. |
| **Prometheus / Grafana / Loki** | <img src="https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white" alt="Prometheus"> <img src="https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white" alt="Grafana"> | Monitoreo de métricas, registros y observabilidad del sistema. |
| **Git y GitHub** | <img src="https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white" alt="Git"> <img src="https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white" alt="GitHub"> | Control de versiones y colaboración continua. |

<div align="right"><a href="#indice">Volver al índice</a></div>

---

<a id="requerimientos"></a>

## 12. Requerimientos del sistema

Las especificaciones técnicas y funcionales de **LUMEN: Crónicas de una Ciudad Olvidada** se encuentran consolidadas en un documento formal que define el comportamiento esperado y los estándares de calidad del ecosistema:

* **Requerimientos Funcionales (`RF-01` a `RF-14`):** Mecánicas centrales del videojuego (control de M-4, exploración, combate, IA enemiga, reparación de circuitos e interacción con NPCs), gestión narrativa (diálogos, inventario y Codex), guardado local y sincronización vía API REST.
* **Requerimientos No Funcionales (`RNF-01` a `RNF-12`):** Criterios de rendimiento (60 FPS en Windows 10/11 64 bits), arquitectura modular, seguridad en comunicaciones (HTTPS, validación y protección de credenciales), tolerancia a fallos de red y coherencia visual retro PSX.

> **[Consultar Especificación de Requerimientos (PDF)](./docs/Requerimientos%20del%20Proyecto%20LUMEN.pdf)**

<div align="right"><a href="#indice">Volver al índice</a></div>

---

<a id="historias-de-usuario"></a>

## 13. Historias de usuario

Catálogo funcional de **LUMEN: Crónicas de una Ciudad Olvidada** (*DIMATREK Services*), que reúne las **8 historias de usuario principales (`HU-01` a `HU-08`)** junto con sus criterios de aceptación:

* **Jugabilidad y narrativa:** Control de M-4, exploración de ruinas, reparación de circuitos, combate contra enemigos y consulta de diálogos/registros.
* **Sistema y ecosistema:** Guardado de progreso, sincronización web con **Terminal Codex** y ajuste gráfico (efecto CRT).

> **[Consultar Historias de Usuario y Criterios de Aceptación (PDF)](./docs/Historias%20de%20Usuario%20LUMEN.pdf)**

<div align="right"><a href="#indice">Volver al índice</a></div>

---

<a id="reglas-de-negocio"></a>

## 14. Reglas de negocio

| ID | Regla de Negocio |
| :---: | :--- |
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

<div align="right"><a href="#indice">Volver al índice</a></div>

---

<a id="roles-usuario"></a>

## 15. Roles de usuario

El modelo de control de acceso define los perfiles que interactúan con el ecosistema de **LUMEN**, delimitando sus privilegios operativos y nivel de participación:

* **Enlace interactivo:** [Ver Diagrama de Roles y Permisos en GitHub Pages](https://devfntxy.github.io/Lumen/models/role/AFTERLIGHT%20%C2%B7%20Diagrama%20de%20roles%20y%20permisos.html)

<div align="center">
  <img src="./assets/modelos/rolesdeusuario.png" alt="Diagrama de roles de usuario" width="900" />
</div>

| Perfil | Nivel de acceso | Responsabilidades y capacidades dentro del ecosistema |
| :--- | :--- | :--- |
| **Admin / Dev** | Control total | Administra la configuración global, despliega actualizaciones, gestiona usuarios y monitorea el rendimiento y seguridad. |
| **Tester / Docente** | Auditoría y QA | Accede a menús de depuración (*debug*), verifica mecánicas, audita logs del sistema y documenta reportes de incidencias. |
| **Jugador Principal** | Acceso completo | Experimenta la campaña principal completa, explora todos los sectores, desbloquea el Codex y sincroniza su progreso. |
| **Unidad Prototipo** | Acceso limitado | Ejecuta versiones de prueba temprana (*builds* iniciales), valida controles base y envía retroalimentación técnica. |
| **Comunidad** | Participación externa | Consulta información pública del universo de LUMEN, comparte sugerencias y participa en dinámicas de validación. |

<div align="right"><a href="#indice">Volver al índice</a></div>

---

<a id="gestión-planificación"></a>

## 16. Gestión, planificación y arranque del proyecto

Esta sección concentra la documentación formal de inicio, gobernanza, presupuesto y planificación temporal utilizada por **Dimatrek Services**:

### Documentos de Arranque y Gobernanza (PDF)
* **Acta de Constitución del Proyecto (Project Charter):** [Consultar Acta de Constitución (PDF)](./docs/Acta_de_Constitucion_LUMEN%20(2).pdf)
* **Estructura de Desglose de Trabajo (EDT):** [Consultar Estructura de Desglose de Trabajo (PDF)](./docs/Estructura%20de%20Desglose%20de%20Trabajo%20LUMEN%20(1).pdf)
* **Presupuesto y Modelo de Monetización:** [Consultar Presupuesto y Monetización (PDF)](./docs/Presupuesto%20y%20Modelo%20de%20Monetización%20LUMEN.pdf)
* **Matriz RACI de Asignación de Roles:** [Consultar Matriz RACI (PDF)](./docs/Diagrama_Raci.pdf) · *(Versión web: [Ver Diagrama RACI Interactivo](https://devfntxy.github.io/Lumen/models/RACI/Diagrama-raci.html))*

### Diagrama de Workflow
Define el ciclo operativo de trabajo del equipo, detallando las etapas de diseño conceptual, producción de assets 3D/audio, programación, integración continua y pruebas QA.
* **Enlace:** [Ver Diagrama de Workflow en GitHub Pages](https://devfntxy.github.io/Lumen/models/workflow/lumen_workflow.html)

<div align="center">
  <img src="./assets/modelos/workflow.png" alt="Diagrama de Workflow de LUMEN" width="850" />
</div>

### Diagrama de Gantt Interactivo (con GitLog)
Presenta la planificación temporal del proyecto, desglosando fases de ejecución, hitos de entrega, dependencias entre tareas e integración con el historial de commits.
* **Enlace:** [Ver Diagrama de Gantt en GitHub Pages](https://devfntxy.github.io/Lumen/models/gant/diagrama_gant_lumen.html)

<div align="center">
  <img src="./assets/modelos/gant.png" alt="Diagrama de Gantt de LUMEN" width="850" />
</div>

<div align="right"><a href="#indice">Volver al índice</a></div>

---

<a id="interfaces"></a>

## 17. Interfaces y diseño UI/UX

Evolución visual de las interfaces del videojuego, la PWA *Terminal Codex* y la aplicación móvil, desde los bocetos iniciales hasta el prototipado interactivo de alta fidelidad:

### Sketches de la aplicación
Bocetos iniciales que definen la estructura base del HUD del jugador, pantallas principales y el mapa de navegación.
* **Enlace:** [Ver Diagrama de Navegación de Sketches](https://devfntxy.github.io/Lumen/models/diagrama%20de%20frecuencia/DiagramaDeSketchesLumen.html)

<div align="center">
  <img src="./assets/modelos/diagrama_de_sketches.png" alt="Sketches de LUMEN" width="850" />
</div>

### Wireframes
Esquemas estructurales de baja fidelidad que establecen la jerarquía de información y flujos de interacción.
* **Enlace:** [Ver Wireframes Interactivos](https://devfntxy.github.io/Lumen/Interfaces/wireframes/index.html)

<div align="center">
  <img src="./assets/modelos/sketches.png" alt="Wireframes de LUMEN" width="850" />
</div>

### Guía de Estilos, Mockups y Prototipo Interactivo (Figma)
Propuesta visual de alta fidelidad que consolida el sistema de diseño, tipografías, paleta cromática, mockups y flujos navegables.
* **Guía de Estilos Gráficos (Figma):** [Ver Guía de Estilo Visual en Figma](https://www.figma.com/design/vtcoMmHg65wQIZSU1R516C/Lumen-%E2%80%94-Gu%C3%ADa-de-estilo-visual?node-id=0-1&p=f&t=4lw4SGQIK2yMMuSV-0)
* **Mockups de Alta Fidelidad:** [Ver Mockups en GitHub Pages](https://devfntxy.github.io/Lumen/models/mokups/lumen-archify-mockups.html)
* **Prototipo Interactivo:** [Ver Prototipo en Figma](https://www.figma.com/design/vtcoMmHg65wQIZSU1R516C/Lumen-%E2%80%94-Gu%C3%ADa-de-estilo-visual?node-id=0-1&p=f&t=4lw4SGQIK2yMMuSV-0)

<div align="center">
  <img src="./assets/modelos/figma.png" alt="Diseño en Figma de LUMEN" width="850" />
</div>

<div align="right"><a href="#indice">Volver al índice</a></div>

---

<a id="diagramas"></a>

## 18. Diagramas interactivos y modelos

### Business Model Canvas
Modelo de negocio estructurado en nueve bloques estratégicos que define la propuesta de valor, segmentos de audiencia, canales de distribución y estructura operativa de **LUMEN**.
* **Enlace:** [Ver Business Model Canvas Interactivo](https://devfntxy.github.io/Lumen/models/canvas/proyecto_lumen_business_model_canvas.html)

<div align="center">
  <img src="./assets/modelos/canvas.png" alt="Canvas del proyecto LUMEN" width="900" />
</div>

<div align="right"><a href="#indice">Volver al índice</a></div>

---

<a id="repositorios-codigo"></a>

## 19. Repositorios de código y prototipos

Acceso directo al código fuente, documentación técnica y entregables ejecutables de cada módulo del ecosistema **LUMEN**:

| Módulo | Stack Tecnológico | Enlace al Código / Entregable |
| :--- | :--- | :--- |
| **Prototipo del Videojuego** | `Unity 6` · `C#` · `FMOD` | [Ver Repositorio en GitHub](https://github.com/DiegoMiguel04/Lumen) |
| **Código del API Backend** | `FastAPI` · `Python` · `Docker` | [Ver Código en Google Drive](https://drive.google.com/file/d/1Qg-jR5kNToDMQTiyrd9-18vE5ZkQ5_bV/view?usp=sharing) |
| **Código de la PWA (Terminal Codex)** | `React` · `TypeScript/JS` | [Ver Repositorio en GitHub](https://github.com/DevFntxy/Lumen_mobile.git) |
| **Código y Demo del Prototipo Móvil** | `Flutter` · `Dart` · `Appetize.io` | [Ver Repositorio en GitHub](https://github.com/DevFntxy/Lumen_mobile.git) · [Probar Demo Interactivo (Appetize.io)](https://appetize.io/app/b_4soaoerqxbfbirux4rtux6e3qa) |

<div align="right"><a href="#indice">Volver al índice</a></div>

---

<a id="qa-monitoreo-cierre"></a>

## 20. Calidad (QA), monitoreo y cierre

### Aseguramiento de Calidad (QA), Pruebas y Liberación
Para validar el correcto funcionamiento, despliegue e integridad de **LUMEN**, la estrategia de verificación se ha consolidado en dos entregables complementarios que integran de forma conjunta el **Plan de Pruebas de Software**, los **Casos de Prueba** (generación de artefacto `dist/`, validación estática HTML/recursos, sintaxis de `docker-compose` y pruebas de contenedor Nginx/endpoint `/health`) y el **Informe de Ejecución y Diagnóstico Técnico**:

* **Ficha Técnica de Liberación, Despliegue y Pruebas (Documento Técnico PDF):** [Consultar Ficha Técnica DevOps y QA (PDF)](./docs/Ficha-tecnica-DevOps-Dimatrek-Services.pdf)
* **Presentación Ejecutiva de Liberación y Pruebas (Diapositivas PDF):** [Consultar Presentación DevOps & QA (PDF)](./docs/LUMEN-liberacion-despliegue-y-pruebas.pdf)

### Monitoreo y Observabilidad
* **Reportes de Grafana / Loki / Prometheus:** [Ver Dashboard Público en Grafana](https://nimblemarlin3428.grafana.net/public-dashboards/d3e2c905c4ec46fc8d8394714cf775cc)

<div align="center">
  <img src="./assets/modelos/Grafana.png" alt="Grafana de Dimatrek Services" width="850" />
</div>

### Cierre del Proyecto
* **Acta de Cierre de Proyecto:** [Consultar Acta de Cierre (PDF)](./docs/Acta%20de%20Cierre%20del%20Proyecto%20LUMEN.pdf)
* **Evaluación Interna a los Miembros del Equipo:** [Consultar Evaluación Interna (PDF)](./docs/Evaluación%20Interna%20del%20Equipo%20LUMEN.pdf)

<a id="pitch"></a>
### Video Exposición de Proyectos (Pitch)
* **Pitch Oficial en YouTube:** [Ver Video Pitch en YouTube](https://www.youtube.com/watch?v=AexzKiWid9g)

<div align="right"><a href="#indice">Volver al índice</a></div>

---

<a id="equipo-de-desarrollo"></a>

## 21. Equipo de desarrollo y organigrama

| Integrante | Rol | Principales responsabilidades | GitHub |
| :--- | :--- | :--- | :---: |
| **Erick Matias** | Project Manager / Compositor musical secundario | Gestión del backlog en Jira, composición musical en LMMS/Cakewalk, diseño de SFX y mezcla en FMOD. | [@EMATIAS](https://github.com/EMATIAS230045) |
| **Derek Sesni** | Lead Programmer / Game Designer | Arquitectura en C#, mecánicas de juego, integración de FMOD y sincronización con backend y PWA. | [@DevFntxy](https://github.com/DevFntxy) |
| **Diego Rivera** | Artista 2D / 3D / Compositor musical principal | Modelado *low-poly* en Blender, animaciones, texturizado PSX, interfaz visual, composición y mezcla en FMOD. | [@DiegoMiguel04](https://github.com/DiegoMiguel04) |
| **José García** | Documentador principal / Tester QA | Documentación técnica y de gestión, diseño y ejecución de pruebas de calidad y control de riesgos. | [@ppyo1234](https://github.com/ppyo1234) |

### Organigrama del estudio

<div align="center">
  <img src="./assets/Organigrama.png" alt="Organigrama de Dimatrek Services" width="850" />
</div>

<div align="right"><a href="#indice">Volver al índice</a></div>

---

<a id="entregables-rubrica"></a>

## 22. Matriz maestra de entregables

### Fase 1: Arranque del Proyecto
| Entregable | Formato | Estatus | Enlace |
| :--- | :---: | :---: | :--- |
| **Business Model Canvas** | Figma / GitPages | Completado | [Ver Canvas Interactivo](https://devfntxy.github.io/Lumen/models/canvas/proyecto_lumen_business_model_canvas.html) |
| **Acta de constitución de proyecto (Project Charter)** | PDF en GitHub | Completado | [Ver Acta de Constitución (PDF)](./docs/Acta_de_Constitucion_LUMEN%20(2).pdf) |
| **Requerimientos de software** | PDF en GitHub | Completado | [Ver Requerimientos (PDF)](./docs/Requerimientos%20del%20Proyecto%20LUMEN.pdf) |
| **Estructura de desglose de trabajo (EDT)** | PDF en GitHub | Completado | [Ver EDT (PDF)](./docs/Estructura%20de%20Desglose%20de%20Trabajo%20LUMEN%20(1).pdf) |
| **Registros de Decisión de Arquitectura (ADR)** | PDF en GitHub | Completado | [Ver Registros ADR (PDF)](./docs/Registros%20de%20Decisión%20de%20Arquitectura%20LUMEN.pdf) |
| **Historias de usuario y criterios de aceptación** | PDF en GitHub | Completado | [Ver Historias de Usuario (PDF)](./docs/Historias%20de%20Usuario%20LUMEN.pdf) |
| **Presupuesto del proyecto** | PDF en GitHub | Completado | [Ver Presupuesto (PDF)](./docs/Presupuesto%20y%20Modelo%20de%20Monetización%20LUMEN.pdf) |
| **Matriz RACI de asignación de roles** | PDF en GitHub | Completado | [Ver Matriz RACI (PDF)](./docs/Diagrama_Raci.pdf) *(Web: [Ver RACI](https://devfntxy.github.io/Lumen/models/RACI/Diagrama-raci.html))* |

### Fase 2: Diseño y Desarrollo
| Entregable | Formato | Estatus | Enlace |
| :--- | :---: | :---: | :--- |
| **Diagrama de Arquitectura** | Imagen / GitHub | Completado | [Ver Diagrama de Arquitectura](./assets/modelos/diagramaArquitectura.png) |
| **Diagrama de Roles de Usuario** | Figma / GitPages | Completado | [Ver Diagrama de Roles](https://devfntxy.github.io/Lumen/models/role/AFTERLIGHT%20%C2%B7%20Diagrama%20de%20roles%20y%20permisos.html) |
| **Guía de Estilos Gráficos** | Figma / GitPages | Completado | [Ver Guía de Estilos en Figma](https://www.figma.com/design/vtcoMmHg65wQIZSU1R516C/Lumen-%E2%80%94-Gu%C3%ADa-de-estilo-visual?node-id=0-1&p=f&t=4lw4SGQIK2yMMuSV-0) |
| **Sketches** | Figma / GitPages | Completado | [Ver Sketches](https://devfntxy.github.io/Lumen/models/diagrama%20de%20frecuencia/DiagramaDeSketchesLumen.html) |
| **Wireframes** | Figma / GitPages | Completado | [Ver Wireframes](https://devfntxy.github.io/Lumen/Interfaces/wireframes/index.html) |
| **Mockups** | Figma / GitPages | Completado | [Ver Mockups en GitPages](https://devfntxy.github.io/Lumen/models/mokups/lumen-archify-mockups.html) |
| **Prototipo Interactivo de Figma** | Figma / GitPages | Completado | [Ver Prototipo en Figma](https://www.figma.com/design/vtcoMmHg65wQIZSU1R516C/Lumen-%E2%80%94-Gu%C3%ADa-de-estilo-visual?node-id=0-1&p=f&t=4lw4SGQIK2yMMuSV-0) |
| **Plan, Casos e Informe de Ejecución de Pruebas** | PDF en GitHub | Completado | [Ver Ficha Técnica (PDF)](./docs/Ficha-tecnica-DevOps-Dimatrek-Services.pdf) · [Ver Presentación (PDF)](./docs/LUMEN-liberacion-despliegue-y-pruebas.pdf) |
| **Código del API (FastAPI / NodeJS)** | Código / Drive | Completado | [Ver Código del API](https://drive.google.com/file/d/1Qg-jR5kNToDMQTiyrd9-18vE5ZkQ5_bV/view?usp=sharing) |
| **Código y Demo del Prototipo Móvil (Flutter)** | GitHub / Appetize | Completado | [Ver Repositorio Móvil](https://github.com/DevFntxy/Lumen_mobile.git) · [Probar Demo en Appetize.io](https://appetize.io/app/b_4soaoerqxbfbirux4rtux6e3qa) |
| **Código de la PWA (React)** | Repositorio GitHub | Completado | [Ver Repositorio PWA](https://github.com/DevFntxy/Lumen_mobile.git) |
| **Prototipo del Videojuego (*)** | Repositorio GitHub | Completado | [Ver Repositorio Videojuego](https://github.com/DiegoMiguel04/Lumen) |

### Fase 3: Monitoreo
| Entregable | Formato | Estatus | Enlace |
| :--- | :---: | :---: | :--- |
| **Diagrama de Gantt Interactivo con GitLog** | Figma / GitPages | Completado | [Ver Diagrama de Gantt](https://devfntxy.github.io/Lumen/models/gant/diagrama_gant_lumen.html) |
| **Reportes de Grafana / Loki / Prometheus** | Grafana Cloud | Completado | [Ver Dashboard Público en Grafana](https://nimblemarlin3428.grafana.net/public-dashboards/d3e2c905c4ec46fc8d8394714cf775cc) |

### Fase 4: Cierre del Proyecto y Exposición
| Entregable | Formato | Estatus | Enlace |
| :--- | :---: | :---: | :--- |
| **Acta de cierre de proyecto** | PDF en GitHub | Completado | [Ver Acta de Cierre (PDF)](./docs/Acta%20de%20Cierre%20del%20Proyecto%20LUMEN.pdf) |
| **Evaluación Interna a los miembros del Equipo** | PDF en GitHub | Completado | [Ver Evaluación Interna (PDF)](./docs/Evaluación%20Interna%20del%20Equipo%20LUMEN.pdf) |
| **Pitch (Exposición de Proyectos)** | YouTube Público | Completado | [Ver Video Pitch en YouTube](https://www.youtube.com/watch?v=AexzKiWid9g) |

---

<div align="center">

### LUMEN: CRÓNICAS DE UNA CIUDAD OLVIDADA
**EXPLORA · REPARA · SOBREVIVE**

*"En las ruinas del silencio, cada circuito reparado devuelve un fragmento de memoria."*

<br>

**DESARROLLADO POR DIMATREK SERVICES**

<sub>UNITY 6 · C# &nbsp; | &nbsp; FASTAPI · REACT &nbsp; | &nbsp; FLUTTER · DART</sub>

<br>

<sub>© 2026 Dimatrek Services · Todos los derechos reservados.</sub>

</div>