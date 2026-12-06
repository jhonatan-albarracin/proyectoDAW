# 01b · Estado del arte (SOTA) de mi proyecto

> Solo se incluye información pública, con enlace y fecha de acceso.

## 1. Problema y preguntas de búsqueda (CE 1c)

**Problema:** Los trabajadores por cuenta propia y los pequeños empresarios de servicios gestionan sus citas y reservas de forma manual o dispersa (llamadas, WhatsApp, papel), lo que les quita tiempo de su actividad, genera solapamientos y ausencias sin aviso y dificulta poner límites a su disponibilidad.

| # | Pregunta | Dónde busqué | Fecha |
|---|---|---|---|
| P1 | ¿Qué soluciones existen para gestionar citas y reservas online y para qué tipo de negocio? | Webs y catálogos de software de reservas: Setmore, Square Appointments, SimplyBook.me, Eskedula, Booksy y Fresha (apartado 1.1 de `01-analisis.md`) | 2026-11-15 |
| P2 | ¿Qué modelos de precio utilizan esas soluciones y cómo ganan dinero? | Páginas de productos y planes de precios de las seis soluciones anteriores | 2026-11-15 |
| P3 | ¿Qué necesidades son más demandadas por el colectivo y con qué criterio se priorizan? | MITES (Estadística de autónomos, abril 2026), UPTA (informe del primer semestre de 2026 y estudio de racionalización de tiempos del autónomo, 2021) y experiencia directa (punto 4 de `00-documentoInicio.md`) | 2026-11-15 |
| P4 | ¿Qué alternativas no digitales se usan hoy y por qué no resuelven el problema? | Experiencia directa (casos familiares y observación del entorno) recogida en `00-documentoInicio.md` y en el apartado 3 de `01-analisis.md` | 2026-11-15 |
| P5 | ¿Existe mercado suficiente para una herramienta de gestión de citas? | Fortune Business Insights, informe *Appointment Scheduling Software Market* (fuente F4 de `01-analisis.md`) | 2026-11-15 |

## 2. Soluciones existentes (CE 1a, 1c, 2a)

| Solución | Para quién | Qué hace | Modelo de precio | Enlace y fecha de acceso | Estado (`leído` / `sin leer`) |
|---|---|---|---|---|---|
| **Setmore** | Autónomos y pequeñas empresas de servicios en general | Software de programación de citas online con página de reserva pública, recordatorios, pagos y sincronización de calendarios | Suscripción (freemium: plan gratuito y plan de pago) | [setmore.com](https://www.setmore.com/) · 2026-11-15 | `leído` |
| **Square Appointments** | Negocios de servicios que también cobran y gestionan TPV (multinacional) | Sistema de reservas todo en uno: agenda, disponibilidad del personal, pagos, recordatorios y TPV | Suscripción + comisión por transacción | [squareup.com/us/en/appointments](https://squareup.com/us/en/appointments) · 2026-11-15 | `leído` |
| **SimplyBook.me** | Negocios de servicios de todos los tamaños, incluidos servicios profesionales | Software de reservas online con página propia, widgets, notificaciones por WhatsApp/SMS/email e integraciones | Suscripción por niveles | [simplybook.me](https://simplybook.me/) · 2026-11-15 | `leído` |
| **Eskedula** | PYME española de belleza, bienestar, estética y fisioterapia | Gestión de reservas, agenda por profesional, clientes, TPV y facturación; sin marketplace ni comisión por reserva | Suscripción / licencia | [eskedula.es](https://www.eskedula.es/) · 2026-11-15 | `leído` |
| **Booksy** | Profesionales y negocios de belleza, bienestar y salud | Marketplace y software de reservas con perfil público, recordatorios, pagos y herramientas de captación de clientes | Suscripción + comisión por reserva | [booksy.com/biz](https://booksy.com/biz/en-us) · 2026-11-15 | `leído` |
| **Fresha** | Negocios de belleza y bienestar (salones, spas, barberías, masajes) | Software de reservas y pagos con calendario, recordatorios y marketplace para captar clientes | Comisión por transacción + suscripción premium | [fresha.com/for-business](https://www.fresha.com/for-business) · 2026-11-15 | `leído` |
| **Hoja de cálculo / agenda de papel** (alternativa no digital) | Autónomos y pequeños negocios que hoy gestionan las citas a mano | Anotar citas, horarios y reservas en papel o en una hoja de cálculo, sin página pública de reserva | Sin coste de software; el coste es el tiempo invertido | no aplica · 2026-11-15 (sin enlace: experiencia directa documentada en `00-documentoInicio.md`) | `leído` |

## 3. Modelos de negocio (CE 1d, 1e)

Las soluciones del apartado 2 combinan cinco patrones. La tabla los resume con la ventaja y el riesgo principal de cada uno.

| Patrón | Soluciones que lo usan | Ventaja | Riesgo |
|---|---|---|---|
| *Freemium*: plan gratuito y plan de pago | Setmore | Capta usuarios sin barrera de entrada y convierte una parte a pago | El usuario puede quedarse en el plan gratuito y el soporte sigue costando |
| Suscripción por niveles | SimplyBook.me | Ingreso recurrente y precio ajustado a las funciones que necesita cada negocio | Exige segmentar bien los planes para que el cliente vea valor en el salto |
| Suscripción + comisión por transacción | Square Appointments; Fresha | El ingreso crece con el volumen de pagos y se alinea con el uso | Penaliza al negocio que cobra mucho o trabaja con márgenes ajustados |
| Suscripción + comisión por reserva | Booksy | Monetiza la captación de clientes del marketplace | La comisión encarece las citas de bajo importe y puede expulsar al autónomo |
| Suscripción o licencia sin comisión por reserva | Eskedula | El negocio paga por la herramienta, no por cada cita; encaja con quien quiere controlar su agenda | Menos ingreso por cliente y dependencia de renovaciones |

**Lectura de los casos.** Setmore capta con un plan gratuito y cobra por el de pago. SimplyBook.me y Eskedula cobran una suscripción o licencia y no atan el ingreso al volumen de citas. Square Appointments, Booksy y Fresha añaden una comisión: ingresan más cuando el negocio cobra o capta clientes a través de la plataforma, pero trasladan parte del coste al autónomo. No se incluye el Business Model Canvas completo porque la guía lo marca como opcional y los datos públicos disponibles no permiten rellenar con rigor los nueve bloques de cada empresa.

**Modelo para miCita.** miCita es un encargo simulado y no genera ingresos, así que no se define un modelo de negocio real. Si se comercializara, el patrón más coherente con el hueco del apartado 5 sería una suscripción mensual con un plan gratuito limitado y sin comisión por reserva: el proyecto promete control del tiempo, no un marketplace, y cobrar por cada cita contradiría ese enfoque. No se fija un precio porque no hay un estudio de disposición a pagar.

## 4. Herramientas y tecnologías (CE 2a, 2b)

Se comparan las cuatro decisiones que más condicionan el proyecto con los mismos criterios: madurez, licencia, coste, curva de aprendizaje y encaje con el ciclo. La restricción REST-03 fija Java 21, Spring Boot y PostgreSQL; las alternativas se documentan para justificar la decisión, no para cambiarla.

| Decisión | Opción | Madurez | Licencia | Coste | Curva de aprendizaje | Encaje con el ciclo | Elegida |
|---|---|---|---|---|---|---|---|
| Base de datos | PostgreSQL | Alta; versión estable y documentación madura | PostgreSQL License (libre) | 0 € | Media | Alto: cumple REST-03 y el módulo de bases de datos | Sí |
| Base de datos | MySQL | Alta; versión estable | GPLv2 y licencia comercial | 0 € / según edición | Media | Alto, pero no es la opción fijada por REST-03 | No |
| Lenguaje | Java 21 | Alta; LTS y ecosistema amplio | GPLv2 con Classpath Exception | 0 € | Media | Alto: es el lenguaje del ciclo y de REST-03 | Sí |
| Lenguaje | Rust | Alta; estable y con buen rendimiento | MIT / Apache-2.0 | 0 € | Alta | Medio: no se ha trabajado en el ciclo y alarga el aprendizaje | No |
| Framework | Spring Boot | Alta; proyecto oficial de Spring | Apache 2.0 | 0 € | Media | Alto: REST, JPA y seguridad en el mismo ecosistema | Sí |
| Framework | Laravel Rust | Beta; pre-1.0 a 2026-12-06 | MIT | 0 € | Media-alta | Bajo: framework nuevo, fuera del ciclo y sin rodaje | No |
| Despliegue | Render | Alta; servicio gestionado | Servicio propietario | 13 $/mes (web + PostgreSQL) | Baja | Alto: PostgreSQL gestionado, región de Fráncfort y SMTP | Sí |
| Despliegue | Fly.io | Alta; servicio gestionado | Servicio propietario | 9,39 $/mes con 512 MB | Media | Medio: exige configurar máquinas, volúmenes y base de datos | No |
| Despliegue | Railway | Alta; servicio gestionado | Servicio propietario | 10,65 $/mes (plan Hobby) | Baja | Medio: buena experiencia, pero menos control del coste | No |

**Fuentes de la comparación:** documentación oficial de PostgreSQL, MySQL, Java/OpenJDK, Rust, Spring Boot, Laravel Rust, Render, Fly.io y Railway, y el tipo de cambio del BCE. Todas con fecha 2026-12-06 y estado `leído`; el detalle está en `02-diseno.md` §2 y §6.6.

**Decisión.** Se mantienen Java 21, Spring Boot y PostgreSQL por REST-03. Para el despliegue se elige Render de pago por el PostgreSQL gestionado, la región de Fráncfort y el SMTP operativo; Fly.io es la alternativa si se quiere reducir coste, a cambio de mantener máquinas y base de datos por separado. Las decisiones se registran en `02-diseno.md` §2 y §6.5; la carpeta `decisiones/` todavía no existe en este repositorio.

## 5. Hueco y diferenciación (CE 1e)

Las soluciones del apartado 2 resuelven bien la reserva online, pero son genéricas u operativas: optimizan la agenda, los pagos y la captación de clientes, y no ponen el énfasis en que el empresario **controle su propio tiempo** ni en el equilibrio vida-laboral. Incluso las que más se acercan (Eskedula, con reservas propias sin marketplace) van dirigidas a un negocio con TPV, facturación y equipo completo.

miCita se centra en un segmento más concreto: el autónomo solo o el pequeño negocio con poquito personal que quiere un calendario personalizable (bloques, descansos, días no laborables y límite diario de citas) y publicar **solo** los horarios que él elige. Añade además la asignación automática entre trabajadores que evita concentrar todas las citas en una sola persona y deja de mostrar como disponible a quien ya tiene el cupo lleno.

Hay que ser honesto: para un salón que necesite cobrar en el local, emitir facturas, gestionar bonos o captar clientes mediante un marketplace, soluciones como Fresha, Booksy o Eskedula son más completas y miCita no pretende sustituirlas. El hueco está en el empresario que prioriza la simplicidad y el control de su disponibilidad por encima de esas funciones.

## 6. Decisiones derivadas (CE 1e, 1f, 2b)

- **Tipo de proyecto elegido:** plataforma web miCita, planteada como encargo simulado y sin datos personales reales. Enlaza con el apartado 3 de [`01-analisis.md`](01-analisis.md).
- **Requisitos que salen del estudio:** el análisis de las soluciones del apartado 2 muestra que la página pública de reserva, los recordatorios y el historial son funciones habituales; miCita las recoge en RF-04, RF-07 y RF-06. El hueco propio —control de horarios, descansos, cupo diario y asignación entre trabajadores— se traduce en RF-01, RF-02, RF-03 y RF-05. Todos están en el apartado 4 de [`01-analisis.md`](01-analisis.md).
- **Decisiones técnicas:** PostgreSQL, Java 21 y Spring Boot (`02-diseno.md` §2.1-2.3), y Render de pago para el despliegue (`02-diseno.md` §6.5). La carpeta `decisiones/` no existe todavía; estas decisiones quedan registradas en el diseño hasta que se cree el bloque de H2.

## 7. Fuentes y calidad (CE 2a)

Se separan las fuentes de mercado y producto de las fuentes técnicas. Todas tienen enlace, fecha de acceso y una valoración de fiabilidad.

**Mercado y soluciones**

| # | Fuente (enlace) | Tipo | Fecha de acceso | Fiabilidad (alta / media / baja) y por qué |
|---|---|---|---|---|
| F1 | [Setmore](https://www.setmore.com/) | Página del fabricante | 2026-11-15 | Media-alta: fuente directa de funciones y precios, pero puede sesgar a favor del producto |
| F2 | [Square Appointments](https://squareup.com/us/en/appointments) | Página del fabricante | 2026-11-15 | Media-alta: información oficial del producto y su modelo |
| F3 | [SimplyBook.me](https://simplybook.me/) | Página del fabricante | 2026-11-15 | Media-alta: información oficial del producto y sus planes |
| F4 | [Eskedula](https://www.eskedula.es/) | Página del fabricante | 2026-11-15 | Media-alta: información oficial del producto y su modelo |
| F5 | [Booksy](https://booksy.com/biz/en-us) | Página del fabricante | 2026-11-15 | Media-alta: información oficial del producto y su modelo |
| F6 | [Fresha](https://www.fresha.com/for-business) | Página del fabricante | 2026-11-15 | Media-alta: información oficial del producto y su modelo |
| F7 | [MITES: estadística de autónomos, abril 2026](https://www.mites.gob.es/estadisticas/AUT/AUT_04_2026.pdf) | Dato oficial primario | 2026-11-19 | Alta: organismo público y dato de afiliación |
| F8 | [UPTA: evolución del trabajo autónomo, primer semestre de 2026](https://upta.es/upta-analiza-la-evolucion-del-trabajo-autonomo-en-espana-durante-el-primer-semestre-de-2026/) | Informe de asociación representativa | 2026-11-19 | Alta: organización del sector, con datos propios |

**Tecnología y despliegue**

| # | Fuente (enlace) | Tipo | Fecha de acceso | Fiabilidad (alta / media / baja) y por qué |
|---|---|---|---|---|
| F9 | [PostgreSQL: Range Types](https://www.postgresql.org/docs/current/rangetypes.html) | Documentación oficial | 2026-12-03 | Alta: documentación del propio motor |
| F10 | [MySQL 8.4: Constraints](https://dev.mysql.com/doc/refman/8.4/en/constraints.html) | Documentación oficial | 2026-12-03 | Alta: documentación del propio motor |
| F11 | [Rust: página oficial](https://www.rust-lang.org/) | Web oficial | 2026-12-06 | Alta para licencia y ecosistema; no para rendimiento comparado |
| F12 | [OpenJDK: repositorio y licencia](https://github.com/openjdk/jdk) | Repositorio oficial | 2026-12-06 | Alta: código y licencia del proyecto |
| F13 | [Spring Boot: página oficial](https://spring.io/projects/spring-boot) | Documentación oficial | 2026-12-06 | Alta: documentación del framework |
| F14 | [Laravel Rust: instalación](https://laravel.com/rust/docs/installation) | Documentación oficial | 2026-12-06 | Media: es beta y puede cambiar antes de 1.0 |
| F15 | [Render: precios](https://render.com/pricing) | Proveedor | 2026-12-06 | Alta para el precio publicado; cambia con frecuencia |
| F16 | [Fly.io: precios](https://fly.io/docs/about/pricing/) | Proveedor | 2026-12-06 | Alta para el precio publicado; cambia con frecuencia |
| F17 | [Railway: precios](https://railway.com/pricing) | Proveedor | 2026-12-06 | Alta para el precio publicado; cambia con frecuencia |
| F18 | [BCE: tipos de cambio de referencia](https://www.ecb.europa.eu/stats/eurofxref/eurofxref-daily.xml) | Banco central | 2026-12-06 | Alta: referencia oficial para convertir USD a EUR |

No se incluye el informe de Fortune Business Insights en esta tabla porque en el repositorio no hay un enlace directo verificable. Se cita en `01-analisis.md` como fuente de mercado, pero no se usa para justificar una decisión técnica.

## 8. Límites

- No hay datos públicos de ingresos, cuota de mercado ni número de clientes de Setmore, Square Appointments, SimplyBook.me, Eskedula, Booksy y Fresha. Por eso el apartado 3 compara patrones de negocio, no cuotas de mercado.
- Los precios de las soluciones cambian y algunas páginas no publican tarifa sin registro. No se comparan precios concretos entre competidores.
- El dato de mercado de Fortune Business Insights es una proyección privada y no se ha podido verificar con un enlace directo en el repositorio. Se usa solo como contexto en `01-analisis.md`.
- La experiencia directa (casos familiares) es una fuente subjetiva. Se complementa con MITES y UPTA, pero no sustituye un estudio de mercado.
- No se han hecho entrevistas a clientes reales ni pruebas de disposición a pagar.
- Las cifras de Render, Fly.io y Railway son precios publicados el 2026-12-06 y pueden cambiar. No hay una factura real.
- Las decisiones técnicas se han contrastado con documentación, no en producción. El rendimiento real se medirá en la fase F5.
- La carpeta `decisiones/` y `03-planificacion.md` están pendientes de H2.
- El proyecto es un encargo simulado: no hay empresa, facturación ni datos personales reales.

---

## Criterios de evaluación que alimenta este documento (texto literal)

- **1a)** Se han clasificado las empresas del sector por sus características organizativas y el tipo de producto o servicio que ofrecen.
- **1c)** Se han identificado las necesidades más demandadas a las empresas.
- **1d)** Se han valorado las oportunidades de negocio previsibles en el sector.
- **1e)** Se ha identificado el tipo de proyecto requerido para dar respuesta a las demandas previstas.
- **1f)** Se han determinado las características específicas requeridas al proyecto.
- **2a)** Se ha recopilado información relativa a los aspectos que van a ser tratados en el proyecto.
- **2b)** Se ha realizado el estudio de viabilidad técnica del mismo.

> El SOTA **no añade criterios de evaluación**: reúne en un solo sitio lo que 1a-1f y 2a-2b ya piden. La evaluación sigue las listas de cotejo de H1 y H2.
