# 02 · Diseño de mi proyecto (RA2)

> **Plantilla.** Se entrega con **H2, el 21-ene-2027**. La rellenas en dos semanas: apartados **1 a 4** y el **contexto** del 8 (26-nov a 3-dic), y el resto (3 a 10-dic).
> Cómo se hace: guía **H2-A** del repositorio del curso. Borra los bloques «Guía» al rellenar.
> Tu repositorio es público: no escribas claves ni datos personales.

## 1. Información recopilada (CE 2a)

> **Guía.** Los temas que necesitas saber antes de diseñar. Cada tema, con **dos fuentes independientes** como mínimo.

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

> **Guía.** Compara **dos alternativas o más** y decide.

| Criterio | Alternativa A: PostgreSQL | Alternativa B: MySQL |
|---|---|---|
| ¿La sé usar o la veo en el ciclo? | Conocimiento básico, usada con Spring Boot; no es la que más hemos usado en el ciclo, pero puedo apoyarme en JPA/documentación. | Conocimiento básico, usada con Spring Boot; es la que más hemos usado en el ciclo. |
| Coste | Bajo. Motor open source, sin licencia; despliegue local con Docker o en servicios con capa gratuita/bajo coste. | Bajo. Edición Community open source; despliegue similar en local/Docker/hosting. |
| ¿Cubre mis requisitos? | Sí. Cubre modelo relacional, transacciones y JPA. Aporta tipos de rango y restricciones de exclusión, útiles para evitar solapamientos de citas a nivel de BD. | Sí para CRUD y transacciones con JPA. Para solapamientos de rangos, normalmente requiere lógica en aplicación o triggers; no tiene el mismo mecanismo nativo de exclusión por rangos. |
| Principal riesgo | Requiere conocer bien tipos de rango/índices si se usan; configuración inicial algo más exigente. | La regla de “no solapamiento” puede quedar más dependiente de la aplicación o de triggers, aumentando el riesgo de errores si no se implementa con cuidado. |

**Decisión y motivo:** Se elige **PostgreSQL** como base de datos de miCita. Aunque MySQL es la que más hemos usado en el ciclo, PostgreSQL encaja mejor con el dominio de citas por su soporte nativo de rangos y restricciones de exclusión, lo que ayuda a garantizar que no haya solapamientos. El conocimiento básico en ambas y el uso de JPA reducen el riesgo de cambio.

**Fuentes (2 independientes, acceso 2026-12-03, estado `sin leer` hasta que las compruebes):**
- [PostgreSQL Docs: Range Types](https://www.postgresql.org/docs/current/rangetypes.html) — 2026-12-03, `sin leer`
- [MySQL 8.4 Reference Manual: Constraints](https://dev.mysql.com/doc/refman/8.4/en/constraints.html) — 2026-12-03, `sin leer`

## 3. Partes del proyecto (CE 2c)

| Parte | Qué contiene | Requisitos que cubre |
|---|---|---|
| [RELLENAR] | | |

## 4. Objetivos y alcance (CE 2d)

| Objetivo | Cómo se mide |
|---|---|
| OBJ-01 [RELLENAR] | |

| Entra en el proyecto | No entra (y por qué) |
|---|---|
| [RELLENAR] | |

## 5. Recursos (CE 2e)

*Semana del 3-dic. Recursos materiales y personales, con cantidades.*

## 6. Presupuesto (CE 2f)

*Semana del 3-dic. Presupuesto desglosado y coherente con los recursos.*

## 7. Financiación (CE 2g)

*Semana del 3-dic. Cuánto dinero hace falta para empezar y de dónde sale.*

## 8. Documentación de diseño (CE 2h)

### 8.1 Contexto: quién usa el sistema y con qué se conecta

```mermaid
flowchart LR
    U["[Persona que lo usa]"] -->|"[qué hace]"| S["[Mi aplicación]"]
    S -->|"[para qué]"| E["[Servicio externo]"]
```

**Cómo leerlo:** [RELLENAR: 1 o 2 frases]

### 8.2 Partes de la aplicación, datos e interfaz

*Semana del 3-dic.*

## 9. Calidad a controlar (CE 2i)

*Semana del 3-dic. Aspectos de calidad (accesibilidad, rendimiento, seguridad...) con su umbral.*
