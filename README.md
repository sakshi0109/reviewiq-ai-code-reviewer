# ReviewIQ
### From Code Analysis to Intelligent Reviews

ReviewIQ is a TypeScript-based GitHub Action that helps developers identify code complexity issues during the development process.

It integrates PMAT (Pragmatic Multi-language Agent Toolkit) into GitHub Actions to analyse code complexity, check configured thresholds and report potential issues directly in pull requests.

The goal is to make code reviews more useful by identifying complexity issues early, before they become harder to maintain.

## Features

- **Automated Code Analysis:** Analyse code complexity as part of your GitHub Actions workflow.
- **Pull Request Reports:** Display complexity findings directly in pull requests.
- **Configurable Thresholds:** Set a maximum cyclomatic complexity level.
- **Quality Checks:** Optionally fail the workflow when complexity violations are detected.
- **TypeScript Implementation:** Maintainable source code with tests and a packaged GitHub Action.

## Getting Started

### Prerequisites

Make sure you have the following installed:

- Node.js 24 or later
- npm
- Git

### 1. Clone the repository

```bash
git clone https://github.com/sakshi0109/reviewiq-ai-code-reviewer.git
cd reviewiq-ai-code-reviewer
```

### 2. Install dependencies

```bash
npm ci
```

### 3. Run tests

```bash
npm test
```

### 4. Build the project

```bash
npm run build
```

### 5. Package the GitHub Action

```bash
npm run package
```

This generates the bundled JavaScript file used when the GitHub Action runs.

## Using ReviewIQ in GitHub Actions

Add a workflow file to your project:

`.github/workflows/code-review.yml`

```yaml
name: ReviewIQ Code Analysis

on:
  pull_request:
    branches:
      - main

permissions:
  contents: read
  pull-requests: write

jobs:
  code-analysis:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Run ReviewIQ
        uses: sakshi0109/reviewiq-ai-code-reviewer@main
        with:
          max-cyclomatic: 20
          fail-on-violation: true
          comment-on-pr: true
```

The workflow runs code complexity analysis when a pull request is created or updated.

## Configuration

ReviewIQ supports the following inputs:

| Input | Description | Default |
|---|---|---|
| `max-cyclomatic` | Maximum allowed cyclomatic complexity | `20` |
| `fail-on-violation` | Fail the workflow when violations are found | `true` |
| `comment-on-pr` | Post analysis results as a pull request comment | `true` |
| `github-token` | GitHub token used for PR comments | `${{ github.token }}` |

## Project Structure

The project follows a simple TypeScript-based GitHub Action structure.

```text
reviewiq-ai-code-reviewer/
│
├── .github/
│   └── workflows/       # CI/CD workflows
│
├── src/                 # TypeScript source code
│   ├── installer.ts     # PMAT installation logic
│   ├── main.ts          # Main action entry point
│   ├── pmat.ts           # PMAT execution and analysis
│   ├── markdown.ts      # Report formatting
│   └── *.test.ts        # Unit tests
│
├── lib/                 # Compiled JavaScript files
│
├── dist/
│   └── index.js         # Bundled action executed by GitHub
│
├── action.yml           # GitHub Action metadata and inputs
├── package.json         # Dependencies and npm scripts
├── package-lock.json    # Dependency lockfile
├── tsconfig.json        # TypeScript configuration
├── jest.config.js       # Jest test configuration
└── README.md            # Project documentation
```

### Understanding the main files

- **src/**: Contains the TypeScript implementation and unit tests.
- **installer.ts**: Handles downloading and installing PMAT.
- **main.ts**: Coordinates the execution of the action.
- **pmat.ts**: Handles PMAT execution and analysis.
- **markdown.ts**: Formats analysis results into readable reports.
- **lib/**: Contains JavaScript generated from the TypeScript source.
- **dist/index.js**: Bundled JavaScript file that GitHub Actions executes.
- **action.yml**: Defines the action name, inputs and runtime configuration.
- **package.json**: Defines project dependencies and development scripts.

## Development

After making changes to the TypeScript source code, run the following commands:

```bash
# Run unit tests
npm test

# Compile TypeScript
npm run build

# Package the GitHub Action
npm run package
```

The packaged `dist/index.js` should be kept in sync with the source code when publishing updates to the action.

## Future Direction

ReviewIQ is an evolving project.

The current implementation focuses on automated code complexity analysis. The longer-term direction is to explore more intelligent, context-aware code reviews and AI-assisted development workflows.

The aim is to gradually build on the existing foundation while keeping the implementation practical, understandable and maintainable.

## License and Acknowledgements

## Licence and Acknowledgements

ReviewIQ started as a hands-on learning project while following a tutorial on building a code analysis GitHub Action. Since then, I have been exploring the codebase, understanding how its different components work, experimenting with the implementation, and learning how to develop it further independently.

This project is part of my ongoing journey to strengthen my TypeScript, GitHub Actions, and AI development skills. I am currently exploring ideas for improving the project, extending its capabilities, and shaping its future direction as I learn more.

The initial implementation builds on the [PMAT Action](https://github.com/paiml/pmat-action) by Pragmatic AI Labs. Credit goes to the original project and its contributors. The original licence and applicable copyright notices are retained in this repository.

**This is a work in progress, and I plan to continue learning, experimenting, and building on it.**

Licensed under the MIT Licence. See [LICENSE](LICENSE) for details.
---

**ReviewIQ — Making code reviews more meaningful, one improvement at a time.**