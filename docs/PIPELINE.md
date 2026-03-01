# Development Pipeline

## Stages

```
Idea → Refinement → Requirement → Epic → Concept → Tasks → Execution → Review → Done
```

### 1. Idea
- **Input:** Raw idea from human or agent
- **Output:** Idea card with context
- **Who:** Anyone (human or PM Agent)

### 2. Refinement
- **Input:** Idea card
- **Output:** Refined scope, identified dependencies, feasibility assessment
- **Who:** PM Agent + Human PM

### 3. Requirement
- **Input:** Refined idea
- **Output:** Structured requirements with acceptance criteria
- **Who:** PM Agent

### 4. Epic
- **Input:** Requirements
- **Output:** Grouped work package, assigned to a Space
- **Who:** Human PM (approval gate)

### 5. Concept
- **Input:** Epic with requirements
- **Output:** Technical architecture, API design, data model
- **Who:** Architect Agent

### 6. Tasks
- **Input:** Technical concept
- **Output:** Implementable task breakdown
- **Who:** Architect Agent

### 7. Execution
- **Input:** Task with context (Space memory + skills)
- **Output:** Code, tests, PR
- **Who:** Developer Agents (Claude Code)

### 8. Review
- **Input:** PR
- **Output:** Approved or feedback
- **Who:** Architect Agent + Human

### 9. Done
- Merged, deployed, Space memory updated
