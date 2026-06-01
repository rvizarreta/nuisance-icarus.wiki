To run Nuisance, first enter the SL7 container:
```bash
tmux new -s nuisance   # or: tmux attach -t nusyst
sh /exp/$(id -ng)/data/users/vito/podman/start_SL7dev_jsl.sh
```

Now go to your work area:
```bash
cd /exp/icarus/app/users/rvizarr/nuisance-icarus
```

Set up the SBN software environment:
```bash
source /cvmfs/icarus.opensciencegrid.org/products/icarus/setup_icarus.sh
```

Setup GENIE and cmake
```bash
setup genie v3_04_00 -q e20:prof
setup cmake v3_21_4
```

Configure the build:
```bash
cd build
cmake ../nuisance-icarus -DGENIE_ENABLED=ON -DProb3plusplus_ENABLED=OFF -Dnusystematics_ENABLED=OFF  -DNuWro_ENABLED=OFF
```

Build and install
```build
make install
```

Source the setup script
```bash
source Linux/setup.sh
```

Go back to repository
```bash
cd ../nuisance-icarus/cards
```

Run processing
```bash
source process_genie.sh
```

If you want to download a test file:
```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/GENIE/fhc_Nu14/output_GENIE_0.nuisflat.root" \
"/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/tests-numu"
```
```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/GENIE/fhc_Nu-14/output_GENIE_0.nuisflat.root" \
"/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/tests-numubar"
```

Then download all files with:
```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/GENIE/fhc_Nu14/*" \
"/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/fhc_Nu14"
```
```bash
scp "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/nuisance/GENIE/fhc_Nu-14/*" \
"/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Generators/fhc_Nu-14"
```