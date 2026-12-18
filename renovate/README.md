# Overview

Azure DevOps Pipelines YAML template used to run Renovate and AzDoMerger. The pipeline configures Git, merges open Renovate pull requests, runs Renovate, then merges again. Consumers start from `stages.yml`. When `runs` is set, each working directory is a stage. When `repositories` is set, the repository list is passed to Renovate and `runs` is ignored. Grouped repositories are one stage per group.

The service connections must use Workload Identity Federation. Each Azure CLI step requests an Azure DevOps access token for the identity behind the connection.

## Prerequisites

- The Renovate and AzDoMerger identities each need a Basic license in Azure DevOps.

## Parameters

 **Parameter**                 | **Type** | **Required** | **Default value**                         | **Description**
-------------------------------|----------|--------------|-------------------------------------------|-------------------------------------------
 renovateServiceConnection     | string   | Yes          |                                           | Azure Resource Manager service connection for the Renovate identity.
 azdoMergerServiceConnection   | string   | Yes          |                                           | Azure Resource Manager service connection for the AzDoMerger identity.
 azdoMergerAuthor              | string   | Yes          |                                           | Azure DevOps identity GUID of the AzDoMerger approver.
 organization                  | string   | No           |                                           | Azure DevOps organization. When omitted, taken from `System.CollectionUri`.
 project                       | string   | No           |                                           | Azure DevOps project. When omitted, taken from `System.TeamProject`.
 azdoMergerArguments           | string   | No           | '-p -m -v'                                | Extra arguments passed to `azdomerger`.
 gitUserEmail                  | string   | No           |                                           | Git commit email used by Renovate.
 gitUserName                   | string   | No           | 'Renovate Bot'                            | Git commit name used by Renovate.
 renovateCommand               | string   | No           | `npx -c 'pwsh -File renovate.ps1'`        | Command used to start Renovate.
 rateLimitWaitSeconds          | number   | No           | 0                                         | Seconds to wait between AzDoMerger and Renovate. `0` skips the wait.
 timeoutInMinutes              | number   | No           | 0                                         | Step timeout in minutes. `0` keeps the default task timeout.
 runs                          | array    | No           | []                                        | Working directories to run Renovate in. Each entry is a stage. When empty, Renovate runs once from the repository root. Ignored when `repositories` is set.
 repositories                  | array    | No           | []                                        | Repositories for Renovate. A flat list of `Project/Repo` strings is one Renovate stage. A list of groups with `group` and `repositories` is one stage per group. When set, the template writes the current list to `RENOVATE_REPOSITORIES` as JSON. `config.js` must read that variable.
 env                           | object   | No           |                                           | Extra environment variables passed to the Renovate step.

`config.js` can take the pipeline list with:

```js
repositories: process.env.RENOVATE_REPOSITORIES
  ? JSON.parse(process.env.RENOVATE_REPOSITORIES)
  : [],
```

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
    renovateServiceConnection: $(renovateServiceConnection)
    azdoMergerServiceConnection: $(azdoMergerServiceConnection)
    azdoMergerAuthor: $(azdoMergerAuthor)
    gitUserEmail: renovate@example.com
```

### Multiple Renovate runs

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
    renovateServiceConnection: $(renovateServiceConnection)
    azdoMergerServiceConnection: $(azdoMergerServiceConnection)
    azdoMergerAuthor: $(azdoMergerAuthor)
    gitUserEmail: renovate@example.com
    renovateCommand: ./renovate.ps1
    rateLimitWaitSeconds: 120
    timeoutInMinutes: 240
    env:
      nugetToken: $(NUGET_TOKEN)
    runs:
      - ProjectA
      - ProjectB
      - ProjectC
```

### Repositories from the pipeline

```yaml
stages:
- template: renovate/stages.yml@templates
  parameters:
    renovateServiceConnection: $(renovateServiceConnection)
    azdoMergerServiceConnection: $(azdoMergerServiceConnection)
    azdoMergerAuthor: $(azdoMergerAuthor)
    gitUserEmail: renovate@example.com
    repositories:
      - ProjectA/RepoOne
      - ProjectA/RepoTwo
      - ProjectB/RepoThree
```

### Grouped repositories

Each group is a stage. The pipeline starts with an AzDoMerger stage, then runs Renovate and AzDoMerger in each group stage.

```yaml
stages:
- template: renovate/stages.yml@templates
  parameters:
    renovateServiceConnection: $(renovateServiceConnection)
    azdoMergerServiceConnection: $(azdoMergerServiceConnection)
    azdoMergerAuthor: $(azdoMergerAuthor)
    gitUserEmail: renovate@example.com
    rateLimitWaitSeconds: 120
    timeoutInMinutes: 240
    repositories:
      - group: Common
        repositories:
          - Common/Bicep.Networking
          - Common/Events
      - group: WCOM
        repositories:
          - WCOM/Delivery.Apim
          - WCOM/Delivery.CloudProcess
```
