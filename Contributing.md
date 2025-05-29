# 🤝 Contributing to Cinerama

This guide explains how to contribute correctly to the repository, including branches, commits, PRs, and code review.

## 📑 Table of Contents

- [Git Workflow](#-git-workflow)
  - [Main branches](#main-branches)
  - [Development branches](#-development-branches)
- [Commit Convention](#-commit-convention)
- [Steps to collaborate](#-steps-to-collaborate)
- [Pull Request structure](#️-suggested-pull-request-structure)
- [Pull Request Review Process](#-pull-request-review-process)
- [Development Guidelines](#-development-guidelines)
  - [Code Quality Standards](#code-quality-standards)<!--  - [Testing Requirements](#testing-requirements) -->
  - [Documentation Requirements](#documentation-requirements)
- [Project Structure](#-project-structure)
- [Bug Reports](#-bug-reports)
- [Feature Requests](#-feature-requests)
- [Getting Help](#-getting-help)
- [Recognition](#-recognition)

## 🚦 Git Workflow

### Main branches

- `main`: stable code in production
- `develop`: base branch for integrating new features
- `release/*`: versions ready for production

### 🌱 Development branches

Each developer should create branches using the appropriate prefix based on the type of work:

| Branch Prefix | Primary Use | Example |
|---------------|-------------|---------|
| `feature/` | New functionality | `feature/seat-selection-ui` |
| `bugfix/` | Bug fixes during development | `bugfix/login-failure` |
| `hotfix/` | Urgent fixes for production (`main`) | `hotfix/fix-payment-crash` |
| `chore/` | Maintenance tasks, configuration or minor improvements | `chore/add-eslint-config` |
| `test/` | Experimentation or temporary testing | `test/load-testing-checkout` |
| `docs/` | Documentation changes or additions | `docs/update-readme` |
| `refactor/` | Code reorganization or improvement without changing functionality | `refactor/checkout-module` |

### Examples:
- `feature/user-authentication`
- `bugfix/payment-validation`
- `hotfix/critical-security-patch`
- `chore/update-dependencies`

## 📝 Commit Convention

We use **Conventional Commits** convention:

```
<type>(component): brief message
```

### Common types
- `feat`: new feature
- `fix`: bug fix
- `docs`: documentation
- `style`: formatting (no logic changes)
- `refactor`: code restructuring without behavior change
- `test`: tests
- `chore`: maintenance

### Examples

```
feat(backend): add endpoint to create movies
fix(frontend): fix bug in signup form
docs: update README with deployment instructions
```

> 🔤 **Everything must be done in English**: branch names, commits, PRs.

## 🧩 Steps to collaborate
<!--
![Git Flow Diagram](https://via.placeholder.com/600x400/2196F3/FFFFFF?text=Git+Flow+Steps)
-->
1. **Clone the repository (if you haven't already)**
   ```bash
   git clone https://github.com/your-organization/cinerama.git
   cd cinerama
   ```

2. **Update your local `develop` branch**
   ```bash
   git checkout develop
   git pull origin develop
   ```

3. **Create a new branch with the appropriate prefix**
   ```bash
   # For new features
   git checkout -b feature/your-feature-name
   
   # For bug fixes
   git checkout -b bugfix/issue-description
   
   # For hotfixes (branch from main)
   git checkout main
   git checkout -b hotfix/critical-fix
   ```

4. **Add your changes**
   ```bash
   git add .
   ```

5. **Commit with correct convention**
   ```bash
   git commit -m "feat(component): add new feature"
   ```

6. **Push to your branch**
   ```bash
   git push origin feature/your-feature-name
   ```

7. **Create a Pull Request (PR) to `develop`** (or `main` for hotfixes)

## 🛠️ Suggested Pull Request structure

```markdown
📦 Description
This Draft Pull Request sets up the initial structure for the User authentication flow in the backend.

It includes:
- User Entity definition
- User Repository with methods to find by email and verification code
- DTOs for user registration, login, and verification

✅ Changes Made
- Created User entity under com.cinerama.backend.entity.
- Created UserRepository under com.cinerama.backend.repository.
- Created DTOs: RegisterRequest, LoginRequest, and VerificationRequest.

🛠️ Pending Tasks
- Implement AuthService for business logic.
- Implement AuthController for REST endpoints.
- Configure Spring Security.
- Mock email sending.

🚧 Current Status
PR is currently a Draft.
Initial entity and data access layers are completed.

📋 Notes
Password encryption using BCryptPasswordEncoder will be added.
Email sending is planned to be mocked first.
```

## 🔍 Pull Request Review Process
<!--
![PR Review Process](https://via.placeholder.com/600x300/4CAF50/FFFFFF?text=PR+Review+Process)
-->
### For Contributors:
1. Add @Brugeth as reviewer
2. Wait for review and fix requested changes
3. If PR is approved, it can be merged
4. If there are serious errors, the PR will be closed

### Review Checklist:
- [ ] Code follows project conventions
- [ ] All tests pass
- [ ] Documentation is updated
- [ ] No breaking changes without discussion
- [ ] Code is properly commented

## 📋 Development Guidelines

### Code Quality Standards

- **Follow consistent naming conventions**
- **Write meaningful comments**
- **Include unit tests for new features**
- **Keep functions small and focused**
- **Use meaningful variable names**
<!--
### Testing Requirements

```bash
# Run all tests before submitting PR
npm test

# Run specific test file
npm test -- --testPathPattern=auth

# Run tests with coverage
npm run test:coverage
```
-->
### Documentation Requirements

- Update README.md if adding new features
- Add JSDoc comments for new functions
- Update API documentation for new endpoints
- Include examples in code comments

## 🚀 Project Structure

```
cinerama/
├── frontend/                 # React frontend
│   ├── src/
│   │   ├── components/      # Reusable components
│   │   ├── pages/           # Page components
│   │   ├── services/        # API services
│   │   └── utils/           # Utility functions
│   └── public/
├── backend/                 # Spring Boot backend
│   ├── src/main/java/
│   │   ├── controller/      # REST controllers
│   │   ├── service/         # Business logic
│   │   ├── repository/      # Data access
│   │   └── entity/          # JPA entities
│   └── src/test/
└── docs/                    # Documentation
```

## 🐛 Bug Reports

When reporting bugs, please include:

1. **Clear description** of the issue
2. **Steps to reproduce** the bug
3. **Expected behavior**
4. **Actual behavior**
5. **Screenshots** if applicable
6. **Environment details** (OS, browser, versions)

### Bug Report Template

```markdown
**Bug Description**
A clear description of what the bug is.

**To Reproduce**
Steps to reproduce the behavior:
1. Go to '...'
2. Click on '....'
3. Scroll down to '....'
4. See error

**Expected Behavior**
A clear description of what you expected to happen.

**Screenshots**
If applicable, add screenshots to help explain your problem.

**Environment:**
- OS: [e.g. Windows 10, macOS Big Sur]
- Browser: [e.g. Chrome 91, Firefox 89]
- Node.js version: [e.g. 16.14.0]
```

## 🌟 Feature Requests

When suggesting new features:

1. **Check existing issues** to avoid duplicates
2. **Describe the use case** clearly
3. **Explain the benefits** to users
4. **Provide examples** if possible

---

*[Ver en Español](Contributing-ES)*