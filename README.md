# ICS-NADS v2.0 — Project Repository

A two-stage, protocol-aware hybrid anomaly-detection prototype for simulated Modbus/TCP traffic in industrial control systems.

## Repository contents
- `src/`: simulator, feature extraction, baseline and improved detectors, benchmark and dashboard.
- `dataset/`: reproducible synthetic packet stream, chronological train/validation/test CSV partitions and dataset card.
- `results/`: benchmark metrics and four generated plots from the supplied project.
- `research_papers/`: IEEE and Springer-oriented paper drafts, plus Overleaf-ready LaTeX sources.
- `presentation/`: project presentation PowerPoint.
- `docs/`: original project report and research-paper source documents.
- `tests/`: supplied unit/integration tests.

## Run locally
```bash
python -m pip install -r requirements.txt
python -m src.benchmark
python -m unittest discover -s tests -v
python -m src.dashboard
```

## Dataset and evaluation notes
The CSV files are synthetic and generated from `src/simulator.py` with seed 42. They are not captured from a real plant. The reported paper metrics come from the original benchmark: 1,000 clean warm-up packets followed by a 4,000-packet evaluation stream. The separate CSV validation and test partitions are provided as chronological held-out partitions for future experiments and are not the source of the reported paper metrics. See `dataset/DATASET_CARD.md`.

## Reproducibility
The benchmark is deterministic with respect to the simulator seed and model random states, but measured runtime/latency can vary by machine and software environment. See `results/metrics.json` for the stored benchmark output.

## Academic integrity and limitations
This repository contains a student project prototype and synthetic experimental data. Verify all author, affiliation, reference, and venue-format details before submission. Do not represent simulated evaluation as real-world deployment evidence.
