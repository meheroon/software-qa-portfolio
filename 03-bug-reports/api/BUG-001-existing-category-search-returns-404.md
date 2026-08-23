# [Category Management][API/Functional] Existing Category Search Returns 404

## Bug ID

BUG-001

## Environment

- Application: Restaurant Management Web Application
- Module: Menu → Categories
- Platform: Web
- Browser: Firefox / Chrome
- Testing Type: Manual Functional Testing + API Verification

## Preconditions

- User is authenticated.
- Category management is accessible.
- An existing category is already available.

## Description

Searching for an already existing category from the category creation workflow
fails to retrieve the matching resource.

The UI reports that no matching category was found.

Network inspection shows that the related category search request returns
HTTP 404 Not Found.

Because the application fails to recognize an existing category, the workflow
may incorrectly treat the category as new.

## Steps to Reproduce

1. Login to the restaurant management application.
2. Navigate to Menu → Categories.
3. Start the category creation workflow.
4. Search for an already existing category.
5. Observe the UI result.
6. Open browser Developer Tools.
7. Inspect the related API request.

## Expected Result

The system should retrieve and display the existing matching category.

Duplicate category creation should be prevented where applicable.

## Actual Result

No matching category is displayed.

The associated API request returns HTTP 404 Not Found.

## Severity

Major

## Priority

High

## Technical Observation

API request related to category search:

Expected:

200 OK

Observed:

404 Not Found

## Impact

Existing data may not be detected correctly, potentially allowing duplicate
or inconsistent category records.

## Evidence

Sanitized network screenshot can be added under:

`evidence/screenshots/BUG-001/`

## Testing Status

Reproduced