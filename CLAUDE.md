# CLAUDE.md - AI Assistant Guidelines for iFinBook

## Project Overview

**iFinBook** is a financial assistant application designed to help users manage their finances. This project is licensed under MIT License.

**Current Status:** Early development stage (initial commit)

## Repository Structure

```
iFinBook/
├── LICENSE          # MIT License
├── README.md        # Project description
└── CLAUDE.md        # AI assistant guidelines (this file)
```

## Development Guidelines

### Code Quality Standards

1. **Security First** - As a financial application, security is paramount:
   - Never log sensitive financial data (account numbers, balances, transactions)
   - Sanitize all user inputs
   - Use parameterized queries for database operations
   - Implement proper authentication and authorization
   - Follow OWASP security guidelines

2. **Data Handling**:
   - Encrypt sensitive data at rest and in transit
   - Implement proper decimal handling for currency (avoid floating-point arithmetic)
   - Validate all financial calculations
   - Maintain audit trails for financial transactions

3. **Code Style**:
   - Write clear, self-documenting code
   - Use meaningful variable and function names
   - Keep functions focused and small
   - Add comments only for complex business logic

### Testing Requirements

- Write unit tests for all financial calculations
- Include integration tests for critical user flows
- Test edge cases (negative values, zero amounts, large numbers)
- Validate currency formatting across locales

### Git Workflow

1. **Branch Naming**:
   - Features: `feature/<description>`
   - Bug fixes: `fix/<description>`
   - Refactoring: `refactor/<description>`

2. **Commit Messages**:
   - Use clear, descriptive messages
   - Start with a verb (Add, Fix, Update, Remove, Refactor)
   - Reference issue numbers when applicable

3. **Pull Requests**:
   - Include description of changes
   - List any security considerations
   - Note breaking changes

## Key Conventions for AI Assistants

### Do's

- Always read existing code before making modifications
- Maintain consistency with existing code patterns
- Validate financial calculations thoroughly
- Consider security implications of all changes
- Write tests for new functionality
- Keep changes focused and minimal

### Don'ts

- Don't introduce floating-point arithmetic for currency
- Don't log or expose sensitive financial data
- Don't skip input validation
- Don't over-engineer simple solutions
- Don't add features beyond what's requested

### Financial Application Specifics

1. **Currency Handling**:
   - Use integer/decimal types for money (cents/smallest unit)
   - Always specify currency codes (USD, EUR, etc.)
   - Handle rounding explicitly per business rules

2. **Date/Time**:
   - Store timestamps in UTC
   - Convert to user timezone for display
   - Consider business day calculations for financial operations

3. **Compliance**:
   - Be aware of financial regulations that may apply
   - Implement proper data retention policies
   - Support audit logging requirements

## Commands Reference

*To be updated as the project develops with specific build, test, and lint commands.*

## Architecture Notes

*To be documented as the application architecture is established.*

---

*Last updated: 2026-02-05*
*Repository: sunnysans/iFinBook*
