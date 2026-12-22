# Preliminary Requirements

## 1. Purpose
The proposed system will organize a user's Hot Wheels collection and provide an estimated collectible price based on available, permitted data.

## 2. Intended users
- Hot Wheels collectors who want to organize their collections.
- Researchers or project evaluators reviewing the price-estimation approach.

## 3. Functional requirements
| ID | Requirement |
|---|---|
| FR01 | The user can add a Hot Wheels item to the collection. |
| FR02 | The user can view saved collection items. |
| FR03 | The user can edit item details. |
| FR04 | The user can remove an item. |
| FR05 | The system can store relevant attributes such as model, year, series, color, condition, and packaging status. |
| FR06 | The system can request or calculate an estimated price using the selected model, when a validated model is available. |
| FR07 | The system can display a clear notice that an estimate is not an official appraisal. |
| FR08 | The system can show basic collection summaries. |

## 4. Non-functional requirements
- Usability: screens and labels should be understandable to the intended users.
- Reliability: invalid or incomplete inputs should be handled safely.
- Maintainability: code and project documents should be organized.
- Reproducibility: data preparation and model evaluation steps should be documented.
- Privacy and security: do not expose personal information, credentials, or confidential data.
- Transparency: show the estimate's limitations and avoid unsupported accuracy claims.

## 5. Inputs and outputs
**Inputs:** model/casting name, release year, series, color/variation, condition, packaging status, and other verified attributes.

**Outputs:** saved collection record, collection summary, and (if supported by adequate lawful data) an estimated price with a clear limitation notice.

## 6. Scope
**Included:** collection record management, basic summaries, data analysis, and evaluation of a regression-based price estimator.

**Excluded for the initial project:** official appraisal, guaranteed future selling price, automatic scraping of restricted websites, and coverage of every Hot Wheels release or market.

## 7. Acceptance checks
- A user can create, view, update, and delete a collection record.
- Required fields are validated.
- Data sources and price types are traceable.
- Dataset quality checks are reproducible.
- The estimator is compared with a baseline using held-out data when sufficient permitted observations exist.
- Limitations are displayed and documented.
