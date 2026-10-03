Thank you for your interest in contributing to hAudiotagger! This guide will help you get started.

## Getting Started

### Prerequisites

- Flutter SDK 3.0.0+
- Dart SDK 3.6.0+
- Rust toolchain (for native code)
- Git

### Clone the Repository

```bash
git clone https://github.com/Hirdaya-Shrestha/haudiotagger.git
cd haudiotagger
```

### Install Dependencies

```bash
flutter pub get
```

### Run Tests

```bash
flutter test
```

## Development Workflow

### 1. Create a Branch

```bash
git checkout -b feature/your-feature-name
```

### 2. Make Changes

- Follow the existing code style
- Add tests for new functionality
- Update documentation if needed

### 3. Run Tests

```bash
flutter test
flutter analyze
```

### 4. Commit

```bash
git add .
git commit -m "feat: add your feature description"
```

Use [Conventional Commits](https://www.conventionalcommits.org/) format:

- `feat:` — New feature
- `fix:` — Bug fix
- `docs:` — Documentation changes
- `style:` — Code style changes
- `refactor:` — Code refactoring
- `test:` — Adding tests
- `chore:` — Maintenance tasks

### 5. Push and Create PR

```bash
git push origin feature/your-feature-name
```

Then create a Pull Request on GitHub.

## Code Style

### Dart

- Follow the [Dart style guide](https://dart.dev/guides/language/effective-dart/style)
- Use `dart format` to format code
- Use `dart analyze` to check for issues

### Rust

- Follow the [Rust style guide](https://doc.rust-lang.org/style-guide/)
- Use `cargo fmt` to format code
- Use `cargo clippy` to check for issues

## Testing

### Unit Tests

Add unit tests for new functionality:

```dart
test('should read metadata', () async {
  final tag = await Haudiotagger.read('test/fixtures/test.mp3');
  expect(tag, isNotNull);
  expect(tag?.title, 'Test Title');
});
```

### Integration Tests

Test across platforms:

```bash
flutter test integration_test/
```

## Documentation

### README

Update the README if you add new features or change the API.

### Wiki

Update the relevant wiki pages:

- [API Reference](API-Reference) — New methods or types
- [Examples](Examples) — New use cases
- [FAQ](FAQ) — Common questions
- [Platform Notes](Platform-Notes) — Platform-specific behavior

## Reporting Issues

### Bug Reports

Include:

- Description of the issue
- Steps to reproduce
- Expected behavior
- Actual behavior
- Platform and version information

### Feature Requests

Include:

- Description of the feature
- Use case
- Proposed API (if applicable)

## License

By contributing, you agree that your contributions will be licensed under the MIT License.

---
