# 21 CFR Part 11 Checklist for Requirements and Test Records

**21 CFR Part 11 sets FDA's rules for electronic records and electronic signatures.** This checklist covers each section in plain words. It also shows which part a software tool can handle and which part stays with your company.

> This is a working aid, not legal advice. The official text is in the [eCFR](https://www.ecfr.gov/current/title-21/chapter-I/subchapter-A/part-11/subpart-B/section-11.10). Modern Requirements maintains this page and sells software to regulated teams.

**How to use it:** copy the page, mark each line, and link the evidence. "Tool" means the software should do it. "You" means your company needs a procedure or a record.

## Electronic records in closed systems (11.10)

A closed system is one where the people responsible for the records also control who gets in.

| Done | Section | Check | Tool or you |
| --- | --- | --- | --- |
| ☐ | 11.10(a) | The system is validated for how you use it, and you can show the evidence | You |
| ☐ | 11.10(b) | You can produce complete, readable copies of records for an inspector | Tool |
| ☐ | 11.10(c) | Records stay protected and easy to retrieve for as long as you must keep them | Both |
| ☐ | 11.10(d) | Only authorized people can get in | Both |
| ☐ | 11.10(e) | A time-stamped audit trail records who created, changed or deleted what, and keeps the old value | Tool |
| ☐ | 11.10(f) | Where order matters, the system enforces the order of steps | Tool |
| ☐ | 11.10(g) | The system checks that a person is allowed to sign, change or perform an action | Tool |
| ☐ | 11.10(h) | Where it matters, the system checks that the input device or source is valid | Both |
| ☐ | 11.10(i) | People who build, maintain or use the system are trained, with records | You |
| ☐ | 11.10(j) | A written policy holds people responsible for what they sign | You |
| ☐ | 11.10(k) | System documents are controlled, with their own change history | You |

## Open systems (11.30)

| Done | Section | Check | Tool or you |
| --- | --- | --- | --- |
| ☐ | 11.30 | If people outside your control run access to the system, you add protection such as encryption and digital signatures where needed | Both |

## Signatures (11.50 and 11.70)

| Done | Section | Check | Tool or you |
| --- | --- | --- | --- |
| ☐ | 11.50(a)(1) | A signed record shows the signer's printed name | Tool |
| ☐ | 11.50(a)(2) | It shows the date and time of signing | Tool |
| ☐ | 11.50(a)(3) | It shows what the signature means, such as review or approval | Tool |
| ☐ | 11.50(b) | These details also appear on screen and in print | Tool |
| ☐ | 11.70 | A signature can't be removed, copied or moved to another record | Tool |

## Electronic signature rules (11.100 to 11.300)

| Done | Section | Check | Tool or you |
| --- | --- | --- | --- |
| ☐ | 11.100(a) | Each signature belongs to one person and is never reused | Both |
| ☐ | 11.100(b) | You check a person's identity before giving them a signature | You |
| ☐ | 11.100(c) | You have certified to FDA that your electronic signatures are meant to be legally binding | You |
| ☐ | 11.200(a)(1) | Signing without biometrics uses at least two parts, such as a user ID and a password | Tool |
| ☐ | 11.200(a)(2) and (3) | Only the owner uses a signature, and misuse would take two or more people working together | Both |
| ☐ | 11.200(b) | A biometric signature can only be used by its owner | Tool |
| ☐ | 11.300(a) | No two people share the same ID and password combination | Tool |
| ☐ | 11.300(b) | IDs and passwords are checked, recalled or changed periodically | Both |
| ☐ | 11.300(c) | Lost or stolen devices and credentials are cancelled quickly | You |
| ☐ | 11.300(d) | Attempts at unauthorized use are detected and reported | Both |
| ☐ | 11.300(e) | Devices that hold or create credentials are tested at the start and periodically | You |

## Five things to ask a software vendor

1. Show me the audit trail for one requirement that changed twice.
2. Sign something, then show me the name, time and meaning on the exported record.
3. Try to change a signed record, and show me what happens.
4. What validation documents do you give us, and what is left for us to do?
5. How do we get readable copies of our records if we leave?

No vendor can hand you compliance. Eight of the lines above depend only on your own procedures.

## Related

- Video: [What is 21 CFR Part 820?](https://www.youtube.com/watch?v=NLzDDOOrpCw)
- [Compliance4DevOps](https://www.modernrequirements.com/compliance4devops/), our product, lists 21 CFR Part 11 in its standards library
- [IEC 62304 checklist](iec-62304-checklist.md)
- [Best requirements management tools compared](../README.md)
