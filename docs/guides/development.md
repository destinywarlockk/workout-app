# Development Guidelines

## Specification-Driven Development Process

This project follows a strict specification-driven development approach where all features begin with detailed technical specifications.

## 1. Specification Phase

### Creating Technical Specifications

1. **Use the Specification Template**
   ```bash
   gh issue create --template specification.md --title "[SPEC] Feature Name"
   ```

2. **Required Sections**
   - Problem Statement with business context
   - Functional and non-functional requirements
   - Technical design with architecture overview
   - API specification with request/response formats
   - Database schema changes
   - User interface specification
   - Implementation plan with phases
   - Testing strategy
   - Risk assessment
   - Acceptance criteria

3. **Specification Review Process**
   - Technical review by senior developers
   - Business stakeholder approval
   - Security and performance review
   - Final approval before implementation

### Specification Quality Standards

- **Completeness**: All aspects of the feature must be specified
- **Clarity**: Non-technical stakeholders should understand the business impact
- **Testability**: Clear acceptance criteria that can be automated
- **Feasibility**: Technical approach is sound and achievable
- **Maintainability**: Consider long-term maintenance implications

## 2. Implementation Phase

### Branch Strategy

```bash
# Create feature branch from specification issue
gh issue develop 123 --checkout

# Branch naming convention
git checkout -b feature/spec-123-user-authentication
git checkout -b bugfix/issue-456-login-error
git checkout -b hotfix/critical-security-patch
```

### Development Workflow

1. **Start with Tests**
   - Write failing tests based on specification
   - Implement minimum viable functionality
   - Refactor while keeping tests green

2. **Follow TDD Cycle**
   ```bash
   # Red: Write failing test
   npm run test:watch
   
   # Green: Make test pass
   # Refactor: Improve code quality
   ```

3. **Commit Standards**
   ```bash
   # Conventional commit format
   git commit -m "feat(auth): implement JWT token validation"
   git commit -m "fix(api): handle null user data in response"
   git commit -m "docs(spec): update authentication flow diagram"
   ```

### Code Quality Standards

- **ESLint**: Code must pass linting without warnings
- **Prettier**: Code must be properly formatted
- **TypeScript**: Strong typing required, no `any` types
- **Test Coverage**: Minimum 90% coverage for new code
- **Documentation**: All public APIs must be documented

## 3. Testing Strategy

### Test Pyramid

1. **Unit Tests** (70%)
   - Test individual functions and components
   - Fast execution, isolated from dependencies
   - Mock external services and APIs

2. **Integration Tests** (20%)
   - Test component interactions
   - Database integration tests
   - API endpoint tests

3. **End-to-End Tests** (10%)
   - User journey testing
   - Critical path validation
   - Cross-browser compatibility

### Test Organization

```
tests/
├── unit/                    # Unit tests
│   ├── components/
│   ├── services/
│   └── utils/
├── integration/             # Integration tests
│   ├── api/
│   ├── database/
│   └── services/
├── e2e/                     # End-to-end tests
│   ├── user-journeys/
│   └── critical-paths/
└── fixtures/                # Test data and mocks
```

### Test Commands

```bash
# Run all tests
npm run test

# Run tests in watch mode
npm run test:watch

# Run specific test types
npm run test:unit
npm run test:integration
npm run test:e2e

# Generate coverage report
npm run test:coverage

# Run tests for specific file
npm run test -- --testPathPattern=auth
```

## 4. Review Process

### Pull Request Requirements

1. **Specification Compliance**
   - Link to original specification issue
   - All acceptance criteria met
   - Requirements fully implemented

2. **Code Quality**
   - All tests passing
   - Code coverage maintained
   - No linting errors
   - Performance benchmarks met

3. **Documentation**
   - API documentation updated
   - README updated if needed
   - Code comments for complex logic
   - Migration guides for breaking changes

### Review Checklist

- [ ] Specification requirements fully met
- [ ] Code follows established patterns
- [ ] Tests comprehensive and passing
- [ ] Documentation updated
- [ ] No security vulnerabilities
- [ ] Performance impact assessed
- [ ] Breaking changes documented

## 5. GitHub CLI Integration

### Issue Management

```bash
# List issues by label
gh issue list --label "specification"
gh issue list --label "bug" --state open

# Create issues from templates
gh issue create --template feature_request.md
gh issue create --template bug_report.md
gh issue create --template specification.md

# Assign and manage issues
gh issue edit 123 --add-assignee @username
gh issue edit 123 --add-label "high-priority"
gh issue close 123 --comment "Completed in PR #456"
```

### Pull Request Workflow

```bash
# Create PR from current branch
gh pr create --title "Implement user authentication" --body "Closes #123"

# Review PRs
gh pr list --author "@me"
gh pr view 456 --web
gh pr review 456 --approve --body "LGTM!"

# Merge strategies
gh pr merge 456 --squash --delete-branch
gh pr merge 456 --merge --delete-branch
gh pr merge 456 --rebase --delete-branch
```

### Project Management

```bash
# View project status
gh project list
gh project view 1

# Manage project items
gh project item-add 1 --url "https://github.com/owner/repo/issues/123"
gh project item-edit --id 456 --field "Status" --value "In Progress"
```

## 6. Continuous Integration

### GitHub Actions Workflows

- **CI Pipeline**: Runs on all PRs and pushes
- **Security Scan**: Automated vulnerability detection
- **Performance Testing**: Benchmark critical paths
- **Specification Compliance**: Validates PR links to specs

### Local Development Setup

```bash
# Install dependencies
npm install

# Setup pre-commit hooks
npm run prepare

# Start development server
npm run dev

# Run development checks
npm run check:all
```

## 7. Best Practices

### Specification Writing

- Start with user stories and business value
- Include concrete examples and use cases
- Specify error handling and edge cases
- Consider scalability and performance early
- Plan for monitoring and observability

### Code Organization

- Feature-based folder structure
- Consistent naming conventions
- Clear separation of concerns
- Reusable components and utilities
- Configuration management

### Collaboration

- Regular specification reviews
- Pair programming for complex features
- Knowledge sharing sessions
- Code review as learning opportunity
- Documentation as communication tool

## 8. Tools and Resources

### Required Tools

- **GitHub CLI**: `gh` command for workflow automation
- **Node.js**: Runtime environment
- **npm**: Package management
- **Git**: Version control
- **VS Code**: Recommended editor with extensions

### Recommended Extensions

- ESLint
- Prettier
- GitLens
- GitHub Pull Requests
- Jest Test Explorer

### Documentation Resources

- [GitHub CLI Manual](https://cli.github.com/manual/)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [Testing Best Practices](https://kentcdodds.com/blog/write-tests)
- [TypeScript Guidelines](https://typescript-eslint.io/)
