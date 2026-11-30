---
name: code-review
description: Review code, explain its execution flow with a simple text flowchart, and report concise findings.
---

# Code Review

1. Read the requested file.
2. Trace the main path from entry to result. Include decisions or loops that affect the outcome.
3. Check correctness and error handling along that path.

Return a short text flowchart using arrows and a brief list of findings. Point to the relevant code for each finding. If there are no issues, say so.
