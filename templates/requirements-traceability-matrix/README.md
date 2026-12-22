# Requirements Traceability Matrix Template

**A free requirements traceability matrix (RTM) template that links each requirement to its source, design, test and result.** It is a CSV file, so it opens in Excel, Google Sheets and most other tools.

- **[Blank template](requirements-traceability-matrix-template.csv)**
- **[Filled example](requirements-traceability-matrix-example.csv)**

To download one, open it and press the download button at the top right of the file.

## The columns

| Column | What to put in it |
| --- | --- |
| Requirement ID | A code that never changes, such as FR-01 |
| Requirement | One sentence that one test can prove |
| Source | The business need, rule or person behind it |
| Priority | Must, Should or Could |
| Design item | The design or work item that covers it |
| Test case | The test that proves it |
| Test result | Passed, Failed or Not run |
| Test date | When that result was recorded |
| Version tested | The software version that was tested |
| Status | Draft, Approved, Built, Verified or Retired |
| Owner | One person |
| Last changed | The date the requirement text last changed |

## Filled example

| Requirement ID | Requirement | Source | Test case | Test result | Status |
| --- | --- | --- | --- | --- | --- |
| FR-01 | A customer can book any open time slot | BR-01 | TC-01 | Passed | Verified |
| FR-02 | The system rejects a slot that is already taken | BR-01 | TC-02 | Failed | Built |
| FR-03 | The customer gets a reminder 24 hours before the appointment | BR-02 | | Not run | Approved |
| FR-04 | A customer can cancel up to 2 hours before | BR-02 | TC-04 | Passed | Verified |

## Three checks to run every week

1. **Filter for an empty test case.** Those requirements have no proof.
2. **Find rows where "Last changed" is later than "Test date".** Those results no longer count.
3. **Filter for an empty source.** Ask who needs it. If nobody does, remove it.

If one requirement has several tests, give each test its own row and repeat the requirement ID. Your filters will keep working.

## Related

- [How to build a traceability matrix](../../guides/requirements-traceability-matrix.md)
- [Compare requirements traceability software](../../comparisons/requirements-traceability-software.md)
- [All templates](../)
