# Overview

Azure DevOps Pipelines YAML template used to run Renovate and AzDoMerger. The job configures Git, merges open Renovate pull requests, runs Renovate, then merges again. When `runs` is set, Renovate is executed once per working directory.

The service connections must use Workload Identity Federation. Each Azure CLI step requests an Azure DevOps access token for the identity behind the connection.

## Prerequisites

- The Renovate and AzDoMerger identities each need a Basic license in Azure DevOps.
- The Renovate service principal needs the Force Push permission on the target repositories.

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
 runs                          | array    | No           | []                                        | Working directories to run Renovate in. When empty, Renovate runs once from the repository root.
 env                           | object   | No           |                                           | Extra environment variables passed to the Renovate step.

## Templates

- [steps.yml](steps.yml) - Full Renovate job: Git setup, AzDoMerger, Renovate, AzDoMerger.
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

steps:
- template: renovate/steps.yml@templates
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

steps:
- template: renovate/steps.yml@templates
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
