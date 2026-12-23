## 2026-12-14 — Estrategia de recuperación (RAG)

Revisión del código v3.1 (mayo 2026) y de lo que funciona en RAG a finales de 2026. **Nada decidido todavía**: es una propuesta para cuando se retome el proyecto.

### Punto de partida (lo que ya hay)
- BGE-M3 denso con 3 vectores por chunk (texto, resumen, preguntas) + RRF + filtros por ordenanza.
- Cabecera de contexto antepuesta a cada chunk (versión ligera del «contextual retrieval» de Anthropic).
- Wiki por artículo: ~290 fichas (PXOM 177, NHV 22, CTE 93), ~220.000 palabras.
- Catastro + PostGIS: refcat → zona → parámetros.
- LLM: Groq (llama-3.3-70b).

### Huecos detectados
1. **Sin búsqueda léxica.** Códigos («U3.2»), números de artículo y cifras se escapan a la búsqueda densa.
2. **Reranker apagado por defecto** (`USE_RERANKER=false`), probablemente por RAM en Railway.
3. **Sin banco de preguntas con respuesta conocida**: no se puede medir si un cambio mejora.
4. **Las «Notas de interpretación» de la wiki son generadas por IA** y conviven con el texto oficial.
5. **Oracle Free Tier recortado** (jul-ago 2026): Ampere A1 pasa de 4 OCPU / 24 GB a **2 OCPU / 12 GB**.

### Propuesta: recuperación por capas, guiada por la parcela
1. **Ruta estructurada primero, sin IA.** Parcela → Catastro → zona → parámetros desde tabla (`pxom_vigo_params.json`, bloque 3). Las cifras salen de la tabla; el LLM solo explica y cita el artículo.
2. **Con la ordenanza conocida, artículos enteros.** Una ordenanza cabe en el contexto: se pasan sus artículos completos en vez de un top-k de chunks.
3. **Pregunta libre: híbrida + reranker.**
   - Añadir el vector disperso de BGE-M3 (mismo modelo, sin modelos nuevos) como named vector en Qdrant.
   - Fusionar con la Query API (prefetch denso + prefetch disperso, RRF).
   - Activar `bge-reranker-v2-m3`.
   - Devolver el artículo entero, no el chunk.
4. **Seguir remisiones.** Si un artículo cita otro, traerlo también (ya hay referencias extraídas: `dev/analizar_referencias.py`). Hace de «grafo» sin GraphRAG.
5. **Más adelante, solo si el banco lo pide: búsqueda agéntica.** Herramientas `consultar_parcela`, `buscar_normativa`, `leer_articulo` y que el modelo decida. La wiki por artículo ya sirve de base.

### Antes de tocar nada
- **Banco de 30-50 preguntas reales** con el artículo correcto apuntado. Medida: ¿aparece en el top-5? (recall@5).
- La evidencia en legal es mixta (en unos estudios la híbrida gana con claridad; en otros, RRF no aporta o empeora un poco). Solo el banco dirá qué funciona con el PXOM.

### Lo que no se haría
- **GraphRAG** (tampoco GraphRAG Zero de Microsoft, que solo está en Azure / Foundry IQ): corpus pequeño, las remisiones dan el grafo gratis.
- Reentrenar embeddings, cambiar de base vectorial o meter un framework nuevo.
- Usar las notas generadas por IA como fuente de la respuesta: sirven para encontrar el artículo; la cita es siempre el texto oficial.

### Orden propuesto
1. Banco de 30 preguntas y medida base.
2. Híbrida (disperso de BGE-M3) + reranker.
3. Ruta por parcela: artículos enteros + tabla de parámetros.
4. Remisiones.
5. Agéntico, solo si el banco sigue fallando.

### Decisión pendiente que condiciona todo
- **Revisión PXOM 2025** (ver «PXOM 2025 — revisión descargada»): ¿sustituye a la versión actual o va en paralelo con un campo `version`? Una respuesta normativa tiene que saber qué texto está vigente.

### Decisión (2026-12-14, tras pasarlo por el consejo)
- **Aparcado hasta el 1 de febrero de 2027.** Cero horas hasta entonces; prioridad a la demo del parseador.
- **Re-enfoque candidato:** consulta por parcela (Catastro → zona → parámetros → artículos), texto oficial por delante, sin chat libre.
- **Antes de construir nada:** en Navidad, comentarlo con arquitectos conocidos y ver si les ahorraría tiempo.
- **El 1 de febrero se decide:** si hay interés real, piloto de 4-6 semanas con banco de casos y criterio de salida; si no, se congela como portfolio.
- Coste actual: ninguno (ningún servicio de pago activo, confirmado el 14 dic).

### Alternativa a probar el 1 de febrero: PageIndex (añadido el 2026-12-23)
- **Qué es:** RAG sin vectores (VectifyAI/PageIndex, código abierto, también como MCP). Construye un índice en árbol del documento, como un índice de capítulos, y el modelo razona por él hasta la sección buena. Las respuestas citan sección y página.
- **Por qué encaja aquí:** la normativa es jerárquica (títulos, capítulos, artículos), y esta estrategia ya pide artículos enteros y seguir remisiones.
- **Pegas:** cada consulta gasta más modelo que una búsqueda vectorial (más lenta y cara). El 98,7 % en FinanceBench es prueba propia del autor. La versión abierta va mejor con PDF de mucho texto. Por defecto usa modelos de OpenAI; habría que ver si funciona bien con Groq.
- **Cómo decidir:** mismo banco de preguntas para las dos opciones (híbrido BGE-M3 + reranker frente a PageIndex), comparando aciertos, tiempo y coste por consulta. Solo si se retoma el proyecto.

### Fuentes
- Qdrant, búsqueda híbrida y Query API: https://qdrant.tech/documentation/search-tuning/hybrid-search/
- Anthropic, Contextual Retrieval (−49 % de fallos; −67 % con reranking): https://www.anthropic.com/engineering/contextual-retrieval
- Oracle, recursos Always Free: https://docs.oracle.com/en-us/iaas/Content/FreeTier/resourceref.htm
- PageIndex: https://github.com/VectifyAI/PageIndex
- Microsoft Research, GraphRAG Zero: https://www.microsoft.com/en-us/research/story/the-evolution-of-graphrag-advancing-systems-and-evaluation-together/

---
*2026-12-14*
