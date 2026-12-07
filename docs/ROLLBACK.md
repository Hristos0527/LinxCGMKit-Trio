# Rollback — visszaállítás éles változtatások után

Minden **éles hatású** agent munka dokumentálja a visszagörgetést az agent logban és itt, workstream szerint.

## Általános elvek

| Típus | Visszagörgetés |
|-------|----------------|
| **Git / kód** | `git revert <merge-commit-sha>` → új PR → deploy |
| **Cloudflare Worker** | Előző verzió: merge revert, vagy `wrangler.toml` env vissza + deploy |
| **Shopify theme** | `git revert` + `shopify theme push` duplicate theme-en először |
| **Shopify Admin API** | `backups/*.json` + `scripts/rollback_*.py` |
| **KV / runtime toggle** | Admin UI vagy dokumentált API — agent log „Before” szekció |

**Backup helyek:** `backups/`, `docs/backups/<type>/` (workstream szerint).

---

## glux-garancia (Cloudflare Worker)

**Deploy:** `integrations/glux-ai-brain/branches/glux-garancia/worker`

```bash
cd integrations/glux-ai-brain/branches/glux-garancia/worker
git revert <bad-merge-sha>   # vagy checkout előző build-info
npm run deploy
```

| Változtatás | Rollback |
|-------------|----------|
| Fotó AI modell (OpenAI ↔ Gemma) | `wrangler.toml`: `GARANCIA_VISION_MODEL`, `GARANCIA_TEXT_MODEL` → deploy |
| Auto-kredit runtime | Admin → Auto-kredit kapcsoló (`CONFIG:auto_mode`) |
| Auto-kredit delay / idősáv (2026-08-18) | Admin → késleltetés `0` + idősáv `0–24` (azonnali mód), vagy Auto-kredit KI; vagy `git revert <merge-sha>` → `npm run smoke && npm run deploy` |
| Admin closed-claims preload (2026-08-18) | `git revert 8c33de02` → `cd integrations/glux-ai-brain/branches/glux-garancia/worker && npm run smoke && npm run deploy` |
| Board card opens exact claim (2026-08-18) | `git revert <merge-sha>` → Pages + `npm run smoke && npm run deploy` in garancia worker |
| listClaimed KV pagination (2026-11-06) | `git revert <merge-sha>` → `deploy-workers.yml` `worker: glux-garancia` (ref `master`), or `cd integrations/glux-ai-brain/branches/glux-garancia/worker && npm run deploy` |
| CLAIMINDEX admin KV 429 fix (2026-11-09) | `git revert <merge-sha>` → `deploy-workers.yml` `worker: glux-garancia` (ref `master`). Optional: delete KV keys `CLAIMINDEX` + `CLAIMINDEXBUILD` if a partial rebuild is stuck. |
| Wolt vásárlási csatorna (2026-11-30) | `git revert 4cd889c2bfd8a6e6cb5cc2fa0e39b20fc1e7bcb0` → `deploy-workers.yml` `worker: glux-garancia` (ref `master`). A bolt a `/index.html?embed=1` átirányítást követi, témát nem kell visszapublikálni. |

**Smoke deploy előtt:** `npm run smoke`

---

## glux-brain / glux-chat / glux-email

**Deploy:** lásd [`AGENT_OPERATIONS.md`](./AGENT_OPERATIONS.md)

Rollback: `git revert` + `npx wrangler deploy` az adott worker könyvtárban.

| Deploy (2026-08-12) | Rollback |
|---------------------|----------|
| glux-chat personality/routing #975 (`244230d1`) — version `51cee98b` | `git revert 244230d1` → `cd integrations/glux-ai-brain/branches/glux-chat/worker && npx wrangler deploy` |
| glux-chat order correction (`6cac546c`) — version `edff7c39` | `git revert 6cac546c` → `cd integrations/glux-ai-brain/branches/glux-chat/worker && npx wrangler deploy` |
| glux-ai-admin SPA + greeting #975 — version `60af416f` | same revert → `cd integrations/glux-ai-brain/branches/glux-ai-admin/worker && npx wrangler deploy` |
| glux-garancia internal shopify #975 — version `28d44f31` | same revert → `cd integrations/glux-ai-brain/branches/glux-garancia/worker && npm run deploy` |

### GluX AI Agent V3 (staging only — 2026-08-13)

Production `glux-chat` is **not** on V3 (`GLUX_AGENT_VERSION` unset).

| Service | Rollback |
|---------|----------|
| `glux-chat-agent-v3-test` | Redeploy previous worker version from Cloudflare dashboard, or `git revert` V3 commit → `cd integrations/glux-ai-brain/branches/glux-chat/worker && npx wrangler deploy --config wrangler.agent-v3-test.toml` |
| `glux-ai-admin` (V3 routing + debug UI) | `git revert` admin commit → `cd integrations/glux-ai-brain/branches/glux-ai-admin/worker && npx wrangler deploy` |
| `glux-garancia` (internal agent routes) | `git revert` garancia commit → `cd integrations/glux-ai-brain/branches/glux-garancia/worker && npm run deploy` |
| `glux-pdf-extract` (per-page PDF) | Redeploy previous version → `cd integrations/glux-ai-brain/branches/glux-pdf-extract/worker && npx wrangler deploy` |
| Admin test → V3 | Unset `GLUX_AGENT_V3_TEST_CHAT_URL` on `glux-ai-admin` (falls back to V2 test URL) |
| D1 `page_number` migration | `0007_knowledge_page_number.sql` is additive; rollback = ignore column (re-index docs after revert) |

### V3 smooth-chat pipeline (2026-08-14)

Pre-release Worker versions:

| Service | Previous version |
|---------|------------------|
| `glux-chat` | `0ab53197-0ffc-4f81-a46b-7b03aa89e589` |
| `glux-chat-agent-v3-test` | `df8c5bba-98c9-4394-ad93-6507ed48f5e8` |
| `glux-garancia` | `f8b65e8f-8409-4740-9150-216ca5e6f4ba` |
| `glux-ai-admin` | `b9c104eb-648d-47ed-9e14-f78fca76734f` |

Use `wrangler rollback <version>` in the matching worker directory; for V3 staging add `--config wrangler.agent-v3-test.toml`. The additive `glux-chat-knowledge` Vectorize index may remain after rollback and can be rebuilt from Dashboard knowledge. Do not delete the index during an incident rollback.

| glux-chat semantic index best-effort delete (`84ee212d`) — version from deploy gate `0ad09f5e` | `git revert 84ee212d` → redeploy glux-chat + glux-ai-admin |
| glux-chat fatigue/credit routing (`528de774`) — `fe6dd21e` / v3-test `36433968` | `git revert 528de774` → redeploy glux-chat + `wrangler.agent-v3-test.toml` |

Detailed validation and commands: [`agent-log/glux-ai/20260814T103701Z-smooth-chat-v3.md`](./agent-log/glux-ai/20260814T103701Z-smooth-chat-v3.md).

### V3 target architecture flag (`GLUX_V3_ARCH_ENABLED`) — **production is on** (updated 2026-08-18)

Korábban ez a szakasz „staging only"-t írt. **Ez elavult:** `wrangler.toml` (production `glux-chat`) is `GLUX_V3_ARCH_ENABLED = "1"` értéken áll, tehát az arch path éles forgalmat szolgál ki. A rollback célpont a legacy V3 runner, nem a V1 smooth-chat.

| Action | Command / setting |
|--------|-------------------|
| **Disable arch on staging** | `wrangler.agent-v3-test.toml` → `GLUX_V3_ARCH_ENABLED = "0"` → `cd integrations/glux-ai-brain/branches/glux-chat/worker && npm run deploy:agent-v3-test` |
| **Disable arch on production** | `wrangler.toml` → `GLUX_V3_ARCH_ENABLED = "0"` → `npm run deploy` (a `GLUX_AGENT_VERSION = "v3"` marad; ez a legacy V3 runnert választja) |
| **Redeploy previous Worker** | `npx wrangler rollback <version> [--config wrangler.agent-v3-test.toml]` |
| **Acceptance re-check** | `node scripts/glux-ai/run-glux-acceptance-tests.mjs` (static 44/44 routing) |

### V3.2 pipeline flag (`GLUX_V3_2_ENABLED`) — opt-in (2026-08-18)

A V3.2 az arch path tetejére épül, és alapértelmezetten **ki van kapcsolva**. Terv: [`glux-ai/V3_2_PLAN.md`](./glux-ai/V3_2_PLAN.md).

| Action | Command / setting |
|--------|-------------------|
| **Disable V3.2 (teljes visszaállás V3.1-re)** | `GLUX_V3_2_ENABLED = "0"` vagy a változó törlése → deploy. Nincs adatmigráció, nincs egyéb teendő. |
| **Egy tenant kivétele** | tenant config `features.v32 = false` → publish. A globális kapcsoló a külső kapu: ha az „0", a tenant beállítás nem tudja bekapcsolni. |
| **Verzió ellenőrzése** | A válasz `build.agentVersion` mezője `v3.1` vagy `v3.2`; a trace `orchestratorTrace.pipelineVersion` ugyanezt mutatja. |

Staging saját Vectorize indexet kapott (`glux-chat-agent-v3-knowledge`), hogy a V3.2 kísérletek ne írjanak a produkciós vektorokba. Az indexet a `scripts/deploy-worker.mjs` hozza létre az első staging deploynál; utána a tudásbázist újra kell publikálni, hogy a szemantikus keresés visszaálljon (addig lexikálisra esik vissza, hibaüzenet nélkül).

### Retrieval observability (F5) — nincs flag mögött (2026-08-18)

Az F5 szándékosan **nem** a `GLUX_V3_2_ENABLED` mögött van: ez a mérőműszer, amivel a V3.1 és a V3.2 összehasonlítható, tehát mindkét úton jelentenie kell. Csak diagnosztikai mezőket ad hozzá — az ágens bemenete, eszközválasztása és válaszszövege változatlan.

| Action | Command / setting |
|--------|-------------------|
| **Teljes visszaállás** | `git revert 432f46bd` → `npm run deploy` a `glux-ai-admin` és a `glux-chat` workerben. Nincs séma-, KV- vagy Vectorize-írás, csak redeploy. |
| **Csak a chat worker visszaállítása** | Biztonságos: a `/admin/v1/retrieval-health` továbbra is működik, `corpus.pressure.state` `unknown` lesz, a turn panelen pedig nem lesz `topScores`. |
| **Élő ellenőrzés** | `GET /admin/v1/retrieval-health` → `state`, `missingCount`, `indexLagMs`, `corpus.pressure`. |

### GYIK retrieval recall (F3 / PR-2a) — kapuzott (2026-08-18)

A GYIK chunkok mostantól `documentId`-t is hordoznak, de ezt **csak a V3.2 út használja fel**. Flag nélkül a `documentKey` pontosan a korábbi kulcsot állítja elő, tehát az újrapublikálás önmagában nem mozdítja a produkciós találatokat.

| Action | Command / setting |
|--------|-------------------|
| **Gyors mitigáció (ha a V3.2 be van kapcsolva és romlik a recall)** | `GLUX_V3_2_ENABLED = "0"` → `glux-chat` deploy. Újrapublikálás **nem** kell: a mező flag nélkül inaktív. |
| **Teljes visszaállás** | `git revert 84db004a` → `npm run deploy` a `glux-ai-admin` és a `glux-chat` workerben. |
| **Séma** | `0019_faqs_priority.sql` csak hozzáad egy oszlopot alapértelmezett értékkel, a régi worker is elfut az új sémán. Down-migráció nincs és nem is kell. |
| **Élő ellenőrzés** | `GET /admin/v1/retrieval-health` → `state: ready`, `missingCount: 0`. Újrapublikálás után az index ~60 s alatt épül újra. |

### Admin auth — `ALLOW_DEV_AUTH` (2026-08-18)

A korábbi `workers_preview` mód a hosztnév `.workers.dev` végződésére engedett be token nélkül. Mivel a `glux-ai-admin` egyetlen éles hosztneve `glux-ai-admin.gluxshop.workers.dev`, ez minden `/admin/v1/*` végpontot nyilvánosan olvashatóvá és írhatóvá tett. A mód megszűnt.

| Action | Command / setting |
|--------|-------------------|
| **Belépés a dashboardra** | Egyszer megnyitni: `https://glux-ai-admin.gluxshop.workers.dev/admin/login?key=<KEY>` → HttpOnly cookie-t állít és átirányít a `/`-re. Utána a kulcs nem kell újra. |
| **Kulcs cseréje / kompromittálódás** | `wrangler secret put ADMIN_DEV_AUTH_KEY` új értékkel → deploy. A régi cookie-k azonnal érvénytelenek. |
| **Teljes zárás (cél állapot)** | `ALLOW_DEV_AUTH = "0"` → deploy. **Csak akkor**, ha az App Bridge be van kötve, különben a dashboard elérhetetlen (a `window.shopify` ma nem létezik, így a SPA nem küld JWT-t). |
| **Vészhelyzeti visszaállás** | `git revert <merge-sha>` → deploy. Ez visszahozza a nyilvános hozzáférést, ezért csak végszükség esetén. |

A kulcs helye lokálisan: `artifacts/admin-auth/ADMIN_DEV_AUTH_KEY.txt` (gitignored). A secret soha nem kerül a `wrangler.toml`-ba — a smoke check ezt ellenőrzi.

---

## metabox-shopify (`glux-metabox` Worker)

**Deploy:** `cd scripts/metabox_shopify && npm run deploy`  
**Pre-deploy gate (CI):** `npm test` in `scripts/metabox_shopify` — a red test blocks the deploy  
**Worker URL:** https://glux-metabox.gluxshop.workers.dev

| Change | Merge | Deploy version | Rollback |
|--------|-------|----------------|----------|
| Állítható restock és refund (2026-12-07) | `a846265e` (PR #2922) | run [47825777017](https://github.com/Hristos0527/linx-presentation-site/actions/runs/47825777017) | `git revert a846265e1ad25a811343cb337b03f18ef7180d85` → `deploy-workers.yml` `worker: glux-metabox` (ref `master`). The button goes back to a fixed refund attempt that closes the case even when Shopify rejects it. Already-created Shopify refunds stay. |
| Process panel uses Barry order_id (2026-11-20) | see agent log | deploy-workers.yml on master | `git revert <merge>` → `deploy-workers.yml` `worker: glux-metabox` (ref `master`). The panel goes back to the reception-date list and prints `barry_http_409` for a duplicate. Stored `barryParcelId` values stay in KV and are unused by the old code. |
| Gmail via task-board binding (2026-11-09) | `1e37dbed` (PR #2482) | `0ea278ab-d459-4bef-b596-423a2b2fea72` (run 42637837416) | `git revert 1e37dbed` → `deploy-workers.yml` `worker: glux-metabox` (ref `master`). Removes `TASK_BOARD_SERVICE` binding; Gmail panel falls back to unconfigured / direct secrets. |
| Visszáru case panel UI (2026-11-09) | `053df105` (PR #2477) | `2a90a13c-3599-4654-9e0d-d5b76673210a` (run 42634310490) | `git revert 053df105` → `deploy-workers.yml` `worker: glux-metabox` (ref `master`). |
| Visszáru lista szélesség (2026-11-09) | `45b96fb8` (PR #2472) | `a6f5dce0-baae-4a5c-824a-3cda08438365` (run 42632600350) | `git revert 45b96fb8` → `deploy-workers.yml` `worker: glux-metabox` (ref `master`). |
| Visszáru case panel (2026-11-09) | `f3457ab5` (PR #2470) | `98b74e19-8d2f-4701-a2b9-cc5a5da91867` (run 42630607998) | `git revert f3457ab5` → `deploy-workers.yml` `worker: glux-metabox` (ref `master`). KV return alerts keep outcome fields; old UI ignores them. |
| external_comment: byte-based limit, cap 40 chars (2026-09-01) | `9e9e9bcc` | run `33511793385` | `git revert 9e9e9bcc` → deploy. Reverting restores the character-based cut, which Barry rejects for accented notes — prefer changing `BARRY_EXTERNAL_COMMENT_MAX_CHARS` instead |
| /health redaction + orders/cancelled handling + timeout retry + CI trigger (2026-09-01) | `e7c01375`, test fix `6df8de9a`, scope revert `ed293b60` | CI runs `33500459743`, `33501483988` | `git revert` the merge → deploy. Reverting restores the catalogue leak on the public `/health`, so prefer a forward fix |

> **Do not put a `customer` selection back into `ORDER_FIELDS`.** It needs the `read_customers`
> scope, which this app does not hold, and Shopify fails the *entire* order query with
> `ACCESS_DENIED` rather than dropping the field — every push and sync stops. This happened on
> 2026-09-01 and was reverted in `ed293b60`; a test in `test/barry-payload-rules.test.mjs`
> guards it now.
| Barry DELIVERED → Shopify fulfillment event (2026-08-31) | `b29a057` (#1371) | `6514b81a` | Redeploy pre-`b29a057` worker, or `git revert b29a057` → deploy |
| Kontroll partial fulfill fix (2026-08-26) | `cebd48e` (#1315) | `c6a441a2` | Redeploy pre-`cebd48e` worker, or revert merge → deploy |
| Kontroll companion fulfillment sync (2026-08-26) | `13dce9b5` (#1314) | prior to partial fix | Revert `shopifyFulfillment.mjs` + `statusSync.mjs` from that PR → deploy |

**Runtime KV (`statusSync`):**

| Setting | Rollback |
|---------|----------|
| `statusSync.enabled: false` | Stops cron writes; manual `status-apply` still works with API key |
| `statusSync.previewOnly: true` | Cron dry-run only; order-page Sync still writes when invoked |

**Delivered backfill (Shopify fulfillment events):**

```bash
# Direct (no METABOX_API_KEY): glux-brain + Shopify Admin API
node scripts/metabox_shopify/scripts/backfill-delivered-events.mjs --since=2026-08-17 --dry-run
node scripts/metabox_shopify/scripts/backfill-delivered-events.mjs --since=2026-08-17

# Worker API (requires METABOX_API_KEY)
METABOX_API_KEY=... node scripts/metabox_shopify/scripts/backfill-delivered-events.mjs --mode=worker --since=2026-08-17
```

Undo mistaken DELIVERED events: no bulk undo API — case-by-case in Shopify Admin or support.

Agent logs: `docs/agent-log/metabox-shopify/20260831T063600Z-delivered-status-sync.md`, `20260826T102700Z-kontroll-partial-fix.md`.

---

## Shopify theme

1. Duplicate theme preview
2. `git revert` a theme commitra
3. `shopify theme push` — csak jóváhagyás után live theme-re

---

## Shopify app / extension deploy (GluX AI storefront widget)

**Deploy:** `apps/glux-ai/` (`shopify.app.toml` helyben, gitignored — lásd `docs/glux-ai/STOREFRONT_LAUNCH.md`)

A widget bekapcsolása/kikapcsolása egy Theme Editor **app embed** kapcsoló, nem kódváltoztatás — nincs hozzá redeploy.

| Változtatás | Rollback |
|-------------|----------|
| GluX AI app embed bekapcsolva (draft vagy live témán) | Theme Editor → App embeds → **GluX AI** ki, Save. Azonnali, redeploy nélkül. |
| A korábbi chat widget letiltva a GLUX 2.0-n (élő átállás) | Theme Editor → App embeds → a **korábbi chat widget** vissza be, **GluX AI** ki, Save. Azonnali. |
| `mm4h0g-rh.myshopify.com` tenant config publikálva a `glux-chat` KV-ba (`tenant:mm4h0g-rh.myshopify.com:live`) | `glux-ai-admin` dashboard → Publish oldal → **Rollback** gomb (`POST /admin/v1/publish/rollback`, visszaállítja a draftot az előző live-ra) — ez nem törli a már kiküldött KV bejegyzést, ahhoz újra publikálni kell a korábbi draftot |
| `shopify app deploy` (extension config új verziója a Partner Dashboardon) | Partner Dashboard-on egy korábbi extension-verzió visszaállítása, vagy `git revert` + `shopify app deploy` újra a régi `shopify.app.toml`/extension tartalommal |
| App telepítve a boltra | Shopify admin → Apps → GluX AI → Uninstall (nem szükséges vészhelyzeti rollbacknek — az embed kikapcsolása elég) |

Részletes lépésenkénti runbook és scope-ellenőrzés: [`glux-ai/STOREFRONT_LAUNCH.md`](./glux-ai/STOREFRONT_LAUNCH.md).

---

## glux-emag (Cloudflare Worker)

Új worker, 2026-09-03-tól. **Nem ír sehova**: `pushEnabled` alapból `false`, a `/api/status`
kimondja, hogy `pushImplemented: false`, és teszt bukik, ha a `worker.mjs` bármilyen mutációt
elér. Vagyis egy elrontott verzió itt nem tud kárt tenni Shopify-on vagy Barryn — a rollback
csak a felület visszaállítása.

```bash
# mit lehet visszaállítani
npx wrangler deployments list --name glux-emag
npx wrangler rollback --name glux-emag --version-id <ID>
```

Ami a workerben van, és **nincs** a repóban (rollback nem hozza vissza, és nem is rontja el):

| titok | mire kell |
|---|---|
| `SHOPIFY_CLIENT_SECRET` | a session token ellenőrzése; enélkül minden `/api` 401 |
| `EMAG_USER`, `EMAG_PASS` | az eMAG olvasás (`order/count`, `order/read`) |
| `GLUX_INTERNAL_SERVICE_TOKEN` | a `/api/internal/emag/*` csak-olvasó diagnosztika. Ha nincs beállítva, ezek az útvonalak **zárva** vannak, nem nyitva |

KV: `EMAG_CONFIG = eb38fe3a50c648a1b07e81e5c5a9e266`. A `shopify:admin_token` kulcs 5 perces
gyorsítótár, bármikor törölhető — a következő hívás újat kér:

```bash
npx wrangler kv key delete --namespace-id eb38fe3a50c648a1b07e81e5c5a9e266 "shopify:admin_token"
```

A beolvasott export (`import:current`) vásárlói adatot tartalmaz, és a felületről egy
kattintással törölhető (Rendelések → Beolvasott adat törlése).

## glux-whatsapp (Cloudflare Worker)

Új worker, 2026-10-05-től: a GluX chatbot WhatsAppon (`workers/glux-whatsapp`, lásd a README-t).
A glux-chat fájljaihoz nem nyúl, csak service bindingen hívja a `/chat`-et — a webes chatet
semmilyen állapota nem érinti.

**Leállítás rollback nélkül:** `https://glux-whatsapp.gluxshop.workers.dev/admin` → 3. Működés →
kapcsoló ki (azonnali, deploy nélkül). Vészfék deploy-jal: `wrangler.toml` →
`WHATSAPP_AUTOREPLY = "0"`.

```bash
npx wrangler deployments list --name glux-whatsapp
npx wrangler rollback --name glux-whatsapp --version-id <ID>
```

Ami a workerben van, és **nincs** a repóban: a Meta-adatok (token, App Secret, App ID, WABA ID,
verify token) a `WaConfig` Durable Objectben — a rollback nem törli őket. Új /admin kulcs: új
lenyomat az `ADMIN_KEY_SHA256`-ba + deploy (README → „A /admin kulcs").

## glux-kontroll (Cloudflare Worker) — GluX app 2.2.0

### Barcode lookup `ai=0` (2.2.0 M2, branch `agent/glux-kontroll-barcode-no-ai`)

Additive: `GET /api/app/food/barcode?ai=0` skips the name-based AI estimate (OpenAI). Without the
parameter (every build before 2.2: iOS 2.1.x, Android 1.0.x) the behaviour is byte-identical.

**Release order:** merge and deploy this BEFORE (or together with) the first GluX 2.2 iOS
TestFlight or Android build from `claude/m2-ai-consent`, and verify on the live route: a named
product without nutrition data, requested with `ai=0`, answers `not_found` with `productName`,
and `npx wrangler tail glux-kontroll` shows no OpenAI call for it.

**Rollback:** `git revert <squash-sha> && git push origin master` (auto-deploy).
⚠️ While any 2.2 build is out, a revert **silently re-enables the AI fallback for people who did
not consent**: the old worker ignores `ai=0` and sends the product name to OpenAI. Do not revert
on its own — only together with pulling the 2.2 build or a client-side fix, and record it in
the agent log.

## task-board (GitHub Pages)

**Live:** https://hristos0527.github.io/linx-presentation-site/task-board.html  
**Board JSON:** `task-board-data.json` (hourly sync to default branch)

| Változtatás | Rollback |
|-------------|----------|
| HTML / labels / `task-board-github-display.json` | `git revert <merge-sha>` → push `master` → Pages redeploy |
| Done scroll + load-more 25 (#948 `f7bd28b5`) | `git revert f7bd28b5` → Pages redeploy (restores accordion UX) |
| PD details modal (#951 `3bfceea1`) | `git revert 3bfceea1` → Pages + `cd workers/task-board-api && npm run deploy` |
| PD tz + focus hide + create-open + details HTML (`cursor/task-board-pd-budapest-tz-focus-3f34`) | `git revert <merge-sha>` → Pages + `cd workers/task-board-api && npm run deploy` |
| Pending board fixes (PD local close, hide btn, OAuth persist, group collapse) (`cursor/task-board-pending-fixes-3f34`) | Revert merge → Pages workflow + worker redeploy |
| Ma auto-focus GT + calendar (`cursor/task-board-ma-auto-focus-gt-cal-3f34`, merge `0eed2d85`) | `git revert 0eed2d85` → push `master` → Pages redeploy |
| Transfer move = delete source (#1027 `47a9881a`) | `git revert 47a9881a` → Pages + `cd workers/task-board-api && npm run deploy` |
| Cross-copy modal (#953 `24a80879`) | `git revert 24a80879` → Pages redeploy |
| PD Support types + sync log (#955 `1f872a47`) | `git revert 1f872a47` → Pages + worker redeploy |
| Gergő hours / author-who / focus persist (`cursor/task-board-gergo-hours-activity-3f34`) | `git revert <merge-sha>` → Pages redeploy; next hourly sync rewrites who |
| Gergő Tegnap Done visibility (`cursor/task-board-gergo-activity-visible-3f34`) | `git revert <merge-sha>` → Pages redeploy |
| Gergő GitHub auto-merge who (#1109 `46c0bdc6`) | `git revert 46c0bdc6` → push `master` → re-run `sync-agent-status.yml` |
| Agenda now-line / 00–24 / Átütemezés + Terület 7 kategória (`cursor/task-board-agenda-now-reschedule`) | `git revert <merge-sha>` → push `master` → Pages redeploy |
| Agenda scroll today+tomorrow + wrapped titles (`cursor/task-board-agenda-scroll-nextday`) | `git revert <merge-sha>` → push `master` → Pages redeploy |
| Agenda click/resize/drag-off after shrink (`cursor/task-board-agenda-block-interact`) | `git revert <merge-sha>` → push `master` → Pages redeploy |
| Email→GT / Tasks migrate flags (`EMAIL_TO_TASKS_ENABLED`) | set wrangler var `true` + `wrangler deploy` in `workers/task-board-api` |
| Focus height + GT Kanban off + email images (`cursor/task-board-focus-email-fix-bfcf`) | `git revert <merge-sha>` → Pages + `cd workers/task-board-api && npm run deploy`. Local: clear `glux-task-board-settings-*` / purge flag `glux-task-board-purge-gt-manual-v1-*` if needed. |
| Phase 2 people/thread/focus-meta (`cursor/task-board-phase2-people-thread-c4c9`) | `git revert <merge-sha>` → Pages + `cd workers/task-board-api && npm run deploy`. KV `people:*` / `thread:*` / `focus_meta:*` megmarad (ártalmatlan). |
| Sync script human-who / title_hu | same revert; next hourly sync rewrites JSON |
| Version footer at board bottom (#1060 `dc9d7c22`) | `git revert dc9d7c22` → push `master` → Pages redeploy |
| Focus agenda timeline (#1092 `eaff9f4a`) | `git revert eaff9f4a` → push `master` → Pages + `cd workers/task-board-api && npm run deploy` |
| Email thumbs + Shopify secrets (#1094 `e012f9ba`) | `git revert e012f9ba` → push `master` → Pages + worker deploy |
| GitHub board scan one repo (#1097 `c97acf1c`) | `git revert c97acf1c` → push `master` → next `sync-agent-status.yml` scans all `repos[]` again |
| GitHub PRs only + skip orphan cursor branches (#1098 `8af0add5`) | `git revert 8af0add5` → push `master` |
| Agenda calendar picker on focus strip | `git revert <merge-sha>` → push `master` → Pages redeploy |
| Email attachment thumb preview vs filename download | `git revert <merge-sha>` → push `master` → Pages redeploy |

---

## glux-aycm (Cloudflare Worker)

**Élő (deploy után):** `https://glux-aycm.<account>.workers.dev` — AYCM QR+PIN → LinX 15 napos 20%, havi 3 db.

```bash
# Worker vissza
cd workers/glux-aycm && npx wrangler rollback
# vagy: git revert <merge-sha> → push master → deploy-workers.yml

# Storefront
# /pages/aycm unpublish vagy page.aycm template levétel theme push-sal

# Shopify Admin: AYCM-* kedvezménykódok deaktiválása
```

D1 `aycm_quota` / `aycm_sessions` / `aycm_orders` ártalmatlan, ha a worker le van kapcsolva.

---

## glux-dashboard (Cloudflare Worker)

**Élő:** https://dashboard.glux.shop — a `workers/glux-dashboard` változása masterre pusholva a `deploy-workers.yml`-lel megy ki.

```bash
cd workers/glux-dashboard && npx wrangler rollback
```

Alacsony főoldali widget (2026-11-23, `glux-admin-v80`, merge `a82d79d09a46bfb0a08bcad60e8cc31011fd2097`): `git revert a82d79d09a46bfb0a08bcad60e8cc31011fd2097` a masteren, utána a `deploy-workers.yml` a `glux-dashboard` workerre. Visszajön a magas gépes widget, és a főoldalról lekerülnek a figyelemkártyák. A telefonos oldal ettől nem függ.

Gépes olvashatóság (2026-11-23, `glux-admin-v79`, merge `50aa4d6efc513a765cf846e1702ac3075e304223`): `git revert 50aa4d6efc513a765cf846e1702ac3075e304223` a masteren, utána a `deploy-workers.yml` a `glux-dashboard` workerre. Visszajön a v78-as gépes elrendezés (üres navy blokk, két sáv, széléig futó listák, lebegő gombok). A telefonos alsó sáv ettől nem függ.

Gépes szélesség (2026-11-23, `glux-admin-v78`, merge `1dcd9e08cf67032affed835d6946269198e1f4df`): `git revert 1dcd9e08cf67032affed835d6946269198e1f4df` a masteren, utána a `deploy-workers.yml` a `glux-dashboard` workerre. Visszajön a középre zárt 760 px-es oszlop. A bal menü és a telefonos alsó sáv megmarad.

Gépes menü (2026-11-20, `glux-admin-v77`, merge `a3180161711f90d956e0a04d25af0a8279876c86`): `git revert a3180161711f90d956e0a04d25af0a8279876c86` a masteren, utána a `deploy-workers.yml` a `glux-dashboard` workerre. Visszajön a régi bal sáv (Áttekintés, Naptár, Továbbiak). A telefonos alsó sáv ettől a változástól nem függ. A `sessionStorage` `glux-desk-area` kulcs magától elmúlik.

A 2026-11-05-ös olvasás-gyorsítótár (KV `rc:` / `slow:` / `overview:v1`, eszközön IndexedDB `glux-admin`) adatot nem ír a rendszerekbe. Visszaállítás: `git revert <merge-sha>` a masteren, utána a worker deploy. A KV-bejegyzések maguktól lejárnak (45–90 mp). Az első belépés (`onboarded` a `layout:<user>` KV-ban) és a Hristos `theme: light` a USERS-ben ugyanígy revertelhető.

Értesítés-ikonok + Dóri fiók + Hristos kulcscsere (2026-11-05): `git revert <merge-sha>` visszaállítja a régi USERS SHA-kat (Hristos előző kulcsa újra él; Dóri kiesik). A `public/notify/*.png` a reverttel tűnik el.

Onboarding / Trello OAuth / info-gombok (2026-11-05, SW v9): `git revert <merge-sha>` → dashboard deploy. A `trello:<user>` tokenek és a follow prefs a KV-ben maradnak; csak a kliens-flow és az `/api/me` cache-invalidálás megy vissza.

Google Naptár + csapat-esemény + OpenAI draft (2026-11-06, SW v20): `git revert <merge-sha>` → dashboard deploy. Felhasználónkénti `google:refresh:<userId>` a DASH_KV-ben marad (Profil → Naptár → Leválasztás törli). Secret rollback: `wrangler secret delete GOOGLE_CLIENT_ID|GOOGLE_CLIENT_SECRET|OPENAI_API_KEY` a `glux-dashboard` workerön, ha kell.

Same-tab OAuth WebAPK (2026-11-06, SW v22): `git revert <merge-sha>` → dashboard deploy. Visszajön a `window.open` popup-flow standalone appban (Androidon újra elromlik a Trello/Google összekötés).

Trello handoff + képernyőfrissítés (2026-11-06, SW v23): `git revert <merge-sha>` → dashboard deploy. A Trello-token újra a WebAPK fragmentjében vész el, és a belépés után a régi „nincs összekötve" állapot marad, amíg kézzel nem frissítenek. A `trello:handoff:*` KV-bejegyzések 2 perc alatt lejárnak.

Trello return URL (2026-11-06): a worker `TRELLO_KEY` secreten a GluX Admin kulcs van, a deploy a `DASHBOARD_TRELLO_KEY` repo-secretből írja. Vissza a régi (mindent elutasító) kulcsra: a `glux-dashboard` workerre `wrangler secret put TRELLO_KEY` a repo `TRELLO_KEY` secretjéből, és a workflow-ban ne a `DASHBOARD_TRELLO_KEY` menjen fel. A task-board kulcsa ettől független.

Trello return URL (2026-11-06): a worker `TRELLO_KEY` secreten a GluX Admin kulcs van, a deploy a `DASHBOARD_TRELLO_KEY` repo-secretből írja. Vissza a régi (mindent elutasító) kulcsra: a `glux-dashboard` workerre `wrangler secret put TRELLO_KEY` a repo `TRELLO_KEY` secretjéből, és a workflow-ban ne a `DASHBOARD_TRELLO_KEY` menjen fel. A task-board kulcsa ettől független.

Éves bevétel (2026-11-09, merge `62cba2cc291949d72331f9b6ce047fb55f758806`): `git revert 62cba2cc291949d72331f9b6ce047fb55f758806` → dashboard és metabox deploy. A Shopify app verziót a Dev Dashboardon a `glux-metabox-26` előtti verzióra kell visszaállítani. A `dash:sales:v1:` cache-ben lévő napok megmaradnak.

Módosításnapló (2026-11-09, merge `75f47afc8d585d7d776523de0591ec0add52f775`): `git revert 75f47afc8d585d7d776523de0591ec0add52f775` → dashboard deploy. A `docs/glux-dashboard/activity/LOG.md` már beírt sorai megmaradnak. A KV `activity:pending` törölhető, ha rossz sor várakozik. A `GITHUB_SYNC_TOKEN` secret törlése leállítja a GitHub-írást, a mentés ettől még működik. Kódverzió: `67a22709-b6e8-4901-8931-2070e81381f6`. Secrets utáni élő verzió: `1513053a-71b5-43bd-b801-6040ac92f5c2`.

Hristos Trello követés (2026-11-09): a `Saját Trello táblám` (`6776bdc1859b15fb0b17a89d`) és a `Teendő` lista (`6776bdc22740a6572fa8d2f3`) kikerült a `prefs:ugyvezeto` Trello-követéséből. A token megmaradt. Visszatétel: `PUT /api/trello/follow` Hristos kulcsával, a két megmaradt tábla mellé visszaírva ezt a táblát és listát. A hiba ettől újra megjelenik.

Bevétel a köszönés alatt (2026-11-09, SW v46, merge `97496ed34156117919389948763f5352db89b76f`): `git revert 97496ed34156117919389948763f5352db89b76f` → dashboard deploy. A bevétel visszakerül a célok és a listák alá. Kódverzió: `7be6dbdb-4831-43e6-98f3-8c6960296ea6`. Secrets utáni élő verzió: `2734d19b-5f12-4e0a-b9bd-92c20b618333`.

Áttekintés célok és lenyitható grafikon (2026-11-09, SW v45, merge `9fdccec91259ef02de65cbf4b3291cdaf0acc450` a v44 `23228d7fc2ee2fa31dc00ce480c4678ba129c300` fölött): `git revert 9fdccec91259ef02de65cbf4b3291cdaf0acc450` majd `git revert 23228d7fc2ee2fa31dc00ce480c4678ba129c300` → dashboard deploy. Visszajön a nagy bevételgrafikon, a célok nem a lista fölött vannak. Kódverzió: `2e0f4cef-2728-429d-83eb-79282d01e401`. Secrets utáni élő verzió: `2e00f8a0-83ca-493a-ae4d-c7f035c42d9b`.

Naptár és saját fül jel (2026-11-09, SW v43, merge `4fde311a7c40b0d33b0997c3d9c9755feccbb80d`): `git revert 4fde311a7c40b0d33b0997c3d9c9755feccbb80d` → dashboard deploy. Visszajön az üres „Nincs esemény a héten” blokk, és a piros jel csak a be nem kötött fiókra szól. Kódverzió: `926dad27-fb56-45ee-bd63-120f6cc07322`. Secrets utáni élő verzió: `a553bef1-0600-43d7-bc9c-7231fba47add`.

Frissítés felugró (2026-11-07, SW v37, merge `c7f95bcb9c6016eb7d26e6ac43a89bb2f7c0e463`): `git revert c7f95bcb9c6016eb7d26e6ac43a89bb2f7c0e463` → dashboard deploy. Visszajön a toast. Kódverzió: `1d448032-f54a-4a71-aa85-4c0a21e685e9`. Secrets utáni élő verzió: `a805f7f8-306b-4ae4-9cf8-13b2a5ee58db`.

Beállítások felül (2026-11-07, SW v36, merge `dbc6852aba92ada838bf1f467417c2235591a439`): `git revert dbc6852aba92ada838bf1f467417c2235591a439` → dashboard deploy. A szekciók sorrendje a KV-ben marad. Kódverzió: `2471b9bc-45bd-4b40-92e4-c8d49e84dccb`. A secret-írások utáni élő verzió: `264325e9-6363-4beb-8df1-9e38a8f8facb`.

Saját fül (2026-11-07, SW v35, merge `923736a487afdc31a03f7598ebc8f9d8cb492252`): `git revert 923736a487afdc31a03f7598ebc8f9d8cb492252` → dashboard deploy. Visszajön a Rendszerek alsó fül. Worker: `9be705c6-9766-4d56-ab84-802988d58f12`.

Trello egész lista (2026-11-06, SW v34, merge `282ef1e1d5591d8006bd6ac2f33cb2b8ea32a596`): `git revert 282ef1e1d5591d8006bd6ac2f33cb2b8ea32a596` → dashboard deploy. A követés prefs a KV-ben marad. Worker: `d5d0cf49-d173-48a9-a8ee-dd6e9180f1c1`.

Trello lista választó (2026-11-06, SW v33, merge `4312bca06ccda5e57f34ed8f48b23837be8b11e8`): `git revert 4312bca06ccda5e57f34ed8f48b23837be8b11e8` → dashboard deploy. A követett listák a `prefs:<user>` trello.lists mezőjében vannak; a token megmarad. Worker: `fcaa9f38-07eb-4b22-97ca-10a7554b88c1`.

Összekötés jel (2026-11-06, SW v32, merge `7d5d6b90d31c936d4685b12da3695463b7900539`): `git revert 7d5d6b90d31c936d4685b12da3695463b7900539` → dashboard deploy. A Trello- és Google-token a KV-ben marad.

Megnyitott lap felső rése (2026-11-06, SW v31, merge `c4e457bcb8f9590f23ea30e049cf66729b36b1e6`): `git revert c4e457bcb8f9590f23ea30e049cf66729b36b1e6` → dashboard deploy.

Görgetés + Trello-kapcsoló + alsó hely (2026-11-06, SW v30, merge `2e1e1b698f70ddec742359f0e4a4dc1a0c7871bd`): `git revert 2e1e1b698f70ddec742359f0e4a4dc1a0c7871bd` → dashboard deploy. A Trello-követés prefs a KV-ben marad.

Áttekintés hézag + verzió-push + Trello invalid id (2026-11-06, SW v29, merge `9154180b494211d999fe9c28dd5321d3ff718bc6`): `git revert 9154180b494211d999fe9c28dd5321d3ff718bc6` → dashboard deploy. A KV `app-version-announced` a v29-et megjegyzi; töröld, ha a következő cronnak újra kell küldenie. A Trello-tokenek megmaradnak. A batch vessző második kódolása (`%252C`) külön merge; azt is reverteld, ha a követett kártya újra `invalid id`.

Profil-fagyás (2026-11-06, SW v28, merge `2577c9e6c5be69d47669ed4dbeb3809f26dab12d`): `git revert 2577c9e6c5be69d47669ed4dbeb3809f26dab12d` → dashboard deploy. Visszajön a profil megnyitása utáni végtelen ciklus, a koppintás újra megáll.

Android koppintás-fagyás frissítés után (2026-11-06, SW v26, merge `adc943c0b47f8a778a7e67e3dd045eb5fe35b877`): `git revert adc943c0b47f8a778a7e67e3dd045eb5fe35b877` → dashboard deploy. Visszajön a v25 viselkedés: új verzió után a WebAPK a következő koppintásra befagy.

Naptár fül + egyesített + (2026-11-06, SW v25, merge `27c97bd81fe71cc6898fc96f4cc0ab5e2660186a`): `git revert 27c97bd81fe71cc6898fc96f4cc0ab5e2660186a` → dashboard deploy. A fül és a `/api/priorities` eltűnik; a `prio:<userId>` KV-bejegyzések ártalmatlanul megmaradnak. A + újra a két külön opciót (Trello-feladat / csapat-esemény) nyitja.

Fehér képernyő javítás (2026-11-06, SW v24): `git revert <merge-sha>` → dashboard deploy. Visszajön a v23 szintaxishiba, az Android app újra üresen indul.

Google OAuth hyperfocus relay (2026-11-06): `git revert <merge-sha>` → deploy `glux-dashboard` + `task-board-api` (és hyperfocus proxy). A Naptár összekötés újra `redirect_uri_mismatch`, amíg a GCP-ben nincs `dashboard.glux.shop/google-callback.html`.

Push-sheet freeze javítás (2026-11-05, SW v13): `git revert <merge-sha>` → dashboard deploy. Visszajön az automatikus Értesítések felugró lap onboardolt usereknél is (cache-törlés után újra „lefagyaszthat”).
Áttekintés SWR / Tovább (2026-11-05, SW v14): `git revert <merge-sha>` → dashboard deploy.

Gyorsfeladat FAB (2026-11-06, SW v19): `git revert <merge-sha>` → dashboard deploy. Debug újra jobbra megy, a + és `/api/tasks` eltűnik; KV `task:*` / `tasks:*` ártalmatlan.

Frissítések freeze (2026-11-05, SW v17): `git revert <merge-sha>` → dashboard deploy. Visszajön a beragadó `serviceWorker.update()` a Frissítések megnyitásakor Android WebAPK-n.

LinX pult blokk (2026-11-05, SW v16): `git revert <merge-sha>` → dashboard deploy. Ledger oldalon: lcdfixallee `git revert <merge-sha>` → `npx wrangler deploy` a `workers/lcdfix-ledger`-ben. A `LINX_DASH_KEY` secret mindkét workerén maradhat (ártalmatlan).


---

## repo-maintenance (git refs)

| Változtatás | Rollback |
|---|---|
| Remote branch cleanup 2026-08-18 (241 → 85 ref, 157 törölve) | PR oldalon **Restore branch**, vagy `gh api -X POST repos/Hristos0527/linx-presentation-site/git/refs -f ref='refs/heads/<branch>' -f sha='<sha>'`. A 34 megtartott egyedi branch bundle-je: `artifacts/branch-cleanup-20260818/bundles/unique-work-34-branches.bundle` (lokális, gitignored). Részletek: `docs/agent-log/repo-maintenance/20260818T112000Z-remote-branch-cleanup.md` |

---

## Agent kötelezettség

Éles változtatás előtt agent log **Before** szekció:

- commit SHA / branch
- wrangler vars / secrets érintve-e
- backup fájl útvonal
- pontos rollback parancsok
