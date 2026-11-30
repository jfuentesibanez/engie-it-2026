# Fuentes · Taller IA ENGIE IT

Cifras reutilizadas del deck de CDP Roma (verificadas allí; ver `../cdp-roma-2026/FUENTES.md` para los matices).

- **Lo que más frena la IA** (49 / 43 / 42 / 26 / 4): Anthropic, "Working with AI", 23/11/2026. Menciones en 66 entrevistas en 58 empresas de EE. UU.; no representativo. https://www.anthropic.com/research/working-with-ai
- **Tres bufetes:** mismo estudio de Anthropic. Los resúmenes de la slide son míos.
- **+34 % / ≈0:** Brynjolfsson, Li y Raymond, NBER w31161 (2023), 5.179 agentes. La versión del QJE (2025) matiza el efecto en veteranos. https://www.nber.org/papers/w31161
- **75 % / 78 %:** Microsoft y LinkedIn, Work Trend Index 2024, 31.000 personas. https://news.microsoft.com/source/2024/05/08/microsoft-and-linkedin-release-the-2024-work-trend-index-on-the-state-of-ai-at-work/
- **Fábricas, 1900:** Paul David, "The Dynamo and the Computer", 1990. Foto: HAER, Library of Congress, dominio público.
- **Gráfica METR:** horizonte de tarea al 50 %, actualización del 20/11/2026. 40 h en noviembre de 2026; 200 h en julio de 2027 por extrapolación. Algunas cifras intermedias (GPT-4, Opus 4.5) citadas de memoria. https://metr.org/blog/2026-11-20-q4-2026-capability-update/
- **Perelman y Problemas del Milenio:** imágenes reutilizadas del deck de Roche Oftalmo (la infografía es de @eeanimation). Clay Mathematics Institute, https://www.claymath.org/millennium-problems/
- **cirg.org:** Cryptography Incident Review Group, visto el 30/11/2026: 21 miembros, comunicado 1 "aún no publicado". https://cirg.org/ · Prensa: https://thefactum.ai/articles/286c18db-9888-47ef-a04c-9622a2cac8d1 , https://chipdispatch.com/articles/21-cryptographers-form-incident-review-group-as-ai-factoring-rumors-spread . El rumor de un avance de criptoanálisis por IA no está verificado; no va en pantalla.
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
- **Context rot:** NoLiMa (Modarressi et al., Adobe, 2025, arXiv 2502.05167): a 32K, 10 de 12 modelos bajo el 50 % de su base; GPT-4o 99,3 % → 69,7 %. RULER (Hsieh et al., NVIDIA, 2024): la mitad de 17 modelos no rinde a 32K. Regla del 30–40 %: heurística de practicantes ("dumb zone", Dex Horthy). Chroma, "Context Rot: How Increasing Input Tokens Impacts LLM Performance" (2025), 18 modelos. Liu et al., "Lost in the Middle: How Language Models Use Long Contexts" (2023).

## IA en la sombra
- MIT NANDA, "The GenAI Divide: State of AI in Business 2025" (agosto de 2025): 40 % de empresas con licencia oficial; empleados de más del 90 % usan IA personal.
- Cyberhaven, 2026 AI Adoption & Risk Report: 39,7 % de los movimientos de datos hacia IA son sensibles; 32,3 % del uso de ChatGPT con cuentas personales.
- IBM y Ponemon, Cost of a Data Breach 2025: 20 % de brechas ligadas a IA en la sombra; +670.000 $ en empresas con mucha IA en la sombra; 97 % sin controles de acceso; 63 % sin política de IA.
- Gartner (2025): más del 40 % de empresas con incidentes por IA no autorizada en 2030; encuesta a 302 responsables, 69 %. Gartner (2023): 75 % de empleados creará tecnología fuera de IT en 2027, frente a 41 % en 2022.
- Agentes en la sombra y plan de 90 días: hilo de @thmslj ("AI Governance is plumbing", 7/11/2026), vía el second brain.

## Ingeniería (del second brain)
- NVIDIA AVO y ARC-AGI-3 (Claude Opus 5, 30 % → 100 %); LangChain en Terminal Bench 2.0 (puesto 30 → top 5); Wavestone AI Lab, 11 agentes y 7 piezas (2026).
- Alex Komoroske, "Bits and Bobs" (9/11/2026): tokens solo para lo sorprendente.
- Thomas Dullien, "An age of experimentation", BlueHat Asia 2026: 52 ejecuciones emparejadas para detectar un 1 %.
- "Un capataz, no una fábrica": nota del second brain sobre atención continua al software en producción (2026).

## Slides explicativas y errores
- Árbol de decisión, tres niveles de agente, cinco errores, cuatro fugas, siete palancas, gráfica por idioma, tres reglas del dato, seis problemas de flujos, dos de tres en Venn, guardarraíles y harness: adaptados del deck de Serveo (4 de noviembre de 2026). La gráfica de tokens por idioma viene de ese deck; su fuente original no está identificada (medir con textos reales).
- El piloto eterno: MIT NANDA, "The GenAI Divide" (agosto de 2025): 95 % sin retorno; 67 % de éxito comprando a especialistas frente a 33 % construyendo dentro.
- 22 días y 17 minutos; gobierno británico con 1.000 licencias de Copilot (72 % satisfechos, sin mejora medible): nota del second brain sobre rediseñar antes de automatizar (2026). Pendiente de contrastar con la fuente original.
- Paradoja de Jevons: W. S. Jevons, "The Coal Question" (1865).
- Anatomía de una llamada: cifras ilustrativas.
- Enjambres: Toby Ord, "Swarm scaling" (21/9/2026, editado 27/9/2026), https://www.tobyord.com/writing/swarm-scaling. λ ajustado con Claude Opus 5: BrowseComp 0,68 [0,63–0,76], SEC-Bench Pro 0,57 [0,52–0,61], Terminal-Bench 0,48 [0,40–0,57]. Los ejemplos de enjambres de 1.200 y 10.000 agentes del mismo texto vienen de prensa y no se usan.
