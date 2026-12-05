<p>
  <img src="banner.png" alt="Pi Annotate" width="1100">
</p>

# Pi Annotate

**Visual annotation for AI. Click elements, capture screenshots, fix code.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)
[![Browser](https://img.shields.io/badge/Browser-Chrome%20%7C%20Chromium-blue?style=for-the-badge)]()

Pi Annotate gives Chromium a Figma-like annotation layer and delivers the result to the correct live Pi session. The browser can run on your laptop while Pi and the project run on a headless machine elsewhere on your Tailscale tailnet.

Click elements, add comments, and submit. Pi receives selectors, box model data, accessibility details, screenshots, and optional DevTools edit captures.

https://github.com/user-attachments/assets/115b10ca-86e8-4b1c-b8a4-492c68759c58

## How it works

```text
Chromium on your laptop
  in-page session chooser + annotation UI
          │ authenticated HTTPS over your tailnet
          ▼
Tailscale Serve URL
          │ proxies to localhost only
          ▼
Pi Annotate broker on the headless host
          │ private local IPC
          ├── project-a (main)
          └── project-b (feature/header)
```

The browser lists only currently available annotation sessions. Routing uses an opaque session ID; project paths and other private Pi state are not exposed.

## Quick start

### 1. Install the Pi package

```bash
pi install git:github.com/dasomji/pi-annotate-remote
```

Use Pi 1.8.0 or newer for host security fixes, including patched Windows process spawning. The wildcard peer range preserves API compatibility with older hosts; updating this extension does not upgrade a separately installed Pi host.

Restart Pi after installation.

### 2. Load the browser extension

1. Open `chrome://extensions` in Google Chrome or Chromium.
2. Enable **Developer mode**.
3. Click **Load unpacked** and select this package's `chrome-extension/` directory.
   - Git installs normally place it at `~/.pi/agent/git/github.com/dasomji/pi-annotate-remote/chrome-extension/`.
   - Local installs use the `chrome-extension/` directory in that checkout.
4. Pin **Pi Annotate** to the toolbar.

The manifest pins a stable unpacked-extension ID so a broker pairing page can address the annotator. If you loaded an older Pi Annotate build before this identity was pinned, remove that old extension once before loading the new directory. Chrome treats it as a different extension, so its saved broker configuration does not migrate.

### 3. Make a Pi session available

In the project session you want to annotate, run:

```text
/annotate
```

Every invocation starts or reconnects the shared localhost broker, configures Tailscale Serve when needed, and prints:

- a pairing link that expires after five minutes;
- the exact broker endpoint and bearer token as a manual fallback;
- the verified Serve route to the local broker.

The default local broker is `http://127.0.0.1:32179`. Pi Annotate exposes it on the same tailnet HTTPS port, producing an endpoint such as:

```text
https://your-machine.your-tailnet.ts.net:32179
```

Automatic setup is idempotent: an existing matching route is reused, and an unrelated Serve or Funnel route on port `32179` is never overwritten. If Tailscale is unavailable, disconnected, awaiting HTTPS enablement, or has a port conflict, `/annotate` keeps the local broker running and prints a bounded warning instead of a misleading remote URL. Fix the reported condition and run `/annotate setup` to retry.

Tailscale Serve keeps the broker available only on your tailnet. Do **not** enable Tailscale Funnel for this service. See the [Tailscale Serve documentation](https://tailscale.com/docs/features/tailscale-serve) for machine and tailnet setup.

### 4. Pair the browser and choose a session

1. Open the pairing link from `/annotate` in the desktop Chrome or Chromium profile where Pi Annotate is loaded.
2. Pi Annotate opens its own confirmation page. Verify the exact broker origin, then click **Connect**.
3. Approve Chrome's request for access to that broker host.
4. Open a normal `http://` or `https://` page, then click the Pi Annotate toolbar icon to open the centered session chooser over that page. Select a live annotation session and click **Start annotation**.

After a successful start, the session chooser remembers that session for the page's origin (scheme, hostname, and port). On the next visit it preselects the live session as **Last used for this site**. The mapping is only a browser-local recommendation; you can always select another session. The Session chooser opens only on regular pages that can host the Annotator; browser-owned or otherwise uninjectable pages cannot be annotated.

The link contains a one-time pairing code in its URL fragment, not the bearer token. The code is removed from the visible pairing page immediately, can be exchanged only once, and expires after five minutes. Without Tailscale, `/annotate` prints a loopback pairing link for a browser on the same machine. If the link expires or was already used, run `/annotate setup` to create another.

For manual recovery, open the Session chooser’s settings cog. Pi Annotate opens its dedicated extension-owned settings page; paste the endpoint and token printed under **Manual fallback**, click **Save & connect**, and approve host access. The extension requests optional network access only for the selected hostname. `http://localhost` and `http://127.0.0.1` are accepted for same-machine use; remote endpoints must use HTTPS.

Desktop Chrome and Chromium support this extension flow. Chrome on iOS and Android does not support desktop Chrome extensions, so opening the link there cannot connect Pi Annotate; use a desktop extension-capable browser on the tailnet.

## Pi commands

| Command | Effect |
|---|---|
| `/annotate` or `/annotate on` | Make the session available, ensure Tailscale Serve, and print a fresh pairing link plus manual setup values |
| `/annotate status` | Report whether this session is registered and show its known endpoint |
| `/annotate setup` | Re-check Tailscale Serve and print a fresh pairing link plus manual setup values |
| `/annotate off` | Remove this session from the session chooser without stopping the shared broker |

The `annotate` tool uses the same availability flow when Pi decides visual feedback is useful. Browser submissions arrive later as a user message in the selected Pi session; the tool does not hold an agent turn open while you annotate.

If Pi is already working when you submit, the annotation is accepted immediately and added to Pi's native follow-up queue. It runs after the current tools, retries, compaction, and other automatic continuations finish. You can start and submit more annotations without waiting; Pi preserves their follow-up order. This is runtime-idle ordering rather than a guess about whether the broader human task is conceptually complete.

A session remains available until `/annotate off`, Pi exits, or its broker connection is lost. Multiple Pi sessions can be available simultaneously, labelled with project directory and Git branch.

## Browser controls

| Action | How |
|---|---|
| Open the centered in-page session chooser | Click the toolbar icon or use the shortcut shown under the settings cog |
| Set or repair the shortcut | Settings cog → **Edit shortcut**, then assign it in Chrome’s extension-shortcut page |
| Start annotation | Select an annotation session and click **Start annotation** |
| Add an Element annotation | Click the page; consecutive Element annotations remain in the current Interaction step |
| Operate the site | Click **Interact with page**; the two-bar UI is replaced by the Grinsekatze resume bubble |
| Resume annotation | Click the Grinsekatze resume bubble, or focus it and press Enter/Space |
| Review the workflow | Choose **All steps** or an individual step in the viewport filmstrip |
| Delete and restore evidence | Delete from its note card; use **Undo delete** to restore it in place |
| Cycle ancestors | `Alt/⌥` + scroll while hovering |
| Retarget an Element annotation | Use ▲/▼ in its card to move along the exact original DOM branch; controls become read-only after its Interaction step closes |
| Add a comment | Type in the floating note card |
| Minimize the bars | Click `−`; drag the floating Grinsekatze bubble and click it to restore |
| Record browser edits | Enable **Etch**; recording pauses while the site is interactive |
| Include diagnostic CSS context | Open **More options**, then enable **Debug capture** before selecting an element |
| Submit | Click **Submit**; missing mandatory evidence requires explicit confirmation |
| Abort | Click the close control, or press Escape three times and confirm **Abort annotation** |

The interaction-step filmstrip floats directly above a focused two-line composer near the bottom edge. The first accepted Element annotation creates Step 1 lazily. Interacting and resuming arms the next step without creating an empty one. Minimized Annotation mode remains distinct from Interaction mode: minimized page clicks still annotate, while the Grinsekatze resume bubble returns page input to the site. All annotation chrome is hidden during screenshot capture.

Escape never aborts immediately. It first blurs an active annotation field. Three non-repeated Escape presses within two seconds open an accessible confirmation dialog; Escape closes that dialog, and only **Abort annotation** discards the work.

## Delivery and retry

Submission is successful only after the selected Pi session acknowledges it. While delivery is pending, the draft is frozen in a sending state. If the session disconnects, authentication fails, or the network request times out, the annotation UI is restored with a **Retry** button and the complete ordered draft remains available.

## Captured context

**Element context** — Each accepted click freezes selector, text, rectangle, box model, key styles, attributes, and accessibility information. **Debug** adds computed CSS properties, parent flex/grid/layout context, and up to 50 discovered CSS variables at that same point in time.

**Inline note cards** — Comments remain attached to stable Element annotation IDs. If the exact source node disappears, its frozen evidence remains and is marked **Historical — source element no longer exists**. Deletion is undoable for the lifetime of the draft.

**Screenshots** — Screenshots are mandatory Send-time evidence. Sending an Element annotation captures the then-visible viewport and derives its padded crop from that bitmap; no screenshot is taken at the earlier selection click. The first Element annotation sent in an Interaction step supplies that step's representative viewport image. Later Element annotations can therefore have crops from later Send-time bitmaps while retaining their own accepted-click metadata. Capture is serialized and retried up to three total attempts. Exhausted failures remain explicit missing evidence and require confirmation before submission; they are never silently omitted.

**Edit capture** — **Etch** records page changes made during Annotation-mode periods only: inline styles, same-origin CSS rules, classes, attributes, text, and DOM structure. Each non-empty period includes before/after visible-viewport screenshots. Interaction-mode mutations are excluded, and cross-origin stylesheets are reported as warnings.

Example output:

```markdown
## Workflow Annotation: https://example.com
**Context:** Fix the styling issues

## Step 1

**URL:** https://example.com

**Viewport:** 1440×900

**Viewport image:** /tmp/pi-annotate-...-step1-viewport.png

### Element 1

- Selector: `#submit-btn`
- Tag: **button**
- Classes: `btn, btn-primary`
- Text: "Submit"
- Rectangle: 120×40px at (320, 480)
- Accessibility: role=button, name="Submit", focusable=true
- **Comment:** Make this blue with rounded corners

**Crop image:** /tmp/pi-annotate-...-step1-element1-crop.png
```

## Security and storage

- The broker listens on `127.0.0.1` by default; Pi Annotate configures Tailscale Serve on the broker port to provide tailnet HTTPS.
- Browser requests require a random bearer token stored in `chrome.storage.local` and restricted to trusted extension contexts.
- Session recommendations store only page origins, opaque session IDs, and timestamps in browser-local storage; they contain no broker token or Pi transcript data.
- Pairing links contain only a random 256-bit, memory-only code in the URL fragment. The code expires after five minutes, works once, and is exchanged for the token only after extension confirmation.
- The pairing page addresses one pinned extension ID; the extension validates the page's browser-provided tailnet URL and derives the broker origin from it rather than trusting message data.
- The token file is mode `0600`; runtime/state directories and local IPC are private to the user.
- The dedicated settings page and pairing confirmation request optional host permission for only the configured broker hostname; the in-page Session chooser never receives the bearer token.
- Broker responses expose session `{id, label}` only, not absolute paths or transcript data.
- Request bodies, local IPC messages, and browser responses are bounded.
- Screenshot payloads and credentials are never logged by the broker or service worker.

Default host paths:

| Data | Default |
|---|---|
| Token with `XDG_STATE_HOME` | `$XDG_STATE_HOME/pi-annotate/broker-token` |
| Token fallback | `~/.local/state/pi-annotate/broker-token` |
| Socket/lock with `XDG_RUNTIME_DIR` | `$XDG_RUNTIME_DIR/pi-annotate/` |
| Socket/lock fallback | `/tmp/pi-annotate-<uid>/` |

Advanced overrides: `PI_ANNOTATE_PORT`, `PI_ANNOTATE_RUNTIME_DIR`, `PI_ANNOTATE_STATE_DIR`, `PI_ANNOTATE_SOCKET`, `PI_ANNOTATE_TOKEN_FILE`, and `PI_ANNOTATE_ALLOWED_ORIGINS`. Set `PI_ANNOTATE_TAILSCALE=off` to disable automatic Serve configuration intentionally.

## Project layout

| File | Purpose |
|---|---|
| `index.ts` | Pi command/tool registration, session label, result formatting |
| `types.ts` | Annotation data interfaces |
| `broker/daemon.js` | Detached shared broker lifecycle |
| `broker/server.js` | HTTP API, authentication, pairing, routing, acknowledgements |
| `broker/client.js` | Pi session registration, protocol upgrades, and reconnecting local IPC client |
| `broker/pairing.js` | Pairing-link creation, stable annotator identity, and tailnet handoff page |
| `broker/tailscale.js` | Conflict-safe automatic Tailscale Serve setup and endpoint discovery |
| `chrome-extension/background.js` | In-page Session-chooser routing, settings-page opening, origin recommendations, credential storage, broker requests, pairing exchange, screenshots, tab injection |
| `chrome-extension/session-chooser.js` | Centered in-page Session chooser, refresh, recommendation, focus management |
| `chrome-extension/pair.html` / `pair.js` | Trusted broker confirmation and host-permission request |
| `chrome-extension/settings.html` / `settings.js` | Manual connection recovery and shortcut settings |
| `chrome-extension/content.js` | Annotator entry point and orchestration across draft, capture, lifecycle, navigation, and presentation adapters |
| `chrome-extension/content-styles.js` | Annotator stylesheet module |
| `chrome-extension/content-inspect.js` | Element inspection: selectors, box model, accessibility, debug styles |
| `chrome-extension/content-capture.js` | Screenshot cropping and badge stamping |
| `chrome-extension/content-etch.js` | Etch edit recording, DOM/CSS diffing, before/after screenshots |
| `chrome-extension/content-run.js` | Annotation-run lifecycle, legal transitions, and stale async-operation guards |
| `chrome-extension/content-navigation.js` | Exact form and Navigation API replay descriptors |
| `chrome-extension/content-dialogs.js` | Annotation dialog DOM, focus return, and focus trapping |

There is no Native Messaging host and no build step.

## Development

```bash
npm ci
npm test
npm run check
npm run install:e2e
npm run test:e2e
npm pack --dry-run
```

Development and CI pin Pi host 1.8.0 in `devDependencies` and the lockfile.

`check` checks every JavaScript/TypeScript file for syntax, type-checks the Pi integration and annotation processing modules, and checks version consistency. `typecheck` runs the TypeScript check alone.

Draft tests exercise selection followed by Send, and validate delivered payloads with the receiving validator. Chromium tests cover DOM behavior; one delivery test also uses the real broker and Pi session client. The production-manifest permission test covers waiting for native approval; accepted and denied permission responses are covered by the settings and pairing unit tests.

Reload the unpacked extension at `chrome://extensions` after changing browser files. Restart or reload Pi after changing `index.ts`.

The broker is detached and shared by Pi sessions. A protocol-version change replaces an older broker automatically. For ordinary broker changes that keep the same protocol version, stop the current process using the PID in `broker.lock`; the next `/annotate` invocation starts the updated code:

```bash
RUNTIME_DIR="${PI_ANNOTATE_RUNTIME_DIR:-${XDG_RUNTIME_DIR:+$XDG_RUNTIME_DIR/pi-annotate}}"
RUNTIME_DIR="${RUNTIME_DIR:-/tmp/pi-annotate-$(id -u)}"
kill "$(cat "$RUNTIME_DIR/broker.lock")"
```

## Troubleshooting

| Problem | Fix |
|---|---|
| Session chooser says no sessions are available | Run `/annotate` in the target Pi session, then click the circular **Refresh** icon |
| `/annotate` reports a Tailscale warning | Resolve the reported connectivity, HTTPS-consent, or port-conflict condition, then run `/annotate setup` |
| Broker cannot be reached | Copy the exact endpoint printed by `/annotate`; check `tailscale status` and `tailscale serve status --json` |
| Access was not granted | Click **Connect** on the pairing confirmation again (or **Save & connect** for manual setup) and approve the host-access prompt |
| Pairing link says Pi Annotate was not found | Load or reload the pinned extension in desktop Chrome, then run `/annotate setup` and open the new link in that browser profile |
| Pairing code is invalid or expired | Run `/annotate setup` and use the new link within five minutes |
| Authentication fails | Run `/annotate setup` and pair again, or paste the current manual fallback token |
| Delivery fails after annotation | Keep the UI open, refresh the session list if needed, then click **Retry** |
| Session-chooser shortcut does not work | Open the settings cog, check whether it says **Not set**, then click **Edit shortcut** and assign a non-conflicting key in Chrome |
| In-page chooser does not appear | Open a normal `http://` or `https://` page. Browser-owned or uninjectable pages cannot host the Session chooser or Annotator |
| Broker code did not update | Stop the detached broker using the development command above, then run `/annotate` |
| Browser and Pi are on the same machine | Use `http://127.0.0.1:32179` in connection settings; HTTPS is still required for non-local hosts |

The public `GET /health` endpoint returns only broker health and protocol version. Session listing and delivery require the bearer token.

## Credits

Pi Annotate was originally created by [Nico Bailon](https://github.com/nicobailon). This repository is a fork of [nicobailon/pi-annotate](https://github.com/nicobailon/pi-annotate) and preserves the original project's MIT license and attribution.

## License

MIT
