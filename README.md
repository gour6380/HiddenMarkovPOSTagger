# HiddenMarkovPOSTagger

> Course NLP project for part-of-speech tagging on the Brown corpus with a Most Frequent Class baseline, HMM notebook workflow, helper utilities, and reproducible assignment artifacts.

[![Python](https://img.shields.io/badge/Python-3.5.4%20(legacy)-blue.svg)](#)
[![Notebook](https://img.shields.io/badge/Format-Jupyter%20Notebook-orange.svg)](#)
[![Model](https://img.shields.io/badge/Model-MFC%20%2B%20HMM-green.svg)](#)
[![Status](https://img.shields.io/badge/Status-Course%20Snapshot-lightgrey.svg)](#)

## Overview

This repository captures a course project on part-of-speech tagging using the Brown corpus with the universal tagset. The main notebook explores the corpus, builds a Most Frequent Class (MFC) baseline, and then walks through the count-based setup needed for a hidden Markov model (HMM) tagger.

The repository is documented as a project snapshot rather than a modernized reimplementation. Verified results in the saved notebook outputs are limited to the MFC baseline. The HMM section is included as part of the assignment workflow, but this snapshot should not be read as a fully validated current-environment HMM release.

![HMM Illustration](_post-hmm.png)

## Key Features

### Core Capabilities
- **Brown corpus exploration**: Loads a preprocessed Brown corpus file with helper classes for sentence-level and corpus-level access.
- **Most Frequent Class baseline**: Builds a per-word lookup baseline from training data and evaluates it on the held-out split.
- **HMM workflow notebook**: Documents the intended unigram, bigram, start, end, and emission count pipeline for a hidden Markov tagger.

### Supporting Material
- **Optional HMM warmup notebook**: Includes a smaller notebook that explains core HMM concepts before the main assignment.
- **Visualization helpers**: Provides utility functions for rendering model graphs with `networkx`, `pydot`, and Graphviz.

## Problem Statement

Part-of-speech tagging assigns a grammatical label such as `NOUN`, `VERB`, or `ADJ` to each token in a sentence. The challenge is that the correct tag often depends on context, word ambiguity, and unseen vocabulary. This project uses a simple baseline and an intended HMM workflow to study how sequence models can improve structured NLP tagging tasks.

## Objectives

- Inspect and understand the Brown corpus subset used in the assignment.
- Build and evaluate a Most Frequent Class baseline tagger.
- Implement the count tables and model structure needed for an HMM tagger.
- Compare the assignment workflow against the current saved notebook state without overstating results.

## Results

The table below includes only values that are directly visible in the saved notebook outputs.

| Metric | Value |
|--------|-------|
| Corpus sentences | 57,340 |
| Corpus tokens | 1,161,192 |
| Unique words | 56,057 |
| Universal tags | 12 |
| MFC training accuracy | 95.72% |
| MFC testing accuracy | 93.01% |
| Out-of-vocabulary test words | 5,521 |

Interpretation:
- Verified baseline: **Most Frequent Class tagger**
- Main takeaway: **A simple frequency-based baseline is already strong on the universal tagset**
- Limitation: **The saved notebook does not provide a verified final HMM accuracy**

## Demo / Outputs

- Main notebook: `HMM Tagger.ipynb`
- Supporting notebook: `HMM warmup (optional).ipynb`
- Helper module: `helpers.py`
- Dataset files: `brown-universal.txt`, `tags-universal.txt`
- Environment spec: `hmm-tagger.yaml`
- Images: `_post-hmm.png`, `_example.png`

## Tech Stack

**Languages & Tools**
- Python
- Jupyter Notebook
- Conda environment file
- Graphviz for optional graph rendering

**Libraries / Frameworks**
- `pomegranate`
- `numpy`
- `matplotlib`
- `networkx`
- `pydot`
- `nltk` for the optional exploration cell

## Project Structure

```text
HiddenMarkovPOSTagger/
├── README.md
├── HMM Tagger.ipynb
├── HMM warmup (optional).ipynb
├── helpers.py
├── brown-universal.txt
├── tags-universal.txt
├── hmm-tagger.yaml
├── _post-hmm.png
└── _example.png
```

## File Guide

| File / Folder | Purpose |
|---------------|---------|
| `HMM Tagger.ipynb` | Main course project notebook for corpus analysis, MFC tagging, and the intended HMM workflow |
| `HMM warmup (optional).ipynb` | Introductory notebook that explains HMM concepts on a smaller example |
| `helpers.py` | Dataset loader plus graph-visualization helper functions |
| `brown-universal.txt` | Brown corpus text preprocessed into sentence IDs and universal POS tags |
| `tags-universal.txt` | List of the 12 universal part-of-speech tags used in the project |
| `hmm-tagger.yaml` | Historical conda environment specification from the original assignment |
| `_post-hmm.png`, `_example.png` | Notebook illustration assets |

## Dataset

- **Dataset name:** Brown corpus (preprocessed to the universal tagset format)
- **Source:** Derived from the NLTK Brown corpus for the course project
- **Size:** 57,340 sentences and 1,161,192 tagged tokens
- **Labels:** 12 universal part-of-speech tags
- **Split:** 80% train / 20% test inside the notebook via the helper `Dataset` class
- **Storage:** Included directly in this repository as plain text

## Methodology

1. Load the corpus through the provided `Dataset` helper abstraction.
2. Inspect sentence, vocabulary, and tag statistics for the train/test split.
3. Compute pair counts to build a Most Frequent Class baseline tagger.
4. Measure baseline accuracy against the held-out set.
5. Build unigram, bigram, start, end, and emission counts for the intended HMM tagger.
6. Attempt to construct and evaluate the HMM workflow in the main notebook.

## Architecture / Pipeline

```text
Brown Corpus Text -> Dataset Split -> Count Tables -> MFC Baseline / Intended HMM -> Sequence Decoding -> Accuracy Reporting
```

## Setup

### Prerequisites
- Conda or another way to reproduce the historical environment
- Jupyter Notebook
- Graphviz if you want to render model graphs from helper utilities

### Installation

This repository includes the original environment file used for the assignment:

```bash
conda env create -f hmm-tagger.yaml
conda activate hmm-tagger
```

Note:
- `hmm-tagger.yaml` targets an older Python and `pomegranate` stack.
- This snapshot has not been modernized for current Python or current `pomegranate` APIs.

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/gour6380/HiddenMarkovPOSTagger.git
cd HiddenMarkovPOSTagger
```

### 2. Launch Jupyter

```bash
jupyter notebook
```

### 3. Open the notebooks

- Start with `HMM warmup (optional).ipynb` if you want a small HMM refresher.
- Use `HMM Tagger.ipynb` for the main assignment workflow.

## Expected Outcome

With this snapshot, you should expect to:
- review the Brown corpus data format and split logic,
- inspect the saved MFC baseline outputs,
- study the intended HMM construction workflow,
- and use the notebooks as course-project artifacts rather than a polished production implementation.

Important note:
- The assignment originally expected an exported HTML notebook for submission, but no HTML artifact is currently included in this repository snapshot.

## Performance / Evaluation

- **Verified model result:** MFC training accuracy `95.72%`, testing accuracy `93.01%`
- **Unknown-word gap:** 5,521 testing-set words do not appear in the training vocabulary
- **HMM status:** The notebook includes the HMM build path, but this snapshot does not contain a verified final HMM score

## Testing / Validation

There are no standalone automated tests in this repository. Validation is currently based on the saved notebook outputs and inline assertion cells in the notebooks.

## Example Use Cases

- Study how a simple POS-tagging baseline performs on the Brown corpus.
- Review an educational HMM tagging workflow for sequence labeling.
- Use the helper dataset abstraction as a reference for sentence-tag corpus loading.

## Challenges and Learnings

- Biggest challenge: reconciling an older course notebook with newer `pomegranate` APIs
- What improved understanding: working through the count-based decomposition of emissions and transitions
- Key learning: even a simple tagging baseline can perform strongly on a reduced universal tagset

## Limitations

- The main notebook snapshot mixes old and new `pomegranate` APIs in the HMM section.
- Verified results in the saved notebook outputs are limited to the MFC baseline.
- The repository does not currently include the exported HTML submission artifact.
- The bundled environment file is legacy and may not reproduce cleanly on modern systems without manual adjustments.

## Future Improvements

- Repair and verify the HMM section against a consistent `pomegranate` API version.
- Export and include the final notebook HTML artifact if a clean run is completed.
- Add script-based evaluation so results are not tied only to notebook state.

## Acknowledgements

- Udacity for the original project structure and assignment materials
- NLTK Brown corpus for the source text corpus
- `pomegranate` for the HMM modeling tools used in the coursework

## License

No separate license file is included in this repository snapshot.
