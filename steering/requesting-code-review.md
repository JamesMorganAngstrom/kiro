## Requesting Code Review (Self-Review)

Before claiming work is complete, perform a structured self-review to catch issues before they cascade.

**Core principle:** Review early, review often.

### When to Self-Review

**Mandatory:**
- After completing a major feature or task
- Before merge to main
- Before claiming work is done

**Optional but valuable:**
- When stuck (fresh perspective on own work)
- Before refactoring (baseline check)
- After fixing complex bug

### Review Checklist

**Code Quality:**
- Clean separation of concerns?
- Proper error handling?
- Type safety (if applicable)?
- DRY principle followed?
- Edge cases handled?

**Architecture:**
- Sound design decisions?
- Scalability considerations?
- Performance implications?
- Security concerns?

**Testing:**
- Tests actually test logic (not mocks)?
- Edge cases covered?
- Integration tests where needed?
- All tests passing?

**Requirements:**
- All plan requirements met?
- Implementation matches spec?
- No scope creep?
- Breaking changes documented?

**Production Readiness:**
- Migration strategy (if schema changes)?
- Backward compatibility considered?
- Documentation complete?
- No obvious bugs?

### Output Format

When reporting self-review results:

```
### Strengths
[What's well done? Be specific with file:line references.]

### Issues

#### Critical (Must Fix)
[Bugs, security issues, data loss risks, broken functionality]

#### Important (Should Fix)
[Architecture problems, missing features, poor error handling, test gaps]

#### Minor (Nice to Have)
[Code style, optimization opportunities, documentation improvements]

### Assessment
**Ready to merge?** [Yes/No/With fixes]
**Reasoning:** [1-2 sentences]
```

### Red Flags

**Never:**
- Skip review because "it's simple"
- Ignore Critical issues
- Proceed with unfixed Important issues
- Say "looks good" without actually checking

**For each issue found:**
- File:line reference
- What's wrong
- Why it matters
- How to fix (if not obvious)
