# Coursework 2 — Synthetic-to-real cat and dog detection

## Inspect the submitted results

Open coursework_2.ipynb to review the saved outputs. Start Jupyter or open
the extracted folder in VS Code from this folder. The notebook contains the
original measured results. The included CSVs, logs, weights, and evaluation
plots let you reproduce the calculations or inspect the evidence independently.

## Reproduce locally on Ubuntu or Ubuntu under WSL 2

The recorded environment had Python 3.12.3 and an NVIDIA CUDA GPU. From this
folder in Ubuntu, create and register a dedicated environment:

```bash
python3 -m venv ~/.venvs/salford-dl-coursework-2
source ~/.venvs/salford-dl-coursework-2/bin/activate
python -m pip install torch==2.6.0 torchvision==0.21.0 --index-url https://download.pytorch.org/whl/cu124
python -m pip install -r requirements.txt
python -m ipykernel install --user --name salford-dl-coursework-2 --display-name "Salford Coursework 2 (Ubuntu)"
```

In VS Code under WSL or in an existing Jupyter installation, select the kernel
above. Run the code cells in order for a fresh experiment. Sections 6 and 7
train for 20 epochs and write to uniquely named folders. Sections 8, 9, and 11
use both new runs if they are present in the current kernel. Otherwise they use
the original included run folders. Section 10 displays the current evaluation
plots if Section 9 ran in the current kernel, or the original plots otherwise.
When inspecting only the saved plots, Sections 8 and 10 can run without CUDA.
Discussion and benchmark Markdown describe the original recorded runs.

## File guide

- coursework_2.ipynb: executed local notebook, experiment results and discussion.
- requirements.txt: pinned local Python packages, in addition to PyTorch above.
- coursework-2-mixed-pilot/roboflow-v1: YOLO data.yaml and 350 labelled images.
- coursework-2-mixed-pilot/yolov8n.pt and yolov9t.pt: starting model weights.
- coursework-2-mixed-pilot/experiment-runs: two recorded local runs and weights.
- coursework-2-mixed-pilot/real-evaluation-e0fb4272: recorded real-test metrics and plots.
- coursework-2-mixed-pilot/confidence-sweep.json: recorded cutoff analysis.
- coursework-2-mixed-pilot/generation-prompts.json: mixed-scene generation prompts.
- real-photo-test/manifest.json: photo attribution, source and licence details.
- verification/: clean-extraction metrics and threshold sweep (3 December 2026). Original and verification scores are both retained.

The full submission ZIP separately contains the Colab reproduction notebook and benchmark archives.
