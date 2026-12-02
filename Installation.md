# SNES - Installation

## Requirements

Install `make` and either Mamba or Conda. The SNES `Makefile` creates the
software environment from `environment.yml`, installs NES and SNES, and runs
the import and linter tests.

## Quick start

Clone a stable release and run the complete installation target:

```bash
git clone --branch <release-tag> https://github.com/BSC-ES/SNES.git
cd SNES
make full_installation
```

Replace `<release-tag>` with the release tag you want to install. The target
uses Mamba, sets the MPI environment variables, installs the software, and
runs the tests. The Makefile prints the environment path to activate when the
installation finishes.

## Installation options

If Mamba is unavailable, use Conda instead. This target also configures the
MPI environment variables:

```bash
make full_conda_installation
```

For a local installation that does not set the MPI environment variables, use:

```bash
make full_local_installation
```

To choose where the Conda environment is created, set `CONDA_ENV_DIR`. By
default, the Makefile creates it in the current repository directory:

```bash
make full_installation CONDA_ENV_DIR=/path/to/environments
```

For development, use an editable installation in a separate environment:

```bash
make full_installation_for_dev
```

This target names the environment using the `SNES_` prefix and your username,
and installs NES and SNES in editable mode.

## Check the installation

The full installation targets run the import and linter tests. To check the
available commands manually, activate the environment and run:

```bash
snes_monarch -h
snes_esarchive -h
snes_interp -h
```

## Run SNES

Create a configuration file and variables CSV using the [User guide](User-guide),
then run:

```bash
snes_monarch -c /absolute/path/SNES.ini
```

For MPI runs, use the launcher and process count appropriate for the allocated
resources and the target system.
