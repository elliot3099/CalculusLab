# Contributing

Contributions of scenes, explanations, fixes, and accessibility improvements are welcome.

## Add a scene

1. Choose the closest topic directory under `src/calculuslab/scenes/` (create one as the collection grows).
2. Use a descriptive module and `Scene` class name.
3. Include a short docstring with the theorem or concept, assumptions, and the scene's learning goal.
4. Render at low quality locally and check labels, equations, and pacing before opening a pull request.
5. Add any reusable math or visual building blocks under `src/calculuslab/helpers/`.

Keep scenes understandable on their own. State important assumptions on screen or in the accompanying notes. Avoid relying on color alone to convey meaning, and cite external assets and references.

## Pull requests

Explain the mathematical point, give the render command, and attach a short preview when practical. Keep generated renders out of commits unless the maintainers request a specific preview artifact.
