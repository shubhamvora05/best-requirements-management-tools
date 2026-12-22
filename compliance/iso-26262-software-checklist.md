# ISO 26262 Software Compliance Checklist (Part 6)

**Part 6 of ISO 26262 covers software development for safety-related systems in road vehicles.** This checklist lists the evidence each clause leads to, so you can see what is missing before an assessor does.

> This is a working aid in our own words, based on [ISO 26262-6:2018](https://www.iso.org/standard/68388.html). It is not the standard. The methods you need depend on your ASIL, the safety level from A to D, so use the tables in the standard. Modern Requirements maintains this page and sells software to regulated teams.

## Before you start

- [ ] The ASIL for each safety goal is recorded, with the reason.
- [ ] Each software safety requirement carries the ASIL it inherits.
- [ ] If you split an ASIL between two elements, you can show they are independent.
- [ ] Any clause you tailored has a written reason.

## Evidence by clause

| Done | Clause | Topic | Evidence to have ready |
| --- | --- | --- | --- |
| ☐ | 5 | General topics | Description of your development environment, with coding and modeling guidelines |
| ☐ | 6 | Software safety requirements | Requirements specification, updated hardware-software interface, verification report |
| ☐ | 7 | Software architecture | Architecture specification, safety analysis, dependent failure analysis, verification report |
| ☐ | 8 | Unit design and implementation | Unit design specification and the code |
| ☐ | 9 | Unit verification | Verification specification and report, including coverage results |
| ☐ | 10 | Integration and verification | Verification specification and report for the integrated software |
| ☐ | 11 | Testing the embedded software | Test specification and report, run in a suitable environment |
| ☐ | Annex C | Configurable software | Configuration and calibration data, with their own checks |

## Check each safety requirement

- [ ] It has a unique ID, a status and an ASIL.
- [ ] It says one thing, and a test can prove it.
- [ ] It traces up to a technical safety requirement.
- [ ] It traces down to architecture, unit design and at least one test.
- [ ] It gives the safe state, and the time allowed to reach it, where that applies.
- [ ] Someone other than the author has reviewed it.

## Check the test evidence

- [ ] Tests come from requirements, not only from the code.
- [ ] Coverage is measured with the method your ASIL calls for. At ASIL D, the standard highly recommends MC/DC coverage for units.
- [ ] Code that tests don't reach is explained.
- [ ] Results name the software version, the configuration and the test environment.
- [ ] Every failure has a decision and an owner.

## Evidence that lives outside Part 6

| Topic | Where to look |
| --- | --- |
| Safety plan and safety case | Part 2 |
| Configuration and change management | Part 8 |
| Confidence in the software tools you use | Part 8 |
| ASIL decomposition and dependent failures | Part 9 |

Your requirements tool may itself need a confidence evaluation under Part 8. Ask the vendor what they provide.

## Common gaps

- A safety requirement changed after its test passed, and nobody ran the test again.
- The architecture document and the code no longer match.
- Requirements from a supplier were copied in, so their links were lost.
- "Fast" or "immediately" appears where a time in milliseconds belongs.

## Related

- Video: [Automotive SPICE explained](https://www.youtube.com/watch?v=Y7Q7eYXswUU)
- [Requirements traceability matrix guide](../guides/requirements-traceability-matrix.md)
- [Best requirements management tools compared](../README.md)
- [Compliance4DevOps](https://www.modernrequirements.com/compliance4devops/), our product, lists ISO 26262 in its standards library
