---
name: submit-release
description: Manages App Store and Google Play release controls in Swiss-Knife. Use to submit a build already in TestFlight or internal testing, check approval, release an approved version, or start, pause or change a phased or staged rollout. Covers Google Play production promotion, blocked reviews that require a store account owner, and changing rollout after an app version has already gone live. For producing or uploading the build use ship-ios or ship-android.
---

# Submit a release for review and roll it out

**Codex / Claude Code authorization:** a connected `write` scope delegates operations within the user's request and current workspace role. Call the requested tool directly, omitting `approval`; do not ask for a dashboard code or repeat an authorization already given in this conversation. Preview consequential changes and verify their result. Enabling a write switch is allowed through its tool when the user authorized that setup. A read token or insufficient role still cannot write. The approval-code instructions below apply only when this connection actually returns `approval_required` or an approval `human_action` (for example a restricted or older server). ChatGPT keeps its in-chat controls and permissions. If a dry run returns `needs.approval.human_action`, that connection requires approval even when the user requested the release. Request the approval for this exact submission and wait for its result before setting `dry_run: false`. Creating an approval request leaves the submission pending.

When the host lists only compact gateways, read `help {tool:"submission_submit"}` before dispatch. Use that schema for the preview and confirmation on the same prepared submission, then read the submission status.

Success: the store itself says so. iOS: `swiss-knife:submission_status` after `swiss-knife:store_sync_now` shows the version in review, approved or released. Android: Google Play holds the production release at the fraction you set. A successful tool call is not proof; on Play it only means Google accepted the commit.

## Rules that never bend

- If a tool returns `human_action`, relay the required step and pause only the work that depends on it; continue independent authorized work. After the user completes it, call `verify_with`. Do not retry unchanged refusals.
- On restricted connections only, approval codes come from a signed-in human via `swiss-knife:approval_request`; never invent one. Call it with the gated tool and the same arguments, tell the user what `what_it_grants_in_plain_words` says, send them to `approve.url`, wait for the code, then repeat the SAME call with `dry_run: false` and `approval`. A code is single-use, bound to that exact action (a different `rollout_fraction: 0.5`, `fraction` or `replace_in_review` needs a new one) and expires.
- Always start with `dry_run: true` (the default) on every gated tool. Only the user's own words ("submit it", "ship it to 10%") start a real run; "check if it is ready" never does.
- Set `replace_in_review` only when the user explicitly asks to cancel or replace the release in review. Set `confirm_full_release` only from an explicit request for everyone at once; an existing such request is enough, without another yes. Reuse supplied factual declarations for `acknowledgements`. Keep `provenance_override_reason` in the user's words; do not invent a justification.
- Never move to 100% (`rollout_fraction: 1`) unless the user asked for everyone at once.
- In ChatGPT the model reads `swiss-knife:submission_readiness`, `swiss-knife:submission_status`, `swiss-knife:store_overview` and `swiss-knife:testflight_overview`. Open `swiss-knife:dashboard_open` to inspect and use the in-chat app’s available release controls. A person confirms changes with the current permissions and one in-card confirmation; the model cannot call hidden writes. If a control requires action elsewhere or is not offered, relay its `human_action` and use the full MCP connection or the indicated human step.
- In Codex and Claude Code, use delegated write access as described above. Do not request an approval code proactively.

## Google Play managed publishing

The embedded app’s Store > Release section links to Publishing overview for a real Android app. The link opens Play Console in the browser. Confirm the developer account and package there.

For **turn managed publishing on/off** or **Publish changes** after approval,
start with `help {goal: "manage_play_publishing"}` and read
[the Play publishing workflow](references/play-publishing.md). These are Console
operations, not `edits.commit`, rollout controls, or iOS `submission_release_now`.
When an authorized signed-in browser tool is available, carry out the requested
operation there and verify it; otherwise return the exact `human_action`.
Do not stop at "no MCP tool" or claim that a service-account token can do it.

## Checklist

Copy and tick:

```
- [ ] 1. Build is processed in TestFlight / uploaded to Play internal (else ship-ios / ship-android)
- [ ] 2. submission_readiness has no blocking line; human_action lines relayed
- [ ] 3. submission_prepare done; submission_id kept
- [ ] 4. iOS: build attached, release type and phased release set. Android: fraction chosen
- [ ] 5. Dry run reviewed with the user
- [ ] 6. User-authorized real run sent using the connected permissions
- [ ] 7. Verified against the store
```

## Steps

1. **Find the release.** You need `release_id` and `app_project_id` (`swiss-knife:app_list`, `swiss-knife:release_list`). iOS: `swiss-knife:testflight_overview` must list a processed build. Android: `swiss-knife:submission_upload_status` (platform `android`) must say `uploaded`. If not, stop and use the ship skill.
2. **Readiness.** `swiss-knife:submission_readiness` (`release_id`, `platform`; Android production: `track: "production"`). Fix each blocking line and re-run. A line with `human_action` (App Privacy, a first in-app purchase, a draft review submission, trader status) needs the indicated facts or action. A new iOS app's first submission also has lines for `age_rating`, `app_category`, `content_rights`, `copyright`, `price` and `availability`: fix them with the store-listings skill (`swiss-knife:listing_update` `app_settings`, then `swiss-knife:listing_push` target `app_settings`). Reuse facts and authorization already supplied, and pause only unresolved dependent work. See references/pitfalls.md.
3. **Prepare.** `swiss-knife:submission_prepare`. iOS: optional `release_type: MANUAL`, `AFTER_APPROVAL` or `SCHEDULED` (the last with `earliest_release_date`); use the user's stated timing or the existing version's release policy. Ask only if timing is unresolved. Keep the returned submission id (`swiss-knife:submission_list` shows it again). iOS keeps one open App Store version per app: a refusal with `details.open_version` names the version already open. Tell the user which version it is and its state. Repeat with `reuse_editable_version: true` (it renames that version to this release's number) only if the user wants it renamed, or relay `human_action`.
4. **iOS: attach and configure.** `swiss-knife:submission_attach_build` (needs a processed build). A row's `buildNumber` is the build it intends to ship. Treat the build as attached only when `attachedBuild` is set and `attachedMatchesIntended` is true. Then call `swiss-knife:submission_configure_phased` with `enabled` as the user wants (7-day phased release). Set it before release: it cannot be started on a version that is already fully released.
5. **Android: choose the exposure.** The user names the fraction. For production there is no default: pass `rollout_fraction: 0.1` (or the user's number) to `swiss-knife:submission_promote_production`. Timed steps instead of manual bumps: `swiss-knife:rollout_plan_create`, then `swiss-knife:rollout_plan_control` with `start` (references/pitfalls.md says what it needs).
6. **Dry run.** iOS `swiss-knife:submission_submit`, Android `swiss-knife:submission_promote_production`, with `dry_run: true`. Show the user the readiness and payload. On Android the promote copies the release notes the same versionCode carries on its source track (the promoted row's track first): `wouldCommit.releases` shows them, and `releaseNotes` reports `outcome` (`copied`, `carried`, `none` or `unknown`), `fromTrack` and `languages`. Tell the user which notes production will get. With `none`, production goes out without notes; they can be written afterwards with the store-listings skill (`swiss-knife:listing_push`, target `play_release_notes`), which writes every track carrying the versionCode.
7. **Real run.** If the user asked to submit or release and the preview matches that request, repeat with `dry_run: false`, omitting `approval` in Codex / Claude Code. Do not ask again. Only a restricted connection that actually requires a code uses `swiss-knife:approval_request`. A Play commit that Google already holds in review answers `alreadyInReview: true`: nothing was sent twice.
8. **Release controls.** For an approved iOS version held for manual release, use `swiss-knife:submission_release_now` when the user asks to publish. Android rollout: `swiss-knife:submission_control_rollout` (`halt`, `resume`, `bump` with `fraction`, or `complete`) within the requested exposure. Withdraw an iOS review with `swiss-knife:submission_cancel`. Android cannot un-ship: halt instead.
9. **Verify.** `swiss-knife:store_sync_now` (`mode: "full"` if the mirror looks incomplete), then `swiss-knife:submission_status` and `swiss-knife:store_sync_status`. Report what the store says: iOS `appVersionState`, Android track status, `userFraction` and `stateLabel`. "Sent to Google, not yet published" is not live. Never report success from the call alone.

## When it breaks

One line each; the full table is in references/pitfalls.md (read when any step fails).

- `forbidden` -> read the exact role, scope or human_action requirement. Do not assume a missing approval code: native write connections already use delegated access.
- iOS `swiss-knife:submission_submit` answered `unavailable`, or its answer was lost (a 502, a timeout) -> send the same call again. Once App Store Connect has the version, the call answers `alreadySubmitted: true` with the `externalReviewId` and sends nothing twice. `rate_limited` with `details.reason: submit_in_progress` means another submit for that version is still running: wait `retry_after_seconds`, then repeat.
- `asc_app_setup_incomplete` -> App Store Connect refused the submit for a new app's setup (category, content rights, copyright, price or storefronts). Re-run `swiss-knife:submission_readiness`, fix the named lines with the store-listings skill, then submit again.
- `fully_released_can_not_be_staged` -> the version is already 100% live; a phased release cannot be added. Tell the user; do not retry.
- `changes_not_sent_for_review` -> after a rejection Google sends no change for review by itself. A promote, submit, rollout control or testers change is refused with `error.details.human_action` and never queued (an upload's step arrives as `human_action` on `swiss-knife:submission_upload_status`): relay it, and repeat the call only after the person says the waiting changes were sent for review. A bare retry gets the same answer. A rollout plan shows the same step as `human_action` in `swiss-knife:rollout_plan_list`.
- `play_writes_blocked_after_rejection` -> Google refuses edits after a policy rejection. Relay the Play Console Policy status step and pause the blocked release.
- `play_policy_declaration_incomplete` -> an App content declaration is open. Relay the required human step and pause the dependent release operation.
- `play_release_in_review` -> wait, or the user chooses `replace_in_review`, which cancels the review and must be explicitly requested. Native write connections use delegated authorization.
