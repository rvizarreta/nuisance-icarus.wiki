# Multi-generator `nuisflat` runbook

End-to-end instructions for running `nuisflat` on each generator sample, then downloading the outputs to the local Google Drive workspace.

## Status

| Generator | Status | Blocker |
| --- | --- | --- |
| GENIE CV (`AR23_20i_00_000`) | Done | — |
| GiBUU | Done | — |
| GENIE LQCD (`AR23_20i_01_000`) | Ready to run | Raw files on `/pnfs`, current build works |
| NuWro | Blocked | Needs NuWro install + rebuild with `-DNuWro_ENABLED=ON` |
| NEUT | Blocked (build) | Raw files on `/pnfs`; needs NEUT install + rebuild |
| GENIE MINERvA (`AR23_20i_02_000`) | Blocked | No raw `.root` files anywhere — only Jaesung's `.nuisflat.root` |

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

### 4a. GENIE + GiBUU + GENIE LQCD (current — works now)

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
> The exact cmake variable name for the NuWro install location is unknown — common variants are `NUWRO`, `NUWRO_ROOT`, or `NuWro_DIR`. Check `nuisance-icarus/cmake/` before running.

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
source process_genie.sh        # GENIE CV       — done
source process_gibuu.sh        # GiBUU          — done
source process_genie_lqcd.sh   # GENIE LQCD     — ready (reads from /pnfs)
source process_nuwro.sh        # NuWro          — requires build 4b
source process_neut.sh         # NEUT           — requires build 4c (reads from /pnfs)
```

> [!NOTE]
> `process_genie_lqcd.sh` and `process_neut.sh` read raw files from `/pnfs` (tape-backed). On first access, files may need to be staged from tape — expect a wait before the first nuisflat call starts.

## 7. Test download (one file each)

> [!NOTE]
> GiBUU file index starts at `1000`, not `0`. All other generators start at `0`.

### GENIE CV — numu

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/GENIE/fhc_Nu14/output_GENIE_0.nuisflat.root" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/GENIE/tests-numu/"
```

### GENIE CV — numubar

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/GENIE/fhc_Nu-14/output_GENIE_0.nuisflat.root" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/GENIE/tests-numubar/"
```

### GENIE LQCD — numu

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/GENIE/AR23_20i_01_000/fhc_Nu14/output_GENIE_0.nuisflat.root" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/GENIE_LQCD/tests-numu/"
```

### GENIE LQCD — numubar

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/GENIE/AR23_20i_01_000/fhc_Nu-14/output_GENIE_0.nuisflat.root" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/GENIE_LQCD/tests-numubar/"
```

### GiBUU — numu

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/GiBUU/fhc_Nu14/output_GiBUU_1000.nuisflat.root" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/GiBUU/tests-numu/"
```

### GiBUU — numubar

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/GiBUU/fhc_Nu-14/output_GiBUU_1000.nuisflat.root" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/GiBUU/tests-numubar/"
```

### NuWro — numu (after build 4b)

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/NuWro/fhc_Nu14/output_NuWro_0.nuisflat.root" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/NuWro/tests-numu/"
```

### NuWro — numubar (after build 4b)

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/NuWro/fhc_Nu-14/output_NuWro_0.nuisflat.root" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/NuWro/tests-numubar/"
```

### NEUT — numu (after build 4c)

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/NEUT/fhc_Nu14/output_NEUT_0.nuisflat.root" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/NEUT/tests-numu/"
```

### NEUT — numubar (after build 4c)

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/NEUT/fhc_Nu-14/output_NEUT_0.nuisflat.root" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/NEUT/tests-numubar/"
```

## 8. Full downloads

> [!WARNING]
> GiBUU has ~2142 files in `fhc_Nu14` and ~1600 in `fhc_Nu-14`. Expect a long transfer.

### GENIE CV — numu

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/GENIE/fhc_Nu14/*" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/GENIE/fhc_Nu14/"
```

### GENIE CV — numubar

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/GENIE/fhc_Nu-14/*" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/GENIE/fhc_Nu-14/"
```

### GENIE LQCD — numu

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/GENIE/AR23_20i_01_000/fhc_Nu14/*" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/GENIE_LQCD/fhc_Nu14/"
```

### GENIE LQCD — numubar

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/GENIE/AR23_20i_01_000/fhc_Nu-14/*" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/GENIE_LQCD/fhc_Nu-14/"
```

### GiBUU — numu

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/GiBUU/fhc_Nu14/*" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/GiBUU/fhc_Nu14/"
```

### GiBUU — numubar

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/GiBUU/fhc_Nu-14/*" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/GiBUU/fhc_Nu-14/"
```

### NuWro — numu (after build 4b)

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/NuWro/fhc_Nu14/*" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/NuWro/fhc_Nu14/"
```

### NuWro — numubar (after build 4b)

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/NuWro/fhc_Nu-14/*" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/NuWro/fhc_Nu-14/"
```

### NEUT — numu (after build 4c)

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/NEUT/fhc_Nu14/*" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/NEUT/fhc_Nu14/"
```

### NEUT — numubar (after build 4c)

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/NEUT/fhc_Nu-14/*" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/NEUT/fhc_Nu-14/"
```

## Open questions

1. **GENIE MINERvA raw files** — `AR23_20i_02_000` has only `.nuisflat.root` files both on `/exp` and `/pnfs`. Awaiting response from Jaesung on whether raw GENIE files exist somewhere.
2. **NuWro install** — confirm with Jaesung whether a shared NuWro install exists on the GPVM before building from source.
3. **NEUT private repo access** — need to contact NEUT authors via `https://github.com/neut-devel/neut`.