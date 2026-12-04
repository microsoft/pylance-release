# Understanding `python.analysis.showOnlyDirectDependenciesInAutoImport` in Pylance

## What It Does

When enabled, Pylance filters third-party auto-import completion suggestions using the direct dependencies in your project's `requirements.txt` or `pyproject.toml`. This reduces noise from transitive dependencies and keeps completion lists focused on packages you actually use.

This setting affects **auto-import completions only** — the symbols that appear in the completion list with an import icon. The **"Add import" code action** (light bulb / Ctrl+.) continues to show all possible imports regardless of this setting.

## Accepted Values

| Value             | Behavior                                                                             |
| ----------------- | ------------------------------------------------------------------------------------ |
| `false` (default) | Auto-import completions suggest symbols from all installed packages                  |
| `true`            | Auto-import completions suggest symbols only from direct dependencies and user files |

## How Direct Dependencies Are Detected

Pylance reads the following files in your workspace root:

- **`requirements.txt`** — including recursive `-r` includes
- **`pyproject.toml`** — the `dependencies` array under `[project]` and the `[tool.poetry.dependencies]` table

Distribution names are automatically mapped to top-level module names (e.g., `scikit-learn` → `sklearn`, `Pillow` → `PIL`).

If neither file exists, third-party auto-import completions are filtered out except for the workspace editable installs described below. Set this option to `false` to show them without declaring dependencies.

## Language Server Mode Defaults

| Mode      | Default value |
| --------- | ------------- |
| `default` | `false`       |
| `light`   | `false`       |
| `full`    | `true`        |

In `full` mode, this setting is enabled by default to improve the relevance of auto-import suggestions alongside the broader indexing depth. Explicitly setting it to `false` overrides this default.

## Editable Installs

Recognized editable installs whose source files are inside your workspace remain available in auto-import completions when [`python.analysis.enableEditableInstalls`](python_analysis_enableEditableInstalls.md) is enabled, even if they are not listed as direct dependencies. This includes path-based `.pth` installs such as Poetry's.

This is completion filtering, not an import-resolution failure: Pylance can still resolve imports through the `.pth` path. The **"Add import" code action** is not filtered by this setting.

To keep `full` mode while disabling the direct-dependency filter, use this in `settings.json`:

```json
{
    "python.analysis.languageServerMode": "full",
    "python.analysis.showOnlyDirectDependenciesInAutoImport": false
}
```

Disabling this filter does not guarantee that every symbol will appear. Suggestions still depend on settings such as [`autoImportCompletions`](python_analysis_autoImportCompletions.md), [`indexing`](python_analysis_indexing.md), and [`packageIndexDepths`](python_analysis_packageIndexDepths.md).

## Example

```json
{
    "python.analysis.showOnlyDirectDependenciesInAutoImport": true
}
```

With this enabled and a `requirements.txt` containing:

```
flask
requests
```

Auto-import completions will suggest symbols from `flask`, `requests`, the standard library, and your own workspace files — but not from transitive dependencies like `werkzeug`, `urllib3`, or `certifi`.

## When to Enable

- Your project has many installed packages but you only import from a small set of direct dependencies.
- The completion list is cluttered with suggestions from packages you don't directly use.
- You are in `default` or `light` mode and want the focused suggestion behavior that `full` mode provides by default.

## When to Disable

- Your project intentionally imports from transitive dependencies (e.g., `werkzeug` utilities in a Flask project).
- You want auto-import completions from editable packages outside the workspace that are not recognized as direct dependencies.
- You don't maintain a `requirements.txt` or `pyproject.toml` and want all installed packages available.

## Related Settings

- [`python.analysis.autoImportCompletions`](python_analysis_autoImportCompletions.md) — enable or disable auto-import completions entirely
- [`python.analysis.packageIndexDepths`](python_analysis_packageIndexDepths.md) — control how deeply packages are indexed for auto-imports
- [`python.analysis.languageServerMode`](python_analysis_languageServerMode.md) — preset modes that adjust this and other settings

---

_This document was generated with the assistance of AI and has been reviewed by humans for accuracy and completeness._

Last content update aligned with [Pylance 2026.4.102](https://github.com/microsoft/pylance-release/blob/fcc2bdc9c3ccae39c2066434b0868ba521d5fe40/CHANGELOG.md#20264102-23-november-2026-prerelease).
