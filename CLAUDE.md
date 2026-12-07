# CLAUDE.md — Project Architecture & Guardrails

## Overview
Applied AI prototype built with Python and Streamlit for Swiss Wealth Management, FinSA Compliance, and Enterprise Prompt Governance.

## Agentic Coding & Prompting Standards
- **XML-Structured Guardrails:** System prompts use explicit XML tags (`<ROLE>`, `<TRIGGER_SCOPE>`, `<DO_NOT_EXCLUSIONS>`, `<OUTPUT_FORMAT>`) aligned with Anthropic Claude prompting best practices.
- **Regulatory Safety (Swiss FinSA):** Never generate unauthorized product pitches, specific stock recommendations, or guaranteed return claims; default to human-in-the-loop internal drafts.
- **Modularity:** Maintain clean, beginner-readable Python with explicit error handling.

## Run Locally
```bash
pip install -r requirements.txt
streamlit run app.py
```
