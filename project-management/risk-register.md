# Risk Register

| ID | Risk | Likelihood | Impact | Mitigation / response | Owner |
|---|---|---|---|---|---|
| R01 | Dataset cannot be accessed or reused lawfully | Medium | High | Verify terms and obtain permission before collection; identify a permitted alternative | Data Science lead |
| R02 | Too few verified price observations | High | High | Start with a pilot, document feasibility limits, and avoid claiming model validity with insufficient data | Data Science lead |
| R03 | Missing or inconsistent attributes | High | Medium | Use a data dictionary, validation rules, and report missingness | Data Science lead |
| R04 | Asking prices mixed with completed-sale prices | Medium | High | Add a price_type field and analyze target types separately | Data Science lead |
| R05 | Duplicate listings or repeated observations | Medium | Medium | Define duplicate checks and retain source references | Data Science lead |
| R06 | Model overfitting | Medium | High | Use a held-out test set and compare against a simple baseline | Data Science lead |
| R07 | Data leakage between train and test sets | Medium | High | Split carefully; where feasible group related records by casting/source | Data Science lead |
| R08 | Python model integration with PHP is difficult | Medium | Medium | Prototype a small API or file-based interface early; document dependencies | Software Engineering lead |
| R09 | Application or database security weakness | Medium | High | Validate inputs, protect credentials, restrict database access, and avoid committing secrets | Software Engineering lead |
| R10 | Git merge conflicts or lost work | Medium | Medium | Commit frequently, use clear branches, and coordinate file ownership | All members |
| R11 | Unequal contribution or unclear responsibility | Medium | Medium | Assign visible tasks to all three approved members and review progress weekly | All members |
| R12 | Timeline delays | Medium | Medium | Track backlog weekly and prioritize essential scope | All members |

## Review
Review risks during each weekly meeting. Update likelihood, impact, owner, and mitigation based on actual project conditions.
