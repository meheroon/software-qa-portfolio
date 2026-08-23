# [Settings][Functional] Uploaded Logo Is Not Persisted

## Bug ID

BUG-003

## Environment

- Application: Restaurant Management Web Application
- Module: Restaurant → Settings → Information
- Platform: Web
- Browser: Chrome / Firefox
- Testing Type: Functional Testing

## Preconditions

- User is authenticated.
- Restaurant settings page is accessible.
- Valid image file is available.

## Description

A valid restaurant logo can be selected through the upload workflow, but the
uploaded image is not persisted correctly.

After the operation, the expected logo is not displayed or retained.

## Steps to Reproduce

1. Login to the restaurant management application.
2. Navigate to Restaurant → Settings.
3. Open the restaurant information section.
4. Select a valid image file.
5. Upload the image.
6. Save the settings.
7. Refresh or reopen the settings page.
8. Observe the logo.

## Expected Result

The uploaded restaurant logo should be saved successfully and displayed after
refreshing or reopening the settings page.

## Actual Result

The uploaded logo is not retained or displayed correctly.

## Severity

Major

## Priority

Medium

## Impact

Restaurant branding information cannot be maintained correctly through the
settings workflow.

## Evidence

Sanitized screenshots may be stored under:

`evidence/screenshots/BUG-003/`

## Testing Status

Reproduced