End-to-end instructions for running `nuisflat` on each generator sample, then downloading the outputs to the local Google Drive workspace.

## Status

| Generator | Status |
| --- | --- |
| GENIE CV (`AR23_20i_00_000`) | Re-run with the new signal-definition branches (input moved to `/pnfs`, see section 9) |
| GiBUU | Done with the previous definition, re-run needed |
| GENIE LQCD (`AR23_20i_01_000`) | Done with the previous definition, re-run needed |
| GENIE MINERvA (`AR23_20i_02_000`) | Done with the previous definition, re-run needed |
| GENIE hN2018 (`AR23_20b_00_000`) | Done with the previous definition, re-run needed |
| NuWro | Done with the previous definition, re-run needed |
| NEUT | Done with the previous definition, re-run needed (grid submission required) |

> [!IMPORTANT]
> The flat trees now contain extra branches that morph Howard's signal definition into ours (section 9c), and the final `ICARUS_1muNp0pi_IsSignal` changed (charged pions below 0.087 GeV/c no longer veto). Files made before this change do not have the new branches.

> [!NOTE]
> All generator samples live on `/pnfs/icarus/persistent/users/jskim/Generators/` (tape-backed). The GENIE CV folder used to be under `/exp/icarus/data/users/jskim/Generators/` and was moved; the old path no longer exists. Jaesung's list of the samples is in section 9.0. GENIE hN2018 is the same as GENIE CV (`AR23_20i_00_000`) but with the hN2018 FSI model. NEUT was processed on the grid because the GPVM cannot hold its memory footprint.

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

## 5. Build NEUT (one-time)

NEUT requires access to the private `neut-devel/neut` repository — request from the authors (Yoshinari Hayato, Luke Pickering, Seisho Abe, Clarence Wret).

### 5a. Clone NEUT 6.1.3

```bash
cd /exp/icarus/app/users/rvizarr/nuisance-icarus
git clone -b 6.1.3 https://github.com/neut-devel/neut.git
```

GitHub credentials will be required.

### 5b. Build NEUT

NEUT uses cmake and bundles most dependencies internally (FMT, toml11, Eigen3, NuHepMC, etc.). No PYTHIA shenanigans required.

```bash
cd neut
mkdir build && cd build
cmake ../ -DNEUT_WERROR_ENABLED=OFF
make install
```

> [!NOTE]
> The cmake configure step prompts for an SSH passphrase (to pull NEUT-Data via git). The build itself takes ~20 minutes.

Key files produced:
- `build/Linux/lib/cmake/NEUT/NEUTConfig.cmake` — picked up automatically by `find_package(NEUT)`
- `build/Linux/bin/setup.NEUT.sh` — environment setup

## 6. `FindNuWro.cmake` for `nuisance-icarus` (one-time)

`nuisance-icarus` does not ship a `FindNuWro.cmake`. Write one manually:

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
> `nuisance-icarus`'s `CMakeLists.txt` appends `-DNuWro_ENABLED` to `CONFIG_COMPILE_DEFINTIONS` but only passes it to the `BuildDynamicSample` script — not to cmake targets. The `-DCMAKE_CXX_FLAGS` workaround below forces the flag into all compiled translation units.

## 7. Configure and build `nuisance-icarus`

```bash
source /exp/icarus/app/users/rvizarr/nuisance-icarus/neut/build/Linux/bin/setup.NEUT.sh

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
  -DNEUT_ROOT=/exp/icarus/app/users/rvizarr/nuisance-icarus/neut/build/Linux

make install
source Linux/setup.sh
```

### 7a. Rebuild after editing the source (no re-configure)

After changing `src/MCStudies/GenericFlux_Tester.cxx` or `.h` (for example to add flat-tree branches), do not re-run `cmake`. In a shell with the environment from sections 1 and 3 and the NEUT setup:

```bash
source /exp/icarus/app/users/rvizarr/nuisance-icarus/neut/build/Linux/bin/setup.NEUT.sh
cd /exp/icarus/app/users/rvizarr/nuisance-icarus/build
make install 2>&1 | grep -E "error|Error|\*\*\*"    # empty output = no errors (warnings are normal)
source Linux/setup.sh
```

`make install` rewrites `libInputHandler.so`, which restores the absolute NuWro path. Run section 8 again before any grid job, and re-make the NEUT tarball (section 10a) because it contains the old build.

## 8. Patch `libInputHandler.so` for relocatable NuWro link

`libInputHandler.so` is linked against NuWro with an absolute path baked into the `NEEDED` entry:

```
0x0000000000000001 (NEEDED) Shared library: [/exp/icarus/app/users/rvizarr/nuisance-icarus/nuwro/bin/event1.so]
```

This causes the binary to fail on grid workers (where `/exp/...` is not mounted). Rewrite the `NEEDED` entry to a bare filename using `patchelf`:

```bash
patchelf --replace-needed \
  /exp/icarus/app/users/rvizarr/nuisance-icarus/nuwro/bin/event1.so \
  event1.so \
  /exp/icarus/app/users/rvizarr/nuisance-icarus/build/Linux/lib/libInputHandler.so

# Verify
readelf -d /exp/icarus/app/users/rvizarr/nuisance-icarus/build/Linux/lib/libInputHandler.so | grep event1
# Should now show: [event1.so]
```

> [!IMPORTANT]
> This patch is required for grid jobs. For local GPVM runs, set `LD_LIBRARY_PATH` to include `nuwro/bin` instead.

## 9. Process generators (GPVM-interactive)

GENIE CV / LQCD / MINERvA / hN2018 / GiBUU / NuWro can all be processed interactively on the GPVM. NEUT requires grid (see section 10).

### 9.0 Input samples

Jaesung's samples for ICARUS NuMI fhc, numu (`fhc_Nu14`) and numubar (`fhc_Nu-14`) are all under `/pnfs/icarus/persistent/users/jskim/Generators/`. Some folders also contain his own `*.nuisflat.root` files, but those contain his 1muNp0pi signal definition, so we regenerate the flat trees with our build. The scripts skip his files.

| Sample | Input folder (below `/pnfs/icarus/persistent/users/jskim/Generators/`, then `Target_Ar/fhc_Nu{14,-14}`) | Script |
| --- | --- | --- |
| GENIE AR23_20i CV | `GENIE/AR23_20i_00_000/ICARUS_NuMI/250611_GENIE_1MEvents` | `process_genie.sh` |
| GENIE CV with FA from LQCD | `GENIE/AR23_20i_01_000/ICARUS/260123_3_04_00_AR23_FASeries` | `process_genie_lqcd.sh` |
| GENIE CV with FA from MINERvA | `GENIE/AR23_20i_02_000/ICARUS/260123_3_04_00_AR23_FASeries` | `process_genie_minerva.sh` |
| GENIE hN2018 FSI | `GENIE/AR23_20b_00_000/ICARUS/260604_3_04_00_AR23_hN2018` | `process_genie_hn2018.sh` |
| GiBUU | `GiBUU/r2025_02/ICARUS_NuMI/250728_GiBUU_MoreStatsFromEAF` | `process_gibuu.sh` |
| NuWro 25.11 (FA z-expansion from MINERvA) | `NuWro/25.11/ICARUS/251202_NuWro_BaseCard_1MEvents` | `process_nuwro.sh` |
| NEUT 6.1.3 (RMF for QE) | `NEUT/6.1.3/ICARUS/260510_NEUT_Regen` | `process_neut.sh` (grid, section 10) |

GENIE CV has 10 input files per flux, about 828 MB each, with 1,000,000 events per file.

> [!WARNING]
> `process_genie.sh` and `process_gibuu.sh` used to read from `/exp/icarus/data/users/jskim/Generators/...`. The GENIE CV folder no longer exists there. Point the script at `/pnfs` before running (GiBUU: the path above is from Jaesung's list; check it exists before the full run):
>
> ```bash
> cd /exp/icarus/app/users/rvizarr/nuisance-icarus/nuisance-icarus/cards
> sed -i 's#/exp/icarus/data/users/jskim/Generators/GENIE#/pnfs/icarus/persistent/users/jskim/Generators/GENIE#' process_genie.sh
> sed -i 's#/exp/icarus/data/users/jskim/Generators/GiBUU#/pnfs/icarus/persistent/users/jskim/Generators/GiBUU#' process_gibuu.sh
> grep INPUT_DIR process_genie.sh process_gibuu.sh    # both must now start with /pnfs
> ```

Before re-running a generator, keep the old output so a failed file cannot hide behind it, for example `mv /exp/icarus/data/users/rvizarr/nuisance/GENIE /exp/icarus/data/users/rvizarr/nuisance/GENIE_old_def`.

Every process script calls `nuisflat`, so the shell needs the full environment first. In a fresh shell (inside the SL7 container), run sections 1 and 3, then:

```bash
source /exp/icarus/app/users/rvizarr/nuisance-icarus/neut/build/Linux/bin/setup.NEUT.sh
source /exp/icarus/app/users/rvizarr/nuisance-icarus/build/Linux/setup.sh
export LD_LIBRARY_PATH=/exp/icarus/app/users/rvizarr/nuisance-icarus/nuwro/bin:$LD_LIBRARY_PATH

which nuisflat    # must print a path under build/Linux/bin, otherwise the scripts fail with "nuisflat: command not found"
```

Then run the scripts from the `cards/` directory (they use `-c GENIE.card` as a relative path):

```bash
cd /exp/icarus/app/users/rvizarr/nuisance-icarus/nuisance-icarus/cards

source process_genie.sh          # GENIE CV
source process_gibuu.sh          # GiBUU
source process_genie_lqcd.sh     # GENIE LQCD (reads from /pnfs)
source process_genie_minerva.sh  # GENIE MINERvA (reads from /pnfs)
source process_genie_hn2018.sh   # GENIE hN2018 FSI (reads from /pnfs)
source process_nuwro.sh          # NuWro
```

> [!NOTE]
> Scripts reading from `/pnfs` may pause on first access while files are staged from tape.

> [!NOTE]
> `process_genie_hn2018.sh` is `process_genie_minerva.sh` with the input path changed to `/pnfs/icarus/persistent/users/jskim/Generators/GENIE/AR23_20b_00_000/ICARUS/260604_3_04_00_AR23_hN2018/Target_Ar/fhc_Nu{14,-14}` and the output to `/exp/icarus/data/users/rvizarr/nuisance/GENIE_hN2018/fhc_Nu{14,-14}`. The input directories also contain flat trees made by Jaesung (`*.nuisflat.root`). The script skips them and regenerates the flat trees with the `nuisance-icarus` build.

### 9a. Verify the outputs

The process scripts keep looping when a file fails, and print `Done!` regardless, so check the counts and sizes afterwards. Example for hN2018 (adapt `OUT` and `IN` for other generators):

```bash
OUT=/exp/icarus/data/users/rvizarr/nuisance/GENIE_hN2018
IN=/pnfs/icarus/persistent/users/jskim/Generators/GENIE/AR23_20b_00_000/ICARUS/260604_3_04_00_AR23_hN2018/Target_Ar

for F in fhc_Nu14 fhc_Nu-14; do
  nin=$(ls $IN/$F/output_GENIE_*.root | grep -v nuisflat | wc -l)
  nout=$(ls $OUT/$F/*.nuisflat.root 2>/dev/null | wc -l)
  echo "$F: inputs=$nin outputs=$nout"     # the two numbers must match
done

# smallest outputs, to catch truncated files
ls -S -l $OUT/fhc_Nu14 | tail -3
ls -S -l $OUT/fhc_Nu-14 | tail -3
```

GENIE hN2018: 100 files per flux (`fhc_Nu14` and `fhc_Nu-14`), 100,000 events each. The outputs are about 32 MB (`fhc_Nu14`) and 30.7 MB (`fhc_Nu-14`) per file. The notebook needs `n_files = 100` for both fluxes.

Example for GENIE CV (10 files per flux):

```bash
OUT=/exp/icarus/data/users/rvizarr/nuisance/GENIE
IN=/pnfs/icarus/persistent/users/jskim/Generators/GENIE/AR23_20i_00_000/ICARUS_NuMI/250611_GENIE_1MEvents/Target_Ar
```

Run the same loop as above. `ls` may be aliased to `ls -l` on the GPVM, which adds a `total` line to any `ls | wc -l`; use `ls -1` or the `grep -v nuisflat` form above for exact counts. After a full run, `grep -c "Flattree Generation Complete" <log>` should give 20 when the output was piped to a log with `tee`.

Teardown messages like `Error in <TList::Clear>: A list is accessing an object already deleted` and `0/1000000 events passed selection + binning after reweight` appear after "Flattree Generation Complete" and do not affect the tree.

### 9b. Failure modes (GPVM-interactive)

| Symptom | Cause | Fix |
|---|---|---|
| `bash: nuisflat: command not found` for every file, script finishes immediately with "Done!" | Shell missing the environment (sections 1, 3, 7 and the block at the start of section 9) | Set up the environment, check `which nuisflat`, rerun. Nothing was processed, only empty output directories exist |
| `nuisflat` cannot open `GENIE.card` | Script not started from `cards/` | `cd .../nuisance-icarus/cards` first |
| `GENIE File IsZombie()` / `file ... does not exist` | Input folder moved (GENIE CV left `/exp` for `/pnfs`) | Check the path with `ls`, update `INPUT_DIR1/2` in the script (section 9.0) |
| Old branches only, new `_Howard`/`_muonChanged`/`_protonChanged` missing | Output made before the rebuild, or the old build is still being sourced | Rebuild (section 7a), `source build/Linux/setup.sh`, re-run |

### 9c. Signal-definition branches in the flat tree

`FlatTree_VARS` has, besides `ICARUS_1muNp0pi_IsSignal`, three branches that change one requirement per step from Howard's CC0piNp definition to ours:

| Branch | Requirement changed from the previous step |
| --- | --- |
| `ICARUS_1muNp0pi_IsSignal_Howard` | Howard: muon 0.226 < p < 0.8 GeV/c, leading proton 0.4 < p < 1.0 GeV/c, no pi+- or pi0 at any momentum |
| `ICARUS_1muNp0pi_IsSignal_muonChanged` | Muon upper bound (0.8 GeV/c) removed |
| `ICARUS_1muNp0pi_IsSignal_protonChanged` | Leading proton p > 0.31 GeV/c, no upper bound |
| `ICARUS_1muNp0pi_IsSignal` | Charged pions vetoed only above 0.087 GeV/c (KE > 25 MeV); pi0 always vetoed |

All steps also require at least one proton, no photon above 10 MeV and no other mesons or strange/charm baryons.

> [!NOTE]
> The muon upper bound of 0.8 GeV/c in the Howard step is not in Howard's technote, which lists only p_mu > 226 MeV/c. Confirm it before using the `_Howard` and `_muonChanged` branches.

Reference counts from `output_GENIE_0.nuisflat.root`, `fhc_Nu14` (1,000,000 entries): `_Howard` 121,707; `_muonChanged` 282,088; `_protonChanged` 398,240; `IsSignal` 402,945. The counts must not decrease down that list.

```bash
root -l -b -q -e '
TFile f("/tmp/test_genie.nuisflat.root");
TTree *t = (TTree*)f.Get("FlatTree_VARS");
std::cout << "entries " << t->GetEntries() << std::endl;
const char* b[] = {"Howard","muonChanged","protonChanged"};
for (auto s : b) std::cout << s << " " << t->GetEntries(Form("ICARUS_1muNp0pi_IsSignal_%s",s)) << std::endl;
std::cout << "final " << t->GetEntries("ICARUS_1muNp0pi_IsSignal") << std::endl;
'
```

## 10. Process NEUT (grid submission)

NEUT files are 2.3 GB each — too large for interactive GPVM memory. Submit to HTCondor instead.

### 10a. Prepare the tarball (one-time, ~6.4 GB)

```bash
# Inside SL7
cd /exp/icarus/app/users/rvizarr/nuisance-icarus
mkdir -p /pnfs/icarus/scratch/users/rvizarr/neut_nuisflat/tars
mkdir -p /pnfs/icarus/scratch/users/rvizarr/neut_nuisflat/output/fhc_Nu14
mkdir -p /pnfs/icarus/scratch/users/rvizarr/neut_nuisflat/output/fhc_Nu-14

# Stream directly to /pnfs (avoids home-directory quota issues)
tar czf /pnfs/icarus/scratch/users/rvizarr/neut_nuisflat/tars/neut_nuisflat_builds.tar.gz \
    build/Linux \
    nuwro/bin \
    nuwro/src \
    neut/build/Linux \
    nuisance-icarus/cards/GENIE.card

# Integrity check
tar tzf /pnfs/icarus/scratch/users/rvizarr/neut_nuisflat/tars/neut_nuisflat_builds.tar.gz | wc -l
# Should print several thousand entries cleanly
```

### 10b. Submit 20 jobs

```bash
bash /exp/icarus/app/users/rvizarr/nuisance-icarus/nuisance-icarus/cards/submit_neut.sh
```

This requests **12 GB memory** per job (8 GB causes OOM kills with truncated outputs).

### 10c. Monitor

```bash
jobsub_q --group icarus --user rvizarr | tail -3
```

### 10d. Verify and copy back to `/exp`

```bash
# Confirm all 20 outputs exist
for FLUX in fhc_Nu14 fhc_Nu-14; do
    for N in 0 1 2 3 4 5 6 7 8 9; do
        f=/pnfs/icarus/scratch/users/rvizarr/neut_nuisflat/output/${FLUX}/output_NEUT_${N}.nuisflat.root
        [[ -f "$f" ]] || echo "MISSING: $FLUX $N"
    done
done

# Verify a file isn't truncated (should print 1000000)
root -l -b -q -e \
    'TFile f("/pnfs/icarus/scratch/users/rvizarr/neut_nuisflat/output/fhc_Nu14/output_NEUT_0.nuisflat.root"); std::cout << ((TTree*)f.Get("FlatTree_VARS"))->GetEntries() << std::endl;'

# Copy to /exp
mkdir -p /exp/icarus/data/users/rvizarr/nuisance/NEUT/fhc_Nu14
mkdir -p /exp/icarus/data/users/rvizarr/nuisance/NEUT/fhc_Nu-14
cp /pnfs/icarus/scratch/users/rvizarr/neut_nuisflat/output/fhc_Nu14/*.nuisflat.root \
   /exp/icarus/data/users/rvizarr/nuisance/NEUT/fhc_Nu14/
cp /pnfs/icarus/scratch/users/rvizarr/neut_nuisflat/output/fhc_Nu-14/*.nuisflat.root \
   /exp/icarus/data/users/rvizarr/nuisance/NEUT/fhc_Nu-14/
```

### 10e. Failure modes (encountered during development)

| Symptom | Cause | Fix |
|---|---|---|
| `setup_icarus.sh` exits non-zero on worker | UPS setup uses `test Linux = Darwin` which returns 1 on Linux | Remove `set -e` from grid wrapper; keep `set -o pipefail` |
| `tar: Unexpected EOF in archive` on worker | Home-directory quota truncated the tarball | Stream `tar czf` directly to `/pnfs`, never to `~/` |
| `error while loading shared libraries: /exp/.../event1.so` | Absolute path baked into `libInputHandler.so` NEEDED | `patchelf --replace-needed` (section 8) |
| `Docker job has gone over memory limit of 8000 Mb` | NEUT needs >8 GB | Request 12 GB in `jobsub_submit` |
| Output file ~141 MB instead of ~235 MB | Worker OOM-killed; partial output copied back | Verify entry count with ROOT; delete and resubmit |
| `gfal-copy error: 17 (File exists)` on resubmit | Truncated file blocks overwrite | `rm` the file from GPVM before resubmitting |

## 11. Test download (one file each)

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

### GENIE MINERvA — numu

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/GENIE_MINERvA/fhc_Nu14/output_GENIE_0.nuisflat.root" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/GENIE_MINERvA/tests-numu/"
```

### GENIE MINERvA — numubar

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/GENIE_MINERvA/fhc_Nu-14/output_GENIE_0.nuisflat.root" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/GENIE_MINERvA/tests-numubar/"
```

### GENIE hN2018 — numu

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/GENIE_hN2018/fhc_Nu14/output_GENIE_0.nuisflat.root" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/GENIE_hN2018/tests-numu/"
```

### GENIE hN2018 — numubar

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/GENIE_hN2018/fhc_Nu-14/output_GENIE_0.nuisflat.root" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/GENIE_hN2018/tests-numubar/"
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

### NuWro — numu

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/NuWro/fhc_Nu14/output_NuWro_0.nuisflat.root" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/NuWro/tests-numu/"
```

### NuWro — numubar

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/NuWro/fhc_Nu-14/output_NuWro_0.nuisflat.root" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/NuWro/tests-numubar/"
```

### NEUT — numu

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/NEUT/fhc_Nu14/output_NEUT_0.nuisflat.root" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/NEUT/tests-numu/"
```

### NEUT — numubar

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/NEUT/fhc_Nu-14/output_NEUT_0.nuisflat.root" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/NEUT/tests-numubar/"
```

## 12. Full downloads

> [!WARNING]
> GiBUU has ~2142 files in `fhc_Nu14` and ~1600 in `fhc_Nu-14`. Expect a long transfer (~10 GB).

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

### GENIE hN2018 — numu

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/GENIE_hN2018/fhc_Nu14/*" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/GENIE_hN2018/fhc_Nu14/"
```

### GENIE hN2018 — numubar

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/GENIE_hN2018/fhc_Nu-14/*" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/GENIE_hN2018/fhc_Nu-14/"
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

### NuWro — numu

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/NuWro/fhc_Nu14/*" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/NuWro/fhc_Nu14/"
```

### NuWro — numubar

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/NuWro/fhc_Nu-14/*" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/NuWro/fhc_Nu-14/"
```

### NEUT — numu

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/NEUT/fhc_Nu14/*" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/NEUT/fhc_Nu14/"
```

### NEUT — numubar

```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/NEUT/fhc_Nu-14/*" \
  "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/NEUT/fhc_Nu-14/"
```

## Local output sizes (for time/space planning)

| Generator | fhc_Nu14 | fhc_Nu-14 |
| --- | --- | --- |
| GENIE CV | 1.6 GB | 845 MB |
| GENIE LQCD | 2.0 GB | 295 MB |
| GENIE MINERvA | 2.1 GB | 1.9 GB |
| GENIE hN2018 | ~3.2 GB (est.) | ~3.1 GB (est.) |
| GiBUU | 6.5 GB | 3.2 GB |
| NuWro | 1.4 GB | 1.2 GB |
| NEUT | 2.3 GB | 2.1 GB |