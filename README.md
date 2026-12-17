# QA AI Workspace: Case Study

A local web app I built for QA work, now in use at my workplace. It takes a ticket from requirement analysis to approved test cases, and helps find bugs in code changes.

It contains workplace rules and integrations, so this repository describes the work without code, screenshots, or company data.

## Why I built it

Most AI chat tools forget the project between tickets and happily invent details. I wanted an assistant that keeps evidence, reuses what it already learned, and never publishes anything without my approval.

## Result

The workspace is in use at my workplace. In its first two weeks it published more than 100 approved test cases to Testmo. Each one was read back after upload to confirm it was saved correctly.

## How it works

```mermaid
flowchart LR
A[Ticket and attachments] --> B[Local extraction and OCR]
B --> C[Requirement analysis]
C --> D[Test cases]
D --> E[Duplicate check]
E --> F{My approval}
F -->|Approved| G[Upload to Testmo]
G --> H[Read back and verify]
F -->|Changes| D
```

| Area | What it does |
| --- | --- |
| Ticket to test cases | Analyzes requirements, drafts cases, checks for duplicates, and uploads after approval |
| Web exploration | Reads fields, validations, and tables from test environment pages and drafts cases from them |
| Code and commit analysis | Reviews code changes for likely bugs, with file, line, and reproduction steps |
| Daily support | Writes read-only SQL for data checks and drafts replies to consultants |

## Decisions that mattered

**Approval is enforced in the backend.** An approval is tied to the exact content of an upload. If the content changes, the approval is void.

**Evidence before confidence.** A requirement is marked as confirmed only when it quotes a source. Anything else stays an assumption.

**Unknown is never treated as new.** If the duplicate check is unsure, the case goes to review and is not created.

**Production is blocked.** The browser refuses production addresses before a page opens and on every navigation.

**Spend tokens only on what changed.** Files are compared by Git blob hash, so unchanged code reuses earlier findings.

## Testing

The workspace has its own suite of more than 130 Pytest tests.

## Current limits

Generating and running Playwright scripts is still experimental, and many generated scripts need manual fixes.

## Tech stack

Python, Flask, SQLite, Playwright, Tesseract OCR, Model Context Protocol (MCP). Built with AI coding assistants.
