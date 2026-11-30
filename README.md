# Gymnasium Acoustic Assessment – Measurement and CATT-Acoustic Simulation

Academic project completed as part of the **Architectural Acoustics** course at AGH University of Krakow.

The project evaluates the acoustic conditions of a school gymnasium using in-situ measurements and a calibrated computer model developed in **CATT-Acoustic v9.1**.

## Project overview

The study covered two possible uses of the room:
- **Sports hall** – assessment against the reverberation-time requirements considered in the report.
- **Auditorium / lecture room** – an additional scenario with a modelled audience.

The room had a modelled volume of **921.2 m³**.

## Methods and tools

- **CATT-Acoustic v9.1** – 3D room modelling, acoustic simulation and STI analysis.
- **Dirac 5.0** – analysis of measured room impulse responses.
- **Audacity** – preparation and trimming of recorded audio.
- **ZOOM H1** – impulse-response recording.
- Balloon burst – impulsive sound source.

Measurements were performed using **2 source positions** and **6 receiver positions**, resulting in **18 recorded impulse-response files**. The measured data was used to calibrate the computer model, including the absorption and scattering properties assigned to the room finishes.

## Selected results

### Model validation

The table below compares measured and simulated T20 reverberation times.

| Frequency | Model T20 [s] | Measured T20 [s] | Difference |
|---:|---:|---:|---:|
| 125 Hz | 3.65 | 3.69 | 1.0% |
| 250 Hz | 3.72 | 3.70 | 0.5% |
| 500 Hz | 4.36 | 4.31 | 1.2% |
| 1 kHz | 4.09 | 4.10 | 0.2% |
| 2 kHz | 3.80 | 3.76 | 1.2% |
| 4 kHz | 2.76 | 2.82 | 2.1% |

The close agreement between measured and simulated values indicates that the calibrated model reproduced the measured reverberation-time characteristics of the room with a difference of **0.2–2.1%** across the analysed octave bands.

### Audience scenario

An audience area was added to the model to examine the room as an auditorium. The simulated STI results for the source/receiver positions gave:
- Average STI: **0.49**
- Minimum STI: **0.47**

## Main conclusion

The report identified a long reverberation time in the unoccupied gymnasium and concluded that acoustic treatment would be needed to improve its acoustic conditions. The proposed direction was to introduce sound-absorbing materials on the ceiling and selected side-wall areas.

## Report

The complete project report, including room drawings, measurement positions, model visualisations, material absorption data, graphs and simulation results, is available here:

**[Download the project report (PDF)](Gymnasium_Acoustic_Assessment.pdf)**

## Scope and note

This is an academic project report documenting measurement, acoustic analysis, room modelling and simulation. The repository intentionally contains only the report PDF; native CATT-Acoustic project files are not included.

---

**Author:** Kacper Telesz  
**Course:** Architectural Acoustics  
**Institution:** AGH University of Krakow  
**Project date:** 5 July 2023
