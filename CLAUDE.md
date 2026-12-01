# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A clone of `GBTSpectroscopy/gbtpipe` (`origin`), checked out inside the GBT Pelican project (`../`, see `../CLAUDE.md`). It is a fork of NRAO's `gbt-pipeline`, adapted for ARGUS (W-band, 16-beam) vane calibration of VEGAS OTF mapping data, plus an OTF gridder that builds spectral cubes.

The parent project does **not** use this clone: `../pyproject.toml` installs `gbtpipe` from GitHub via uv into `../.venv`. Edits here only take effect after pushing upstream and re-locking the parent (`uv lock --upgrade-package gbtpipe`), or by installing this clone into the venv explicitly (`uv pip install -e .` from here). The parent project currently imports only `Weather` and `PipeLogging` (in `../tsys_dysh.py`).

## Build / test / docs

- Astropy affiliated-package template (old style): `setup.py` + `setup.cfg` + `setuptools_scm` (writes `gbtpipe/version.py`, git-ignored). `install_requires` lists only `astropy`, but real imports need `numpy`, `scipy`, `matplotlib`, `fitsio`, `blessings`, `spectral_cube`, `radio_beam`; `pyspeckit` (ammonia baselines) and `cygrid` (`CyGridding`) are optional.
- No real tests: `gbtpipe/tests/` holds only template boilerplate. `pytest` config lives in `setup.cfg` (`doctest_plus` enabled). Verify changes by importing, e.g. `python -c "import gbtpipe, gbtpipe.ArgusCal, gbtpipe.Preprocess"` (the `pyspeckit not found` warning is harmless).
- `docs/` is an empty Sphinx skeleton.

## Architecture

Two layers that share the SDFITS-row abstractions:

1. **Inherited NRAO pipeline core** (mostly unchanged from upstream): `SdFitsIO` (parses the raw `.index` file into a row list per scan/window/feed/pol), `ObservationRows`, `Integration`/`ConvenientIntegration`, `Calibration` (Tcal/Tsys/Ta*/opacity math), `Weather` (zenith opacity from GBO weather coefficients), `MappingPipeline`, `PipeLogging`, `commandline`, `settings`, and `gbt_pipeline.py` (`initParameters`, `calibrate_file`, `runPipeline`).
2. **ARGUS / OTF additions**:
   - `ArgusCal.calscans(inputdir, start, stop, refscans, ...)`: main entry point. Builds pipeline params with `initParameters`, gets Tsys from vane scans (`gettsys`), then for each feed/pol/window selects OFF samples with an `OffSelector` function (`RowEnds`, `SpatialMask`, `SpatialSpectralMask`, `ZoneOfAvoidance`, `NoMask`) and removes them with `doOnOff`/`doOnOffAggregated` by `OffType` (`'linefit'`, `'median'`, `'median2d'`, `'PCA'`). Writes calibrated per-feed SDFITS to `outdir`. Supports `nProc` multiprocessing.
   - `Preprocess.preprocess(filename, ...)`: per-file baselining (window strategies from `Baseline`), RMS/ripple/spike flagging, Doppler frame shifting, before gridding.
   - `Gridding.griddata(filelist, ...)`: OTF gridding (default `jincGrid` kernel, also `gaussGrid`) to a FITS cube via `spectral_cube`; `autoHeader` derives the WCS. `postConvolve` smooths a cube. `CyGridding.cygriddata` is a `cygrid` alternative (uses bare `import Baseline`/`import Gridding`, so it only imports from inside the package dir; `__init__` swallows the ImportError).
   - `Baseline`: window selection (`simpleWindow`, `tightWindow`, `maskWindow`, `ammoniaWindow`) and robust Legendre baseline fits; `rebaseline` re-fits a cube.

`gbtpipe/__init__.py` star-imports the core modules plus `Gridding.griddata` and `Baseline`, but **not** `ArgusCal` or `Preprocess`: use `gbtpipe.ArgusCal.calscans` / `gbtpipe.Preprocess.preprocess`. Because of the star imports, names collide freely across modules (e.g. `mad1d` exists in both `Baseline` and `Gridding`).

`Argus.py` is empty. `AIPS/`, `tools/`, `dependencies/` (idlToSdfits, ParselTongue) and `contrib/` (GBT KFPA/NH3 example scripts) are legacy NRAO imaging leftovers, not on the ARGUS path.
