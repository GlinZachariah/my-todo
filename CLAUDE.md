# CLAUDE.md - AI Assistant Guide for my-todo

## Project Overview

**Project Name:** my-todo
**Repository:** GlinZachariah/my-todo
**Purpose:** A todo list application

This repository is currently in its initial state. This document serves as a guide for AI assistants working on this codebase, providing structure, conventions, and best practices to follow.

---

## Repository Status

**Current State:** Empty repository - ready for initial implementation
**Branch Strategy:** Feature branches prefixed with `claude/`

---

## Codebase Structure

### Expected Directory Structure

When implementing the application, follow this recommended structure:

```
my-todo/
├── src/                    # Source code
│   ├── components/         # UI components
│   ├── services/           # Business logic and services
│   ├── models/             # Data models and types
│   ├── utils/              # Utility functions
│   ├── config/             # Configuration files
│   └── index.js/ts         # Application entry point
├── tests/                  # Test files
│   ├── unit/              # Unit tests
│   ├── integration/       # Integration tests
│   └── e2e/               # End-to-end tests
├── docs/                   # Documentation
├── public/                 # Static assets (if web app)
├── package.json            # Dependencies and scripts
├── README.md               # User-facing documentation
├── CLAUDE.md               # This file - AI assistant guide
└── .gitignore              # Git ignore rules
```

---

## Development Workflows

### 1. Starting a New Feature

1. **Create a feature branch** following the naming convention: `claude/claude-md-<session-id>`
2. **Plan the work** using TodoWrite tool to break down tasks
3. **Implement incrementally** with regular commits
4. **Test thoroughly** before pushing
5. **Push to the feature branch** using: `git push -u origin <branch-name>`

### 2. Making Changes

- **Always read files before editing** - Use the Read tool first
- **Make focused commits** - Each commit should represent a logical unit of work
- **Write descriptive commit messages** - Explain the "why" not just the "what"
- **Test after changes** - Ensure changes don't break existing functionality

### 3. Code Review Process

- Create clear, descriptive pull request titles
- Include a summary of changes in PR description
- Add a test plan checklist
- Reference any related issues

---

## Key Conventions

### Code Style

- **Consistent formatting** - Use a formatter (Prettier recommended)
- **Meaningful names** - Use descriptive variable and function names
- **Comment complex logic** - Explain the "why" behind non-obvious code
- **Keep functions small** - Single Responsibility Principle
- **Avoid magic numbers** - Use named constants

### File Organization

- **One component per file** - Makes code easier to find and maintain
- **Group related functionality** - Keep related files in the same directory
- **Use index files** - For cleaner imports from directories
- **Consistent naming** - Use camelCase for files, PascalCase for components

### Git Practices

- **Atomic commits** - Each commit should be a complete, working change
- **Clear commit messages** - Follow conventional commit format:
  - `feat: add new feature`
  - `fix: resolve bug`
  - `docs: update documentation`
  - `refactor: restructure code`
  - `test: add or update tests`
  - `chore: maintenance tasks`

### Testing

- **Write tests first** (TDD) or immediately after implementation
- **Test edge cases** - Don't just test the happy path
- **Keep tests simple** - Tests should be easy to understand
- **Use descriptive test names** - Clearly state what is being tested
- **Mock external dependencies** - Tests should be isolated

---

## Technology Stack Recommendations

### For Web Application

**Frontend:**
- React or Vue.js for UI framework
- TypeScript for type safety
- CSS Modules or Styled Components for styling
- React Query or SWR for data fetching

**Backend (if needed):**
- Node.js with Express or Fastify
- PostgreSQL or MongoDB for database
- Prisma or TypeORM for ORM

**Testing:**
- Jest for unit testing
- React Testing Library for component testing
- Playwright or Cypress for E2E testing

**Build Tools:**
- Vite or Webpack for bundling
- ESLint for linting
- Prettier for formatting

### For CLI Application

- Node.js with Commander.js or Yargs
- TypeScript for type safety
- JSON or SQLite for data storage
- Chalk for colored output
- Inquirer for interactive prompts

---

## Common Tasks

### Adding a New Feature

1. **Understand requirements** - Clarify what needs to be built
2. **Design the solution** - Plan the architecture and approach
3. **Create necessary files** - Follow the directory structure
4. **Implement the feature** - Write clean, maintainable code
5. **Add tests** - Ensure the feature works correctly
6. **Update documentation** - Document any new functionality
7. **Commit and push** - Save your work with clear messages

### Fixing a Bug

1. **Reproduce the bug** - Understand the issue
2. **Locate the problem** - Use debugging and code analysis
3. **Write a failing test** - Captures the bug
4. **Fix the issue** - Make minimal changes to resolve it
5. **Verify the fix** - Ensure the test passes
6. **Check for side effects** - Make sure nothing else broke
7. **Commit the fix** - Include "fix:" in commit message

### Refactoring Code

1. **Ensure tests exist** - Have a safety net
2. **Make small changes** - Refactor incrementally
3. **Run tests frequently** - Catch issues immediately
4. **Keep commits small** - Easy to review and revert
5. **Document significant changes** - Update comments and docs

---

## Security Considerations

- **Never commit secrets** - Use environment variables
- **Validate all inputs** - Prevent injection attacks
- **Sanitize user data** - Especially before database operations
- **Use HTTPS** - For all network communications
- **Keep dependencies updated** - Regularly check for vulnerabilities
- **Implement authentication** - If the app has user accounts
- **Follow principle of least privilege** - Minimize access rights

---

## Performance Best Practices

- **Lazy load components** - Load code when needed
- **Optimize images** - Compress and use appropriate formats
- **Minimize bundle size** - Tree-shake and code-split
- **Cache appropriately** - Use browser and server caching
- **Debounce/throttle events** - Reduce unnecessary operations
- **Use efficient algorithms** - Consider time complexity
- **Profile before optimizing** - Focus on actual bottlenecks

---

## Accessibility Guidelines

- **Semantic HTML** - Use appropriate elements
- **ARIA labels** - When semantic HTML isn't enough
- **Keyboard navigation** - All functionality should be keyboard accessible
- **Color contrast** - Ensure readable text
- **Alt text** - Describe images for screen readers
- **Focus indicators** - Make focus state visible
- **Responsive design** - Work on all screen sizes

---

## Error Handling

- **Graceful degradation** - Handle errors without crashing
- **User-friendly messages** - Explain what went wrong
- **Log errors** - For debugging and monitoring
- **Retry logic** - For transient failures
- **Validation** - Catch errors early
- **Error boundaries** - (React) Prevent cascading failures

---

## Documentation Standards

### Code Documentation

- **JSDoc comments** for functions and classes
- **Inline comments** for complex logic
- **Type definitions** - Use TypeScript or JSDoc types
- **Examples** - Show how to use functions

### README.md

- Project description and purpose
- Installation instructions
- Usage examples
- Configuration options
- Contributing guidelines
- License information

### CHANGELOG.md

- Keep a changelog of notable changes
- Follow Keep a Changelog format
- Include version numbers and dates
- Categorize changes (Added, Changed, Fixed, etc.)

---

## AI Assistant Specific Guidelines

### When Working on This Repository

1. **Always use TodoWrite** - Track tasks and progress
2. **Read before editing** - Never edit files blind
3. **Commit incrementally** - Don't batch all changes in one commit
4. **Use descriptive names** - For variables, functions, files
5. **Follow the structure** - Maintain consistency with established patterns
6. **Ask when unclear** - Clarify requirements before implementing
7. **Test your changes** - Always verify functionality
8. **Update this file** - Keep CLAUDE.md current as the project evolves

### Branch Management

- **Work on feature branches** - Named `claude/claude-md-<session-id>`
- **Never push to main** - Without explicit permission
- **Use `-u` flag** - When pushing: `git push -u origin <branch-name>`
- **Retry on network errors** - Up to 4 times with exponential backoff (2s, 4s, 8s, 16s)

### Communication

- **Be concise** - Avoid lengthy explanations
- **Use markdown** - For formatting responses
- **Reference code** - Use `file:line` format
- **Show, don't just tell** - Provide code examples
- **No emojis** - Unless explicitly requested

### Tool Usage

- **Use Task tool** - For complex exploration tasks
- **Parallel tool calls** - When operations are independent
- **Specialized tools** - Prefer Read/Edit/Write over bash for file operations
- **Grep efficiently** - Use appropriate filters and output modes

---

## Project Evolution

As this project grows, update this document to reflect:

- New architectural decisions
- Changed conventions or patterns
- Additional dependencies or tools
- Lessons learned
- Common pitfalls and solutions

---

## Quick Reference

### Essential Commands

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Run tests
npm test

# Run linter
npm run lint

# Format code
npm run format

# Build for production
npm run build
```

### File References

- **Configuration**: Check `package.json`, `.eslintrc`, `.prettierrc`
- **Entry point**: Look in `src/index.js` or `src/index.ts`
- **Tests**: Mirror the `src/` structure in `tests/`
- **Documentation**: See `docs/` directory

### Common Patterns

**Component Structure (React):**
```javascript
import React from 'react';

export const ComponentName = ({ prop1, prop2 }) => {
  // Component logic

  return (
    // JSX
  );
};
```

**Service Pattern:**
```javascript
export class ServiceName {
  constructor(dependencies) {
    // Initialize
  }

  async methodName(params) {
    // Business logic
  }
}
```

---

## Conclusion

This guide is a living document. As you work on the my-todo project, keep this file updated with new insights, patterns, and conventions. The goal is to maintain consistency and make it easy for any AI assistant (or human developer) to understand and contribute to the codebase effectively.

**Last Updated:** 2025-11-14
**Version:** 1.0.0
