# jupyter-monokai-theme

Monokai theme for JupyterLab 4 and JupyterLite: UI, editor syntax colours and outputs.

```
pip install jupyter-monokai-theme
```

Then pick *Settings → Theme → Monokai*.

Demo: https://derthorsten.github.io/nicelite/

## Development

```
pixi run build    # builds the labextension and a wheel in dist/
```

## Release

Bump the version in `package.json` and `pyproject.toml`, then publish a GitHub
release. CI uploads the wheel to PyPI.
