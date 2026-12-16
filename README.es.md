# GuitaGPT — Inteligencia Financiera Personal y Familiar con Privacidad como Prioridad

🇬🇧 *English version: [README.md](./README.md)*

[![Estado](https://img.shields.io/badge/Hito_1-C%C3%B3digo_v1_Completo-245c43?style=for-the-badge)](#avance-actual-y-hoja-de-ruta)
[![.NET](https://img.shields.io/badge/.NET-10_ASP.NET_Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![Astro](https://img.shields.io/badge/Astro-7_Frontend-BC52EE?style=for-the-badge&logo=astro&logoColor=white)](https://astro.build/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas_Vector_Search-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Ollama](https://img.shields.io/badge/Ollama-IA_Local-000000?style=for-the-badge)](https://ollama.com/)
[![Docker](https://img.shields.io/badge/Docker-Listo_para_Contenedor-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

> **Una plataforma financiera con IA local y privacidad como prioridad**, pensada para personas, parejas y hogares transfronterizos que necesitan organizar gastos multi-moneda (`MXN`, `ARS`, `USD`), conservar comprobantes inmutables `.csv`/`.pdf`, obtener indicadores financieros 100% determinísticos y hacer preguntas en lenguaje natural usando **Ollama** local y **MongoDB Vector Search**—sin enviar nunca sus datos financieros a servicios de IA en la nube.
>
> ℹ️ *Este repositorio público sirve como presentación de alto nivel del producto y caso de estudio de ingeniería. El código fuente completo, las especificaciones internas y los flujos privados se mantienen en un repositorio privado.*

---

## El Desafío

Administrar finanzas personales y familiares entre distintos países deja en evidencia las limitaciones de las apps tradicionales de presupuesto y de los asistentes de IA en la nube:

- **Fricción Transfronteriza y Multi-Moneda:** Vivir y trabajar en un país mientras se comparten gastos del hogar y se mantiene una propiedad en otro (por ejemplo, gastos cotidianos en `MXN`, una casa en `ARS` y referencia en `USD`) desborda rápidamente las hojas de cálculo de una sola moneda y el manejo ingenuo de fechas y husos horarios.
- **Privacidad sin Concesiones:** Los gastos, comprobantes y hábitos familiares son información altamente sensible: subirlos a servicios de IA en la nube o entregar credenciales bancarias en vivo es un costo de privacidad inaceptable.
- **La IA Debe Explicar, No Inventar Cuentas:** Dejar que un modelo de lenguaje sume importes, convierta divisas o modifique registros automáticamente abre la puerta a errores silenciosos. La claridad financiera exige cálculos exactos en el servidor acompañados de revisión humana.

---

## La Solución

**GuitaGPT** separa los cálculos financieros exactos del razonamiento asistido por IA local, dentro de espacios de trabajo aislados y protegidos por permisos:

```mermaid
flowchart LR
    A["Carga Manual, Vistas Previas CSV\ny Borradores PDF (Revisión Humana)"] --> B["Espacios de Trabajo Aislados\nPersonal · Hogar · Propiedad"]
    B --> C[".NET 10 Clean Architecture\nKPIs Exactos, Paridad USD y Salud"]
    C --> D[("MongoDB + $vectorSearch\nContexto por Espacio y Auditoría")]
    C --> V["Bóveda Local Inmutable\n.csv / .pdf + SHA-256"]
    D --> E["IA Local con Ollama\nConsultas de Solo Lectura con Citas"]
    C --> F["App Web Astro 7 + React 19\nTema Oscuro · Escritorio y Móvil"]
    E --> F
```

---

## Capacidades y Aspectos Destacados

- **Aislamiento Estricto por Espacio (`Personal`, `Hogar`, `Propiedad`):** Mantén tus gastos personales completamente privados mientras compartes el presupuesto del hogar o administras propiedades en otro país—cada espacio con su propia zona horaria IANA validada (por ejemplo, `America/Mexico_City`, `America/Argentina/Buenos_Aires`), archivado lógico y roles `Owner` / `Member` con revocación inmediata de acceso.
- **Integridad Multi-Moneda (`MXN`, `ARS`, `USD`):** Cada gasto conserva su moneda original, su importe decimal exacto y su fecha calendario real (`DateOnly`) sin corrimientos UTC. La paridad de referencia en `USD` funciona mediante un proveedor HTTP desacoplado (con referencias configurables como `ARS` MEP y `MXN` Spot, más respaldo manual persistido) que nunca envía datos personales y siempre transparenta tasa, referencia, fuente y fecha UTC.
- **Comprobantes e Importaciones con Supervisión Humana:** Admite carga manual, inspección y mapeo de columnas `CSV` (RFC-4180) y extracción determinística de borradores `PDF`, manteniendo siempre cada candidato en estado `PendingReview` hasta su edición y confirmación humana atómica. Los archivos `.csv`/`.pdf` originales se archivan de forma inmutable por espacio con hash SHA-256, borrado lógico seguro y purga física coordinada exclusiva de administración.
- **Cálculos 100% Determinísticos, IA Local de Solo Lectura:** Totales mensuales por moneda original, comparativas contra el mes anterior, desglose por categoría, gastos destacados, cobertura de comprobantes, resumen por persona (conservando la atribución histórica de usuarios desactivados) y paridad `USD` los calcula el servidor—nunca la IA. **Ollama** local solo explica métricas verificadas y registros pre-filtrados por espacio (`$vectorSearch` con degradación léxica segura), citando las fuentes exactas y aclarando su carácter de solo lectura.
- **Auditoría Privada y Transparencia Operativa:** El contenido de las consultas de IA es estrictamente privado para su autor—incluso las cuentas de administración solo ven metadatos de auditoría (`userId`, `spaceId`, `model`, `status`, `errorCode`, `createdAtUtc`). El estado de salud desglosado reporta la disponibilidad real de `api`, `mongodb`, `vectorSearch`, `ollama` y `exchangeRates` sin simular resultados.
- **Experiencia UX Oscura, Responsiva y Accesible:** Interfaz oscura con acentos lima flúor para acciones principales y cian puntual para indicadores de IA/datos, tarjetas apiladas en móvil para tablas de gastos, validación inline junto a cada campo, navegación por teclado con *skip-link*, soporte de movimiento reducido y colección completa de Mock Server de Postman para prototipado UX offline.

---

## Arquitectura y Disciplina de Ingeniería

- **Backend:** .NET 10 (ASP.NET Core Minimal APIs), C#, Clean Architecture (`Domain`, `Application`, `Infrastructure`, `Api`, `Tests`), CQRS ligero (`*Queries` / `*Commands`), mapeos explícitos y configuración tipada `*Settings` validada al inicio (`IOptions<T>` + `ValidateOnStart()`).
- **Frontend:** Astro 7, React 19, TypeScript, pnpm, componentes y hooks modulares por funcionalidad, configuración tipada centralizada y *error boundaries* en React.
- **Datos y Evidencia:** Driver oficial `MongoDB.Driver` con documentos y mapeos BSON explícitos, índices operativos al arranque, `$vectorSearch` de MongoDB Atlas Local pre-filtrado por `spaceId`, modo desacoplado en memoria para desarrollo/pruebas sin Docker, bóveda local inmutable con SHA-256 y guía operativa de respaldo/restauración conjunta con verificación SHA-256.
- **IA Local:** Integración exclusiva con Ollama local (`BaseUrl`, modelos de chat/embeddings y timeouts aislados en `OllamaSettings`), sin enviar jamás datos financieros a nubes externas.
- **Calidad y Entrega:** Compilación sin advertencias (`TreatWarningsAsErrors`, analizadores .NET, `dotnet format --verify-no-changes`), ESLint (`--max-warnings=0`), detección de código muerto con `knip`, compilación estática de Astro, **121 pruebas automatizadas desacopladas aprobadas** más pruebas en vivo separadas (`RequiresMongoDb`, `RequiresOllama`) y flujo **GitFlow**.

---

## Avance Actual y Hoja de Ruta

GuitaGPT avanza en entregas incrementales y verificables bajo **GitFlow**:

- **Hito 0 — Alcance de Producto y Base Técnica *(Completado)*:** Reglas de negocio transfronterizas aprobadas, límites de privacidad multi-espacio, estándares de código, controles automáticos de calidad y base inicial web + API.
- **Hito 1 — Primera Versión Funcional (`v1`) *(Código y Pruebas Desacopladas Completos — Pendiente Validación en Entorno Equipado)*:**
  - **Iteración 1 — Personas, Espacios y Permisos *(Completada)*:** Autenticación local PBKDF2-SHA256 con sesiones HTTP-only revocables, administración de usuarios conservando atribución histórica, espacios `Personal`/`Hogar`/`Propiedad` con zonas horarias IANA, archivado y revocación inmediata de membresía.
  - **Iteración 2 — Registro Multi-Moneda y Bóveda de Comprobantes *(Completada)*:** CRUD auditado y borrado lógico de gastos `MXN`/`ARS`/`USD`, advertencias no bloqueantes de duplicados, archivo inmutable `.csv`/`.pdf` con SHA-256 y purga física manual exclusiva de `Admin`.
  - **Iteración 3 — Importación Asistida de Documentos *(Completada)*:** Inspección de encabezados `CSV`, mapeo explícito y vista previa determinística, extracción de borradores `PDF` en `PendingReview` y confirmación humana atómica conservando trazabilidad obligatoria al comprobante original.
  - **Iteración 4 y Persistencia MongoDB v1 *(Completada en código y pruebas desacopladas)*:** Persistencia MongoDB v1 (`MongoDB.Driver` + mapeos BSON explícitos + índices + `$vectorSearch` con degradación léxica), cotizaciones HTTP configurables + respaldo manual, KPIs mensuales determinísticos, consultas con Ollama local y citas, historial privado por autor, auditoría `Admin` solo metadatos, `/api/v1/health/detailed` y runbook de respaldo/restauración conjunta.
  - **Refinamiento UX/UI y Prototipado de Contratos *(Completado)*:** UI oscura responsiva, tarjetas móviles para tablas, validación inline, endurecimiento de accesibilidad y suite de Mock Server de Postman (53 solicitudes / 180 ejemplos) cubriendo estados vacíos, degradados, `Member` y `Admin`.
  - **Verificación Final Pendiente Antes de Etiquetar `v1.0.0`:** Ejecutar las pruebas en vivo `RequiresMongoDb` (MongoDB Atlas Local + `$vectorSearch`) y `RequiresOllama` en un entorno equipado, verificar cotizaciones externas reales y realizar una restauración de prueba conjunta (MongoDB + evidencias) con validación SHA-256.
- **Hito 2 — Endurecimiento y Evolución *(Planificado — Post-v1)*:**
  - Recibos de sueldo (`PendingReview` con confirmación humana), ingresos, transferencias entre cuentas, gastos recurrentes, reembolsos, histórico multi-tasa `ARS`, conciliación completa de cuentas financieras y respaldos automatizados programados.

---

## Autor y Enlaces

- **Autor:** Nicolás Snider — *.NET Developer & Software Engineer*
- **Portafolio:** [nicolassnider.github.io](https://nicolassnider.github.io)
- **LinkedIn:** [linkedin.com/in/nicolassnider](https://www.linkedin.com/in/nicolassnider/)
- **GitHub:** [github.com/nicolassnider](https://github.com/nicolassnider)
