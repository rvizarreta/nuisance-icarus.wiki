# Multi-generator `nuisflat` runbook

End-to-end instructions for running `nuisflat` on each generator sample, then downloading the outputs to the local Google Drive workspace.

## Status

| Generator | Status | Blocker |
| --- | --- | --- |
| GENIE CV (`AR23_20i_00_000`) | Ready | — |
| GiBUU | Ready | — (current build supports it) |
| NuWro | Blocked | Needs NuWro install + rebuild with `-DNuWro_ENABLED=ON` |
| NEUT | Blocked | Needs NEUT source (private repo) + install + rebuild |
| GENIE LQCD (`AR23_20i_01_000`) | Blocked | No raw `.root` files on disk (only `.nuisflat.root` from Jaesung) |
| GENIE MINERvA (`AR23_20i_02_000`) | Blocked | Same as LQCD |

## 1. Enter SL7 container

```bash
tmux new -s nuisance   # or: tmux attach -t nuisance
sh /exp/$(id -ng)/data/users/vito/podman/start_SL7dev_jsl.sh
```

## 2. Work area

```bash
cd /exp/icarus/app/users/rvizarr/nuisance-icarus
```

## 3. SBN environment

```bash
source /cvmfs/icarus.opensciencegrid.org/products/icarus/setup_icarus.sh
setup genie v3_04_00 -q e20:prof
setup cmake v3_21_4
```

## 4. Configure the build

GiBUU does **not** need its own cmake flag — its native input handler is compiled in by default. NuWro and NEUT each require an external install and the corresponding `*_ENABLED=ON` flag.

```bash
cd build
```

### 4a. GENIE + GiBUU (current — works now)

```bash
cmake ../nuisance-icarus \
  -DGENIE_ENABLED=ON \
  -DProb3plusplus_ENABLED=OFF \
  -Dnusystematics_ENABLED=OFF \
  -DNuWro_ENABLED=OFF
```

### 4b. + NuWro (pending NuWro install)

```bash
# NOT YET RUNNABLE — requires a NuWro install path
cmake ../nuisance-icarus \
  -DGENIE_ENABLED=ON \
  -DProb3plusplus_ENABLED=OFF \
  -Dnusystematics_ENABLED=OFF \
  -DNuWro_ENABLED=ON \
  -DNUWRO=/path/to/nuwro/install
```

> [!WARNING]
> I don't know the exact cmake variable name this `nuisance-icarus` fork uses for the NuWro install location — common variants are `NUWRO`, `NUWRO_ROOT`, or `NuWro_DIR`. Check `nuisance-icarus/cmake/` for which one is expected before running.

### 4c. + NEUT (pending NEUT install)

```bash
# NOT YET RUNNABLE — requires NEUT source access from authors + install
cmake ../nuisance-icarus \
  -DGENIE_ENABLED=ON \
  -DProb3plusplus_ENABLED=OFF \
  -Dnusystematics_ENABLED=OFF \
  -DNEUT_ENABLED=ON \
  -DNEUT_ROOT=/path/to/neut/install
```

> [!WARNING]
> Same caveat as NuWro regarding the exact cmake variable name.

## 5. Build and install

```bash
make install
source Linux/setup.sh
cd ../nuisance-icarus/cards
```

## 6. Run processing

Pick the script for the generator:

```bash
source process_genie.sh    # GENIE CV  — works now
source process_gibuu.sh    # GiBUU     — works now
source process_nuwro.sh    # NuWro     — requires build 4b
source process_neut.sh     # NEUT      — requires build 4c
```

## 7. Test download (one file each)

Smoke-test one file per flux direction before pulling the full set. Local Google Drive layout uses one subdir per generator: `Generators/<GEN>/{tests-numu, tests-numubar, fhc_Nu14, fhc_Nu-14}/`.

> [!NOTE]
> The GiBUU file index starts at `1000`, not `0`. All other generators start at `0`.

### GENIE CV

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/GENIE/fhc_Nu14/output_GENIE_0.nuisflat.root" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/GENIE/tests-numu/"

scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/GENIE/fhc_Nu-14/output_GENIE_0.nuisflat.root" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/GENIE/tests-numubar/"
```

### GiBUU

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/GiBUU/fhc_Nu14/output_GiBUU_1000.nuisflat.root" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/GiBUU/tests-numu/"

scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/GiBUU/fhc_Nu-14/output_GiBUU_1000.nuisflat.root" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/GiBUU/tests-numubar/"
```

### NuWro (after build 4b)

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/NuWro/fhc_Nu14/output_NuWro_0.nuisflat.root" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/NuWro/tests-numu/"

scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/NuWro/fhc_Nu-14/output_NuWro_0.nuisflat.root" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/NuWro/tests-numubar/"
```

### NEUT (after build 4c)

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/NEUT/fhc_Nu14/output_NEUT_0.nuisflat.root" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/NEUT/tests-numu/"

scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/NEUT/fhc_Nu-14/output_NEUT_0.nuisflat.root" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/NEUT/tests-numubar/"
```

## 8. Full downloads

> [!WARNING]
> GiBUU has ~2142 files in `fhc_Nu14` and ~1600 in `fhc_Nu-14`. Expect a long transfer.

### GENIE CV

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/GENIE/fhc_Nu14/*" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/GENIE/fhc_Nu14/"

scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/GENIE/fhc_Nu-14/*" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/GENIE/fhc_Nu-14/"
```

### GiBUU

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/GiBUU/fhc_Nu14/*" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/GiBUU/fhc_Nu14/"

scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/GiBUU/fhc_Nu-14/*" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/GiBUU/fhc_Nu-14/"
```

### NuWro (after build 4b)

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/NuWro/fhc_Nu14/*" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/NuWro/fhc_Nu14/"

scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/NuWro/fhc_Nu-14/*" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/NuWro/fhc_Nu-14/"
```

### NEUT (after build 4c)

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/NEUT/fhc_Nu14/*" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/NEUT/fhc_Nu14/"

scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/NEUT/fhc_Nu-14/*" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/NEUT/fhc_Nu-14/"
```

## Open questions

1. **GENIE LQCD / MINERvA raw files** — Jaesung's directories under `AR23_20i_01_000` and `AR23_20i_02_000` contain only `.nuisflat.root` outputs (from his own signal definition). Awaiting response on whether raw GENIE files are available so a re-run with the patched `ICARUS_1muNp0pi_IsSignal` is possible.
2. **NuWro install path** — confirm with Jaesung whether a shared NuWro install exists on the GPVM before building from source.
3. **NEUT private repo access** — need to email NEUT authors per Jaesung's pointer to `https://github.com/neut-devel/neut`.