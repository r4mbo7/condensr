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

## 3. Automated CI/CD Flow

Once the tag is pushed to GitLab:

1.  **Build**: GitLab CI builds the source distribution (`sdist`) and wheel (`wheel`).
2.  **Versioning**: `setuptools-scm` automatically reads the version from the Git tag and injects it into the build artifacts.
3.  **Publish**: The `publish-pypi` job requests a short-lived OIDC token from PyPI and uploads the artifacts using `twine`.

## Troubleshooting

- **Tag Format**: The project uses `X.Y.Z` (no `v` prefix). `commitizen` and `setuptools-scm` are configured to handle this.
- **CI Failures**: If the `publish-pypi` job fails, check the GitLab CI logs. Ensure the `release` environment is correctly configured and protected in GitLab.
- **PyPI Configuration**: Ensure the project is registered as a "Trusted Publisher" on PyPI for this GitLab repository.
