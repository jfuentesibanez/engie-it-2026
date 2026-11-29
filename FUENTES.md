# Fuentes · Taller IA ENGIE IT

Cifras reutilizadas del deck de CDP Roma (verificadas allí; ver `../cdp-roma-2026/FUENTES.md` para los matices).

- **Lo que más frena la IA** (49 / 43 / 42 / 26 / 4): Anthropic, "Working with AI", 23/11/2026. Menciones en 66 entrevistas en 58 empresas de EE. UU.; no representativo. https://www.anthropic.com/research/working-with-ai
- **Tres bufetes:** mismo estudio de Anthropic. Los resúmenes de la slide son míos.
- **+34 % / ≈0:** Brynjolfsson, Li y Raymond, NBER w31161 (2023), 5.179 agentes. La versión del QJE (2025) matiza el efecto en veteranos. https://www.nber.org/papers/w31161
- **75 % / 78 %:** Microsoft y LinkedIn, Work Trend Index 2024, 31.000 personas. https://news.microsoft.com/source/2024/05/08/microsoft-and-linkedin-release-the-2024-work-trend-index-on-the-state-of-ai-at-work/
- **Fábricas, 1900:** Paul David, "The Dynamo and the Computer", 1990. Foto: HAER, Library of Congress, dominio público.
- **Gráfica METR:** horizonte de tarea al 50 %, actualización del 20/11/2026. 40 h en noviembre de 2026; 200 h en julio de 2027 por extrapolación. Algunas cifras intermedias (GPT-4, Opus 4.5) citadas de memoria. https://metr.org/blog/2026-11-20-q4-2026-capability-update/
- **Ilustraciones** (`art-*.png`): generadas con IA para el deck de CDP.
- **Datos internos de ENGIE** (procesos, aplicación rediseñada, herramientas): de la tutoría con dirección de IT. No llevan cifras en pantalla.

## Context engineering y tokens
- **Precios por millón de tokens** (API de Anthropic, noviembre de 2026): Claude Fable 5.2 8 $ / 40 $; Claude Opus 5.5 4 $ / 20 $ (lectura de caché 0,20 $); Claude Sonnet 5.5 2 $ / 10 $; Claude Haiku 5.5 0,10 $ / 0,50 $ (entrada / salida). En la slide se redondea dólares ≈ euros.
- **Ejemplos de coste:** cálculo propio con esos precios (ver guion). Supuestos: 1 página ≈ 600 tokens; un agente de una hora ≈ 3 M tokens de entrada y 60.000 de salida.
- **Coste multiagente:** Augment Code (2026), 3–5× en pipelines de tres agentes; Anthropic Research (2026), 15× frente a un chat; UIUC (2026), hasta 220× según el patrón; caso real de 47.000 $ frente a 22.700 $ al mes. Tomado del deck de Serveo (4 de noviembre de 2026).
- **Tokens por idioma:** hasta un 60 % más en español que en inglés según el modelo (deck de Serveo).
- **Lotes:** la API por lotes cuesta la mitad.

## Agentes que actúan
- **Encuesta Salt Security** (octubre de 2026, más de 380 responsables): 86 % con algún agente, 17,5 % puede pararlo automáticamente, 12,5 % puede trazarlo todo.
- **Regla de dos de tres:** equipo de seguridad de IA de Meta (octubre de 2025), frente a la inyección de instrucciones.
- **Árbol de decisión, guardarraíles/harness, identidad y métricas por agente:** adaptados del deck de Serveo.
- **Context rot:** Chroma, "Context Rot: How Increasing Input Tokens Impacts LLM Performance" (2025), 18 modelos. Liu et al., "Lost in the Middle: How Language Models Use Long Contexts" (2023).
