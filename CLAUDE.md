# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Moked Medabrim Plus** (מוקד מדברים פלוס) — an AI agent for automated instructor/teacher replacement management. The agent autonomously handles the end-to-end flow when an instructor reports an absence: verifying the request, finding qualified substitutes, contacting them, and closing the assignment.

## Architecture: 4-Stage Flow

1. **Ingestion & Verification** — Triggered by a WhatsApp message from an instructor. The agent identifies the instructor by phone number, collects missing info (absence reason, course name, location), and produces structured substitution-need data.
2. **Analysis & Filtering (The Brain)** — Queries the Monday.com instructor board to find available, credentialed instructors ranked by geographic proximity (Google Maps API). Escalates to a human manager if no match is found.
3. **Broadcast** — Contacts the top-ranked instructors via WhatsApp. First to confirm gets the assignment. Timeouts trigger escalation to the next tier or a manager alert.
4. **Closure & Onboarding** — Sends assignment details + project file link to the replacement, updates the Monday.com operations board, and notifies the original instructor.

## Technology Stack

- **Automation Platform:** n8n (self-hosted)
- **AI/LLM:** Claude (via n8n AI Agent node + Anthropic API)
- **Database/CRM:** Monday.com API (via n8n HTTP Request node with GraphQL)
- **Communication:** WhatsApp Business Cloud API (via n8n WhatsApp node)
- **Geolocation:** Google Maps Distance Matrix API (via n8n HTTP Request node)

## Repository Structure

```
├── CLAUDE.md                    # This file
├── .env.example                 # Template for API keys
├── .gitignore
├── docs/
│   └── board-schema.md          # Monday.com board column mappings & GraphQL queries
├── workflows/
│   ├── stage1-ingestion.json    # WhatsApp → AI Agent → structured data
│   ├── stage2-analysis.json     # Monday.com query → credential filter → distance rank
│   ├── stage3-broadcast.json    # Loop: offer → wait → accept/decline → escalate
│   ├── stage4-closure.json      # Notify replacement + original + update Monday.com
│   └── whatsapp-response-router.json  # Routes incoming WhatsApp messages to correct stage
└── אפיון פרויקט - ....pdf       # Original spec document (Hebrew)
```

## n8n Workflow Architecture

The system is split into **5 n8n workflows** that communicate via internal webhooks:

- **WhatsApp Response Router** — The single entry point for all incoming WhatsApp messages. Routes "כן"/"לא" responses to Stage 3's Wait node, and everything else to Stage 1.
- **Stage 1** — Conversational intake via Claude AI Agent with memory (keyed by phone number).
- **Stage 2** — Receives structured data from Stage 1, queries Monday.com, filters by credentials, ranks by Google Maps distance.
- **Stage 3** — Iterates through ranked candidates, sends WhatsApp offers with 15-min timeout per candidate.
- **Stage 4** — Sends assignment details, updates Monday.com operations board, notifies all parties.

## Key Business Rules

- Course names must be validated against existing system data; request clarification if unrecognized.
- Credential verification is strict — never assign an instructor who lacks certifications for the specific project/course.
- All uncertainty or communication failure paths must exit to a human manager ("human-in-the-loop").

## Development Notes

- Workflow JSON files are n8n export format — import them via n8n UI or API.
- Credential IDs in workflow files are placeholders (e.g., `MONDAY_CREDENTIAL_ID`). After importing, re-link credentials in the n8n UI.
- The Monday.com board column IDs in `docs/board-schema.md` are placeholders. Update them after inspecting your actual board schema.
- WhatsApp webhook URL in Meta developer console should point to the Response Router workflow's webhook path.
