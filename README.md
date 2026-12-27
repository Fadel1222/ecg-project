
# ECG Signal Processing and Simulated Acquisition

An educational biomedical engineering project developed step by step using Python, JupyterLab, experimental validation, and simulated ECG acquisition.

## Objective

Develop a reproducible ECG processing workflow covering signal exploration, noise characterization, digital filtering, R-peak detection, RR interval calculation, heart rate estimation, and simulated signal acquisition.

The long-term objective is to connect digital signal processing with analog electronics and embedded STM32 implementation.

## Current Progress

- [x] Python environment and project organization
- [x] ECG loading and visualization
- [x] MIT-BIH reference annotation exploration
- [x] Frequency-domain analysis using FFT
- [x] ECG noise characterization
- [x] High-pass filter design and evaluation
- [x] Notch filter design and evaluation
- [x] Low-pass filter design and evaluation
- [x] Low-pass cutoff frequency optimization
- [x] Combined filtering pipeline development
- [x] Boundary transient investigation
- [x] Preliminary morphology and frequency-domain validation
- [ ] R-peak detection
- [ ] RR interval and heart rate calculation
- [ ] Validation across multiple ECG recordings
- [ ] Analog ECG acquisition simulation
- [ ] ADC and STM32 implementation

## Dataset

MIT-BIH Arrhythmia Database, accessed through PhysioNet using WFDB.

Initial experimental configuration:

- Record: 100
- Channel: MLII
- Sampling frequency: 360 Hz
- Evaluated recording duration: 10 seconds

## ECG Preprocessing Pipeline

The provisional pipeline consists of three digital filters:

| Filter | Design | Parameters |
|---|---|---|
| Notch | IIR | 60 Hz, Q = 30 |
| High-pass | Butterworth | Order 2, cutoff 0.5 Hz |
| Low-pass | Butterworth | Order 4, cutoff 60 Hz |

Processing sequence:

Raw ECG → Notch → High-pass → Low-pass → Preprocessed ECG

The current implementation uses offline forward-backward filtering.

## Preliminary Experimental Results

| Evaluation metric | Result |
|---|---:|
| Combined artificial noise RMS reduction | 78.9244% |
| Isolated power-line noise RMS reduction | 98.0158% |
| Experimental spectral attenuation at 60 Hz | 99.7137% |
| Mean absolute QRS amplitude change | 0.7126% |
| Maximum absolute QRS amplitude change | 1.8068% |
| Mean absolute R-peak displacement | 0.3086 ms |
| Maximum absolute R-peak displacement | 2.7778 ms |
| Evaluated heartbeats | 9 |

These results were obtained from a controlled experiment using artificial noise and a single ECG recording.

## Engineering Methodology

- Theoretical frequency-response analysis
- Time-domain signal visualization
- Experimental frequency-domain analysis
- FFT and Power Spectral Density estimation
- RMS-based noise evaluation
- ECG morphology preservation assessment
- Filter parameter optimization
- Filtering architecture comparison
- Boundary transient investigation
- Notebook reproducibility verification

## Notebooks

| Notebook | Description |
|---|---|
| [00_environment_check](notebooks/00_environment_check.ipynb) | Python environment and dependency verification |
| [01_ecg_inspection](notebooks/01_ecg_inspection.ipynb) | ECG loading, visualization and annotations |
| [02_ecg_spectrum](notebooks/02_ecg_spectrum.ipynb) | Frequency analysis and ECG noise investigation |
| [03_ecg_filtering](notebooks/03_ecg_filtering.ipynb) | Filter design, optimization and preliminary validation |
| [ADC](notebooks/ADC.ipynb) | Exploratory analog-to-digital conversion experiment |
| [Fourier and sampling experiments](notebooks/fourier_sampling_experiments.ipynb) | Exploratory signal processing experiments |
| [ECG first look](notebooks/ecg_first_look.ipynb) | Initial ECG exploration |

## Tools and Technologies

- Python
- JupyterLab
- NumPy
- SciPy
- Matplotlib
- WFDB
- PhysioNet
- Git and GitHub

Planned extensions:

- Analog circuit simulation
- STM32 embedded programming
- ECG acquisition and ADC simulation

## Project Structure

```text
ecg-project/
├── notebooks/
├── data/
│   └── raw/
├── results/
│   ├── figures/
│   └── tables/
├── docs/
├── src/
├── environment.yml
├── .gitignore
└── README.md
```

## Environment and Reproducibility

The Python environment is documented in `environment.yml`.

The filtering notebook has been successfully executed from beginning to end after restarting the Jupyter kernel.

Recreation of the complete Conda environment from its exported specification has not yet been independently verified.

## Roadmap

1. ECG exploration and frequency analysis — Completed.
2. ECG preprocessing and filtering — Preliminary investigation completed.
3. R-peak detection.
4. RR interval and heart rate calculation.
5. Validation across multiple recordings.
6. Analog acquisition circuit simulation.
7. ADC and STM32 implementation.
8. Integrated system evaluation.

See the [project specification](docs/project_specification.md) for further information.

## Limitations

- Initial evaluation is limited to one short ECG recording.
- Artificial noise does not represent all real acquisition disturbances.
- Some filtering-induced morphology changes and boundary transients remain.
- The current implementation is designed for offline processing.
- Real-time embedded implementation and multi-record validation remain future objectives.

This is an educational biomedical engineering project, not a clinically validated medical device.
