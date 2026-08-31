# Transición Demográfica y Epidemiológica y Carga de Enfermedad

Aplicación web estática de una sola página (`index.html`, HTML/CSS/JS vanilla, sin build ni marca institucional) que reúne una **revisión de alcance propia** sobre transición demográfica y epidemiológica en América Latina y Colombia (2011-2026), un módulo de conceptos aplicados de **carga de enfermedad** (AVISA/DALY, HRQoL, QUALY/AVAC) y un **recurso docente completo** para la Residencia de Medicina Familiar.

## Contenido

Navegación por acordeón (una sola sección expandida a la vez, con "Expandir todo" / "Colapsar todo") y barra de navegación rápida por temas:

1. **Resumen** — objetivo, métodos, resultados, conclusiones y palabras clave de la revisión.
2. **Introducción** — las dos transiciones interdependientes y la pregunta de revisión en formato PCC (Población-Concepto-Contexto).
3. **Materiales y métodos** — diseño PRISMA-ScR; fuentes de información (Tabla 1); estrategia de búsqueda por fuente (Tabla 2), con las dos desviaciones documentadas de forma explícita (Google Scholar desde 2016 en vez de 2011; LILACS/BVS bloqueada por WAF y nunca ejecutada); criterios de selección; evaluación de calidad con STROBE, SANRA y AACODS.
4. **Resultados** — flujo de selección PRISMA 2020 reconstruido (326 → 307 excluidos → 19 incluidos) con desglose por fuente (Tabla 3); características generales de los estudios; síntesis completa de los 19 estudios incluidos (Tabla 4, con scroll horizontal propio para no romper el layout en móvil); evaluación de calidad por grupo de diseño (Tabla 5).
5. **Discusión** — interpretación de la evidencia y limitaciones metodológicas propias de la revisión.
6. **Conclusiones**.
7. **Lagunas de evidencia** — las tres lagunas explícitas identificadas.
8. **Carga de enfermedad: conceptos clave** — tarjetas de AVISA/DALY, HRQoL<sub>DS</sub>, HRQoL y QUALY/AVAC con sus fórmulas; dos videos propios del autor (incidencia/prevalencia y carga de enfermedad); GBD Compare (IHME) embebido; enlace al sitio hermano de determinantes de la salud.
9. **Aplicación en Medicina Familiar: sílabo Eje 5** — sesión docente de 60 minutos (UNINAVARRA) reproducida íntegramente: resultados de aprendizaje, contenidos esenciales, secuencia didáctica minuto a minuto, caso de aplicación con respuesta esperada, rúbrica de evaluación y ticket de salida.
10. **Glosario interactivo** (flip-cards) con 16 términos clave (AVISA/DALY, HRQoL, QUALY, transición demográfica/epidemiológica, PCC, PRISMA-ScR, ENT, ASIS, índice de envejecimiento, AACODS, STROBE, SANRA, entre otros).
11. **Referencias** agrupadas en tres bloques: las 19 referencias numeradas de la revisión de alcance (cada una enlazada a su DOI/hdl real cuando existe, o marcada explícitamente como "sin URL verificable" cuando no se documentó una), los 5 enlaces de la nota de carga de enfermedad tal como fueron registrados por el autor, y los 3 enlaces del recurso docente.

Incluye modo claro/oscuro (según preferencia del sistema, con selector manual) y buscador con texto predictivo (atajo `/` o `Ctrl+K`).

## Principios de fidelidad a la fuente

- Todos los números de las tablas de resultados provienen directamente de la revisión de alcance del autor (`rev.html` / `rev.txt`) y fueron verificados aritméticamente (326 registros → 307 excluidos → 19 incluidos).
- Las dos desviaciones metodológicas reales (cobertura temporal distinta en Google Scholar; LILACS/BVS bloqueada) se documentan de forma explícita como parte del relato metodológico, no se ocultan.
- Las referencias sin DOI, hdl o URL verificable se muestran como texto no enlazado en lugar de fabricar un enlace.
- Los enlaces de la nota de carga de enfermedad se reproducen tal como fueron documentados por el autor, incluso cuando alguno luce inusual.

## Ejecutar localmente

No requiere build ni dependencias de servidor. Sirve la carpeta con cualquier servidor estático, por ejemplo:

```bash
npx serve .
```

o el script incluido `serve.ps1` (PowerShell, puerto 8853):

```powershell
powershell -File serve.ps1
```

Luego abre `http://localhost:8853/`.

## Fuentes principales

Ver la sección "Referencias" (desplegable dentro de la app) para la bibliografía completa. La revisión de alcance original documenta además, en su propia sección de Materiales y métodos, la ecuación de búsqueda ejecutada en cada fuente (PubMed/MEDLINE, Cochrane Library, Google Scholar, literatura gris institucional) y el estado de LILACS/BVS (no ejecutada).
