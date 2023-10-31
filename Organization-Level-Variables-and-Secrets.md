# Organization Level Variables and Secrets

[Github Actions](https://docs.github.com/en/actions) accommodate [Variables](https://docs.github.com/en/actions/learn-github-actions/variables) and [Secrets](https://docs.github.com/en/actions/security-guides/using-secrets-in-github-actions) in your workflows. Variables and secrets can be set at the Organization, Repository, and Environment levels. When creating organizational level variables and secrets, the following conventions should be followed:

- Names are all upper case
- Underlines separate words
- The following format should be used:
  - `<BU>_[<TEAM>]_<NAME>`
    - Business Unit Abbreviation
    - Optional Team Name
    - The variable or secret name
  - The business unit `VUENT` can be used to indicate Vanderbilt University Enterprise.
  - See business unit abbreviations [here](https://github.com/The-Vanderbilt-University/vuit-repo-creation-iac/blob/main/departments-business-units-and-divisions.md#business-units).

## Examples

| Variable / Secret                    | Business Unit | Team       | Name               |
| ------------------------------------ | ------------- | ---------- | ------------------ |
| `VUIT_DOCKER_REG`                    | VUIT          | None       | DOCKER_REG         |
| `VUIT_ADI_AWS_DEFAULT_REGION`        | VUIT          | ADI        | AWS_DEFAULT_REGION |
| `VUIT_ADI_ADMSOL_ECS_CLUSTER_PREFIX` | VUIT          | ADI_ADMSOL | ECS_CLUSTER_PREFIX |

## Team Level Secrets
Team level secrets should be restricted to those repositories owned by the team.
