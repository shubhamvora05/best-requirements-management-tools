# IEC 62304 Checklist: What Each Software Safety Class Needs

**IEC 62304 describes how to develop and maintain medical device software. Your software's safety class, A, B or C, decides how much of it applies.** Settle the class first, because a wrong class makes the rest of the work wrong too.

> This is a working aid in our own words, based on IEC 62304:2006 with Amendment 1:2015. It is not the standard. Table A.1 of the standard is the official list of what applies to each class. Check it before you rely on this page. Modern Requirements maintains this page and sells software to regulated teams.

## Step 1: Find your class

| Class | Meaning, simplified |
| --- | --- |
| A | A failure can't lead to a hazardous situation, or the risk is acceptable after controls outside the software |
| B | A failure could cause an injury that isn't serious |
| C | A failure could cause serious injury or death |

- [ ] The class is recorded, with the reason.
- [ ] The class is based on the worst case, not the likely case.
- [ ] If parts of the system have different classes, the separation between them is explained.

If you haven't decided yet, treat the software as class C until you have.

## Step 2: Check the work for your class

"Part" means that only some of the clause applies to that class.

| Done | Clause | What you need to show | A | B | C |
| --- | --- | --- | --- | --- | --- |
| ☐ | 4.1 to 4.3 | A quality system, risk management and a recorded safety class | Yes | Yes | Yes |
| ☐ | 5.1 | A development plan that you keep up to date | Part | Part | Yes |
| ☐ | 5.2 | Software requirements that trace to system requirements and have been checked | Part | Yes | Yes |
| ☐ | 5.3 | A software architecture, including outside components | No | Part | Yes |
| ☐ | 5.4 | Detailed design | No | Part | Yes |
| ☐ | 5.5 | The code, and for B and C, unit checks against set criteria | Part | Part | Yes |
| ☐ | 5.6 | Integration, and tests of the integrated software | No | Yes | Yes |
| ☐ | 5.7 | System tests that cover the software requirements | Yes | Yes | Yes |
| ☐ | 5.8 | A release record, with version and known problems | Part | Yes | Yes |
| ☐ | 6 | A maintenance plan, and a way to handle reported problems | Yes | Yes | Yes |
| ☐ | 7 | Software causes of hazards, their controls, and proof the controls work | Part | Yes | Yes |
| ☐ | 8 | Version control, controlled changes, and a list of outside components | Yes | Yes | Yes |
| ☐ | 9 | Problem reports that are investigated, fixed and checked for trends | Yes | Yes | Yes |

A summary of the same split by clause is in [Jama Software's IEC 62304 guide](https://www.jamasoftware.com/requirements-management-guide/medical-devices/iec-62304/).

## Step 3: Check the links

Auditors often start here, because gaps are easy to spot.

- [ ] Every software requirement traces up to a system requirement or a risk control.
- [ ] Every software requirement traces down to at least one test.
- [ ] Every risk control done in software has its own requirement.
- [ ] Every hazard can be followed to its software cause, its control and the proof.
- [ ] Every test result names the software version it was run on.
- [ ] No test points to a requirement that has since been deleted.

Use the [traceability matrix template](../templates/requirements-traceability-matrix/) if you don't have one.

## Step 4: Check the outside software you use

The standard calls this SOUP: software of unknown provenance. It includes open source libraries.

- [ ] Every component is listed, with its maker and exact version.
- [ ] For B and C, you wrote down what you need it to do, and what it needs to run.
- [ ] Someone reviews its published bug list, and records whether the bugs affect safety.
- [ ] An update to it goes through change control.

## Common gaps

- The class was set early and never looked at again after the design changed.
- Requirements say what the screen looks like, but not what happens when a sensor fails.
- Known problems in the release have no note on whether they affect safety.
- The matrix was built once for an audit and is now out of date.

## Related

- [21 CFR Part 11 checklist](21-cfr-part-11-checklist.md)
- [Software requirements specification template](../templates/software-requirements-specification/)
- Matrix Req and Orcanos are built for medical device teams. See [all 10 tools compared](../README.md)
- [Compliance4DevOps](https://www.modernrequirements.com/compliance4devops/), our product, lists IEC 62304 in its standards library
