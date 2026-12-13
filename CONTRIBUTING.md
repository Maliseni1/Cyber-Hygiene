# Contributing to Cyber-Hygiene

Thank you for your interest in improving Cyber-Hygiene. Contributions of bug fixes, tests, documentation, accessibility improvements, and carefully scoped features are welcome.

## Before You Start

- Search existing issues before opening a new one.
- Open an issue first for major features, behavior changes, or architectural work.
- Keep pull requests focused and avoid unrelated refactoring.
- Do not submit secrets, personal email addresses, real credentials, or sensitive device data.

## Development Setup

```bash
flutter doctor
flutter pub get
flutter analyze
flutter test
flutter run
```

Use a current stable Flutter SDK. Android is the primary target for installed-app and app-settings features.

## Making a Change

1. Fork the repository and create a branch from the default branch.
2. Make the smallest complete change that solves the issue.
3. Follow the existing Dart and Flutter formatting conventions.
4. Format changed Dart files:

   ```bash
   dart format lib test
   ```

5. Run analysis and tests before opening a pull request.
6. Describe what changed, why it changed, and how it was tested.

Suggested branch names:

```text
fix/device-scan-error
feature/permission-summary
docs/improve-readme
```

## Pull Requests

A pull request should include:

- A clear summary of the change
- The issue it resolves, if applicable
- Testing steps and platform versions
- Screenshots or recordings for visible UI changes
- Any privacy, permission, or security implications

## Reporting Bugs

Use the bug report template and include:

- Flutter and Dart versions
- Device, OS, and app version
- Exact steps to reproduce
- Actual and expected behavior
- Relevant logs without secrets or personal data

## Code of Conduct

By participating, you agree to follow our [Code of Conduct](CODE_OF_CONDUCT.md).
