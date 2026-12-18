# md-evals

Leer en: [English](README.md) · [Español](README.es.md)

Evaluación A/B de skills de IA (`SKILL.md`), prompts y agentes que producen archivos, contra un baseline `CONTROL` real.

[![Python 3.12+](https://img.shields.io/badge/python-3.12+-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

[Docs](https://evals.javierzader.com/) · [Repositorio](https://github.com/JNZader/md-evals) · [Guía de GitHub Models](https://evals.javierzader.com/docs/#/guide/github-models-setup) · [Changelog](CHANGELOG.md)

## Problema

Cuando se cambia un archivo de skill o un prompt, el cambio suele juzgarse a ojo: una o dos salidas parecen mejores y se publica. La salida de un modelo varía entre corridas, así que esa impresión dice poco sobre si el cambio ayudó. Y cuando un agente escribe archivos o ejecuta comandos, leer su respuesta de texto tampoco alcanza.

## Contexto

`md-evals` es una CLI local en Python (paquete `md_evals`, versión `0.3.0`, MIT) que compara un `CONTROL` contra uno o más tratamientos sobre una suite de tareas compartida. Está inspirado en [LangChain skills-benchmarks](https://github.com/langchain-ai/skills-benchmarks), pero funciona como herramienta independiente. Estado de desarrollo en `pyproject.toml`: `Alpha`.

## Características

**Comparación**
- **`CONTROL` vs tratamientos**: cada tratamiento es una variante de `SKILL.md` o de prompt. `CONTROL` lleva `skill_path: null` y se agrega solo si lo omitís en `--treatment`.
- **Selección de tratamientos**: nombres separados por coma o comodines (`--treatment "LCC_*"`).
- **Manejo de la varianza**: `--count N` repite las corridas y `-n N` define los workers en paralelo.
- **Modos de testing** (`--mode`): `smoke`, `reliable`, `regression`. El modo regression usa baselines guardados y sale con código `5` si detecta regresiones.

**Evaluación**
- **Evaluadores en `md-evals run`**: regex, `exact-match` y LLM-as-judge, declarados por test en `eval.yaml`.
- **Graders deterministas como API Python** (`md_evals/graders/`, se usan desde código de librería, no desde `md-evals run`): archivos (`FileExistsGrader`, `FileContentGrader`, `FileSizeGrader`), comandos de shell (`CommandGrader`), diferencias del workspace (`StateGrader`), chequeos de estructura/análisis/generación, contratos de salida (`OutputContract`, `ContractAssertionGrader`, `ABContractGrader`) y otros como `SQLGrader`, `CodeRefGrader`, `SemanticDiffGrader` y `KnowledgeGraphGrader`.
- **Doble puntaje** (`DualScoreEvaluator`): puntúa juntas la calidad del contenido y la calidad de la rúbrica, así que un puntaje alto de contenido solo vale si la rúbrica está bien definida.
- **Tareas de terminal** (`TerminalTaskGrader`): define desafíos de CLI en Markdown, los ejecuta en un sandbox y verifica el resultado con un script de test. Hay módulos complementarios para evaluación adversarial (`adversarial_eval.py`), generación sintética de evals (`synthetic_eval_generator.py`) y baselines de prompts (`prompt_baselines.py`).
- **Evaluación en tres fases** (`ThreePhaseEvaluator`, API Python): `Structure` → `Analyze` → `Generate`, con pesos por fase. Si falla una fase requerida, las siguientes se omiten.
- **Evaluación en cascada** (`CascadeEvaluator`, API Python; también la usa `sdd_benchmark.py`): primero los chequeos baratos; el juez LLM corre solo si hace falta.
- **Calificación por rúbrica** con un `rubric_default.yaml` incluido, que `md-evals init` copia a tu proyecto.

**Antes de gastar tokens**
- **`md-evals lint`**: valida un `SKILL.md` contra restricciones (por ejemplo `max_lines`).
- **`md-evals check`**: pre-check determinista, sin LLM y sin costo.
- **`md-evals smoke`**: preflight local de registro del proveedor, parseo de config y autenticación de GitHub, sin llamar a APIs de proveedores.

**Evaluación de tareas de agentes**
- **`WorkspaceRunner`** (API Python): ejecuta una tarea en un directorio temporal (archivos de setup → snapshot → comando de la tarea → graders → limpieza).

**Suites, plugins y seguimiento**
- **`suite run`**: suites de evaluación con umbrales de nota.
- **`eval-plugin`**: descubre y evalúa cada `SKILL.md` de un directorio de plugin.
- **`mission run` / `mission report`**: suites de misiones en YAML con seguimiento de regresiones.
- **Analytics** (`analytics trends|cost|heatmap`) y un **`dashboard`** SQL-en-Markdown.

**Modo pipeline (`--pipeline`)**
- `md-evals run --pipeline` evalúa un `SKILL.md` en cuatro etapas: `PreCheck` → `Auditor` → `Target` → `Judge`. `ModelRouter` puede asignar a cada etapa su propio modelo y proveedor.
- Los **probes** generan los casos de evaluación: `dimension`, `edge-case`, `compliance` y `gherkin` (escenarios). Los **detectors** revisan las respuestas: `llm-judge`, `format` y `security`. `--probe` elige qué probes corren, y `plugins list` lista probes y detectors.
- Se pueden registrar probes y detectors extra mediante `entry_points` de Python (`md_evals.probes`, `md_evals.detectors`).
- Al juez se le puede pedir que cite líneas de `SKILL.md`; las citas se contrastan con el archivo y las que no se verifican suman una penalización (`citations.py`).
- La calificación usa las 7 dimensiones de la rúbrica (`correctness`, `completeness`, `format`, `adherence`, `safety`, `efficiency`, `robustness`) con notas `S`–`F`. El comando sale con `0` para notas `S`, `A` o `B`, y con `4` en otro caso.

**Proveedores y salida**
- **Proveedores**: adaptador LiteLLM, más un proveedor `github-models` que resuelve el token desde `GITHUB_TOKEN` y luego `gh auth token`. `smoke` y `list-models` llaman directamente a `GitHubModelsProvider`.
- **`md-evals list-models`**: lista los modelos conocidos de cada proveedor (`--provider` filtra uno).
- **`--collect-usage-metrics`**: agrega métricas de uso al reporte JSON (tablas de costo y de uso de la ventana de contexto).
- **Extras de librería**: `ProviderFallbackChain` prueba el proveedor siguiente ante errores reintentables (5xx, 429, timeout, rate limit), y `PageIndex` permite evaluar documentos grandes por páginas en modelos de contexto chico.
- **Reportes**: tabla Rich en terminal y `--output json|markdown`. El HTML estático lo genera `eval-plugin --export <ruta>` o `md-evals export <archivo>`, que lee un JSON con el esquema `EvalResult`.
- **Códigos de salida para CI**: `1` error de config/proveedor, `2` falla de pre-check o linter, `3` error de ejecución/API y `4` todos los tests fallaron (en modo pipeline, una nota menor a `B`). `run --mode regression` sale con `5` si hay regresiones; `mission run` sale con `2` ante regresiones, y `suite run` y `eval-plugin` salen con `2` si no se alcanza el umbral de nota. `run` devuelve `0` con éxito total o parcial (al menos un test aprobado).

**Apps opcionales (no forman parte del paquete CLI)**
- `apps/web`: frontend React + Vite.
- `apps/server`: servicio FastAPI con PostgreSQL, login con GitHub OAuth y almacenamiento de claves de proveedor por usuario.

## Cómo funciona

1. `md-evals init` genera `eval.yaml`, `SKILL.md`, `rubric.yaml` y `results/`.
2. `lint` y `check` validan la skill antes de cualquier llamada a un modelo. `smoke` valida proveedor y autenticación.
3. `run` ejecuta `CONTROL` y cada tratamiento sobre cada test, con las repeticiones y workers elegidos.
4. Cada salida se califica con los evaluadores declarados en `eval.yaml`: regex, `exact-match` o LLM-as-judge. Con `--pipeline`, la skill pasa en cambio por las cuatro etapas del pipeline.
5. Los resultados se muestran en terminal y se guardan en JSON/Markdown. El código de salida puede condicionar el CI.

```mermaid
flowchart TB
  init["md-evals init<br/>eval.yaml · SKILL.md · rubric.yaml · results/"]
  pre["lint + check<br/>validan la skill antes de cualquier llamada a un modelo<br/>smoke: proveedor y autenticación"]
  run["md-evals run<br/>CONTROL vs cada tratamiento<br/>cada test, repeticiones y workers"]
  pipe["run --pipeline<br/>PreCheck → Auditor → Target → Judge"]
  grade["Evaluadores de eval.yaml<br/>regex · exact-match · LLM-as-judge"]
  out["Resultados<br/>tabla en terminal · JSON / Markdown<br/>el código de salida puede condicionar el CI"]

  init --> pre --> run
  run --> grade
  run -. "--pipeline" .-> pipe
  grade --> out
  pipe --> out
```

Por separado, el código Python puede evaluar tareas de agentes con `WorkspaceRunner` y los graders deterministas, la evaluación en tres fases o en cascada. `md-evals export` convierte en HTML estático un JSON con el esquema `EvalResult` (por ejemplo, del scoring de la librería); el `results/results.json` que escribe `run --output json` usa el esquema del experimento A/B, así que no sirve como entrada de `export`.

## Instalación

Requiere Python `3.12+`.

`md-evals` **no está publicado en PyPI**. Se instala desde el código fuente:

```bash
git clone https://github.com/JNZader/md-evals.git
cd md-evals
uv sync                      # o: pip install -e .
source .venv/bin/activate    # solo con uv
```

Dependencias de desarrollo: `uv sync --extra dev`.

## Inicio rápido

```bash
md-evals init
md-evals list --config eval.yaml
md-evals lint SKILL.md
md-evals run --config eval.yaml
```

Ejemplos:

```bash
md-evals run --config eval.yaml --treatment CONCISE_SKILL,DETAILED_SKILL
md-evals run --config eval.yaml --count 5 -n 4
md-evals run --config eval.yaml --output json     # <results_dir>/results.json (experimento A/B)
md-evals run --config eval.yaml --output markdown # reporte Markdown
```

Con GitHub Models (requiere un token):

```bash
export GITHUB_TOKEN="github_pat_..."
md-evals smoke --provider github-models --config eval.yaml
md-evals list-models --provider github-models
md-evals run --config eval.yaml --provider github-models --model claude-3.5-sonnet
```

`smoke` y `list-models` usan `GitHubModelsProvider` y su resolución de token. `run --provider github-models` hoy pasa por el adaptador LiteLLM (`github-models/<model>`), que necesita sus propias credenciales de GitHub Models configuradas para LiteLLM.

Modelos registrados en `md_evals/providers/github_models.py`: `claude-3.5-sonnet`, `gpt-4o`, `deepseek-r1`, `grok-3`. El código del proveedor indica un límite de capa gratuita de 15 req/min; consultá las condiciones vigentes en [GitHub Models](https://docs.github.com/en/github-models).

Esquema de configuración: [docs/reference/yaml-schema.md](docs/reference/yaml-schema.md). Referencia completa de la CLI: [docs/reference/cli-commands.md](docs/reference/cli-commands.md).

## Stack

| Pieza | Para qué se usa |
|-------|-----------------|
| Python 3.12+ (CI: 3.12, 3.13) | CLI y librería |
| Typer + Rich | comandos y salida en terminal |
| LiteLLM, `azure-ai-inference`, httpx | llamadas a proveedores |
| Pydantic + PyYAML | validación de `eval.yaml` y rúbrica |
| pytest (+ xdist, cov, hypothesis, mutmut) | tests y cobertura |
| React + Vite; FastAPI + PostgreSQL | app web y servidor opcionales |

## Resultados

Medido en este repositorio (venv con Python 3.12, `pip install -e '.[dev]'`, `pytest -n 4`):

| Métrica | Valor | Fuente |
|---------|-------|--------|
| Tests recolectados | 2.735 | `pytest --collect-only -q` |
| Pasaron / omitidos / fallaron | 2.732 / 5 / 1 | `pytest -n 4` (33 s) |
| Cobertura línea+rama de `md_evals` | 84,27% | `coverage.json` de la misma corrida |
| Módulos Python en `md_evals/` | 88 | `find md_evals -name '*.py'` |
| Archivos de test en `tests/` | 98 | `find tests -name 'test_*.py'` |

Pasaron + omitidos + fallaron suma 2.738 en vez de los 2.735 recolectados porque tres módulos de tests offline (`test_bridge_adapter.py`, `test_context_broker_offline.py`, `test_captured_context_runner.py`) se omiten a nivel de módulo (`pytest.skip(..., allow_module_level=True)`), así que sus tests no se recolectan pero los tres módulos cuentan como omitidos. Los otros 2 omitidos son tests marcados con `skipif` sin `GITHUB_TOKEN`.

La falla es `tests/test_cli.py::TestVersionCommand::test_version_output_format`. En este entorno Rich colorea el string de versión (`0.3.0` queda partido por códigos ANSI), por lo que la aserción de substring falla.


## Impacto

Verificable hoy: el repositorio es público, con licencia MIT y CI en Python 3.12 y 3.13 (`.github/workflows/test-parallel.yml`).

## Límites

- No está en PyPI; solo instalación desde el código fuente.
- El estado es `Alpha`.
- Todavía no hay un benchmark publicado de resultados de evaluación (ver Resultados).
- Un test falla en el entorno indicado (códigos de color).
- `CHANGELOG.md` no tiene entrada para `0.3.0` (su última versión con fecha es `0.2.0`).
- La cobertura es 84,27%; `pytest.ini` tiene comentado un `--cov-fail-under=96`.
- La app web y el servidor son opcionales y no se instalan con el paquete CLI. `apps/server/tests/` tiene 4 archivos de test;.
- `md-evals export` espera el esquema JSON `EvalResult`, que `run --output json` no escribe.
- Todavía no se incluyen capturas ni GIFs de la CLI ni de la app web.

## Desarrollo

```bash
uv sync --extra dev && source .venv/bin/activate
pytest -n 4
pytest -m unit
pytest --cov=md_evals --cov-report=term-missing
```

Documentación de testing: [docs/TESTING.md](docs/TESTING.md), [docs/TEST_QUICK_REFERENCE.md](docs/TEST_QUICK_REFERENCE.md).

## Estructura del proyecto

```text
md_evals/            # paquete CLI
├── cli.py           # entrypoint Typer
├── config.py        # carga de eval.yaml, expansión de comodines
├── engine.py        # ejecución y comparación A/B
├── evaluator.py     # regex / exact-match / LLM-as-judge
├── llm.py           # adaptador LiteLLM
├── linter.py, precheck.py, rubric.py, scoring.py
├── three_phase.py   # Structure → Analyze → Generate
├── workspace.py     # ejecución aislada de tareas
├── analytics.py, dashboard.py, export.py, suites.py, plugin_eval.py
├── graders/         # graders deterministas
├── mission/         # suites de misiones + seguimiento de regresiones
├── pipeline/        # probes, detectors, stages
└── providers/       # proveedor GitHub Models
apps/web, apps/server  # frontend y API opcionales
tests/, docs/, openspec/
```

## Documentación

[Inicio rápido](docs/guide/quick-start.md) · [Configuración](docs/guide/configuration.md) · [Evaluadores](docs/guide/evaluators.md) · [GitHub Models](docs/guide/github-models-setup.md) · [Entorno](docs/reference/environment.md) · [Códigos de salida](docs/reference/exit-codes.md) · [Ejemplos](docs/examples/) · [Contribuir](CONTRIBUTING.md) · [Seguridad](SECURITY.md) · [Código de conducta](CODE_OF_CONDUCT.md)

Licencia: [MIT](LICENSE)
