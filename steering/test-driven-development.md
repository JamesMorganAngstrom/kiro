## Test-Driven Development (TDD)

Write the test first. Watch it fail. Write minimal code to pass.

**Core principle:** If you didn't watch the test fail, you don't know if it tests the right thing.

### The Iron Law

```
NO PRODUCTION CODE WITHOUT A FAILING TEST FIRST
```

Write code before the test? Delete it. Start over. No exceptions.

- Don't keep it as "reference"
- Don't "adapt" it while writing tests
- Don't look at it
- Delete means delete

### When to Use

**Always:** New features, bug fixes, refactoring, behavior changes.

**Exceptions (ask the user):** Throwaway prototypes, generated code, configuration files.

### Red-Green-Refactor

**RED — Write Failing Test**

Write one minimal test showing what should happen.

```typescript
// GOOD: Clear name, tests real behavior, one thing
test('retries failed operations 3 times', async () => {
  let attempts = 0;
  const operation = () => {
    attempts++;
    if (attempts < 3) throw new Error('fail');
    return 'success';
  };
  const result = await retryOperation(operation);
  expect(result).toBe('success');
  expect(attempts).toBe(3);
});
```

Requirements: One behavior. Clear name. Real code (no mocks unless unavoidable).

**Verify RED — Watch It Fail (MANDATORY)**

Run the test. Confirm it fails because the feature is missing, not because of typos. Test passes? You're testing existing behavior — fix the test.

**GREEN — Minimal Code**

Write the simplest code to pass the test. Don't add features, refactor other code, or "improve" beyond the test.

**Verify GREEN — Watch It Pass (MANDATORY)**

Run the test. Confirm it passes. Confirm other tests still pass. Output pristine (no errors, warnings). Test fails? Fix code, not test.

**REFACTOR — Clean Up**

After green only: remove duplication, improve names, extract helpers. Keep tests green. Don't add behavior.

**Repeat** — Next failing test for next feature.

### Good Tests

| Quality | Good | Bad |
|---------|------|-----|
| **Minimal** | One thing. "and" in name? Split it. | `test('validates email and domain and whitespace')` |
| **Clear** | Name describes behavior | `test('test1')` |
| **Shows intent** | Demonstrates desired API | Obscures what code should do |

### Example: Bug Fix

**Bug:** Empty email accepted

**RED:**
```typescript
test('rejects empty email', async () => {
  const result = await submitForm({ email: '' });
  expect(result.error).toBe('Email required');
});
```

**Verify RED:** `FAIL: expected 'Email required', got undefined`

**GREEN:**
```typescript
function submitForm(data: FormData) {
  if (!data.email?.trim()) {
    return { error: 'Email required' };
  }
  // ...
}
```

**Verify GREEN:** `PASS`

### Testing Anti-Patterns

**1. Testing Mock Behavior** — Never assert on mock elements. Test real component behavior, not that a mock exists.

**2. Test-Only Methods in Production** — Never add methods to production classes that are only used by tests. Put cleanup/helpers in test utilities instead.

**3. Mocking Without Understanding** — Before mocking any method: understand its side effects, check if the test depends on them, mock at the lowest level necessary. "Mock to be safe" breaks tests.

**4. Incomplete Mocks** — Mock the COMPLETE data structure as it exists in reality, not just fields your immediate test uses. Partial mocks hide structural assumptions and fail silently.

### Verification Checklist

Before marking work complete:

- [ ] Every new function/method has a test
- [ ] Watched each test fail before implementing
- [ ] Each test failed for expected reason (feature missing, not typo)
- [ ] Wrote minimal code to pass each test
- [ ] All tests pass
- [ ] Output pristine (no errors, warnings)
- [ ] Tests use real code (mocks only if unavoidable)
- [ ] Edge cases and errors covered

Can't check all boxes? You skipped TDD. Start over.

### Common Rationalizations

| Excuse | Reality |
|--------|---------|
| "Too simple to test" | Simple code breaks. Test takes 30 seconds. |
| "I'll test after" | Tests passing immediately prove nothing. |
| "Tests after achieve same goals" | Tests-after = "what does this do?" Tests-first = "what should this do?" |
| "Already manually tested" | Ad-hoc ≠ systematic. No record, can't re-run. |
| "Deleting X hours is wasteful" | Sunk cost fallacy. Keeping unverified code is technical debt. |
| "TDD will slow me down" | TDD faster than debugging. Pragmatic = test-first. |
| "Existing code has no tests" | You're improving it. Add tests for existing code. |

### Red Flags — STOP and Start Over

- Code before test
- Test after implementation
- Test passes immediately
- Can't explain why test failed
- Rationalizing "just this once"
- "Keep as reference" or "adapt existing code"
- "This is different because..."

**All of these mean: Delete code. Start over with TDD.**
