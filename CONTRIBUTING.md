# Contributing to SerialRecord

Thank you for your interest in contributing to the SerialRecord library for Processing! This document provides guidelines and instructions for contributing.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Setup](#development-setup)
- [Making Changes](#making-changes)
- [Testing](#testing)
- [Submitting Changes](#submitting-changes)
- [Coding Standards](#coding-standards)
- [Design Philosophy](#design-philosophy)

## Code of Conduct

This project follows a simple principle: be respectful and constructive in all interactions. We aim to create a welcoming environment for contributors of all skill levels.

## Getting Started

1. **Fork the repository** on GitHub
2. **Clone your fork** locally:
   ```bash
   git clone https://github.com/YOUR_USERNAME/Processing_SerialRecord.git
   cd Processing_SerialRecord
   ```
3. **Add the upstream repository**:
   ```bash
   git remote add upstream https://github.com/osteele/Processing_SerialRecord.git
   ```

## Development Setup

### Prerequisites

- **Java Development Kit (JDK) 8 or later**
- **Maven 3.x** for building the project
- **Processing 4.3+** for testing with examples
- **Git** for version control

### Building the Library

From the project root directory:

```bash
# Build the JAR file
mvn clean package

# Build the distribution zip
mvn assembly:single

# Generate JavaDoc documentation
mvn javadoc:javadoc
```

The compiled JAR will be in the `library/` directory.

### Installing Locally for Testing

```bash
# Build the distribution
mvn clean package assembly:single

# Install in Processing libraries directory
mkdir -p ~/.processing/libraries
unzip target/SerialRecord-*.zip -d ~/.processing/libraries
```

Then restart Processing to load the library.

## Making Changes

### Branch Naming

Create a descriptive branch for your changes:

```bash
git checkout -b feature/add-float-support
git checkout -b fix/error-handling
git checkout -b docs/improve-readme
```

### Commit Messages

Write clear, concise commit messages:

- Use the imperative mood ("Add feature" not "Added feature")
- Start with a capital letter
- Keep the first line under 50 characters
- Add a blank line, then a detailed description if needed

Examples:
```
Fix error reporting logic in processReceivedLine

The error suppression logic was inverted, causing errors to only be
reported in the first second, then silenced forever. Changed to report
errors after the stabilization period.
```

## Testing

### Manual Testing

1. **Test with examples**: Run all example sketches in the `examples/` directory
2. **Test with Arduino**: Verify communication with actual Arduino hardware
3. **Test error cases**: Verify error messages appear correctly for common mistakes

### Future: Automated Tests

We're working on adding a comprehensive test suite. If you're adding new functionality, consider how it might be tested and document test cases in your pull request.

## Submitting Changes

### Pull Request Process

1. **Update your fork** with the latest upstream changes:
   ```bash
   git fetch upstream
   git rebase upstream/main
   ```

2. **Push your changes** to your fork:
   ```bash
   git push origin feature/your-branch-name
   ```

3. **Create a Pull Request** on GitHub with:
   - A clear title describing the change
   - A detailed description of what changed and why
   - References to any related issues
   - Screenshots or examples if applicable

4. **Respond to feedback**: Be open to suggestions and iterate on your changes

### Pull Request Checklist

Before submitting, ensure:

- [ ] Code follows the project's coding standards
- [ ] JavaDoc comments are added/updated for public APIs
- [ ] Examples are updated if the API changed
- [ ] The code builds without errors (`mvn clean package`)
- [ ] Manual testing has been performed
- [ ] CHANGELOG.md is updated with your changes
- [ ] Commit messages are clear and descriptive

## Coding Standards

### Java Style

- **Indentation**: 2 spaces (no tabs)
- **Line length**: Aim for 100 characters, hard limit at 120
- **Braces**: Use K&R style (opening brace on same line)
- **Naming**:
  - Classes: PascalCase (e.g., `SerialRecord`)
  - Methods/Variables: camelCase (e.g., `receiveIfAvailable`)
  - Constants: UPPER_SNAKE_CASE (e.g., `STARTUP_GRACE_PERIOD_MS`)
  - Private fields: prefix with nothing (use `this.` when ambiguous)

### JavaDoc

- **All public classes, methods, and fields** must have JavaDoc comments
- **Use `@param`, `@return`, `@throws`** tags appropriately
- **Include examples** in JavaDoc when helpful for novice users
- **Write for beginners**: Assume readers are new to programming

Example:
```java
/**
 * Read values from the serial port if data is available.
 *
 * <p>This method checks if data is available on the serial port and reads
 * a complete line if present. The values are stored in the {@code values}
 * array.</p>
 *
 * @return true if data was available and successfully read, false otherwise
 */
public boolean read() {
  return receiveIfAvailable();
}
```

### Error Messages

Since this library targets novice programmers:

- **Be specific**: "Expected 2 values but received 5" not "Value mismatch"
- **Be helpful**: Suggest what might be wrong and how to fix it
- **Be kind**: Avoid technical jargon when possible
- **Include context**: Show what was received/expected

## Design Philosophy

When contributing, please keep these design goals in mind:

### Primary Goals

1. **Easy for novices**: API should be intuitive for beginner programmers
2. **Error detection**: Detect and report common mistakes clearly
3. **Easy to debug**: Data format should be human-readable

### Non-Goals

1. **Efficiency**: ASCII format is intentionally chosen over binary for readability
2. **Flexibility**: Fixed record size is intentional to catch errors
3. **Advanced features**: Keep the API simple; power users can use Serial directly

### When Adding Features

Ask yourself:

- Does this make the library easier or harder for beginners?
- Does this add complexity that most users won't need?
- Can this be done by the user with existing features?
- Does this compromise the error detection capabilities?

**When in doubt, favor simplicity over features.**

## Types of Contributions

We welcome many types of contributions:

### Bug Reports

- Check if the issue already exists
- Provide a minimal example that reproduces the bug
- Include Processing and library version numbers
- Describe expected vs. actual behavior

### Feature Requests

- Explain the use case and why existing features don't work
- Consider if it fits the library's philosophy
- Be open to alternative solutions
- Check the [ROADMAP.md](ROADMAP.md) for planned features

### Documentation

- Fix typos and unclear explanations
- Add examples for confusing features
- Improve error messages
- Translate documentation (coordinate with maintainers first)

### Code Contributions

- Bug fixes (especially with test cases!)
- Performance improvements that don't compromise readability
- Better error messages
- New examples demonstrating library features

## Questions?

- **GitHub Issues**: For bugs and feature requests
- **GitHub Discussions**: For questions and general discussion
- **Wiki**: Check the [project wiki](https://github.com/osteele/Processing_SerialRecord/wiki) for documentation

## Recognition

Contributors will be recognized in:
- Git commit history
- Release notes
- Project documentation (for significant contributions)

Thank you for contributing to SerialRecord!
