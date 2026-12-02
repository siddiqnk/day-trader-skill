# Repository Guidelines

## Project Structure & Module Organization

This repository contains 11 standalone Claude skills. Each `trader-*` directory includes its `SKILL.md` instructions and a Python command-line tool, with example configuration files where needed. The tools share runtime state under the generated `trader/` directory; do not commit personal configuration, credentials, or live trading data. `tests/` contains the unittest suite and offline fixtures. `.claude-plugin/` contains Claude Code marketplace metadata. `README.md` documents installation, workflows, and commands.

## Build, Test, and Development Commands

The tools use Python 3.8+ and the standard library; no package installation or build step is required. Run commands from the repository root. Examples:

- `python3 trader-scanner/scan.py universe` lists the supported stock universe.
- `python3 trader-entry/entry.py check TSLA --setup orb` checks an opening-range setup.
- `python3 -m unittest discover -s tests -v` runs the full offline test suite.

Use fixture-backed tests for changes to data parsing and trading calculations. Avoid relying on live market endpoints in tests.

## Coding Style & Naming Conventions

Follow the existing Python style: four-space indentation, descriptive `snake_case` names, and small standard-library-only modules. Keep each skill's implementation and documentation in its matching `trader-*` directory. Name tests `test_<area>.py`; use representative fixture names that identify the data source and symbol or scenario. Preserve existing command-line arguments and JSON output shapes unless the change explicitly updates their documentation and tests.

## Testing Guidelines

The project uses Python's built-in `unittest`. Add or update offline fixtures for behavior that depends on external data, and include regression tests for corrected edge cases. Run the full suite with the command above before submitting; no coverage threshold or separate linter is configured.

## Commit & Pull Request Guidelines

The provided source snapshot has no Git history to establish a commit convention. Use a short imperative commit subject, such as `Handle empty quote responses`. Pull requests should explain the user-visible change, list affected skills, include test results, and note any changes to CLI behavior, configuration, generated files, or external data requests. Link related issues when applicable.

## Security & Configuration

Keep brokerage keys and other secrets in environment variables, never in source files or fixtures. SEC requests require a descriptive `SEC_USER_AGENT` or `trader/config.json` setting. Preserve paper-trading defaults and explicit user approval for any broker order flow.