---
name: git-message-rules
summary: "Skill for generating git commit messages that follow project rules."
description: This skill guides users to write git commit messages that conform to the project's conventions, ensuring clarity, consistency, and traceability in version control.
---

## Commit Message Rules

1. **Format**: Use `<type>(<scope>): <description>`
   - `type`: feat, fix, refactor, etc.
   - `scope`: feature, component, or file affected (e.g., features/kb-papers, utils)
   - `description`: concise, imperative mood, action-oriented
2. **Types**:
   - `feat`: New features or enhancements
   - `fix`: Bug fixes
   - `refactor`: Code refactoring without changing functionality
3. **Scope**:
   - Be specific (e.g., features/meetings, utils, components)
4. **Description**:
   - Start with a verb (add, update, enhance, refactor, trim, etc.)
   - Be concise and clear
   - Mention affected components/functions if helpful
5. **Examples**:
   - feat(features/meetings): update file list handling in UploadMaterials to use dynamic length check
   - fix(features/kb-papers): update success message in EditLiterature
   - refactor(features/meetings/utils/getMeetingUpdateReq): extract time formatting logic

## Usage

- "Generate a git commit message for my change." (When asked to generate a commit message, always read the staged changes first, then generate the message based on the diff.)
- "What are the commit message rules for this repo?"
- "Review this commit message for compliance."

completion_criteria:

- Message follows the format and type conventions
- Scope is specific and relevant
- Description is imperative, concise, and clear
- Example messages are provided for reference

related:

- agent-customization
