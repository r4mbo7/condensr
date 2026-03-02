# Release Process

This project uses [Commitizen](https://commitizen-tools.github.io/commitizen/) for automated versioning and [PyPI Trusted Publishing (OIDC)](https://docs.pypi.org/trusted-publishers/) for secure, secret-less releases via GitLab CI.

## 1. Development & Merging

1.  Work on a feature branch (e.g., `feat/my-feature`).
2.  Use [Conventional Commits](https://www.conventionalcommits.org/) (e.g., `feat: ...`, `fix: ...`).
3.  Open a Merge Request on GitLab.
4.  Once reviewed and passing CI, merge the MR into `main`.

## 2. Triggering a Release

A release is triggered from your local machine on the `main` branch.

### Prerequisites

Ensure you have `commitizen` installed:
```bash
pip install commitizen
```

### Steps

1.  **Switch to main and pull latest changes:**
    ```bash
    git checkout main
    git pull origin main
    ```

2.  **Generate the version bump and changelog:**
    ```bash
    # Review what will happen
    cz bump --dry-run

    # Perform the bump (updates pyproject.toml and CHANGELOG.md, creates a local tag)
    cz bump
    ```

3.  **Push the release to GitLab:**
    ```bash
    # Pushing the tag is what triggers the PyPI publishing pipeline
    git push origin main --tags
    ```

### 1. PyPI Configuration (One-time)

1.  Log in to [PyPI](https://pypi.org/manage/account/publishing/).
2.  Add a new **GitLab** publisher:
    - **GitLab Project Name**: `condensr`
    - **GitLab Username/Organization**: `cdlr75`
    - **Environment Name**: `release` (This **must** match the name in `.gitlab-ci.yml`)

### 2. GitLab Configuration (One-time)

1.  Go to **Operate > Environments** in your GitLab project.
2.  Create an environment named `release`.
3.  (Recommended) Go to **Settings > CI/CD > Protected Environments** and protect `release` so only Maintainers can deploy.

## Troubleshooting

- **Tag Format**: The project uses `X.Y.Z` (no `v` prefix). `commitizen` and `setuptools-scm` are configured to handle this.
- **CI Failures**: If the `publish-pypi` job fails, check the GitLab CI logs. Ensure the `release` environment is correctly configured and protected in GitLab.
- **PyPI Configuration**: Ensure the project is registered as a "Trusted Publisher" on PyPI for this GitLab repository.
