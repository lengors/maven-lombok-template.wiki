The **maven-lombok-template** repository is structured to provide a solid foundation for Maven-based Java projects that require the usage of Lombok. Below is an overview of the key components and their interactions.

## High-Level Design

### Dependencies

- **Lombok**: Simplifies Java code by reducing boilerplate.
- **Checker Framework**: Enhances type-checking, specifically for null safety.
- **Mockito**: Used for creating mock objects in tests.
- **JUnit**: Framework for unit testing.

### Plugins

- **Checkstyle**: Ensures adherence to a consistent code style.
- **Source & Javadoc**: Generates source and documentation archives.
- **GPG**: Signs your artifacts before publishing.
- **Central Publishing**: Automates the release process to Maven Central.
- **JaCoCo**: Measures and reports test coverage.
- **Checker Framework**: Provides additional static code analysis.

### CI/CD Pipeline

The repository includes four main jobs:

1. **Style Check**: Enforces code style using Checkstyle, runs on all pull requests.
2. **Build and Test**: Validates that the project builds and tests correctly across multiple platforms and JDKs.
3. **Static Code Analysis**: Uses SonarCloud for in-depth code analysis, runs on pull requests and pushes.
4. **Publish to Maven Central**: Handles artifact signing and publication.

### Release Pipeline

The release process in **maven-lombok-template** is automated using [semantic-release](https://semantic-release.gitbook.io/semantic-release/) along with [semantic-release-action](https://github.com/cycjimmy/semantic-release-action). This setup, defined in the `.releaserc.yml` file, ensures that every release is consistently versioned according to semantic versioning, and automatically published to Maven Central.

## Directory Structure

- `core/src/main/java`: Main source code.
- `core/src/test/java`: Test code.
- `.github/workflows`: CI/CD pipeline definitions.
- `core/pom.xml`: Maven project main configuration file.
- `javadoc/pom.xml`: Contains configuration for how to generate javadoc.
- `pom.xml`: Maven parent project file, referencing core and javadoc's configurations.
