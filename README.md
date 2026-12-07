# Agente de Clasificación Arancelaria en México (LLM Wiki)

Sistema de gestión de conocimiento y asistente especializado en comercio exterior mexicano, construido bajo el patrón **LLM Wiki** para operar con **Claude Code** y **Obsidian**. 

El proyecto transforma fuentes normativas y técnicas crudas (publicaciones del DOF, fichas técnicas, criterios de la OMA, notas explicativas y legislación aduanera) en una base de conocimiento interconectada, auditada y libre de alucinaciones.

---

## Problema que resuelve

La clasificación arancelaria requiere cruzar múltiples capas normativas vigentes (LIGIE, TIGIE, NICO, Reglas Generales y Complementarias, Notas Legales y RRNA/NOM) con las características físicas y técnicas de cada mercancía. 

A diferencia de un enfoque tradicional de RAG que busca fragmentos aislados en cada consulta, este agente **compila y mantiene una wiki viva en Markdown**, garantizando trazabilidad estricta hacia fuentes oficiales y evitando determinaciones superficiales basadas únicamente en nombres comerciales.

---

## Arquitectura del Vault

El flujo de trabajo separa estrictamente la información original inmutable del conocimiento sintetizado por el agente:

```text
vault/
├── CLAUDE.md             # Reglas operativas, restricciones legales y flujos del agente
├── README.md             # Documentación del proyecto
├── raw/                  # Fuentes originales (solo lectura para el agente)
│   ├── articles/         # Artículos, criterios y comunicados (SNICE, SAT, SE)
│   ├── pdfs/             # Publicaciones del DOF, fichas técnicas y manuales
│   ├── transcripts/      # Transcripciones de consultas o capacitaciones
│   ├── notes/            # Notas técnicas y análisis preliminares
│   └── exports/          # Tablas arancelarias o catálogos estructurados
└── wiki/                 # Conocimiento derivado (gestionado exclusivamente por el agente)
    ├── INDEX.md          # Índice maestro y registro de gaps de conocimiento
    ├── LOG.md            # Bitácora cronológica de auditoría (formato ISO)
    ├── entities/         # Autoridades, leyes, tratados y dependencias (SAT, ANAM, TIGIE)
    ├── concepts/         # Reglas de interpretación, NICO, RRNA, NOM y criterios técnicos
    ├── sources/          # Resúmenes estructurados de cada documento en raw/
    └── summaries/        # Síntesis de consultas complejas y análisis comparativos
```

---

## Reglas de Dominio Implementadas

El archivo `CLAUDE.md` establece salvaguardas específicas para el marco aduanero mexicano:

* **Rigor técnico sobre nombre comercial:** Evalúa composición, función, principio de funcionamiento, grado de elaboración y presentación antes de sugerir una partida o subpartida.
* **Diferenciación de niveles:** Distingue explícitamente entre la fracción arancelaria de 8 dígitos y el Número de Identificación Comercial (NICO) de 2 dígitos.
* **Jerarquía de fuentes:** Prioriza publicaciones oficiales vigentes (DOF, SNICE, SAT, ANAM, Secretaría de Economía y OMA) y prohíbe extrapolar clasificaciones de otros países como vinculantes en México.
* **Separación normativa:** Distingue entre clasificación arancelaria, reglas de origen, aranceles preferenciales, impuestos (IGI/IGE) y Regulaciones y Restricciones No Arancelarias (RRNA/NOM).
* **Trazabilidad y cero invención:** Toda afirmación incluye backlinks (`[[slug]]`) a su fuente. Si faltan datos técnicos o vigencia verificable, el agente lo declara y solicita la información necesaria.

---

## Operaciones del Agente

El sistema opera mediante cuatro comandos principales dentro de Claude Code:

| Operación | Descripción | Ejemplo de uso |
| :--- | :--- | :--- |
| **`ingest`** | Procesa una fuente nueva de `raw/`, crea su resumen en `wiki/sources/`, actualiza entidades/conceptos y registra en `LOG.md`. | `"Ingesta el último archivo que agregué a raw/pdfs/"` |
| **`query`** | Responde consultas utilizando exclusivamente páginas verificadas de `wiki/`, citando fuentes y detectando vacíos de información. | `"¿Qué notas legales aplican para clasificar [producto]?"` |
| **`lint`** | Audita la integridad del grafo: fusiona entidades duplicadas, repara enlaces rotos, detecta páginas huérfanas y verifica vigencia. | `"Haz lint del wiki y actualiza el INDEX.md"` |
| **`bulk_ingest`** | Procesa por lotes todos los archivos pendientes en `raw/` en orden cronológico y ejecuta una auditoría al finalizar. | `"Ingesta todo lo nuevo en raw/"` |

---

## Requisitos e Instalación

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/tu-usuario/tu-repositorio.git
   cd tu-repositorio
   ```
2. **Herramientas necesarias:**
   * [Claude Code](https://claude.ai/code) instalado en terminal.
   * [Obsidian](https://obsidian.md) para explorar visualmente el grafo de conocimiento (*Graph View*) y los enlaces bidireccionales.
3. **Inicializar sesión:**
   Ejecuta `claude` en la raíz del proyecto. El agente leerá automáticamente `CLAUDE.md`, verificará el estado de `wiki/INDEX.md` y mostrará las últimas entradas de `wiki/LOG.md`.

---

## Créditos y Referencias

* **Arquitectura base:** Basado en el patrón *LLM Wiki* y adaptado a partir del manual *"Crea tu equipo de IA: Manual de uso LLM Wiki con CLAUDE.md"* diseñado por Jorge Bojorges (D3sconocidos) y adaptado por Emelyn Robot (Utel VanguardIA).
* **Especialización de dominio:** Reglas de clasificación arancelaria, estructura normativa mexicana y criterios operativos diseñados e implementados por **[Tu Nombre]**.