# Embedded Python in YAML

Open this directory as its own VS Code workspace so `.vscode/settings.json` applies without changing the other workspaces under `testing`. Use a Pylance build that includes [microsoft/pyrx#10290](https://github.com/microsoft/pyrx/pull/10290). Open `warmup.py` first to activate Pylance, then open the YAML files below. These are editor fixtures; do not run them as pipelines.

| File | Expected Pylance behavior |
| --- | --- |
| `.github/workflows/embedded-python.yml` | In the first Python step, hover over `count` in `print(count)` to see `count: int`. Expect `reportAssignmentType` on `"three"`. In the second Python step, expect `reportUndefinedVariable` on `count`; it does not share symbols with the first step. The Bash step gets no Pylance diagnostics. |
| `azure-pipelines.yml` | The inline `PythonScript@0` task has the same hover and assignment diagnostic. Neither `Bash@3` nor `PowerShell@2` gets Pylance diagnostics. With the Azure Pipelines extension enabled, check this in Azure Pipelines language mode. |
| `custom-config.yml` | The configured `python: \|` block has the same hover and assignment diagnostic. Neither the unconfigured `shell` key nor the folded `python: >` block gets Pylance diagnostics. |

For a completion check, temporarily change `print(count)` in the first Python block of any fixture to `print(count.)`, place the cursor after the dot, and trigger suggestions. Expect `bit_length` in the list. Revert the edit afterward.

To check Python semantic highlighting, temporarily enable `python.analysis.yamlEmbeddedPythonSemanticHighlighting` and `editor.semanticHighlighting.enabled` for the workspace. Check the Python literal blocks, then restore both settings. Leave Pylance semantic highlighting off if another extension should control semantic highlighting for the YAML document.
