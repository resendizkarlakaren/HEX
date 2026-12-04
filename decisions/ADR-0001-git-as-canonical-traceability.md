# ADR-0001: Uso de Git como sistema principal de trazabilidad de HEX

- **ID:** ADR-0001
- **Estado:** Accepted
- **Fecha:** 2026-12-03
- **Decisores:** Equipo fundacional HEX
- **Relacionado con:** HEX Research Framework v0.1, especialmente secciones 10 y 12

## Contexto

HEX Research Framework v0.1 establece la Trazabilidad, la Transparencia y la Reproducibilidad como criterios de rigor. También define registros para conceptos, decisiones, fuentes, hipótesis, experimentos y preguntas de investigación.

Se necesita un sistema que permita reconstruir el origen, las modificaciones, las razones de cambio y el estado de madurez de cada propuesta, preservando las raíces filosóficas (Λ).

## Decisión

Adoptamos **Git, con repositorio remoto, como sistema canónico de trazabilidad documental, conceptual, metodológica y técnica de HEX**.

Git conserva la historia de cambios y conecta los registros mediante commits, referencias y versiones. No implica que todos los datos experimentales o materiales pesados deban almacenarse directamente en el repositorio.

### Implementación

| Ruta | Registro | Función |
|---|---|---|
| `concepts/` | CONCEPT-REGISTER | Definiciones, genealogía y evolución conceptual |
| `decisions/` | DECISION-LOG | ADRs y decisiones estructurales |
| `foundations/` | SOURCE-REGISTER / Λ | Fuentes, procedencia y fundamentos |
| `hypotheses/` | HYPOTHESES | Hipótesis y estados de evaluación |
| `experiments/` | EXPERIMENTS | Protocolos, ejecuciones y resultados |
| `questions/` | RESEARCH-QUESTIONS | Preguntas abiertas y delimitadas |

### Reglas obligatorias

1. Todo cambio sustantivo se realiza mediante commits con mensajes estructurados, basados en Conventional Commits y ampliados con contexto HEX cuando sea necesario.
2. Los cambios importantes de definición, método o arquitectura se registran como Architecture Decision Records en `decisions/`.
3. Cada concepto conserva metadatos de origen, tipo de conocimiento, nivel de madurez y grado de operacionalización.
4. La rama designada como referencia de publicación contiene estados estables y publicables. Su nombre y función deben documentarse explícitamente.
5. No se reescribe la historia de la rama de referencia mediante operaciones destructivas.
6. Se preserva el vínculo explícito con las fuentes de procedencia, incluidos *Secrets of Real Life*, *Collected Channels* y los materiales originales de HEX.
7. Los registros usan identificadores estables para enlazar conceptos, decisiones, fuentes, hipótesis, experimentos y preguntas.
8. Los datos que no puedan almacenarse razonablemente en Git deben tener identificadores persistentes o referencias verificables, metadatos de procedencia y mecanismos de integridad, como hashes criptográficos cuando corresponda.
9. La trazabilidad no implica publicación irrestricta. Los materiales restringidos deben preservar referencias y procedencia sin comprometer privacidad, consentimiento, derechos de autor o seguridad.

### Estados de madurez

Los registros podrán utilizar los siguientes estados, siempre acompañados de una justificación y un alcance:

- `exploratory` — intuición o formulación inicial;
- `proposed` — propuesta explícita;
- `formalized` — definición y relaciones precisadas;
- `operationalized` — criterios de observación o ejecución establecidos;
- `under_test` — en proceso de contrastación;
- `supported` — evidencia favorable bajo condiciones delimitadas;
- `challenged` — evidencia o argumentos relevantes en contra;
- `revised` — reformulado a partir de evaluación;
- `deprecated` — ya no recomendado para uso activo.

`Supported` no significa demostrado universalmente ni validado fuera del alcance declarado.

## Consecuencias

### Positivas
- Hace auditables las transformaciones desde las raíces filosóficas hasta las hipótesis y experimentos.
- Facilita crítica externa, colaboración y prácticas de ciencia abierta.
- Conserva contexto y versiones anteriores.
- Permite aplicar el principio **Explícito · Auditable · Evolutivo**.

### Costos
- Exige disciplina en commits, ADRs, metadatos y revisión.
- Requiere una curva de aprendizaje para nuevos colaboradores.
- Git no sustituye un repositorio especializado de datos cuando el volumen o las condiciones de acceso lo requieren.

## Alternativas consideradas

- Documentos sin versionado suficiente.
- Google Docs o Notion como registro canónico único.
- Wikis sin historial de cambios adecuado.

Pueden utilizarse como interfaces auxiliares, pero no sustituyen el historial canónico de Git.

## Referencias

- HEX Research Framework v0.1, secciones 10 y 12.
- Principio rector: Explícito · Auditable · Evolutivo.
- Criterios de Trazabilidad, Transparencia y Reproducibilidad.

## Nota de implementación

La rama `evolution/foundations-v0.1` es una rama de trabajo de esta iniciativa. La rama histórica `HEX` se conserva como referencia mientras no exista una decisión posterior que documente una transición. Este ADR no autoriza un merge ni un cambio de rama predeterminada.
