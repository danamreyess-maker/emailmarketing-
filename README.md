# Email Marketing Intelligence
Skill en español para agentes compatibles con Agent Skills. Versión 1.0.0 · revisión 2026-12-07. Enfocada en marketing de permiso, no spam. Independiente del ESP; no incluye envío, extracción de contactos ni modificación automática de DNS.

## Instalar
Descarga o descomprime la carpeta `email-marketing-intelligence`. Sube todo su contenido (incluidos `.github` y `.gitignore`) a un repositorio GitHub nuevo con ese nombre. Para activar en un agente compatible, copia la carpeta completa a su directorio de skills documentado. Por ejemplo, para Codex en un proyecto, consulta la configuración del agente y, si admite `.agents/skills/`, copia ahí la carpeta. En otros agentes, consulta su ruta vigente. No basta con publicar en GitHub para activar una skill.

## Uso
- «Usa email-marketing-intelligence para crear una secuencia de bienvenida con permiso para mi marca».
- «Audita esta campaña y dime qué bloquea su envío».
- «Analiza estas métricas agregadas y propón un experimento».
- «Revisa las reglas de Gmail, Yahoo y Outlook y prepara un PR con cambios justificados».

Desde la raíz, Python 3.10+ sin dependencias externas:
```sh
python -m unittest discover -s tests -v
python scripts/analyze.py assets/demo.csv --out /tmp/demo-report.json
python scripts/preflight.py assets/preflight.json  # bloquea por defecto hasta aportar pruebas
python scripts/check_sources.py --out /tmp/source-report.json
```
La última operación usa red. El demo es ficticio. Ver `references/learning.md` para datos reales, promoción y caducidad. No subir CSV, credenciales ni datos de clientes a un repo público; `.gitignore` es auxiliar, no barrera de seguridad. Usa ledger privado por cliente y revisa el contenido del commit.

## Actualización semanal
El workflow `source-review.yml` se programa los lunes 15:17 UTC (09:17 CDMX en diciembre de 2026). Activar Actions y colocar en rama por defecto. Inicializar baseline únicamente tras revisión manual con `python scripts/check_sources.py --out /tmp/baseline-report.json --accept-reviewed-baseline`; revisar y hacer commit. Descargar el artifact semanal, inspeccionar cambios/errores, comprobar fuentes y fechas, preparar PR y actualizar changelog y baseline. GitHub puede retrasar o desactivar workflows por condiciones de su plataforma. El workflow no hace commits, no usa IA ni cambia normas por sí mismo. CI ejecuta pruebas en cada push/PR. El análisis privado y la promoción de lecciones se realizan localmente o en entorno controlado; no se automatizan con datos reales en este repo público.

## Estructura
`SKILL.md` instrucciones; `references/` base de conocimiento y fuentes; `assets/` formularios y demo; `scripts/` preflight, análisis, aprendizaje y monitoreo; `learning/` ledger y huellas; `tests/` regresión; `.github/workflows/` CI y revisión. Sin licencia añadida: el propietario puede elegirla antes de publicar.

## Límites
No es asesoría legal ni garantiza entrega o ventas. El preflight valida declaraciones documentadas, no autentica DNS ni verifica la veracidad del permiso. El script estadístico solo cubre dos brazos independientes y conversiones binarias; no sustituye análisis complejo. El detector de páginas puede tener falsos positivos y bloqueos. La memoria mejora mediante revisión y persistencia de archivos, no entrenamiento autónomo. No hay integración ESP, cuenta de GitHub o datos reales configurados.
