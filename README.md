# ci-multi-job-pipeline

[![Python Calculator CI](https://github.com/mustafa-yusuf-d/ci-multi-job-pipeline/actions/workflows/python-ci.yml/badge.svg?branch=main&event=push)](https://github.com/mustafa-yusuf-d/ci-multi-job-pipeline/actions/workflows/python-ci.yml)

This project builds on my first pipeline, [ci-first-pipeline](https://github.com/mustafa-yusuf-d/ci-first-pipeline). It splits the single job into separate `lint`, `test` and `build` jobs linked with `needs`, and adds a version matrix, dependency caching and a build artifact.

## What the pipeline does

The workflow is `.github/workflows/python-ci.yml`.

- **lint** runs `ruff` to check the Python code for lint errors.
- **test** runs the `unittest` module to check that each function gives the correct output. It uses a matrix, so it runs once on Python 3.12 and once on 3.13.
- **build** uploads the application as an artifact.

`lint` and `test` run in parallel. `build` only runs when both of them pass, so a broken application is never packaged.

## Triggers

The workflow runs on a push to `main` and on pull requests into `main`. Nothing else starts it, so a push to another branch does not run it until a pull request is opened.

## Caching

The `lint` job caches pip's download cache. The run that first saves it stores the downloaded dependencies, and later runs restore them instead of downloading again. The cache key includes the operating system, the Python version and a hash of `requirements.txt`, so changing the requirements file produces a cache miss.

## Artifact

`build` uploads an artifact called `python-calc.<commit SHA>` containing `calc.py` and `requirements.txt`. On a pull request run, the SHA comes from a temporary merge commit that GitHub creates for that run, so it does not match any commit in my history. On a push to `main` it matches a real commit.

## Branch protection

A ruleset on `main` requires a pull request, and requires the `lint` and `test` checks (both Python versions) to pass before merging. `build` is not a required check. Nobody can push straight to `main`.

## Action versions

I updated `actions/checkout` and `actions/setup-python` to v7 to move off the deprecated Node.js 20 runtime, after a warning in GitHub Actions flagged it. The warning no longer appears on the run summary.

## What broke and how I fixed it

My branch protection did not block me at first. I created a ruleset on `main` so changes could only arrive through a pull request, then tested it by pushing a commit straight to `main` from the terminal. The push went through, and the output said the rule violations had been bypassed, because as the repository admin I was allowed to skip the ruleset. I changed it so that nobody, including the admin, can push to `main`. I tested again with an empty commit, and this time GitHub rejected the push.

## Running it locally

```bash
pip install -r app/requirements.txt
ruff check .
python3 -m unittest discover -v
```

## What I would improve next

- Add `build` to the required status checks, so a pull request whose build fails can't be merged even if the tests pass.
- Package the application in a Docker container, so it runs the same on any machine.
