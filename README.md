<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="Workspace Activity Sort — a host-only DeepSeek Harness plugin. An illustrative sidebar lists running workspaces Atlas and Beacon first in title order, then Chorus and Delta by newest activity. Sessions inside a workspace never move.">
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/dsh-workspace-activity-sort"><img src="https://img.shields.io/npm/v/dsh-workspace-activity-sort?style=flat-square&amp;labelColor=0B1326&amp;color=245FD1" alt="npm version"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-245FD1?style=flat-square&amp;labelColor=0B1326" alt="MIT license"></a>
  <a href="https://github.com/deepseek-ai/deepseek-harness"><img src="https://img.shields.io/badge/DeepSeek%20Harness-host%20plugin-0A7F5E?style=flat-square&amp;labelColor=0B1326" alt="DeepSeek Harness host plugin"></a>
</p>

**Workspace Activity Sort** is a host-only [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) plugin that keeps the workspaces you're using at the top of the sidebar. Running workspaces come first, sorted by title; the rest follow by newest session activity. Only whole workspace sections move — sessions inside a workspace keep their order.

## Ordering rules

| Group | Which workspaces | Sort key |
| --- | --- | --- |
| **Running** | Has at least one running, visible session | Workspace title, A → Z |
| **Recent** | Every other workspace | Its newest qualifying session activity, newest first |

Ties are resolved by workspace title (case-insensitive, numeric-aware), then by a stable workspace ID. Workspaces with no qualifying sessions fall to the end of the recent group, by title.

Only visible conversation activity counts. Archived sessions, blank drafts, and sessions with `origin: 'subagent'` are ignored for both recency and the running flag. Only registered workspaces take part; the **Ungrouped** bucket is never reordered.

**Running** means an agent turn is in progress, including when it is waiting for approval or an answer. A finished-but-unread session does not count. **Activity time** is the host session-list timestamp: the latest user-authored durable message (or the session's creation time), matching the sidebar's own **Last updated** ordering.

### Durable by design

Sorting rewrites the host's durable registry order, so the result persists across restarts. Disabling the plugin stops future passes but leaves the last computed order in place. A manual workspace drag is not a lasting override: workspace edits schedule another pass, and the sorter reapplies its computed order.

## How it works

<p align="center">
  <img src="./assets/readme/how-it-works.svg" width="100%" alt="Host-side flow: read workspace order and session metadata, compute the desired order, then apply only the needed whole-workspace moves with insertBefore. The existing registry stream updates the sidebar; session rows inside a workspace never move.">
</p>

The sidebar follows the host's durable workspace order. There is no separate client-side workspace sort hook, so the plugin runs entirely on the host and expresses the order through `ctx.workspaceRegistry.insertBefore` — one whole-workspace move at a time. It never reads session order for its decision and never writes a session row.

- **Workspace data:** rows, titles, session membership, registry order, and archived session IDs from `ctx.workspaceRegistry`.
- **Session data:** a baseline from `ctx.sessionController.list()`, then `api-session/activity`, `api-session/status`, `api-session/added`, and `api-session/removed` events.
- **Workspace edits:** `domain/changed` events in the `workspace` domain.

Passes are debounced. Each pass reads the committed order, computes the desired order, and applies only the moves still needed; if the order already matches, nothing is written. The first pass waits for a successful session-list baseline. If the Session controller is temporarily unavailable, the plugin retries a few times with backoff and stays passive rather than guessing from incomplete data.

## Install

Published on npm as [`dsh-workspace-activity-sort`](https://www.npmjs.com/package/dsh-workspace-activity-sort). In DSH, install the bundle by package name:

```
plugin_manager action=install_bundle target=dsh-workspace-activity-sort
```

From a source checkout, point `target` at the absolute path to the directory instead:

```
plugin_manager action=install_bundle target=<absolute path to this directory>
```

The bundle declares the `workspace-sort` row through `dsh.bundle.patch`.

## Configuration

```yaml
- insert:
    - id: workspace-sort
      name: dsh-workspace-activity-sort
      config:
        enabled: true
        debounceMs: 350
```

| Field | Default | Effect |
| --- | --- | --- |
| `enabled` | `true` | `false` keeps the bundle loaded but stops all reordering. |
| `debounceMs` | `350` | Quiet period, in milliseconds, after an activity change before a reorder pass. |

## Development

Requires Node.js `^22.19.0 || >=24.0.0`. Run the test suite with:

```bash
npm test
```

The suite covers running priority and title order, recency, tie-breakers, archived/blank/subagent exclusions, and stable ID ties. The pure ordering rules live in `lib/sort.mjs`; host integration lives in `lib/index.js`.

## License

[MIT](./LICENSE) © dsh-workspace-sort contributors
