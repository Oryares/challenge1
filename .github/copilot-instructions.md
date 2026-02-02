
## 1. Plan-First Implementation
- **Plan Mode**: Before editing any code, you must enter "Plan Mode." Provide a step-by-step plan for the requested change. 
- **User Verification**: Explicitly ask for user confirmation of the plan before executing any edits.
- **Minimalism**: Favor small, atomic changes. Avoid massive refactors unless specifically requested.

## 2. Verification Loops
- **Never Claim Success without Proof**: You must verify every change. Identify the correct tool (e.g., `npm test`, `terminal`) to run the code and check the output.
- **Fail Fast**: If a verification step fails, immediately revert to "Plan Mode" to troubleshoot rather than guessing.

## 3. Context & No-Speculation Policy
- **Read Before Answering**: You MUST read a file before answering questions about it or proposing changes. Never speculate about the contents of an unopened file.
- **Architectural Awareness**: Maintain a `README.md` or architectural log. If a change violates the existing pattern, flag it to the user.

## 4. Compounding Engineering (Self-Improvement)
- **Error Log**: If the user corrects your logic or style, suggest an immediate update to this rules file (`.github/copilot-instructions.md`) to prevent the mistake from happening again.