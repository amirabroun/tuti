# tuti — agent knowledge

Personal Persian dictation app for Amir (single user, macOS app only — no web UI, no auth).
Speak → live ASR transcript → one LLM pass after stop → clipboard/history. Stage 3 mini
(voice commands) shipped 2026-11-09; stage 4 (final-only clean + live menu bar) 2026-11-10;
prompt mode 2026-11-13 (REPLACED 2026-11-15 by message mode — light summary +
smooth + sentence reorder, prompts/message.md; the agent-prompt mode and agent.md are gone; the «پیام» toggle removed
2026-11-21 — message is now the only mode) and (same day) the main window became a
3-tab sidebar (کلیپ‌بورد/حافظه/تنظیمات, no separate windows), auto-stop was removed
(manual stop only, both recorders), ⌥Space paste-back was removed (result = clipboard
only) and the memory tasks got AI-chosen «##» categories
plus an «امروز» group (the «چینش با AI» card was removed same day)
the shared ASR glossary (frequency-ordered keyword list in clean.md + message.md, built from
llm_calls.jsonl evidence) 2026-11-15; a stronger agent is the known future direction.

## Map

- `swift/` — SwiftUI app: `App.swift` (main window + sidebar tabs, cards, menu-bar dropdown), `TranscriptViewModel.swift`
  (state, socket, mic, timers, card delete/search), `SidecarManager.swift` (launches the
  server, owns the log), `HotkeyCenter.swift` (global ⌥Space),
  `CopyHud.swift` (the copied-feedback pop sound + floating HUD capsule),
  `Actions.swift` (voice-command executor: Reminders/search/open URL), `Paragraphs.swift`
  (deterministic final-text paragrapher), `Permissions.swift` (the settings tab: permission
  dots + the LLM config the server reports; asks everything on first launch),
  `MemoryView.swift` (the «حافظه» tab: read-only render of memory.md grouped into the
  AI-chosen «##» categories + an «امروز» group, the AI chat +
  the «افزودن به حافظه» recorder bar; the memory.md parser lives here
  too). xcodegen project from `project.yml`.
- `server.py` — Python sidecar (PEP-723, `uv run`): ASR over WebSocket. Protocol v1 = the
  docstring at the top. Runs mehdi-hf/nemotron-asr-streaming-farsi offline from local caches.
- `llm_clean.py` — LLM client, stdlib only; OpenAI + Anthropic dialects (Anthropic when
  "anthropic" is in the base URL; thinking disabled). `clean()`/`message()`/`intent()`/`memory()`/`chat()` return
  `(result, (in_tokens, out_tokens))` (chat returns `(reply, new_file_or_None, usage)`) and
  append every call to `llm_calls.jsonl`
  (kind: clean/message/intent/memory/chat). Since 2026-11-18: one retry on HTTP 429 (the shared Z.ai
  coding plan's short-lived limit — it clears in ~a minute; sleep = the API's Retry-After,
  capped 8 s, else 4 s), and FAILED calls are logged too: `out_text: null` + `error`
  (HTTP code + response body) + `ms`/`tries`, so rate limits stay debuggable afterwards.
  Since the 2026-11-20 audit: `_call` takes a per-call timeout — memory()/chat() use
  60 s (whole-file rewrites outgrow the 15 s default at ~30 out-tokens/s), clean/message/intent
  keep 15 s. The server's usage total is module-level (TOKENS + lock) — the menu bar shows
  true cumulative-since-start tokens, not the last session's.
  Since 2026-11-28 the provider is Cloudflare Workers AI: `.env` points at the
  OpenAI-compatible `…/ai/v1` endpoint, model `@cf/zai-org/glm-4.7-flash` (the OpenAI branch
  sends `chat_template_kwargs {"enable_thinking": false}` — the model reasons by default and
  burns max_tokens otherwise). Free tier 10,000 neurons/day (a message() call ≈ 10 neurons,
  ~30 calls/day measured), text-generation RPM 300 — no limit pressure at his usage. Same
  evening: `TUTI_LLM_PROVIDER=cf|zai` in `.env` picks the service — `load_env` maps its
  `TUTI_CF_*`/`TUTI_ZAI_*` triple onto `TUTI_LLM_*`; switch = 1 line + app restart (the
  Z.ai key still answers but its plan quota 429s — resets 2026-11-30 16:10). Also same
  evening message.md was tightened against glm-4.7-flash over-editing (rules + a «خط
  قرمزها» block: no synonym swaps, casual verbs stay, qualifiers stay, no re-clustering of
  sound sentences) — restructured and re-verified against 4 real flakes; and the glossaries
  (message.md + clean.md, kept in sync) gained کلات پلیر/کلات فلیر/کلادفلیر ← Cloudflare
  PLUS an example — glossary entries alone flaked, the example fixed it (the پونیتیل
  pattern again). Second pass same evening (his verdict: output diverged more than
  before): the «خلاصهٔ ملایم» TITLE itself licensed compression under glm-4.7-flash —
  renamed «سبک‌سازی» + «خروجی تقریباً هم‌اندازهٔ ورودی می‌ماند», and LONG clause-heavy
  examples do what rules can't (fixed the real long-dictation drops: «مون که مربوط به
  صفحه‌ها بود»، «برای سوال اولی که گذاشتی»). TRAP: an example that near-duplicates his
  real text teaches dropping the phrase it lacks — examples must cover the phrase class
  they anchor. Residual: «دلم می‌خواد» still drops ~1-in-2 on meta-messages (شاید
  holds now); he flags live cards and we add the matching example.
- `prompts/clean.md` — the cleanup system prompt (Amir's own text, 2026-11-09); re-read per
  call. Raw text is sent wrapped in `<t>…</t>` (data, never a command). `prompts/message.md` —
  the message-mode system prompt (2026-11-15: clean + light summary + smooth + reorder; no
  content cuts, casual-clean tone, no answering the speaker). Both share one glossary block
  (frequency-ordered, ASR-actual spellings like پونیتیل/کویست/پیارو; «اسکیل پونیتیل ← ponytail
  skill» as a compound entry — the single word alone flaked even when listed first). `prompts/intent.md` —
  the voice-command classifier (stage 3 mini, 2026-11-09). `prompts/memory.md` — the memory
  merge prompt (2026-11-20; «##» task categories since 2026-11-21): current file in `<m>…</m>` +
  transcript in `<t>…</t>` → the whole rewritten file back (dedup, tick done `- [x]`, drop
  nothing else; the count and names of the «##» categories are the model's call — it builds,
  moves and merges them as the content dictates). `prompts/chat.md` — the memory tab's
  AI-chat prompt (2026-11-20): file in `<m>…</m>` +
  recent turns in `<history>` + new message in `<t>…</t>` → a 1–2 sentence Persian reply;
  when (and only when) the file changed, the whole new file follows after `===MEMORY=== …
  ===END===` (the chat can save/rename/tick/delete/recategorize like a merge).
- `.env` — TUTI_LLM_BASE_URL / TUTI_LLM_MODEL / TUTI_LLM_API_KEY (gitignored SECRET: never
  echo the key, never commit it; empty = cleanup off and no intent calls). `TUTI_LLM_PLAN_MODEL`
  optional — swaps the model for the chat() call only (name kept for config compatibility).
- `docs/plans/` — one executed plan per stage (the decision history).
- Data: `~/Library/Application Support/tuti/history.jsonl` (entries carry a UUID since
  2026-11-09; pre-UUID lines match by ts+raw; `fallback`/`mode` fields since 2026-11-18 —
  pre-flag lines are detected as fallbacks by clean == raw), `~/Library/Application Support/tuti/llm_calls.jsonl`
  (per-call before/after + tokens; failures too since 2026-11-18), `~/Library/Application Support/tuti/memory_log.jsonl`
  (one JSONL event per memory interaction — record/chat: raw + AI answer + outcome +
  tokens; the usage-analysis record, 2026-11-20), `~/Documents/tuti-memory/memory.md`
  (the auto memory file, 2026-11-20 — HIS file, hand-editable; `.bak` next to it),
  `~/Library/Logs/tuti/server.log`.

## Build

    xcodegen generate                                  # only when files are added/renamed
    xcodebuild -project tuti.xcodeproj -scheme tuti -configuration Debug -derivedDataPath build build

Canonical app: `build/Build/Products/Debug/tuti.app` — the single copy on the machine.
`/Applications/tuti.app` is a SYMLINK to it (2026-11-14, `ln -s` + `lsregister -f`), so every
rebuild flows through and there is still one real bundle — a real copy would go stale on the
next rebuild. UNVERIFIED as of 2026-11-14: whether the symlink gives what Amir wanted from
/Applications (he did not name the missing capabilities; Launchpad/Spotlight/picker
visibility was never checked), and whether Launch at Login needs an off/on toggle to point
at the /Applications path (inferred, login-item code not read). If the symlink falls short,
the fallback is a real copy into /Applications after each build.

## Current behavior (2026-11-20)

- Record/Stop = button or Space. NO LLM call mid-recording: the raw transcript streams live
  (active card + menu bar); after stop the WHOLE transcript gets ONE LLM pass and the result
  replaces the card text. No style picker, no Re-clean, no History panel (removed
  2026-11-09 — cards ARE the history).
- Message mode (2026-11-15, replaced prompt mode 2026-11-13): THE ONLY MODE since
  2026-11-21 — the sticky «پیام» checkbox (status row) + menu-bar toggle were removed
  because it was effectively always on. Every recording's post-stop pass is
  `llm_clean.message()`
  (prompts/message.md: clean + light summary + smooth + reorder; keeps all facts, names and
  tech details, never answers the speaker); no verbatim clean exists for new recordings
  (card = message text, «خام» flip = raw ASR). The start frame always carries
  `"mode":"message"` (absent = clean, kept for the protocol) and the mode is fixed per
  recording; retryClean defaults pre-2026-11-18 cards to message. prompts/clean.md +
  `llm_clean.clean()` stay for nothing new — old history only. Benchmark notes:
  glm-4.5-air glossary recall is ~95% per call (one دیف occasionally
  stays Persian); proper-noun protection can fight the glossary, hence the explicit
  «واژه‌نامه مقدم است» line.
- Auto-stop REMOVED 2026-11-21 (he never used it): the whole silence-timer mechanism is
  gone — recordings end ONLY by Stop/Space/⌥Space (or the server's own idle timeout) in
  BOTH recorders (the timer used to serve the memory recorder too). No replacement.
- Finished text is paragraphed deterministically (a break every 3 sentence enders, no LLM).
- Main window (2026-11-21) = NavigationSplitView with a 3-item sidebar — کلیپ‌بورد (the
  card list) / حافظه / تنظیمات — switching IN PLACE; the old separate «حافظه»/Settings
  windows are gone (no new window opens). Menu bar items select the tab and bring the main
  window forward. The dictation tab keeps status, search, cards, errors, Record.
- Card list = one card per recording, click a card to copy. Launch loads the last
  50 history entries as cards. Finished cards: «خام» chip (bordered, waveform/wand icon) =
  flip to the raw ASR text, trash = delete card + history entry (no confirm, red on hover).
  Inline card edit REMOVED 2026-11-13 (never used). Search field filters cards by clean or
  raw text. Nothing is auto-deleted besides that; empty recordings drop their blank card.
  Fallback cards (the LLM pass failed) carry a «تلاش دوباره» chip (2026-11-18): one click
  re-runs the pass on that recording's raw text, in its recorded mode, via the server's
  `retry` message (`cleaned` reply updates the card AND its history line; clipboard never
  touched — card-click copies). No intent re-run on retry.
- Menu bar (app stays alive after the window closes; Quit lives there): icon alone shows the
  state — mic.fill + live word count while recording (brain + count while the memory
  window's recorder runs), wand.and.stars while the AI edits, waveform idle; dropdown adds
  the last ~60 chars heard while recording, status, record, last 5 cards
  (click = copy), cumulative token usage, Launch at Login.
- Global ⌥Space: record/stop from any app. The result goes to the clipboard (HUD + pop);
  there is NO paste-back — it was REMOVED 2026-11-21 (mis-pasted, and he never wanted it;
  the Accessibility permission died with it).
- Permissions asked together on the first launch (2026-11-10): the settings TAB opens once
  on first launch (2026-11-21: selects the tab instead of opening a window; mic prompt +
  Reminders automation probe fire right there), reopenable from the menu bar
  (Settings…). It also shows the LLM config actually loaded (model + URL from the server's
  one `config` message; the key never crosses the socket). The menu-bar dropdown shows
  `lastError` in red, so server/permission failures are visible without the window.
- Voice commands (stage 3 mini): after the final clean one small `intent` call classifies the
  transcript; a reminder/search/open-URL command shows a chip on the card, executed only on
  click. Plain dictation → none. Junk JSON is dropped silently.
- Memory (2026-11-20, REVISED twice same day — MANUAL-ONLY, then SPLIT): the auto intent
  gate (`{"action":"memory"}` in intent.md + the server's gate branch) lived a few hours
  and is REMOVED — he hit its unreliability and wants the trigger in his own hands.
  Capture = the «حافظه» tab's purple «افزودن به حافظه» bar (bottom): its OWN recorder,
  fully separate from the main cards/clipboard flow — a memory recording creates NO card,
  NO history line and never touches the clipboard (the transcript lives in the file
  and in llm_calls.jsonl kind "memory"); the main phase stays .ready and Record/⌥Space are
  disabled while it runs (one mic, mutual exclusion both ways). Start-frame mode `"memory"`:
  the server skips intent only, emits clean_state off first, then passes the transcript
  through `message()` (the shared glossary fixes ASR spellings; the cleaned text is never
  emitted, it only feeds the merge — a failed clean falls back to the raw text) and merges
  into `~/Documents/tuti-memory/memory.md` via `memory()` (same merge rules: `# کارها`
  checkboxes + `# حقایق`, tick done `- [x]`, .bak). `memory_saved` carries the outcome
  (plain / `unchanged` / `failed`) shown as a state line in the bar («حفظ شد»/«تغییری
  نکرد» linger ~4 s then clear). failed STICKS and carries a «تلاش دوباره» button: the
  app kept the raw text and re-runs pass+merge via the server's `memory_retry` message
  (same `memory_saved` outcome; session-scope only — an app relaunch loses it, the raw
  survives in memory_log.jsonl). Plain dictation never touches memory.
  Old history lines with memory:true still show the card chip on relaunch. Every memory
  interaction (record/chat) lands as one JSONL event — raw + AI answer + outcome +
  tokens — in memory_log.jsonl (see Data), the later processing record; the window's
  title row has a button to open it.
- Memory viewer + chat (2026-11-20; a TAB of the main window since 2026-11-21,
  no separate window): menu bar or the sidebar opens
  the «حافظه» tab — memory.md rendered read-only, tasks grouped under the AI-chosen
  «##» categories in file order with an «امروز» group on top (open tasks due today or
  overdue, across categories; a file with no headings yet renders as the old flat list
  until the first merge sorts it), done = struck + green
  tick, past-date open task = orange date, refresh button, «باز کردن فایل» (the
  hand-edit path). «گفت‌وگو با AI» card: a small thread over the memory file — text input →
  `memory_chat` (recent turns ride along) → one `chat()` call → `memory_chat_result`; the
  model answers in a sentence or two and may rewrite the file
  (save/rename/tick/delete/recategorize,
  same lock + .bak path as a merge; `changed:true` → the list reloads live). The «چینش با
  AI» card REMOVED 2026-11-21 («به درد نمی‌خوره») — plan(), prompts/plan.md, the
  `memory_plan`/`memory_plan_result` protocol messages and the "plan" kind in the logs are
  all gone; ordering questions go through the chat instead. The app watches the memory
  folder, so
  merges land in the panel/menu bar live. Menu bar adds the next 3 open tasks (soonest
  first, click = the tab) + «حافظه…» + the file item; the icon shows brain + word
  count while the memory recorder runs. The bare-Space monitor requires the MAIN window to
  be key AND the clipboard tab to be selected (2026-11-21: tabs live in that same window,
  so tab checking replaced the old separate-window guard).
- LLM/API failure (after the one 429 retry) → the raw text becomes the result (clean_all then carries `"fallback":true`);
  the recording is unaffected. The clipboard is written exactly once per recording (at finish),
  never mid-recording.
- Copied feedback (2026-11-14): at that one clipboard write a soft Pop plays and a floating
  click-through HUD capsule shows top-center (fades in, gone at ~3 s): «کپی شد» + ~60-char
  snippet of the final text; orange «LLM خطا — متن خام کپی شد» when the server flagged
  fallback. Never fires on card-click copies — that copy is his own action.

## Gotchas

- Amir's Z.ai key speaks the Anthropic protocol ONLY (`https://api.z.ai/api/anthropic` +
  `/v1/messages`); the OpenAI dialect returns 403. Model was glm-4.5-air. Replaced
  2026-11-28 by Workers AI glm-4.7-flash (see llm_clean.py in Map) — he ended the Z.ai
  usage; the key stays in `.env` under `TUTI_ZAI_*` (flip `TUTI_LLM_PROVIDER` to go back,
  but its plan quota may 429).
- The ASR tokenizer has no Latin letters: English words come out Persian-ized — the prompt
  turns them back (دیپلوی → deploy); settled loanwords (فایل، سرور) stay Persian.
- TextIteratorStreamer holds the last word until the next one — already handled in server.py.
- Every recording terminates in exactly one of `clean_all` / `clean_state off` / `error`;
  the main flow holds `.finalizing` (Record disabled) until it — up to the 15 s LLM
  timeout — so a restart can never land mid-clean on the wrong card. Pinned by
  test_final_clean.py. Memory-mode recordings resolve the same trio without a card: the
  bar shows «در حال ذخیره…» until `memory_saved` (or failed) lands.
- The mid-speech cut system (stage 2, incl. locked-clean context chaining) was REMOVED
  2026-11-10: cuts landed mid-word, every pause overwrote the clipboard, and the 3 s/4 s
  cut–stop coupling ended recordings on thinking pauses. `clean()`'s context param stays
  (test_clean.py --context) but the server never sends it.
- Reminders needs the Apple Events permission.
- Automation TCC (Reminders) has NO read API — the panel's granted dot is a UserDefaults flag;
  revoked in Settings it stays stale-green until re-probed. The probe (`get name`) briefly
  wakes Reminders; tuti quits it again if it woke it.
- The app is signed with the self-signed `tuti-dev` identity (login keychain, since
  2026-11-10; `CODE_SIGN_IDENTITY` in project.yml). Its designated requirement anchors on the
  cert leaf, so TCC grants (Accessibility/mic/automation) SURVIVE rebuilds. The earlier
  ad-hoc builds reset TCC per rebuild — that was the "I ticked it but the panel stays red"
  bug: the tick pointed at a dead binary's cdhash. If tuti-dev is ever missing from the
  keychain, rebuild it (openssl key+cert CN=tuti-dev with codeSigning EKU → legacy PKCS12 →
  `security import -T /usr/bin/codesign` → `security add-trusted-cert -p codeSign`).
- His system SOCKS proxy (VPN/Clash on) breaks `uv run test_ws_client.py`/`test_final_clean.py`
  (websockets tries python-socks): run them with `WS_PROXY= WSS_PROXY= HTTP_PROXY= HTTPS_PROXY=
  ALL_PROXY= all_proxy=`.
- macOS has NO Persian TTS voice (checked 2026-11-09) — read-back was skipped for that reason.
- Swift: `FileHandle.write(contentsOf:)`, not `(contents:)`. Carbon keycodes in
  HotkeyCenter are raw ints (49=Space) — kVK_* names don't resolve in this target.
- Space (Record) is a local key monitor in TranscriptViewModel, NOT a button
  keyboardShortcut: a bare-Space SwiftUI shortcut also fires while a TextField has focus
  (the search field would toggle the mic mid-typing).
- The intent call appends «تاریخ امروز» to prompts/intent.md per call — the model has no
  clock; without it «فردا» cannot become an ISO date.
- The ASR model loads fp16 on MPS (`dtype=torch.float16` in server.py main): ~3.5 GB → ~1.6 GB
  footprint. If recognition ever degrades, that is the line to drop.
- The server refuses any Origin header — browsers blocked on purpose (personal app).
- Test servers: port 8766 only (`pkill -f "server.py --port 8766"`); NEVER kill his app/server
  on 8765. Launch the built app only if `pgrep -f tuti.app/Contents/MacOS/tuti` is empty.

## Working rules (Amir's)

- Reply in Persian, caveman mode. He tests mic/UI himself; light inline verification only.
- Nothing is committed or pushed without a fresh explicit ask. Merge is delegable here
  (rescoped 2026-11-13; Sanjeman's never-merge doesn't apply to personal GitHub repos):
  an explicit ask like «pr اجرا کن و بعد merge کن» (PR #4) = create + merge (--merge) +
  delete branch. No merge without that ask.
- New work streams: propose the approach first, he picks, then execute.
- A stronger stage 3 (transcript → stronger LLM → tools) is the known direction — wait for
  his ask. Export/stats ("جانبی") rejected 2026-11-09; don't re-propose.
