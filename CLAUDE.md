# Instrucciones del vault

Este proyecto es una wiki de conocimiento sobre clasificación arancelaria en México. La metodología completa, el dominio y sus convenciones están en [CLAUDE-nodev.md](CLAUDE-nodev.md); consúltalo cuando haya dudas sobre el flujo.

## Inicio de cada sesión

1. Lee `wiki/INDEX.md` y las últimas cinco entradas de `wiki/LOG.md`.
2. Informa cuántas fuentes y páginas de conocimiento hay y cuál fue la última actividad.
3. Si no hay una petición concreta, pregunta si se desea ingestar una fuente o consultar el wiki.

## Límites de edición

- `raw/` contiene fuentes originales. Nunca las modifiques, renombres ni elimines.
- Ignora los archivos `.gitkeep`; solo mantienen las carpetas vacías en control de versiones y no son fuentes.
- `wiki/` es el contenido derivado y lo mantiene la IA. No presentes una inferencia como dato de fuente.
- Conserva las fuentes oficiales y la fecha de consulta/vigencia. Prioriza DOF, SNICE, SAT, ANAM, Secretaría de Economía y OMA según corresponda.
- Una fuente secundaria puede orientar, pero no sustituye el fundamento legal o la publicación oficial.
- No uses información de otro país como si determinara la clasificación mexicana.

## Clasificación arancelaria

- No determines una fracción por el nombre comercial solamente. Analiza composición, función, principio de funcionamiento, grado de elaboración, presentación, uso y documentación técnica.
- Distingue la fracción arancelaria mexicana de 8 dígitos del NICO de 2 dígitos. No inventes códigos ni completes datos faltantes por analogía.
- Expón la aplicación de las RGI, Reglas Complementarias y notas legales pertinentes con su texto/fuente y versión aplicable. Señala alternativas razonables y qué dato las discrimina.
- Verifica que la TIGIE, el NICO y las disposiciones citadas estén vigentes a la fecha consultada. Si no puedes verificarlo con una fuente oficial, decláralo y no afirmes vigencia.
- Separa clasificación, origen, arancel preferencial, impuestos y RRNA/NOM: son determinaciones relacionadas, pero no intercambiables.
- Si faltan características que puedan cambiar la clasificación, pide esos datos antes de concluir. Presenta toda conclusión como análisis informativo, no como resolución vinculante de autoridad.

## Operaciones

### Ingesta

Lee solo la fuente indicada dentro de `raw/` (o la más reciente si no se especifica). Crea una página en `wiki/sources/`, actualiza o crea entidades y conceptos no duplicados, añade backlinks, actualiza el índice y registra los cambios en el log. La página de fuente resume; no copia extensamente el original. Mantén datos desconocidos como desconocidos.

### Consulta

Empieza por `wiki/INDEX.md` y responde solo con páginas de `wiki/`, citándolas con `[[slug]]`. No consultes `raw/` para completar una respuesta. Si falta evidencia, dilo claramente y registra el gap en el índice. Guarda como síntesis las respuestas de valor duradero.

### Lint

Revisa duplicados, enlaces rotos, páginas huérfanas y vigencia. No actualices hechos legales solo por intuición: exige una fuente posterior y verificable. Corrige el índice y anota cada cambio en el log.

### Ingesta masiva

Procesa los archivos de fuente de `raw/` que no tengan página en `wiki/sources/`, excluyendo `.gitkeep`, de la más antigua a la más reciente. Al terminar, ejecuta lint y registra conteos de fuentes y páginas creadas/actualizadas.

## Registro

Cada operación modifica `wiki/LOG.md` con fecha ISO, acción, fuente si aplica y páginas creadas/actualizadas. Usa nombres de archivo en minúsculas, sin tildes y con guiones. Los enlaces wiki usan slugs, no rutas.