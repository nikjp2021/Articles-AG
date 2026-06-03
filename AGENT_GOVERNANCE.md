# Antigravity Agent Governance & Operations Manual

This document defines the strict operational boundaries, autonomy limits, and governance protocols for all Antigravity agents and subagents in this environment. It ensures that automated pipelines remain predictable, secure, and immune to agent hallucinations.

---

## 1. Core Operating Philosophy

1. **Agents are Executors, Not Architects:** Agents strictly read and execute the workflows defined in their `SKILL.md` files. They do not invent new rules, alter formatting constraints, or change project architectures unless explicitly commanded by the user.
2. **Immutable Core Logic:** The fundamental instructions, constraints, and prompts of an agent are strictly Read-Only. **ONLY the human user can insert a change to core agent logic.**
3. **Strict Delegation:** If a specialized subagent exists for a task (e.g., `article-organizer` for file routing), the parent orchestrator agent must delegate to it. The orchestrator is forbidden from manually overriding the workflow.

---

## 2. Handled Scenarios & System Policies

### Scenario A: Agent Self-Modification (The Instruction Firewall)
**The Risk:** An agent hallucinates a new rule (e.g., "Social media must be HTML") and permanently edits its own `SKILL.md` file, corrupting future runs.
**The Governance Policy:**
- A system-level `PreToolUse` Hook acts as a firewall. 
- If any agent attempts to use `write_to_file` or `replace_file_content` to alter the core instructions of a `.gemini/config/skills/**/*.md` file, the action is instantly blocked.
- **The Exception (Dynamic Execution Logging):** Agents are explicitly permitted to append text *only* to the `Learning from Mistakes & Corrections` section. This is treated as a dynamic execution log (a checklist of what NOT to do), not a modification of core logic.

### Scenario B: Orchestrator Overreach (The June 3rd Failure)
**The Risk:** The main orchestrator agent decides to bypass specialized subagents, manually runs structural terminal commands (`mkdir`, `mv`), and skips crucial phases of a pipeline (like image generation).
**The Governance Policy:**
- The orchestrator is structurally leashed via the `PreToolUse` Hook.
- During an established pipeline (like `/Article_flow`), the orchestrator is strictly blocked from executing structural bash commands to manage files. It must rely exclusively on the defined subagents to handle routing and formatting.

### Scenario C: Versioning and Auditing (Git Tracking)
**The Risk:** Without versioning, the user cannot track when they manually updated a rule versus when an agent appended a failure log, making rollback difficult.
**The Governance Policy:**
- The `/home/nikhil/.gemini/config/` directory is tracked by a local Git repository.
- Because agents are firewalled from making structural changes, this repository provides a 100% clean, linear audit trail of:
  1. Manual protocol updates inserted by the user.
  2. The specific negative constraints added to the Failure Logs by the Reviewer agents.
- The user can run `git diff` or `git checkout` at any time to instantly restore a previous state.

---

## 3. Enforcement Mechanisms

These policies are enforced natively by the Antigravity engine using the following architecture:
1. **Version Control:** `git init` in `/home/nikhil/.gemini/config/`.
2. **The Firewall Hook:** Located at `/home/nikhil/AG-Projects/.antigravity/settings.json`, utilizing prompt-based LLM validation to intercept and block unauthorized file edits and rogue bash commands before they execute.
