# CLAUDE.md — Project Conventions for AI Assistants

## Project Overview

This repository contains the Product Requirements Document (PRD) for the Local AI System project. There is no application code yet — only documentation. **Organization is the top priority for this project.**

## Priority Capabilities

The local AI system focuses on these core capabilities (in priority order):

1. **Voice/STT** — Local speech recognition, wake words, voice commands
2. **Agent Autonomy** — Multi-step agentic reasoning, self-directed task execution
3. **Knowledge/RAG** — Document ingestion, retrieval-augmented generation, knowledge graphs
4. **Mobile Sync** — Real-time phone data, notifications, mobile app connectivity

## Documentation Structure

All documentation lives under `docs/`. The master index is at `docs/00_master_index.md`.

### Naming Conventions

- Directories use `NN_snake_case_name/` format (e.g., `01_vision_and_scope/`)
- Files use `NN_snake_case_name.md` format (e.g., `01_project_overview.md`)
- Every directory contains a `00_index.md` that lists and describes its contents
- Numbering starts at 01 for content files (00 is reserved for index files)

### Adding New Content

1. Identify the correct section directory. If none fits, propose a new one.
2. Choose the next available number in that directory.
3. Create the file with a level-1 heading matching the filename (without prefix).
4. Add a `## Status` line at the top: Draft | In Review | Approved.
5. Update the section's `00_index.md` to include the new file.
6. Update `docs/00_master_index.md` to include the new file.

### File Template

Every PRD document should follow this structure:

```markdown
# Title

## Status
Draft | In Review | Approved

## Last Updated
YYYY-MM-DD

## Overview
2-3 sentence summary of what this document covers.

## Details
Main content with subsections as needed.

## Open Questions
- Unresolved items listed here.

## Dependencies
- Links to related documents.
```

### Rules

- NEVER nest directories more than 3 levels deep (`docs/section/file.md`).
- NEVER create files outside the `docs/` directory (except root-level project files).
- ALWAYS use relative links between documents (e.g., `../02_system_architecture/01_architecture_overview.md`).
- ALWAYS keep the master index in sync when adding or removing files.
- Diagrams should use Mermaid syntax inline in markdown. Source files for complex diagrams go in `14_appendices/03_diagram_sources.md`.

## Technology Context

- Documentation format: Markdown (GitHub-flavored)
- Diagrams: Mermaid (rendered natively by GitHub)
- No build tools required — pure markdown, browsable on GitHub
