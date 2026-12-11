# @koma-community/sdk

[![Test and publish](https://github.com/koma-community/sdk/actions/workflows/publish.yml/badge.svg)](https://github.com/koma-community/sdk/actions/workflows/publish.yml)
[![Node.js >= 22](https://img.shields.io/badge/node-%3E%3D22-brightgreen)](https://nodejs.org/)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE)

Dependency-free JavaScript and TypeScript client (Node.js 22+) for an installed [Koma](https://koma.run) executable, packaged as a standalone ESM module with TypeScript declarations from Koma's Open SDK ([`aula-id/koma`](https://github.com/aula-id/koma/tree/main/src-core-sdk)).

No runtime dependencies, native addons, postinstall hooks, or automatic engine downloads.

## Prerequisites

- **Node.js 22 or newer**
- An installed, SDK-capable **`koma`** executable:
  - **macOS / Linux:** `curl -fsSL https://koma.run/install.sh | sh`
  - **Windows (PowerShell):** `irm https://koma.run/install.ps1 | iex`

Verify your installation:

```sh
koma --version
koma sdk --help
```

For full engine installation details and wire-level guarantees, see Koma's [Open SDK guide](https://github.com/aula-id/koma/blob/main/src-core-sdk/README.md) and [Protocol Contract v1](https://github.com/aula-id/koma/blob/main/src-core-sdk/protocol/CONTRACT.md).

## Installation

### From npm

```sh
npm install @koma-community/sdk
```

### From a local tarball

```sh
npm install /path/to/koma-community-sdk-0.1.0.tgz
```

## Quick Start

```js
import { Client } from '@koma-community/sdk';

const client = new Client({ executable: '/absolute/path/to/koma' });
try {
  console.log(await client.probe());
  const session = await client.create({ cwd: '/absolute/workspace' });
  console.log(session.sessionId); // save for explicit resume

  const result = await session.submit({ text: 'Explain this repository' });
  if (result.disposition === 'started') {
    console.log(await session.waitTurn(result.turn_id, { timeoutMs: 120_000 }));
    console.log((await session.getState()).messages);
  }
} finally {
  await client.close();
}
```

See [`examples/bot.mjs`](examples/bot.mjs) for a runnable script (`node examples/bot.mjs /absolute/workspace`).

## Core Concepts

### Configuration, Policy, and Approvals

- `executable` defaults to `koma` on `PATH`.
- `client.configure({ providers, models })` configures providers and model roles before creating a session. `session.configure(...)` swaps providers or roles while a session is running; the next `submit` uses the updated configuration. New providers require `api_key`; omitting it on later updates keeps the stored key. Replies contain names and UUIDs, never keys.
- `create` defaults to `{ plan: 'forbid', approval: 'reject' }`. `reject` denies approval-requiring gates—it does not deny every tool and is not a sandbox.
- `resume({ session_id })` preserves existing policy and `cwd` unless explicitly overridden (subject to daemon idle guards).
- External tool approvals require `external_approvals: true`, normally paired with `policy: { plan: 'forbid', approval: 'default' }`. Read `pending_approval.call_id` from `getState()` and respond with `approve(callId, true | false)`. Plan and mission gates are visible in `state.gate` but unsupported for external approval.

### Turns and Attachments

- `submit({ text, attachments })`, `enqueue(...)`, `interrupt(turnId)`, and `interruptAndSubmit(turnId, input)` preserve typed daemon dispositions (`started`, `queued`, `interrupted`, `rejected`).
- `enqueue` admits follow-ups to a five-entry FIFO/coalescing queue without reserving a future turn ID. `interruptAndSubmit` retains `interrupted_turn_id` even on partial failure.
- Attachments are `{ kind: 'image_file', path: '/absolute/chart.png' }` or `{ kind: 'pasted_text', text: 'context', name: 'label' }`. Image paths are absolute local files on the daemon host (not uploads).
- Default bounds: non-blank primary prompt (`<= 2 MiB` UTF-8), up to `16` attachments, `<= 2 MiB` per pasted text, and `<= 32 MiB` aggregate attachment bytes.

### Streaming Events, Backpressure, and Lifecycle

- `for await (const event of session.events())` supports one consumer at a time and yields full `state` replacements, proven `output_append` suffixes, and informational `turn` updates. Revisions and UTF-8 byte offsets prevent duplicate appends; offset/revision mismatches or sequence gaps trigger authoritative state readback, while non-monotonic sequences close the adapter.
- Bounded buffers: `256` events / `64 MiB` event queue, `64` pending requests, `64 MiB` outbound buffer, `64 KiB` stderr tail, and `40 MiB` max frame size.
- Event queue overflow clears buffered events, pauses buffering, and raises `SdkError` with `code: 'event_overflow'` through event consumption while keeping control requests and polling waits (`submit` / `waitTurn`) usable. Catch `event_overflow` and start a new `session.events()` iterator to re-enable buffering and yield a resynced `state` event (`resynced: true`) before later output.
- Requests accept `{ signal, timeoutMs }`. Cancelling a local await does not interrupt a Koma turn—use `interrupt(turnId)` explicitly.
- A dispatched mutation with a lost reply throws `DeliveryUnknownError` (carrying available `requestId`, `sessionId`, `turnId`) and is never automatically retried. Read state before deciding how to proceed.
- `waitTurn` reports the final observed turn record (`finished` only means execution ended normally, not goal success). A newer turn hiding the target raises `TurnReplacedError`; timeout raises an observation error.
- `detach`, `close`, and stopping event iteration never stop or delete the daemon session.

## Discovery and Gating

`probe()` returns a `hello` payload containing `capabilities` (always the ten v1 methods) plus `methods`, `features`, `events`, and `limits`. Older adapters omit the four newer fields, which default to `[]`, `[]`, `[]`, and `{}`.

Gate post-v1 calls with `supports(method)` on a `Host` or `Session`. Unsupported methods fail locally with `unsupported_method` (`delivery: 'not_sent'`) before writing to the subprocess:

```ts
const host = client.host();
if (await host.supports('config.get')) {
  console.log(await host.getConfig());
}
```

## Host: Calls Without a Session

`client.host()` returns a handle for session-less calls on an unbound adapter started on first use. Because the adapter is stateless, `Host` transparently recycles it after `HOST_RECYCLE_AFTER` (60,000) requests—well before `limits.request_ids` (65,536)—or after an adapter failure. In-flight requests finish on the old adapter, and failed calls are never retried. Close with `host.close()` (also closed by `client.close()`).

```ts
const host = client.host();
try {
  const view = await host.getConfig(); // ConfigView, view "global"
  const preview = await host.deleteProvider({
    provider_uuid: 'prov-1',
    if_revision: view.revision,
    dry_run: true,
  });
  console.log(preview.removed.models_removed); // nothing written

  const done = await host.deleteProvider({
    provider_uuid: 'prov-1',
    if_revision: view.revision,
  });
  console.log(done.config.revision, done.propagation);

  await host.deleteModel({ model_uuid: 'model-1' });
  await host.unassignRole({ role: 'planner' }); // global scope; changed: false if unassigned
} finally {
  await host.close();
}
```

`host` exposes `configure`, `getConfig`, `deleteProvider`, `deleteModel`, `unassignRole`, `setToolPolicy`, `setSubagentRisky`, `setSkillRoots`, plus the sessions, usage, skills, and room/template methods below. Config views redact secrets: providers report `has_key` / `key_state`, OAuth connections report `has_token`, and endpoints strip userinfo, query, and fragment (`endpoint_redacted: true`). Never feed a redacted endpoint back into `configure`. See [`examples/config.ts`](examples/config.ts).

## Session Settings and `session_info`

A `Session` exposes the same config methods (with `getConfig()` defaulting to `view: 'session'`) plus session-scoped controls. `unassignRole` defaults to global scope unless `scope` is passed; `clearMainPin()` clears only the session's own Main pin:

```ts
const session = await client.create({ cwd: '/absolute/workspace' });
console.log(session.sessionInfo); // name, effort, routes, limits, daemon, observed_at_ms

const effort = await session.getEffort({ wait_ms: 3000 }); // state: "ready" | "loading" | "unsupported"
if (effort.options.includes('high')) {
  await session.setEffort({ effort: 'high', if_main_model: effort.main_model_uuid });
}

await session.setLimits({ max_output_tokens: 4096 }); // 0 means auto
console.log(await session.getLimits(), (await session.info()).limits);

await session.setInternet({ mode: 'full' }); // 'simple' | 'full'
console.log(await session.getState()); // state.messages carry tool_calls/tool_call_id; state.subagents lists minions

await session.clearMainPin(); // clears session Main pin; effort resets
console.log(session.requestsRemaining);
```

`session_info` travels alongside `state` in `create`, `resume`, `state`, and session config mutation results. It updates independently of `state.revision` and without emitting an event; the client keeps the highest `observed_at_ms`. Call `info()` or `getState()` to refresh it (`sessionInfo` is `null` on older adapters).

Watch `session.requestsRemaining`: before it reaches `0`, close the client and `resume` the session from a new one.

## Sessions

Available on `Host`, `Session`, and `Room` handles:

```ts
const host = client.host();
const page = await host.listSessions({ kind: 'all', limit: 100 }); // newest first; pass next_cursor back
await host.renameSession({ session_id, name: 'Nightly' });
await host.stopSession({ session_id }); // disconnects all clients of that daemon
await host.deleteSession({ session_id });
```

- `listSessions` never writes lock files.
- `renameSession` refuses another live coding session (`reason: 'live'`); rename from an adapter bound to it or stop it first.
- `deleteSession` refuses `bound_self`, `live`, and `session_locked`. A failure mid-deletion raises `DeliveryUnknownError` with `reason: 'partial_delete'` and `written: true` (repeating the delete is valid).
- `stopSession` on an inactive session returns `{ stopped: true, was_live: false }`.
- `readTranscript({ session_id, since?, limit? })` reads persisted coding session messages from disk without starting a daemon (oldest first, secrets scrubbed). Pass the last seen `id` as `since` while `next_since` is non-null. Rooms are rejected with `out_of_range` (use `room.history()`).
- `create({ cwd, name })` requires adapter feature `create.name` (trimmed, 1–200 chars, no control characters). If renaming fails after creation, the session still succeeds with `rename_failed` in `session.warnings`.

See [`examples/sessions.ts`](examples/sessions.ts) and [`examples/resume.ts`](examples/resume.ts).

## Usage

```ts
const report = await host.queryUsage({
  from_at,
  to_at,
  group_by: 'model',
  bucket: 'day',
});
console.log(report.ledger, report.totals.cost, report.groups, report.buckets);
```

Defaults to the last 30 days with no grouping or bucketing. `ledger` is `'missing'` when nothing has been recorded. Windows exceeding 400 days or 1,000 buckets fail with `reason: 'range_too_large'`; queries exceeding 2 s fail with `reason: 'query_timeout'`. Avoid polling faster than every 30 s to minimize contention with daemon ledger writes. See [`examples/usage.ts`](examples/usage.ts).

## Skills

```ts
const list = await host.listSkills({
  scope: 'all',
  workdir: '/absolute/project',
  include_diagnostics: true,
});
const detail = await host.getSkill({ tier: 'global', name: 'code-review', include_raw: true });
const file = await host.readSkillFile({
  tier: 'global',
  name: 'code-review',
  path: 'notes/checklist.md',
});
const made = await host.createSkill({
  scope: 'computer',
  name: 'my-skill',
  description: '...',
  instruction: '...',
});
await host.updateSkill({
  tier: 'global',
  name: 'my-skill',
  generation: made.skill.generation,
  patch: { description: 'new' },
});
await host.installSkillZip(zipBytes, { scope: 'project', workdir: '/absolute/project' });
await host.removeSkill({ tier: 'global', name: 'my-skill' });
```

- Existing skills are addressed by `(tier, name)`: `global`, `claude`, `project-agent`, `project-agents`, or `extra-root:<n>`. `claude` and `extra-root:*` are read-only (`reason: 'read_only'`).
- New skills use `scope`: `'computer'` or `'project'` (project tiers require `workdir` on an unbound `Host`).
- Pass the last read `generation` to `updateSkill` / `removeSkill` for compare-and-swap protection (`reason: 'stale'` on conflict).
- `installSkillZip(bytes, params)` validates against `limits.skills.inline_zip_bytes` (default 28 MiB) before base64 encoding (`reason: 'too_large'`). For larger archives, use `installSkill({ scope, path: '/absolute/skill.zip' })`.
- `propagation.skills` reports `next_rebuild` (coding sessions) or `room_restart` (rooms).

See [`examples/skills.ts`](examples/skills.ts).

## Rooms

```ts
const rooms = await host.listRooms({ live: true });
const room = await client.roomOpen({ parent_session_id }); // starts room if needed
// or: await client.roomAttach({ session_id: roomSessionId });
console.log(room.epoch, room.attachResult.tail, room.attachResult.roster);

await room.send({ text: 'check the login page', to: 'scout' }); // shell: true sends "!" + text
for await (const event of room.events()) {
  if (event.event === 'room.line') console.log(event.line.author, event.line.text);
  else if (event.event === 'room.closed') console.log(event.reason); // taken_over | daemon_exit | stream_error
}
await room.close(); // pass { stop: true } to also stop the room daemon
```

- **Methods:** `send`, `interrupt`, `control`, `status`, `history`, `shelf`, `item`, `trajectory`, `reports`, `spend`, `team`, `setModel`, `upsertAvatar`, `removeAvatar`, `reattach`, `reopen`, `events`, and `close`. Disk-backed reads keep working after the live view ends. `send` is never retried (`DeliveryUnknownError` on lost reply).
- **Events & recovery:** `room.events()` yields current-epoch events (`room.line`, `room.delta`, `room.status`, `room.notice`, `room.gap`, `room.closed`). On `room.gap`, envelope sequence holes, or client-side `event_overflow`, the iterator catches up via `room.history` and emits recovered lines (`recovered: true`) followed by a recovered `room.status`.
- **Single live subscriber:** Attaching from another client takes over the live stream; the displaced subscriber sees `room.closed` with `reason: 'taken_over'` and stops iterating without auto-reattaching. Call `reattach()` (or `reopen()` after `daemon_exit`) to take the view back in a new epoch.
- **Team configuration:** `room.team()`, `setModel`, `upsertAvatar`, and `removeAvatar` default to `target: 'room'`; pass `target: 'template'` or use `host.getTeam()` / `setTeamModel` / `upsertTeamAvatar` / `removeTeamAvatar` to edit `~/.koma/room`. Guard concurrent edits with `if_revision: team.revision`.

See [`examples/room.ts`](examples/room.ts).

## Errors and Forward Compatibility

With feature `errors.reason`, `SdkError` may include `reason` (branch on `reason`, never on human-readable messages), `binding` / `allowed` (wrong binding), `written` (`true` when an `unknown` outcome committed bytes), and `detail`. Lost mutation replies throw `DeliveryUnknownError`:

```ts
try {
  await host.deleteProvider({ provider_uuid, if_revision });
} catch (e) {
  if (e instanceof SdkError && e.reason === 'stale') {
    // Re-read config, then decide
  } else if (e instanceof DeliveryUnknownError && e.written) {
    // Committed but unverified: read back
  } else {
    throw e;
  }
}
```

Post-v1 enum-like strings (`reason`, `binding`, `key_state`, `origin`, `propagation` values, effort `state`, `kind`/`tier`/`scope`, room line `kind`, lane `phase`, etc.) are open and typed to pass unknown strings through unchanged. Closed v1 enums (`role`, `gate.kind`, `turn.state`, `disposition`, `Policy`, and `ModelRoleName`) remain strictly validated.

## Development & Testing

```sh
npm ci
npm test
npm pack --pack-destination /tmp
```

- `npm run build` compiles ESM JavaScript and `.d.ts` files into `dist/` (also invoked automatically via `prepack` when packing or publishing).
- `npm test` requires **Python 3** and Koma's conformance fake adapter (`fake_adapter.py`), looked up by default at `../koma/src-core-sdk/conformance/fake_adapter.py`. Set `KOMA_TEST_ADAPTER` to point to a custom path and `PYTHON` to select the Python interpreter.
- The scripts in [`examples/`](examples/) run against a real Koma binary and submit live provider-backed inference.

## Publishing to npm

Requires an npm account with two-factor authentication (2FA) and publish permissions in the `koma-community` npm organization. **Publish `@koma-community/sdk` before `@koma-community/koma-acp`.**

1. **Initial release (manual):**
   ```sh
   npm login
   npm ci && npm test
   npm publish --access public
   ```
2. **Configure Trusted Publishing for future releases:**
   In the npm package settings for `@koma-community/sdk` → **Trusted publishing → GitHub Actions**, configure:

   | Field | Value |
   | --- | --- |
   | Organization | `koma-community` |
   | Repository | `sdk` |
   | Workflow filename | `publish.yml` |
   | Environment | *(leave empty)* |

   Enable direct `npm publish`. See [npm Trusted Publishing](https://docs.npmjs.com/trusted-publishers/).
3. **Subsequent releases (automated via tag):**
   ```sh
   git pull --ff-only
   npm version patch
   git push --follow-tags origin main
   ```
   Pull requests and pushes to `main` run tests; pushing a `v*` tag matching `package.json` packs and publishes via OIDC.

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
