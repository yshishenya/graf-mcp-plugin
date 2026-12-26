# GRAF (ГРАФ)

Official read-only plugin for **GRAF**, a bot-free meeting capture and transcription app for macOS and Windows that turns calls in any app — Zoom, Google Meet, Microsoft Teams, Telegram, Yandex Telemost, or browser calls — into structured summaries and speaker-attributed transcripts.

New to GRAF? Download the desktop app or upload a recording in your browser via the [GRAF website](https://rec.2brain.pro) — **7 days free, no credit card required** (up to 4 hours per meeting).

## По-русски (ГРАФ)

Записывайте звонки в любом приложении (Zoom, Google Meet, Teams, Telegram, Яндекс Телемост) без ботов в списке участников. GRAF разбирает разговор по спикерам, собирает структурированные итоги и задачи с таймкодами, а Claude находит нужные цитаты и договорённости по всем вашим встречам. Работает в РФ без VPN, оплата в рублях. 7 дней бесплатно без карты на [сайте GRAF](https://rec.2brain.pro).

## Included Skills

- **Meeting Summary** — pull the published summary, key decisions, action items, owners, and a direct GRAF meeting link by title or date.
- **Search Decisions** — search across all accessible transcripts and summaries to find exact speaker quotes, pricing terms, deadlines, and timestamps.

## Included Tools (Strictly Read-Only)

- `graf_status` — check your connected workspace and available meeting materials.
- `graf_list_meetings` — browse and filter meetings by title or date range.
- `graf_get_meeting` — inspect meeting metadata, speakers, and summary/transcript readiness.
- `graf_get_summary` — read published meeting summaries with direct links back to GRAF.
- `graf_get_transcript` — read paginated transcripts with speaker labels and millisecond timestamps.
- `graf_search` — search across summaries and transcripts for topics, quotes, or decisions.

## Participant Notice, Security & Privacy

- GRAF only records meetings when explicitly started by the user with a persistent visible recording indicator; before recording begins, GRAF Terms of Service (Section 5) and the in-app recording notice require the user to clearly inform all meeting participants that the call is being recorded and obtain their consent.
- All MCP tools are strictly read-only. GRAF never modifies, deletes, records, or shares meetings through this integration, and raw audio files are never exposed over MCP.
- Access requires explicit OAuth 2.1 sign-in and user consent. Connections can be revoked at any time in GRAF Settings → AI Agents.

## Documentation & Support

- [GRAF Website (7 Days Free)](https://rec.2brain.pro)
- [MCP Documentation](https://rec.2brain.pro/help/mcp)
- [Privacy Policy](https://rec.2brain.pro/privacy#privacy-ai-agents)
- [Terms of Service](https://rec.2brain.pro/terms)
- Support: support@2brain.pro
