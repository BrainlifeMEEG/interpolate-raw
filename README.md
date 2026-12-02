<h1 align="center">Interpolate Bad Channels in Raw MEG/EEG Data</h1>

<p align="center">
  Interpolates bad channels in continuous raw MEG/EEG data with MNE-Python interpolate_bads and outputs the repaired raw .fif with a PSD plot.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.816"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.816-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Interpolates bad channels in continuous raw MEG/EEG data with MNE-Python interpolate_bads and outputs the repaired raw .fif with a PSD plot.**

Combines the channels already marked bad in the input file with any listed in the `bads` parameter (names not present in the file are ignored) and reconstructs them with `raw.interpolate_bads()` using MNE's default method for each channel type (spherical splines for EEG, field mapping for MEG). Use it after marking bad channels and before analyses that need a complete channel set. Bad channels must be marked in the input or given via `bads`; channel positions are required. The App also writes a power spectral density plot of the interpolated data and a `product.json` summary of the interpolation.

| | |
|---|---|
| **Inputs** | `neuro/meeg/mne/raw` |
| **Outputs** | `neuro/meeg/mne/raw` · `generic/image/png` |
| **Container** | `brainlifemeeg/mne:1.12.1` |
| **Resources** | 1 CPU · 20 GB memory · 1.17 h walltime |
| **Run it** | [doi.org/10.25663/brainlife.app.816](https://doi.org/10.25663/brainlife.app.816) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `raw` | `neuro/meeg/mne/raw` | yes | Continuous MEG/EEG data in MNE raw .fif format. Bad channels must be listed in `info['bads']` or in the `bads` parameter; sensor positions are needed for interpolation. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `neuro/meeg/mne/raw` | Raw data (`raw.fif`) with the bad channels interpolated. |
| `out_figs` | `generic/image/png` | Power spectral density plot of the interpolated data (`psd.png`). |

<details>
<summary><b>Parameters</b> (1)</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| `bads` | string | `""` | Optional comma-separated list of bad channels to interpolate (in addition to those listed in the dataset `raw.info['bads']`). |

</details>

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

Open the App at [doi.org/10.25663/brainlife.app.816](https://doi.org/10.25663/brainlife.app.816), choose the `raw` input (`neuro/meeg/mne/raw`) from your project, optionally set `bads` and press **Execute**. The interpolated raw data are saved to your project as `neuro/meeg/mne/raw`; the PSD plot and the interpolation summary appear in the output viewer.

### Locally

You need [Singularity/Apptainer](https://apptainer.org/) (the App runs in `brainlifemeeg/mne:1.12.1`).

1. Clone this repository:

   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/interpolate-raw.git
   cd interpolate-raw
   ```

2. Create `config.json` with the path to your input and the parameters:

   ```json
   {
       "raw": "/path/to/sub-01_task-example_raw.fif",
       "bads": ""
   }
   ```

3. Run `./main`.

## Configuration Parameters

| key | type | default | description |
|---|---|---|---|
| `bads` | string | `""` | Optional comma-separated list of additional channel names to mark as bad before interpolation (e.g. `"MEG0111,MEG0112,EEG001"`). These are combined with any channels already marked bad in the input file; names that do not exist in the file are ignored. Leave empty to interpolate only the channels already marked bad. |

## Local Testing

```bash
# Update config.json with your data path
python main.py
```

## Technical Details

- **Method**: `raw.interpolate_bads()` is called with MNE's default settings, i.e. spherical spline interpolation for EEG channels and field mapping for MEG channels, using the sensor positions stored in the file.
- **Requirements**: Bad channels must be marked in the input raw data (`raw.info['bads']`), either already present in the file or added via the `bads` parameter.
- **Preload**: Data is preloaded before interpolation to allow in-place modification.
- **Output format**: Standard MNE `.fif` format compatible with downstream processing.

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Interpolate Bad Channels in Raw MEG/EEG Data. brainlife.io App. [doi:10.25663/brainlife.app.816](https://doi.org/10.25663/brainlife.app.816)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Guiomar Niso (https://github.com/guiomar)
- Kamilya Salibayeva (https://github.com/KSalibay)
- Maximilien Chaumon (https://github.com/dnacombo)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
