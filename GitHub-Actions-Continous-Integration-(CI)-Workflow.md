# GitHub Actions

Continuous integration (CI) is a software practice that requires frequently committing code to a shared repository. In this project, we use GitHub Actions as our CI solution. The YAML setup file is under `.github/workflows/python-publish.yml` in our repo. For more information on GitHub Actions, please refer to [here](https://docs.github.com/en/actions).

# Current CI Workflow

- In the current YAML file, we have two events that will trigger several steps in the job runner. Either when the feature branch opens a new pull request to the main branch, or when the feature branch merges with the main branch, the job runner will start to execute the CI process.
- The job runner will install the necessary Python package and dependencies, then run the Pytest unit tests with lines of coverage.
- Once the CI workflow completes, we can check out the result in the repo's [Github Actions page](https://github.com/MSWE-Teaching-Management-Capstone/TeachingManagementWebApplication/actions).
- If any CI workflow fails, GitHub will automatically send an email to notify to the organization team members.

# Next Step

We only set up the unit tests in the current CI workflow. In the future, if we have the integration test, we can also set up another runner to run the such test. You can also organize multiple workflows in different YAML files.

