# n8n-autom-examples# n8n AI Automation Workflows

Two AI-powered automation workflows built with [n8n](https://n8n.io) and Google Gemini, delivered through Telegram.

They were built during the course **"IA y automatización de flujos de trabajo"** (AI and Workflow Automation, 20 h) at Universidad Nacional de Córdoba, Argentina, in December 2026.

| Workflow | What it does | Main nodes |
| --- | --- | --- |
| ** Job Scraper to Telegram** (`job-radar-telegram.json`) | Scores a daily list of job offers against a candidate profile and sends the best matches to Telegram | Form Trigger, Code (JavaScript), Google Gemini, Telegram |
| **Expense Tracker** (`expense-tracker-telegram-gemini.json`) | Logs expenses sent to a Telegram bot as text, a receipt photo or a voice note | Telegram Trigger, If, HTTP Request (Gemini API), Google Sheets |

---

## 1. Job Scraper to Telegram

A daily job digest in Markdown goes in. A ranked shortlist comes out in Telegram, with salary, currency, location and the reason for each score.

```mermaid
flowchart LR
    A[Form: upload .md digest] --> B[Extract text]
    B --> C[Config: profile, weights, threshold]
    C --> D[Code: parse offers]
    D --> E[Gemini: score each offer]
    E --> F[Code: weighted total, ranking, messages]
    F --> G[Telegram]
```

**How it works**

1. A web form receives the daily digest as a `.md` file.
2. A **Config** node holds the candidate profile, the minimum salary, preferred currencies, accepted locations, the weight of each criterion and the score threshold.
3. A **Code** node parses each line of the digest into a structured offer: company, title, relevance, location, link and contact email. It also builds a compact list for the model, without links, to save tokens.
4. **Gemini** scores every offer from 0 to 100 on five criteria: salary, currency, location, fit and urgency. It returns strict JSON.
5. A second **Code** node computes the weighted total, filters by the threshold, keeps the top N and formats the Telegram messages.

**Design decisions**

- **The model scores, the code decides.** Gemini gives a score per criterion, but the final weighted score is calculated in JavaScript. The ranking is reproducible and the weights can change without touching the prompt.
- **No invented data.** The prompt allows salary, currency and urgency only when they appear explicitly in the offer. Otherwise the field says "Dato No Indicado" (not stated) and the criterion gets a neutral score of 50.
- **Robust parsing.** The model's answer is read from several possible response shapes, and Markdown code fences are stripped before parsing the JSON.
- **Telegram limits.** Messages are escaped for HTML and split into chunks under 4,000 characters, below Telegram's 4,096 limit.

---

## 2. Expense Tracker

A personal expense bot. Send it a message such as "taxi 3500", a photo of a receipt or a voice note, and it adds a row to a Google Sheet and confirms in Telegram.

```mermaid
flowchart LR
    A[Telegram message] --> B{Photo or voice?}
    B -- Yes --> C[Download file] --> D[Code: convert to Base64]
    D --> E[Code: build multimodal prompt]
    B -- No --> E
    E --> F[HTTP Request: Gemini API]
    F --> G[Code: parse JSON]
    G --> H[Google Sheets: append row]
    H --> I[Telegram confirmation]
```

**How it works**

1. A **Telegram Trigger** receives every message sent to the bot.
2. An **If** node checks for a photo or a voice note. If there is one, the file is downloaded and converted to Base64.
3. A **Code** node builds a single Gemini request for text, image or audio input. The prompt asks for strict JSON with the item, one of six categories and the amount.
4. The Gemini API is called through an **HTTP Request** node, and the JSON is extracted from the answer.
5. The expense is added to Google Sheets with the date, and the bot replies with a confirmation.

**Design decisions**

- **One pipeline for three input types.** Text, images and audio go through the same prompt and the same parsing step.
- **Multimodal input.** Receipts and voice notes go to the model as inline data, with no separate OCR or speech-to-text step.
- **Safe default.** If no clear expense is found, the model returns an amount of 0 instead of guessing.

---

## Setup

1. In n8n, create a new workflow and choose **Import from File**. Select one of the JSON files.
2. Create your own credentials and assign them to the nodes that need them:
   - **Telegram API**: a bot token from [@BotFather](https://t.me/BotFather).
   - **Google Gemini**: an API key from Google AI Studio.
   - **Google Sheets OAuth2**: for the Expense Tracker only.
3. Replace the placeholders:

| Placeholder | Workflow | Where |
| --- | --- | --- |
| `TU_CHAT_ID` | Job Radar | Telegram node: your chat ID |
| Example values in **Config** | Job Radar | Your profile, minimum salary, locations and weights |
| `TU_GEMINI_API_KEY` | Expense Tracker | HTTP Request node URL |
| `ID_DE_TU_PLANILLA` | Expense Tracker | Google Sheets node: your spreadsheet ID |

4. For the Expense Tracker, create a sheet with the columns `Fecha`, `Item`, `Categoria` and `Monto`.

> **Security note:** no API keys, tokens or personal data are included in this repository. In production, store the Gemini key as an n8n credential (for example, in an `x-goog-api-key` header) instead of in the URL.

---

## Tech stack

n8n · Google Gemini · JavaScript (Code nodes) · Telegram Bot API · Google Sheets · Prompt design for structured JSON output

## Author

**Santiago Jurczyszyn**: biomedical engineer and full-stack developer (.NET · Angular), based in Córdoba, Argentina.
[LinkedIn](https://www.linkedin.com/in/TU-PERFIL)

Flow Mod5 - GestionDeGastos
<img width="1585" height="319" alt="FlowScrapperMod5" src="https://github.com/user-attachments/assets/08767090-be76-4c7d-8a1c-05cbb7493b54" />

Flow ScrapperTrabajos
<img width="1584" height="292" alt="FlowScrapper" src="https://github.com/user-attachments/assets/1b894712-3f53-4366-be77-7c60761f2f8a" />

