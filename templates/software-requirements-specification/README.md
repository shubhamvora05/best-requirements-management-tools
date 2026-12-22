# Software Requirements Specification (SRS) Template

**A software requirements specification describes exactly what the software must do, clearly enough that a developer can build it and a tester can check it.** This free template works for agile and staged projects.

- **[Blank template to copy](software-requirements-specification-template.md)**

To use it in Word or Google Docs, open the template, copy the page and paste it into a new document. If you need to follow a formal standard, compare it with ISO/IEC/IEEE 29148.

## Example requirement

| Field | Example |
| --- | --- |
| ID | FR-02 |
| Requirement | When a customer picks a time slot that has just been taken, the system shall reject the booking and show the next three open slots |
| Comes from | BR-01, customers can book at any time of day |
| Priority | Must |
| Checked by | Test |
| Accepted when | Two customers pick the same slot at the same moment, one booking succeeds, and the other customer sees three open slots |

## A pattern for clear requirements

Start with the situation, then say what the system shall do. This style is known as EARS.

| Kind | Pattern | Example |
| --- | --- | --- |
| Always true | The system shall... | The system shall store times in UTC |
| After an event | When..., the system shall... | When a booking is made, the system shall send a confirmation within 1 minute |
| During a state | While..., the system shall... | While the calendar is offline, the system shall show the phone number |
| If something goes wrong | If..., then the system shall... | If the reminder fails to send, then the system shall try again after 10 minutes |
| Optional feature | Where..., the system shall... | Where text messages are turned on, the system shall send reminders by text |

## Quality requirements need a number

| Weak | Better |
| --- | --- |
| The page should load fast | The booking page shall load in 2 seconds or less for 95% of visits |
| The system must be secure | The system shall lock an account for 15 minutes after 5 failed sign-ins |
| It must always be available | The system shall be available 99.5% of each calendar month |

## Before you call it done

- [ ] Every requirement has an ID and a source.
- [ ] Every requirement says one thing.
- [ ] Every requirement can be tested.
- [ ] Failure cases are covered as well as normal use.
- [ ] No word such as fast, easy, flexible or user-friendly stands alone.
- [ ] A developer and a tester have both read it.

## Related

- Video: [What is an SRS, with an example](https://www.youtube.com/watch?v=5T9kbviwxcc)
- [Requirements traceability matrix template](../requirements-traceability-matrix/)
- [All templates](../)
- [Best requirements management tools compared](../../README.md)
