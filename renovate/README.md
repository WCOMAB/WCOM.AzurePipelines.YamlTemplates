# Overview

Azure DevOps Pipelines YAML template used to run Renovate and AzDoMerger. The pipeline configures Git, merges open Renovate pull requests, runs Renovate, then merges again. Consumers start from `stages.yml`. The pipeline always starts with an AzDoMerger stage. Repositories are listed in the consumer pipeline YAML and passed to Renovate. A flat list is one Renovate stage. Grouped repositories are a map of group name to repository list, and each group is a stage. Dots in group names are replaced with underscores in the stage name. The display name keeps the original value.

The service connections must use Workload Identity Federation. Each Azure CLI step requests an Azure DevOps access token for the identity behind the connection.

## Prerequisites

- The Renovate and AzDoMerger identities each need a Basic license in Azure DevOps.
- The agent must have the Renovate CLI on `PATH`.

## Parameters

 **Parameter**                 | **Type** | **Required** | **Default value**                         | **Description**
-------------------------------|----------|--------------|-------------------------------------------|-------------------------------------------
 renovateServiceConnection     | string   | Yes          |                                           | Azure Resource Manager service connection for the Renovate identity.
 azdoMergerServiceConnection   | string   | Yes          |                                           | Azure Resource Manager service connection for the AzDoMerger identity.
 azdoMergerAuthor              | string   | No           |                                           | Azure DevOps identity GUID of the AzDoMerger approver. When omitted, taken from the AzDoMerger service connection token.
 organization                  | string   | No           |                                           | Azure DevOps organization. When omitted, taken from `System.CollectionUri`.
 project                       | string   | No           |                                           | Azure DevOps project. When omitted, taken from `System.TeamProject`.
 azdoMergerArguments           | string   | No           | '-p -m -v'                                | Extra arguments passed to `azdomerger`.
 gitUserEmail                  | string   | No           |                                           | Git commit email used by Renovate.
 gitUserName                   | string   | No           | 'Renovate Bot'                            | Git commit name used by Renovate.
 renovateCommand               | string   | No           | 'renovate'                                | Command used to start Renovate. The template fails the step when this command returns a non-zero exit code.
 rateLimitWaitSeconds          | number   | No           | 0                                         | Seconds to wait between AzDoMerger and Renovate. `0` skips the wait.
 timeoutInMinutes              | number   | No           | 0                                         | Step timeout in minutes. `0` keeps the default task timeout.
 repositories                  | object   | Yes          | {}                                        | Repositories for Renovate. A flat list of `Project/Repo` strings is one Renovate stage. A map of group name to repository list is one stage per group. The template writes the current list to `RENOVATE_REPOSITORIES` as JSON. `config.js` must read that variable.
 env                           | object   | No           |                                           | Extra environment variables passed to the Renovate step.

`config.js` reads the pipeline list with:

```js
repositories: process.env.RENOVATE_REPOSITORIES?.trim()
  ? JSON.parse(process.env.RENOVATE_REPOSITORIES)
  : [],
```

A flat pipeline list writes every repository to `RENOVATE_REPOSITORIES`. A grouped list writes only the current group's repositories.

## Templates

- [stages.yml](stages.yml) - Entry point. AzDoMerger stage, then Renovate stages.
- [run_stage.yml](run_stage.yml) - One Renovate stage: Git setup, Renovate, AzDoMerger.
- [git.yml](git.yml) - Configure Git user name and email.
- [azdomerger.yml](azdomerger.yml) - Acquire a bearer token and run AzDoMerger.
- [renovate.yml](renovate.yml) - Acquire a bearer token and run Renovate.
- [wait.yml](wait.yml) - Optional rate-limit wait.

## Examples

### Minimum needed

```yaml
name: $(Year:yyyy).$(Month).$(DayOfMonth)$(Rev:.r)

schedules:
  - cron: '0 3 * * *'
    displayName: 'Every day at 3am'
    branches:
      include: [main]
    always: true

trigger:
- main

pool: agentPool

resources:
  repositories:
    - repository: templates
      type: github
      endpoint: GitHubPublic
      name: WCOMAB/WCOM.AzurePipelines.YamlTemplates
      ref: refs/heads/main

stages:
- template: renovate/stages.yml@templates
  parameters:
    renovateServiceConnection: Renovate.AzDo
    azdoMergerServiceConnection: AzDoMerger.AzDo
    gitUserEmail: renovate@example.com
    repositories:
      - ProjectA/RepoOne
      - ProjectA/RepoTwo
      - ProjectB/RepoThree
```

### Optional parameters

```yaml
name: $(Year:yyyy).$(Month).$(DayOfMonth)$(Rev:.r)

schedules:
  - cron: '0 3 * * *'
    displayName: 'Every day at 3am'
    branches:
      include: [main]
    always: true

trigger:
- main

pool: agentPool

resources:
  repositories:
    - repository: templates
      type: github
      endpoint: GitHubPublic
      name: WCOMAB/WCOM.AzurePipelines.YamlTemplates
      ref: refs/heads/main

stages:
- template: renovate/stages.yml@templates
  parameters:
    renovateServiceConnection: Renovate.AzDo
    azdoMergerServiceConnection: AzDoMerger.AzDo
    gitUserEmail: renovate@example.com
    rateLimitWaitSeconds: 120
    timeoutInMinutes: 240
    env:
      nugetToken: $(NUGET_TOKEN)
    repositories:
      - ProjectA/RepoOne
      - ProjectA/RepoTwo
      - ProjectB/RepoThree
```

### Grouped repositories

Each group is a stage. The pipeline starts with an AzDoMerger stage, then runs Renovate and AzDoMerger in each group stage. `config.js` must read `RENOVATE_REPOSITORIES`.

```yaml
stages:
- template: renovate/stages.yml@templates
  parameters:
    renovateServiceConnection: Renovate.AzDo
    azdoMergerServiceConnection: AzDoMerger.AzDo
    gitUserEmail: renovate@example.com
    rateLimitWaitSeconds: 120
    timeoutInMinutes: 240
    repositories:
      Common:
        - Common/Bicep.Networking
        - Common/Events
      WCOM:
        - WCOM/Delivery.Apim
        - WCOM/Delivery.CloudProcess
```
