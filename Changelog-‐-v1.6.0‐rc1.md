This changelog covers the upcoming v1.6.0-rc1 release.

**Previous release:** v1.5.8 (2026-11-21)  

## Highlights

- Run Docker containers alongside QEMU, IOL, Dynamips and VPCS nodes, with built-in FRR templates for common routing labs.
- Author and import complete labs in YAML, and attach up to three extra disks to QEMU nodes through their templates.
- Capture packets live, inspect them in the browser, export pcapng, or open the stream in desktop Wireshark through the optional Capture Helper.
- Build networks directly in the editor, preserve standalone networks, and optionally connect a lab segment to an operator-owned host bridge.
- Manage users and roles from the UI, or offer a resource-limited public demo with temporary guest accounts and optional Turnstile protection.
- Install or upgrade TeraLab on Debian 13 amd64 with a single `.deb` package.
- Benefit from a redesigned interface, broader accessibility, more reliable sessions and consoles, and substantial security hardening.

## New features

### Docker nodes and FRR routing

- Docker is now a supported node engine throughout the agent, API and editor. Containers can be started, stopped, wiped, connected to lab networks and accessed through a console.
- Administrators can discover locally pulled container images. Docker templates can declare a `ready_command` probe and `ready_timeout_seconds`; without a probe, a running container is considered ready.
- The Docker-based `frr`, `frr-bgp` and `frr-ospf` templates use `quay.io/frrouting/frr:10.7.1` by default and provide validated daemon selections, startup-config injection through `config_path`, console commands and readiness probes.
- A generic Docker template supports ordinary container nodes and grants `NET_ADMIN` so they can configure the agent-attached interface. TeraLab does not enable Docker privileged mode or host mounts, and it references container images rather than bundling them.

### YAML lab authoring

- Import `.yaml` or `.yml` labs, paste YAML when creating a project, or apply edited YAML to an existing stopped lab. YAML compiles through the normal lab pipeline, so the editor, snapshots, export and trash work as they do for canvas-built labs.
- YAML-created labs include a source panel in the editor. The format supports reusable defaults, nodes, networks, point-to-point links, startup configs and automatic grid or tree layout.
- Three documented examples cover an IOL OSPF triangle, a mixed IOL/VPCS lab and an FRR eBGP lab.
- YAML is an authoring layer only: `.unl` remains the stored lab format.

### Multi-disk QEMU templates

- QEMU templates can declare up to three additional virtio disks with `options.qemu_disks`, using `virtiob`, `virtioc` and `virtiod` alongside the primary `virtioa` boot disk.
- Each extra disk can reference a stored qcow2 image or create a sparse blank disk. Image-backed disks use a fresh overlay on each start; generated disks persist across stop/start and are removed by a wipe.
- Disk declarations live in the template, so the `.unl` format, EVE-NG round trips and the node's primary image field are unchanged.

### Standalone networks and a better editor workflow

- Networks are now first-class editor objects. Declared networks survive create, save, import and apply even with no attached interfaces, instead of being silently pruned.
- Add, attach, move, rename and delete networks from the canvas, context menus and Inspector. The editor supports up to 64 networks per lab.
- A two-endpoint `bridge` or `ovs` network appears as a direct device-to-device link. Adding a third endpoint reveals the network again, while deletion and detach operations preserve the correct remaining attachments.
- Imported `pnet*`, `nat0`, `internal` and `cloud` networks are preserved and rendered. Network visibility remains metadata rather than hiding objects from the editor.
- Drag a device's link badge to another device or network to start the appropriate linking workflow. Undo/Redo are easier to reach, and the floating Inspector is always available.
- LAN, LAN-segment and cloud icons are included in the shared static icon set, fixing saves of YAML and imported labs that reference them.

### Host network uplinks

- An administrator can connect a lab's layer-2 segment to a pre-existing, explicitly allowlisted Linux bridge on the agent host with `type: host` and `TERALAB_HOST_UPLINKS`.
- TeraLab creates only its own deterministic `tl*` veth pair. It does not create or address the host bridge, add routes or NAT, configure DHCP, change firewall rules or take over a physical NIC.
- Only global administrators can add, re-bind, re-type or delete host networks. Import, YAML apply, duplication and snapshot restore enforce the same role rules, including paths that could otherwise bypass a binding check. Demo guests cannot use host uplinks.
- EVE-NG export maps host networks to `pnet0`–`pnet9`; labs with more than ten host networks are rejected with an actionable error.
- Current limits: host uplinks require Linux host bridges, not OVS; allowlist changes require an agent restart; uplink VLAN tagging is not included; and the legacy HTML UI can display but not author host networks. Use a dedicated bridge or VLAN and treat connected lab guests as untrusted.

### Live packet capture

- Capture one connected interface on a running node with bounded packet, byte and time limits. Raw streams use Wireshark-compatible pcapng and short-lived capabilities sent in headers or WebSocket subprotocols, never URLs.
- The browser analyzer shows live packet dissection, details, hex, counters and local-time timestamps, and can export the capture as pcapng. Server-side analysis runs in an unprivileged, sandboxed TShark process; captures are not archived on the server.
- The optional, cross-platform **TeraLab Capture Helper** relays an authenticated stream over loopback to a locally installed Wireshark. It runs per user without elevation and does not receive the browser session cookie, CSRF token, API token or raw capture capability.
- The capture pipeline separates privileged raw-frame collection with `dumpcap` from unprivileged analysis with `tshark`. No setuid dumpcap, setcap or Wireshark desktop group is enabled.
- The server package includes the Apache proxy configuration and declares the `tshark` and `wireshark-common` dependencies. Wireshark itself and the Capture Helper are not bundled into the server package.

### User management

- Administrators can create and edit users, set account expiry, reset passwords and delete users through the API and **System → Users**, with `admin`, `editor` and `user` roles.
- Generated passwords are displayed once. Users who sign in with a password can change it under **System → Settings → Account**.
- Deleting a user preserves their labs by default; those labs become ownerless and admin-only. An administrator can explicitly choose to delete the user's labs as well.

### Demo guests and resource controls

- An optional demo tier, disabled by default, provides temporary guest accounts without a registration form. Administrators can control guest lifetime, concurrency and whether the sign-in page emphasizes demo entry or account login.
- Optional Cloudflare Turnstile verification protects both demo entry and password sign-in, including the legacy login route.
- Guest lab limits cover lab count and storage, nodes per lab, RAM per node and an installed-template allowlist. Limits are checked when authoring and again at start, and the node picker explains which templates require the full platform.
- Defaults include three labs and 20 MiB of lab data per guest, five nodes and 1 GiB of RAM per node, VPCS as the allowed template, a 48-hour guest lifetime and a six-hour idle timeout. These values are administrator-configurable.
- Request-triggered sweeps reclaim idle and expired guest resources using session and console activity. Newly created guests are protected from immediate idle cleanup. A configurable memory floor (2 GiB by default) can refuse guest starts with 409 or stop the newest guest nodes when host memory is under pressure.
- Administrators can view sweep status and trigger a sweep manually. An optional installer flag can also enable kernel same-page merging (KSM) for suitable memory-dense deployments.

### Retention, maintenance and backup safety

- Interval-gated maintenance removes expired or idle sessions, old login attempts and audit rows, terminal jobs beyond their age or row limits, excess per-lab snapshots and expired trash. Defaults retain login attempts for 30 days, audit entries for 90 days, terminal jobs for 30 days or the newest 1,000 rows, three snapshots per lab for **every account**, and trash for 30 days.
- Administrators can run retention immediately with `POST /api/v2/system/maintenance` and inspect the removal counts. Separately, job reconciliation marks queued or running jobs older than one hour as failed; retention never deletes active jobs.
- API-token creation is rate-limited and capped at five tokens per account by default; a demo guest can hold one token regardless of the configured global cap.
- Backup and restore enforce configurable archive-size, entry-count, total-uncompressed-size and database-size limits. Unsafe paths and nested archives are rejected before any files or database changes are written.

### Navigation and everyday UI improvements

- The application is organized into **Labs**, **Appliances** and **System**. Templates and Images are now Appliances tabs, About lives under System, and the running version appears in the navigation rail footer.
- The old `/templates`, `/images` and `/about` routes redirect to their new locations while preserving bookmarks and query parameters. The redundant workspace label and top-bar version badge have been removed.
- **Create project** is now a dialog with a name and optional folder. Creating either a blank or YAML lab opens the new lab directly in the editor.
- Image upload offers an optional compatible-template mapping. If the upload succeeds but mapping fails, the image is retained and a warning explains how to finish the mapping later.
- The Inspector explains how each engine treats stored configuration: IOL applies it on first boot, QEMU/Dynamips/VPCS store but do not inject it, and Docker hides the generic field. **Download config** preserves the text without rewriting it.
- Non-administrators see only the System areas appropriate to their role; hidden deep links fall back safely to Settings.
- Phone and tablet navigation, modal reachability, keyboard focus behavior and canvas-control labels have been improved.
- Unknown application routes now show a proper 404 page, and the sign-in page links to first-run setup only while setup is actually required.
- TeraLab now uses its own original favicon and Apple touch artwork at the SPA and document-root icon locations.

### Debian packaging

- A Debian 13 amd64 `.deb` installs the API, built UI, agent, templates and documentation as one artifact. PHP-FPM is the packaged PHP SAPI; the package enables it for Apache and reports if mod_php had to be disabled.
- The package and source installer share the same host-state implementation. The package becomes the single owner of `/opt/teralab`, with guarded migration and cleanup rules that reject unsafe paths and manifests.
- CI builds the package for every change as a workflow artifact and attaches it to a draft GitHub Release for annotated release tags.
- Source installation remains supported through `packaging/teralab/install.sh`.

## Security hardening

- Lab authorization is applied consistently across API, runtime and console paths. Non-administrator System responses and UI panels expose only role-appropriate information.
- **All template and image catalogue mutations now require a global administrator.** Editors, ordinary users and guests retain read access. Built-in template IDs are reserved so custom templates cannot shadow or replace them.
- Agent state is root-owned, and non-Docker engine processes use per-lab numeric UIDs. The API now runs as `teralab-api:teralab` through a dedicated PHP-FPM pool; Apache's `www-data` workers no longer need access to the agent secret or socket.
- One-time administrator creation requires the operator-held token in `/etc/teralab/setup.token` and is rate-limited. Setup remains disabled once an administrator exists.
- Password changes and administrator password resets revoke the user's API tokens and other sessions; self-service password change keeps the calling session. Administrators can also count and clear imported legacy password hashes, revoking the affected accounts' sessions and tokens.
- Node type must match the selected template kind. Only global administrators can author custom Docker image overrides; everyone else must leave the image empty or use the selected template's exact default image. The policy covers create, save, import, YAML apply, duplicate, snapshot restore and start, with a second agent-side check.
- Icons use a static allowlist. Picture annotations accept only bounded image data or validated local assets; external, script and traversal-based sources are rejected instead of being loaded by the browser.
- Console capabilities no longer appear in URLs. Consoles use short-lived WebSocket subprotocol tokens, enforce an Origin allowlist and bound client input. Capture capabilities follow the same token-only transport principle.
- Forwarded HTTPS headers are trusted only from configured proxies, and cross-site `GET /auth/me` requests cannot rotate CSRF tokens. Exact `/` and `/index.html` requests redirect to `/ui/`.
- Turnstile verifies the expected login or demo action and optional hostname, prevents tokens from crossing those flows, and refuses empty or public test keys in production unless an explicit testing override is enabled.
- Public health no longer exposes the exact PHP version, System status is administrator-only, engine listings omit binary paths, and non-administrator image and settings responses omit privileged fields. Explicitly empty API-token scope lists are rejected.
- The packaged Apache configuration adds browser security headers and a Content Security Policy. Dependency vulnerability audits are enforced in CI.

## Reliability and bug fixes

### Editor and lab lifecycle

- Editing controls remain disabled until a lab loads successfully. Missing labs no longer open an enabled editor at revision 1, and transient load failures offer recovery actions.
- Autosave dirty state is derived from the persisted payload, preventing spurious unsaved-change warnings and save drift. Stale revision conflicts and cancelled conflicts remain recoverable through the conflict dialog and persistent Resolve action.
- Saving after removing a node cleans up only that node's runtime, leaving surviving nodes untouched. Cleanup failures are reported honestly rather than being hidden or described as a rollback.
- Deleting a stopped lab now wipes its engine-node runtime before moving the lab to Trash. Running labs are never killed by deletion, partial failures are reported, and restored labs start with fresh runtime; snapshots deleted on trash are not restored.
- Failed starts reclaim unused runtime slots. Wipe actions now require confirmation, and an administrator maintenance reconcile can reclaim slots leaked by older builds.
- RAM validation is consistent across direct API calls, `.unl` imports and YAML. Invalid values return field-specific 422 errors instead of being silently clamped. Unknown link-connection IDs and node/template kind mismatches also fail closed.
- Re-importing the same `.unl` file adds a numeric suffix to the display name for clarity. Lab lists include the current owner's username as an additive nullable field.
- The Add node picker closes with Escape from its search field, lists installed VPCS correctly and provides clearer availability hints. Stored timezone values such as `Etc/UTC` are preserved by the settings selector.
- Table action buttons no longer break row borders or alignment in Labs, Trash, Images, Users and editor Snapshots.

### Sessions, startup and consoles

- A valid session with a stale CSRF token refreshes the token once and replays only the exact rejected mutation. Expired sessions return to login with the current route in `next`, with a warning before discarding a dirty editor draft.
- **Start lab** now reconciles mixed labs: running nodes are left alone and only stopped nodes are started.
- Opening a console for a node that has not started reports that the node is not running instead of exposing internal agent errors.
- Console **Reconnect** obtains a fresh capability and applies its token, console kind and VNC password atomically. Switching tabs no longer consumes the five-pending-token limit, and failed reconnects remain retryable.
- IOL readiness detects prompts as they arrive and retries missed prompts. The agent's `CAP_FOWNER` permission restores the required IOL socket-directory modes under per-lab UIDs.
- Legacy QEMU machine aliases are canonicalized for current QEMU releases, and zero-byte log files return an empty tail instead of an error.

## Upgrade and compatibility notes

- **Plan a maintenance window.** Stop running labs before upgrading. Restarting the agent stops non-Docker nodes and closes consoles; Docker containers with matching state records are re-registered and continue running. Stop the agent and web tier, and back up `/etc/teralab` and `/var/lib/teralab` before installing the release.
- **Install new source-install prerequisites first.** Source installs require `acl` (for `setfacl`), `tshark` and `wireshark-common` before applying host state. The `.deb` declares all three dependencies automatically.
- **Two database migrations are included.** Migration `009_guest_users.sql` adds demo-guest support. Migration `010_user_role_default.php` rebuilds the `users` table so an omitted role defaults to `user` rather than `admin`; it creates an automatic database backup before the rebuild. Migrations are forward-only, so keep a separate full backup for rollback.
- **Service identities and permissions change.** The API moves from `www-data` to `teralab-api`, PHP-FPM receives a service-wide `UMask=0077` drop-in, and ownership and modes under `/etc/teralab` and `/var/lib/teralab` are tightened. Existing installs receive a setup token, but it is unused once an administrator exists. Follow `docs/UPGRADE.md` and verify the installation afterward.
- **Legacy API clients must migrate.** The v1 adapter for `/api/auth`, `/api/status`, `/api/folders` and `/api/labs` is disabled by default with `legacy_v1_enabled=0`. When enabled for a migration window, it is read-only: lab mutations and node start/stop/wipe return 405. The raw `/api/v2/nodes/start|stop|wipe|status|console` routes have been removed; use the lab-scoped `/api/v2/labs/{id}/nodes/{node}/*` routes instead.
- **Catalogue writes are now admin-only.** Editors can still read and use templates and images in labs, but can no longer import, upload, rename, delete, duplicate, save or map shared catalogue entries. Ask a global administrator to perform those operations.
- **Review retention defaults before upgrading.** Maintenance can delete old audit history and terminal jobs, expired trash, and snapshots beyond three per lab for any account, including administrators and editors. Back up anything you need to retain and adjust the retention settings where necessary.
- **Migrate imported legacy passwords before 2027.** A successful login rehashes an imported legacy password only until `2027-01-01T00:00:00Z`; after that, the password is refused and an administrator must reset it. Administrators can count affected accounts or clear their legacy hashes early, which also revokes their sessions and API tokens.
- **Configure Turnstile before enabling it.** Production requires real Cloudflare site and secret keys rather than the shipped public test keys. While Turnstile is enabled, legacy HTML sign-in is unavailable; use the modern `/ui/` interface. Reverse-proxy deployments also need the trusted-proxy configuration described in `docs/INSTALL.md`.
- **Review legacy Docker labs.** Existing labs remain readable and exportable and are not rewritten. A non-administrator cannot author or start a legacy custom-image override, and a node/template kind mismatch refuses to start for every role. Use an administrator-configured template and pin an image digest where immutability is required.
- **Check legacy picture annotations.** A lab with a newly disallowed external or unsafe picture value remains readable and reports a `picture_blocked` warning, but saving or applying it returns 422 until the picture is replaced with an allowed asset.
- **Run one administrator reconcile after upgrading.** Call `POST /api/v2/maintenance/reconcile` once to reclaim runtime slots leaked by older builds or previously trashed labs; this is not an automatic migration. Normal stop behavior still preserves runtime state and its slot.
- **Other API contracts have tightened.** Invalid RAM values and `scopes: []` now return 422; console tokens are no longer accepted in URLs; public and non-administrator metadata is reduced; and `/` redirects to `/ui/` with 302. Omitted token scopes still default to `read,write`.
- **Source-to-package migration needs review.** The package takes ownership of `/opt/teralab`; its migration state step removes files there that dpkg does not own. Configuration and data under `/etc/teralab` and `/var/lib/teralab` are preserved. Follow the dedicated migration steps and conffile guidance in `docs/UPGRADE.md`.
- **Desktop capture exchange requires HTTPS.** Plain HTTP is accepted only for a loopback development server. If TLS terminates at a reverse proxy, the proxy must overwrite `X-Forwarded-Proto: https` and its address must be listed in `TERALAB_TRUSTED_PROXIES`; otherwise the desktop exchange returns 403. Consoles also require the expected Host and Origin behavior.
- **UI build requirements have increased.** Building the web UI now requires Node.js 22.12 or newer; Vitest has been updated to version 5.
- **Core storage remains compatible.** The `.unl` lab format, upstream `VERSION` provenance value, `/var/lib/teralab` layout and source-install path are unchanged. YAML and template disk declarations do not introduce a new stored lab format.

## Development and release infrastructure

- The release gate now combines phased CI and broader regression coverage with deployment of the exact candidate commit and exact-SHA live-validation evidence before merge.
- Live-capture validation covers traffic generation, stream settlement, token bounds and limit-ended streams more reliably; mock end-to-end tests have also been deflaked.
- Dependency updates include the Gorilla WebSocket security fix, the required `x/net` indirect update and a UI `minimatch` security override, with dedicated dependency audits in CI.