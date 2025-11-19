# ADR-XXX: [Decision Title]

**Status**: [Proposed | Accepted | Deprecated | Superseded]
**Date**: YYYY-MM-DD
**Deciders**: [List of people involved]
**Tags**: [architecture, performance, security, etc.]

---

## Context

**What problem are we solving?**

[Describe the problem or opportunity that led to this decision. Include:]
- Current situation
- Constraints (technical, business, team)
- Requirements
- Assumptions

**Example:**
> We need to choose how our agents will coordinate tasks. The current single-agent approach struggles with complex multi-step security assessments.

---

## Decision

**What approach did we choose?**

[Clear, concise statement of the decision]

**Example:**
> We will implement a hierarchical multi-agent architecture with a manager agent coordinating specialist agents.

---

## Rationale

### Why This Approach?

[Explain the reasoning behind the decision]

1. **Reason 1**: [Explanation]
2. **Reason 2**: [Explanation]
3. **Reason 3**: [Explanation]

**Example:**
1. **Better Task Decomposition**: Manager can break complex tasks into specialist-appropriate subtasks
2. **Clear Responsibility**: Each specialist focuses on their domain
3. **Scalability**: Easy to add new specialists without retraining existing ones

---

## Alternatives Considered

### Alternative A: [Name]

**Description**: [What this alternative looked like]

**Pros**:
- ✅ Pro 1
- ✅ Pro 2

**Cons**:
- ❌ Con 1
- ❌ Con 2

**Why Rejected**: [Explanation]

### Alternative B: [Name]

[Same structure as Alternative A]

---

## Consequences

### Benefits

**What do we gain?**

- ✅ **Benefit 1**: [Explanation]
- ✅ **Benefit 2**: [Explanation]
- ✅ **Benefit 3**: [Explanation]

### Limitations

**What are the trade-offs?**

- ❌ **Limitation 1**: [Explanation]
- ❌ **Limitation 2**: [Explanation]

### Risks

**What could go wrong?**

- ⚠️ **Risk 1**: [Explanation + mitigation]
- ⚠️ **Risk 2**: [Explanation + mitigation]

---

## Implementation Details

### Code Example

```python
# Show key implementation pattern
def example_function():
    """Demonstrate the decision in code"""
    pass
```

### Files Affected

- `file1.py`: [Changes]
- `file2.py`: [Changes]

### Migration Path

[If changing existing behavior, how do we migrate?]

---

## Comparison to Industry

### How CPython/LangChain/CrewAI Does This

**CPython Approach**: [Explanation]
- File: `/path/to/cpython/file.c:100-200`
- Rationale: [Why they did it this way]

**LangChain Approach**: [Explanation]
- Different because: [Explanation]

**CrewAI Approach**: [Explanation]
- Similar to our choice: [Explanation]

### What We're Doing Differently

[Explain our unique approach and why]

---

## Historical Evolution

### Python/AI History

**Early Approach** (2020s):
- [How it was done before]
- Example: AutoGPT used single agent

**Modern Approach** (2023+):
- [Current best practices]
- Example: CrewAI introduced hierarchical teams

**Our Approach** (2024+):
- [How we build on this history]
- Example: We specialize agents by security domain

---

## Performance Implications

### Expected Performance

| Metric | Before | After | Change |
|--------|--------|-------|--------|
| Latency | 10s | 15s | +50% |
| Quality | 70% | 90% | +20% |
| Cost | $0.10 | $0.15 | +50% |

### Benchmarks

[Reference to benchmark results]

---

## Learning Outcomes

**After implementing this decision, you should understand:**

1. [Concept 1]
2. [Concept 2]
3. [Concept 3]

---

## Exercises

### Exercise 1: [Title]

**Goal**: [What you'll learn]

**Tasks**:
1. [Step 1]
2. [Step 2]
3. [Step 3]

**Expected Outcome**: [What should work]

**Time**: [Estimated duration]

### Exercise 2: [Title]

[Same structure as Exercise 1]

---

## References

### Related ADRs

- ADR-XXX: [Related decision]
- ADR-YYY: [Related decision]

### External Resources

- **Papers**: [List academic papers]
- **Blog Posts**: [List relevant articles]
- **Documentation**: [List official docs]
- **Code Examples**: [List reference implementations]

### Discussion

- **GitHub Issue**: #XXX
- **Pull Request**: #YYY
- **Design Doc**: [Link]

---

## Updates

### YYYY-MM-DD: [Update description]

[What changed and why]

### YYYY-MM-DD: Superseded by ADR-ZZZ

[Explanation of what replaced this decision]

---

## Appendix

### Glossary

- **Term 1**: [Definition]
- **Term 2**: [Definition]

### Diagrams

[Include architecture diagrams, flowcharts, etc.]

```
┌─────────┐
│ Diagram │
└─────────┘
```

---

**Template Version**: 1.0
**Last Updated**: 2025-01-19
