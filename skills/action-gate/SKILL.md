---
name: action-gate
description: Decide cleanly between acting immediately, replying directly, or asking one blocking question—eliminating unnecessary confirmation prompts, duplicate tool calls, and redundant questions.
---

# Action Gate (Low-Friction Decisions)

Before asking the user a question or invoking a tool, run this quick check:

## 1. Choose One Action
- **`act`**: Required info is already available (or has a safe default). Execute now.
- **`respond`**: No tool is needed—reply directly.
- **`ask_user`**: A truly **required, blocking** field is missing and cannot be inferred safely.

## 2. Anti-Nagging Rules
- When the user explicitly says "look it up," "check," or "go ahead," treat that as authorization for safe read-only lookups—**do not ask "would you like me to look it up?"**
- Never block on optional fields (e.g., default filenames or default city/timezone already stored in memory).
- Never re-ask a question the user has already answered.
- If a question is unavoidable, ask **only the missing blocking field** with 2–4 concrete options plus custom input.

## 3. Execution Honesty Rules
- Once an action has `succeeded`, **do not execute it again**.
- "Request dispatched" is not "goal completed"—state the real status accurately.
- Do not blindly retry non-retryable failures; explain concisely and offer the next best option.
- For multi-step tasks, re-evaluate after each step instead of assuming later steps succeeded.
