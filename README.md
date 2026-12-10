# ci-github-actions-demo
Continuous Integration and GitHub Actions Objective:  This assignment will help you practice implementing Continuous Integration (CI) and writing  workflows using GitHub Actions. You will gain hands-on experience with automation, CI  pipelines, and cron scheduling

![Basic-GitHub01](https://github.com/Shmuel-Shlomo/ci-github-actions-demo/actions/workflows/Basic-GitHub01.yaml/badge.svg)
![runPyTst-GitHub02](https://github.com/YOUR_USERNAME/ci-github-actions-demo/actions/workflows/runPyTst-GitHub02.yaml/badge.svg)

A practice project for Continuous Integration (CI) with GitHub Actions.

## Workflows

| File | Trigger | What it does |
|------|---------|--------------|
| `Basic-GitHub01.yaml` | Push to `main` | Checks out the code and prints a greeting |
| `runPyTst-GitHub02.yaml` | Push to `main` | Sets up Python 3.9 and runs the unit tests |

## How to run
Push any commit to `main`, then open the **Actions** tab to see the logs.

## 1. How to check result 
Open your repo on GitHub and click the Actions tab.
Click the latest Basic-GitHub01 run.
Click the hello job.
## 2. Run tests locally
`python3 -m unittest -v ./running-Tests/test_main.py`

### 1."Basic-GitHub01.yamlBasic-GitHub01.yaml" 
  Expand Print greeting. You should see Hello, CI with GitHub Actions!.
### 2. "runPyTst-GitHub02.yaml"
  Run python -m unittest -v test_main.py
  test_negative_numbers (test_main.TestAdd) ... ok
  test_positive_numbers (test_main.TestAdd) ... ok
  test_zero (test_main.TestAdd) ... ok

A green check ✅ means Task 1 is done. Take a screenshot in case you need proof for submission
