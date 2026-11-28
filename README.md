
# Railway_GPR_Interface_Detectability

This repository contains the analytical calculations, numerical simulations, experimental ground-penetrating radar (GPR) measurements, and extracted signal attributes used in the study of ballast–subgrade interface detectability under varying moisture conditions and antenna elevations.

The repository provides datasets and supporting analysis scripts to facilitate the reproduction and verification of ballast–sand interface identification, height-dependent reflection losses, detectability, and spatial consistency through complementary analytical, numerical, and experimental investigations.

---

# Associated publication

This repository accompanies the manuscript:

**Influence of antenna elevation and moisture conditions on GPR-based detection of railway ballast-subgrade interface: theoretical, numerical, and experimental investigation**

Submitted to *NDT & E International*.

---

# Author

**Sepideh Harajchi**  
Department of Geoscience and Engineering  
Delft University of Technology, The Netherlands

---

# Contact

- s.harajchi@tudelft.nl
- sepideh.harajchi@gmail.com

---

# Repository structure

## 01_analytical_results

Contains analytical travel-time calculations used to predict the arrival times of the ballast–B15 interface reflection and other major reflection events discussed in the manuscript.

Contents include:

- Analytical arrival-time calculations
- Travel-time prediction tables
- Supporting calculation spreadsheets

---

## 02_numerical_results

Contains the numerical simulation models developed using gprMax.

The data are organized according to the four investigated moisture scenarios:

- Dry
- Wet1
- Wet2
- Wet3

Each scenario contains simulations for five antenna elevations:

| Model | Antenna height |
|-------|----------------|
| 1 | 10 cm |
| 2 | 20 cm |
| 3 | 30 cm |
| 4 | 40 cm |
| 5 | 50 cm |

Included files comprise:

- gprMax input files (`*.in`)
- Simulation output files (`*.out`)

The corresponding voxelized ballast geometries and electromagnetic material definitions are provided in `05_numerical_material.rar`.

---

## 03_experimental_results

Contains extracted laboratory GPR responses acquired from the controlled railway substructure model.

The data are organized according to the four investigated moisture scenarios:

- Dry
- Wet1
- Wet2
- Wet3

Each folder contains the corresponding A-scan measurements acquired at five antenna elevations (10–50 cm), together with exported data files and visualizations.

Included files comprise:

- Experimental A-scan data (`*.txt`)
- A-scan visualizations (`*.png`)

Additional A-scan analysis files and original B-scan measurements are provided in archives 06 and 07, respectively.

---

## 04_attributes_extraction

Contains the extracted reflection attributes and derived metrics used in the quantitative analysis.

The provided data support the results presented in the manuscript, including:

### Reflection-strength metrics

- RMS amplitude
- Envelope RMS amplitude
- Peak amplitude
- Reflection energy

### Detectability metrics

- Signal-to-background ratio (SBR)

### Spatial-consistency metrics

- Adjacent-trace correlation
- Amplitude coefficient of variation (CV)

### Quality-control metrics

- Arrival-time stability
- Lateral coherence

This folder also contains the figures and data used to generate the attribute-based analyses presented in the manuscript.

---

## 05_numerical_material.rar

Contains the voxelized ballast geometries and corresponding electromagnetic material definition files required by the gprMax numerical models.

Included files comprise:

| File | Description |
|------|-------------|
| `TC_Dry.h5` | Voxelized dry ballast geometry |
| `TC_Dry.txt` | Corresponding electromagnetic material definitions |
| `TC_15upwet.h5` | Voxelized ballast geometry containing a moisture-affected upper 15 cm zone |
| `TC_15upwet.txt` | Corresponding electromagnetic material definitions |

The dry ballast geometry is used for the Dry, Wet1, and Wet2 scenarios, while the partially wetted ballast geometry represents the Wet3 scenario.

These files should be extracted and placed in the directories referenced by the corresponding gprMax input files.

---

## 06_experimental_data_Ascan.rar

Contains the extracted experimental A-scan datasets, corresponding visualizations, and associated Python analysis scripts.

The archive is organized into four moisture-condition folders:

- Dry
- Wet1
- Wet2
- Wet3

Included files comprise:

- Extracted experimental A-scan data (`*.txt`)
- A-scan visualizations (`*.png`)
- Python analysis and visualization scripts (`*.py`)

The provided datasets support the identification and comparison of the principal reflection events under the investigated antenna elevations and moisture conditions.

---

## 07_experimental_data_Bscans.rar

Contains the original experimental GPR B-scan datasets acquired using the GSSI SIR-4000 system with a 400 MHz antenna, together with the accompanying data files and Python analysis scripts.

Included files comprise:

- Original GSSI B-scan data (`*.DZT`)
- Accompanying GSSI files (`*.DZX`)
- Extracted experimental A-scans (`*.txt`)
- Python analysis scripts (`final_v6.py`)

The datasets are organized according to the following measurement configurations:

| Moisture scenario | Measurement IDs | Number of B-scans |
|-------------------|-----------------|-------------------|
| Dry | 011–015 | 5 |
| Wet1 | 016–020 | 5 |
| Wet2 | 021–025 | 5 |
| Wet3 | 026–030 | 5 |
| **Total** | **011–030** | **20** |

Each moisture scenario comprises five antenna elevations ranging from 10 to 50 cm.

The original B-scan datasets and associated analysis scripts are provided to facilitate independent verification of the reflection attributes, reflection-window selection, background definition, and spatial-consistency analyses discussed in the manuscript.

---

# Usage and reproducibility

Before using the supplementary datasets, extract the following RAR archives:

- `05_numerical_material.rar`
- `06_experimental_data_Ascan.rar`
- `07_experimental_data_Bscans.rar`

For numerical simulations, ensure that the geometry and material file paths specified in the gprMax input files correspond to the locations of the extracted files.

For experimental analyses, use the corresponding Python scripts provided with the A-scan and B-scan datasets. Local file paths may need to be adjusted according to the user's directory structure.

The numerical simulations require gprMax, while the experimental analysis scripts require Python and their associated imported libraries.

---

# Study overview

The study investigates three primary research questions:

1. Whether the ballast–sand interface can be identified under varying moisture conditions and antenna elevations using analytical, numerical, and experimental observations.

2. How antenna elevation and moisture conditions influence reflection strength and height-dependent amplitude-decay behaviour.

3. How antenna elevation and moisture conditions affect reflection detectability and spatial consistency.

The results demonstrate that the ballast–sand interface remains identifiable across all investigated configurations, with greater relative height-dependent reflection losses observed under wetter conditions. Reflection detectability and spatial consistency exhibit moisture-condition-dependent behaviour.

---

# Data availability

This repository provides analytical calculations, numerical simulation inputs and outputs, voxelized ballast geometries, electromagnetic material definitions, original experimental B-scans, extracted A-scans, Python analysis scripts, extracted signal attributes, and supporting figures.

These materials are provided to facilitate independent reproduction and verification of the numerical simulations and experimental analyses presented in the associated manuscript.
