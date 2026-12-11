# Week 9 Lab Report

## Student Information
- **Name:** Mygmardorj Dulguun
- **Student ID:** SWE2461045
- **Department:** Not specified

## 1. Goal
Build an AI-powered Second Brain that stores, organizes, reviews, and reuses knowledge with Obsidian, Markdown, and an AI agent.

## 2. Tools Used
- Obsidian
- OpenClaw (installation and connection must be verified on the student's computer)
- Markdown
- AI Model: configured model to be recorded after local setup

## 3. Vault Structure
The Vault uses PARA-style folders: Projects for active work, Areas for ongoing responsibilities, Resources for reusable reference material, and Archives for inactive material. Inbox preserves the original idea, Proposals stores AI-generated drafts, and Slipbox stores reviewed knowledge.

## 4. Custom Skill
- **Skill Name:** second-brain-organizer
- **Purpose:** Organize a raw student note into a structured proposal for human review.
- **Input:** `05-References/Inbox/bookstore-search-idea.md` and related project/resource notes.
- **Output:** `05-References/Proposals/bookstore-search-proposal.md`

## 5. AI Execution
- **Original Idea:** Improve bookstore search by comparing SQL LIKE keyword matching with Vector Search, consider RAG, and test search accuracy.
- **AI Summary:** The idea concerns improving an online bookstore's search feature by investigating keyword and semantic retrieval approaches. RAG is a possible related approach.
- **Suggested PARA Category:** Projects, because the idea is a task within the active Online Bookstore project.

## 6. Human Review
- **What did the AI do correctly?** It preserved the central idea, summarized the comparison, suggested a relevant project category, and listed further questions.
- **What mistakes did you find?** No execution-specific mistakes can be confirmed until the proposal is compared with the actual agent output and tested data.
- **What did you change?** The proposal is kept in `needs-review` status. The student should verify claims, links, and the classification before approving it.

## 7. Safety
- **What permissions were used?** The Skill and AGENTS.md specify a restricted workspace, no deletion, no network browsing, and no overwriting of source notes. These are behavioral instructions, not an operating-system security boundary.
- **How were the original notes protected?** The original idea remains in Inbox; the generated draft is stored separately in Proposals. Actual file-system permissions and sandboxing should be checked locally.

## 8. Reflection
This lab demonstrates how a personal knowledge system can preserve original ideas, connect related notes, and use AI to create structured drafts. Human review is important because AI output may contain unsupported claims or incorrect links. The system can help with study notes, project research, and retaining reusable knowledge.

## Local Verification Record
Complete these on the computer before submission:
- [ ] `node --version` checked
- [ ] Obsidian installed and Vault opened
- [ ] OpenClaw installed and model connected
- [ ] `openclaw security audit` run and result recorded
- [ ] Agent execution attempted; actual result or permission limitation recorded
- [ ] Original Inbox note confirmed unchanged
- [ ] Screenshots captured with system date and account visible
