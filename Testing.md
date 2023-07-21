[Home](https://github.com/jfuruness/bgpy/wiki)

This repository uses a variety of linters and pytest for it's testing. It also uses github action and tox. If you'd like to run these individually, locally, you can run:

```bash
cd bgpy
ruff bgpy  # syntax checker
mypy bgpy  # type checker
black bgpy  # style auto formatter
pytest bgpy  # Runs through all the tests
```

If you want to run the automated tests locally:

```bash
cd bgpy
tox
```

Otherwise, whenever you push your code, github actions will automatically run all linters and tests in github