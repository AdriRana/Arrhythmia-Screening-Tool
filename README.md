# Arrhythmia Screening Tool

Low-cost, offline-capable IoT system that screens for atrial fibrillation (AF) from fingertip PPG (MAX30102 + ESP32-C3 + Raspberry Pi 5), explains each call at beat level, and logs events in a tamper-evident SHA-256 hash-chained ledger.

Thesis project: *An Internet of Things-Based Framework for Cardiac Arrhythmia Detection via Photoplethysmography and Machine Learning* (3CPE-2A, University of the East, Computer Engineering Dept.). Built for primary-care settings in the Philippines, with a pilot planned in Caloocan City.

## What it does

- **Sensing:** An ESP32-C3 reads a MAX30102 PPG sensor at 100 Hz and streams CRC-checked 19-byte packets to a Raspberry Pi.
- **Edge processing:** The Pi band-pass filters the signal, scores signal quality, and detects beats. It derives inter-beat intervals and heart rate.
- **Classification:** The `ibi_af_v1` classifier turns interval-irregularity features into a logistic regression. It runs in pure NumPy, with a median end-to-end latency of 8.0 ms per window measured on the Pi 5.
- **Explainability:** Each classification is explained at beat level and shown as a heat strip on the live waveform.
- **Dashboard:** A Node.js/Express clinician dashboard offers JWT and role-based login, live WebSocket streaming, patient records, and an AF event ledger. It works fully offline.
- **Integrity:** Every diagnostic event goes into a SQLite ledger linked by SHA-256 hash chaining, so tampering is detectable. Hyperledger Fabric sync is planned but not yet implemented.
- **Hardware:** Parametric CadQuery CAD for the enclosure, with geometric pre-flight checks.

## Validation status

- Patient-disjoint 5-fold cross-validation on MIMIC PERform AF gives a subject-level AUROC of 0.970 (95% CI 0.908-1.000, n=35).
- Training used bedside transmissive PPG. The classifier has **not** been validated on this project's own MAX30102, which is a reflectance sensor. There is no own-device accuracy figure yet.
- This is a research prototype, not a medical device.

## Repository layout

| Folder | Contents |
|---|---|
| `01 - Literature/` | One note per source paper |
| `02 - Code Review/` | Review findings and decisions |
| `03 - ML/` | Edge ML, DSP and firmware (Python, C++) |
| `04 - Thesis Reference/` | Thesis PDF and overview |
| `05 - Claude Notes/` | Architecture notes and runbooks |
| `07 - Website/` | Clinician dashboard (Node.js + HTML/CSS/JS) |
| `08 - Hardware/` | Parametric enclosure CAD |

The folder also works as an Obsidian vault.

## Team

Bauzon, John Carlo · Condino, Zidane Vincent · Delos Angeles, Ranilo John · Rana, Adrian · Villaflor, Kyle

Adviser: Dr. Nelson Rodelas
