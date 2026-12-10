# Tech: PQCReady

## Platform

- **OutSystems Developer Cloud (ODC)** — low-code platform, built entirely through the **Mentor**
  agentic builder inside ODC Studio. No Service Studio / OutSystems 11 (O11) involvement, and no
  hand-written source files live in this repo for the app itself — the app's "source" is the ODC
  model, reached only through Mentor prompts and the OutSystems MCP server.
- **Tenant:** `personal-pyocvwmt.outsystems.dev`
- **Portfolio:** `Portfolio` (key `4f5f3680-ebd8-4bea-800a-d8450eff2994`)
- **Development environment:** key `53cc5cc6-d078-426e-910d-061fcca003bb`,
  domain `personal-pyocvwmt-dev.outsystems.app`. This is the only environment in the tenant today
  — there is no QA/Production stage yet.
- **App:** `PQCReady`, Web Application, asset key `ce280fa2-144b-43ca-a206-92d23ea4e677`.
- **Runtime URL:** `https://personal-pyocvwmt-dev.outsystems.app/PQCReady`

## How changes get made

- Changes go through **Mentor**, one unit of work per turn (one screen, one data-model change, or
  one scoped amendment), never a batch of unrelated changes in one prompt.
- Publishing is explicit and separate from building: never publish in the same turn that
  built/edited something — confirm with the user first, every time.
- One Mentor session per logical task; a fresh session for each later unrelated amendment.
- This workspace drives Mentor via the **OutSystems MCP server** (`outsystems`, configured in
  `~/.kiro/settings/mcp.json` as an HTTP MCP server at
  `https://personal-pyocvwmt.outsystems.dev/mcp`), using tools such as `app_info`, `context_*`,
  `app_refs`, `app_revisions`, and `env_apps` to inspect the model, plus Mentor-driving tools to
  build and publish.

## AI integration

- **AI model connection:** `TrialClaudeHaiku4_5` — an existing tenant asset, used **only** for
  document PQC analysis (`AnalyzeDocumentForPQC` server action). Not used for any other feature,
  and not something this app owns (it is a referenced/declared dependency, not created by this
  app).
- The AI call is prompt-constrained to the app's own static-entity label vocabulary
  (EncryptionAlgorithm, DigitalSignAlgorithm, KeyExchangeMethod, CertificateDetail, CryptoLibrary,
  ComplianceRequirement) so its output can only ever be one of these controlled values — never
  free text written back to the data model.

## Data model implementation

- **Entities:** `System` (the scan record) and `Comment`, with a cascade delete from `System` to
  `Comment`.
- **Static entities (enums):** ScanStatus, ScanCategory, Criticality, Exposure,
  EncryptionAlgorithm, DigitalSignAlgorithm, KeyExchangeMethod, CertificateDetail, CryptoLibrary,
  ComplianceRequirement, PQCScanResult, ScanSourceType — 12 in total, all controlled lists, no
  free-text equivalents for these fields.
- Foreign keys from `System` to the static entities and to the built-in `User` entity (CreatedById)
  are OutSystems Identifier attributes, not hand-rolled text fields.
- **Structures (non-persisted):** `PQCAnalysisFindings` (the AI's structured findings),
  `SystemSeed` / `CommentSeed` (bootstrap data shape), `DocTextRow` (extracted document text,
  30,000-char Text field — the bound on how much of an uploaded document is read).
- Sample data is seeded by a `BootstrapTimer` → `BootstrapData` → `BootstrapSystem` /
  `BootstrapComment` chain that runs once on publish and checks emptiness at runtime (not design
  time), so later publishes don't duplicate rows.

## UI

- Built entirely from **OutSystems UI blocks** (Tag, Card, Chart, Counter, Upload, etc.) — no bare
  HTML layouts, per the steering guardrail for this app.
- Two UI flows: `Common` (the template's built-in auth screens — Login, ChangePassword,
  UserProfile, InvalidPermissions, RecoverPasswordRequest/Reset) and `MainFlow` (the four business
  screens: Scan Queue, Scan Details, Submit Scan, Dashboard).
- The Dashboard's category breakdown uses **OutSystems Charts** (donut, after a donut→bar→donut
  revision history — chart type is a presentation choice, not a requirement).
- A shared `Menu` navigation block appears on all four business screens.

## Dependencies (from `app_refs` / `context_connections`)

| Producer | Kind | Notes |
|---|---|---|
| `(System)` | Platform module | Indexed reference only (entities) |
| `OutSystemsUI` | Platform library | UI blocks |
| `OutSystemsCharts` | Platform library | Dashboard chart |
| `OutSystemsMaps` | Platform library | Indexed reference only — not used by any current screen |
| `TrialClaudeHaiku4_5` | AI model connection | Declared; document analysis only |

No user-authored libraries are referenced — PQCReady is a single, self-contained web app with no
external library dependencies of its own.

## Known technical constraints (see `pqc-ready.md` and `product.md` for the full, non-negotiable list)

- No code repository cloning or static analysis engine exists on this platform — `GitRepositoryPath`
  is metadata only.
- No document-to-text conversion library is installed — only plain-text-compatible extensions
  (`.txt .md .csv .json .xml .yaml .yml .log .html`) get automatic analysis; binaries are stored,
  not read.
- Text extraction is single-byte, so non-Latin-script text may not extract cleanly.
- A platform `LogMessage` reference used by the bootstrap actions broke and was not re-wired —
  bootstrap success is verified by inspecting data, not logs.

## Tooling used to inspect/document this app

- **`outsystems-app-architecture`** skill (Beta) — generates an interactive HTML graph of the
  app's screens, actions, entities, roles, and dependencies. Cached locally under
  `~/.cache/outsystems-skills/outsystems-app-architecture/<app-key>/`; last generated output in
  this workspace: `pqcready-architecture.html`.
