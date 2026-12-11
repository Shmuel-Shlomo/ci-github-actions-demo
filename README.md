# ci-github-actions-demo
Continuous Integration and GitHub Actions Objective:  This assignment will help you practice implementing Continuous Integration (CI) and writing  workflows using GitHub Actions. You will gain hands-on experience with automation, CI  pipelines, and cron scheduling

## A practice project for Continuous Integration (CI) with GitHub Actions.
![Basic-GitHub01](https://github.com/Shmuel-Shlomo/ci-github-actions-demo/actions/workflows/Basic-GitHub01.yaml/badge.svg)
![runPyTst-GitHub02](https://github.com/YOUR_USERNAME/ci-github-actions-demo/actions/workflows/runPyTst-GitHub02.yaml/badge.svg)
![cronSchedule-03](https://github.com/Shmuel-Shlomo/ci-github-actions-demo/actions/workflows/cronSchedule-03.yaml/badge.svg)
![Matrix-Builds-04](https://github.com/Shmuel-Shlomo/ci-github-actions-demo/actions/workflows/Matrix-Builds-04.yaml/badge.svg)
![BonusTask-05](https://github.com/Shmuel-Shlomo/ci-github-actions-demo/actions/workflows/BonusTask-05.yaml/badge.svg)

## Workflows

| File | Trigger | What it does |
|------|---------|--------------|
| `Basic-GitHub01.yaml` | Push to `main` | Checks out the code and prints a greeting |
| `runPyTst-GitHub02.yaml` | Push to `main` | Sets up Python 3.9 and runs the unit tests |
| `cronSchedule-03.yaml` | Daily at 00:00 UTC, or manual | Checks out the code and prints a success message |
| `Matrix-Builds-04.yaml` | Push to `main` | Runs the unit tests on Python 3.7, 3.8, 3.9 and 3.10 |
| `BonusTask-05.yaml` | Manual | Runs the unit tests on a self-hosted runner |

## How to run
Push any commit to `main`, then open the **Actions** tab to see the logs.

## How to check result 
Open your repo on GitHub and click the Actions tab.
Click the latest Basic-GitHub01 run.
Click the hello job.
### 1."Basic-GitHub01.yamlBasic-GitHub01.yaml" 
  Expand Print greeting. You should see Hello, CI with GitHub Actions!.
### 2. "runPyTst-GitHub02.yaml"
  Run python -m unittest -v test_main.py
  test_negative_numbers (test_main.TestAdd) ... ok
  test_positive_numbers (test_main.TestAdd) ... ok
  test_zero (test_main.TestAdd) ... ok
### 3. cronSchedule-03.yaml
1. Open the **Actions** tab and select **cronSchedule-03**.
2. Click **Run workflow**, or wait for the daily run.
3. Open the **scheduled-build** job and expand **Print message**. You should see:
```text
Scheduled build completed successfully!
```
### 4. Matrix-Builds-04.yaml
1. Open the **Actions** tab and click the latest **Matrix-Builds-04** run.
2. You should see four jobs, one for each Python version.
3. Open each job and expand **Run tests**. Each should end with `OK`.
   This workflow uses `ubuntu-22.04` because Python 3.7 is not available on newer runners.
### 5. BonusTask-05.yaml (self-hosted runner)

1. Start the runner with `./run.sh`.
2. In the **Actions** tab, select **BonusTask-05** and click **Run workflow**.
3. Open the **self-hosted-test** job. **Run tests** should end with `OK`.

A green check ✅ means Task 1 is done. Take a screenshot in case you need proof for submission


