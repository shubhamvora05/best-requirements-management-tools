# AI Agents in Azure DevOps

**An AI agent in Azure DevOps acts when something happens, such as a work item changing state. An AI assistant waits for you to ask.** That makes agents useful for repeated checks, and it makes approval rules essential.

> Modern Requirements maintains this page and makes Agents4DevOps, described below.

## Assistant or agent?

| | Assistant | Agent |
| --- | --- | --- |
| Starts when | A person asks | An event happens |
| Good for | Drafting, rewriting, answering | Checks and follow-up work that repeat |
| Main risk | A person accepts a poor draft | It does the wrong thing many times before anyone looks |
| Main control | The person reading it | Approval steps, limits and logs |

## Good first jobs for an agent

Start with jobs where a mistake is easy to see and easy to undo.

1. **Check new requirements.** When someone adds one, the agent comments on vague words and missing acceptance criteria.
2. **Flag affected tests.** When an approved requirement changes, it lists the linked tests that need another look.
3. **Draft test cases.** When a requirement is approved, it drafts tests for a tester to accept.
4. **Find gaps before a release.** It lists requirements with no passing test.
5. **Summarize a sprint.** It drafts release notes from closed items.

Leave deleting items, approving requirements and closing risks to people.

## Rules to set before you switch one on

- [ ] A named person owns the agent.
- [ ] It has its own identity, so the history shows what it did.
- [ ] It can reach only the projects and fields it needs.
- [ ] It suggests first. Let it change things only after weeks of good suggestions.
- [ ] A named person approves anything that touches an approved requirement.
- [ ] Every run is logged, with the event, the action and the result.
- [ ] There is a limit on runs per hour, and one switch to stop it.
- [ ] Someone reviews a sample of its work every month.

## Ways to do it

| Option | What it is |
| --- | --- |
| Build your own | Use Azure DevOps service hooks and a language model. You get full control, and you maintain it |
| Connect an outside AI tool | An MCP server lets tools such as Claude or GitHub Copilot work with your project data. Microsoft has one for [Azure DevOps](https://github.com/microsoft/azure-devops-mcp). [Jama Connect](https://www.jamasoftware.com/legacy/press/jama-software-launches-model-context-protocol-mcp-server/), [Visure](https://visuresolutions.com/engineering-intelligence-platform/) and [Spira](https://inflectra.com/Company/Article/announcing-next-generation-spira-mcp-server-2028.aspx) offer one for their own platforms |
| Use a ready-made product | [Agents4DevOps](https://www.modernrequirements.com/agents4devops/), which we make, runs agents on Azure DevOps events with named approvers and job logs |

Agents4DevOps is new, and we found no public reviews of it on December 22, 2026. Ask for a demo on your own project, and ask whether it supports your Azure DevOps setup, cloud or server.

## Next

- [AI requirements tools compared](ai-requirements-tools.md)
- [Requirements management in Azure DevOps](azure-devops-requirements-management.md)
