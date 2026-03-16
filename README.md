# Invoice Generator Agent

Telegram bot that generates professional PDF invoices from photos, scans, or text messages — using **OCR**, **NLP parsing**, and **PDF rendering**.

## Pipeline

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Telegram    │────▶│  Check Access │────▶│   Has File?  │
│   Message     │     │  (whitelist)  │     └──────┬───────┘
└──────────────┘     └──────────────┘            │
                                          ┌──────┴──────┐
                                     Photo/Scan      Text
                                          │              │
                                   ┌──────▼──────┐       │
                                   │  Tesseract   │       │
                                   │    OCR       │       │
                                   └──────┬──────┘       │
                                          │              │
                                   ┌──────▼──────────────▼─┐
                                   │    Invoice Agent       │
                                   │  (LLM + Postgres Memory)│
                                   └──────┬────────────────┘
                                          │
                              ┌───────────┴───────────┐
                         Generate                  Save Draft
                              │                        │
                    ┌─────────▼─────────┐    ┌────────▼────────┐
                    │ Validate Fields    │    │ Postgres Draft   │
                    │ → HTML Template    │    │ (resume later)   │
                    │ → Gotenberg PDF    │    └─────────────────┘
                    │ → Send Telegram    │
                    │ → Upload Drive     │
                    │ → Log to Sheets    │
                    └───────────────────┘
```

## Features

- **OCR Processing** — Tesseract extracts text from photos/scans, supports PDF→Image conversion
- **Smart Parsing** — LLM agent parses invoice data from unstructured text, asks clarifying questions
- **Draft System** — saves incomplete invoices to Postgres, resume conversation later
- **PDF Generation** — HTML templates rendered to PDF via Gotenberg
- **Cloud Storage** — auto-upload to Google Drive with sharing links
- **Audit Log** — every action logged to Postgres + Google Sheets registry
- **Access Control** — Telegram user whitelist (23 authorized users)

## Tech Stack

- **Orchestration**: n8n (LangChain Agent node)
- **LLM**: OpenRouter
- **OCR**: Tesseract
- **PDF**: Gotenberg (HTML → PDF)
- **Memory**: PostgreSQL (drafts, chat memory, action log)
- **Storage**: Google Drive (PDF files)
- **Registry**: Google Sheets (invoice log)
- **Interface**: Telegram Bot

## Agent Actions

| Action | Description |
|--------|-------------|
| `generate` | Validate fields → render HTML → PDF → send + upload + log |
| `save_draft` | Save partial data to Postgres for later completion |
| `ask_clarification` | Request missing fields from user |

## Invoice Data Fields

The agent extracts and validates:
- Company details (name, BIN/IIN, address)
- Service description and amounts
- Payment terms and bank details
- Invoice number and dates

## License

MIT
