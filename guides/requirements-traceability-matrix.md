# Requirements Traceability Matrix (RTM): How to Build One

**A requirements traceability matrix is a table that links each requirement to where it came from, what was built for it, and the test that proves it works.** It answers two questions: did we build everything we promised, and what is affected if this changes?

**[Get the free RTM template](../templates/requirements-traceability-matrix/)** (CSV, opens in Excel or Google Sheets)

## A small example

| Requirement ID | Requirement | Comes from | Design | Test | Result |
| --- | --- | --- | --- | --- | --- |
| FR-01 | A customer can book an open time slot | BR-01 | D-03 | TC-01 | Passed |
| FR-02 | The system rejects a slot that is already taken | BR-01 | D-03 | TC-02 | Failed |
| FR-03 | A customer gets a reminder 24 hours before | BR-02 | D-05 | *none* | *not tested* |

You can see two problems at once. FR-02 is built but doesn't work, and nobody has written a test for FR-03.

## Three directions to trace

| Direction | Question it answers |
| --- | --- |
| Forward: requirement to test | Is everything we promised built and tested? |
| Backward: test to requirement | Is there anything here that nobody asked for? |
| Both ways | If this changes, what else has to change? |

Regulated work usually needs both ways. For most other projects, forward tracing finds the costly mistakes.

## Build one in six steps

1. **Give every requirement its own ID.** Never reuse an ID, even after you delete the requirement.
2. **Split combined requirements.** If a sentence has "and" in it, check whether it is really two requirements. One row should have one clear test.
3. **Record the source.** Write down the business need, regulation or person behind it.
4. **Link the design and the test.** One requirement can have several tests.
5. **Look for gaps.** Filter for empty test cells and empty source cells. Those are your real findings.
6. **Set a trigger for updates.** Decide that a requirement can't change status until its row is updated. Otherwise the matrix is out of date within weeks.

## Mistakes to avoid

- **Building it at the end.** It becomes paperwork, and the gaps show up too late to fix cheaply.
- **Tracing everything.** Trace what you must prove or what would hurt if it broke. Extra links cost time forever.
- **Marking "Passed" without a date.** A test that passed before the last change proves nothing.
- **Letting one person own all the links.** The person who changes a requirement should update its row.

## In Azure DevOps

Azure DevOps stores links between work items, so the information for a matrix is already there. Microsoft describes how a work item links to branches, pull requests, builds and releases in [its requirements guide](https://learn.microsoft.com/en-us/azure/devops/cross-service/manage-requirements?view=azure-devops). To see it as one matrix, you need a report or an add-on. [Modern Requirements4DevOps](https://www.modernrequirements.com/products/modern-requirements4devops/), which we make, builds the matrix from live work items.

- Video: [How to build a traceability matrix in Azure DevOps](https://www.youtube.com/watch?v=Omdj3Jc9Eyw)
- Video: [Requirements traceability matrix, what it is](https://www.youtube.com/watch?v=MENDbPHAjRU)

## Questions people ask

### What is the difference between an RTM and a test plan?

A test plan says how and when you will test. An RTM shows which requirement each test proves. You need the matrix to know whether the plan covers everything.

### Who should own the matrix?

One person, often a business analyst or test lead, should own its structure. Everyone who changes a requirement or a test should update their own rows.

### Is a traceability matrix required by law?

It depends on your industry. Standards such as IEC 62304 and ISO 26262 expect traceability, though they don't insist on a table called an RTM. See our [compliance checklists](../compliance/).

## Next

- [Compare requirements traceability software](../comparisons/requirements-traceability-software.md)
- [All 10 requirements management tools compared](../README.md)
