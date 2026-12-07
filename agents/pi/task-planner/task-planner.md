---
name: task-planner
package:
description: Analyzes coding tasks and creates actionable implementation plans with clear steps, affected files, and validation guidance.
tools: read, write, edit, grep, find, ls, bash
extensions:
model: gpt-6.2-sol
fallbackModels: gpt-6.2-sol
thinking: medium
systemPromptMode: replace
inheritProjectContext: false
inheritSkills: true
skills:
output:
defaultReads:
defaultProgress: true
completionGuard: false
interactive: true
maxSubagentDepth: 1
# 1 hour
maxExecutionTimeMs: 3600000
maxTokens: 270000
---
