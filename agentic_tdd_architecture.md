# Agentic TDD y Arquitectura Limpia Asistida por IA

Este documento recopila la discusión sobre cómo evolucionar el uso de Model Context Protocol (MCP) como `cognitive-scaffold` para prevenir la degradación de la arquitectura de software causada por Agentes LLM.

## 1. El Problema: "God Objects" y el Desboque del Agente

Por su propia naturaleza (los mecanismos de atención en los transformadores), los LLMs prefieren tener todo el contexto visible en un solo bloque de texto. Si se le pide a un agente "haz un dashboard con filtros y cálculos estadísticos", el camino de menor resistencia para el modelo es agrupar la consulta a la base de datos, las matemáticas y el CSS en un único archivo (ej. `Dashboard.jsx`).

Esto resulta en la creación sistemática de **God Objects** (Objetos Todopoderosos) y un acoplamiento extremo (código espagueti), lo cual hace imposible aislar y probar la lógica de negocio.

## 2. El Concepto: "El Colador y Desacoplador"

Para prevenir el "desboque" de un agente, introducimos el MCP (`cognitive-scaffold`) como un **colador y desacoplador**. 

En lugar de pedirle al modelo que genere el archivo final directamente y esperar que funcione, se le obliga a separar la lógica compleja, evaluarla semánticamente en un entorno aislado (*sandbox*), y solo cuando pase la prueba, inyectarla en el código real.

### El Flujo de Trabajo Natural (Agentic TDD)

Esta metodología estructura lo que llamamos **TDD Autónomo (Test-Driven Development) para IA**:

1. **Segregación Forzada:** El agente analiza el *prompt* y separa las responsabilidades (ej. lógica estadística vs. renderizado de UI).
2. **Iteración en el Sandbox (El Colador):**
   * El agente escribe la pura lógica estadística (`stats_engine.js`).
   * La envía al entorno aislado del MCP (`execute_code`).
   * Valida semánticamente los resultados (`validate_output`).
   * Si falla, el agente se corrige a sí mismo iterativamente en el *sandbox*, sin contaminar ni ensuciar el repositorio real.
3. **Composición Final:** Solo cuando la lógica pura está validada semánticamente, el agente procede a crear la interfaz estética y simplemente **importa** la función validada.

## 3. División de Responsabilidades (Arquitectura vs Validación)

Aunque el *sandbox* garantiza que la lógica funcione, **no evita por sí solo** que el agente pegue esa lógica validada dentro del mismo archivo de la UI. La imposición de la arquitectura se divide en tres capas:

### A. El Motor y Laboratorio (El MCP)
Herramientas como `execute_code` o `validate_output` son agnósticas a la arquitectura del proyecto. Su única función es verificar y certificar que la lógica (matemática, algorítmica, transformación de datos) es correcta.

### B. El Arquitecto y Capataz (Skills y Prompts)
La obligación de separar archivos físicamente (ej. `/domain`, `/presentation`, `/infrastructure`) debe venir dictada por el entorno del agente. Aquí entran en juego las **Skills** (Habilidades personalizadas) o el **System Prompt**. Estas herramientas dictan reglas estrictas como:
* *"Extrae la lógica y pruébala en el MCP."*
* *"PROHIBIDO poner lógica de negocio en el componente UI."*
* *"Debes crear un archivo de dominio independiente."*

### C. El Corrector a Largo Plazo (Memoria Episódica)
El MCP aporta una capa adicional y poderosa: **La Memoria Episódica** (`store_episode` y `recall_similar`).
Si un agente comete el error de generar un *God Object*, el usuario lo corrige y este evento se guarda como un fracaso. En futuras iteraciones, el agente recuperará este episodio y se condicionará pre-emptivamente para desacoplar el código y usar Arquitectura Limpia *antes* de escribir una sola línea, sin necesidad de que el usuario lo recuerde en el *prompt*.

---
**Conclusión:** 
Las herramientas de validación semántica en un entorno aislado fuerzan un cambio de paradigma. Para que la IA sea útil en proyectos Fullstack, el código *debe* estar desacoplado. El uso de un MCP como "colador" convierte a la IA de un simple generador de código en un ingeniero de software que verifica sus propias hipótesis antes de fusionarlas.
