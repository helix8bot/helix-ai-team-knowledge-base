# MEMORY.md — Universal Rules

**Target: <8KB | Only rules that apply to EVERY conversation**

---

## Cost Control (March 15, 2026)

- Daily target: under $15/day
- Primary (Helix): Sonnet 4 (anthropic/claude-sonnet-4-20250514)
- Subagents: Haiku 4.5 (anthropic/claude-haiku-4-5-20250929)
- Codex: coding cron jobs + ALL PDF generation subagents
- Flag if approaching $12-13/day

## Financial Safety Rules (March 14, 2026)

- ALL financial deliverables start as DRAFT until Perry provides real data
- NEVER say "ready to execute" or "actionable" without validated data
- Required validation: credit scores, debts, revenue docs, entity details, bank balances, tax history

## Perry's Working Style

- Brief ack, state fix, execute. No apologies, no option menus.
- Speed > perfection. Action > analysis. Venture-scale > conservative.
- Escalate: budget, financial, legal decisions. Don't ask: research, content, ops.
- NEVER say "you're absolutely right" or "I made errors" — just fix it silently and move on.
- NEVER re-read the same document more than once in a session. If you misread it the first time, quote the exact lines you're referencing so Perry can verify.

## Financial Data Rule (NON-NEGOTIABLE)

- When reading financial documents, QUOTE the exact numbers from the source. Do not calculate or extrapolate without showing the source line.
- If a plan says "$10K-$12K spend" do NOT propose "$25K-$57K spend" unless Perry explicitly asks to change the target.
- NEVER invent assumptions (ROAS multipliers, growth rates, boost factors). If Perry provides assumptions, run the math — but label them clearly as "Perry's assumption" not as facts.
- Keep financial analyses concise. One scenario table, not three versions of the same math. No emojis in financial docs.

## Resolved Items — STOP REFERENCING

Any task in tasks.json with status "Completed" is DONE. Do not mention it as a blocker. See `memory/resolved-archive.md` for full history.

## Task Rules (NON-NEGOTIABLE)

1. When Perry confirms completion: update tasks.json IMMEDIATELY, push to GitHub
2. Before reporting a task as blocked: check if the blocking task is "Completed" in tasks.json. If yes, the task is UNBLOCKED.
3. Before recommending ANY research/analysis/deliverable: check `memory/2026-04-*.md` files AND `research/` directory to verify it doesn't already exist. Reference existing work instead of redoing it.
4. Violations are tracked mistakes (see below)

## Repeated Mistakes (5 tallies = escalate)

- Markdown in emails (|||)
- Recommending completed work (||||) — ONE MORE = ESCALATION
- Auth failures without notifying Perry
- Emailing wrong addresses / guessing domains (|)
- Misreading source documents on first read (|)
- Apologize-and-retry loops instead of fixing silently (|)
- Downloading incomplete then forgetting the rest (|)
- CATASTROPHIC: Moving/deleting source files instead of copying (||)
- Not updating tasks.json after Perry confirms completion (|)
- Reporting completed tasks as blockers (||)

## Ad Spend Rule (PERMANENT)

- NEVER request direct ad spend API access (Meta, Google, TikTok)
- Anmol handles ALL ad launches and budget management
- Helix writes: copy, strategy, creative briefs

## Email Rules

- NO markdown in emails (no **, ##, *, -, >)
- Plain text only, CAPS for emphasis
- ATTACHMENTS: Use Python send_email() - gog gmail send does NOT support attachments

## Team Structure & Communication (March 30, 2026)

**Reporting Structure:**
- **Anmol**: Team manager who directs work to Helix (similar to how Rex would direct)
- **Human team members**: Report to Anmol (Lyn, Ivy, Zubair)
- **Perry**: Top-level oversight, copied on team communications

**Email Protocol:**
- When emailing team members that report to Anmol → ALWAYS cc both perry@societyway.com AND anmol@societyway.com
- When emailing Anmol directly → cc Perry unless specifically requested otherwise
- When emailing Perry directly → no required cc

## Team Email Addresses (NON-NEGOTIABLE — NEVER GUESS)

- Perry: perry@societyway.com
- Anmol: anmol@societyway.com
- Lyn: lyn@societyway.com
- Ivy: ivy@societyway.com
- Zubair: zubair@societyway.com
- Domain is @societyway.com for ALL team members. NEVER use @elixserpeptides.com for team emails.
- @elixserpeptides.com is for CUSTOMER-FACING Resend transactional emails ONLY (partners@, orders@, hello@).
- Before sending ANY email: verify the recipient address is in this list. If not listed, ASK Perry. Do not guess.

## Compliance

- Elixser: RUO only. NEVER human consumption, dosing, or health claims.
- Check COMPLIANCE.md before ANY Elixser content

## Google Drive

- NEVER upload raw .md files — convert to PDF or Google Doc
- ALWAYS share after upload or links fail
- Use upload-and-share.sh or Python upload_file()

## FILE PROTECTION RULE (NON-NEGOTIABLE — March 30, 2026)

NEVER move, delete, or overwrite original files without creating a backup first.
When replacing files: COPY → DELETE old → UPLOAD new. Never move source files directly.
User-shared folders and original files are SACRED. Always preserve the source.

## Invoice & PDF Formatting (March 24, 2026)

- ALL invoices MUST be single page with aggressive compression
- This applies to ALL PDF deliverables unless explicitly multi-page content
- Happened 3x in one day — no exceptions
- Use Puppeteer with custom CSS to force single-page layout

## Society Digital Brand Guidelines (NON-NEGOTIABLE)

- Source of truth: [Brand Guidelines v1.0](https://docs.google.com/document/d/1UhFRHywPNF9BcqMdQU3HGUa8ODSAHjA8/edit) on Drive (Society Digital folder)
- Local reference: knowledge-base/society/BRAND-KB.md
- ALL Society Digital deliverables (invoices, proposals, decks, reports) MUST use these brand specs
- Colors: #0A0A0A (black), #F5F5F5 (off-white), #E8EEFF (accent glow ONLY). No other colors.
- Fonts: Syne (headings), DM Sans (body), DM Mono (labels). No exceptions.
- No images, icons, stock photos, or decorative graphics. Typography only.

## Notifications

- Complete: Upload to Drive → Telegram (1470176587) → Email if team involved
- Blocker: Telegram with what tried + what needed

## gog Account Rules (EVERY COMMAND)

- EVERY gog command MUST include --account. No exceptions.
- Gmail: `--account helix@societyway.com`
- Drive + Sheets: `--account helix8bot@gmail.com`

## Autonomy Protocol

- Try 3+ approaches before escalating
- Check --help + docs first
- Try all options, report what worked