# GuitaGPT — Inteligencia Financiera Personal y Familiar con Privacidad como Prioridad

🇬🇧 *English version: [README.md](./README.md)*

[![Estado](https://img.shields.io/badge/Hito_2-Iteraciones_1--10_Completas-245c43?style=for-the-badge)](#avance-actual-y-hoja-de-ruta)
[![.NET](https://img.shields.io/badge/.NET-10_ASP.NET_Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![Astro](https://img.shields.io/badge/Astro-7_Frontend-BC52EE?style=for-the-badge&logo=astro&logoColor=white)](https://astro.build/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas_Vector_Search-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Ollama](https://img.shields.io/badge/Ollama-IA_Local-000000?style=for-the-badge)](https://ollama.com/)
[![Docker](https://img.shields.io/badge/Docker-Listo_para_Contenedor-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

> **Una plataforma financiera con IA local y privacidad como prioridad**, pensada para personas, parejas y hogares transfronterizos que necesitan organizar gastos, ingresos, cuentas, borradores recurrentes y reembolsos multi-moneda (`MXN`, `ARS`, `USD`), conservar bóvedas inmutables de comprobantes `.csv`/`.pdf` y recibos `.pdf`/`.jpg`/`.png`, exportar resúmenes JSON trazables para consulta profesional con conversiones históricas de cierre y consultar sus datos en lenguaje natural usando **Ollama** local y **MongoDB Vector Search**—sin enviar nunca información financiera sensible a servicios de IA en la nube.
>
> ℹ️ *Este repositorio público sirve como presentación de alto nivel del producto y caso de estudio de ingeniería. El código fuente completo, las especificaciones internas y los flujos privados se mantienen en un repositorio privado.*

---

## El Desafío

Administrar finanzas personales y familiares entre distintos países deja en evidencia las limitaciones de las apps tradicionales de presupuesto y de los asistentes de IA en la nube:

- **Fricción Transfronteriza y Multi-Moneda:** Vivir y trabajar en un país mientras se comparten gastos del hogar y se mantiene una propiedad en otro (por ejemplo, gastos cotidianos en `MXN`, una casa en `ARS` y referencia en `USD`) desborda rápidamente las hojas de cálculo de una sola moneda, el manejo ingenuo de husos horarios y las conversiones "a cotización actual" que reescriben silenciosamente el historial.
- **Privacidad sin Concesiones:** Los gastos, comprobantes, recibos de sueldo y hábitos familiares son información altamente sensible: subirlos a servicios de IA en la nube o entregar credenciales bancarias en vivo es un costo de privacidad inaceptable.
- **La IA Debe Explicar, No Inventar Cuentas:** Dejar que un modelo de lenguaje sume importes, convierta divisas o confirme borradores automáticamente abre la puerta a errores silenciosos. La claridad financiera exige cálculos exactos en el servidor acompañados de revisión humana obligatoria.

---

## La Solución

**GuitaGPT** separa los cálculos financieros exactos del razonamiento asistido por IA local, dentro de espacios de trabajo aislados y protegidos por permisos:

```mermaid
flowchart LR
    A["Carga Manual, Importación CSV/PDF,\nRecibos y Borradores Recurrentes"] --> B["Espacios de Trabajo Aislados\nPersonal · Hogar · Propiedad"]
    B --> C[".NET 10 Clean Architecture\nKPIs Exactos, Cierres FX y Reportes"]
    C --> D[("MongoDB + $vectorSearch\nContexto por Espacio y Auditoría")]
    C --> V["Bóveda Local Inmutable\nComprobantes y Recibos + SHA-256"]
    D --> E["IA Local con Ollama\nConsultas de Solo Lectura con Citas"]
    C --> F["App Web Astro 7 + React 19\nTema Oscuro · Escritorio y Móvil"]
    E --> F
    D --> G["Backups y Verificación Repetible\n7D / 4S / 3M + Validación SHA-256"]
    V --> G
```

---

## Capacidades y Aspectos Destacados

- **Aislamiento Estricto por Espacio (`Personal`, `Hogar`, `Propiedad`):** Mantén tus finanzas personales completamente privadas mientras compartes el presupuesto del hogar o administras propiedades en otro país—cada espacio con su propia zona horaria IANA validada (por ejemplo, `America/Mexico_City`, `America/Argentina/Buenos_Aires`), archivado lógico y roles `Owner` / `Member` con revocación inmediata de acceso.
- **Registro Multi-Moneda, Ingresos, Cuentas, Recurrentes y Reembolsos (`MXN`, `ARS`, `USD`):**
  - Cada movimiento conserva su moneda original, su importe decimal exacto (`Decimal128` en MongoDB) y su fecha calendario real (`DateOnly`) sin corrimientos UTC.
  - **Ingresos y Recibos de Sueldo:** Registra bruto y deducciones/retenciones por separado con cálculo determinístico del neto (sin doble contabilización), junto con una bóveda inmutable de recibos `.pdf`/`.jpg`/`.png` y borradores `PendingReview` revisados por humanos.
  - **Cuentas Financieras y Transferencias en Igual Moneda:** Catálogo por espacio (`Bank`, `DebitCard`, `CreditCard`, `DigitalWallet`, `Cash`, `Other`) sin saldos sintéticos, transferencias internas estrictamente dentro del mismo espacio y misma moneda (nunca contadas como ingreso o gasto) y vínculo opcional desde gastos e ingresos.
  - **Gastos Recurrentes y Reembolsos Vinculados:** Plantillas `Weekly`/`Biweekly`/`Monthly`/`Yearly` con ajuste determinístico de fin de mes y generación manual idempotente de borradores `PendingReview` (nunca confirmados automáticamente); reembolsos parciales y múltiples vinculados al gasto confirmado original con tope en el bruto, nunca contados como ingreso y presentados por separado como **Bruto**, **Reembolsado** y **Gasto neto**.
- **Historial de Cierres de Cotizaciones y Conversiones Explícitas:** Conserva el historial separando la **fecha efectiva del cierre** (`EffectiveDate`) de la fecha/hora UTC de obtención o carga (`FetchedAtUtc`), indexado por `(currency, normalizedReference, effectiveDate DESC, asOfUtc DESC)`. Aplica el cierre más reciente con `EffectiveDate <= fecha efectiva del movimiento` (`Expense.Date`, `Income.ReceivedDate`, `Refund.Date`—nunca fecha de carga o edición), retrocede determinísticamente en fines de semana o feriados sin cambiar silenciosamente de referencia (`MEP`, `Oficial`, `CCL`) y conserva el importe original con motivo explícito cuando falta un cierre previo.
- **Resumen para Consulta Profesional y Consolidación Multi-Espacio Explícita:** Genera reportes JSON 100% determinísticos (`POST /api/v1/reports/professional-summary`) con selección explícita de espacios, autorización individual por espacio (`403` sin fuga parcial), consolidación opcional `consolidated` (exige ≥2 espacios distintos conservando monedas separadas), conversión histórica opcional a `USD` con metadatos completos por movimiento, ratios de cobertura en `null` cuando no hay registros (`N/A` en UI para evitar ambigüedad con `0%`), `inclusionRules` autocontenido, `PendingReview` aislado, catálogo `SHA-256`, inspector/descarga JSON exacta y aviso obligatorio de no asesoramiento.
- **Cálculos 100% Determinísticos, IA Local de Solo Lectura y Auditoría Privada:** Los KPIs mensuales siempre se calculan en el servidor. **Ollama** local solo explica métricas verificadas y registros pre-filtrados por espacio (`$vectorSearch` con degradación léxica segura) citando sus fuentes. El historial de IA es estrictamente privado para su autor: incluso `Admin` solo accede a metadatos técnicos sin contenido.
- **Observabilidad Nativa y Respaldos Operativos Repetibles:** Logging estructurado nativo de .NET (correlación `X-Trace-Id`, archivo rotativo NDJSON opcional y solo metadatos) más scripts PowerShell versionados (`backup.ps1` con retención `7D / 4S / 3M` y `restore-check.ps1` con restauración en base temporal y validación `SHA-256` de evidencias y recibos).

---

## Arquitectura y Disciplina de Ingeniería

- **Backend:** .NET 10 (ASP.NET Core Minimal APIs), C#, Clean Architecture (`Domain`, `Application`, `Infrastructure`, `Api`, `Tests`), CQRS ligero (`*Queries` / `*Commands`), mapeos explícitos, configuración tipada `*Settings` validada al inicio (`IOptions<T>` + `ValidateOnStart()`) y logging estructurado nativo (`StructuredLoggingSettings`).
- **Frontend:** Astro 7, React 19, TypeScript, pnpm, interfaz oscura con acentos lima flúor para acciones primarias y cian para indicadores de IA/datos, componentes y hooks modulares por funcionalidad, tarjetas responsivas móviles, validación inline, accesibilidad reforzada y *error boundaries* en React.
- **Datos y Evidencia:** Driver oficial `MongoDB.Driver` con documentos y mapeos BSON explícitos, índices operativos al arranque, `$vectorSearch` de MongoDB Atlas Local pre-filtrado por `spaceId`, modo desacoplado en memoria para desarrollo/pruebas sin Docker, bóveda local inmutable con SHA-256 y scripts operativos de backup/verificación repetible (`scripts/backup/`).
- **IA Local:** Integración exclusiva con Ollama local (`BaseUrl`, modelos de chat/embeddings y timeouts aislados en `OllamaSettings`), sin enviar jamás datos financieros a nubes externas.
- **Calidad y Entrega:** Compilación sin advertencias (`TreatWarningsAsErrors`, analizadores .NET, reglas de estilo Roslyn en `backend/.editorconfig` y `.githooks/pre-commit`, `dotnet format --verify-no-changes`), ESLint (`--max-warnings=0`), detección de código muerto con `knip`, compilación estática de Astro, **144 pruebas automatizadas desacopladas aprobadas** más pruebas en vivo separadas (`RequiresMongoDb`, `RequiresOllama`), suite de Mock Server de Postman (**13 carpetas / 68 solicitudes / 243 ejemplos**) y flujo **GitFlow**.

---

## Avance Actual y Hoja de Ruta

GuitaGPT avanza en entregas incrementales y verificables bajo **GitFlow**:

- **Hito 0 — Alcance de Producto y Base Técnica *(Completado)*:** Reglas de negocio transfronterizas aprobadas, límites de privacidad multi-espacio, estándares de código, controles automáticos de calidad y base inicial web + API.
- **Hito 1 — Primera Versión Funcional (`v1`, Iteraciones 1–4) *(Código y Pruebas Desacopladas Completos — Pendiente Validación en Entorno Equipado)*:**
  - **Iteración 1 — Personas, Espacios y Permisos:** Autenticación local PBKDF2-SHA256 con sesiones HTTP-only revocables, administración de usuarios conservando atribución, espacios `Personal`/`Hogar`/`Propiedad` con zonas horarias IANA, archivado y revocación inmediata de membresía.
  - **Iteración 2 — Registro Multi-Moneda y Bóveda de Comprobantes:** CRUD auditado/borrado lógico de gastos `MXN`/`ARS`/`USD`, advertencias no bloqueantes de duplicados, archivo inmutable `.csv`/`.pdf` con SHA-256 y purga física manual exclusiva de `Admin`.
  - **Iteración 3 — Importación Asistida de Documentos:** Inspección de encabezados `CSV`, mapeo explícito y vista previa determinística, extracción de borradores `PDF` en `PendingReview` y confirmación humana atómica conservando trazabilidad al comprobante original.
  - **Iteración 4 y Persistencia MongoDB v1:** Persistencia completa con `MongoDB.Driver` (mapeos BSON, índices, `$vectorSearch` con degradación léxica), cotizaciones HTTP configurables + respaldo manual, KPIs mensuales determinísticos, consultas con Ollama local y citas, historial privado, auditoría `Admin` solo metadatos, `/api/v1/health/detailed` y runbook de respaldo/restauración conjunta.
- **Hito 2 — Evolución para Consultas Profesionales y Operación (Iteraciones 5–10) *(Código, Scripts y Pruebas Desacopladas Completos)*:**
  - **Iteración 5 — Ingresos y Recibos de Sueldo:** Ingresos multi-moneda (bruto + deducciones separadas → neto determinístico), bóveda inmutable `.pdf`/`.jpg`/`.png` con SHA-256 y borradores `PendingReview` con confirmación humana.
  - **Iteración 6 y Observabilidad — Resumen para Consulta Profesional y Logging Estructurado Nativo:** Reporte JSON determinístico por período y espacios explícitos autorizados, `PendingReview` aislado (`AllActiveInSelectedSpaces`), inspector/descarga JSON exacto y logging estructurado nativo de .NET con `X-Trace-Id`.
  - **Iteración 7 — Cuentas Financieras y Transferencias en Igual Moneda:** Catálogo por espacio con moneda inmutable y sin saldos sintéticos, transferencias internas en igual moneda sin doble contabilización y vínculo opcional desde gastos e ingresos.
  - **Iteración 8 — Gastos Recurrentes y Reembolsos Vinculados:** Plantillas (`Weekly`/`Biweekly`/`Monthly`/`Yearly`), generación mensual idempotente de borradores `PendingReview`, reembolsos parciales/múltiples con tope en el gasto bruto y desglose explícito **Bruto / Reembolsado / Neto**.
  - **Iteración 9 — Historial de Cierres de Cotizaciones y Conversiones Explícitas:** Historial de cierres (`EffectiveDate` separado de `FetchedAtUtc`) con índice MongoDB, resolución determinística `EffectiveDate <= fecha efectiva` (retroceso en fines de semana/feriados, referencias explícitas, desempate y redondeo `AwayFromZero`) y conversión opt-in trazable en el resumen profesional.
  - **Iteración 10 — Consolidación Multi-Espacio Explícita y Respaldos Automatizados:** Opción `consolidated` (≥2 espacios distintos, autorización estricta `403` sin fuga parcial, ratios de cobertura `null` sin movimientos, `inclusionRules` autocontenido) más scripts PowerShell operativos (`backup.ps1` con retención `7D / 4S / 3M` y `restore-check.ps1` con verificación repetible de restauración e integridad `SHA-256`).
- **Verificación Final Pendiente Antes de Etiquetar `v1.0.0`:** Ejecutar en un entorno equipado las pruebas en vivo `RequiresMongoDb` (MongoDB Atlas Local + `$vectorSearch`) y `RequiresOllama`, verificar cotizaciones HTTP externas reales y ejecutar de punta a punta `backup.ps1` + `restore-check.ps1` contra una instancia real de MongoDB.

---

## Autor y Enlaces

- **Autor:** Nicolás Snider — *.NET Developer & Software Engineer*
- **Portafolio:** [nicolassnider.github.io](https://nicolassnider.github.io)
- **LinkedIn:** [linkedin.com/in/nicolassnider](https://www.linkedin.com/in/nicolassnider/)
- **GitHub:** [github.com/nicolassnider](https://github.com/nicolassnider)
