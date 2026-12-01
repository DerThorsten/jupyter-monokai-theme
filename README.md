# jupyter-monokai-theme

Monokai theme for JupyterLab 4 and JupyterLite: UI, editor syntax colours and outputs.

```
pip install jupyter-monokai-theme
```

Then pick *Settings → Theme → Monokai*.

Demo (together with [jupyter-codemirror-extras](https://github.com/DerThorsten/jupyter-codemirror-extras)):
https://derthorsten.github.io/jupyter-monokai-theme/lab/index.html?path=demo.ipynb

## Development

```
pixi run build    # builds the labextension and a wheel in dist/
pixi run lite     # builds the JupyterLite demo site in _site/
```

## Release

Bump the version in `package.json` and `pyproject.toml`, then publish a GitHub
release. CI uploads the wheel to PyPI.
