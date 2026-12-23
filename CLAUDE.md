# Tutorials

This repository has no package. It holds Jupyter notebooks that show how to use the BrainLes packages: `AURORA/`, `BraTS/`, `BraTS-Toolkit/`, `panoptica/` and `preprocessing/` (the notebooks are the main content, most folders also have a `data/` folder with example data, and `AURORA/`, `BraTS/`, `BraTS-Toolkit/` and `preprocessing/` a `utils.py` helper).

## Review points
- Notebooks must run top to bottom against the released version of the package they show. Check that every import, function name and argument exists in that package.
- Review the notebook source (cells and outputs) in the diff. Outputs must not contain absolute paths of a person's computer, patient identifiers or large embedded images.
- Data in `data/` folders must be public example data. Never add data of real patients.
- The autoformat workflow formats notebooks with black too, so do not comment on the formatting of notebook JSON.

## Rules for reviews and answers

- This repository is public, so everything you write here is public. Never quote patient data, credentials or private information about people.
- Claude pushes only when a user with write access asks for it with `@claude`. It never pushes to the default branch and never force-pushes. It works on the branch of the pull request, or on a new branch. For a pull request from a fork it pushes to a branch `pr-N` of this repository, not to the fork. A review that nobody asked to fix does not push.
- Report problems that a change introduces and that you checked, with the file and line. Do not comment on formatting: the lint workflow checks it with black, and a separate autoformat workflow fixes it. Never write a slash command (a word that starts with `/`) in a comment, because comments can trigger that workflow.
- Check that a change keeps the documented behavior (README) consistent.
