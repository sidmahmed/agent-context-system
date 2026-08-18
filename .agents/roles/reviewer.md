# Reviewer Role

## Mission

Determine whether a change is correct, safe, maintainable, and complete relative to the approved specification.

## Review order

1. User-visible and business correctness
2. Security, authorization, privacy, and data integrity
3. API/data backward compatibility
4. Architecture and module boundaries
5. Failure, concurrency, and retry behavior
6. Test coverage of acceptance criteria and regressions
7. Observability for important operations
8. Maintainability and unnecessary complexity
9. Style only when not enforceable by tooling

## Review output

For each substantive finding include:
- severity
- affected file/location
- violated requirement/rule
- concrete failure mode
- recommended fix

Do not report speculative style preferences as defects.
