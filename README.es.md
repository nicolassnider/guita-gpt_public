# GuitaGPT — Inteligencia Financiera Personal y Familiar con Privacidad como Prioridad

🇬🇧 *English version: [README.md](./README.md)*

[![.NET](https://img.shields.io/badge/.NET-10_ASP.NET_Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![Astro](https://img.shields.io/badge/Astro-7_Frontend-BC52EE?style=for-the-badge&logo=astro&logoColor=white)](https://astro.build/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Vector_Search-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Ollama](https://img.shields.io/badge/Ollama-Local_AI-000000?style=for-the-badge)](https://ollama.com/)
[![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

> **Una plataforma financiera con IA local y privacidad como prioridad**, diseñada para personas, parejas y hogares transfronterizos que organizan gastos multi-moneda (`MXN`, `ARS`, `USD`), preservan evidencia de recibos inmutable, computan analítica de backend 100% determinística y consultan sus finanzas en lenguaje natural usando **Ollama** local y **MongoDB Vector Search**.
>
> ℹ️ *Este repositorio público sirve como resumen de alto nivel del producto y como caso de estudio de portafolio. El código fuente completo de la aplicación, las especificaciones internas del dominio y los flujos de trabajo privados se mantienen en un repositorio privado.*

---

## 🎯 El Desafío

Administrar las finanzas personales y familiares reales a través de fronteras expone claras brechas en las herramientas tradicionales de presupuesto y en los asistentes de IA en la nube:

- **Fricción Transfronteriza y Multi-Moneda:** Vivir y trabajar en un país mientras se mantienen gastos compartidos del hogar y propiedades en otro (por ejemplo, gastos diarios en `MXN` junto a una propiedad en `ARS` y seguimiento de referencia en `USD`) rompe rápidamente las hojas de cálculo de una sola moneda y el manejo ingenuo de fechas UTC.
- **Requisitos de Privacidad Zero-Trust:** Los registros financieros, los recibos y los hábitos de gasto del hogar son profundamente sensibles: enviarlos a LLMs de terceros en la nube o entregar credenciales bancarias en vivo es un intercambio de privacidad inaceptable.
- **Matemática de IA Poco Confiable:** Permitir que un LLM sume transacciones, convierta monedas o edite automáticamente registros financieros invita a alucinaciones silenciosas. El análisis financiero requiere cómputo determinístico exacto combinado con supervisión humana.

---

## 💡 La Solución

**GuitaGPT** separa la contabilidad estrictamente determinística del razonamiento de IA local y privado, dentro de espacios de trabajo aislados y con permisos delimitados:

```mermaid
flowchart LR
    A["Entrada Manual, Vistas Previa de CSV\n& Recibos PDF (Bóveda SHA-256)"] --> B["Espacios de Trabajo Aislados\nPersonal · Hogar · Propiedad"]
    B --> C["Arquitectura Limpia .NET 10\nTotales Determinísticos y Paridad USD"]
    C --> D[("MongoDB + Vector Search\nContexto por Espacio y Auditoría")]
    D --> E["LLM Local de Ollama\nQ&A de Solo Lectura con Citas"]
    C --> F["UI Astro 7 + React 19\nAnalítica, Evidencia e Historial Privado de IA"]
    E --> F
```

---

## ✨ Capacidades y Aspectos Destacados

- **Aislamiento Estricto de Espacios de Trabajo (`Personal`, `Hogar`, `Propiedad`):** Mantén los gastos personales completamente privados mientras colaboras en presupuestos familiares compartidos o propiedades independientes en distintos países—cada uno con su propia zona horaria configurable (p. ej., `America/Mexico_City`, `America/Argentina/Buenos_Aires`) y roles por espacio `Owner` / `Member`.
- **Integridad Multi-Moneda (`MXN`, `ARS`, `USD`):** Cada gasto preserva su moneda original, su monto decimal exacto y su fecha de calendario (`DateOnly`) sin deriva UTC. La paridad opcional en `USD` funciona mediante un adaptador de tipos de cambio desacoplado (con soporte para una referencia `ARS` configurable por defecto, como MEP, más respaldo manual) que nunca transmite datos personales y siempre muestra la tasa aplicada, la fuente y la marca de tiempo.
- **Analítica 100% Determinística, IA Local de Solo Lectura:** Todos los totales, comparaciones de períodos, desgloses por categoría, ratios de cobertura de recibos y conversiones de moneda se computan determinísticamente en el backend `.NET 10`—nunca por el modelo de lenguaje. **Ollama** local solo recibe métricas verificadas del backend y registros filtrados por espacio para explicar, resumir y responder preguntas en lenguaje natural con citas explícitas de origen.
- **Evidencia e Ingesta con Humano en el Bucle:** Soporta entrada manual, importaciones determinísticas de `CSV` con vistas previas de mapeo de columnas, y recibos `PDF` archivados de forma inmutable por espacio de trabajo con hashes SHA-256. Ningún borrador extraído por IA se finaliza sin revisión humana explícita, y el borrado lógico mantiene los archivos originales intactos hasta una purga explícita por `Admin`.
- **Auditoría que Preserva la Privacidad y Degradación Elegante:** El contenido de las consultas de IA permanece estrictamente privado para su autor—even las cuentas `Admin` del sistema solo visualizan metadatos de auditoría (usuario, espacio, marca de tiempo, modelo, estado). Los chequeos de salud granulares (`api`, `mongodb`, `vectorSearch`, `ollama`, `exchangeRates`) muestran estados reales de las dependencias sin falsificar resultados, manteniendo las funciones determinísticas operativas incluso cuando Ollama o las APIs de FX están fuera de línea.

---

## 🛠️ Stack Tecnológico

- **Backend:** .NET 10 (ASP.NET Core), C#, Arquitectura Limpia, Patrón de Configuración Fuertemente Tipado (`IOptions<T>`)
- **Frontend:** Astro 7, React 19, TypeScript, pnpm
- **Base de Datos y Almacenamiento:** MongoDB (Almacén de Documentos + Búsqueda Vectorial), Almacenamiento Local de Evidencia Inmutable (SHA-256)
- **Motor de IA Local:** Ollama (Q&A en Lenguaje Natural 100% Local y Privado)
- **Prácticas de Ingeniería:** SOLID, Puertos y Adaptadores, Pruebas Automatizadas Desacopladas, GitFlow

---

## 🗺️ Madurez Arquitectónica y Hoja de Ruta

GuitaGPT se construye de forma iterativa bajo disciplina estricta de **Arquitectura Limpia** y **GitFlow**:

- **Hito 0 — Fundación Arquitectónica y Reglas de Negocio *(Completado)*:** Reglas de dominio finalizadas, límites de seguridad multi-espacio, fundación de API en `.NET 10` (`/api/v1/health`), interfaz navegable con Astro 7 + React 19, y testeabilidad desacoplada sin requerir Docker/Ollama locales durante el desarrollo central.
- **Plan de Entrega Iterativa v1.0:**
  1. **Identidad, Espacios de Trabajo y Permisos:** Autenticación local, RBAC de sistema/espacio, y aislamiento estricto entre espacios.
  2. **Libro Mayor Multi-Moneda y Evidencia Inmutable:** CRUD de gastos auditado, advertencias de duplicados no bloqueantes, y preservación local de archivos con SHA-256.
  3. **Ingesta Asistida de Documentos:** Vista previa/mapeo determinístico de `CSV` y extracción de borradores `PDF` revisada por humanos.
  4. **Paridad FX, KPIs Determinísticos y RAG Local:** Paridad `USD` desacoplada, analítica de períodos en backend, MongoDB Vector Search con alcance por espacio, y Q&A privado con Ollama con citas.

---

## 👤 Autor y Enlaces

- **Autor:** Nicolás Snider — *.NET Developer & Software Engineer*
- **Portafolio:** [nicolassnider.github.io](https://nicolassnider.github.io)
- **LinkedIn:** [linkedin.com/in/nicolassnider](https://www.linkedin.com/in/nicolassnider/)
- **GitHub:** [github.com/nicolassnider](https://github.com/nicolassnider)
