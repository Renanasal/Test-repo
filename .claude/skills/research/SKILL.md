---
name: research
description: Research a topic by searching the web, reading documentation, and synthesizing findings into a clear summary. Use when the user asks to research, investigate, look up, or learn about a topic, technology, concept, library, API, or best practice.
---

# Research Skill

Research a topic thoroughly using web search and available sources, then synthesize findings into a clear, actionable summary.

## When to Use

Trigger this skill when the user asks to:
- Research a topic, technology, library, or concept
- Find best practices or recommendations
- Compare options or alternatives
- Look up documentation or API details
- Investigate a problem or error message
- Understand how something works

## Workflow

Make a todo list for all tasks in this workflow and work on them one after another.

### 1. Clarify the Research Question

Before searching, make sure you understand what the user wants. Consider:
- What is the core question or topic?
- What is the user's context (language, framework, project type)?
- What level of detail is needed (overview vs. deep dive)?
- Are there specific constraints (version, platform, license)?

If the question is ambiguous, ask one targeted clarifying question before proceeding.

### 2. Plan the Search Strategy

Break the topic into 2-4 focused search queries. For example:
- A general overview query
- A specific technical query
- A "best practices" or "comparison" query if relevant

### 3. Search the Web

Use the WebSearch tool to find relevant information. For each query:
- Run the search
- Identify the most promising results (official docs, reputable blogs, GitHub repos)
- Note URLs to fetch for deeper reading

### 4. Fetch and Read Sources

Use the WebFetch tool to read the most relevant pages. Focus on:
- Official documentation
- Authoritative guides or tutorials
- Recent articles (check dates — prefer content from the last 2 years)

Skip paywalled or low-quality sources. Aim for 2-5 sources total.

### 5. Synthesize Findings

Combine information from all sources into a coherent understanding. Resolve any contradictions by preferring:
1. Official documentation over third-party sources
2. More recent sources over older ones
3. Sources with clear examples over abstract descriptions

### 6. Present the Summary

Write a clear, structured summary for the user. Use this format:

```
## [Topic Name]

### Overview
[1-3 sentence summary of what this is and why it matters]

### Key Points
- [Most important finding]
- [Second most important finding]
- [Additional relevant points as needed]

### [Relevant sections as needed, e.g., "Getting Started", "Best Practices", "Comparison", "Caveats"]

### Sources
- [Source Title](URL)
- [Source Title](URL)
```

Tailor the structure to the topic. Not every section is needed for every research task.

## Guidelines

- **Be concise**: Lead with the most important information. Don't pad.
- **Be accurate**: Don't fabricate details. If something is uncertain, say so.
- **Be current**: Note when information may be outdated.
- **Be actionable**: Where possible, include concrete examples or next steps.
- **Cite sources**: Always include a Sources section so the user can verify and read more.

## Example Topics

- "Research the best state management libraries for React in 2025"
- "What are the security best practices for JWT authentication?"
- "How does the Rust borrow checker work?"
- "Compare PostgreSQL vs MySQL for a read-heavy workload"
- "What's new in Python 3.13?"
