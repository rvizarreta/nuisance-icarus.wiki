End-to-end instructions for running `nuisflat` on each generator sample, then downloading the outputs to the local Google Drive workspace.

## Status

| Generator | Status | Notes |
| --- | --- | --- |
| GENIE CV (`AR23_20i_00_000`) | Done | — |
| GiBUU | Done | — |
| GENIE LQCD (`AR23_20i_01_000`) | Done | — |
| NuWro | Done | — |
| GENIE MINERvA (`AR23_20i_02_000`) | Done | — |
| NEUT | Blocked (build) | Raw files on `/pnfs`; needs NEUT install + rebuild |

---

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

## 4. Build NuWro (one-time)

NuWro must be built before `nuisance-icarus` can be configured with NuWro support.

### 4a. Clone NuWro 25.11

```bash
cd /exp/icarus/app/users/rvizarr/nuisance-icarus
git clone -b nuwro_25.11 https://github.com/NuWro/nuwro.git
```

### 4b. Build NuWro

NuWro uses a plain `Makefile`. ROOT and PYTHIA6 are provided by UPS after `setup genie`. The Makefile variable `ROOTEGPythia6_ROOT` must be overridden because `libEGPythia6.so` (in `$ROOTSYS/lib`) and `libPythia6.so` (in the PYTHIA6 UPS product) live in different directories.

```bash
cd nuwro
make \
  "LDFLAGS=`${ROOTSYS}/bin/root-config --libs` \
  -L${ROOTSYS}/lib \
  -L${PYTHIA6_LIBRARY} \
  -Wl,-rpath,${PYTHIA6_LIBRARY} \
  -lEGPythia6 -lPythia6 -lGeom -lMinuit -lgfortran" \
  ROOTEGPythia6_ROOT=${ROOTSYS}
```

Output goes to `bin/`. Key file: `bin/event1.so` (ROOT dictionary for NuWro's event format).

## 5. Configure the `nuisance-icarus` build

`nuisance-icarus` does not ship a `FindNuWro.cmake`. Write one manually before running cmake:

```bash
cat > /exp/icarus/app/users/rvizarr/nuisance-icarus/nuisance-icarus/cmake/Modules/FindNuWro.cmake << 'EOF'
# FindNuWro.cmake — NuWro built with make (no lib prefix on event1.so)
find_path(NuWro_INC_DIR
  NAMES event1.h
  HINTS ${NUWRO} $ENV{NUWRO}
  PATH_SUFFIXES src
  NO_DEFAULT_PATH
)
if(NUWRO)
  set(NuWro_event1_LIBRARY "${NUWRO}/bin/event1.so" CACHE FILEPATH "NuWro event1 library")
elseif(DEFINED ENV{NUWRO})
  set(NuWro_event1_LIBRARY "$ENV{NUWRO}/bin/event1.so" CACHE FILEPATH "NuWro event1 library")
endif()
include(FindPackageHandleStandardArgs)
find_package_handle_standard_args(NuWro REQUIRED_VARS NuWro_INC_DIR NuWro_event1_LIBRARY)
if(NuWro_FOUND AND NOT TARGET NuWro::All)
  add_library(NuWro::All IMPORTED SHARED)
  set_target_properties(NuWro::All PROPERTIES
    IMPORTED_LOCATION             ${NuWro_event1_LIBRARY}
    INTERFACE_INCLUDE_DIRECTORIES ${NuWro_INC_DIR}
  )
endif()
EOF
```

> [!NOTE]
> `nuisance-icarus`'s `CMakeLists.txt` appends `-DNuWro_ENABLED` to `CONFIG_COMPILE_DEFINTIONS` but only passes it to the `BuildDynamicSample` script — not to the cmake target compilation. The `-DCMAKE_CXX_FLAGS` workaround below forces the flag into all compiled translation units.

### 5a. GENIE + GiBUU (no NuWro/NEUT)

```bash
cd /exp/icarus/app/users/rvizarr/nuisance-icarus/build
rm -f CMakeCache.txt
cmake ../nuisance-icarus \
  -DGENIE_ENABLED=ON \
  -DProb3plusplus_ENABLED=OFF \
  -Dnusystematics_ENABLED=OFF \
  -DNuWro_ENABLED=OFF
```

### 5b. + NuWro

```bash
cd /exp/icarus/app/users/rvizarr/nuisance-icarus/build
rm -f CMakeCache.txt
cmake ../nuisance-icarus \
  -DGENIE_ENABLED=ON \
  -DProb3plusplus_ENABLED=OFF \
  -Dnusystematics_ENABLED=OFF \
  -DNuWro_ENABLED=ON \
  -DNuWro=ON \
  -DNUWRO=/exp/icarus/app/users/rvizarr/nuisance-icarus/nuwro \
  -DCMAKE_CXX_FLAGS="-DNuWro_ENABLED -I/exp/icarus/app/users/rvizarr/nuisance-icarus/nuwro/src"
```

### 5c. + NEUT (pending NEUT install)

```bash
# NOT YET RUNNABLE — requires NEUT source access from authors + install
cd /exp/icarus/app/users/rvizarr/nuisance-icarus/build
rm -f CMakeCache.txt
cmake ../nuisance-icarus \
  -DGENIE_ENABLED=ON \
  -DProb3plusplus_ENABLED=OFF \
  -Dnusystematics_ENABLED=OFF \
  -DNuWro_ENABLED=ON \
  -DNuWro=ON \
  -DNUWRO=/exp/icarus/app/users/rvizarr/nuisance-icarus/nuwro \
  -DCMAKE_CXX_FLAGS="-DNuWro_ENABLED -I/exp/icarus/app/users/rvizarr/nuisance-icarus/nuwro/src" \
  -DNEUT_ENABLED=ON \
  -DNEUT_ROOT=/path/to/neut/install
```

> [!WARNING]
> The exact cmake variable name for the NEUT install path is unknown — check `nuisance-icarus/cmake/` for which one is expected.

## 6. Build and install

```bash
make install
source Linux/setup.sh
cd ../nuisance-icarus/cards
```

## 7. Run processing

```bash
source process_genie.sh        # GENIE CV          — done
source process_gibuu.sh        # GiBUU             — done
source process_genie_lqcd.sh   # GENIE LQCD        — ready (reads from /pnfs)
source process_nuwro.sh        # NuWro             — waiting on Jaesung
source process_neut.sh         # NEUT              — requires build 5c
```

> [!NOTE]
> `process_genie_lqcd.sh` and `process_neut.sh` read from `/pnfs` (tape-backed). Files may need to be staged on first access — expect a delay before the first nuisflat call starts.

> [!NOTE]
> NuWro requires `regennuwro=1` in `GENIE.card` because Jaesung's files do not contain embedded flux/xsec histograms. Add `<config regennuwro='1'/>` before running `process_nuwro.sh`.

## 8. Test download (one file each)

> [!NOTE]
> GiBUU file index starts at `1`, not `0`. All other generators start at `0`.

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
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/GENIE_LQCD/fhc_Nu14/output_GENIE_0.nuisflat.root" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/GENIE_LQCD/tests-numu/"
```

### GENIE LQCD — numubar

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/GENIE_LQCD/fhc_Nu-14/output_GENIE_0.nuisflat.root" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/GENIE_LQCD/tests-numubar/"
```

### GiBUU — numu

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/GiBUU/fhc_Nu14/output_GiBUU_1.nuisflat.root" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/GiBUU/tests-numu/"
```

### GiBUU — numubar

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/GiBUU/fhc_Nu-14/output_GiBUU_1.nuisflat.root" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/GiBUU/tests-numubar/"
```

### NuWro — numu (after Jaesung updates files)

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/NuWro/fhc_Nu14/output_NuWro_0.nuisflat.root" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/NuWro/tests-numu/"
```

### NuWro — numubar (after Jaesung updates files)

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/NuWro/fhc_Nu-14/output_NuWro_0.nuisflat.root" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/NuWro/tests-numubar/"
```

### NEUT — numu (after build 5c)

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/NEUT/fhc_Nu14/output_NEUT_0.nuisflat.root" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/NEUT/tests-numu/"
```

### NEUT — numubar (after build 5c)

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/NEUT/fhc_Nu-14/output_NEUT_0.nuisflat.root" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/NEUT/tests-numubar/"
```

## 9. Full downloads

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
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/GENIE_LQCD/fhc_Nu14/*" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/GENIE_LQCD/fhc_Nu14/"
```

### GENIE LQCD — numubar

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/GENIE_LQCD/fhc_Nu-14/*" \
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

### NuWro — numu (after Jaesung updates files)

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/NuWro/fhc_Nu14/*" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/NuWro/fhc_Nu14/"
```

### NuWro — numubar (after Jaesung updates files)

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/NuWro/fhc_Nu-14/*" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/NuWro/fhc_Nu-14/"
```

### GENIE MINERvA — numu

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/GENIE_MINERvA/fhc_Nu14/*" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/GENIE_MINERvA/fhc_Nu14/"
```

### GENIE MINERvA — numubar

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/GENIE_MINERvA/fhc_Nu-14/*" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/GENIE_MINERvA/fhc_Nu-14/"
```

### NEUT — numu (after build 5c)

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/NEUT/fhc_Nu14/*" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/NEUT/fhc_Nu14/"
```

### NEUT — numubar (after build 5c)

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/NEUT/fhc_Nu-14/*" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/NEUT/fhc_Nu-14/"
```

## Open questions

1. **NEUT private repo access** — contact NEUT authors via `https://github.com/neut-devel/neut`.