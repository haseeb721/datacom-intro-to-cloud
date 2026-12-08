# Datacom Introduction to Cloud

Forage job simulation — **Task 2: Create a GitHub Action workflow**.

This repository holds my first GitHub Actions workflow. It uses a
repository variable (`WELCOME_MESSAGE`, set under Settings > Secrets and
variables > Actions > Variables) and prints it when the workflow runs.

## Workflow

`.github/workflows/first-workflow.yml` — runs on every push and can also be
triggered manually (`workflow_dispatch`). It checks out the repository and
prints the value of the `WELCOME_MESSAGE` variable.

## Repository

https://github.com/haseeb721/datacom-intro-to-cloud
