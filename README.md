# md-evals

Read this in: [English](README.md) · [Español](README.es.md)

A/B evaluation for AI skills (`SKILL.md`), prompts, and file-producing agents, against a real `CONTROL` baseline.

[![Python 3.12+](https://img.shields.io/badge/python-3.12+-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

[Docs](https://evals.javierzader.com/) · [Repository](https://github.com/JNZader/md-evals) · [GitHub Models guide](https://evals.javierzader.com/docs/#/guide/github-models-setup) · [Changelog](CHANGELOG.md)

## Problem

Changing a skill file or a prompt usually gets judged by eye: one or two outputs look better, so the change ships. Model output varies from run to run, so that impression says little about whether the change helped. When an agent writes files or runs commands, reading its text answer is not enough either.

## Context

`md-evals` is a local Python CLI (package `md_evals`, version `0.3.0`, MIT) that compares a `CONTROL` against one or more treatments over a shared task suite. It is inspired by [LangChain skills-benchmarks](https://github.com/langchain-ai/skills-benchmarks) but runs as a standalone tool. Development status in `pyproject.toml`: `Alpha`.

## Features

**Comparison**
- **`CONTROL` vs treatments**: each treatment is a `SKILL.md` or prompt variant. `CONTROL` has `skill_path: null` and is added automatically if you leave it out of `--treatment`.
- **Treatment selection**: comma-separated names or wildcards (`--treatment "LCC_*"`).
- **Variance handling**: `--count N` repeats runs and `-n N` sets parallel workers.
- **Testing modes** (`--mode`): `smoke`, `reliable`, `regression`. Regression mode uses stored baselines and exits with code `5` when regressions are found.

**Grading**
- **Evaluators in `md-evals run`**: regex, `exact-match`, and LLM-as-judge, declared per test in `eval.yaml`.
- **Deterministic graders as a Python API** (`md_evals/graders/`, used from library code, not from `md-evals run`): files (`FileExistsGrader`, `FileContentGrader`, `FileSizeGrader`), shell commands (`CommandGrader`), workspace diffs (`StateGrader`), structure/analysis/generation checks, output contracts (`OutputContract`, `ContractAssertionGrader`, `ABContractGrader`), and others such as `SQLGrader`, `CodeRefGrader`, `SemanticDiffGrader`, and `KnowledgeGraphGrader`.
- **Dual scoring** (`DualScoreEvaluator`): scores content quality and rubric quality together, so a high content score only counts when the rubric is well defined.
- **Terminal tasks** (`TerminalTaskGrader`): defines CLI challenges in Markdown, runs them in a sandbox, and verifies the result with a test script. Companion modules cover adversarial evaluation (`adversarial_eval.py`), synthetic eval generation (`synthetic_eval_generator.py`), and prompt baselines (`prompt_baselines.py`).
- **Three-phase evaluation** (`ThreePhaseEvaluator`, Python API): `Structure` → `Analyze` → `Generate`, with per-phase weights. If a required phase fails, later phases are skipped.
- **Cascade evaluation** (`CascadeEvaluator`, Python API; also used by `sdd_benchmark.py`): cheap checks first; the LLM judge runs only if needed.
- **Rubric grading** with a built-in `rubric_default.yaml`, copied to your project by `md-evals init`.

**Before spending tokens**
- **`md-evals lint`**: validates a `SKILL.md` against constraints (e.g. `max_lines`).
- **`md-evals check`**: deterministic pre-check, no LLM and no cost.
- **`md-evals smoke`**: local preflight of provider registration, config parsing, and GitHub auth, with no provider API calls.

**Agent-task evaluation**
- **`WorkspaceRunner`** (Python API): runs a task in a temporary directory (setup files → snapshot → task command → graders → cleanup).

**Suites, plugins, and tracking**
- **`suite run`**: eval suites with grade thresholds.
- **`eval-plugin`**: discovers and evaluates every `SKILL.md` in a plugin directory.
- **`mission run` / `mission report`**: YAML mission suites with regression tracking.
- **Analytics** (`analytics trends|cost|heatmap`) and a SQL-in-Markdown **`dashboard`**.

**Pipeline mode (`--pipeline`)**
- `md-evals run --pipeline` evaluates one `SKILL.md` through four stages: `PreCheck` → `Auditor` → `Target` → `Judge`. `ModelRouter` can route each stage to its own model and provider.
- **Probes** generate the evaluation cases: `dimension`, `edge-case`, `compliance`, and `gherkin` (scenarios). **Detectors** check the answers: `llm-judge`, `format`, and `security`. `--probe` selects which probes run, and `plugins list` lists probes and detectors.
- Extra probes and detectors can be registered through Python `entry_points` (`md_evals.probes`, `md_evals.detectors`).
- The judge can be asked to cite `SKILL.md` lines; citations are checked against the file and unverified ones add a penalty (`citations.py`).
- Scoring uses the rubric's 7 dimensions (`correctness`, `completeness`, `format`, `adherence`, `safety`, `efficiency`, `robustness`) with grades `S`–`F`. The command exits `0` for grades `S`, `A`, or `B`, and `4` otherwise.

**Providers and output**
- **Providers**: LiteLLM adapter, plus a `github-models` provider with token resolution from `GITHUB_TOKEN` and then `gh auth token`. `smoke` and `list-models` call `GitHubModelsProvider` directly.
- **`md-evals list-models`**: lists the models known for each provider (`--provider` filters one).
- **`--collect-usage-metrics`**: adds usage metrics to the JSON report (cost and context-window utilization tables).
- **Library extras**: `ProviderFallbackChain` tries the next provider on retryable errors (5xx, 429, timeout, rate limit), and `PageIndex` supports paginated evaluation of large documents for small-context models.
- **Reports**: Rich terminal table and `--output json|markdown`. Static HTML is produced by `eval-plugin --export <path>` or by `md-evals export <file>`, which reads a JSON in the `EvalResult` schema.
- **CI exit codes**: `1` config/provider error, `2` pre-check or linter failure, `3` execution/API error, and `4` all tests failed (in pipeline mode, a grade below `B`). `run --mode regression` exits `5` on regressions; `mission run` exits `2` on regressions, and `suite run` and `eval-plugin` exit `2` when the grade threshold is not met. `run` returns `0` on full or partial success (at least one passed test).

**Optional apps (not part of the CLI package)**
- `apps/web`: React + Vite frontend.
- `apps/server`: FastAPI service with PostgreSQL, GitHub OAuth login, and per-user provider-key storage.

## How it works

1. `md-evals init` scaffolds `eval.yaml`, `SKILL.md`, `rubric.yaml`, and `results/`.
2. `lint` and `check` validate the skill before any model call. `smoke` validates provider and auth.
3. `run` executes `CONTROL` and each treatment over every test, with the chosen repetitions and workers.
4. Each output is graded by the evaluators declared in `eval.yaml`: regex, `exact-match`, or LLM-as-judge. With `--pipeline`, the skill goes through the four pipeline stages instead.
5. Results are shown in the terminal and saved as JSON/Markdown. The exit code can gate CI.

```mermaid
flowchart TB
  init["md-evals init<br/>eval.yaml · SKILL.md · rubric.yaml · results/"]
  pre["lint + check<br/>validate the skill before any model call<br/>smoke: provider and auth"]
  run["md-evals run<br/>CONTROL vs each treatment<br/>every test, repetitions and workers"]
  pipe["run --pipeline<br/>PreCheck → Auditor → Target → Judge"]
  grade["Evaluators from eval.yaml<br/>regex · exact-match · LLM-as-judge"]
  out["Results<br/>terminal table · JSON / Markdown<br/>exit code can gate CI"]

  init --> pre --> run
  run --> grade
  run -. "--pipeline" .-> pipe
  grade --> out
  pipe --> out
```

Separately, Python code can evaluate agent tasks with `WorkspaceRunner` and the deterministic graders, three-phase or cascade evaluation. `md-evals export` renders a JSON in the `EvalResult` schema (for example, from library scoring) as static HTML; the `results/results.json` written by `run --output json` uses the A/B experiment schema, so it is not an input for `export`.

## Installation

Requires Python `3.12+`.

`md-evals` is **not published on PyPI**. Install from source:

```bash
git clone https://github.com/JNZader/md-evals.git
cd md-evals
uv sync                      # or: pip install -e .
source .venv/bin/activate    # uv only
```

Development dependencies: `uv sync --extra dev`.

## Quick start

```bash
md-evals init
md-evals list --config eval.yaml
md-evals lint SKILL.md
md-evals run --config eval.yaml
```

Examples:

```bash
md-evals run --config eval.yaml --treatment CONCISE_SKILL,DETAILED_SKILL
md-evals run --config eval.yaml --count 5 -n 4
md-evals run --config eval.yaml --output json     # <results_dir>/results.json (A/B experiment)
md-evals run --config eval.yaml --output markdown # Markdown report
```

With GitHub Models (needs a token):

```bash
export GITHUB_TOKEN="github_pat_..."
md-evals smoke --provider github-models --config eval.yaml
md-evals list-models --provider github-models
md-evals run --config eval.yaml --provider github-models --model claude-3.5-sonnet
```

`smoke` and `list-models` use `GitHubModelsProvider` and its token resolution. `run --provider github-models` currently goes through the LiteLLM adapter (`github-models/<model>`), which needs its own GitHub Models credentials configured for LiteLLM.

Models registered in `md_evals/providers/github_models.py`: `claude-3.5-sonnet`, `gpt-4o`, `deepseek-r1`, `grok-3`. The provider code states a free-tier limit of 15 req/min; check [GitHub Models](https://docs.github.com/en/github-models) for current terms.

Configuration schema: [docs/reference/yaml-schema.md](docs/reference/yaml-schema.md). Full CLI reference: [docs/reference/cli-commands.md](docs/reference/cli-commands.md).

## Stack

| Piece | Used for |
|-------|----------|
| Python 3.12+ (CI: 3.12, 3.13) | CLI and library |
| Typer + Rich | commands and terminal output |
| LiteLLM, `azure-ai-inference`, httpx | provider calls |
| Pydantic + PyYAML | `eval.yaml` and rubric validation |
| pytest (+ xdist, cov, hypothesis, mutmut) | tests and coverage |
| React + Vite; FastAPI + PostgreSQL | optional web app and server |

## Results

Measured on this repository (Python 3.12 venv, `pip install -e '.[dev]'`, `pytest -n 4`):

| Metric | Value | Source |
|--------|-------|--------|
| Tests collected | 2,735 | `pytest --collect-only -q` |
| Passed / skipped / failed | 2,732 / 5 / 1 | `pytest -n 4` (33 s) |
| Line+branch coverage of `md_evals` | 84.27% | `coverage.json` from the same run |
| Python modules in `md_evals/` | 88 | `find md_evals -name '*.py'` |
| Test files in `tests/` | 98 | `find tests -name 'test_*.py'` |

Passed + skipped + failed adds up to 2,738 rather than the 2,735 collected because three offline test modules (`test_bridge_adapter.py`, `test_context_broker_offline.py`, `test_captured_context_runner.py`) skip themselves at module level (`pytest.skip(..., allow_module_level=True)`), so their tests are not collected but the three modules count as skipped. The other 2 skipped are tests marked `skipif` without `GITHUB_TOKEN`.

The one failure is `tests/test_cli.py::TestVersionCommand::test_version_output_format`. In this environment Rich colors the version string (`0.3.0` is split by ANSI codes), so the substring assertion fails.


## Impact

Verifiable today: the repository is public, MIT-licensed, and has CI on Python 3.12 and 3.13 (`.github/workflows/test-parallel.yml`).

## Limits

- Not on PyPI; source install only.
- Status is `Alpha`.
- No published benchmark of evaluation outcomes yet (see Results).
- One failing test in the environment above (color codes).
- `CHANGELOG.md` has no `0.3.0` entry (its latest dated release is `0.2.0`).
- Coverage is 84.27%; `pytest.ini` has a commented-out `--cov-fail-under=96`.
- The web app and server are optional and are not covered by the CLI package install. `apps/server/tests/` has 4 test files;.
- `md-evals export` expects the `EvalResult` JSON schema, which `run --output json` does not write.
- No screenshots or GIFs of the CLI or web app are included yet.

## Development

```bash
uv sync --extra dev && source .venv/bin/activate
pytest -n 4
pytest -m unit
pytest --cov=md_evals --cov-report=term-missing
```

Testing docs: [docs/TESTING.md](docs/TESTING.md), [docs/TEST_QUICK_REFERENCE.md](docs/TEST_QUICK_REFERENCE.md).

## Project structure

```text
md_evals/            # CLI package
├── cli.py           # Typer entrypoint
├── config.py        # eval.yaml loading, wildcard expansion
├── engine.py        # execution and A/B comparison
├── evaluator.py     # regex / exact-match / LLM-as-judge
├── llm.py           # LiteLLM adapter
├── linter.py, precheck.py, rubric.py, scoring.py
├── three_phase.py   # Structure → Analyze → Generate
├── workspace.py     # isolated task execution
├── analytics.py, dashboard.py, export.py, suites.py, plugin_eval.py
├── graders/         # deterministic graders
├── mission/         # mission suites + regression tracking
├── pipeline/        # probes, detectors, stages
└── providers/       # GitHub Models provider
apps/web, apps/server  # optional frontend and API
tests/, docs/, openspec/
```

## Documentation

[Quick start](docs/guide/quick-start.md) · [Configuration](docs/guide/configuration.md) · [Evaluators](docs/guide/evaluators.md) · [GitHub Models setup](docs/guide/github-models-setup.md) · [Environment](docs/reference/environment.md) · [Exit codes](docs/reference/exit-codes.md) · [Examples](docs/examples/) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [Code of conduct](CODE_OF_CONDUCT.md)

License: [MIT](LICENSE)
