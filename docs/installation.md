# Installation

Manim Community uses system tools for rendering, including LaTeX and FFmpeg. Install the prerequisites for your operating system using the [official Manim installation guide](https://docs.manim.community/en/stable/installation.html), then install this project in editable mode:

```bash
python -m venv .venv
# Activate the environment
pip install -e .
```

Render an example scene (once one is added):

```bash
manim -pql src/calculuslab/scenes/<module>.py <SceneClass>
```

`-pql` renders at preview quality and opens the result. Remove `-p` to render without opening the video.
