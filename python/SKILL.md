---
name: python
description: Python programming guidelines. Use the skill to understand local coding conventions when you are working with a Python codebase
---

Python is used throughout IBEX in a variety of non-performance-critical components.

# Packaging and dependencies

Newer developments use `uv` as the project/environment tool; `setuptools` + `setuptools_scm` as the build backend (per the template). Metadata for new projects should be in `pyproject.toml`. The team does not use conda. Dependency mechanisms should remain compatible with plain `pip` - avoid using `uv`-specific functionality.

Some older projects use older `requirements.txt`, `setup.py`, or other Python dependency mechanisms.

Where libraries are general purpose, could be useful cross-facility, or may be used by users, they are published to pypi.

Libraries generally aim to support three recent python versions, approximately in line with [SPEC0](https://scientific-python.org/specs/spec-0000/). There is typically a 6-12 month delay on us being able to adopt a brand-new Python version, while our upstream dependencies implement support.

# Uktena python distribution

[Uktena](https://github.com/isiscomputingGroup/uktena) is the name of the python distribution plus list of dependencies under which user scripts and many of our processes currently run. The project is generally aiming to move *away* from the approach, in favour of `uv`-managed virtual environments, but the transition is not complete and many processes still run under `Uktena`. Uktena is simply a Python distribution pre-configured with [a number of common dependencies](https://github.com/ISISComputingGroup/uktena/blob/main/package_builder/requirements.txt).

# Jython

Jython is **exclusively used in embedded scripts used by `.opi` files**, in the [`ibex_gui` repository](https://github.com/isiscomputingGroup/ibex_gui). Jython is limited to Python 2. We always aim to write as little Jython scripting as possible; prefer CS-Studio "rules" over scripts wherever possible.

# Linting / formatting

Linting and formatting are via `ruff format`, `ruff check`, and `pyright`. Where a project does not have its own explicit configuration, it will generally use the [reusable-workflows configuration](https://github.com/ISISComputingGroup/reusable-workflows/blob/main/ruff.toml).

For older Python code, CI is set up to check **pull request diffs** for ruff/pyright violations. Older code may not meet the standards yet.

Newer Python code should be set up to check the **entire project** on each PR.

# CI

- CI for Python libraries, and for ruff/pyright linting, is in Github actions.
- CI for the Uktena distribution is in Jenkins.
- CI for some Python projects embedded under `c:\instrument\apps\epics` is run in Jenkins as part of the `EPICS` build, triggered by a `make` step.

# Unit tests

- Older code generally uses `unittest`.
- Newer code generally uses `pytest`.

# System tests

IBEX contains a number of "system test" repositories run in Python. These repositories are not necessarily testing underlying Python code, but the tests are written in Python:
- [IOC Test Framework](https://github.com/isiscomputingGroup/epics-ioc_test_framework): this is based on the `unittest` library, and configures an IBEX IOC and LeWiS emulator to run against each other and then asserts their behaviour. The primary item under test is the IOC.
- [`system_tests`](https://github.com/ISISComputingGroup/system_tests): high-level system tests of top-level IBEX functionality.
- [ConfigChecker / InstrumentChecker](https://github.com/isiscomputingGroup/InstrumentChecker): asserts that the state of instrument configurations is expected. Based on `unittest`.
- [Squish](https://github.com/ISISComputingGroup/System_Tests_UI_E4): UI testing using the SQUISH commercial library.

# EPICS libraries

A variety of EPICS binding libraries are used. The important invariant is that they all use the same `epicscorelibs` underneath:
- https://github.com/ISISComputingGroup/cachannel (sync EPICS CA)
- https://github.com/diamondLightSource/aioca (async EPICS CA)
- https://github.com/isiscomputingGroup/pcaspy (EPICS CA server; our fork uses https://github.com/isiscomputingGroup/epicscorelibs_pcas to ensure it builds against `epicscorelibs`)
- https://github.com/epics-base/p4p (PVA client/server, both sync and async)

At the user level, EPICS functionality is exposed via:
- `genie_python`: https://github.com/isiscomputingGroup/genie
- `ibex_bluesky_core`: https://github.com/isiscomputingGroup/ibex_bluesky_core

# Documentation

Documentation for libraries is built using `sphinx`, and exported to github pages. High-level documentation is in https://github.com/isiscomputingGroup/ibex_developers_manual or https://github.com/isiscomputingGroup/ibex_user_manual.

# Releases

For libraries, releases are triggered by a git tag. The git tag will then trigger CI, pypi publishing, and a Github release.

For code under `c:\instrument\apps\epics`, the code is released as part of a main IBEX release.

# Repository template

A `copier` template for what a new repository "should" look like is available at https://github.com/isiscomputingGroup/copier_template. This encodes our current standards for how a new project should be laid out. Not all existing code will necessarily follow this template.
