# OctopusScripts

Python scripts for analysis and visualization of output from [OCTOPUS](https://octopus-code.org) — an open-source TDDFT (Time-Dependent Density Functional Theory) code for simulating electron dynamics in molecules and solids.

## Repository Structure

```
OctopusScripts/
├── chimera.py                    # UCSF Chimera visualization helper
├── dx.py                         # Parser/processor for OCTOPUS .dx (cube) output files
├── hhg.py                        # High-Harmonic Generation (HHG) spectrum analysis
├── sweep.py                      # Parameter sweep runner
│
├── input_files/                  # Sample OCTOPUS input files
│   ├── benzene.xyz               # Benzene molecular geometry
│   ├── inp_benzene               # OCTOPUS input file for benzene
│   └── octo32.sh                 # SLURM/HPC submission script
│
├── macroscopic/                  # Macroscopic optical response analysis
│   ├── collect.py                # Collects results from multiple OCTOPUS runs
│   ├── sumup.py                  # Sums and averages optical spectra
│   └── sweep.py                  # Frequency/field-strength sweep
│
├── orbital_projections/          # Orbital-resolved strong-field analysis
│   ├── process.py                # Processes OCTOPUS orbital projection output
│   ├── sfi_plot.py               # Strong-Field Ionization (SFI) rate plots
│   └── plot_1_23_20.py           # Orbital-resolved ionization visualization
│
└── original_scripts/             # Original reference scripts (organized by system)
    ├── benzene/                  # Benzene: current density, hole density, HHG
    └── macro/                    # Macroscopic dielectric response scripts
```

## Key Physics Topics

- **HHG** (High-Harmonic Generation) — extraction and analysis of harmonic spectra from laser-driven electrons
- **SFI** (Strong-Field Ionization) — ionization rate calculations under intense laser fields
- **Macroscopic optical response** — dielectric functions and optical spectra via real-time TDDFT
- **Orbital projections** — decomposing electron dynamics into orbital contributions

## Requirements

```
numpy
pandas
matplotlib
scipy
```

## Usage

Place these scripts in your OCTOPUS run directory or point them at the output folder. Each script reads standard OCTOPUS output files (`.dx`, `td.general/`, `cross_section_tensor`, etc.).

Refer to the [OCTOPUS documentation](https://octopus-code.org/documentation) for details on the output format.
