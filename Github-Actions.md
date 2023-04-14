[Github actions documentation](https://docs.github.com/en/actions)

# Linters

[Linters workflow](https://github.com/ourownstory/neural_prophet/actions/workflows/linters.yml) | 
[Configuration file](https://github.com/ourownstory/neural_prophet/blob/main/.github/workflows/linters.yml)

- black: Code formatting
- isort: Import sorting and unused imports
- flake8: PEP8 code style checks
- pyright: Type checking

# Tests

[Tests workflow](https://github.com/ourownstory/neural_prophet/actions/workflows/ci.yml) | 
[Configuration file](https://github.com/ourownstory/neural_prophet/blob/main/.github/workflows/ci.yml)

- Pytest: Run the unit and integration tests for all operating systems (Linux, macOS, Windows) and the latest and oldest python versions, resulting in overall 6 test runs
- Docs: Build the documentation with Sphinx to make sure it does not fail (requires special pandoc image)


# Metrics

[Metrics workflow](https://github.com/ourownstory/neural_prophet/actions/workflows/metrics.yml) | 
[Configuration file](https://github.com/ourownstory/neural_prophet/blob/main/.github/workflows/metrics.yml)



# CodeQL

CodeQL is a Github service with checks for vulnerabilities, read more at their [website](https://codeql.github.com/).
