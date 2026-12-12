# CalculusLab

**Visual proofs and intuition for calculus, built with [Manim Community](https://www.manim.community/).**

CalculusLab is a collection of short, runnable Manim scenes that make the ideas behind calculus visible. Each scene pairs a mathematical explanation with source code, so learners can watch, inspect, and adapt the proof.

## Topics

- Differentiation and partial derivatives
- Integration
- Coordinate systems and Jacobians
- Double integrals
- Ordinary differential equations
- Parametric curves and surfaces
- Critical points and optimization
- Lagrange multipliers

## Quick start

Requires Python 3.11+ and a working Manim Community installation. See the [installation guide](docs/installation.md).

```bash
git clone https://github.com/<your-username>/CalculusLab.git
cd CalculusLab
python -m venv .venv
# Activate the environment, then:
pip install -e .
manim -pql src/calculuslab/scenes/differentiation.py DerivativeFromSecants
```

## Project layout

```text
CalculusLab/
├── docs/                 # Setup, contribution, and math notes
├── media/                # Small project-owned assets (avoid generated renders)
├── src/calculuslab/
│   ├── scenes/           # Manim scenes organized by topic
│   ├── helpers/          # Reusable visual and math helpers
│   └── __init__.py
├── tests/                # Lightweight checks for helpers and scene imports
├── .github/              # Issue and pull request templates, CI
├── pyproject.toml
├── README.md
├── CONTRIBUTING.md
├── LICENSE
└── .gitignore
```

## Scene conventions

Scenes should be self-contained, use descriptive class names, and explain the mathematical idea in stages. Put reusable components in `helpers/`; keep rendered video output out of Git. See [contributing](CONTRIBUTING.md).

## License

Code is licensed under the MIT License. See [LICENSE](LICENSE). If you add third-party assets, document their source and license.
