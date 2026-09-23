## About

Philips Dixon and multi-echo Enhanced MR DICOMs for [issue 1038](https://github.com/rordenlab/dcm2niix/pull/1038). Data provided by Martijn Froeling (Ingenia 3T).

Philips Dixon recons (Water/Fat/In-Phase/Out-of-Phase) all report `ComplexImageComponent=MAGNITUDE`; dcm2niix identifies them from the per-frame ImageType tokens `W`/`F`/`IP`/`OP`, adds `_water`/`_fat`/`_inphase`/`_outphase` name suffixes and appends the type to the JSON `ImageType`.

- `701_DIX-Rec-Body` (software 12.3.0): GRE Dixon recon, all four types in one file declaring only 3 dimensions (stale dimension-index carryover).
- `601_TSEDix-Body` (software 5.7.1): TSE Dixon recon, all four types share one TE (must still split into four volumes).
- `604_T2` (software 12.3.0): 13-echo spin-echo. R12 sets the Effective Echo Time dimension index to 0 for every echo; earlier dcm2niix scrambled echoes and slices.

## Running

Run `batch.sh`. It decompresses `In/` and `Ref/`, converts `In/` → `Out/` and diffs against `Ref/`. Requires dcm2niix with the issue 1038 changes (development branch, September 2026).
