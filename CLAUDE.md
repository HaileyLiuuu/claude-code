# CLAUDE.md - AI Assistant Development Guide

> **Last Updated:** 2026-01-09
> **Repository:** claude-code
> **Purpose:** Comprehensive guide for AI assistants working with this codebase

---

## 📋 Table of Contents

1. [Overview](#overview)
2. [Repository Status](#repository-status)
3. [Codebase Structure](#codebase-structure)
4. [Development Workflow](#development-workflow)
5. [Key Conventions](#key-conventions)
6. [AI Assistant Guidelines](#ai-assistant-guidelines)
7. [Testing Strategy](#testing-strategy)
8. [Deployment & CI/CD](#deployment--cicd)
9. [Common Tasks](#common-tasks)
10. [Troubleshooting](#troubleshooting)

---

## Overview

### Project Description
This repository (`claude-code`) is currently in its initial setup phase. As the project develops, this section should include:
- Project purpose and goals
- Target audience
- Key features and functionality
- Technology stack

### Quick Start
```bash
# Clone the repository
git clone <repository-url>
cd claude-code

# Install dependencies (when available)
# npm install / yarn install / pnpm install

# Run development server (when available)
# npm run dev

# Run tests (when available)
# npm test
```

---

## Repository Status

**Current State:** Empty repository (no commits yet)

### Next Steps for Initial Setup
- [ ] Initialize project structure
- [ ] Add package.json with dependencies
- [ ] Set up build tooling (TypeScript, bundler, etc.)
- [ ] Create README.md
- [ ] Add .gitignore
- [ ] Set up linting and formatting (ESLint, Prettier)
- [ ] Add initial tests
- [ ] Configure CI/CD pipeline

---

## Codebase Structure

```
claude-code/
├── .git/                 # Git repository metadata
└── CLAUDE.md            # This file
```

### Expected Structure (To Be Created)
```
claude-code/
├── src/                  # Source code
│   ├── index.ts         # Main entry point
│   ├── lib/             # Core library code
│   ├── utils/           # Utility functions
│   └── types/           # TypeScript type definitions
├── tests/               # Test files
│   ├── unit/           # Unit tests
│   └── integration/    # Integration tests
├── docs/                # Documentation
├── scripts/             # Build and utility scripts
├── .github/             # GitHub Actions workflows
├── package.json         # Node.js dependencies
├── tsconfig.json        # TypeScript configuration
├── .eslintrc.js        # ESLint configuration
├── .prettierrc         # Prettier configuration
├── .gitignore          # Git ignore rules
└── README.md           # Project documentation
```

---

## Development Workflow

### Branching Strategy
- **Main Branch:** `main` or `master` (to be determined)
- **Feature Branches:** `claude/<feature-name>-<session-id>` (for AI assistant work)
- **Development Branches:** `dev` or `develop` (if using Git Flow)

### Commit Conventions
Follow [Conventional Commits](https://www.conventionalcommits.org/) specification:
- `feat:` New features
- `fix:` Bug fixes
- `docs:` Documentation changes
- `style:` Code style changes (formatting, etc.)
- `refactor:` Code refactoring
- `test:` Test additions or changes
- `chore:` Maintenance tasks

**Example:**
```
feat: add user authentication module
fix: resolve memory leak in data processing
docs: update API documentation
```

### Code Review Process
- All changes should go through pull requests
- Ensure all tests pass before merging
- Follow code review checklist (to be defined)

---

## Key Conventions

### TypeScript/JavaScript
- **File Naming:**
  - Use camelCase for files: `userService.ts`, `dataProcessor.ts`
  - Use PascalCase for classes/components: `UserService.ts`, `DataProcessor.ts`
- **Code Style:**
  - Use 2-space indentation
  - Use single quotes for strings
  - Add semicolons
  - Use trailing commas in objects/arrays
- **Type Safety:**
  - Prefer explicit types over `any`
  - Use interfaces for object shapes
  - Use type guards for runtime checks

### Testing
- **Test Files:** Co-locate tests with source or use `tests/` directory
- **Naming:** `*.test.ts` or `*.spec.ts`
- **Structure:** Arrange-Act-Assert (AAA) pattern
- **Coverage:** Aim for >80% code coverage

### Documentation
- Use JSDoc comments for public APIs
- Keep inline comments minimal and meaningful
- Update CLAUDE.md when architecture changes

---

## AI Assistant Guidelines

### When Working on This Codebase

#### 1. **Always Read Before Modifying**
- Never propose changes without reading the relevant files first
- Understand the existing code structure and patterns
- Check for similar implementations elsewhere in the codebase

#### 2. **Follow Existing Patterns**
- Maintain consistency with existing code style
- Use the same naming conventions
- Follow the established project structure
- Don't introduce new patterns without justification

#### 3. **Security First**
- Avoid common vulnerabilities:
  - SQL injection
  - XSS (Cross-Site Scripting)
  - Command injection
  - Path traversal
  - Insecure deserialization
- Validate user input at boundaries
- Use parameterized queries
- Sanitize outputs
- Follow principle of least privilege

#### 4. **Avoid Over-Engineering**
- Only implement what was requested
- Don't add "nice to have" features unprompted
- Keep solutions simple and focused
- Three similar lines > premature abstraction
- Don't add error handling for impossible scenarios
- Trust internal code and framework guarantees

#### 5. **Testing Requirements**
- Write tests for new functionality
- Update tests when modifying existing code
- Ensure all tests pass before committing
- Don't skip test failures

#### 6. **Git Operations**
- Always work on the designated branch
- Write clear, descriptive commit messages
- Push to the correct branch (starts with `claude/`, ends with session ID)
- Use `git push -u origin <branch-name>`
- Retry pushes up to 4 times on network errors (2s, 4s, 8s, 16s backoff)

#### 7. **Code Deletion**
- Delete unused code completely
- No backwards-compatibility hacks (_vars, re-exports, // removed comments)
- If something is unused, remove it entirely

#### 8. **Communication**
- Be concise and direct
- Focus on technical accuracy over validation
- Provide objective guidance
- Correct errors respectfully

---

## Testing Strategy

### Test Types
1. **Unit Tests:** Test individual functions/modules in isolation
2. **Integration Tests:** Test interactions between modules
3. **E2E Tests:** Test complete user workflows (if applicable)

### Running Tests
```bash
# Run all tests
npm test

# Run specific test file
npm test -- path/to/test.ts

# Run with coverage
npm test -- --coverage

# Watch mode
npm test -- --watch
```

### Test Organization
```
tests/
├── unit/
│   └── utils/
│       └── helper.test.ts
├── integration/
│   └── api/
│       └── endpoints.test.ts
└── fixtures/
    └── mockData.ts
```

---

## Deployment & CI/CD

### Continuous Integration
**Status:** Not yet configured

**Recommended Setup:**
- Run tests on every push
- Run linting checks
- Build verification
- Security scanning

### Continuous Deployment
**Status:** Not yet configured

**Recommended Setup:**
- Auto-deploy to staging on merge to `dev`
- Manual promotion to production
- Rollback capabilities

---

## Common Tasks

### Adding a New Feature
1. Create feature branch: `git checkout -b claude/new-feature-xyz`
2. Implement the feature with tests
3. Run test suite: `npm test`
4. Run linter: `npm run lint`
5. Commit changes: `git commit -m "feat: add new feature"`
6. Push branch: `git push -u origin claude/new-feature-xyz`
7. Create pull request

### Fixing a Bug
1. Reproduce the bug with a failing test
2. Fix the issue
3. Verify all tests pass
4. Commit: `git commit -m "fix: resolve issue with X"`
5. Push and create PR

### Updating Dependencies
```bash
# Check for outdated packages
npm outdated

# Update packages
npm update

# Update major versions (careful!)
npm install package@latest
```

### Refactoring Code
1. Ensure tests exist and pass
2. Make refactoring changes
3. Verify tests still pass
4. No behavior changes should occur
5. Commit: `git commit -m "refactor: improve X"`

---

## Troubleshooting

### Common Issues

#### Issue: Tests Failing
**Solution:**
1. Check test output for specific failures
2. Verify environment variables are set
3. Clear cache: `npm cache clean --force`
4. Reinstall dependencies: `rm -rf node_modules && npm install`

#### Issue: Build Errors
**Solution:**
1. Check TypeScript configuration
2. Verify all dependencies are installed
3. Clear build artifacts: `rm -rf dist`
4. Rebuild: `npm run build`

#### Issue: Git Push Fails (403 Error)
**Solution:**
- Ensure branch name starts with `claude/` and ends with session ID
- Verify remote URL is correct: `git remote -v`
- Check network connectivity
- Retry with exponential backoff

#### Issue: Import/Module Not Found
**Solution:**
1. Check file path is correct
2. Verify module is in dependencies
3. Check TypeScript path mappings in `tsconfig.json`
4. Try reinstalling: `npm install`

---

## Maintenance Notes

### Updating This Document
This CLAUDE.md should be updated when:
- Project structure changes significantly
- New conventions are established
- Development workflow changes
- Important architectural decisions are made
- New tools or technologies are added

### Version History
- **2026-01-09:** Initial creation (empty repository state)

---

## Additional Resources

### Documentation
- README.md (to be created) - User-facing documentation
- API documentation (to be created)
- Architecture decisions (ADRs) (optional)

### External Links
- [Conventional Commits](https://www.conventionalcommits.org/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Git Best Practices](https://git-scm.com/book/en/v2)

---

## Questions or Issues?

If you encounter issues not covered in this guide:
1. Check existing issues in the repository
2. Review commit history for similar changes
3. Consult team documentation
4. Create a new issue with detailed information

---

**Note to AI Assistants:** This is a living document. As you work on this codebase and identify patterns, conventions, or important information, please update this file to help future development work.
