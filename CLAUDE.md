# Stroke Segmentor

Python package `stroke_segmentor` (Poetry): ischemic stroke lesion segmentation in MRI.

## Layout
- `stroke_segmentor/`: package with `inferer.py` (segmentation entry point), `model_handler.py` (model loading), `zenodo.py` (download of the model weights from Zenodo) and `utils/`.
- `tests/`: pytest suite (`test_inferer.py`, `test_model_handler.py`, `test_zenodo.py`). `docs/`: Sphinx documentation. `CONTRIBUTING.md`.

## Commands
```bash
poetry install --with dev
poetry run pytest
poetry run flake8 . --select=E9,F63,F7,F82
```
Python ^3.9, CI tests 3.9 to 3.13. Versions come from git tags (poetry-dynamic-versioning).

## Project-specific review points
- Downloads: check that downloaded weights are verified or cached as before, and that the tests mock the network (`pytest-mock`).
- Input handling of the inferer (channel order, orientation, intensity scaling) changes results of every user.

## Rules for reviews and answers

- This repository is public, so everything you write here is public. Never quote patient data, credentials or private information about people.
- Claude pushes only when a user with write access asks for it with `@claude`. It never pushes to the default branch and never force-pushes. It works on the branch of the pull request, or on a new branch. For a pull request from a fork it pushes to a branch `pr-N` of this repository, not to the fork. A review that nobody asked to fix does not push.
- Report problems that a change introduces and that you checked, with the file and line. Do not comment on formatting: the lint workflow checks it with black, and a separate autoformat workflow fixes it. Never write a slash command (a word that starts with `/`) in a comment, because comments can trigger that workflow.
- Check the numerics of image code: array axes and orientation, voxel spacing, dtype and value range, and whether label maps stay integer-valued.
- Check that a change keeps the public API and the documented behavior (README and the Sphinx documentation in `docs/source`, where the repository has one) consistent, and that new behavior has a test.
