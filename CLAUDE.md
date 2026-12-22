# Tutorials

This repository has no package. It holds Jupyter notebooks that show how to use the BrainLes packages: `AURORA/`, `BraTS/`, `BraTS-Toolkit/`, `panoptica/` and `preprocessing/` (each with `data/` and a `utils.py` helper, the notebooks are the main content).

## Review points
- Notebooks must run top to bottom against the released version of the package they show. Check that every import, function name and argument exists in that package.
- Review the notebook source (cells and outputs) in the diff. Outputs must not contain absolute paths of a person's computer, patient identifiers or large embedded images.
- Data in `data/` folders must be public example data. Never add data of real patients.
- Do not comment on formatting of notebook JSON.

## Rules for reviews and answers

- This repository is public, so everything you write here is public. Never quote patient data, credentials or private information about people.
- Claude only reviews and answers in this repository, it does not push to branches.
- Report problems that a change introduces and that you checked, with the file and line. Do not comment on formatting: it is done automatically by black (a maintainer comments `/format` on the pull request).
- Check the numerics of image code: array axes and orientation, voxel spacing, dtype and value range, and whether label maps stay integer-valued.
- Check that a change keeps the public API and the documented behavior (README, `docs/`) consistent, and that new behavior has a test.
