# ContinuityBoard Studio — v1.0.0 formal distribution

[Download formal ZIP](ContinuityBoardStudio-v1.0.0.zip) · [SHA-256 sidecar](ContinuityBoardStudio-v1.0.0.zip.sha256)

[日本語](README.md) · [MIT](LICENSE)

**Separate fictional chronology from presentation order and explain the downstream impact of scene edits.** A local workspace for a creator planning a single fictional storyline with flashbacks. When scenes move, a fictional character may no longer have the declared travel interval or a symbolic prop's holder/state may be impossible. ContinuityBoard checks explicitly authored intervals, participants, start requirements and grouped end effects. It does not generate stories or infer prose.

**Formal v1.0.0 distribution; actual Chromium acceptance passed for byte-identical runtime and tests in the development archive.** [Official standard GitHub Actions run](https://github.com/Masanori-Spec/continuity-board-studio/actions/runs/52295723996) (commit e4c4cb217ccc71b1cf86e82876bc362764c939c8, job 161729915338). This formal archive changes release metadata, docs, evidence and archive-selection workflow only. Formal-name CI must be rerun after publication and is not claimed passed yet. Screenshots were not manually inspected; physical phones, other browsers and manual screen readers are untested.

## Run

Free local Python 3.10+ and a browser; Node.js 20+ for tests. No runtime packages, account, external media, services or API key.

    python3 tools/serve.py

Open http://127.0.0.1:8766/ in a browser. Use local HTTP (not file://). Japanese default, English switch in top bar. Persistence is specific to a browser profile and origin. Export verified backups.

## Synthetic demo: the fictional Prism Exhibition

Entirely invented nonviolent folded-paper exhibit story; no real people, locations, user creative material or confidential information.

1. **Overview** — confirm project replacement and load the five-scene synthetic demo. It contains three fictional places, two fictional characters, one symbolic object and three directed intervals. Initially 3 held, 2 ready.
2. **World registry** — inspect places, initial character location, the prism's symbolic wrapped/display states and declared fictional direction intervals. Workshop→Color Hall minimum fiction tick gap 4. No actual real-world travel estimate.
3. **Scenes & orders** — compare SVG chronology and presentation cards. Presentation s3→s1→s2→s4→s5 opens with an exhibit observation before a flashback. Reordering presentation does not change fictional times.
4. **Continuity review** — s2 insufficient interval (1 < 4), s4 insufficient interval (0 < 4), s3 unknown prop state due to uncommitted effect in s2. Export diagnostic evidence without pretending it is reviewed.
5. Edit s2 to 6,8), s4 to [12,13), with author reasons. Two directly edited scenes, one unchanged-definition downstream impact (s3), two unchanged scenes. All three holds resolve. Final prism is display at the fictional gallery; presentation remains unchanged.
6. **Checkpoint comparison** — inspect direct, indirect, resolved and presentation changes. Explicitly review all ready scenes in **Continuity review**. Five reviewed, zero held and zero unknown final props.
7. **Evidence & handoff** — build reviewed packet and verify from full reconstruction. Complete JSON contains the world, checkpoint, reviews, audit, state evidence, chronology/presentation and story cards. Diagnostics remain clearly labelled. Keep a separate full backup; checkpoint and previous-snapshot restoration require confirmation.

## Engineering

- Stable IDs for fictional places, characters with initial locations, props with finite symbolic states and holders, author-defined directed intervals, and scenes. Referenced entity removals are refused.
- Integer fictional half-open scene intervals [start,end). Conservative exclusive participant and prop usage: overlapping uses held. All ends precede all starts at a shared tick. Participant gap uses consecutive declared fictional scenes and directional minima; unknown route held. No actual physical travel or scheduling optimization.
- A prop start requirement checks prior known holder/state. Only a contradiction-free scene commits its declared change at the end. Conflicting or simultaneous writes become UNKNOWN with causal source; later requirements hold rather than silently assume resolution.
- Review binding hashes scene definition, travel evidence, relevant before/after object state and issues. A change of definition or causal evidence invalidates the old review. Presentation-only reorder does not alter chronology binding. No reader-knowledge or branching validation and no story-quality inference.
- Checkpoint stored as a full world+SHA; recomputation distinguishes direct edits, unchanged-definition indirect effects, unchanged, added, removed, newly held and resolved. Presentation change separate. Restoring world clears current reviews, keeps audit.
- Deterministic JSON packet: full snapshot, continuity report, both orders and story cards. Reviewed only with at least one scene, all current bindings reviewed, no holds and no unknown final prop. Otherwise diagnostic. Independent recompile refuses changed files even if their hashes were coherently rewritten.
- Atomic IndexedDB current/previous snapshots, SHA guard against racing tab overwrites, unsaved backup or reload on conflict. Explicit replacement/recovery. Integrity hashes are not signatures, authentication or encryption.
- Seven responsive bilingual views, structured edit controls, SVG chart, dual orders, causal witnesses, labelled keyboard controls and locally scrollable tables. No external fonts or media. Native DOM text creation under strict CSP.

## Verified evidence (byte-identical runtime and tests)

- Node 22 tests passed: interval boundaries and non-adjacent overlap, direction absence, state mismatch and propagation, simultaneous writes, stale reviews, checkpoint restore, backup/hash/conflict, 7 routes × 2 languages × 3 empty/held/reviewed virtual-DOM states including labels and SVG.
- Independent Python: 26 synthetic packets (16 diagnostic, 10 reviewed), 133 scene records; complete reconstructed files and manifest match. Rewritten report with coherently updated file and manifest hashes still refused.
- Independent parity/interval oracle at 500-scene model cap under Node (not actual browser): all 500 before/after states, origins and intervals matched; 500 reviewed, zero hold, final side_a. One observed run analysis 125ms, review+analysis 120ms, packet compile 125ms; packet 803,599B. Timing varies by device/input.
- HTTP 13 exact files, strict CSP/referrer/DNS/content-type pass. Actual Chromium 151.0.7922.34 on the verified development ZIP: ten checkpoints passed, including world edit/reference refusal, dual order, causal diagnostic and reviewed packets independently reconstructed by Python, changed-scene stale bindings, isolated-context restore/previous/two-tab conflict, 56 responsive checks (7 routes × 2 languages × 4 widths), 14 accessible-name views, keyboard scrolling, 500-scene independent oracle (500 reviewed, no hold, final side_a, observed 39/28/39ms, 803,599B), zero external attempts/requests and page errors. Timings depend on device and input. [Observed evidence (ZIP: ContinuityBoardStudio/docs/evidence/browser-e2e-verified.json) · Gate details (ZIP: ContinuityBoardStudio/docs/CI-BROWSER-GATE.md).

Reproduce:

    node --test tests/*.test.js
    python3 tools/check_independent.py
    python3 tools/verify_packet.py examples/demo-diagnostic.json
    python3 tools/verify_packet.py examples/demo-reviewed.json
    python3 tools/check_http.py
    node --input-type=module -e 'import {performanceExperiment} from "./tests/browser-perf.js"; console.log(JSON.stringify(await performanceExperiment()))'

With an already-installed official Chromium:

    CONTINUITYBOARD_CHROMIUM=/path/to/chromium python3 tests/browser_e2e.py --out /tmp/continuityboard-browser

The [repeatable CI workflow](.github/workflows/browser-ci.yml) is public repository only, standard Ubuntu 24.04 GitHub-hosted, contents:read, 20-minute timeout, no paid runners/cache/artifact uploads, official pinned Playwright 1.62.0 and Chromium. Exact formal ZIP, sidecar, all source hashes and outer/embedded workflow verified before tests. Gate details (ZIP: ContinuityBoardStudio/docs/CI-BROWSER-GATE.md).

## Limits

Single fictional storyline, declared constraints only. No real people, locations, travel, physical control, staffing, shooting optimization, branching coverage, reader knowledge, automatic scheduling, reality/safety, or narrative quality. Consecutive intervals are a declared symbolic check, not continuous physical simulation; globally conflicting earlier scenes prevent reviewed packet. Unrecorded story actions cannot be checked.

64 places/64 actors, 128 props and 20 states each, 4096 directions, 500 scenes, 12 participants and 20 requirements/20 transfers each, tick0..100000, 10,000 audit events, 6000 complete issue witnesses (refuse rather than truncate or claim partial success), backup20MiB, packet40MiB. Diagram first24, dual cards first30, review table first100; complete selectors and evidence retain all scenes. Not a security scanner for arbitrary hostile files. SHA is content integrity, not author authenticity, correctness, signatures or encryption. Original definitions, diagnostic information and reasons remain in backup/packet; local storage can be erased. Use only synthetic nonconfidential fictional data. No validated customer demand/WTP, compatibility with other creative tools, real-device or legal compliance claim.

Architecture (ZIP: ContinuityBoardStudio/docs/ARCHITECTURE.md) · Primary sources and previous work (ZIP: ContinuityBoardStudio/docs/PRIMARY-SOURCES.md) · Diagnostic packet (ZIP: ContinuityBoardStudio/examples/demo-diagnostic.json) · Reviewed packet (ZIP: ContinuityBoardStudio/examples/demo-reviewed.json)
