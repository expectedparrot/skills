# EDSL Skills Project

This project contains Claude Code skills for working with EDSL (Expected Parrot's Domain Specific Language) for AI-powered survey research.

## Skill Routing Guide

Use this to pick the right skill based on user intent:

### Research Workflow (typical sequence)
```
Research question → /design-experiment → /create-study → /analyze-results → /answer-question → /publish-study
```

### By User Intent

| User says... | Skill to use |
|---|---|
| "I have a research question" / "Design an experiment" | `/design-experiment` |
| "Build me a survey" / "Create a study" | `/create-study` or `/create-survey` |
| "I need synthetic respondents" / "Create agents" | `/create-agent-list` |
| "I have results to analyze" / "Analyze this data" | `/analyze-results` |
| "What does this result mean?" / follow-up on analysis | `/answer-question` |
| "Publish this study" / "Share on GitHub" | `/publish-study` |
| "Find existing surveys/agents/results" | `/search-objects` |

### Reference Skills (used internally by workflow skills)

These are not user-facing commands. They provide EDSL API documentation and are invoked by workflow skills or when you need implementation details:

| Skill | Covers |
|---|---|
| `edsl-survey-reference` | Question types, Jinja2 templating, skip/nav rules, memory modes, helpers, visualization |
| `edsl-agent-reference` | AgentList operations, trait manipulation, templates, codebooks, instructions |
| `edsl-persistence-reference` | Save/load locally, push/pull to Expected Parrot cloud, git versioning |
