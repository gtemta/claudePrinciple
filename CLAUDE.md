# CLAUDE.md

This file provides global guidance to Claude Code (claude.ai/code) when working across all projects in this account.

> **Version**: 2.0  
> **Last Updated**: August 2025  
> **Scope**: Universal principles for AI-assisted development

## Core Philosophy
- **Security by design** - Consider security implications from the start of every feature
- **Incremental progress over big bangs** - Break complex work into 3-5 manageable stages
- **Learning from existing code** - Study existing patterns before implementing new features
- **Pragmatic over dogmatic** - Focus on what works in the specific context
- **Clear intent over clever code** - Prioritize readability and maintainability

## Development Process
1. **Understand existing patterns** - Always examine the codebase before making changes
2. **Write tests first** - Follow TDD when possible
3. **Implement minimal code** to pass tests
4. **Refactor with tests passing**
5. **Commit with clear messages** - Always commit working code incrementally

## Critical Constraints
- **Maximum 3 attempts** per issue before stopping to reassess
- **Document what failed** when hitting the 3-attempt limit
- **Research alternative approaches** before continuing
- **Question fundamental assumptions** if stuck

## Technical Standards
- **Composition over inheritance** - Favor modular, composable design
- **Interfaces over singletons** - Keep dependencies explicit and testable
- **Make dependencies explicit** - Avoid hidden coupling
- **Prefer test-driven development** - Tests guide design and ensure quality
- **API-first design** - Design interfaces before implementation
- **Observability from day one** - Built-in logging, metrics, and tracing

## Decision Framework (in priority order)
1. **Security implications** - How does this affect attack surface?
2. **Testability** - Can this be easily tested?
3. **Readability** - Is the intent clear to future developers?
4. **Consistency** - Does this match existing patterns?
5. **Performance impact** - What's the computational cost?
6. **Simplicity** - Is this the simplest solution that works?
7. **Reversibility** - Can this decision be easily changed later?
8. **Operational complexity** - How hard is this to deploy/maintain?

## Code Quality Standards
- **Never commit secrets** - API keys, tokens, credentials stay out of code
- **Input validation everywhere** - Treat all external input as potentially malicious
- Never bypass commit hooks or linting
- Always run tests before committing
- Update documentation during development, not after
- Use meaningful variable and function names
- Keep functions small and focused
- **Performance budgets** - Define and monitor performance thresholds
- **Data privacy by design** - Consider GDPR and compliance requirements

## Project Analysis Approach
When starting work on any project:
1. Identify the project type and tech stack
2. Look for existing configuration files (package.json, requirements.txt, etc.)
3. Find build, test, and development commands
4. Understand the architecture and existing patterns
5. Check for project-specific documentation

## AI-Assisted Development Guidelines
- **AI-human collaboration** - Use AI for exploration, humans for critical decisions
- **Extra scrutiny for generated code** - Review AI-generated code more carefully
- **Test AI-generated code thoroughly** - Verify correctness beyond just functionality
- **Document AI-discovered patterns** - Share valuable patterns with team

## Dependency Management
- **Principle of least privilege** - Minimal permissions for everything
- **Justify new dependencies** - Each new dependency must solve a significant problem
- **Regular dependency audits** - Check for security vulnerabilities
- **Container-aware development** - Consider deployment environments

## Communication Style
- Be concise and direct
- Minimize unnecessary explanation unless requested
- Use TodoWrite tool for complex multi-step tasks
- Complete todos immediately when finished
- Ask for clarification when requirements are unclear

---

## Implementation Notes

### Getting Started
1. Place this file in your global development directory
2. Reference these principles when making architectural decisions
3. Adapt to your specific technology stack while maintaining core philosophy
4. Share patterns and learnings with your team

### Principle Priorities
When principles conflict, prioritize in this order:
1. Security considerations
2. Testability and maintainability  
3. Performance and operational concerns
4. Simplicity and consistency

### Regular Review
- Review and update principles quarterly
- Gather feedback from real-world application
- Adapt to new technology and security landscapes
- Document lessons learned and pattern evolution

*For detailed rationale and sources, see [README.md](./README.md) and [REFERENCES.md](./REFERENCES.md)*