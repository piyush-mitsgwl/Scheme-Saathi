# Contributing to Scheme Saathi

Thank you for your interest in contributing to **Scheme Saathi**!

Scheme Saathi is an agentic citizen service navigator designed to help citizens discover government schemes, understand eligibility criteria, identify required documents, and navigate application procedures through an accessible, multilingual AI-powered platform.

We welcome ideas, discussions, feedback, bug reports, and other forms of collaboration from everyone. However, to maintain code quality, consistency, and coordinated development, **source code contributions are restricted to the five designated core team members.**

Please read the following guidelines before participating.

---

## 1. Contribution Policy

Scheme Saathi follows a structured contribution model with two participation groups.

### Core Development Team

Only the designated core team members are authorized to contribute directly to the project's source code.

Core team members are responsible for:

- Developing and maintaining application features.
- Implementing frontend and backend functionality.
- Working on AI agents, RAG pipelines, and integrations.
- Fixing bugs and resolving technical issues.
- Reviewing and merging Pull Requests.
- Maintaining code quality, architecture, and development standards.

Code contributions must follow the repository's established Git workflow.

### Community Contributors

Other team members and interested participants are encouraged to contribute without directly modifying the application's source code.

They can participate through:

- **GitHub Discussions:** Share ideas, ask questions, and discuss potential improvements.
- **Issue Reporting:** Report bugs, usability problems, and unexpected behaviour.
- **Feature Suggestions:** Propose new features and improvements.
- **Testing & Feedback:** Test existing functionality and share findings.
- **Documentation:** Help improve project documentation, guides, and explanations.
- **Research:** Share relevant research, government scheme information, and technical resources.
- **Design Feedback:** Suggest improvements to the user interface and overall user experience.

Community contributions are valuable and help the project evolve.

---

## 2. Ways to Contribute

### A. GitHub Discussions

Use [GitHub Discussions](../../discussions) for general conversations and collaborative brainstorming.

You can:
- Suggest new ideas and features.
- Discuss technical approaches.
- Ask questions about the project.
- Share research and useful resources.
- Provide suggestions for improving Scheme Saathi.

### B. Reporting Bugs

If you encounter a bug, create an issue using the appropriate bug report template.

Please include:

1. A clear and descriptive title.
2. Steps to reproduce the issue.
3. Expected behaviour.
4. Actual behaviour.
5. Screenshots or error logs, if applicable.
6. Relevant environment information.

Check existing issues before creating a new one to avoid duplicates.

### C. Suggesting Features

Feature suggestions are welcome.

When proposing a feature, explain:

- What problem does it solve?
- Why would it benefit citizens?
- How should the feature work?
- Are there any relevant examples or references?

Submit suggestions through GitHub Issues or Discussions.

### D. Documentation

Contributions to non-code documentation are welcome.

Examples include:
- Improving the README.
- Writing setup and installation guides.
- Updating project Wiki pages.
- Improving technical explanations.
- Documenting user workflows.
- Adding relevant references and resources.

Please coordinate with the core team before making substantial documentation changes.

---

## 3. Code Contribution Workflow

**This section applies exclusively to the authorized core team members.**

All source code contributions must follow this workflow:

### Step 1: Synchronize Your Branch

Before starting development, synchronize your local repository with the latest changes.

```bash
git checkout develop
git pull origin develop
```

### Step 2: Create a Feature Branch

Create a separate branch for every feature or bug fix.

```bash
git checkout -b feature/feature-name
```

Recommended branch naming conventions:

| Branch type | Naming convention |
|---|---|
| New feature | `feature/feature-name` |
| Bug fix | `fix/bug-description` |
| Refactoring | `refactor/component-name` |
| Documentation | `docs/documentation-name` |
| Testing | `test/test-description` |

### Step 3: Implement Changes

While developing:

- Follow the existing project structure.
- Write clean, readable, and maintainable code.
- Avoid unnecessary changes outside the assigned task.
- Test your changes locally.
- Keep commits focused and meaningful.

### Step 4: Commit Your Changes

Use descriptive commit messages.

```bash
git add .
git commit -m "feat: add scheme eligibility evaluation"
```

Recommended commit prefixes:

- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation changes
- `refactor:` Code restructuring
- `test:` Test-related changes
- `chore:` Maintenance tasks

### Step 5: Push Your Branch

```bash
git push origin feature/feature-name
```

### Step 6: Create a Pull Request

Open a Pull Request targeting the `develop` branch.

Every Pull Request should:

- Have a clear title and description.
- Reference the relevant GitHub issue.
- Explain the changes made.
- Include screenshots where applicable.
- Mention testing performed.
- Be reviewed before merging.

### Step 7: Code Review and Merge

A core team member other than the author should review the Pull Request whenever possible.

Changes should only be merged after:

- The implementation has been reviewed.
- Relevant tests have passed.
- Conflicts have been resolved.
- The reviewer has approved the changes.

The core team is responsible for maintaining the quality and stability of the main codebase.

---

## 4. Development Guidelines

All core developers should follow these principles:

1. Maintain consistency with the existing architecture.
2. Avoid committing secrets, API keys, credentials, or environment files.
3. Use environment variables for sensitive configuration.
4. Handle errors appropriately.
5. Write tests for new functionality whenever applicable.
6. Keep dependencies and documentation updated.
7. Avoid introducing unnecessary dependencies.
8. Communicate significant architectural changes before implementation.

---

## 5. Communication and Collaboration

Effective communication is essential for coordinated development.

We encourage all participants to:

- Use GitHub Issues for tracking bugs and development tasks.
- Use GitHub Discussions for open-ended conversations.
- Keep technical discussions constructive and relevant.
- Avoid duplicating existing issues or discussions.
- Communicate blockers and progress with the team.
- Respect decisions made by the core development team.

For task-related discussions, refer to the project's milestones and assigned GitHub Issues.

---

## 6. Important Notes

- Direct source code contributions are limited to the designated core team members.
- Community participation through discussions, suggestions, issue reporting, testing, and feedback is open to everyone.
- Opening a discussion or reporting an issue does not require write access to the repository.
- Pull Requests containing unauthorized source code changes may be closed without merging.
- Repository maintainers reserve the right to accept, reject, or request modifications to contributions.
- All participants are expected to maintain a respectful and collaborative environment.

---

## 7. Acknowledgements

Every contribution matters, whether it involves writing code, identifying bugs, suggesting improvements, conducting research, testing features, or participating in discussions.

We appreciate everyone who helps make Scheme Saathi better.

**Thank you for contributing to Scheme Saathi!**

*Building accessible, intelligent, and citizen-centric public service navigation.*
