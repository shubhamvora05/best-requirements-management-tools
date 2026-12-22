# Requirements Management in Azure DevOps

**Yes, you can manage requirements in Azure DevOps.** Requirements are work items, so they can link to code, builds and tests. Azure DevOps on its own suits teams with a simple backlog. Teams that need numbered specifications, comparable baselines or formal sign-off usually add an extension.

> Modern Requirements maintains this page and makes an extension for Azure DevOps.

## What Azure DevOps calls a requirement

The name depends on the process your project uses:

| Process | Requirement type |
| --- | --- |
| Basic | Issue |
| Agile | User Story |
| Scrum | Product Backlog Item |
| CMMI | Requirement |

Epics and Features group them, and you can add your own types and fields. Source: [Microsoft Learn](https://learn.microsoft.com/en-us/azure/devops/cross-service/manage-requirements?view=azure-devops).

## What you can do without an add-on

- Write requirements as work items, and arrange them under features and epics.
- Link them to each other, and to branches, pull requests, builds and releases.
- See each work item's history.
- Find items with queries, and track them on boards.

## Where teams usually need more

| You need to | On its own | With an extension |
| --- | --- | --- |
| Give reviewers a numbered specification | Work items are records, not a document | Write and read requirements as a document backed by work items |
| Freeze an approved set and compare it later | Each item has its own history | Save a baseline of the whole set, and compare two baselines |
| Prove who approved what | A state change shows who moved an item | Run a review with named approvers and a report |
| See all coverage in one table | Links are stored on each item | Build a trace matrix across requirements and tests |
| Bring in Word or ReqIF files | CSV import | Import documents and turn them into work items |

If none of these is a problem for you, stay with plain Azure DevOps.

## A setup that works

1. **Agree on three levels.** For example, Epic for the business need, Feature for the capability, and User Story or Requirement for the detail.
2. **Pick one link type for each relationship.** Use Parent and Child for breakdown, and Tested By for tests. Write the choice down.
3. **Add only the fields you will use.** Source, priority and verification method cover most teams.
4. **Define "approved".** Decide which state means approved, and who may set it.
5. **Save a query for gaps.** Find requirements with no test, and look at it every sprint.
6. **Change requirements in one place.** If a Word copy exists, mark it as a copy.

## Our products

All four run inside Azure DevOps. You can use one without the others.

| Product | Use it when |
| --- | --- |
| [Modern Requirements4DevOps](https://www.modernrequirements.com/products/modern-requirements4devops/) | You need documents, traceability, baselines, reviews or reports |
| [Copilot4DevOps](https://www.modernrequirements.com/copilot4devops/) | You want AI help to write, check or convert requirements |
| [Agents4DevOps](https://www.modernrequirements.com/agents4devops/) | You want AI agents that act on Azure DevOps events, with a person approving |
| [Compliance4DevOps](https://www.modernrequirements.com/compliance4devops/) | You have to show evidence against a standard |

The other tools in our [comparison](../README.md) keep requirements in their own database. Several of them can connect to Azure DevOps.

## Videos

- [Requirements management in Azure DevOps: getting started](https://www.youtube.com/watch?v=Lk48025qzZ4)
- [Epics, features and user stories: how the hierarchy works](https://www.youtube.com/watch?v=VJEjoxzdVc8)
- [Baseline and compare requirement versions](https://www.youtube.com/watch?v=swSadQXkZDk)
- [Run reviews and approvals](https://www.youtube.com/watch?v=gRxuTYppzLA)
- [Native integration vs software connectors](https://www.youtube.com/watch?v=MYXCmfXUcnw)

## Next

- [Free templates: RTM, BRD, SRS and requirements gathering](../templates/)
- [AI agents in Azure DevOps](azure-devops-ai-agents.md)
