# AI Lab — Tecnologia Santos

> Public overview of the **AI Lab** (internal name *santos-chat*), the private AI workspace built by
> [Tecnologia Santos](https://tecnologiasantos.com). The source code is private; this repository presents what it does and how it is built.

*Em português mais abaixo.*

![The AI Lab analysing a spreadsheet: it searched the web, ran Python, and answered with a table and sources](images/lab-chat-analysis.jpg)

## What it is

A single-page AI workspace running entirely on **Cloudflare's edge**, talking to **Claude** models through the
**Anthropic API**. One Cloudflare Worker serves the page, signs every request with server-side secrets and orchestrates
the tools; the browser does the heavy file work locally.

## What it can do

**Chat with Claude**
- Claude Haiku, Sonnet and Opus, with streaming, a reasoning-effort control and automatic prompt caching
- Ready-made tasks (executive summary, code review, PT/EN/ES translation, table extraction and more)
- Interface in **English, Portuguese and Spanish**

**Research and analysis**
- **Web search and link reading** with cited sources at the end of each answer
- **Data analysis with code**: spreadsheets go to an isolated Python container; charts and files come back as downloads

![Generated chart delivered as a download card, below the answer and its sources](images/lab-chat-chart.jpg)

**Documents and files** (all processed in the browser, files never leave the tab unless a step needs a cloud service)
- PDF: merge, split, extract, reorder, rotate, compress, number pages, watermark, add a signature image
- **OCR** for scanned PDFs and photos, with a **searchable PDF** as output
- Create documents in PDF, Word, Markdown, HTML or TXT; export any answer or the whole conversation
- Excel/CSV: read, create (with formulas) and convert
- Images: resize, crop, rotate, compress, convert; **compose a ready-to-post card** with photos, text and a QR code
- QR codes: read and generate

**Audio and video**
- **Transcription** of meetings, voice messages and videos (TXT, SRT and VTT subtitles)
- **Narration** of any answer as MP3 with a neural voice
- Audio editing: join, trim, remove sections, normalise, fade, extract audio from video

**Workspace**
- **Conversations saved in the cloud**, searchable by title and content, available from any signed-in browser
- **Projects** with standing instructions and reference material shared by every conversation in the project
- **Scheduled tasks** (daily, weekdays, weekly, monthly or every N hours) that run on their own, read-only, and deliver
  the result as a conversation and, optionally, as a draft in the owner's Gmail
- **Connections** to GitHub, Cloudflare, Google Drive, Gmail and Google Calendar: reading is automatic; anything that
  sends or changes data pauses and asks for approval

![Scheduled tasks: each one runs on schedule in Brasília time and keeps its last result](images/lab-scheduled-tasks.jpg)

## How it is built

![Architecture: browser → Cloudflare Access → Worker → Anthropic API](images/lab-architecture.jpg)

```mermaid
flowchart LR
  B["Browser<br/>page + file tools<br/>(PDF, OCR, audio, card)"] --> A["Cloudflare Access<br/>e-mail sign-in"]
  A --> W["Cloudflare Worker<br/>auth · limits · tools<br/>KV · cron"]
  W --> C["Anthropic API<br/>Claude · web search<br/>code execution · Files"]
  W --> AI["Workers AI<br/>speech-to-text · images"]
  W --> V["Neural voice<br/>(text-to-speech)"]
  W --> G["GitHub · Cloudflare<br/>Google Drive · Gmail · Calendar"]
```

| Layer | Technology |
|---|---|
| Hosting and API | One **Cloudflare Worker** (no servers, no containers to manage), deployed from GitHub on every merge |
| Sign-in | **Cloudflare Access** (Zero Trust) with an e-mail allow-list; the Worker also verifies the signed token and the application audience |
| AI | **Claude** via the Anthropic Messages API, with server-side tools for web search, page fetching and code execution |
| Storage | **Workers KV** for conversations, projects and scheduled tasks |
| Scheduling | Cloudflare **Cron Triggers** |
| Speech and images | **Workers AI** (Whisper for transcription, FLUX for image generation) and a neural text-to-speech voice |
| Browser tools | pdf.js, pdf-lib, Tesseract.js (OCR in WebAssembly), lamejs (MP3), jsQR, fflate — pinned versions with integrity checks |

### Security by design
- **Nothing gets in without signing in**: every route sits behind Cloudflare Access and the Worker re-validates the identity.
- **Keys never reach the browser**: API keys live only as Worker secrets and are added on the server side.
- **Human in the loop**: actions that send, create or change data in connected apps require explicit approval; scheduled tasks are read-only.
- **Local-first files**: attachments stay in the browser tab; only the specific step that needs a cloud service sends data out.
- **Cost guards**: per-request limits on output and input size, a capped number of web searches and images per answer, and a spending limit on the API workspace.
- **Strict Content Security Policy**: the page loads only its own code and a short list of pinned libraries.

## Want something like this?

Tecnologia Santos builds AI workspaces and assistants on serverless edge infrastructure.

🌐 [tecnologiasantos.com](https://tecnologiasantos.com) · 💼 [LinkedIn](https://www.linkedin.com/in/tecnologiasantos/) · ✉️ support@tecnologiasantos.com

---

## Em português

O **Laboratório de IA** é o espaço de trabalho com IA da Tecnologia Santos: um único **Cloudflare Worker** serve a página e
conversa com os modelos **Claude** pela **API da Anthropic**, atrás do login do **Cloudflare Access**. O código é privado;
este repositório apresenta o projeto.

- **Chat com Claude** (Haiku, Sonnet, Opus), em português, inglês e espanhol
- **Busca na web e leitura de links**, com as fontes citadas
- **Análise de dados com código** e gráficos
- **PDF, OCR, Word, Excel, imagens, QR code** e **card pronto para redes sociais**, tudo no navegador
- **Transcrição** de áudio e vídeo, **narração** em MP3 e **edição de áudio**
- **Conversas na nuvem**, **projetos** com instruções e materiais de referência e **tarefas agendadas**
- **Conexões** com GitHub, Cloudflare, Google Drive, Gmail e Google Agenda, com aprovação antes de qualquer envio ou alteração

Segurança: nada passa sem login; as chaves ficam só no servidor; ações que alteram dados pedem aprovação; os anexos ficam na aba do navegador.
