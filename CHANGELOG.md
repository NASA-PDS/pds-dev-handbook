# Changelog

## [Unreleased]

Initial release, built from the org's "State of Terraform" audit and the existing draft Terraform Development Guidelines.

- `TERRAFORM_GUIDELINES.md` — Must-Have/Should-Have Terraform requirements for PDS/PDC repos.
- `scripts/validate_terraform.py` / `pds.terra_wrangler` package — static validator for the checkable subset of the guidelines, with text/JSON/GitHub Actions output modes.
- `terra-wrangler` console script (via `pip install`).
- The repository is named `pds-dev-handbook`; the validator package and console script keep the `terra-wrangler` name.
- The repository has no SonarCloud project, so the Sonar scan step and `sonar-project.properties` are removed.

*This changelog will be regenerated automatically by [github_changelog_generator](https://github.com/github-changelog-generator/github-changelog-generator) once releases exist — see `unstable-cicd.yaml`/`stable-cicd.yaml`.*
