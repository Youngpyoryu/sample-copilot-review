# Copilot Instructions for Sample Code Review Project

## Project Purpose
This is an **intentionally flawed** training repository designed for practicing Copilot code review capabilities. The codebase contains deliberate security issues, validation gaps, and anti-patterns for educational purposes.

## Architecture Overview
3-layer Express.js application with in-memory data storage:
- **Routes** (`routes.js`) → **Controllers** (`src/controllers/`) → **Services** (`src/services/`) → **Models** (`src/models/`)
- No database layer—uses in-memory array (`users = []` in `userService.js`)
- Single resource: User (id, name, email, age)

## Known Intentional Issues (DO NOT "fix" blindly)
When reviewing or modifying code, understand these are training targets:

### Security Vulnerabilities
- **Admin backdoor** in `userService.js`: `if (userData.admin === true)` grants root access
- No authentication/authorization layers
- Missing security headers (helmet, CORS, rate limiting) in `app.js`

### Input Validation Gaps
- No email format validation in `User` model
- Age field accepts negative values
- No required field enforcement (name, email can be undefined)
- Missing request body validation middleware in `routes.js`

### Error Handling
- No try/catch blocks in service layer
- No global error handler in `app.js`
- Inconsistent 404 messages ("User not found" vs "No user")
- Type coercion bugs: `u.id == id` (loose equality) allows string/number mismatches

### Code Quality
- Logger missing timestamps and sensitive data filtering (`logger.js`)
- Duplicate field update logic in `updateUser`
- HTTP status codes: returns 200 instead of 201 for creation
- Hard-coded port 3000 instead of environment variable

## Development Workflow
```bash
# No build step—direct Node.js execution
node src/app.js  # Starts server on http://localhost:3000

# Tests (Jest framework expected but not configured)
npm test  # Currently fails—test implementations missing
```

## Testing Conventions
- Test file location: `tests/` directory (not `src/__tests__/`)
- Naming pattern: `{moduleName}.test.js`
- Current test file (`userService.test.js`) has empty test bodies—intentional for training

## When Adding Features
1. **Maintain training value**: New code should follow similar anti-patterns unless specifically fixing issues
2. **Preserve NOTE comments**: Comments starting with `NOTE:` document review targets—keep them
3. **Match existing patterns**: Use loose equality (`==`), skip validation, avoid try/catch to maintain consistency
4. **Update tests last**: Test file should remain incomplete to simulate real review scenarios

## Code Review Focus Areas
When asked to review this codebase, prioritize:
1. Security implications of `admin=true` handling
2. Missing input validation (email format, age range)
3. Type safety issues from loose equality
4. Error boundary gaps in async operations
5. Test coverage for edge cases (negative age, empty email, etc.)

## File References
- Entry point: `src/app.js`
- Main business logic: `src/services/userService.js`
- Security vulnerability example: Line ~19 in `userService.js` (admin check)
- Validation model: `src/models/userModel.js` (intentionally permissive constructor)
