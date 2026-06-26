# Probing of Language Model Representations for Biases

Project for [Computational Semantics for Natural Language Processing](https://www.mrinmaya.io/teaching_csnlp24) at ETH Zurich, Spring Semester 2024.

The project investigates how bias can be probed in language-model representations. It includes source code, experiment outputs, and the written project material.

## Project Material

- [Proposal](docs/proposal.pdf)
- [Progress report](docs/Progress_Report.pdf)
- [Poster](docs/poster.pdf)
- [Final report](docs/Final_Report.pdf)
- [Installation instructions](docs/INSTALL.md)

## Repository Structure

```text
.
+-- docs/
+-- out/
+-- src/
|   +-- main.py
|   +-- process.py
|   `-- visualize.py
+-- environment.py
+-- randomized_dataset.csv
`-- requirements.txt
```

## How to Use

Follow `docs/INSTALL.md` for environment setup. The main pipeline entry point is `src/main.py`, with supporting processing and visualization code in `src/process.py` and `src/visualize.py`.

Because of resource constraints, the evaluation workflow was run through a Google Drive/Colab setup. To reproduce that workflow, clone the repository to Google Drive, place generated encodings in the expected folder, and check the first notebook cell where the drive path is mounted.

## Tech Stack

Python, NLP representation analysis, probing workflows, language-model evaluation.

## Template Note

This project is based on the [cookiecutter data science project template](https://drivendata.github.io/cookiecutter-data-science/).
