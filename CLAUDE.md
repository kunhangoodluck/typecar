# CLAUDE.md - AI Assistant Guide for TypeCar

> **Last Updated:** 2025-12-01
> **Repository:** kunhangoodluck/typecar
> **Purpose:** Comprehensive guide for AI assistants working with this codebase

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Repository Structure](#repository-structure)
3. [Development Workflow](#development-workflow)
4. [Code Conventions](#code-conventions)
5. [Testing Strategy](#testing-strategy)
6. [Git Workflow](#git-workflow)
7. [AI Assistant Guidelines](#ai-assistant-guidelines)
8. [Common Tasks](#common-tasks)
9. [Troubleshooting](#troubleshooting)

---

## Project Overview

### About TypeCar

**Status:** 🚀 New Repository - Structure to be defined

TypeCar is a [description to be added as project develops].

### Tech Stack

*To be populated as dependencies are added*

Anticipated technologies:
- **Language:** [TypeScript/JavaScript/Python/etc]
- **Framework:** [TBD]
- **Build Tools:** [TBD]
- **Testing:** [TBD]
- **Package Manager:** [npm/yarn/pnpm/etc - TBD]

### Key Goals

*To be defined as project requirements are established*

---

## Repository Structure

### Current Structure

```
typecar/
├── .git/                 # Git repository metadata
└── CLAUDE.md            # This file - AI assistant guide
```

### Expected Future Structure

```
typecar/
├── src/                 # Source code
│   ├── components/      # Reusable components
│   ├── services/        # Business logic and services
│   ├── utils/           # Utility functions
│   ├── types/           # TypeScript type definitions
│   └── index.ts         # Main entry point
├── tests/               # Test files
│   ├── unit/           # Unit tests
│   └── integration/    # Integration tests
├── docs/               # Documentation
├── .github/            # GitHub workflows and templates
│   └── workflows/      # CI/CD pipelines
├── dist/               # Build output (gitignored)
├── node_modules/       # Dependencies (gitignored)
├── package.json        # Project metadata and dependencies
├── tsconfig.json       # TypeScript configuration
├── .gitignore         # Git ignore rules
├── README.md          # User-facing documentation
└── CLAUDE.md          # This file
```

### Key Directories

**When created, document each directory's purpose:**

- `src/` - Primary source code location
- `tests/` - All test files, organized by test type
- `docs/` - Additional documentation beyond README
- `.github/` - GitHub-specific configuration

---

## Development Workflow

### Getting Started

```bash
# Clone the repository
git clone <repository-url>
cd typecar

# Install dependencies (when package.json exists)
[npm install / yarn / pnpm install]

# Run development server (when applicable)
[npm run dev / yarn dev]

# Run tests (when test suite exists)
[npm test / yarn test]

# Build for production (when build script exists)
[npm run build / yarn build]
```

### Branch Strategy

- **Main Branch:** `main` (or `master`) - Production-ready code
- **Feature Branches:** `claude/claude-md-<session-id>` - AI assistant work branches
- **Development Branches:** `develop` or `dev` - Integration branch (if adopted)

### Development Process

1. **Create Feature Branch:**
   ```bash
   git checkout -b claude/claude-md-<session-id>
   ```

2. **Develop and Test:**
   - Write code following conventions
   - Add/update tests for new functionality
   - Run linter and tests locally

3. **Commit Changes:**
   ```bash
   git add .
   git commit -m "type: brief description"
   ```

4. **Push to Remote:**
   ```bash
   git push -u origin claude/claude-md-<session-id>
   ```

---

## Code Conventions

### General Principles

1. **Clarity over Cleverness:** Write code that is easy to understand
2. **Consistency:** Follow established patterns in the codebase
3. **DRY (Don't Repeat Yourself):** Extract common logic into reusable functions
4. **YAGNI (You Aren't Gonna Need It):** Don't add functionality until needed
5. **Single Responsibility:** Each function/class should have one clear purpose

### Naming Conventions

```typescript
// Variables and functions: camelCase
const userName = "John";
function getUserData() {}

// Classes and Types: PascalCase
class UserService {}
type UserData = {};
interface IUserConfig {}

// Constants: UPPER_SNAKE_CASE
const MAX_RETRY_ATTEMPTS = 3;
const API_BASE_URL = "https://api.example.com";

// Private members: prefix with underscore (if used)
class Example {
  private _privateField: string;
}

// Files: kebab-case for utilities, PascalCase for components
// user-service.ts, data-validator.ts
// UserProfile.tsx, NavigationBar.tsx
```

### Code Style

*To be updated based on adopted linter configuration (ESLint, Prettier, etc.)*

**General Guidelines:**
- Use 2 or 4 spaces for indentation (consistent throughout project)
- Use semicolons (or don't - be consistent)
- Prefer `const` over `let`, avoid `var`
- Use arrow functions for callbacks and short functions
- Use template literals for string interpolation
- Destructure objects and arrays when appropriate

```typescript
// Good
const { name, age } = user;
const greeting = `Hello, ${name}!`;
const numbers = [1, 2, 3].map(n => n * 2);

// Avoid
var x = user.name;
const greeting = "Hello, " + name + "!";
```

### Comments and Documentation

```typescript
/**
 * Brief description of function purpose
 *
 * @param userId - The unique identifier for the user
 * @param options - Configuration options
 * @returns Promise resolving to user data
 * @throws {UserNotFoundError} When user doesn't exist
 */
async function fetchUserData(
  userId: string,
  options?: FetchOptions
): Promise<UserData> {
  // Implementation
}

// Use inline comments sparingly, only when logic isn't self-evident
// Avoid obvious comments like: i++ // increment i
```

### Error Handling

```typescript
// Prefer explicit error handling
try {
  const data = await fetchData();
  return processData(data);
} catch (error) {
  logger.error('Failed to fetch data:', error);
  throw new DataFetchError('Unable to retrieve data', { cause: error });
}

// Use custom error types for different error scenarios
class ValidationError extends Error {
  constructor(message: string, public field: string) {
    super(message);
    this.name = 'ValidationError';
  }
}
```

### Import Organization

```typescript
// 1. External dependencies
import React from 'react';
import { useEffect, useState } from 'react';
import axios from 'axios';

// 2. Internal modules (absolute imports)
import { UserService } from '@/services/user-service';
import { validateEmail } from '@/utils/validation';

// 3. Relative imports
import { Header } from './Header';
import { Footer } from './Footer';

// 4. Types
import type { User, UserConfig } from '@/types';

// 5. Styles (if applicable)
import './styles.css';
```

---

## Testing Strategy

### Testing Principles

1. **Test Behavior, Not Implementation:** Focus on what the code does, not how
2. **Write Tests First (TDD):** When fixing bugs, write failing test first
3. **Maintain Test Independence:** Tests should not depend on each other
4. **Use Descriptive Test Names:** Test names should clearly describe what they verify

### Test Structure

```typescript
describe('UserService', () => {
  describe('getUserById', () => {
    it('should return user data when user exists', async () => {
      // Arrange
      const userId = '123';
      const expectedUser = { id: '123', name: 'John' };

      // Act
      const result = await userService.getUserById(userId);

      // Assert
      expect(result).toEqual(expectedUser);
    });

    it('should throw UserNotFoundError when user does not exist', async () => {
      // Arrange
      const userId = 'nonexistent';

      // Act & Assert
      await expect(userService.getUserById(userId))
        .rejects
        .toThrow(UserNotFoundError);
    });
  });
});
```

### Coverage Goals

- **Target:** Aim for 80%+ code coverage
- **Priority:** Focus on critical business logic and edge cases
- **Don't Obsess:** 100% coverage is not always necessary or practical

---

## Git Workflow

### Commit Message Format

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation changes
- `style:` Code style changes (formatting, semicolons, etc.)
- `refactor:` Code refactoring without changing behavior
- `test:` Adding or updating tests
- `chore:` Maintenance tasks (dependencies, build config, etc.)
- `perf:` Performance improvements

**Examples:**
```bash
feat(auth): add OAuth2 login support

fix(api): handle null response in user endpoint

docs: update README with installation instructions

refactor(utils): simplify date formatting logic

test(user-service): add tests for edge cases
```

### Git Best Practices

1. **Atomic Commits:** Each commit should represent one logical change
2. **Meaningful Messages:** Write clear, descriptive commit messages
3. **Small Pull Requests:** Keep PRs focused and reviewable
4. **Regular Commits:** Commit frequently to avoid losing work
5. **Branch Naming:** Use descriptive branch names with prefixes

### Pre-commit Checklist

- [ ] Code follows style guidelines
- [ ] All tests pass
- [ ] No linter errors
- [ ] Documentation updated if needed
- [ ] No sensitive data (API keys, passwords) in code
- [ ] Commit message follows conventions

---

## AI Assistant Guidelines

### Core Principles for AI Assistants

1. **Read Before Writing:** Always read existing files before modifying them
2. **Understand Context:** Explore related code to understand patterns and conventions
3. **Follow Existing Patterns:** Match the style and structure of existing code
4. **Be Conservative:** Don't over-engineer or add unnecessary features
5. **Communicate Changes:** Explain what you're doing and why

### Required Practices

#### ✅ DO:

- **Always read files before editing them**
- Use the `Read` tool to understand existing code structure
- Follow established naming conventions and patterns
- Write clear commit messages following the conventional commits format
- Add tests for new functionality
- Update documentation when changing behavior
- Ask for clarification when requirements are ambiguous
- Use descriptive variable and function names
- Handle errors appropriately
- Keep functions small and focused
- Extract complex logic into well-named helper functions

#### ❌ DON'T:

- Don't modify files you haven't read
- Don't add features that weren't requested
- Don't change unrelated code while fixing a specific issue
- Don't skip tests or test updates
- Don't introduce security vulnerabilities (XSS, SQL injection, command injection, etc.)
- Don't commit sensitive data (API keys, credentials, tokens)
- Don't use `git commit --amend` unless explicitly requested
- Don't force push to main/master branches
- Don't add backwards-compatibility hacks unnecessarily
- Don't create abstractions for one-time operations

### Security Considerations

Always be vigilant about:

- **Input Validation:** Validate and sanitize all user inputs
- **Authentication & Authorization:** Ensure proper access controls
- **Data Exposure:** Don't log or expose sensitive data
- **Dependencies:** Be aware of known vulnerabilities in dependencies
- **SQL Injection:** Use parameterized queries
- **XSS:** Properly escape output in web contexts
- **Command Injection:** Validate inputs before shell execution
- **Path Traversal:** Validate file paths before file operations

### Task Planning with TodoWrite

For complex tasks, use the TodoWrite tool to:

1. **Break down the work** into manageable steps
2. **Track progress** through the implementation
3. **Communicate clearly** what's being done
4. **Ensure completeness** by checking off items

Example workflow:
```markdown
1. Research existing authentication system
2. Design OAuth2 integration approach
3. Implement OAuth2 provider configuration
4. Add OAuth2 login endpoints
5. Update frontend login component
6. Add tests for OAuth2 flow
7. Update documentation
8. Create pull request
```

### Code Review Before Commit

Before committing changes, review your work:

1. **Functionality:** Does it work as intended?
2. **Tests:** Are there tests? Do they pass?
3. **Style:** Does it match the project's style?
4. **Security:** Are there any security issues?
5. **Documentation:** Is documentation updated?
6. **Simplicity:** Is this the simplest solution?

---

## Common Tasks

### Adding a New Feature

1. **Understand Requirements:**
   - Read the feature request carefully
   - Ask clarifying questions if needed
   - Identify affected files and components

2. **Plan Implementation:**
   - Create a todo list with TodoWrite
   - Identify which files need changes
   - Consider edge cases and error scenarios

3. **Implement:**
   - Read existing related code
   - Write the feature following existing patterns
   - Add appropriate error handling
   - Write clear, self-documenting code

4. **Test:**
   - Add unit tests for new functions
   - Add integration tests if needed
   - Run existing test suite to ensure no regressions
   - Manually test if appropriate

5. **Document:**
   - Update relevant documentation
   - Add/update code comments for complex logic
   - Update this CLAUDE.md if workflow changes

6. **Commit and Push:**
   - Create descriptive commit message
   - Push to the designated branch
   - Verify push succeeded

### Fixing a Bug

1. **Reproduce:**
   - Understand the bug report
   - Identify steps to reproduce
   - Locate the problematic code

2. **Write Failing Test:**
   - Create a test that demonstrates the bug
   - Verify the test fails

3. **Fix:**
   - Make minimal changes to fix the issue
   - Ensure the test now passes
   - Run full test suite

4. **Verify:**
   - Test edge cases
   - Check for similar bugs elsewhere
   - Ensure no regressions

5. **Document:**
   - Update comments if the fix reveals unclear code
   - Update documentation if behavior changed

### Refactoring Code

1. **Ensure Test Coverage:**
   - Verify existing tests cover the code to refactor
   - Add tests if coverage is insufficient

2. **Make Incremental Changes:**
   - Refactor in small, logical steps
   - Run tests after each change
   - Commit frequently

3. **Preserve Behavior:**
   - Ensure external behavior remains unchanged
   - Don't mix refactoring with feature additions

4. **Clean Up:**
   - Remove dead code
   - Update comments and documentation
   - Ensure consistent style

### Exploring Unfamiliar Code

1. **Start with Documentation:**
   - Read README.md and relevant docs
   - Check this CLAUDE.md for context

2. **Understand Structure:**
   - Use `ls` and file exploration tools
   - Identify main entry points
   - Map out directory structure

3. **Read Key Files:**
   - Start with package.json or equivalent
   - Read configuration files
   - Examine main entry points

4. **Trace Execution:**
   - Follow code paths related to your task
   - Understand data flow
   - Identify dependencies

5. **Use Task Tool:**
   - For complex exploration, use Task tool with subagent_type=Explore
   - This helps efficiently navigate large codebases

---

## Troubleshooting

### Common Issues and Solutions

#### Git Push Failures

**Problem:** Git push fails with 403 error

**Solution:** Ensure branch name starts with `claude/` and ends with the session ID
```bash
git push -u origin claude/claude-md-<session-id>
```

**Problem:** Network timeout during push

**Solution:** Git operations should retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s)

#### Build/Test Failures

**Problem:** Tests fail after changes

**Solution:**
1. Read the error messages carefully
2. Run tests locally to reproduce
3. Fix issues one at a time
4. Ensure all tests pass before committing

**Problem:** Linter errors

**Solution:**
1. Run the linter: `npm run lint` (or equivalent)
2. Use auto-fix if available: `npm run lint:fix`
3. Manually fix remaining issues
4. Understand the linter rules to avoid future issues

#### Dependency Issues

**Problem:** Module not found errors

**Solution:**
1. Verify package.json includes the dependency
2. Run `npm install` or equivalent
3. Check import paths are correct
4. Clear cache if necessary: `rm -rf node_modules && npm install`

### Getting Help

When stuck:

1. **Search Documentation:** Check README, docs folder, and this file
2. **Read Related Code:** Look at similar implementations in the codebase
3. **Check Git History:** `git log` and `git blame` can provide context
4. **Review Tests:** Tests often demonstrate intended usage
5. **Ask the User:** When truly blocked, ask for clarification

---

## Maintenance Notes

### Updating This Document

This CLAUDE.md should be updated when:

- Project structure changes significantly
- New conventions are adopted
- New tools or frameworks are integrated
- Workflow processes are modified
- Common issues are discovered

### Version History

- **2025-12-01:** Initial creation - Repository structure template created

---

## Quick Reference

### File Naming Patterns
- Source files: `kebab-case.ts` or `PascalCase.tsx` (for components)
- Test files: `*.test.ts` or `*.spec.ts`
- Configuration files: Follow tool conventions (`.eslintrc.js`, `tsconfig.json`)

### Common Commands (To be updated)
```bash
# Development
[npm run dev]          # Start development server
[npm run build]        # Build for production
[npm test]             # Run tests
[npm run lint]         # Run linter
[npm run format]       # Format code

# Git
git status             # Check current status
git log --oneline      # View commit history
git diff               # See unstaged changes
git branch -a          # List all branches
```

### Important File Locations
- Entry point: `[src/index.ts]` (TBD)
- Configuration: `[Root directory]` (TBD)
- Tests: `[tests/]` (TBD)
- Documentation: `[docs/]` (TBD)

---

## Contact and Resources

- **Repository:** https://github.com/kunhangoodluck/typecar
- **Issues:** Use GitHub Issues for bug reports and feature requests
- **Discussions:** Use GitHub Discussions for questions and ideas

---

**Remember:** This document is a living guide. Keep it updated as the project evolves to ensure AI assistants have accurate and helpful information.
