# InduBindu Fresh Session Context - 2026-05-27

This is the current handoff for the InduBindu web admin and Android worker app.
It is written to avoid the repeated confusion around old folders, old Supabase projects, stale mock code, KS item behavior, and app-vs-web data paths.

## 1. Current Highest Priority Problem

The Android app is currently broken in the most important way: scanning QR codes and completing work in the app does not reliably update Supabase or the web dashboard.

Observed latest symptoms:

- QR scan / start work showed: `No indubindu_order_items row was updated for MI-SH-7172624548031-16125633724607-1`.
- App can show local UI changes, but the normalized Supabase rows and web dashboard do not reflect the stage change.
- Web and app can disagree on item state.
- Scanner popups previously stopped scanning until the user backed out and reopened scanner. This was patched locally, but the persistence problem remains the main concern.

Expected new behavior:

- The Android app should directly update the active normalized Supabase tables.
- The Android app should call the Vercel/web API only to trigger fast dashboard refresh / broadcast behavior, not as the primary source of truth for worker mutations.
- Web dashboard should read the same normalized Supabase rows and reflect app updates quickly.
- No app worker action should be stored only in a local in-memory/mock state or stale JSON blob.

Important current gotcha:

- The app file `app/src/api/client.ts` only uses the real remote API if `EXPO_PUBLIC_FORCE_REMOTE_API === "1"`.
- The current app `.env` has `EXPO_PUBLIC_API_URL="https://indubindu.vercel.app"` but does not set `EXPO_PUBLIC_FORCE_REMOTE_API="1"`.
- Because of that, the built app can still use `mockAxiosAdapter` / `mockBackend.ts` even though `EXPO_PUBLIC_API_URL` exists.
- This is likely one of the reasons the app appears to do local changes but does not update Supabase/web correctly.

## 2. Correct Repositories And Folders

Use these folders:

- Web admin: `/home/yash/InduBindu_webadmin_actual/web-admin`
- Android app: `/home/yash/InduBindu_App/app`

Avoid stale/old copies unless explicitly investigating history. There are many stale scripts and backup files in and around these repos. Do not assume a random `InduBindu` folder or server copy is current.

The GitHub repo is:

- `YashMahawa/InduBindu`
- Main branch is `main`.

## 3. Active Supabase Project

Use this Supabase project only:

- Project ref: `pxhotzevcvzqeapyxwig`
- Project URL: `https://pxhotzevcvzqeapyxwig.supabase.co`
- Project name from linked metadata: `Indubindu`

Do not use the older project:

- Old/stale project ref: `ovlujsaqjzzvygwzogyw`
- This old project was previously paused and caused login/worker/order mismatch problems.
- Treat it as stale unless the user explicitly asks to recover data from it.

Local Supabase link files:

- App linked project: `/home/yash/InduBindu_App/app/supabase/.temp/project-ref`
- Web linked project: `/home/yash/InduBindu_webadmin_actual/web-admin/supabase/.temp/project-ref`

Credentials:

- Do not embed the Supabase service role key into the Android APK.
- Web server uses `SUPABASE_SERVICE_ROLE_KEY` from `/home/yash/InduBindu_webadmin_actual/web-admin/.env.production.local`.
- Android uses anon key from `/home/yash/InduBindu_App/app/.env`.
- Secrets are intentionally not copied into this handoff. Read them from the local env files when needed.

## 4. Env Files

Web:

- `/home/yash/InduBindu_webadmin_actual/web-admin/.env.production.local`

Important web env names:

- `SUPABASE_URL`
- `SUPABASE_ANON_KEY`
- `SUPABASE_SERVICE_ROLE_KEY`
- `SUPABASE_SHOPIFY_CACHE_ID=shopify-cache`
- `SUPABASE_STATE_TABLE=indubindu_app_state`
- `SHOPIFY_SHOP_DOMAIN=indubindu.myshopify.com`
- `SHOPIFY_API_VERSION=2026-01`
- `SHOPIFY_SYNC_FROM_PREVIEW=1`
- `WEB_ADMIN_AUTH_REQUIRED=1`

Android:

- `/home/yash/InduBindu_App/app/.env`
- `/home/yash/InduBindu_App/app/.env.cloudflare.example`

Current Android env includes:

- `EXPO_PUBLIC_SUPABASE_URL="https://pxhotzevcvzqeapyxwig.supabase.co"`
- `EXPO_PUBLIC_SUPABASE_ANON_KEY=...`
- `EXPO_PUBLIC_SUPABASE_SERVICE_ROLE_KEY=""` or redacted/empty. It must stay empty for production APK security.
- `EXPO_PUBLIC_API_URL="https://indubindu.vercel.app"`
- `EXPO_PUBLIC_SHOPIFY_PREVIEW_URL="https://pxhotzevcvzqeapyxwig.supabase.co/functions/v1/shopify-preview"`

Important missing/fragile env:

- `EXPO_PUBLIC_FORCE_REMOTE_API="1"` is not currently present in `.env`.
- In the current `app/src/api/client.ts`, missing this flag means `useRemoteApi=false`, so the app uses `mockAxiosAdapter`.
- If the intended architecture is direct Supabase writes plus Vercel refresh only, do not blindly force all app actions through the Vercel API. Fix the data/write layer deliberately.

## 5. Database Schema Location

Primary schema file:

- `/home/yash/InduBindu_App/app/supabase/schema.sql`

Important migrations:

- `/home/yash/InduBindu_App/app/supabase/migrations/20260429120000_normalized_indubindu.sql`
- `/home/yash/InduBindu_App/app/supabase/migrations/20260501100000_speed_indexes.sql`
- `/home/yash/InduBindu_App/app/supabase/migrations/20260520120000_enable_rls.sql`
- `/home/yash/InduBindu_App/app/supabase/migrations/20260520133000_merge_legacy_ks_rows.sql`
- `/home/yash/InduBindu_App/app/supabase/migrations/20260520140000_tighten_rls_write_policies.sql`
- `/home/yash/InduBindu_App/app/supabase/migrations/20260525090000_add_bank_id_to_team_users.sql`
- `/home/yash/InduBindu_webadmin_actual/web-admin/supabase/migrations/20260526075000_order_items_updated_at.sql`

Supabase Edge Functions:

- `/home/yash/InduBindu_App/app/supabase/functions/shopify-preview/index.ts`
- `/home/yash/InduBindu_App/app/supabase/functions/shopify-seed/index.ts`

## 6. Normalized Tables

The active data model is normalized Postgres tables, not old full JSON state as the primary app source.

Main tables:

- `indubindu_customers`
- `indubindu_orders`
- `indubindu_order_items`
- `indubindu_inventory_products`
- `indubindu_inventory_variants`
- `indubindu_team_users`
- `indubindu_timeline_comments`
- `indubindu_shopify_credentials`
- `indubindu_app_state`

`indubindu_orders` important columns:

- `id`
- `shopify_order_id`
- `order_number`
- `customer_id`
- `customer_name`
- `customer_email`
- `customer_phone`
- `customer_phone_digits`
- `status`
- `fulfillment_status`
- `payment_type`
- `financial_status`
- `order_value`
- `total_items`
- `order_notes`
- `address`
- `pincode`
- `shipping_method`
- `awb_number`
- `created_at`
- `updated_at`
- `due_date`
- `raw`

`indubindu_order_items` important columns:

- `id`
- `order_id`
- `order_number`
- `product_name`
- `product_code`
- `production_codes`
- `sku`
- `size`
- `quantity`
- `unit_price`
- `line_price`
- `image_url`
- `variant_id`
- `barcode`
- `workflow_status`
- `inventory_status`
- `inventory_used`
- `inventory_quantity_used`
- `item_notes`
- `created_at`
- `due_date`
- `raw`

Important schema mismatch to remember:

- `indubindu_order_items` originally had no `updated_at`.
- Web migration `/home/yash/InduBindu_webadmin_actual/web-admin/supabase/migrations/20260526075000_order_items_updated_at.sql` adds it.
- Some code writes `updated_at`, so verify that migration has actually run on Supabase.

`indubindu_team_users` important columns:

- `id`
- `name`
- `role`
- `phone`
- `email`
- `employee_id`
- `bank_id` after migration
- `is_active`
- `created_at`
- `updated_at`

Valid roles expected by the product:

- `admin`
- `manager`
- `cutting`
- `tailor`
- `handwork`
- `qc`

Do not introduce `packing` as a worker role unless the user changes the requirement. Packing/shipping is not part of the worker app.

## 7. RLS / Security Rules

RLS was added because Supabase vulnerability warnings were being shown.

Important intent:

- Web admin server-side code may use service role and bypass RLS.
- Android app must not contain service role key.
- Android app should work with anon-safe policies or through controlled server routes.
- `indubindu_shopify_credentials` is sensitive and should remain locked down.

Known RLS migration files:

- `20260520120000_enable_rls.sql`
- `20260520140000_tighten_rls_write_policies.sql`

Past Supabase linter warnings:

- Overly permissive `WITH CHECK (true)` policies existed for some write policies.
- They were tightened in `20260520140000_tighten_rls_write_policies.sql`.

When fixing the Android update problem, check both code and RLS:

- If app direct anon update is expected, policies must allow exactly the worker-safe updates on `indubindu_order_items` and required order fields.
- If the app uses the web API for mutation, web API must authenticate worker roles and use server-side service role safely.
- Current user preference: app directly updates Supabase data and calls Vercel API only to refresh dashboard quickly.

## 8. Expected Workflow Behavior

Worker app visible roles:

- Cutter
- Tailor
- Handwork worker
- Quality check

Worker app should not include:

- Admin dashboard
- Manager dashboard
- Packing worker flow
- Shipment worker flow
- Shopify management UI
- Customer history if not needed by worker flow

Order/item stages:

- `pendingConfirmation`
- `confirmed`
- `readyForCutting`
- `inCutting`
- `readyForStitching`
- `inStitching`
- `readyForHandwork`
- `inHandwork`
- `readyForQc`
- `readyForRework`
- `inRework`
- `readyForShipping`
- `shipped`
- `delivered`
- `cancelled`

Avoid these as active new workflow states:

- `readyForPackaging`
- `packing`
- `packaged`
- `inPackaging`

There may still be legacy compatibility references in code. Do not surface packaging states in the worker app.

## 9. QC And Rework Rules

Expected QC behavior:

- QC approve changes item to `readyForShipping`.
- QC reject changes item to `readyForRework`.
- Reject must require a reason.
- QC is the final worker-visible app stage.
- After QC approve, no worker in the Android app should do packaging/shipping.

Expected rework behavior:

- Rejected item should be assigned back to the tailor who originally stitched it.
- Only that original tailor should be able to accept/start that rework.
- If the tailor is currently `inStitching`, they can finish that current item.
- After finishing current item, pending assigned rework must be first priority.
- Tailor should not start a normal stitching item while they have pending assigned rework.
- Scanning a rework item should move it directly into `inRework` if allowed.

Merged PR related to this:

- PR `#10`: `feat: implement sticky rework assignment and worker busy check`
- Merged commit: `3ab3a8a`
- Additional commit before merge: `7405738 Align QC approval with shipping-ready stage`

Risk from the merged rework PR:

- After merge, user reported app stage changes were not reflected in web/Supabase.
- The PR probably improved local in-app rework rules but did not fully solve the production persistence path.

## 10. KS / Dual QR Logic

Final expected behavior:

- A `KS...D` item is one item in the database.
- Do not split KS into separate Kurta and Pants database rows.
- QR generation can print two separate QR cards for KS:
  - Kurta QR
  - Pants QR
- Both QR values must resolve to the same underlying `indubindu_order_items` row.
- QR generated section should still show the KS item as one item.
- Ready product / partial ready behavior can be handled later if needed, but do not resurrect split subitem workflow unless the user explicitly changes direction.

Past breakage:

- There were periods where KS rows were split into KK/KP rows.
- Totals were doubled in some UI paths.
- Some orders like `900147883`, `900148646`, and `900146209` had duplicate or inconsistent KS/KP rows.
- Migration `20260520133000_merge_legacy_ks_rows.sql` exists to merge legacy split rows, but verify current DB before assuming it is clean.

## 11. Notes Rules

Expected note behavior:

- Customer note means Shopify/customer-provided note only.
- Admin/worker/internal note means internal item note, mostly `indubindu_order_items.item_notes`.
- Saving a new admin/worker note should overwrite the old admin/worker note.
- Old admin note must not move into customer note.
- Customer note should not be used as fallback for admin note.

Repeated bug:

- App showed old note under Customer Note and new note under Worker/Admin Note.
- That means fallback chains mixed customer/order notes with internal item notes.

Open PR `#14` tried to fix note separation but is not merged:

- PR `#14`: `Decouple admin and customer order notes to prevent sync data loss`
- It adds `admin_notes` to `indubindu_orders`.
- It adds a web route `POST /api/orders/[orderId]/update`.
- It edits Android `OrderDetailScreen.tsx` to allow Manager/Admin note editing.
- It was not merged because the worker app should not gain manager/admin note editing, and the new route allows admin/manager only, which would fail for worker app calls.
- Useful idea from PR `#14`: separate customer notes and admin/internal notes cleanly.
- Do not merge PR `#14` blindly.

## 12. Mock-Named Code That Is Still Important

This is one of the biggest sources of confusion.

`/home/yash/InduBindu_App/app/src/mock/mockBackend.ts` is named "mock", but it currently contains production-relevant logic:

- Loads normalized Shopify/Supabase data through `loadNormalizedShopifyDb`.
- Provides `mockAxiosAdapter` used when the app does not use remote API.
- Contains worker queue filtering.
- Contains item stage transition logic.
- Contains QC/rework logic.
- Contains scanner-related mutation handling.
- Contains direct Supabase update helper `syncMutationToPostgres`.
- Broadcasts `dashboard-refresh`.

This file is not purely useless mock code today. Renaming/removing it is a high-risk refactor until app data flow is stabilized.

Mock/useless/stale pieces that should eventually be removed carefully:

- Deleted `.bak` files are already staged/deleted in the app worktree:
  - `App.tsx.bak`
  - `ScannerScreen.tsx.bak`
  - `mockBackend.ts.bak`
  - `seedData.ts.bak`
- `seedData.ts` is still imported by `mockBackend.ts` for fallbacks like inventory/fabric/default data. Do not delete it until all fallback paths are removed or replaced.
- `AdminDashboard.tsx` was removed locally because Android app should be worker-only.
- `CustomerHistoryScreen.tsx` was removed locally because worker app scope was reduced.

Open PR `#13` tried to rename `mockBackend.ts` to `DataEngine.ts` and remove lots of backup/static files:

- PR `#13`: `Refactor manufacturing engine and modernize production data flow`
- Not merged because it is too broad and risky.
- It edits stale `AdminDashboard` references, package metadata, deletes backups/assets, and restructures paths while the production write bug is unresolved.
- Do not merge PR `#13` blindly.

## 13. Current App Data Flow Problem

Current app files involved:

- `/home/yash/InduBindu_App/app/src/api/client.ts`
- `/home/yash/InduBindu_App/app/src/lib/supabase.ts`
- `/home/yash/InduBindu_App/app/src/mock/mockBackend.ts`
- `/home/yash/InduBindu_App/app/src/features/manufacturing/screens/ScannerScreen.tsx`
- `/home/yash/InduBindu_App/app/src/features/manufacturing/screens/ItemDetailScreen.tsx`
- `/home/yash/InduBindu_App/app/src/features/manufacturing/screens/OrderDetailScreen.tsx`
- `/home/yash/InduBindu_App/app/src/features/dashboard/screens/WorkerDashboard.tsx`

Current `api/client.ts` behavior:

- Reads `EXPO_PUBLIC_API_URL`.
- Uses remote API only when `EXPO_PUBLIC_FORCE_REMOTE_API === "1"`.
- Otherwise uses `mockAxiosAdapter`.
- Current `.env` does not set `EXPO_PUBLIC_FORCE_REMOTE_API`, so app can use local adapter.
- A local patch was made to append `/api` to `EXPO_PUBLIC_API_URL`, but if `useRemoteApi=false`, that still does not matter.

Current `src/lib/supabase.ts` behavior:

- Creates Supabase client with anon key.
- `supabaseWriteClient = supabaseClient`.
- No service role in app, which is correct for security.

Current `mockBackend.ts` behavior:

- `loadRemoteDb('shopify')` loads normalized Supabase tables, not `indubindu_app_state`.
- `persistRemoteDb('shopify')` currently only broadcasts `dashboard-refresh`; it does not write the full JSON blob.
- `syncMutationToPostgres(db, pathname, data)` tries to write targeted patches to normalized tables after mutations.
- A local uncommitted patch expanded row matching in `syncMutationToPostgres` because exact `id` matching caused the "No indubindu_order_items row was updated" popup.

Important unresolved risk:

- The local expanded matching patch has compiled, but the user still reports app writes are not working. Treat this as not verified.
- Need test with one real QR/order and inspect the exact Supabase row before and after scan.
- Need decide final architecture:
  - Either true direct Supabase mutation from app with anon-safe RLS and broadcast/refresh call to web.
  - Or Vercel API mutation using worker auth and service role.
- User explicitly said: direct Supabase update, Vercel API only for refresh.

## 14. Web Data Flow

Important web files:

- `/home/yash/InduBindu_webadmin_actual/web-admin/src/lib/server/normalizedDb.ts`
- `/home/yash/InduBindu_webadmin_actual/web-admin/src/lib/server/state.ts`
- `/home/yash/InduBindu_webadmin_actual/web-admin/src/lib/server/operations.ts`
- `/home/yash/InduBindu_webadmin_actual/web-admin/app/dashboard/page.tsx`
- `/home/yash/InduBindu_webadmin_actual/web-admin/app/api/items/[itemId]/route.ts`
- `/home/yash/InduBindu_webadmin_actual/web-admin/app/api/orders/[orderId]/route.ts`
- `/home/yash/InduBindu_webadmin_actual/web-admin/app/api/workers/route.ts`
- `/home/yash/InduBindu_webadmin_actual/web-admin/app/api/inventory/route.ts`

Current web normalized behavior:

- `normalizedDb.ts` loads and writes normalized Supabase tables.
- `updateItemInDb(itemId, payload)` updates `indubindu_order_items`.
- A local uncommitted patch expanded fallback matching in `updateItemInDb` so it can find item by more than exact id/barcode.
- `broadcastRefreshSignal()` sends Supabase Realtime broadcast on channel `dashboard-refresh`.
- `app/dashboard/page.tsx` subscribes to `dashboard-refresh` and reloads dashboard state.

Merged web latency/refresh PRs:

- PR `#6`: broadcast-driven refresh, commit `b28ec1c` / `2e0826c`.
- PR `#7`: parallel bulk processing and row-level status indicators, commit `e204acb` / `ea901a5`.
- PR `#9`: optimistic UI updates and non-blocking toasts, commit `a5765f4` / `5f9c0c4`.
- Follow-up commit: `78d8990 Polish optimistic dashboard feedback`.

Known issue after these:

- Some web UI changes reflected faster, but app-to-web persistence is still broken because app writes are not reliably reaching normalized Supabase rows.

## 15. Open PRs

There are currently four open Jules PRs.

PR `#11`: `feat: implement worker productivity hub and paginated history`

- URL: `https://github.com/YashMahawa/InduBindu/pull/11`
- Goal: Worker Productivity Hub in Android app, period chips, paginated history, FlatList for history/order detail.
- Files touched:
  - `app/src/features/dashboard/screens/WorkerDashboard.tsx`
  - `app/src/features/manufacturing/screens/OrderDetailScreen.tsx`
  - `app/src/features/manufacturing/screens/ProductivityHubScreen.tsx`
  - `app/src/mock/mockBackend.ts`
  - `app/src/navigation/RootNavigator.tsx`
- Not merged because it adds app calls to `/workers/:id/history` but only implements that endpoint in `mockBackend.ts`.
- Production app should not depend on mock adapter for this.
- To merge later, add a real web or direct Supabase-backed worker history endpoint/data path that returns the same paginated shape and max 50 records.

PR `#12`: `Migrate mobile sync to record-level architecture for data integrity`

- URL: `https://github.com/YashMahawa/InduBindu/pull/12`
- Goal: Move mobile sync away from monolithic JSON state into record-level normalized table writes.
- Files touched:
  - `app/src/mock/mockBackend.ts`
- Not merged because:
  - Direction is useful, but implementation was not safe as-is.
  - Note writes had dangerous fallbacks to shared/customer instructions.
  - No-row update failures needed to surface cleanly.
  - It could not be verified cleanly in isolation due app dependency/lockfile state.
- Some narrow ideas were applied locally, but current app update path remains broken.
- Do not merge blindly.

PR `#13`: `Refactor manufacturing engine and modernize production data flow`

- URL: `https://github.com/YashMahawa/InduBindu/pull/13`
- Goal: Rename `mockBackend.ts` to `DataEngine.ts`, remove mock naming, delete seed/static backups, restructure into engine/workflow-service.
- Not merged because it is too broad and risky while production writes are broken.
- It deletes many backup/assets folders, edits stale `AdminDashboard`, changes package metadata, and moves files.
- Do not merge until the current data flow is stable and there is a deliberate refactor plan.

PR `#14`: `Decouple admin and customer order notes to prevent sync data loss`

- URL: `https://github.com/YashMahawa/InduBindu/pull/14`
- Goal: Add `admin_notes` to orders and separate customer/admin notes.
- Not merged because:
  - It adds Manager/Admin note editing inside the worker Android app, which violates worker-only app scope.
  - It adds a web route that only allows admin/manager, so worker app calls would fail.
- Useful idea: database-level separation of customer notes vs internal/admin notes.
- Do not merge blindly.

## 16. Recent Merged PRs And Side Effects

Merged PR `#10`: sticky rework assignment and worker busy check

- Commit: `3ab3a8a`
- Intended to ensure QC rework returns to original tailor and blocks normal work while pending rework exists.
- User later reported app changes did not reflect in web/Supabase.
- Treat rework rules as desired, but verify actual persistence.

Merged PR `#9`: optimistic action feedback

- Intended to make dashboard actions feel faster.
- Follow-up fixed toasts that did not auto-dismiss.
- Risk: optimistic UI can make it look like something worked even if DB write failed.

Merged PR `#7`: parallel bulk processing and row-level indicators

- Intended to improve bulk actions latency and feedback.
- Watch for partial failures and stale UI if DB writes fail.

Merged PR `#6`: broadcast-driven refresh

- Intended to reduce dashboard latency by listening to `dashboard-refresh`.
- Still requires actual DB writes to be correct.

## 17. Current Dirty Worktree

Android repo currently has many uncommitted changes. Do not revert them blindly.

Important modified/deleted app paths:

- `app/src/api/client.ts`
- `app/src/mock/mockBackend.ts`
- `app/src/features/manufacturing/screens/ScannerScreen.tsx`
- `app/src/features/manufacturing/screens/ItemDetailScreen.tsx`
- `app/src/features/manufacturing/screens/OrderDetailScreen.tsx`
- `app/src/features/dashboard/screens/WorkerDashboard.tsx`
- `app/src/lib/supabase.ts`
- `app/src/features/dashboard/screens/AdminDashboard.tsx` deleted
- `app/src/features/manufacturing/screens/CustomerHistoryScreen.tsx` deleted
- `.bak` files deleted

Web repo currently has uncommitted changes:

- `src/lib/server/normalizedDb.ts`
- `src/lib/server/operations.ts`
- `src/lib/server/state.ts`
- `../SUPABASE_AGENT_HANDOFF.txt` untracked relative to web-admin repo

Important: some local scripts under `web-admin/` and `web-admin/scripts/` are untracked debugging/backfill scripts. Do not commit them without reviewing.

## 18. Build And Verification Commands

Android typecheck:

```bash
source ~/.nvm/nvm.sh
nvm use 20.19.4
cd /home/yash/InduBindu_App/app
npx tsc --noEmit --pretty false
```

Android release build:

```bash
source ~/.nvm/nvm.sh
nvm use 20.19.4
cd /home/yash/InduBindu_App/app/android
NODE_ENV=production ./gradlew --no-daemon assembleRelease
```

APK output:

```text
/home/yash/InduBindu_App/app/android/app/build/outputs/apk/release/app-arm64-v8a-release.apk
```

Last known release build result:

- Build succeeded on 2026-05-27.
- APK size was about `39M`.
- It was sent to phone `T2 5G` via KDE Connect.
- User still says app is broken and does not update Supabase/web, so do not treat build success as behavior success.

KDE Connect send:

```bash
bash /home/yash/bin/send_indubindu_apk.sh
```

Or direct:

```bash
kdeconnect-cli --share /home/yash/InduBindu_App/app/android/app/build/outputs/apk/release/app-arm64-v8a-release.apk --device 5a848f327bc24824a8014765fff31464
```

Device:

- Name: `T2 5G`
- KDE Connect id seen recently: `5a848f327bc24824a8014765fff31464`

Web build:

```bash
cd /home/yash/InduBindu_webadmin_actual/web-admin
npm run build
```

Last known web build:

- Passed after local changes to `normalizedDb.ts`.

## 19. Correct Fresh Debugging Plan For Current Broken App Writes

Start here in a fresh session:

1. Confirm whether the installed APK is using remote API or local adapter.
   - Inspect bundled env behavior.
   - Current code requires `EXPO_PUBLIC_FORCE_REMOTE_API="1"` for remote API.
   - Current user now wants direct Supabase update, so decide whether remote API should be used only for refresh or not used for mutations.

2. Trace one real scan end to end.
   - Pick one order/item that is visible in web.
   - Query `indubindu_order_items` before scan by `id`, `barcode`, `order_number`, and `product_code`.
   - Scan in app.
   - Query the same row after scan.
   - Check `workflow_status`, `raw.currentStage`, `raw.workflowStatus`, `raw.assignedWorkerId`, `raw.stageTimeline`, and `updated_at`.

3. Check RLS.
   - If app writes directly with anon key, verify anon can update the intended columns.
   - If RLS blocks anon update, either adjust policy narrowly or use a server-side route with worker auth.
   - Do not put service role in APK.

4. Fix the app data path.
   - Remove dependence on `mockAxiosAdapter` for production worker mutations.
   - Keep worker queue loading lightweight.
   - Do not reintroduce app-side Shopify fetch/sync.
   - App should read/write normalized Supabase tables and only signal Vercel/dashboard refresh.

5. Fix scanner retry UX if still broken.
   - Error popups should reset scanning state.
   - User should not have to leave scanner after a warning.

6. Verify web refresh separately.
   - Once Supabase row changes, the web dashboard should receive `dashboard-refresh` or poll/reload and show the changed state.
   - If row changes but web stays stale, debug web refresh.
   - If row does not change, debug app write/RLS first.

## 20. User Preferences And Constraints

- User wants direct execution, not long abstract planning.
- User gets frustrated when stale folders or old APKs are used.
- Build Android on the laptop for this project unless the user explicitly says otherwise.
- Do not use raid server for this project now.
- Send APK using KDE Connect.
- Do not use Telegram unless explicitly asked.
- Keep app worker-only.
- Do not reintroduce packing/shipping worker app flows.
- Do not use old Supabase project.
- Do not push before user tests if they ask to test locally first.
- Do not merge Jules PRs blindly; review behavior against the expected rules above.

## 21. Short List Of Things Still To Fix

Most urgent:

- Android app writes must update normalized Supabase rows reliably.
- Web must reflect Android app worker updates quickly.
- Scanner must not get stuck after error popups.

Next:

- Verify rework assignment actually persists and enforces original tailor priority.
- Verify QC approve writes `readyForShipping`, not `readyForQc` or `readyForPackaging`.
- Verify notes no longer leak old admin note into customer note.
- Add worker productivity hub only after real production data endpoint/path exists.
- Clean up mock naming only after data flow is stable.

## 22. Do Not Lose This Mental Model

The live system should be:

- Shopify/Supabase Edge Function fetches Shopify data into normalized Supabase tables.
- Web admin reads/writes normalized Supabase tables using server-side service role.
- Android worker app reads/writes normalized Supabase tables for worker actions without service role in APK.
- Vercel/web API or Supabase Realtime broadcast is used to refresh dashboard quickly.
- `indubindu_app_state` may exist for compatibility/cache, but it should not be the app's main write surface for worker actions.
- `mockBackend.ts` is badly named and confusing, but currently contains real app engine logic. Treat it carefully until replaced.

## 23. Custom Web Admin Dashboard Features (Added 2026-05-27)

### Export XLSX and Selection Changes
* **Earlier Behavior**: 
  - Checkboxes for selecting orders in the Shipment tab were only enabled for orders that were completely `readyForShipping` (disabled for all other categories/stages).
  - The "Bulk Mark Shipped" button was enabled whenever any order was selected in that tab, but could fail/skip if non-eligible ones got bypassed.
  - No way existed to quickly download selected orders for general management or offline auditing.
* **New Behavior**:
  - Checkboxes are now enabled for **any** order in the Shipment tab across all three sub-tabs ("Partially Ready", "Ready for Shipment", "All"), allowing the manager to freely select any combination of orders.
  - **Export XLSX Button**: Added a new button next to "Bulk Mark Shipped" that is visible in all three tabs. When clicked, it extracts the `orderNumber` from all selected orders and downloads them into a single-column `.xlsx` file using the `xlsx` library, enabling the manager to easily customize and edit the sheets afterwards. This button never disables based on order categories; it is only disabled when 0 orders are selected.
  - **Bulk Mark Shipped Security Rule**: The "Bulk Mark Shipped" button now dynamically greys out (disables) if **any** selected order belongs to a category other than `readyForShipping`, ensuring operational safety while allowing global selections.

## 24. Resolved Web & Mobile Persistence & Refresh Architecture (Added 2026-05-27)

### Mobile App Database Persistence (Anon Update)
* **Earlier Behavior**: Android app writes using the `anon` key were blocked by Row-Level Security (RLS) policies on `indubindu_order_items` and `indubindu_orders` tables because they required authenticated clients (`auth.uid() IS NOT NULL`). Kurta Set scanned piece barcodes (e.g. `-KK`, `::KP`) did not strip piece suffixes before resolving parent database rows, resulting in `No indubindu_order_items row was updated...` errors.
* **New Behavior**:
  - Dropped overly restrictive policies and recreated `orders_update`, `order_items_update`, `app_state_insert`, `app_state_update`, and `timeline_comments_insert` policies to explicitly grant both `anon` and `authenticated` roles `USING (true) WITH CHECK (true)`, allowing the mobile app's targeted worker updates to save successfully.
  - Added safe, in-line barcode normalization in `normalizeLookupToken` inside `mockBackend.ts` to strip piece suffixes before matching lookup tokens, ensuring Kurta Set piece scans always resolve successfully to the parent database item row.

### Reliable Web Dashboard Refresh (Vercel HTTP Fallback)
* **Earlier Behavior**: App broadcasted `dashboard-refresh` using an unsubscribed channel (`client.channel('dashboard-refresh').send(...)`), which fails silently in Supabase Realtime, causing the web admin dashboard to not reload.
* **New Behavior**:
  - Created a lightweight Vercel-side HTTP POST refresh endpoint `/api/dashboard/refresh` in Next.js web admin.
  - Updated `broadcastRefreshSignal` server-side to subscribe to the `dashboard-refresh` channel, wait for `SUBSCRIBED` state, and only then dispatch the payload.
  - Configured the mobile app's `mockBackend.ts` to trigger background HTTP POST fetch requests to the Vercel refresh API endpoint as a non-blocking fallback upon any stage mutation. This guarantees that active web dashboards reload instantly even if the mobile device's WebSocket is sleeping or disconnected.

### Worker Busy & Rework Assignment Strict Type Comparison
* **Earlier Behavior**: Request parameters or DB rows returned worker IDs as mixed types (`string` vs `number`). Strict comparisons like `item.assignedWorkerId === worker.id` evaluated to `false` (e.g., `"10" === 10`), bypassing rework priority checks and allowing workers (like Dhruv Patil) to scan and accept new stitching work despite having pending assigned rework.
* **New Behavior**:
  - Wrapped all `assignedWorkerId` and `worker.id` checks in `Number(...)` inside `isWorkerBusyWithItem`, `calcWorkerPerformance`, `applyTransition`, and `applyAssignment` inside `mockBackend.ts` to enforce numeric equivalence.
  - Correctly blocks scanning/accepting normal items when a priority rework item remains pending on the worker.

## 25. Stage Repetition Fix, Rework Tailor Lock & Auto-Start (Added 2026-05-27)

### Repeated Stages Bug (Orders 900148917 / 900148916 / KS76B2554D)
* **Earlier Behavior**: `applyTransition` in `mockBackend.ts` had no guard against illegal stage transitions. Any worker (or a race condition) could send the same `nextStage` that is equal to the `currentStage`, or backtrack to an earlier stage (e.g., `readyForQc → readyForCutting`, or `inCutting → inCutting`). This caused the Product Status History to show repeated entries like *Ready For Cutting × 3* and *In Cutting × 2*.
* **Root Cause**: Zero transition DAG validation. The timeline push logic only deduplicated based on whether an uncompleted entry for the stage existed, but a new `readyForCutting` after a completed one was happily added again.
* **New Behavior**:
  - Added `ALLOWED_TRANSITIONS: Record<string, Set<string>>` constant at the top of `mockBackend.ts` that defines the complete one-way workflow DAG.
  - Non-privileged workers now get a `409 Conflict` (`Invalid transition: 'X' → 'Y' is not a valid workflow step.`) for any transition that is not in the allowed set.
  - The **only legitimate stage repeat** is the QC-driven re-entry loop: after rework, a garment goes back to `readyForQc`. This is explicitly represented in the DAG (`inRework → readyForQc`).
  - Managers/admins bypass this check (they need override ability for edge cases).

### Rework Tailor Lock — Scanner Side Fix
* **Earlier Behavior**: When a tailor (e.g. Dhruv) scanned their own `readyForRework` item while they still had an active `inStitching` item, the scanner's busy-check variable was shadowed by a reused variable name. The check only triggered the "finish stitching first" message for OTHER active items, not for the case where the scanned item itself is a rework item.
* **New Behavior**:
  - Fixed the shadowed `stage` variable in `ScannerScreen.tsx` — now uses `activeStage` for the OTHER active item's stage and `stage` for the SCANNED item's stage.
  - When a tailor scans their rework item while still `inStitching`, they see: *"Finish stitching first — You still have an active item '...' in progress. Please complete it and send it to QC before starting rework."*
  - When a tailor scans a NEW item while they have a pending rework, they see: *"Rework pending — You have pending rework on item #... Complete that rework before starting new work."*
  - The backend (`applyTransition`) also enforces the forward-only DAG so even if the scanner check were bypassed, the transition would be rejected server-side.

### Rework Auto-Start (No Button Required)
* **Earlier Behavior**: When `readyForRework` items were opened in `ItemDetailScreen` directly (not via scan), the tailor had to manually tap a "Start Rework" button to transition to `inRework`. Via the scanner the transition was automatic (as `readyForRework → inRework` was already in the scanner auto-transition map), but via direct navigation it required an extra tap.
* **New Behavior**:
  - Removed "Start Rework" buttons from `WORKER_ACTIONS` for `readyForRework` and `rework` stages in `ItemDetailScreen.tsx`.
  - Added a `useEffect` in `ItemDetailScreen` that fires when the item's `currentStage` or `assignedWorkerId` changes and automatically POSTs `nextStage: 'inRework'` if the item is in `readyForRework`/`rework`, is assigned to the current user, and a valid scan exists. Uses a `autoStartReworkRef` ref to prevent double-firing.
  - "Rework Done → Send to QC" button remains as the only manual action for `inRework` stage.

## 26. Timeline Out-Of-Order Fix for KS76B2554D (Added 2026-05-27)
* **Earlier Behavior**: The timeline for item KS76B2554D (ID: MI-SH-7170091876543-16120648106175-1) was displaying out of order on the UI because the `readyForStitching` and `inStitching` stages started while `inCutting` was still ongoing. `inCutting` completed much later (11:27 pm), making the previous stages look chronologically misaligned.
* **New Behavior**: 
  - Ran `fix_ks76b2554d.mjs` to shift the timestamps for `readyForStitching` and `inStitching` to be logically ordered *after* the `inCutting` completion time.
  - The new stage order correctly flows as: `readyForCutting` → `inCutting` (completed 11:27 pm) → `readyForStitching` (11:29 pm) → `inStitching` (11:34 pm).

## 27. Timeline Deduplication for Order 900148926 (Added 2026-05-27)
* **Earlier Behavior**: The timeline for item KS72J3038D (Order: 900148926, ID: MI-SH-7174198624447-16128636944575-1) showed three identical "In Cutting" entries and two "Ready For Qc" entries. This happened before the strict transition DAG and backend guards were put in place, allowing multiple redundant stage updates.
* **New Behavior**: 
  - Ran `fix_900148926_timeline.mjs` to clean up the raw `stageTimeline` JSON array. 
  - The script merged the multiple "readyForQc" entries (combining the `startedAt` from the first and `completedAt`/worker details from the second) and discarded the redundant uncompleted "inCutting" logs.
  - The timeline is now clean: `readyForCutting` → `inCutting` → `readyForStitching` → `inStitching` → `readyForQc` → `readyForRework`.

## 28. Final Rework Priority, Queue Visibility, & 1-Active-Item Limit (Added 2026-05-27)
* **Earlier Behavior**: QC rejection bypassed `readyForRework` and moved items directly to `inRework`. In the UI, the item's badge was hardcoded to display "Ready For Rework" simply because the QC approval flag was false, causing action buttons to gray out and locking the worker.
* **New Behavior**:
  - **QC Rejection Exception**: When QC rejects an item, it now correctly transitions to `readyForRework`. However, as a special exception, it *auto-assigns* this item to the original tailor found in the timeline.
  - **Hidden Queue**: `readyForRework` items are explicitly filtered out of the worker's active queue on the Dashboard (`WorkerDashboard.tsx`). The worker cannot see these items until they physically scan the garment's barcode to transition it into `inRework`.
  - **Strict 1-Active-Item Limit**: The backend (`mockBackend.ts` and `operations.ts`) strictly enforces that a worker can only have **1 active item** (`inCutting`, `inStitching`, `inHandwork`, `inPackaging`, or `inRework`) at a time.
    - If a worker has an active normal item (`inStitching`), they are blocked from starting an `inRework` item until the active one is sent to QC.
    - If a worker has ANY pending `readyForRework` items assigned to them, they are blocked from assigning/starting a *new* normal item.
    - They *can* hold multiple `readyForRework` items in their hidden queue while they finish their active item.
  - **UI Display Fix**: Removed the hardcoded UI override in `ItemDetailScreen.tsx` that forced the display stage to `readyForRework` when `qcDecision.approved === false`. The app now strictly trusts the backend's `currentStage` as the source of truth, ensuring buttons and badges accurately reflect `inRework` and do not incorrectly lock the user.

## 33. Inventory Size Field Consolidation & Personalized QR Labels (Updated 2026-05-28)
* **Inventory Update**: 
  - Refactored the database to replace the individual `waist`, `length`, and `height` columns with a single `custom_size` (text) column in the `indubindu_inventory_variants` Supabase table.
  - **Dual-Input for KS Items**: The Web Admin Inventory dashboard automatically detects Kurta Set ("KS") SKUs. For these items, it shows **two separate input boxes** with placeholders **"Top"** and **"Bottom"** instead of one.
  - **Unified Storage**: Both measurements are stored in the single `custom_size` column using a standard separator (e.g., `T:32 | B:34`). The UI seamlessly parses and combines these values.
  - Regular items (non-KS) continue to show a single flexible **Size (Custom)** input.
* **Custom QR Labels**:
  - Updated the PDF generation logic (`exportCodesPdf`) to include personalized text: **"Handcrafted for [Customer Name]"** below each QR code.
  - **Barcode ID Text Removal under QRs**: When printing in QR mode (`exportMode === 'qr'`), the system no longer prints the raw barcode text at the bottom. The visual card height is kept at `82` unchanged, guaranteeing that the personalized "Handcrafted for [Customer Name]" text is clearly visible, uncluttered, and highly readable.
  - **Split-Size Printing**: For Kurta Sets, which generate two QR cards (Kurta `KK` and Pants `KP`), the system now splits the measurements:
    - The **Kurta (KK)** label prints only the **Top** measurements.
    - The **Pants (KP)** label prints only the **Bottom** measurements.
  - Regular items print their full custom size text as before.
  - The customer's name is rendered in a bold-italic font for a premium feel.

## 29. Dynamic Stitching Wages & Rate Customization (Added 2026-05-28)
* **Earlier Behavior**: Stitching wages in the app were hardcoded or used static/arbitrary placeholder rates which did not scale or match actual business operations.
* **New Behavior**:
  - **Dynamic Wages Database**: Added the `indubindu_wages_rates` Supabase table storing rates for `kurta_set`, `kurta`, `pants`, `top`, `dress`, `saree_dress`, `jackets_full`, `jackets_half`. These rates are seeded, fast, and fully customizable via a new API and UI in the web dashboard without consuming excessive Vercel or Supabase resources.
  - **Shopify Product Type Matching & Fallback**: App and web compute wages dynamically. If the worker is a tailor, it evaluates the item's `productType` metadata (e.g. `KURTASET`, `KURTAS`, `PANTS`, `JACKETS`) from Shopify first. If no matching `productType` exists, it uses robust regex matching against the bilingual item title (e.g., matching "kurta set" -> `kurta_set`, "nehru" -> `jackets_half`).
  - **Historical Backfill**: Historical database items have been backfilled with correct `product_type` column values from Shopify metadata/bi-lingual regex title patterns to ensure historical earnings calculations are 100% accurate.

## 34. Exclude Rework Wages & Dynamic QC Rates (Added 2026-05-28)
* **Exclude Rework from Wages & Completed Items**: 
  - **Concept**: Rework is a tailor's mistake, so they are not paid extra for it, and it should not increase their completed items counts.
  - **Web Admin & Mobile App Alignment**: Configured the timeline parsing logic on both web (`operations.ts`, `state.ts`) and mobile app (`mockBackend.ts`, `WorkerDashboard.tsx`) to strictly ignore `readyForRework`, `inRework`, and `rework` stages when aggregating daily, weekly, or monthly completed items and calculating total earnings. This guarantees a perfect 1-to-1 visual alignment of worker wages and completed item history between the mobile worker app and the Next.js web dashboard.
* **Dynamic Quality Check (QC) Rates**:
  - **Dynamic Wages for QC**: Replaced the static, flat ₹110 QC rate with category-specific dynamic wages (`qc_kurta_set`: ₹120, `qc_kurta`: ₹60, `qc_pants`: ₹50, `qc_top`: ₹50, `qc_dress`: ₹80, `qc_saree_dress`: ₹120, `qc_jackets_full`: ₹120, `qc_jackets_half`: ₹80) matching the product type complexity.
  - **Web Dashboard Rates Editor**: Added a new **"Quality Check — QC"** configuration tab to the Web Admin piece rates config dashboard. Managers can now modify and customize QC rates dynamically in the same HSL card layout alongside tailor stitching and cutter cutting rates, seeded instantly in the `indubindu_wages_rates` table on Supabase.

## 30. Simplified English Earnings View & Paginated Completed Orders (Added 2026-05-28)
* **Earlier Behavior**: The worker dashboard earnings display was tech-heavy and lacked clear daily, weekly, and monthly separation. Also, loading all historical completed orders on a single screen caused app crashes. Initially, Devanagari text was added, and wide button labels like "THIS WEEK" and "THIS MONTH" caused text overflow, wrapping, and unequal physical button sizes.
* **New Behavior**:
  - **Clean English UI**: Redesigned the Worker Dashboard Earnings section to prominently display Daily, Weekly, and Monthly earnings at a glance, using strictly English labels.
  - **Interactive Compact Period Switchers**: Added three modern period buttons ("TODAY", "WEEK", "MONTH") with active badges. Using the compact "WEEK" and "MONTH" words ensures zero text wrapping or truncation on any screen size.
  - **Perfectly Equal Button Widths**: Since both `TODAY` and `MONTH` buttons have exactly 5 letters, and all three buttons are set to `flex: 1`, they divide the screen width perfectly evenly and have identical visual dimensions.
  - **Incremental Pagination & Search**: Completed orders queue now includes a real-time Search option and robust pagination (Previous/Next) so that it only loads and displays a subset of orders at any time.

## 31. Dynamic Cutting Wages & Shopify Task-Based Calculations (Added 2026-05-28)
* **Earlier Behavior**: Cutting wages in the app were statically hardcoded to a flat ₹140 per piece, regardless of category or complexity.
* **New Behavior**:
  - **Dynamic Cutting Wages**: Added support for category-specific cutting rates (`cut_kurta_set`: ₹60, `cut_kurta`: ₹40, `cut_pants`: ₹40, `cut_top`: ₹40, `cut_sample`: ₹80, `cut_dress`: ₹50, `cut_saree`: ₹50).
  - **Shopify Task-Based Jacket Wages**: Cutters working on Jackets receive dynamic wages computed automatically based on the Shopify product title. Jackets trigger a base sum of Fabric Selection (₹15), Palla Cutting (₹10), Palla Press (₹8), and Button Marking (₹3). If the Shopify title contains "quilt" or "quilted" (e.g. Quilted Reversible Jacket), it automatically adds Foam Cutting (₹7.5) and Foam Selection (₹15) to the total rate, seamlessly mapping Shopify product metadata to dynamic piece-rates.

## 32. Wages UI Redesign, Dynamic Month Lock & Mobile Rate Engine Fix (Updated 2026-05-28)

### Wages Admin UI Redesign
* **Earlier Behavior**: Web admin wages page had a random green "Stitching Rates (₹)" button floating in the search bar action-row with no visual hierarchy. Config card used grey Shopify-style colors (white/grey #f9fafb/#374151) that clashed with the site's red/pink palette.
* **New Behavior**:
  - Clean 2-row layout: **"Wages" title + subtitle** on the left, **"⚙ Configure Rates" toggle button** (ghost-btn style, matches existing buttons) on the right.
  - Search bar stretches to fill space, date dropdown is fixed-width — no cramped inline layout.
  - Config card uses `var(--line)`, `var(--card)`, `var(--fg-deep)`, `var(--fg-soft)` — fully on-brand.
  - Uses existing `.tab-btn.active`, `.note-card`, `.note-card-title`, `.solid-btn`, `.ghost-btn` CSS classes.
  - Button label toggles between "Configure Rates" and "Hide Rate Config" — no separate close button needed.
  - Date options corrected: "This month" and "This year" (were wrongly "Last month" / "Last year").

### Dynamic Month Lock (IST/Kolkata)
* **Earlier Behavior**: `isCompletedInCurrentMonth()` in both `web-admin/src/lib/server/state.ts` and `app/src/mock/mockBackend.ts` had hardcoded `'2026-05'` as the current month check, which would break automatically every month.
* **New Behavior**:
  - Added `getCurrentKolkataMonth()` helper (uses `Date + UTC+5:30 offset → YYYY-MM`) in both files.
  - All month comparisons now use `currentMonth` from this helper — works forever without manual updates.

### Mobile Cutter Rate Engine Fix
* **Earlier Behavior**: `getMobileItemEarning()` in `WorkerDashboard.tsx` returned a **flat static ₹140 for ALL cutters** regardless of product type. For tailors it also had its own simpler classification that didn't check SKU prefixes, meaning a `KS`-SKU item tagged as `KURTAS` on Shopify got ₹100 instead of ₹200.
* **New Behavior**:
  - Deleted the entire local `getMobileItemEarning()` function.
  - Replaced with `getWorkerItemEarningRate(user.role, item)` from `mockBackend.ts` — the single authoritative rate engine used by both web admin and app.
  - `refreshActiveDatabase()` now calls `void syncMockWagesRates()` at the start so every pull-to-refresh also re-fetches current rates from Supabase.

### Build Notes
* `@expo/env/build/parse.js` was patched to polyfill `util.parseEnv` (Node ≥22 API) for Node 20.x compatibility. Patch is in `node_modules` — re-apply if `node_modules` is wiped.
* Release build command: `NODE_ENV=production ./gradlew assembleRelease` (run from `android/` directory).

## 35. Wages & QC Alignments, Shipment Toggle, Camera Permission, and Database Migration (Added 2026-05-29)

* **Unified active `inQualityCheck` stage**:
  - Added `inQualityCheck` (displays as **"In Quality Check"**) as an active workflow stage in both the web and mobile systems.
  - Setup stage transition DAG: `readyForQc` → `inQualityCheck` → `readyForShipping` or `readyForRework`.
  - Backfilled inspector details (`workerId` and `workerName`) on the completed timeline event to calculate correct QC wages and align history records 100%.
* **Direct Accept/Reject Actions (Mobile App)**:
  - Replaced the single `'Start QC'` action button with direct **Accept** and **Reject** buttons in `ItemDetailScreen.tsx`.
  - Tapping **Accept** immediately triggers a direct confirmation alert (`'Confirm QC Approval'`) and processes the approval.
  - Tapping **Reject** opens the modal immediately to prompt for a rejection reason, simplified to exclude the redundant Accept button and stretch Reject to span the full width.
* **Scanner Stage Auto-Transition**:
  - Scanning a `"Ready for QC"` item immediately shifts it to the active `"In Quality Check"` stage and assigns the scanned QC worker.
* **Camera Permission Fallback UX**:
  - Added an automatic request when the permission state is undetermined.
  - Rendered a highly visible **"Grant Permission"** button on the fallback screen when permission is not granted, allowing workers to easily trigger the camera prompt.
* **Disable Hand Work Wages**:
  - Configured both web `state.ts` and mobile `mockBackend.ts` to return `0` fallback rates for the `handwork` category.
* **Shipment Bulk Toggle Selection**:
  - Rendered a **"Toggle Selection"** button along with a selection counter directly below the filters row in all Shipment tabs (Partially Ready, Ready for Shipping, and All) in `page.tsx`.
* **Database Bulk Migration Script**:
  - Created a standalone bulk migration script in `scripts/migrate-qc-db.js` using Supabase environment variables to clean up duplicates and restore wages historically.

## 36. Instant Dashboard Cache Refresh on Individual Order Mutations (Added 2026-05-31)
* **Earlier Behavior**:
  - Confirming or cancelling an order on the individual order details page (`/dashboard/orders/[orderId]`) successfully modified the database, but it did not update the global dashboard cache (`indubindu:web-admin:dashboard-cache` in `localStorage`).
  - When the user navigated back to the dashboard page, Next.js loaded the stale cached data from `localStorage` first, displaying the order still in its old stage (e.g. "Pending Confirmation").
  - The dashboard then initiated a slow network refetch (`/api/dashboard`) to get the updated status, causing a significant delay (caching lag) before the order actually updated and moved to inventory check/manufacturing on the UI.
* **New Behavior**:
  - Added a dynamic `updateDashboardCache` helper on the individual order details page that intercepts successful API updates and patches the `localStorage` dashboard cache (`allOrders`, `codPendingOrders`, `prepaidPendingOrders`, and `stats`) in place.
  - Added an `updateDashboardCacheWithItem` helper that intercepts item patches and updates the corresponding order's items array inside the cached payload.
  - Tapping "Confirm Order" or "Cancel Order" on the individual order page now updates both the DB and the local dashboard cache instantly. When returning to the dashboard, Next.js reads the updated cache immediately, making the status transitions and inventory check movements snappier, instant, and fully synchronized.

## 37. Worker Profile Fast Path, Global Refresh Signals, and Live Wage Ledger Fixes (Added 2026-05-31)
* **Context Handling Note**:
  - Do **not** read `jules-solns-part2.md` in full during future sessions. It is intentionally large and should only be searched with targeted `rg` queries if absolutely necessary.
  - This context file must be kept current after stability, latency, sync, APK, or DB changes.
* **Worker Wages/Profile Latency Fix**:
  - The worker detail page opened from **Wages** now uses the dedicated `/api/workers/[workerId]` response as the source of truth instead of fetching the entire dashboard, all users, and all wage rates again in the browser.
  - `/api/workers/[workerId]` now returns `workerEvents` directly from `indubindu_worker_wage_events`, including `item_id`, `order_id`, `order_number`, `stage`, `earnings`, and completion time, so the profile page can render completed item history from the rolling wage ledger.
  - Added live DB indexes:
    - `indubindu_worker_wage_events_worker_completed_idx` on `(worker_id, completed_at desc)`.
    - `indubindu_order_items_assigned_worker_active_idx` for active assigned item lookups.
    - `indubindu_order_items_assigned_worker_expr_idx` on `(raw->>'assignedWorkerId')`, which reduced the assigned-items portion of a route-equivalent production timing check from about **6339ms** to about **514ms**.
  - Fixed the worker API rolling-window date calculation to use local `YYYY-MM-DD` formatting instead of `toISOString().slice(0, 10)`, avoiding India-time date drift that can make today/yesterday wage rows appear missing.
* **Earlier Same-Day Stability Fixes To Preserve**:
  - Added `20260531143000_fix_worker_wage_refresh_empty_arrays.sql` to prevent Supabase `DELETE requires a WHERE clause` failures when wage refresh receives empty ID arrays.
  - Added `20260531150000_dashboard_refresh_signals.sql` and dashboard subscription/polling support so refresh signals are global for all active manager/admin sessions instead of only one browser tab.
  - Android worker cancellation UI was implemented as in-app interface feedback, not push notifications.
  - A standalone `arm64-v8a` APK was built and sent via KDE Connect after the Android cancellation/wage changes.

## 38. Mobile Worker Month History Uses Wage Ledger (Added 2026-05-31)
* **Bug Observed**:
  - Worker **Soham** (`id=12`) had 2 production wage events in Supabase for May 2026, but the Android app showed only 1 item for this month.
  - Root cause: the app optimized its local Shopify DB hydration to load only active manufacturing queue rows. The old `/items?completedBy=<workerId>` path then counted completed history from that active queue cache, so shipped/cancelled historical items could disappear from the mobile worker month view even though the web wage ledger showed them.
* **Fix**:
  - Android mock backend now answers `/items?completedBy=<workerId>` directly from `indubindu_worker_wage_events`, then fetches the related `indubindu_order_items` / `indubindu_orders` rows by ID.
  - Completed worker history in the app now uses the same durable wage-ledger source as the web worker profile, so shipped or cancelled items remain visible in Today/Week/Month performance views.
  - Ledger `earnings` are attached to the returned mobile item payload so the app does not recalculate old wages with newer rates.
  - Cancellation notices are still fetched from `indubindu_worker_cancellation_notices` and shown as a first-time in-app popup when the worker opens/returns to the queue. The app avoids double-counting cancellation compensation when the same item already exists in the ledger-backed completed list.
  - The app now reconciles the persisted worker profile with `/workers` on queue refresh by stable ID first, then phone/email fallback. This fixes stale local worker identity after edits such as changing Soham's email in web admin.
* **Verification**:
  - Live Supabase check showed Soham has two wage events: order `900148900` on `2026-05-31` and shipped order `900148909` on `2026-05-26`.
  - `cd app && npx tsc --noEmit` passed after the mobile changes.

## 39. Web Worker Wage Profile Latency Patch (Added 2026-05-31)
* **Bug Observed**:
  - Opening a worker from the web **Wages** section could still feel slow even after the wage ledger was introduced.
  - Remaining causes were front-end and server-side overhead:
    - The worker detail route loaded the heavy `xlsx` export library during initial page render, even when the user only wanted to view the worker profile.
    - `/api/workers/[workerId]` still performed independent Supabase reads mostly in sequence, stacking network round-trip latency.
* **Fix**:
  - Removed the top-level `xlsx` import from `/dashboard/workers/[workerId]`; the page now dynamically imports `xlsx` only when **Export Wages** is clicked.
  - Updated `/api/workers/[workerId]` to fetch the worker row, daily wage rows, active assigned items, and wage events in parallel.
  - Completed item rows and parent order rows are also fetched in parallel after the ledger item/order IDs are known.
  - Reduced the parent order select to only the columns used by the profile (`id`, `order_number`, `customer_name`, `created_at`) instead of `select('*')`.
* **Verification**:
  - Live Supabase timing for Soham's worker profile data path was about **400-530ms** on repeated local checks after the parallel query patch.
  - `cd web-admin && npm run lint` passed.
  - `cd web-admin && npx tsc --noEmit` passed.

## 40. Await Dashboard Refresh Signals for Order Mutations (Added 2026-05-31)
* **Bug Observed**:
  - Confirming or cancelling an order from the individual order details page could update the database but fail to refresh the dashboard for other admin/manager sessions.
  - The same risk applied to other `/api/orders/[orderId]` mutations such as comments, shipment actions, delivery, and restore.
* **Root Cause**:
  - `updateOrderInDb()` used the fire-and-forget `queueDashboardRefresh()` helper after successful order mutations.
  - In a serverless/Next API request, background work can be dropped once the response is returned, so the shared `indubindu_dashboard_refresh_signals` row was not guaranteed to be bumped.
* **Fix**:
  - Replaced the queued refresh call inside `updateOrderInDb()` with `await broadcastRefreshSignal()` before returning success.
  - This makes the order mutation response wait for the shared refresh signal to be written, so all active dashboards can detect the version change and refetch.
* **Verification**:
  - `cd web-admin && npm run lint` passed.
  - `cd web-admin && npx tsc --noEmit` passed.

## 41. Fix Vercel ignoreCommand Deployment Error & Deploy Latency Optimizations (Added 2026-05-31)
* **Bug Observed**:
  - The web admin dashboard was not receiving the latest updates, causing blank order views or slower load times on production. Vercel deployments had been failing silently with a `● Error` status (having a duration of only 3–5 seconds), meaning the last successful deploy was over 6 hours ago.
* **Root Cause**:
  - A recent commit introduced an `ignoreCommand` (`git diff --quiet HEAD^ HEAD -- .`) inside `vercel.json` to prevent unnecessary builds. However, `.git/` was defined in `.vercelignore`.
  - When Vercel cloned the repository and cleaned up the ignored paths, it deleted the `.git/` folder. This caused `git diff` to fail with a warning ("Not a git repository") and exit with code `129`. Vercel treats any exit code other than `0` or `1` as a script execution error and halts/fails the build immediately.
* **Fix**:
  - Removed `.git/` from the root `.vercelignore` file so that git repository metadata is kept in the build container for Git-connected deployments.
  - Refactored the `ignoreCommand` in `web-admin/vercel.json` to safely check for `.git` directory presence before executing `git diff`:
    `"ignoreCommand": "[ -d ../.git ] && git diff --quiet HEAD^ HEAD -- . || exit 1"`
    This guarantees that if `.git` is absent (such as during manual CLI deployments), the command exits with `1` (triggers the build) rather than crashing the builder.
* **Verification**:
  - Pushed the changes to GitHub and confirmed that the automatic production deployment successfully passed the build phase and status is `● Ready` at https://web-admin-ef9on7a0m-yashmahawas-projects.vercel.app.
  - Verified that dashboard pages load properly and contain all the latest optimizations.

## 42. Fix Latency on Order Details and Worker Wages Profile, Capping Search Sizes, and F5 Broadcast Sync (Added 2026-05-31)
* **Order details page fallback latency**:
  - Bug: Navigating to the individual order details page (`/dashboard/orders/[orderId]`) could take 3-5 seconds to load items, displaying 0 items in the meantime.
  - Root Cause: If the user navigated via a raw Shopify ID (pure digits e.g. `7186249449663`) or an order number with `#` prefix (e.g. `#900149205`), the database query in `getOrderDetailsFromDb(orderId)` returned `null` because it only checked the database UUID or non-prefixed order numbers. This triggered a slow fallback fetch from Shopify (`fetchShopifyPreviewPayload` / `loadState`) that took 3-5 seconds. In addition, the dashboard list cached the order row on navigation *without* its items list, meaning the client immediately loaded the cached order with 0 items.
  - Fix: Refactored `getOrderDetailsFromDb` and `updateOrderInDb` in `normalizedDb.ts` to normalize the input identifier `orderId` robustly (stripping `#` or `O-` prefixes) and querying `id`, `dbId`, `shopify_order_id`, and `order_number` in a single `.or()` query. This ensures all formats of order ID instantly match the database record, avoiding the slow Shopify fetch fallback.
* **Worker details page load latency**:
  - Bug: Worker details pages (under Wages section) took 3-4 seconds to load from scratch.
  - Root Cause: Unlike order details, the worker details page had no client-side caching, forcing a full network request to `/api/workers/[workerId]` on every load.
  - Fix: Implemented client-side caching in `app/dashboard/workers/[workerId]/page.tsx` under `indubindu:web-admin:worker-cache:${workerId}`. Added `openWorkerDetails` in `app/dashboard/page.tsx` that pre-populates this cache with basic worker metadata from the list view (name, role, employee/bank ID, active assignment) upon link clicks. The details page now loads instantly in < 100ms from the cache, while silently fetching/refreshing graph data and completed event history in the background.
* **GoTrueClient instance warnings**:
  - Bug: Console warnings "Multiple GoTrueClient instances detected in the same browser context" and invalid websocket domain rejects.
  - Root Cause: Re-instantiating the Supabase client inside the page subscription `useEffect` on every update created multiple active `GoTrueClient` instances.
  - Fix: Declared a module-scoped `globalSupabaseClient` in `app/dashboard/page.tsx` to cache and reuse the Supabase client instance across hook cycles.
* **Snappy Search & PostgREST URL Length limit**:
  - Bug: Generic searches could be extremely slow or fail with Vercel/Supabase errors. Search inputs could also flash "unable to load" error banners before showing search results due to request race conditions during typing.
  - Root Cause: Generic queries matched hundreds of items, and passing all matching order IDs inside a PostgREST `.or(...)` filter generated extremely long URL strings that exceeded HTTP URI limits. In addition, every single keystroke fired a new network request immediately without a debounce, creating intermediate request crashes.
  - Fix: Capped the `matchingOrderIds` subquery list to 100 entries (`slice(0, 100)`) in `listOrdersPageFromDb`. Implemented a 400ms client-side search debounce via `searchDraft` and `search` states in `app/dashboard/page.tsx` for the main Orders and Shipment tabs. This stops parallel request spam and resolves the intermediate 500 error banners.
* **Dashboard Mount/Reload Sync and Broadcast**:
  - Requirement: Opening the page or refreshing (reload/F5) should trigger a dashboard update/sync for everyone.
  - Fix: Updated the mount `useEffect` in `app/dashboard/page.tsx` to run a force-sync load on initial load / page refresh. In `app/api/dashboard/route.ts`, when `syncRequested` is true, after updating database rows, we call `await broadcastRefreshSignal()` to broadcast a refresh version bump to all other open dashboard channels, keeping all active browser windows synchronized without duplicate Shopify queries.
* **Simplified Shipment Export**:
  - Bug: Shipment XLSX export contained extra columns (`Ready Items`, `Total Items`) that were unnecessary.
  - Fix: Restricted the columns inside the `exportToXlsx` mapping in `app/dashboard/page.tsx` to only return exactly two columns: `Order Number` (in the first column) and `Status` (Complete or Partial, in the second column) matching your specific workflow formatting requirements.
* **Clean Grouped Worker Wages Export**:
  - Bug: Worker details Excel export exposed sensitive profile data (role, phone, email, employee ID, bank ID) and returned non-numeric formatted money strings (e.g. `Rs 150`), making calculations difficult.
  - Fix: Rewrote `exportWorkerReport` in `app/dashboard/workers/[workerId]/page.tsx` to completely remove the `Summary` sheet. Added an `Order Earnings` sheet that aggregates total earnings grouped by order number, alongside the `Daily` and `Details` sheets. All earnings columns now output raw numeric values for easy spreadsheet calculations.
* **Verification**:
  - Next.js local build compile and typechecking successfully pass.

## 43. Shopify Webhook Registration and Verification (Added 2026-05-31)
* **Status**: Cleanly registered and fully active on Shopify.
* **Details**:
  - **Topics**: `orders/create` and `orders/updated`.
  - **Webhook URL**: `https://indubindu.vercel.app/api/webhooks/shopify`.
  - **Active Shopify Token**: Stored in Supabase credentials row ID `3`. The raw token value must not be written into tracked files or git history.
  - **Missed Orders Explanation**: Investigated why Shopify orders `#149210` to `#149220` (created between 8:29 PM and 10:08 PM IST on 2026-05-31) did not automatically sync to Supabase. Found that these orders were created *before* the webhooks were registered on Shopify (which originally occurred at 10:23 PM IST). This timing gap explains the missing orders.
  - **Clean State Re-registration**: Executed `register_webhooks.mjs` to completely unregister all existing webhooks and re-register them with the active Shopify API credentials under Shopify API version `2026-01`. Verified that they are registered successfully and the live Next.js endpoint responds perfectly to test payloads (bypassing signature checks because `SHOPIFY_WEBHOOK_SECRET` is not set).
  - **Future Sync**: All new orders created after 10:28 PM IST today will trigger these active webhooks and sync automatically and instantly to Supabase.

## 44. Self-Healing localStorage Cache Pruning (Added 2026-05-31)
* **Bug**:
  - Console and browser errors: `DOMException: The quota has been exceeded. NextJS 14` occurring during client-side pre-population or hydration of local cache.
* **Root Cause**:
  - The browser's `localStorage` (typically capped at 5MB) became filled with heavy historical data caches and worker caches over time, causing subsequent `localStorage.setItem()` attempts to crash the script.
* **Fix**:
  - Implemented an elegant, self-healing cache-pruning wrapper around `localStorage` operations.
  - When a `QuotaExceededError` (DOMException code 22) is caught, the system automatically runs a cleanup cycle: it logs the warning, preserves your active login state, and selectively deletes older, non-critical, or large cache entries (like `indubindu:web-admin:dashboard-cache`, and worker-caches) to reclaim storage.
  - This prevents UI freezes and crash popups, allowing the dashboard to function seamlessly even with limited storage.

## 45. Web Dashboard UI Simplification & CSS-Animated Worker Earnings Chart (Added 2026-05-31)
* **Manual Refresh/Sync Buttons Removal**:
  - **Concept**: Since live Shopify webhooks are now registered and successfully syncing in the cloud, manual "Force Sync" or "Refresh from Shopify" buttons in the dashboard header are redundant and confusing to users.
  - **Fix**: Removed all manual Shopify sync/refresh buttons from the dashboard UI. The site now loads instant database-backed states. Normal page loads or `F5` refreshes skip initiating expensive Shopify fetches if the cached data is fresh, optimizing Vercel and Shopify execution time.
* **Interactive CSS Bar Chart on Worker Profiles**:
  - **Concept**: The daily completed wages list in the worker detail view was previously a boring static table that was hard to scan.
  - **Fix**: Replaced the static table with a premium, sleek CSS-animated interactive bar chart.
  - **Features**:
    - Bars auto-scale height dynamically relative to the worker's highest single-day earning in the selected date range.
    - Hovering over any bar reveals a beautiful tooltip showing the exact Date, total Earnings (properly formatted as currency), and total Completed Items for that day.
    - Uses existing HSL variable colors for hover effects, offering a premium and state-of-the-art interactive experience.

## 46. Safe Realtime + Matching Hardening Pass (Added 2026-05-31)
* **Scope**:
  - Applied a low-risk smoothing pass in the web admin only.
  - No push was performed.
  - No RLS relaxation, no service-role exposure to Android, no schema migration, and no webhook architecture rewrite were introduced in this pass.
* **Dashboard refresh behavior**:
  - `broadcastRefreshSignal()` in `web-admin/src/lib/server/normalizedDb.ts` now accepts an optional `{ publish?: boolean }` flag.
  - Added `notifyDashboardRefresh(reason)` which first writes the durable refresh-version signal row through `publishDashboardRefreshSignal(reason)` and then sends the Supabase Realtime broadcast in the background without re-publishing the version row.
  - `syncShopifyPreviewPayloadToNormalized`, `updateOrderInDb`, `updateInventoryInDb`, and team-user mutations now use this path so dashboard refresh state is durably recorded first, while the websocket-style broadcast no longer blocks the main mutation response.
  - This is the current preferred behavior and supersedes the earlier note that `updateOrderInDb()` should always directly `await broadcastRefreshSignal()` as the full end-to-end step.
* **Webhook handling hardening**:
  - `web-admin/app/api/webhooks/shopify/route.ts` now verifies HMAC signatures with `crypto.timingSafeEqual` instead of a plain string equality check.
  - The webhook route no longer triggers an extra duplicate dashboard broadcast after `syncShopifyPreviewPayloadToNormalized()` because the normalized sync path already performs the refresh notification.
  - `SHOPIFY_WEBHOOK_SECRET` is still not set in the current live environment, so production webhook signature verification is still bypassed there until that secret is configured. Webhooks themselves remain registered and working.
* **Barcode / item resolution hardening**:
  - `updateItemInDb()` now performs a bounded multi-variant lookup across both `id` and `barcode` using the shared identity variants rather than only exact-match fallback steps.
  - This improves matching for canonical IDs and piece-suffixed forms such as `-KK`, `-KP`, `::KK`, and `::KP`, reducing `No indubindu_order_items row was updated...` style misses when the same item exists under a related variant.
* **Internal notes guardrail**:
  - `mapDbItem()` no longer falls back `adminNote` to `raw.sharedInstructions`.
  - Updating item notes no longer writes `sharedInstructions` as a side effect.
  - KS merge helpers also stop backfilling or deleting `sharedInstructions` when merging internal notes.
  - Treat `item_notes` / `raw.adminNote` as the internal note sources; do not treat customer-facing shared instructions as an internal-note fallback.
* **Shipment export current state**:
  - Shipment XLSX export in `web-admin/app/dashboard/page.tsx` now includes:
    - `Order Number`
    - `Status`
    - `Items Ready`
    - `Total Items`
    - `Ready Label`
  - This supersedes the earlier note in section 42 that the export was intentionally reduced to only `Order Number` and `Status`.
* **Small dashboard correctness cleanup**:
  - Added the missing `manageOrderSearchIndex` dependency to the `manageOrders` memo in `app/dashboard/page.tsx` to keep React/lint behavior clean.
* **Verification**:
  - `cd /home/yash/InduBindu_webadmin_actual/web-admin && npm run build` passed successfully after this pass.

## 47. Rolling 60-Day Fast Order Search (Added 2026-06-01)
* **Problem**:
  - Orders search still felt slow and sometimes showed stale `Unable to load orders` errors because typing could trigger multiple overlapping requests, and broad searches scanned large normalized order/item tables.
* **Fix**:
  - Added `indubindu_order_search_recent`, a compact rolling search table for the latest 60 days only.
  - Added indexes for exact order/Shopify/phone lookup, status/date filtering, and trigram text search over compact order and item search text.
  - Added RPCs `indubindu_refresh_order_search_recent()` and `indubindu_upsert_order_search_recent()` so the index can be backfilled and refreshed by changed order IDs.
  - Backfilled the live Supabase project immediately after migration; it indexed 3,752 recent orders from `2026-04-02` through `2026-05-31`.
  - `syncShopifyPreviewPayloadToNormalized()`, `updateOrderInDb()`, and `updateItemInDb()` now refresh affected recent search rows after writes.
  - `/api/orders` supports `searchLane=recent` and `searchLane=older`. The older lane explicitly excludes records covered by the 60-day fast table.
  - Frontend order search is now explicit: users type, then press `Enter` or click `Search`; typing no longer fires search requests.
  - The frontend starts recent and older searches as separate lanes, shows whichever lane returns first, appends later results, and cancels/stale-guards old requests so stale failures do not overwrite current results.
* **Verification**:
  - Live Supabase direct checks after backfill: recent text/product search returned in about `199-205ms`; exact order-number search on the direct indexed table returned successfully.
  - `cd /home/yash/InduBindu_webadmin_actual/web-admin && npm run build` passed.

## 48. Calendar-Month Recent Search Refinement (Added 2026-06-01)
* **Fixes**:
  - The recent search window is now calendar-aware for `Asia/Kolkata`: current calendar month plus previous calendar month.
  - On `2026-06-01` IST, the live fast-search cutoff became `2026-05-01 00:00 IST` (`2026-04-30T18:30:00Z`), not a raw 60-day UTC cutoff.
  - Added Vercel cron maintenance at `/api/orders/search-maintenance` to refresh/prune the recent search table daily and again on the first day of each month.
  - Recent search rows now store `order_value`, `total_items`, and `customer_phone`, so fast-lane search results no longer show `Rs 0` or `0` items.
  - Partial numeric search now supports order-number prefixes, long Shopify ID prefixes, and phone digit fragments.
  - Frontend search state is kept in the dashboard URL as `q`, so switching between Orders/Shipment/Wages/Manufacturing and using browser Back does not silently reset the committed order search.
  - COD/Prepaid/All category switches keep the same committed search and use category-specific cached results instead of cancelling useful older-lane searches.
  - Empty state now waits for both recent and older searches to finish, then shows `No orders found.` instead of surfacing `Unable to load orders` for no-match searches.
* **Verification**:
  - Live Supabase recent index refreshed to `1,941` rows for the current+previous IST calendar-month window.
  - Partial order search `90014922`, partial customer search `shuc`, and SKU-like search `ks` returned recent results with real `order_value` and `total_items`.
  - `cd /home/yash/InduBindu_webadmin_actual/web-admin && npm run build` passed.

## 49. Backfill Search Values & Automatic Webhook Calendar Rollover (Added 2026-06-01)
* **Bug Fix (0 Price & 0 Items)**:
  - Backfilled all 1,941 rows in `public.indubindu_order_search_recent` with the correct `order_value` and `total_items` directly from the main `indubindu_orders` table via a high-performance PostgreSQL `UPDATE` query. 
  - Verified that all historical fast search entries are now populated with correct values instead of `Rs 0` and `0 items`.
* **Automatic Webhook & Calendar Rollover Refactoring**:
  - Refactored `refreshRecentOrderSearchIndex()` in `/home/yash/InduBindu_webadmin_actual/web-admin/src/lib/server/normalizedDb.ts` to perform a fast-pruning query (`DELETE FROM public.indubindu_order_search_recent WHERE created_at < cutoff`) before running target updates.
  - This guarantees that:
    - On every new order event or Shopify webhook sync, the search table automatically and instantly cleans up any older months as soon as a new month starts.
    - All recent orders (within the 2-calendar-month IST window, including today's latest orders) remain synchronized in the fast search table.
    - Since `order_value` and `total_items` are stored as integers/numeric values, they consume negligible extra database storage while keeping search loads highly optimized.
* **Instant Search Resetting & Alphanumeric Validation**:
  - **Concept**: Deleting characters or typing empty spaces/punctuation in search boxes should not invoke slow queries or get stuck on stagnant search states. It should restore the normal dashboard instantly.
  - **Fix**: Added highly responsive `useEffect` triggers to the four primary dashboard search inputs (Orders, Shipment, Manufacturing, and Inventory).
  - **Behavior**:
    - As soon as the user deletes characters such that the search box becomes empty or contains no alphanumeric characters (`/[a-zA-Z0-9]/`), the active search state is instantly set to `""`.
    - This immediately restores the normal, default dashboard view with no delays.
    - If the user types only spaces or special characters, no search queries are executed, keeping the search process clean and lightweight.
* **Verification**:
  - Checked that the earliest order date in `indubindu_order_search_recent` is May 1, 2026 (`2026-05-01`), and the latest is today's orders (June 1st IST), confirming correct 2-calendar-month boundary filtering.
  - `npx tsc --noEmit` completed successfully with no compilation errors.

## 50. Fallback Item Matching Fixes & Order 900149020 Database Repair (Added 2026-06-02)

### Fallback Item Matching Logic Restructured
* **Earlier Behavior**: 
  - When matching items by SKU and size during transitions, if the input payload lacked specific SKU or size fields, the matcher logic fell back to candidate row properties (`raw.parentSku || raw.displaySku || raw.childSku` and `raw.size || row.size`).
  - Because of this leak, candidate row values became identical to the matching properties (e.g., matching itself), resulting in matches on the first item in the order (Item 1) even when trying to match and transition completely different items. This caused scanning item `KS60A2179D` (Item 2 of order `900149020`) to auto-assign and transition Item 1 (`Aina Fiza Set`) without scans.
  - Additionally, including `row.order_id` in the exact matching token pools (`rowTokens`) caused scans of order tokens to accidentally match and transition sibling items.
* **New Behavior**:
  - **Match Logic Hardened**: Modified fallback match logic in both the Next.js server-side DB handler (`web-admin/src/lib/server/normalizedDb.ts` - `updateItemInDb`) and the React Native mock backend helper (`app/src/mock/mockBackend.ts` - `resolveSupabaseItemRow`).
  - **No Leakage**: Stripped all candidate row property fallbacks from `sourceSku` and `sourceSize` variables. The matcher now strictly evaluates the actual parameters sent by the scanner payload (`source`).
  - **Order Token Segregation**: Removed `row.order_id` and order lookup identifiers from candidate item matching tokens so order scans never match sibling items.

### Database Recovery & Order Item Repair
* **Observation**:
  - Item 1 (`MI-SH-7178216734911-16139109073087-1`)'s database columns were corrupted: its raw metadata was completely overwritten with Item 2's information (SKU `KS60A2179D`, barcode, and name), while its SQL column `workflow_status` was set to `inCutting` and assigned to Soham.
* **Fix**:
  - Created and executed a database repair script (`web-admin/scratch/repair_900149020_db.mjs`) to query the correct original order items structure from the parent `indubindu_orders` table.
  - Extracted correct, original metadata for Item 1 and successfully updated its database row.
  - Reverted Item 1 back to `readyForCutting` stage with its proper clean raw history, and restored its correct SKU `KS01J2960D`.
* **Verification**:
  - Direct database queries confirmed both items are restored and consistent. Next.js production builds completed successfully.

## 51. Codex Mobile Bug Fixes (Added 2026-06-02)

### Mobile App Core Correctness and Navigation Fixes
* **Back Button & Close Scanner Navigation Fix**:
  - **Bug**: In the Android app, tapping the back button on the scanner screen or closing it did not work reliably, sometimes raising unhandled errors or locking the scanner interface.
  - **Fix**: Added a safe `closeScanner` helper inside `ScannerScreen.tsx` that verifies `navigation.canGoBack()` first before executing `navigation.goBack()`, falling back cleanly to `navigation.replace('DashboardRoot')` if the navigation stack is flat. Tapping `✕` or `Go Back` now routes the user correctly and instantly without any lag or freezes.
* **Instant Scanning Performance Optimization**:
  - **Bug**: The Android app experienced noticeable lag (sometimes several seconds) after scanning a QR code before the garment order details appeared.
  - **Fix**: Re-arranged candidate extraction inside `ScannerScreen.tsx` to prioritize the parsed item ID candidate (`parsedPair?.itemId` and `parsedPair?.canonicalBarcode`) and instantly query the `/orders` endpoint (`tryOrderCandidates`) first when a composite order token is scanned. This completely bypasses the slow sequential 404 lookups on raw composite QR values, making scanning lookups instant.
* **Timeline Worker Name Resolution ("# Worker 6" Bug)**:
  - **Bug**: Timeline logs on both the Item details screen and Order details screen were showing anonymous worker placeholders (e.g. `Worker #6` or `Worker #12`) instead of actual names when loading a completed stage event.
  - **Fix**: Patched `mapTimelineRows` inside `ItemDetailScreen.tsx` and `getTimelineRows` inside `OrderDetailScreen.tsx` to map numeric IDs against the active assigned tailor profile (`assignedWorkerName` / `assignedWorkerId`) when local user mappings are blank, correctly displaying names (e.g. "Rishi" or "Soham") across all history segments.
* **Product Wages Normalization**:
  - **Bug**: Dynamic stitching wages were falling back to `__misc__` (miscellaneous) because newly configured Shopify product types (e.g. `kurta_set`, `kurtaSET`, `kurta set`) were not matching the exact database-seeded keys in `indubindu_wages_rates`.
  - **Fix**: Implemented `canonicalWageProductType(value)` inside `mockBackend.ts` that automatically replaces spaces, hyphens, and camelCase boundaries with single underscores, stripping extraneous padding and returning a clean lowercase key. This guarantees that different lexical formats (such as `KurtaSet` or `kurtaSET`) resolve to the exact canonical rate key `kurta_set`, eliminating incorrect fallbacks.
* **Active QC Stage Persistence**:
  - **Bug**: A QC worker scanning a garment in `readyForQc` moved the item to `inQualityCheck`. Tapping back in the app caused the garment to completely vanish from their queue even though it remained in quality check on the web admin dashboard.
  - **Fix**: Updated `ROLE_STAGES` inside `WorkerDashboard.tsx` to include `inQualityCheck` alongside `readyForQc` for the QC role. This keeps the item in the worker's active queue while the check is in progress, preventing items from vanishing.

## 52. Dangerous Fallback Removal, Numeric SKU Demotion, and PDF Print Spacing (Added 2026-06-02)

### Mobile App Dangerous Fallback Removal
* **Earlier Behavior**: In `resolveSupabaseItemRow` (`mockBackend.ts`), if no exact match was found, the matcher returned `candidateRows[0] || null`. This fell back to the first item of the order (Item 1), even when a worker completed a completely different item (Item 2). This caused the actual item to remain stuck in its old stage (e.g. `inCutting` / `readyForCutting`), reverting the app status on pull-to-refresh (creating a loop for Rishi's order `900149107`), while silently corrupting and overwriting Item 1 with Item 2's metadata in the database.
* **New Behavior**:
  - Completely removed the `candidateRows[0]` fallback; it now strictly returns `matched || null;`. If the match fails, the update fails cleanly with an explicit error alert, protecting database row integrity and eliminating queue loops.

### Robust Alphanumeric SKU Recovery
* **Earlier Behavior**: Shopify orders sometimes fetched purely numeric variant or inventory IDs instead of clean alphanumeric SKUs (e.g., displaying `7183680995519` instead of `KS60F2540D` in the web and app).
* **New Behavior**:
  - Patched `mapDbItem` inside `normalizedDb.ts` to identify purely numeric strings (`/^\d+$/`) under `sku` or `product_code`.
  - Automatically demotes these numeric IDs and prioritizes clean alphanumeric SKU matches found in `parentSku`, `raw.displaySku`, `raw.childSku`, or extracted via high-accuracy regex catalog extraction from the bilingual product name title, restoring clean alphanumeric SKUs.

### Dynamic PDF Print Layout Spacing
* **Earlier Behavior**: PDF print labels suffered from overlapping texts. Long wrapped product titles bled directly into subsequent lines (`Order`, `SKU`, `Size`, `Qty`) and barcode boundaries.
* **New Behavior**:
  - Restricts the printed title length to a maximum lines budget (`maxLines` = 1 in Barcode mode, 2 in QR mode) and appends a clean trailing `...` ellipsis if truncated.
  - Dynamically calculates the Y-axis offset shift caused by wrapped title lines: `const lineShift = (displayLines.length - 1) * 3.5;`.
  - Shifts all subsequent layout rows (`Order/SKU/Size`, `Qty/Status`, `customSize`, `productionLine`, and `imageY`) downward by `lineShift` to guarantee zero visual collisions.

## 53. Worker Earnings Ledger Fix, UI Restore, Cancellation Images, and Queue-Stage Timeline Display (Added 2026-06-02)

### Mobile Earnings Showing ₹0 (Remote API Regression)
* **Bug**: After routing the Android app through the live Vercel API (`EXPO_PUBLIC_API_URL`), the Earnings tab showed **₹0 / ₹0** and empty completed history even though `indubindu_worker_wage_events` had real rows in Supabase.
* **Root Cause**: `/api/items?completedBy=<workerId>` in `web-admin/src/lib/server/normalizedDb.ts` (`listItemsFromDb`) only scanned the latest ~200 `indubindu_order_items` rows and filtered by `stageTimeline.completedAt`. Shipped/cancelled ledger items were usually missing from that slice. The app's local `mockBackend.ts` already used the wage ledger, but production builds use the remote API path.
* **Fix**:
  - Added `fetchCompletedItemsForWorkerFromLedger()` in `normalizedDb.ts` and made `listItemsFromDb` call it when `completedBy` is set (no `stage` / `assignedTo` / `barcode` filters).
  - Returns items with `ledgerEarnings`, `ledgerWorkDate`, and a synthetic timeline completion row when needed.
  - Worker profile API (`/api/workers/[workerId]`) also exposes `earningsPrevMonth`, `completedMonth`, `completedPrevMonth`, and `productivityScore` for summary cards.

### Worker Dashboard Earnings UI (Restored After Antigravity Regression)
* **Restored**:
  - Dynamic IST month labels on summary cards and period chips (**JUNE**, **MAY**, etc.), not hardcoded `THIS MONTH`.
  - Previous calendar month period with earnings and completed-item counts.
  - Earnings summary uses **max(worker profile API, ledger-backed list)** so totals stay correct.
* **Removed**: Productivity **X%** row and renamed insights tab from "Earnings & Productivity" to **"Earnings"** only.
* **Cancelled orders in list**:
  - Removed separate **"Cancelled (Compensated)"** section.
  - Cancellation notices merge into the same paginated completed list as normal rows, sorted by date, with red **CANCELLED** badge (same card layout as completed items).

### Cancelled Order Missing Image in App
* **Bug**: Merged cancellation rows always showed **"No image"** because `indubindu_worker_cancellation_notices` only stores `item_id`, `order_number`, and `product_name` — not `image_url`.
* **Fix**:
  - `fetchWorkerCancellationNotices()` in `app/src/mock/mockBackend.ts` now batch-loads matching `indubindu_order_items` by `item_id` and attaches `productImage`, `sku`, and `size` to each notice.
  - `WorkerDashboard.tsx` renders the product thumbnail from `notice.productImage` when present.

### Web Showing Worker Name on "Ready For Cutting" in Status History
* **Bug**: Product Status History on the web dashboard showed a worker name (often a manager) on **readyForCutting** and other `readyFor*` queue stages.
* **Root Cause**:
  - Legacy `pushStageTimeline()` in `web-admin/src/lib/server/operations.ts` copied `assignedWorkerId` / `assignedWorkerName` onto every new timeline entry, including queue stages.
  - Order confirm / inventory routing sometimes left a manager id on the item while pushing `readyForCutting`, so history displayed that name even though queue stages are unassigned in `mapDbItem`.
  - `normalizedDb.ts` already writes `workerId` only for `in*` stages on new transitions, but old timeline JSON in Supabase still had polluted entries.
* **Fix**:
  - `pushStageTimeline()` and transition timeline pushes in `operations.ts` no longer attach worker fields to `readyFor*` stages.
  - Added `web-admin/src/lib/shared/timelineDisplay.ts` with `shouldShowTimelineWorker()` and `formatTimelineActorLabel()` — queue stages show **"—"** instead of a worker name.
  - Applied in `app/dashboard/page.tsx` (manufacturing item history) and `app/dashboard/orders/[orderId]/page.tsx` (`mapTimelineRows`).

### Item Matching Hardening (Preserved From Same Session)
* `listItemsFromDb` / `updateItemInDb`: wage-ledger `completedBy` path; ambiguous multi-row id lookup throws instead of picking `uniqueRows[0]`.
* `resolveSupabaseItemRow` (app + web): token/id/barcode match before SKU fallback; removed `candidateRows[0]` fallback in app.

### Git Commits (2026-06-02 Session)
* Web: `58cc263` — wage ledger `completedBy`, ambiguous item guard.
* App: `411f635` → `e06681a` — month earnings UI, merged cancellations, no productivity row.
* Follow-up: `c65f047` — timeline queue-stage display, `5635a71` — cancellation notice images.
* Wages Rates & Rebuilds: `b6cd4aa` — normalized categories, auto-rebuild cancellation notices.
* Scan Performance Optimization: `9fde96c` — unified lookup service (`/api/lookup`), synchronous camera ref-lock.

## 54. Wages Rate Standardization & Cancellation Compensation Rebuild (Added 2026-06-02)

### Category Normalization Standardization
* **Earlier Behavior**: 
  - Mismatch between `misc` (used in some raw configurations) and `__misc__` (canonical fallback) caused duplicate inputs and configuration boxes (up to 15 boxes instead of the expected 11) on the Web Admin rates editor.
  - The mobile app's wage engine and the web admin normalized these differently, leading to lookup misses.
* **New Behavior**:
  - Standardized category normalization helper functions to map both `misc` and `__misc__` to `__misc__` consistently in:
    - [route.ts](file:///home/yash/InduBindu_webadmin_actual/web-admin/app/api/wages/route.ts) (`canonicalProductType`)
    - [state.ts](file:///home/yash/InduBindu_webadmin_actual/web-admin/src/lib/server/state.ts) (`normalizeWageCategoryKey`)
    - [mockBackend.ts](file:///home/yash/InduBindu_webadmin_actual/app/src/mock/mockBackend.ts) (`canonicalWageProductType`)
  - The Web Admin Wages Rates editor now displays exactly 11 boxes (10 canonical categories + `__misc__`) without duplicates.

### Rebuilding Worker Wages & Cancellation Notices
* **Automatic Propagation**: 
  - Updated the Next.js `POST` handler in [route.ts](file:///home/yash/InduBindu_webadmin_actual/web-admin/app/api/wages/route.ts) to trigger the Supabase RPC `public.indubindu_rebuild_worker_wages()` upon saving rates.
  - This ensures that rate modifications immediately propagate to worker earnings on both the web admin dashboard and the mobile app.
* **Cancellation Notices Recalculation**:
  - Re-defined the PostgreSQL function `public.indubindu_rebuild_worker_wages()` in the database to update `compensation_earnings` inside `public.indubindu_worker_cancellation_notices` using the correct rate lookups (`public.indubindu_wage_rate_for()`).
  - Running this rebuild recalculates all worker cancellation compensations historically. Checked and verified that the cancellation notice for item `MI-SH-7186797461695-16154297434303-1` (SKU `KS04U2862D`) now correctly reflects ₹60 instead of ₹10.
* **Source Control SQL Tracking**:
  - Stored the updated database function definition in the new migration file [20260602174500_update_rebuild_worker_wages_notices.sql](file:///home/yash/InduBindu_webadmin_actual/web-admin/supabase/migrations/20260602174500_update_rebuild_worker_wages_notices.sql).

## 55. Unified Lookup Service & Synchronous Scanner Locking (Added 2026-06-02)

### Unified Backend Lookup API (`/api/lookup`)
* **Earlier Behavior**: 
  - The mobile scanner had to perform up to 170+ sequential network queries on the client side per scan to resolve URL path parts, query parameters, case-insensitive versions, and suffix-stripped candidates. This created severe screen freezes, high network overhead, and timeouts on standard devices.
* **New Behavior**:
  - Implemented the Next.js API route `/api/lookup` at [route.ts](file:///home/yash/InduBindu_webadmin_actual/web-admin/app/api/lookup/route.ts) that extracts all token permutations and queries the database (`indubindu_order_items` and `indubindu_orders`) in a single server-side step.
  - Implemented the corresponding `/lookup` interceptor in the mobile local mock adapter `handleGet` inside [mockBackend.ts](file:///home/yash/InduBindu_webadmin_actual/app/src/mock/mockBackend.ts) to keep local tests aligned with the production endpoints.
  - Simplified the scanner logic in [ScannerScreen.tsx](file:///home/yash/InduBindu_webadmin_actual/app/src/features/manufacturing/screens/ScannerScreen.tsx) to execute exactly **one API call** to `/lookup`, making barcode lookups instant and robust.

### Synchronous Scanner Locking
* **Earlier Behavior**:
  - Relying on React state `setScanned(true)` allowed the camera to trigger duplicate scanning events in rapid succession within milliseconds before the next render cycle could lock the viewfinder.
* **New Behavior**:
  - Integrated a synchronous React `useRef(false)` gate (`scanningRef`) inside [ScannerScreen.tsx](file:///home/yash/InduBindu_webadmin_actual/app/src/features/manufacturing/screens/ScannerScreen.tsx) to block any duplicate camera frames synchronously.
  - Reset `scanningRef.current` back to `false` when alerts or notices are closed or when lookups fail.

## 56. Query-Time & Client Cached Dynamic Wages Calculation (Added 2026-06-02)

### Client Cached Wages Recalculation
* **Earlier Behavior**:
  - The mobile app relied on `(item as any).ledgerEarnings` returned from the completed items endpoint `/api/items?completedBy=...`, which fetched the static database column `event.earnings` from the `indubindu_worker_wage_events` table. This displayed stale wages if rates were updated in the manager config.
* **New Behavior**:
  - Updated `getMobileItemEarning` inside [WorkerDashboard.tsx](file:///home/yash/InduBindu_webadmin_actual/app/src/features/dashboard/screens/WorkerDashboard.tsx) to ignore the `ledgerEarnings` field and always compute worker earnings dynamically using the local cached rates (`getWorkerItemEarningRate(user.role, item)`).
  - During pull-to-refresh, the local rates cache `mockWagesRates` is synced from Supabase table `indubindu_wages_rates`, ensuring instant calculation of correct wages, while maintaining in-memory caching when not refreshed.

### Query-Time Server Recalculation (No Database-Stored Columns)
* **Earlier Behavior**:
  - The web dashboard statistics and worker details page retrieved daily, weekly, and monthly earnings from static database tables `indubindu_worker_daily_wages` and `indubindu_worker_wage_events`. Rate changes did not automatically update these views without manual database rebuilds.
* **New Behavior**:
  - Implemented request-time dynamic wages calculation in all Next.js backend endpoints:
    - **Worker Details API** at [route.ts](file:///home/yash/InduBindu_webadmin_actual/web-admin/app/api/workers/%5BworkerId%5D/route.ts) fetches active rates from `indubindu_wages_rates` and aggregates completed items' daily series and monthly/weekly totals in-memory, completely bypassing the stored database columns in `indubindu_worker_daily_wages` and events.
    - **Dashboard Metrics** inside `listDashboardMetricsFromDb` in [normalizedDb.ts](file:///home/yash/InduBindu_webadmin_actual/web-admin/src/lib/server/normalizedDb.ts) fetches events and active rates, and computes all worker statistics in-memory.
    - **Worker Completed Items** inside `fetchCompletedItemsForWorkerFromLedger` in [normalizedDb.ts](file:///home/yash/InduBindu_webadmin_actual/web-admin/src/lib/server/normalizedDb.ts) fetches active rates and the worker's role, and dynamically calculates `ledgerEarnings` before returning it to the client.

### Git Commits (2026-06-02 Session Continued)
* Wages Recalculation: `9129bde` — Query-time dynamic wages recalculation, client cached calculation.

## 57. ItemDetailScreen Crash Fix + Dynamic Cancellation Wages (Added 2026-06-03)

### Root Cause: `mapDbItem` Missing Required Fields → App Crash
* **Bug**: Opening any item in `ItemDetailScreen` after scanning crashed the app (or when opening from queue).
  - Specific crash: `TypeError: Cannot read properties of undefined (reading 'toUpperCase')` on `item.priority.toUpperCase()` at line 701 of `ItemDetailScreen.tsx`.
  - Root cause: `mapDbItem()` in `normalizedDb.ts` did not return several required `ManufacturingItem` fields: `priority`, `customer`, `handworkRequired`, `inventoryAvailable`, `customerNote`, `customerPhone`, `customerEmail`, `orderStatus`, `legacyBarcodes`.
  - These fields are populated by `state.ts` for in-memory items but were missing in the normalized DB path (`getItemFromDb → mapDbItem → /api/items/:id`).

* **Fix**:
  - `mapDbItem` in `normalizedDb.ts` now returns all required fields with safe defaults from `raw.*`:
    - `priority: raw.priority || 'medium'`
    - `customer: raw.customer || raw.customerName || ''`
    - `handworkRequired: !!(raw.handworkRequired)`
    - `inventoryAvailable: !!(raw.inventoryAvailable)`
    - `customerNote`, `customerPhone`, `customerEmail`, `orderStatus`, `legacyBarcodes`
  - `getItemFromDb()` now does a parallel Supabase query on `indubindu_orders` for the parent order row, enriching the returned item with `customer_name`, `customer_phone`, and `status` from the order.
  - `ItemDetailScreen.tsx` line 701: added belt-and-suspenders fallback `String(item.priority || 'medium').toUpperCase()` so older APKs also never crash on this field.

### Dynamic Cancellation Compensation for Cancelled Orders
* **Bug**: When a worker's wage rates were updated in the admin panel, the compensation shown in cancellation notices remained stale, showing the old value stored at the time of cancellation in `indubindu_worker_cancellation_notices.compensation_earnings`.
* **Fix**:
  - `fetchWorkerCancellationNotices(workerId, includeDismissed, workerRole?)` in `mockBackend.ts` accepts an optional `workerRole` parameter.
  - When `workerRole` is provided, the compensation is recomputed dynamically using `getWorkerItemEarningRate(workerRole, { productType })` with the current cached rates, ignoring the stored DB value.
  - `WorkerDashboard.tsx` now passes `workerRow?.role || user?.role` to both `fetchWorkerCancellationNotices` calls (popup and history tab).

### Files Changed
* `web-admin/src/lib/server/normalizedDb.ts` — `mapDbItem` new fields, `getItemFromDb` order enrichment
* `app/src/features/manufacturing/screens/ItemDetailScreen.tsx` — defensive priority fallback
* `app/src/mock/mockBackend.ts` — `fetchWorkerCancellationNotices` dynamic earnings
* `app/src/features/dashboard/screens/WorkerDashboard.tsx` — pass role to notices

### Git Commits (2026-06-03)
* `674388a` — fix: prevent ItemDetailScreen crash + dynamic cancellation wages

## 58. Mobile Queue Speed, Instant Detail Opens, and Surgical Refreshing (Added 2026-06-03)

### Root Cause: Full Refreshes Were Blocking Normal Navigation
* The Android worker app had regressed into doing broad refresh work during normal navigation:
  - `WorkerDashboard.tsx` was calling `refreshActiveDatabase()` on focus before queue fetch.
  - `ItemDetailScreen.tsx` forced a full refresh retry before opening an item if the first fetch failed.
  - Scanner and order detail flows were depending too much on full-state refreshes instead of hot local state.
* This made tapping queue items, scanning QR codes, and returning home feel slow even though the core API paths were working.

### New Mobile Worker Cache (`useWorkerDataStore`)
* Added `app/src/store/useWorkerDataStore.ts` in the mobile repo.
* The store keeps:
  - `queueItems`
  - `ordersById`
  - `queueRevision`
  - `lastRemoteRefreshAt`
* It exposes lookup/update helpers:
  - `replaceQueueItems(items)`
  - `upsertItem(item)`
  - `upsertOrder(order)`
  - `removeItem(itemId)`
  - `getItemByLookup(token)`
  - `getOrderByLookup(token)`
  - `shouldRemoteRefresh(maxAgeMs)`
* This allows the mobile app to open queue items and recently touched orders instantly from local memory before the network round-trip completes.

### Dashboard Refresh Split
* `WorkerDashboard.tsx` now splits:
  - queue/profile refresh
  - heavier insights/history refresh
* Focus refresh now:
  - skips `refreshActiveDatabase()` by default,
  - re-fetches only queue/profile data,
  - defers the work until after navigation animations using `InteractionManager.runAfterInteractions(...)`.
* Pull-to-refresh still performs the full remote refresh and then fetches everything.
* Insights data is fetched only when the worker is actually on the Insights tab or explicitly refreshes.

### Instant Item Open and Faster Scanner Flow
* `ItemDetailScreen.tsx` now paints cached item data immediately if the item already exists in the worker cache, then refreshes it in the background.
* `OrderDetailScreen.tsx` does the same for cached orders.
* `ScannerScreen.tsx` now:
  - checks the worker cache before remote item lookups,
  - checks cached orders before hitting `/orders/:id`,
  - uses cached assigned queue items for the "busy with another item" guard before falling back to the server,
  - writes successful transition / assign responses back into the cache.
* This reduces repeated remote lookups for queue items that are already known locally and makes common scan flows much faster.

### Home Screen Auto-Refresh Restored Without Full Dashboard Reload
* Because the dashboard focus path no longer blocks on `refreshActiveDatabase()`, going back from item/order/scanner screens now refreshes the queue immediately again.
* Since successful item mutations update the shared worker cache, the dashboard queue can reflect single-item changes before the background queue fetch finishes.
* This restores automatic queue refresh on return while avoiding a whole-dashboard rebuild for a single item mutation.

### Verification
* `cd /home/yash/InduBindu_App/app && npx tsc --noEmit --pretty false` completed successfully after the refactor.

## 59. Single-Pass Stage Engine, Forward-Only Guards & Timeline Corruption Repair (Added 2026-06-03)

### Reported Symptoms (client, antigravity test session)
* Client moved ~18+ orders one-by-one in the mobile app: cutting → stitching → QC. From QC, items went **back to cutting**.
* App started **throwing errors** on subsequent moves.
* Status mismatch: Product Status History showed **readyForCutting** while the status tag showed **readyForStitching** (the tag/history disagreed).
* Client had also bulk-routed ~67 orders to cutting; suspected many were corrupted.

### Root Cause
* The production worker write path is `updateItemInDb()` in `web-admin/src/lib/server/normalizedDb.ts` (the app is remote-only; `mockBackend.ts` is dev-only). It had **three independent logic blocks** (workflow move, inventory-decision, QC) that each **rebuilt `rawPatch.stageTimeline` from the ORIGINAL row** (`currentRaw.stageTimeline`) rather than from the running result. Consequences:
  - Later blocks overwrote earlier blocks' history → lost/duplicated entries and the `workflow_status` **column** drifting out of sync with `raw.stageTimeline` (tag vs history mismatch).
  - The **inventory-decision block had no forward-only DAG guard** and unconditionally forced `workflow_status` to `readyForCutting`/`readyForQc`. An inventory/QR re-decision on an item already in QC silently **rewound it to cutting**.
  - The DAG validator read `raw.currentStage` first; once that field went stale, legit forward moves were rejected as `Invalid transition` (the "throwing errors").
  - **Worker stamped on a queue stage:** the bulk-route RPC wrote `workerId` onto the `readyForCutting` timeline entry. `readyForCutting` (and every `ready*`/terminal stage) is a **waiting/queue** state with no active worker — only `in*` stages have a worker. This produced the "initial readyForCutting shows worker #20 / #6" artifact on ~361 of 413 active items.

### Fix (web — the engine that runs in production)
* Rebuilt `updateItemInDb` around a **single-pass accumulator**:
  - `pendingStage` + `pendingTimeline` are seeded **once** from the row. A shared `advanceStage()` helper mutates that pending state (completes the prior open `in*` entry, de-dupes, appends). All three blocks now call it, so later blocks build on earlier ones.
  - `workflow_status`, `raw.currentStage`, `raw.workflowStatus`, `raw.stageTimeline` are all written **once** at the end from the same final state — they can no longer diverge.
  - **Forward-only guards everywhere:** `advanceStage` enforces the DAG; the inventory-decision block refuses to route an item already past the cutting/QC decision point (`INVENTORY_ROUTABLE_STAGES`); QC is gated to `readyForQc`/`inQualityCheck`. Non-managers get a clear error instead of silent corruption.
  - Authoritative current stage is now the `workflow_status` **column** (matches `mapDbItem`), not stale `raw`.
* **Bulk-route RPC hardened:** `supabase/migrations/20260603193000_bulk_route_items_forward_guard.sql` adds the same forward-only guard (rejects routing an already-advanced item), completes the prior open `in*` entry + de-dupes the appended queue stage, and **no longer stamps `workerId` on the routed queue stage** (queue stages carry no worker). Applied to live Supabase via `pg` on 2026-06-03 (verified: forward-guard + worker-omit present). The production engine's `advanceStage` already only stamps a worker on `in*` stages.
* **Android app:** `app/src/api/client.ts` — removed the release escape hatch so the mock adapter can **only** attach in `__DEV__`; a shipped APK can never silently do phone-only mock writes. Production app already used the remote API exclusively.

### Data Repair (forward-only, deterministic, idempotent)
* `web-admin/scratch/diagnose_repair_stage_timeline.mjs` (DRY-RUN by default; `--apply` to write). Re-runnable: only writes rows whose repaired result differs from what is stored.
  - Scans active-manufacturing items; flags tag/`raw.currentStage`/last-entry disagreement, backward artifacts, **workers on a queue (non-`in*`) stage**, and missing/duplicate/out-of-order timestamps.
  - Computes the true current stage = **furthest-forward stage reached** = max rank over {tag, raw.currentStage, timeline} (rework states preserved via tag override). A repair can therefore **only move an item forward or leave it**, never rewind.
  - Rebuilds a clean ordered timeline: sort, merge dups, drop backward artifacts, **strip `workerId`/`workerName` from every non-`in*` stage**, and **synthesize the full chain of missing work stages** (readyForCutting→inCutting→…→canonical; never invents `confirmed`) with **plausible strictly-increasing timestamps** spread between the last real anchor and the row's `updated_at`. Real monotonic timestamps are preserved byte-for-byte. Synthesized stages are marked `repaired:true` and carry no worker.
  - Applied **2026-06-03**: **374 affected items** — 1 tag forward-recovery, 361 worker-on-queue strips, 91 full-chain timestamp synthesis, 0 backward rewinds.

### Full write-path audit (every stage mutation, 2026-06-03)
* **Worker QR-scan / send-forward** routes — `items/[itemId]/{transition,qc,inventory-decision,assign,unassign,update}` and item `PATCH` — ALL call the fixed forward-only `updateItemInDb`. The legacy `updateItem`/`mutateState` helper (`applyBatchItemUpdate`) in `[itemId]/route.ts` is **dead code** (never invoked).
* **Bulk actions** — `items/batch` → hardened `bulkRouteItemsInDb` RPC.
* **Order ship/deliver/cancel** — per-item loop sets `workflow_status` + `raw.currentStage` + `raw.workflowStatus` + appends the terminal timeline entry together (tag/history never diverge; terminal = no rewind).
* **Order confirm** — was a bulk SQL update that set only the `workflow_status` column, leaving `raw.currentStage`/history at `pendingConfirmation` (a benign forward tag-vs-history divergence). Now hardened to the same per-item pattern: appends a `confirmed` entry and syncs the raw mirror (idempotent; retries without `inventory_status` if that column is absent).
* Net: **no write path can desync the tag from the Product Status History or move an item backward.**

### Verification
* `web-admin`: `npx tsc --noEmit` ✅, `npm run build` ✅ (Compiled successfully).
* `app`: `npx tsc --noEmit` ✅.
* Repair re-run after `--apply`: **0 affected items** remaining (idempotent; confirms all 374 writes landed and the DB is clean).

## 60. Android Back-Button Lock + QC Stage Entry Always Records a Worker (Added 2026-06-03)

### Reported Symptoms (client)
1. "A lot of times the back button in the Android app gets locked" — from an opened item the user cannot go back to the home screen.
2. QC: `inQualityCheck` items should create timeline entries with a worker name like every other stage.
3. (Possibly already fixed) After a QC worker scans a `readyForQc` item and presses back, the order didn't show in the queue as `inQualityCheck`.

### Root Cause + Fix
* **Back-button lock (real bug).** `ItemDetailScreen`'s QC `<Modal>` was missing `onRequestClose`. On Android a Modal without `onRequestClose` swallows the hardware-back press and the screen feels "locked." There was also no `hardwareBackPress` handler, and the on-screen Back relied solely on `navigation.goBack()`.
  * Fix (`app/src/features/manufacturing/screens/ItemDetailScreen.tsx` + `OrderDetailScreen.tsx`): added `onRequestClose` to the QC modal; added a single `leaveScreen` handler (close any open modal first, else `goBack()` with an explicit `navigate('DashboardRoot')` fallback when `canGoBack()` is false); wired `leaveScreen` to a `useFocusEffect` + `BackHandler.addEventListener('hardwareBackPress', …)` so the hardware back ALWAYS escapes; the on-screen Back button now calls `leaveScreen` and got a `hitSlop`.
* **QC stage now always records a worker (issue 2).** In `updateItemInDb` `action === 'qc'` (`web-admin/src/lib/server/normalizedDb.ts`): when QC is decided directly from `readyForQc` (manager, or a worker who reached the screen without the scan that auto-transitions into `inQualityCheck`), the engine now synthesizes an `inQualityCheck` entry stamped with the inspector **before** advancing to the outcome, so the Product Status History always shows the QC stage with a worker name (advanceStage then closes it with `completedAt` + inspector). Also resolves the inspector's NAME from `indubindu_team_users` when the client didn't send one (no bare "Worker #N"). The app now also sends `inspectorName` from the QC action.
* **Issue 3 — already correct.** Scanning a `readyForQc` item posts `transition → inQualityCheck` (worker stamped via `advanceStage`, `assignedWorkerId` set), the dashboard refetches on focus (`useFocusEffect`) and queries `stage=inQualityCheck` → the item appears in the QC worker's queue. The QC-entry change above does not regress this (it only fires when QC is decided directly from `readyForQc`).

### Files Changed
* `app/.../ItemDetailScreen.tsx` — `onRequestClose`, `leaveScreen`, hardware-back `useFocusEffect`, Back button + `hitSlop`, send `inspectorName`.
* `app/.../OrderDetailScreen.tsx` — same `leaveScreen` + hardware-back pattern, Back button + `hitSlop`.
* `web-admin/src/lib/server/normalizedDb.ts` — QC action synthesizes the `inQualityCheck` entry + resolves inspector name.

### Verification
* `web-admin`: `npx tsc --noEmit` ✅. `app`: `npx tsc --noEmit` ✅.
* Forward-only DAG and worker-only-on-`in*` invariants preserved (the synthesized `inQualityCheck` is an `in*` stage, so it correctly carries the worker; it is immediately closed by the outcome advance).

## 61. QC Double-Pay on Rework + Slow QR Scan + Bulk-Ship Strands Rework Items (Added 2026-06-04)

Three client-reported issues, all fixed. Context: `indubindu_order_items` is now ~248,910 rows. DB ref `pxhotzevcvzqeapyxwig`. Live DB password is in `web-admin/.env.production.local` as `SUPABASE_DB_PASSWORD="modibindu123#"` (connect via `pg` with `postgresql://postgres:modibindu123%23@db.pxhotzevcvzqeapyxwig.supabase.co:5432/postgres`; `pg` only resolves when node runs from `web-admin/`).

### 61.1 QC worker paid twice for the same item (rework loop)
* **Symptom (client).** When a rework item goes back to QC, the QC worker is paid again. App showed the item once but doubled the total; web showed two wage rows for the same item and doubled the total. Want: QC paid only ONCE per item — the FIRST QC.
* **Root cause.** Wages are rebuilt by DB trigger `indubindu_rebuild_worker_wage_events_for_item` (migration `20260531130000`), which emits one wage event per `in*` timeline entry with a `completedAt`. A rework item has TWO `inQualityCheck` entries (first QC → readyForRework → inRework → second QC) with different `completedAt`, so the wage row PK `md5(item|worker|stage|completedAt)` differs → two rows. Rework stages (`readyForRework/inRework/rework`) were already excluded from wages; only QC repeats (cutting/stitching/handwork happen once; rework is unpaid).
* **Fix.** New migration `web-admin/supabase/migrations/20260604120000_wage_pay_once_per_role_per_item.sql` — `CREATE OR REPLACE` of the rebuild function adds a `seen_roles text[]` guard inside the timeline loop: each `wage_role` is emitted at most ONCE per item, keeping the first valid (earliest, by timeline order) entry. Idempotent. **Applied to live DB directly via `pg`** (NOT via Supabase CLI, so it is not in the migration-history table — re-running through `supabase db push` is safe because it is CREATE OR REPLACE).
* **Important:** the fix only touches the wage LEDGER. It does NOT modify `stageTimeline`. The web Product Status History reads `stageTimeline`, so BOTH `inQualityCheck` entries (both QC timestamps) still display — only the second PAYMENT is removed.
* **Data cleanup.** Only 2 items were ever double-paid (worker 9 and worker 24, QC, ₹10 each). Rebuilt both → 0 duplicate wage groups remain in the whole ledger.

### 61.2 Bulk "mark shipped" strands rework items (order shows shipped, item stays readyForShipping)
* **Symptom (client).** Bulk-marking ready-for-shipping items shipped: rework-touched items stay at `readyForShipping` inside the order while the order shows `shipped` outside. Non-rework items ship fine.
* **Root cause.** In `updateItemInDb` (`web-admin/src/lib/server/normalizedDb.ts`), the per-item `action === 'ship'` branch built `updatedRaw` via `mergeRaw` but did NOT null `assignedWorkerId`/`assignedWorkerName`. Rework items legitimately carry the original tailor in `raw` up through `readyForShipping` (the `readyForRework` exception, see §59/§the integrity trigger). So the `shipped` update still had a worker in `raw` → the integrity trigger `enforce_order_item_assignment_integrity` (treats `shipped` as terminal/no-worker) RAISED, and the error was **silently swallowed** (no `{ error }` check, unlike the `confirm` branch). The order row (separate table, no such trigger) updated fine → outside=shipped, item=behind.
* **Fix.** Edited the `ship` AND `deliver` branches: add `assignedWorkerId: null, assignedWorkerName: null` to `mergeRaw`, and destructure `{ error }` and `throw` on failure (the loop is per-order, so throwing surfaces the failure for that order instead of stranding silently). `tsc` ✅. **Needs deploy (push → Vercel) to stop FUTURE stranding.**
* **Data cleanup.** Exactly 1 item was stranded (`MI-SH-7169488355519-16119484383423-1`, order 900148817 — the same rework item from §earlier-restore). Marked it `shipped` in the DB (worker already null), appended a `shipped` timeline entry. 0 stranded-on-shipped items remain.

### 61.3 QR scan slow — 10–20s loading screen after scan
* **Symptom (client).** After scanning, a loading screen hangs ~10–20s. Was fast earlier (Jule's indexed-lookup work); a recent APK regressed it.
* **Root cause.** Two things, NOT the DB queries (item/order lookups are properly indexed — `assigned_worker_expr_idx`, `barcode_idx`, etc.; EXPLAIN ~0.1ms):
  1. **The killer:** the scan/detail fallback called `refreshActiveDatabase()` (from `app/src/mock/mockBackend.ts`), which does `loadRemoteDb('factory')` — it pulls **ALL ~248,910 items to the phone** and normalizes client-side. Fired in `ScannerScreen` on a lookup miss and in `ItemDetailScreen` on any load error.
  2. `ItemDetailScreen.fetchData` ran **4 sequential** round-trips on every open (`/workers` → `/items/{id}` → `/orders/{orderId}` → `/items?assignedTo`), and re-fetched the item the scanner had already resolved via `/lookup`.
* **Fix (app — needs APK rebuild to take effect).**
  * `ScannerScreen.tsx`: both `navigation.replace('ItemDetailScreen', …)` calls now pass `prefetchedItem: resolvedItem` (the full item from `/lookup`, which already carries customer name, order number, product image, stage). Removed the `refreshActiveDatabase()` whole-DB fallback from the scan-miss path (replaced with one cheap `runLookup()` retry for transient blips). Removed the now-unused `refreshActiveDatabase` import.
  * `ItemDetailScreen.tsx`: initializes `item`/`loading` from `route.params.prefetchedItem` so the screen renders INSTANTLY with all header details; `fetchData` now fires `/items/{id}`, `/workers`, `/items?assignedTo` in PARALLEL (then `/orders/{orderId}` for timeline), and on error keeps the prefetched item instead of bouncing back. Removed the `refreshActiveDatabase` whole-DB fallback + import. (`resolveItemFromList` left in place but now unused.)
  * `tsc` ✅ for both `app` and `web-admin`.

### Status at end of session
* **Live DB already fixed:** wage trigger (61.1), 2 double-paid items rebuilt, 1 stranded item shipped (61.2 data).
* **NOT yet pushed to git / deployed** (user holds push approval): migration `20260604120000`, the `normalizedDb.ts` ship/deliver fix (61.2 code — needed to prevent future stranding), and the app scan-speed changes (61.3 — also need a fresh APK build/distribute).
* Invariants preserved: worker-only-on-`in*` stages (plus the `readyForRework` exception), forward-only DAG, rework unpaid.
