# GuitaGPT — Inteligencia Financiera Personal y Familiar con Privacidad como Prioridad

🇬🇧 *English version: [README.md](./README.md)*

[![Release](https://img.shields.io/badge/Release-v0.1.0-245c43?style=for-the-badge)](#%EF%B8%8F-avance-actual-y-hoja-de-ruta)
[![.NET](https://img.shields.io/badge/.NET-10_ASP.NET_Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![Astro](https://img.shields.io/badge/Astro-7_Frontend-BC52EE?style=for-the-badge&logo=astro&logoColor=white)](https://astro.build/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Vector_Search-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Ollama](https://img.shields.io/badge/Ollama-Local_AI-000000?style=for-the-badge)](https://ollama.com/)
[![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

> **Una plataforma financiera con IA local y privacidad como prioridad**, pensada para personas, parejas y hogares transfronterizos que necesitan organizar gastos multi-moneda (`MXN`, `ARS`, `USD`), conservar comprobantes inmutables, obtener indicadores financieros 100% determinísticos y hacer preguntas en lenguaje natural usando **Ollama** local y **MongoDB Vector Search**—sin enviar nunca sus datos financieros a la nube.
>
> ℹ️ *Este repositorio público sirve como presentación de alto nivel del producto y caso de estudio de portafolio. El código fuente completo, las especificaciones internas y los flujos privados se mantienen en un repositorio privado.*

---

## 🎯 El Desafío

Administrar finanzas personales y familiares entre distintos países deja en evidencia las limitaciones de las apps tradicionales de presupuesto y de los asistentes de IA en la nube:

- **Fricción Transfronteriza y Multi-Moneda:** Vivir y trabajar en un país mientras se comparten gastos del hogar y se mantiene una propiedad en otro (por ejemplo, gastos cotidianos en `MXN`, una casa en `ARS` y referencia en `USD`) desborda rápidamente las hojas de cálculo de una sola moneda y el manejo ingenuo de fechas y husos horarios.
- **Privacidad sin Concesiones:** Los gastos, comprobantes y hábitos familiares son información altamente sensible: subirlos a servicios de IA en la nube o entregar credenciales bancarias en vivo es un costo de privacidad inaceptable.
- **La IA Debe Explicar, No Inventar Cuentas:** Dejar que un modelo de lenguaje sume importes, convierta divisas o modifique registros automáticamente abre la puerta a errores silenciosos. La claridad financiera exige cálculos exactos en el servidor acompañados de revisión humana.

---

## 💡 La Solución

**GuitaGPT** separa los cálculos financieros exactos del razonamiento asistido por IA local, dentro de espacios de trabajo aislados y protegidos por permisos:

```mermaid
flowchart LR
    A["Carga Manual, Vistas Previas CSV\ny Comprobantes PDF (Bóveda Inmutable)"] --> B["Espacios de Trabajo Aislados\nPersonal · Hogar · Propiedad"]
    B --> C["Plataforma .NET 10\nTotales Exactos y Paridad USD"]
    C --> D[("MongoDB + Vector Search\nContexto por Espacio y Auditoría")]
    D --> E["IA Local con Ollama\nConsultas de Solo Lectura con Citas"]
    C --> F["App Web Astro 7 + React 19\nEspacios, Gastos e Indicadores"]
    E --> F
```

---

## ✨ Capacidades y Aspectos Destacados

- **Aislamiento Estricto por Espacio (`Personal`, `Hogar`, `Propiedad`):** Mantén tus gastos personales completamente privados mientras compartes el presupuesto del hogar o administras propiedades en otro país—cada espacio con su propia zona horaria (por ejemplo, Ciudad de México o Buenos Aires), archivado lógico y roles `Owner` / `Member` con revocación inmediata de acceso.
- **Integridad Multi-Moneda (`MXN`, `ARS`, `USD`):** Cada gasto conserva su moneda original, su importe decimal exacto y su fecha calendario real sin corrimientos por zona horaria. La paridad de referencia en `USD` funciona mediante un proveedor desacoplado (con referencia `ARS` configurable por defecto como MEP y respaldo manual) que nunca envía datos personales y siempre transparenta tasa, fuente y fecha.
- **Cálculos 100% Determinísticos, IA Local de Solo Lectura:** Todos los totales, comparativas mensuales, desgloses por categoría, cobertura de comprobantes y conversiones los calcula el servidor—nunca la IA. **Ollama** local solo recibe métricas verificadas y registros del espacio activo para explicar tendencias y responder preguntas citando las fuentes exactas.
- **Comprobantes e Importaciones con Supervisión Humana:** Admite carga manual, vistas previas de importación `CSV` y archivo inmutable de comprobantes `PDF` por espacio con verificación de integridad. Ningún borrador sugerido por IA se confirma sin aprobación humana explícita, y el borrado lógico conserva intactos los archivos originales hasta una purga explícita de administración.
- **Auditoría Privada y Transparencia Operativa:** El contenido de las consultas de IA es estrictamente privado para su autor—incluso las cuentas de administración solo ven metadatos de auditoría (usuario, espacio, fecha, modelo y estado). El estado desglosado del sistema muestra la disponibilidad real de cada componente sin simular resultados, manteniendo operativas las funciones independientes incluso si Ollama o las cotizaciones no están disponibles.

---

## 🛠️ Tecnología en Resumen

- **Backend:** .NET 10 (ASP.NET Core), C#, Arquitectura Limpia, contratos HTTP y validaciones estandarizadas
- **Frontend:** Astro 7, React 19, TypeScript, pnpm
- **Datos y Evidencia:** MongoDB (Documentos + Búsqueda Vectorial), bóveda local de comprobantes inmutables
- **IA Local:** Ollama (consultas en lenguaje natural 100% locales y privadas)
- **Disciplina de Entrega:** Pruebas automatizadas desacopladas, prototipado interactivo de contratos y flujo GitFlow

---

## 🗺️ Avance Actual y Hoja de Ruta

GuitaGPT avanza en entregas incrementales y verificables bajo **GitFlow**:

- **Hito 0 — Alcance de Producto y Base Técnica *(Completado)*:** Reglas de negocio transfronterizas aprobadas, límites de privacidad multi-espacio, controles automáticos de calidad y base inicial web + API.
- **Release `v0.1.0` — Iteración 1: Personas, Espacios y Permisos *(Completado — núcleo en memoria)*:**
  - Inicio de sesión local individual con sesiones revocables y gestión de ciclo de vida de usuarios conservando la atribución histórica.
  - Gestión completa de espacios `Personal`, `Hogar` y `Propiedad` con zonas horarias configurables, archivado lógico, aislamiento estricto entre espacios y revocación inmediata de permisos.
  - Contrato de errores y validaciones consistente respaldado por una batería integral de pruebas automatizadas (sin requerir Docker ni servicios en la nube).
  - Interfaz web interactiva para iniciar sesión, cambiar de espacio activo, administrar miembros/usuarios y previsualizar las vistas de Gastos y Análisis mediante prototipos de contrato.
- **Próximas Iteraciones rumbo a `v1.0`:**
  - **Iteración 2 — Registro Multi-Moneda y Bóveda de Comprobantes *(Siguiente)*:** Gestión auditada de gastos, advertencias no bloqueantes de duplicados y guardado inmutable de archivos `.csv` y `.pdf`.
  - **Iteración 3 — Importación Asistida de Documentos:** Vistas previas determinísticas de `CSV` y extracción de borradores `PDF` sujeta a revisión humana.
  - **Iteración 4 — Cotizaciones, Indicadores Determinísticos e IA Local:** Paridad de referencia en `USD`, métricas mensuales en servidor, persistencia y búsqueda vectorial en MongoDB, y consultas privadas con Ollama con citas.

---

## 👤 Autor y Enlaces

- **Autor:** Nicolás Snider — *.NET Developer & Software Engineer*
- **Portafolio:** [nicolassnider.github.io](https://nicolassnider.github.io)
- **LinkedIn:** [linkedin.com/in/nicolassnider](https://www.linkedin.com/in/nicolassnider/)
- **GitHub:** [github.com/nicolassnider](https://github.com/nicolassnider)
