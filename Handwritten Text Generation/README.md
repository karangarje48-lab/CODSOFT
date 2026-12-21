# Handwritten Text Generation

A small character-level LSTM training project with notebook-based text generation.

## Project layout

```text
Data/
  handwriting_text.txt
models/
  character_rnn.pth
  generate.ipynb
  train.ipynb
  vocabulary.json
outputs/
  output.png
  training_loss.png
requirements.txt
```

The existing layout is appropriate for this compact notebook project: training data, model assets, and generated outputs are kept separate. The local virtual environment and executed training notebook are excluded from Git.

## Setup

From this directory, create and activate a virtual environment, then install dependencies:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Open the notebooks in VS Code and select the environment's Python kernel.

## Workflow

1. Run `models/train.ipynb` to train the LSTM. It reads `Data/handwriting_text.txt` and saves the checkpoint and vocabulary under `models/`.
2. Run `models/generate.ipynb` to produce text from the training corpus.

The current generator selects prompt-related complete sentences from the corpus. It does not load or generate from `character_rnn.pth`. The corpus is very small, so this avoids presenting the LSTM's noisy character samples as fluent text. Add more representative training text before expecting broader or novel output.

## Dependencies

The training notebook uses PyTorch, NumPy, and Matplotlib. `ipykernel` provides the Python notebook kernel.
