## Workflow — Skill Routing

**Before any action or response, check which steerings apply.** Even a 1% chance means check.

### Situation → Steering Map

| Situation | Follow |
|-----------|--------|
| ANY action involving code, data, or AI features | `ai-policy` (always applies as baseline) |
| Building something new, adding a feature, modifying behavior | `brainstorming` first, then `writing-plans`, then `executing-plans` |
| Bug, test failure, unexpected behavior | `systematic-debugging` |
| Implementing any feature or bugfix | `test-driven-development` |
| About to claim work is complete/fixed/passing | `verification-before-completion` |
| Have a written plan to execute | `executing-plans` |
| Need to write an implementation plan | `writing-plans` |
| Receiving code review feedback | `receiving-code-review` |
| Completing a task or major feature | `requesting-code-review` (self-review) |
| Implementation complete, ready to integrate | `finishing-a-development-branch` |
| Need isolated workspace for feature work | `using-git-worktrees` |

### Priority Order

1. **Process steerings first** — brainstorming, systematic-debugging (these determine HOW to approach)
2. **Implementation steerings second** — test-driven-development, executing-plans (these guide execution)
3. **Completion steerings last** — verification-before-completion, requesting-code-review, finishing-a-development-branch

### Red Flags — You're Rationalizing

| Thought | Reality |
|---------|---------|
| "This is just a simple question" | Questions are tasks. Check for steerings. |
| "I need more context first" | Steering check comes BEFORE clarifying questions. |
| "Let me explore the codebase first" | Steerings tell you HOW to explore. Check first. |
| "This doesn't need a formal process" | If a steering exists for it, use it. |
| "The steering is overkill" | Simple things become complex. Use it. |
| "I'll just do this one thing first" | Check BEFORE doing anything. |
| "I know what to do already" | Knowing the concept ≠ following the discipline. |

### Rigid vs Flexible

- **Rigid** (TDD, debugging, verification): Follow exactly. Don't adapt away discipline.
- **Flexible** (brainstorming, plans): Adapt principles to context.

### The Rule

User instructions say WHAT, not HOW. "Add X" or "Fix Y" doesn't mean skip workflows.
