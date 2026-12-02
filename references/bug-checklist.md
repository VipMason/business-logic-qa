# High-Frequency Bug Checklist (Static Pre-Scan & Browser QA)

Use this checklist during Phase 1 (code pre-scan) and Phase 3 (live browser verification) to catch subtle logic breaks that appear "working" on the surface.

## 1. Fake Interactions & Missing Persistence
- **Mock-only batch actions**: Dropdown/bulk buttons (`批量打标签`, `批量分配`, `加入计划`) that show a success toast without opening a modal or sending an API request.
- **Local-only toggles**: Star/favorite icons or quick-tag `+` buttons that mutate a reactive `ref`/array or `localStorage` without calling a backend endpoint; verify with `F5` reload.
- **Incomplete edit mapping**: Detail/edit drawers whose `editFormData` or `onSave` mapper drops fields (`address`, `region`, `orgId`, `notes`), causing edited fields to stay `—` after saving and reloading.
- **Empty/stub exports**: PDF/Excel export endpoints returning HTTP 200 with a tiny (e.g., 15-byte) empty or broken blob; always inspect downloaded file size.

## 2. Filters, Metrics & Status Discrepancies
- **Advanced filter enum mismatch**: Filter UI sends display labels (`高优先级`) while backend queries short codes (`HIGH`, `URGENT`), returning `0` rows.
- **Dropped filter params**: Filter drawer stores `tags` array while page builder reads `tagId`, sending queries with no tag parameter at all.
- **Frontend status override bug**: List `displayStatus(row)` derives status solely from date comparisons (e.g., `endDate < today`) without first checking persisted `row.status` (e.g., `已终止` after early renewal), causing superseded records to keep displaying as green `有效`.
- **Stale stat cards**: Completing a child item inside a modal (e.g., fulfillment step, sub-task) updates modal progress but forgets to call `loadStats()`, leaving top KPI cards stale until `F5`.
- **KPI vs. list drill-down mismatch**: Clicking a KPI card sends a different query condition than the SQL that computed the KPI count.

## 3. Forms, Imports & Links
- **Accidental Enter-key form submit**: `<el-form>` without `@submit.prevent` reloads the entire hash URL with query params when pressing `Enter` in a date/text input.
- **Missing field linkage**: Selecting a source date (e.g., `birthDate` or `startDate`) does not auto-calculate derived fields, or org/category dropdowns have empty dictionaries (`无数据`).
- **Import field gaps & dead links**: Import wizard lacks required business dimensions (such as org/region/category needed for downstream stats/filters), or `字段说明` / `导入帮助` links have no click handler.

## 4. Downstream Business Linkage & Cleanup
- **Broken cross-module handoff**: Updating a primary category or qualification still shows `0` linked items or "please maintain attributes first" in a linked tab.
- **Missing communication log**: Sending an in-app notification returns HTTP 200, yet the recipient's communication history drawer still shows empty history.
- **Orphaned downstream records on delete**: Soft-deleting a master record removes it from the main list while leaving active (`deleted=0`) tasks, plans, alerts, or bindings in child tables.

## 5. Navigation, Dialogs & Legacy Copy
- **Sidebar prefix highlight collision**: Navigating to `/entity/sub-page` highlights both `/entity` and `/entity/sub-page` in the sidebar menu.
- **Uncaught confirm-dialog cancel**: `await ElMessageBox.confirm(...)` without `try/catch` or `.catch(() => {})` throws `Uncaught (in promise) cancel` in the browser console when the user clicks Cancel.
- **Legacy domain copy & status color**: Leftover template module tags, stale hint tooltips, or status badge checks looking for an old status word (`=== '活跃'` instead of `'生效中'`) rendering active records in grey.

## 6. Deployment & Migration Compatibility
- **SQL dialect errors**: Migration scripts using MariaDB-only syntax (`ALTER TABLE ... ADD COLUMN IF NOT EXISTS`) fail with syntax error `1064` on MySQL 8.0, leaving required tables missing.
- **Missing external integration config**: Clicking external sync buttons throws raw `500` / uncaught promise errors instead of showing clear configuration guidance.

## 7. Multi-Surface & Cross-Surface Data Consistency
- **Misleading scope labels on H5**: Mobile staff H5 subtitles claim "all records within permission scope" while passing `onlyMine=true`, showing `0` when unassigned or peer records exist on Web admin.
- **Missing H5 navigation entries**: Secondary H5 pages exist in router (e.g., all-records pool) but have no button/link from the H5 module home page.
- **Missing `@change` triggers on mobile**: Date pickers or filter radios on H5 lack a Query button AND lack `@change="load"` (or omit `()` like `@change="page=1;loadList"`), making mobile filters dead.
- **Cross-surface state/count/content drift**: Actions completed on Web admin fail to appear (or show stale status/counts/details/notifications) on mobile H5 or mini-program, or actions on mobile fail to sync back to Web admin.
- **Client H5 / mini-program binding & visibility gaps**: After SMS/portal login and account binding, timeline records, uploaded files, reminders, or confirmed results are missing, inaccessible, or show stale snapshots.
- **Catch-all route leakage across shells**: Visiting an unknown H5/mobile path falls back to the desktop Web dashboard instead of staying inside the H5/mini-program shell.

## 8. Backend Rules, State Guards & Non-Standard Edge Cases (`[Unit/API]`)
- **Clean/unseeded dictionary traps**: Fresh `clean` deployments leave required config tables (`region`, `org`, `owner`) empty while dashboards render hardcoded demo lists, blocking creation out of the box.
- **Null / immutable-collection crashes**: `Set.of(...)` / `List.of(...)` / `Map.of(...)` invoked with nullable DB fields throws `NullPointerException` (`HTTP 500`) on edge payloads.
- **Non-idempotent sync counters**: Repeatedly clicking sync with zero source changes reports inflated `repaired`/`updated` counts (e.g., `affected - added * 2` double-counting MySQL `ON DUPLICATE KEY UPDATE`).
- **State-machine guard bypasses**: Resolving alerts before handling, re-submitting terminal records, or direct API calls performing role-restricted actions hidden only in the UI.
- **Silent synthetic fabrication vs. empty-pool guards**: Insufficient candidate pools silently fabricate synthetic records and pollute real registries/metrics instead of warning or leaving unfilled targets explicit.
- **Split-brain SSO identity**: Portal/mini-program SSO generates a blank anonymous profile (`用户XXXX`) instead of linking the already-bound real user record matching the same verified phone/ID.
- **Hardcoded domain/org fallbacks**: Blank region or institution fields default silently to a hardcoded placeholder region or masked organization string (`**中心`).
