# 02 · Diseño de mi proyecto (RA2)

> Documento público: no incluyas claves ni datos personales.

## 1. Información recopilada (CE 2a)

| Tema | Qué he averiguado (resumen preliminar, a confirmar tras leer) | Enlace | Fecha de acceso | Estado (`leído` / `sin leer`) |
|---|---|---|---|---|
| Modelado de citas, franjas y solapamientos | PostgreSQL documenta tipos de rango y restricciones para modelar intervalos; sirve de base para representar franjas de tiempo y evitar solapamientos en BD. | [PostgreSQL Docs: Range Types](https://www.postgresql.org/docs/current/rangetypes.html) | 2026-12-03 | `leído` |
| Modelado de citas, franjas y solapamientos | Explica enfoques prácticos para evitar doble reserva (bloqueos, restricciones, validación), útil para comparar cómo aplicar la regla de solapamiento en miCita. | [DEV: How to Prevent Double Booking](https://dev.to/muhammadalimughal/how-to-prevent-double-booking-locks-holds-and-expiry-5e54) | 2026-12-03 | `leído` |
| Spring Boot + JPA para CRUD y reglas de negocio | Guía oficial de Spring para persistencia con JPA: entidades, repositorios y acceso a datos; base para el modelo de citas/clientes/trabajadores. | [Spring Guides: Accessing Data with JPA](https://spring.io/guides/gs/accessing-data-jpa) | 2026-12-03 | `leído` |
| Spring Boot + JPA para CRUD y reglas de negocio | Tutorial independiente paso a paso para crear una API CRUD con Spring Boot; útil para contrastar estructura de controlador, servicio y repositorio. | [JetBrains Blog: How to Build a CRUD REST API Using Spring Boot](https://blog.jetbrains.com/idea/2024/10/how-to-build-a-crud-rest-api-using-spring-boot/) | 2026-12-03 | `leído` |
| Accesibilidad en formularios de reserva (WCAG 2.1 AA) | Tutorial oficial W3C WAI sobre formularios accesibles: etiquetas, instrucciones, agrupación, validación y mensajes de error. | [W3C WAI: Forms Tutorial](https://www.w3.org/WAI/tutorials/forms/) | 2026-12-03 | `leído` |
| Accesibilidad en formularios de reserva (WCAG 2.1 AA) | Guía independiente de WebAIM sobre formularios accesibles: etiquetas, controles, teclado y buenas prácticas de implementación. | [WebAIM: Creating Accessible Forms](https://webaim.org/techniques/forms/) | 2026-12-03 | `leído` |
| Protección de datos en reservas online (RGPD/LOPDGDD) | Texto legal oficial del RGPD en EUR-Lex; referencia primaria para base jurídica, información al usuario y derechos sobre datos personales. | [EUR-Lex: Reglamento (UE) 2016/679 (RGPD)](https://eur-lex.europa.eu/eli/reg/2016/679/oj?locale=es) | 2026-12-03 | `leído` |
| Protección de datos en reservas online (RGPD/LOPDGDD) | Herramienta/guía de la AEPD para facilitar el cumplimiento del RGPD; útil como referencia práctica para obligaciones y documentación. | [AEPD: Facilita RGPD](https://www.aepd.es/guias-y-herramientas/herramientas/facilita-rgpd) | 2026-12-03 | `leído` |
| Despliegue de una app Spring Boot con base de datos SQL | Guía oficial de Spring para crear imagen Docker de una app Spring Boot; sirve para definir el empaquetado y despliegue básico. | [Spring Guides: Spring Boot with Docker](https://spring.io/guides/gs/spring-boot-docker) | 2026-12-03 | `leído` |
| Despliegue de una app Spring Boot con base de datos SQL | Documentación oficial de Docker para ejecutar PostgreSQL en contenedor; útil para levantar la BD SQL en entorno de desarrollo/despliegue. | [Docker Hub: PostgreSQL image](https://hub.docker.com/_/postgres) | 2026-12-03 | `leído` |

## 2. Viabilidad técnica (CE 2b)

En este apartado se comparan las tres decisiones técnicas que más condicionan miCita: la base de datos, el lenguaje del backend y el framework. Las tres deben ser coherentes con la restricción REST-03 (`Java 21`, `Spring Boot` y `PostgreSQL`).

### 2.1 Base de datos: PostgreSQL vs MySQL

| Criterio | Alternativa A: PostgreSQL | Alternativa B: MySQL |
|---|---|---|
| ¿La sé usar o la veo en el ciclo? | Conocimiento básico, usada con Spring Boot; no es la que más hemos usado en el ciclo, pero puedo apoyarme en JPA/documentación. | Conocimiento básico, usada con Spring Boot; es la que más hemos usado en el ciclo. |
| Coste | Bajo. Motor open source, sin licencia; despliegue local con Docker o en servicios con capa gratuita/bajo coste. | Bajo. Edición Community open source; despliegue similar en local/Docker/hosting. |
| ¿Cubre mis requisitos? | Sí. Cubre modelo relacional, transacciones y JPA. Aporta tipos de rango y restricciones de exclusión, útiles para evitar solapamientos de citas a nivel de BD. | Sí para CRUD y transacciones con JPA. Para solapamientos de rangos, normalmente requiere lógica en aplicación o triggers; no tiene el mismo mecanismo nativo de exclusión por rangos. |
| Principal riesgo | Requiere conocer bien tipos de rango/índices si se usan; configuración inicial algo más exigente. | La regla de “no solapamiento” puede quedar más dependiente de la aplicación o de triggers, aumentando el riesgo de errores si no se implementa con cuidado. |

**Decisión y motivo:** Se elige **PostgreSQL** como base de datos de miCita. Aunque MySQL es la que más hemos usado en el ciclo, PostgreSQL encaja mejor con el dominio de citas por su soporte nativo de rangos y restricciones de exclusión, lo que ayuda a garantizar que no haya solapamientos. El conocimiento básico en ambas y el uso de JPA reducen el riesgo de cambio.

**Fuentes (2 independientes, acceso 2026-12-03, estado `leído`):**
- [PostgreSQL Docs: Range Types](https://www.postgresql.org/docs/current/rangetypes.html) — 2026-12-03, `leído`
- [MySQL 8.4 Reference Manual: Constraints](https://dev.mysql.com/doc/refman/8.4/en/constraints.html) — 2026-12-03, `leído`

### 2.2 Lenguaje del backend: Java 21 vs Rust

| Criterio | Alternativa A: Java 21 | Alternativa B: Rust |
|---|---|---|
| ¿La sé usar o la veo en el ciclo? | Sí. Es el lenguaje del ciclo y de la restricción REST-03; ya se ha usado con Spring Boot y JPA. | No. No se ha visto en el ciclo. Habría que aprender el modelo de propiedad y préstamos de Rust antes de empezar el MVP. |
| Coste | Bajo. OpenJDK, la implementación libre de Java, usa GPL-2.0; el JDK no tiene coste de licencia. El hosting necesita más memoria que Rust, pero es asumible para el volumen de miCita. | Bajo. Rust es software libre (MIT/Apache-2.0); el binario compilado consume menos memoria y CPU. El coste real es el tiempo de aprendizaje. |
| ¿Cubre mis requisitos? | Sí. Spring Boot + JPA + PostgreSQL cubren CRUD, autenticación, validación, pruebas y despliegue. Java 21 incluye hilos virtuales, que facilitan atender muchas peticiones bloqueantes; para el volumen previsto es suficiente. | Sí, en teoría. Axum y Tokio cubren HTTP y concurrencia; Laravel Rust añade modelos, migraciones y colas. Pero el ecosistema de negocio es más joven y Laravel Rust está en beta. |
| Rendimiento | Suficiente. La JVM y los hilos virtuales atienden muchas peticiones bloqueantes; para pymes y autónomos no es un cuello de botella. | Muy alto. Sin recolector de basura y compilado a código nativo; menos latencia y menos memoria. Es más de lo que miCita necesita. |
| Tiempo hasta el MVP (31-mar-2027) | Menor. El lenguaje y el framework ya se conocen; el esfuerzo se centra en el dominio de citas. | Mayor. Aprender Rust y un framework nuevo reduce el margen para llegar a la fecha de REST-01. |
| Principal riesgo | Consumo de memoria y arranque más altos que Rust; se mitiga con una instancia pequeña y con el despliegue en Docker. | Curva de aprendizaje y madurez del ecosistema; el riesgo de retraso es alto para un proyecto de una sola persona. |

**Decisión y motivo:** Se elige **Java 21**. La restricción REST-03 ya fija Java 21 y Spring Boot, y la comparación confirma que es la opción razonable: se domina, cubre los requisitos y reduce el riesgo de no llegar al MVP. Rust es técnicamente viable y sería interesante si el rendimiento o el coste de infraestructura fueran críticos, pero no es el caso de miCita y su curva de aprendizaje pondría en peligro el plazo.

**Fuentes (2 proyectos independientes, acceso 2026-12-06, estado `leído`):**
- [Rust: página oficial del lenguaje](https://www.rust-lang.org/) — 2026-12-06, `leído`
- [OpenJDK: repositorio y licencia GPL-2.0](https://github.com/openjdk/jdk) — 2026-12-06, `leído`
- [dev.java: Virtual Threads](https://dev.java/learn/api/virtual-threads/) — 2026-12-06, `leído` (hilos virtuales finales en Java 21)

### 2.3 Framework del backend: Spring Boot vs Laravel Rust

Laravel Rust no es un port directo de Laravel PHP: es una reimplementación en Rust, construida sobre Axum y Tokio. Salió en beta pública el 1-dic-2026 y su documentación avisa de que, antes de la versión 1.0, puede haber cambios de API y configuración.

| Criterio | Alternativa A: Spring Boot | Alternativa B: Laravel Rust |
|---|---|---|
| Madurez | Alta. Framework estable, con versiones publicadas y usado en producción desde hace años; el ecosistema Spring incluye datos, seguridad, validación, métricas y pruebas. | Baja. Primera beta pública el 1-dic-2026; antes de 1.0 puede haber cambios de API y configuración. |
| Licencia | Apache 2.0. | MIT. |
| Coste | Sin coste de licencia. El hosting JVM necesita más memoria; para miCita es asumible. | Sin coste de licencia. El binario nativo consume menos memoria y se puede desplegar en cualquier servidor Linux. |
| Curva de aprendizaje | Media. Se conoce del ciclo; anotaciones, JPA y configuración son familiares. | Alta. Hay que aprender Rust y un framework nuevo; además, la documentación y los ejemplos son recientes. |
| Encaje con el ciclo | Alto. Es la tecnología de REST-03 y la que se ha usado en clase. | Bajo. No se ha visto en el ciclo y no hay material del curso para él. |
| ¿Cubre mis requisitos? | Sí: CRUD, autenticación, validación, PostgreSQL, tareas programadas (recordatorios), pruebas y Docker. | Sí, sobre el papel: enrutamiento, autenticación, modelos, migraciones, colas, correo, PostgreSQL y pruebas. Pero es beta y no está probado en un proyecto como miCita. |
| Rendimiento | Suficiente. La JVM con hilos virtuales cubre el volumen previsto. | Muy alto. Laravel afirma en su prueba interna de rendimiento 18 veces más peticiones por segundo que Laravel PHP; es un dato del fabricante y no se usa como criterio decisivo. |
| Principal riesgo | Más memoria y arranque más lento; conocido y mitigable. | Cambios incompatibles antes de 1.0 y comunidad todavía pequeña; el soporte y los ejemplos son más limitados que en Spring Boot. El riesgo para el plazo es alto. |

**Decisión y motivo:** Se elige **Spring Boot**. Es la opción que fija REST-03, se ha visto en el ciclo y ofrece un ecosistema maduro para CRUD, seguridad, validación, pruebas y despliegue. Laravel Rust es una propuesta interesante y con un rendimiento prometedor, pero acaba de salir en beta (1-dic-2026) y todavía puede cambiar antes de la versión 1.0; para un proyecto individual con fecha límite, ese riesgo no compensa. Se puede revisar en una versión futura si el rendimiento o el coste de infraestructura pasan a ser críticos.

**Fuentes (2 proyectos independientes, acceso 2026-12-06, estado `leído`):**
- [Spring Boot: página oficial](https://spring.io/projects/spring-boot) — 2026-12-06, `leído`
- [Spring Boot: repositorio y licencia Apache 2.0](https://github.com/spring-projects/spring-boot) — 2026-12-06, `leído`
- [Laravel Rust: documentación de instalación](https://laravel.com/rust/docs/installation) — 2026-12-06, `leído` (beta, pre-1.0, Rust 1.99+ y PostgreSQL por defecto)
- [Laravel Blog: Introducing Laravel Rust](https://laravel.com/blog/introducing-laravel-for-rust) — 2026-12-06, `leído`
- [Laravel Rust: repositorio y licencia MIT](https://github.com/laravel/rust) — 2026-12-06, `leído`
- [Laravel News: Laravel Rust](https://laravel-news.com/laravel-rust) — 2026-12-06, `leído` (crónica independiente)

### 2.4 Resumen de decisiones

| Decisión | Elegida | Alternativa descartada | Motivo principal |
|---|---|---|---|
| Base de datos | PostgreSQL | MySQL | Tipos de rango y restricciones de exclusión para evitar solapamientos. |
| Lenguaje | Java 21 | Rust | Se domina, está en REST-03 y reduce el riesgo de plazo. |
| Framework | Spring Boot | Laravel Rust | Madurez, ecosistema y soporte del ciclo; Laravel Rust sigue en beta. |

Las tres decisiones son coherentes con REST-03 y con el guion de trabajo del `01-analisis.md`.

## 3. Partes del proyecto (CE 2c)

Las partes se dividen por módulos y servicios del producto, que es lo que después se detalla en el apartado 8.2. Las fases y el calendario de trabajo están en el guion del `01-analisis.md` (apartado 7).

| Parte | Qué contiene | Requisitos que cubre |
|---|---|---|
| **Entorno cliente** | HTML, CSS y JavaScript. Página pública de reserva y panel del empresario: calendario, formularios, mensajes y navegación accesible. | RF-01, RF-02, RF-03, RF-04, RF-06; RNF-03 |
| **Entorno servidor** | Java 21 y Spring Boot. API REST, servicios de negocio, validación, autenticación y cálculo de disponibilidad. | RF-01 a RF-06; RNF-01, RNF-04; REST-03 |
| **Base de datos** | PostgreSQL. Tablas de empresarios, horarios, trabajadores, servicios, citas, clientes y recordatorios; restricciones e índices. | RF-01 a RF-07; RNF-04; REST-03 |
| **Motor de disponibilidad y asignación** | Cálculo de huecos libres, detección de solapamientos, cupo diario y elección automática de trabajador. | RF-02, RF-04, RF-05; RNF-01 |
| **Seguridad y acceso** | Autenticación del empresario, hash BCrypt y protección de los endpoints del panel. | RNF-04; RF-03, RF-06 |
| **Recordatorios** | Tarea programada que envía el aviso 24 h antes y registra el envío. | RF-07 |
| **Despliegue y operación** | Docker, servidor, PostgreSQL, variables de entorno, copias y monitorización. | REST-01; RNF-02 |
| **Pruebas y documentación** | Pruebas P-01 a P-13, auditoría WCAG, prueba de tiempo de respuesta, revisión de seguridad y memoria. | Verificación de RF-01 a RF-07 y RNF-01 a RNF-04; REST-02 |

**Relación entre las partes:** el cliente usa la página pública; el empresario usa el panel; ambos hablan con la API REST. La API aplica las reglas del motor de disponibilidad, comprueba la seguridad y guarda los datos en PostgreSQL. Los recordatorios se ejecutan como tarea programada del servidor. El despliegue y las pruebas son transversales a todas las partes.

## 4. Objetivos y alcance (CE 2d)

Los objetivos son los mismos **OBJ-01 a OBJ-06** de `01-analisis.md` (apartado 4). Aquí se resumen con la medida que los verifica.

| Objetivo | Cómo se mide |
|---|---|
| **OBJ-01** Controlar la disponibilidad del empresario | Se configuran al menos 5 franjas semanales y un límite diario; el sistema rechaza la cita que supera el límite (RF-01, RF-02; prueba P-01). |
| **OBJ-02** Gestionar las citas del negocio | El empresario crea, edita y cancela una cita y el calendario se actualiza (RF-03; prueba P-02). |
| **OBJ-03** Permitir la reserva online al cliente | Un cliente no autenticado reserva una hora libre y la cita aparece en el calendario del empresario (RF-04; prueba P-03). |
| **OBJ-04** Repartir las citas entre trabajadores | Un trabajador con el cupo diario lleno no aparece como disponible (RF-05; prueba P-04). |
| **OBJ-05** Consultar el historial de clientes | Al buscar un cliente por nombre o teléfono se muestran sus citas pasadas y los servicios prestados (RF-06; prueba P-05). |
| **OBJ-06** Reducir las ausencias sin aviso | Se genera un recordatorio 24 h antes de la cita y queda registro del envío (RF-07; prueba P-06). |

Los objetivos de calidad se miden aparte: RNF-01 con P-11, RNF-02 con P-12, RNF-03 con P-13 y RNF-04 con P-08.

| Entra en el proyecto | No entra (y por qué) |
|---|---|
| Calendario configurable: horarios, bloques, descansos, días no laborables y límite diario de citas (RF-01, RF-02). | **Varios negocios por cuenta.** La primera versión es para un empresario y su equipo; añadirlo complica el modelo de datos y la seguridad. |
| Gestión de citas desde el panel: crear, editar y cancelar (RF-03). | **Marketplace o red de profesionales.** El `00-documentoInicio.md` ya lo deja como evolución futura, fuera del alcance inicial. |
| Página pública de disponibilidad y reserva sin registro del cliente (RF-04). | **Cobro online o pasarela de pago.** No hace falta para reservar y añade obligaciones y riesgo técnico. |
| Asignación automática entre trabajadores y ocultación de cupos llenos (RF-05). | **App móvil nativa.** La web cubre el uso previsto; una app duplicaría el trabajo. |
| Historial de clientes y servicios (RF-06) y recordatorios 24 h antes (RF-07), en la fase F5. | **Recordatorios por SMS.** RF-07 admite correo o notificación; el SMS exige proveedor y coste, así que se pospone. |
| Despliegue con datos de ejemplo, sin datos personales reales (REST-01, REST-02). | **Integración con Google Calendar u Outlook.** Es útil, pero no es requisito y se puede añadir después. |
| Java 21, Spring Boot y PostgreSQL (REST-03). | **Facturación, nóminas y gestión fiscal.** Quedan fuera del problema que resuelve miCita. |
| | **Analítica avanzada y marketing.** No es imprescindible para la versión mínima. |
| | **Idiomas distintos del español.** No hay requisito; se deja para más adelante. |

## 5. Recursos (CE 2e)

El proyecto lo desarrolla **una sola persona**. Los recursos se agrupan en personales, materiales, software y servicios externos. Las cantidades son las mínimas para cubrir el alcance del apartado 4. El coste de cada recurso se detalla en el apartado 6.

### 5.1 Recursos personales

| Recurso | Tipo | Cantidad | Para qué parte |
|---|---|---:|---|
| Desarrollador (yo) | personal | 1 | Análisis, diseño, desarrollo, pruebas y despliegue. La dedicación es la del guion de trabajo (`01-analisis.md`, apartado 7). |
| Tutor del módulo | personal | 1 | Revisión y aprobación de las entregas. No es un recurso contratado. |

### 5.2 Recursos materiales

| Recurso | Tipo | Cantidad | Para qué parte |
|---|---|---:|---|
| Ordenador portátil | material | 1 | Desarrollo, compilación y pruebas locales del backend y de la base de datos. |
| Monitor externo | material | 1 | Trabajar con el IDE, el navegador y la base de datos a la vez. |
| Teléfono móvil | material | 1 | Comprobar la página pública de reserva en una pantalla pequeña. |
| Conexión a internet | material | 1 | Descargar dependencias, usar GitHub, desplegar y enviar correos. |
| Almacenamiento para copias | material | 1 | Guardar copias de la base de datos y de los documentos. |
| Espacio de trabajo (mesa y silla) | material | 1 | Uso continuado durante el desarrollo. |

El ordenador portátil, el monitor y el teléfono móvil ya son de mi propiedad: no suponen una compra nueva. Solo se valoran en el presupuesto si hay que reponerlos.

### 5.3 Recursos de software

Todo el software de desarrollo es libre o tiene versión gratuita; no se compra ninguna licencia.

| Recurso | Tipo | Cantidad | Para qué parte |
|---|---|---:|---|
| JDK 21 (OpenJDK) | software | 1 | Compilar y ejecutar el backend (REST-03). |
| Spring Boot | software | 1 | Framework del backend (REST-03). |
| PostgreSQL | software | 1 | Base de datos (REST-03). |
| Docker Desktop | software | 1 | Levantar PostgreSQL y reproducir el entorno. |
| Git y GitHub | software | 1 | Control de versiones y repositorio público. |
| IDE (IntelliJ IDEA Community o VS Code) | software | 1 | Edición y depuración del código. |
| Navegador web (Firefox o Chrome) | software | 1 | Probar la web y usar las herramientas de desarrollo. |
| axe DevTools | software | 1 | Auditoría de accesibilidad WCAG 2.1 AA (RNF-03). |

### 5.4 Servicios externos

| Recurso | Tipo | Cantidad | Para qué parte |
|---|---|---:|---|
| Hosting de la aplicación | servicio | 1 | Publicar el backend y la base de datos para que la web sea accesible (REST-01). |
| Dominio | servicio | 1 | Dirección pública de miCita. |
| Certificado TLS | servicio | 1 | Servir la web por HTTPS. Puede venir incluido en el hosting. |
| Servicio de correo (SMTP de Gmail) | servicio | 1 | Enviar los recordatorios de cita (RF-07). |

Se priorizan las capas gratuitas o de bajo coste. El hosting se decide en el presupuesto (apartado 6): **Render en plan de pago**, porque el plan gratuito no mantiene la base de datos ni permite enviar correo. Si un servicio deja de ser gratuito, se sustituye por otro equivalente antes de asumir el gasto.

## 6. Presupuesto (CE 2f)

Presupuesto para los **6 meses** que van de diciembre de 2026 a mayo de 2027 (hasta H3). Los precios son los publicados por cada proveedor el **2026-12-06**. Se mantienen en USD y se convierten a EUR con el tipo de referencia del BCE del **2026-12-04** (1 € = 1,0801 USD). No incluyen IVA ni tasas.

### 6.1 Supuestos

- **Personal:** el autor. No se factura; el coste de las horas no se incluye (ver nota final).
- **Equipo:** portátil, monitor y móvil ya disponibles; 0 €.
- **Software:** todo libre o gratuito; 0 €.
- **Hosting:** Render en plan de pago. El plan gratuito no sirve para la entrega: la base de datos caduca a los 30 días y los servicios gratuitos bloquean los puertos SMTP 465 y 587.
- **Correo:** Gmail por SMTP; límite de 500 destinatarios al día.
- **Dominio:** `.com` en Cloudflare Registrar.

### 6.2 Costes únicos

| Concepto | Cantidad | Precio por unidad | Total | Enlace del precio, fecha y estado |
|---|---|---:|---:|---|
| Dominio `.com` (1 año) | 1 año | $11,17 | $11,17 | [Cloudflare Registrar](https://pricing.registrar.cloudflare.com/) — 2026-12-06, `leído` (renovación al mismo precio) |
| Certificado TLS | 1 | $0,00 | $0,00 | [Render](https://render.com/pricing) — 2026-12-06, `leído` (incluido) |
| Equipo | 1 | $0,00 | $0,00 | no aplica (ya disponible) |
| Licencias de software | 1 | $0,00 | $0,00 | no aplica (software libre o gratuito) |
| **Total único** | | | **$11,17** | no aplica (≈ 10,34 €) |

### 6.3 Costes recurrentes

| Concepto | Cantidad | Precio por unidad | Total | Enlace del precio, fecha y estado |
|---|---|---:|---:|---|
| Servicio web (512 MB RAM) | 6 meses | $7,00/mes | $42,00 | [Render](https://render.com/pricing) — 2026-12-06, `leído` |
| PostgreSQL (256 MB RAM) | 6 meses | $6,00/mes | $36,00 | [Render](https://render.com/pricing) — 2026-12-06, `leído` |
| Correo (SMTP de Gmail) | 6 meses | $0,00 | $0,00 | [Gmail](https://support.google.com/mail/answer/22839) — 2026-12-06, `leído` |
| Ancho de banda (5 GB/mes incluidos) | 6 meses | $0,00 | $0,00 | [Render](https://render.com/pricing) — 2026-12-06, `leído` |
| **Total recurrente** | | **$13,00/mes** | **$78,00** | no aplica (≈ 72,22 €) |

### 6.4 Total

| Bloque | USD | EUR (≈) |
|---|---:|---:|
| Costes únicos | $11,17 | 10,34 € |
| Costes recurrentes (6 meses) | $78,00 | 72,22 € |
| **Subtotal** | **$89,17** | **82,56 €** |
| Contingencia (10 %) | $8,92 | 8,26 € |
| **Total** | **$98,09** | **90,82 €** |

La contingencia cubre subidas de precio, algún mes extra de hosting y un posible cambio de dominio.

### 6.5 Alternativas

| Opción | Coste/mes | 6 meses + dominio | Decisión |
|---|---:|---:|---|
| **Render pago** | $13,00 | $89,17 | **Elegida** |
| Fly.io con 512 MB | $9,39 | $67,51 | Más barata, pero requiere configurar máquinas y volúmenes a mano |
| Fly.io con 1 GB | $12,40 | $85,57 | Similar a Render y con más memoria; más compleja de operar |
| Render gratuito | $0,00 | $11,17 | Descartada: la base de datos caduca a los 30 días, no tiene copias y bloquea SMTP |
| Railway gratuito | $0,00 | $0,00 | Descartada: sin dominio propio y los servicios se duermen |

Se elige **Render de pago** por tres motivos: despliegue directo desde GitHub, PostgreSQL y TLS incluidos, y una configuración de correo que funciona en el plan de pago. Fly.io es la alternativa si se quiere bajar el coste; a cambio, hay que mantener máquinas, volúmenes y base de datos por separado.

### 6.6 Fuentes (acceso 2026-12-06, estado `leído`)

- [Render: precios](https://render.com/pricing) — 2026-12-06, `leído`
- [Render: límites del plan gratuito](https://render.com/docs/free) — 2026-12-06, `leído` (base de datos de 30 días y bloqueo de los puertos 465 y 587)
- [Render: copias y recuperación](https://render.com/docs/postgresql-backups) — 2026-12-06, `leído` (recuperación a un punto de los últimos 3 días en el plan Hobby)
- [Cloudflare Registrar: precios de dominios](https://pricing.registrar.cloudflare.com/) — 2026-12-06, `leído` (`.com`: $11,17)
- [Gmail: límites de envío](https://support.google.com/mail/answer/22839) — 2026-12-06, `leído` (500 destinatarios al día)
- [Fly.io: precios](https://fly.io/docs/about/pricing/) — 2026-12-06, `leído`
- [Railway: precios](https://railway.com/pricing) — 2026-12-06, `leído`
- [BCE: tipos de cambio de referencia](https://www.ecb.europa.eu/stats/eurofxref/eurofxref-daily.xml) — dato del 2026-12-04, consultado el 2026-12-06, `leído`

**Nota sobre el personal:** no se valoran las horas del autor porque no hay contratación. Si se valoraran, serían la partida mayor del presupuesto. Se puede añadir una estimación si el tutor la pide.

## 7. Financiación (CE 2g)

En esta fase miCita no es una empresa: no hay clientes, facturación ni empleados. La financiación se limita a cubrir el presupuesto del apartado 6 con **ahorro propio**, sin préstamos ni subvenciones.

**Dinero necesario para empezar:** $24,17 (≈ 22,38 €).

### 7.1 Cuánto dinero hace falta

| Momento | Concepto | USD | EUR (≈) |
|---|---|---:|---:|
| Arranque | Dominio `.com` + primer mes de Render | $24,17 | 22,38 € |
| Meses 2 a 6 | Hosting y PostgreSQL (5 × $13,00) | $65,00 | 60,18 € |
| **Total 6 meses** | | **$89,17** | **82,56 €** |
| Colchón (10 %) | Subidas de precio o un mes extra | $8,92 | 8,26 € |
| **Total a reservar** | | **$98,09** | **90,82 €** |

El desembolso inicial real es de **$24,17 (≈22,38 €)**. El resto se paga mes a mes. Se usa el tipo de cambio del BCE del 2026-12-04 (1 € = 1,0801 USD), igual que en el apartado 6.

### 7.2 De dónde sale

| Origen del dinero | Cantidad | Condiciones |
|---|---:|---|
| Ahorro propio | $98,09 reservados (≈ 90,82 €); $24,17 de desembolso inicial (≈ 22,38 €) | Sin préstamo, sin intereses y sin ingresos; se paga mes a mes |

- **Fuente única:** ahorro propio del autor.
- **Sin deuda:** no hay préstamo, tarjeta financiada ni inversor; nada que devolver ni intereses.
- **Sin ingresos:** al no haber empresa ni clientes reales, el proyecto no genera facturación con la que recuperar el gasto.

Si el proyecto se detuviera antes de mayo de 2027, solo se habría gastado lo correspondiente a los meses ya pagados. El dominio, en cambio, se paga por adelantado y no se reembolsa.

### 7.3 Continuidad

- A partir de junio de 2027, el coste se mantiene en **$13,00/mes (≈12,04 €)** mientras siga en Render.
- Antes de esa fecha se revisa: si no hay uso, se pasa a una capa gratuita o se apaga; si hay usuarios, se ajusta el plan.
- No se compromete gasto nuevo sin revisar antes el presupuesto.

### 7.4 Ayudas y subvenciones

Las ayudas están documentadas en el apartado 6 de `01-analisis.md` (consulta 2026-11-15): Kit Digital, Gijón Impulsa, Principado de Asturias, cámaras de comercio e ICO. Todas las convocatorias individuales estaban cerradas en esa fecha y el proyecto es un encargo simulado. Por eso **no se solicitan ni se usan como fuente de financiación**; quedan solo como referencia para una puesta en marcha real.

## 8. Documentación de diseño (CE 2h)

### 8.1 Contexto: quién usa el sistema y con qué se conecta

```mermaid
flowchart LR
    EMP["Empresario / autónomo"] -->|"configura horarios, servicios y citas"| APP["miCita"]
    CLI["Cliente"] -->|"consulta huecos y reserva"| APP
    APP -->|"envía recordatorios 24 h antes"| MAIL["SMTP de Gmail"]
    APP -->|"se ejecuta con su base de datos"| HOST["Render · Fráncfort"]
```

**Cómo leerlo:** El empresario y el cliente son los dos únicos usuarios. El empresario entra en el panel con cuenta; el cliente usa la página pública sin registrarse. Los trabajadores no son usuarios: son recursos que el empresario gestiona. En tiempo de ejecución, fuera de la aplicación solo hay dos servicios: Gmail para los recordatorios y Render, que aloja la aplicación y PostgreSQL (fuentes en el apartado 6.6). El dominio y el código se apoyan en Cloudflare y GitHub, pero no intervienen cuando alguien reserva. No hay pasarela de pago, SMS ni integración con calendarios externos, tal como se decidió en el apartado 4.

### 8.2 Partes de la aplicación, datos e interfaz

#### 8.2.1 Partes de la aplicación

```mermaid
flowchart TB
    subgraph NAV["Navegador"]
        PUB["Página pública de reserva"]
        PAN["Panel del empresario"]
    end

    subgraph SRV["Servidor Spring Boot"]
        API["API REST y validación"]
        AVAIL["Motor de disponibilidad y asignación"]
        AUTH["Seguridad y sesión"]
        JOB["Tarea programada de recordatorios"]
    end

    DB[("PostgreSQL")]
    MAIL["SMTP de Gmail"]

    PUB -->|"GET/POST /api"| API
    PAN -->|"GET/POST /api"| API
    API --> AVAIL
    API --> AUTH
    API --> DB
    AVAIL --> DB
    AUTH --> DB
    JOB --> DB
    JOB -->|"correo"| MAIL
```

**Cómo leerlo:** La parte cliente es HTML, CSS y JavaScript, y consume la API REST. La API valida los datos, aplica las reglas del motor de disponibilidad y guarda en PostgreSQL. La seguridad protege el panel; la página pública queda abierta solo a consulta y reserva. La tarea de recordatorios se ejecuta en el servidor y usa el correo de Gmail.

#### 8.2.2 Datos

```mermaid
erDiagram
    BUSINESS ||--|| OWNER : tiene
    BUSINESS ||--o{ WORKER : agrupa
    BUSINESS ||--o{ SERVICEOFFERING : ofrece
    BUSINESS ||--o{ CUSTOMER : registra
    BUSINESS ||--o{ APPOINTMENT : gestiona
    BUSINESS ||--o{ SCHEDULE : configura
    WORKER ||--o{ SCHEDULE : ajusta
    SCHEDULE ||--o{ TIMESLOT : contiene
    SCHEDULE ||--o{ BREAK : contiene
    SCHEDULE ||--o{ NONWORKINGDAY : excluye
    WORKER ||--o{ DAILYLIMIT : tiene
    CUSTOMER ||--o{ APPOINTMENT : reserva
    WORKER ||--o{ APPOINTMENT : atiende
    SERVICEOFFERING ||--o{ APPOINTMENT : tipo
    APPOINTMENT ||--o{ REMINDER : genera
```

**Cómo leerlo:** El negocio (`Business`) es la raíz: agrupa propietario, trabajadores, servicios, clientes y calendarios. De cada calendario cuelgan franjas, descansos y días no laborables; cada cita une cliente, trabajador y servicio, y puede generar recordatorios.

| Entidad (código) | Tabla | Campos principales |
|---|---|---|
| `Business` | `businesses` | `id`, `name`, `timezone` |
| `Owner` | `owners` | `id`, `business_id`, `name`, `email`, `password_hash` |
| `Worker` | `workers` | `id`, `business_id`, `name`, `active` |
| `ServiceOffering` | `service_offerings` | `id`, `business_id`, `name`, `duration_min`, `price_cents`, `active` |
| `Schedule` | `schedules` | `id`, `business_id`, `worker_id` (opcional) |
| `TimeSlot` | `time_slots` | `id`, `schedule_id`, `weekday`, `start_time`, `end_time` |
| `Break` | `breaks` | `id`, `schedule_id`, `weekday`, `start_time`, `end_time` |
| `NonWorkingDay` | `non_working_days` | `id`, `schedule_id`, `date`, `reason` |
| `DailyLimit` | `daily_limits` | `id`, `worker_id`, `max_appointments` |
| `Customer` | `customers` | `id`, `business_id`, `name`, `phone`, `email` |
| `Appointment` | `appointments` | `id`, `business_id`, `customer_id`, `worker_id`, `service_id`, `start_at`, `end_at`, `status` |
| `Reminder` | `reminders` | `id`, `appointment_id`, `scheduled_at`, `sent_at`, `status`, `error` |

El empresario puede tener además un registro en `workers` si también atiende citas, como dice el glosario de `01-analisis.md`.

Reglas que se aplican en la base de datos:

- `end_time > start_time` en franjas y descansos, y `end_at > start_at` en citas.
- Un trabajador no puede tener dos citas solapadas. Se impide con una restricción de exclusión de PostgreSQL sobre `worker_id` y el rango `[start_at, end_at)`, ignorando las citas canceladas.
- Los clientes, citas, servicios y calendarios pertenecen a un `business_id`; así se separan los datos de cada negocio.

#### 8.2.3 Interfaz

| Pantalla | Quién la usa | Qué se ve y qué se puede hacer | Requisitos |
|---|---|---|---|
| Página pública (`/`) | Cliente | Elegir servicio, ver huecos, escoger trabajador o «cualquiera» y reservar con nombre, teléfono y correo | RF-04, RF-05 |
| Acceso (`/login`) | Empresario | Iniciar sesión con correo y contraseña | RNF-04 |
| Calendario (`/panel`) | Empresario | Ver el día o la semana y crear, editar o cancelar citas | RF-03 |
| Horarios (`/panel/horarios`) | Empresario | Configurar franjas, descansos, días no laborables y cupo diario | RF-01, RF-02 |
| Negocio (`/panel/negocio`) | Empresario | Gestionar servicios y trabajadores | RF-01, RF-05 |
| Clientes (`/panel/clientes`) | Empresario | Buscar por nombre o teléfono y ver el historial | RF-06 |
| Recordatorios (`/panel/recordatorios`) | Empresario | Ver los avisos enviados y los errores | RF-07 |

```mermaid
flowchart LR
    PUB["Página pública /"] -->|"El cliente reserva"| CAL["Calendario /panel"]
    LOG["Acceso /login"] -->|"El empresario inicia sesión"| CAL
    CAL --> HOR["Horarios /panel/horarios"]
    CAL --> NEG["Negocio /panel/negocio"]
    CAL --> CLI["Clientes /panel/clientes"]
    CAL --> REC["Recordatorios /panel/recordatorios"]
```

**Cómo leerlo:** El cliente solo pasa por la página pública; al reservar, la cita aparece en el calendario del panel. El empresario entra por el acceso y desde el calendario llega a horarios, negocio, clientes y recordatorios. No hay más pantallas en el MVP.

La interfaz sigue WCAG 2.1 AA: etiquetas asociadas a los campos, navegación con teclado, foco visible, mensajes de error claros y contraste suficiente. Se comprueba con la auditoría P-13.

## 9. Calidad a controlar (CE 2i)

Los aspectos de calidad salen de los RNF del `01-analisis.md`. Cada uno tiene un umbral y una comprobación; si no se cumple, se corrige antes de la entrega.

### 9.1 Aspectos y umbrales

| Aspecto | Umbral | Cómo lo voy a medir |
|---|---|---|
| Rendimiento | `GET /api/availability` con promedio < 2 s en 10 consultas consecutivas | Prueba P-11 (RNF-01) |
| Disponibilidad | ≥ 99 % de uptime entre 08:00 y 20:00 durante una semana | Prueba P-12 (RNF-02) |
| Accesibilidad | 0 errores críticos con axe; WCAG 2.1 AA | Prueba P-13 (RNF-03) |
| Seguridad | Contraseñas con BCrypt y sal; secretos en variables de entorno, nunca en Git | P-08 y revisión del repositorio (RNF-04) |
| Integridad de la agenda | 0 solapamientos por trabajador; 0 citas fuera de horario o por encima del cupo | P-01 a P-04 y restricción de exclusión en PostgreSQL (RF-01 a RF-05) |
| Privacidad | Solo datos ficticios; ningún dato personal real en la base de datos ni en el repositorio | P-09 (REST-02) |
| Compatibilidad | Chrome, Firefox y Edge actuales; ancho mínimo de 360 px | Prueba manual en los tres navegadores (criterio de diseño) |
| Copias | Recuperación a un punto de los últimos 3 días (Render) y una restauración de prueba antes de H3 | Revisión manual (criterio de diseño) |
| Mantenibilidad | Compila y todas las pruebas pasan antes de cada entrega | Ejecución local y revisión del tutor (criterio de diseño) |

La recuperación de PostgreSQL la ofrece Render en bases de datos de pago: [Render: copias y recuperación](https://render.com/docs/postgresql-backups) — 2026-12-06, `leído`.

### 9.2 Cuándo se revisa

- En cada entrega (H2, MVP y H3) se repasa la tabla completa.
- P-01 a P-13 se ejecutan en la fase F5, como marca el guion del `01-analisis.md`.
- Las comprobaciones de seguridad y privacidad se repiten cada vez que cambia el modelo de datos o la configuración.

### 9.3 Fuera de alcance

No se plantean pruebas de carga con cientos de usuarios, auditoría de penetración ni alta disponibilidad en varias zonas. No son necesarias para el volumen previsto y quedan fuera del presupuesto y del plazo.
