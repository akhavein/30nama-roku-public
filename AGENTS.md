# Contributor and agent instructions

## Scope and commands

This is an unofficial Roku sideload client, not an official or Store-approved application.
- `npm ci --ignore-scripts` installs pinned development dependencies.
- `npm run package` runs compilation, executable BrightScript regressions, helper/worker tests, XML checks and ZIP validation. Requires Python 3, FFmpeg, zip and unzip.
- Keep runtime changes covered by relevant controller/model tests; do not infer native behavior solely from simulation.

## Privacy and public-source rules

Never commit provider keys, account tokens, passwords, pairing keys, signed URLs, private captures or deployment addresses. `build/`, `.runtime/`, `secrets/` and environment files stay ignored. Use only synthetic test fixtures. Never print credentials or signed URLs. Keep local credential-bearing packages out of Actions artifacts and releases. The provider configuration script modifies only an ignored output ZIP.

## Device and deployment boundaries

Do not install, launch, send remote keys or run native QA against a real TV unless explicitly authorized for that session. QA replaces the sideloaded app: use the separate `30nama-test` registry, never production authentication/history, and restore a clean appropriately configured app afterward. Do not overwrite fresh user progress with a stale test checkpoint. No production endpoint is built into this public copy; deployments require operator configuration.

## Behavioral invariants

- Preserve paused intent, progress and focus through seek/recovery, cancellation and stale callbacks.
- Service progress uses 30-second checkpoints; HTTP 200 alone is not proof of saved history. Verify independent readback in authorized live acceptance.
- Search transport shortcuts belong in `BrowseRails`; native RowList consumes these before the parent Scene.
- Account Watchlist writes require readback; do not blindly retry toggle mutations.
- Keep captions independent of thumbnail failures. Bound every request, retry, cache, queue and media fetch.
- Shipping packages contain only manifest/source/components/images, never QA hooks or temporary pairing code.
- Never reintroduce `suppressCaptions` based on simulated tests. Verify native caption lifecycle and app exit.
- Installer screenshots omit native video planes: do not claim picture/audio/lip-sync verification from them.

## Release claims

This snapshot is a v1.7 candidate; final reinstall/resume acceptance is pending. Preserve that distinction until measured gates pass. A public code push is not a production release or Store certification. Keep reports factual and exclude personal viewing history.

## Store candidate work

`feature/store-readiness` is not installed or certified. Include `service/server.test.mjs` in checks. Deep-link IDs and actual device acceptance are specified in `docs/store/DEVICE_ACCEPTANCE.md`. Never replace pending native gates with simulator claims, ship a shared household helper credential, or silently broaden preview source/network limits. Public gateway and policy drafts require deployment facts and publisher inputs.

## Impeccable UI workflow

For UI implementation or review, follow [IMPECCABLE.md](IMPECCABLE.md) and the repository-local `.agents/skills/impeccable/SKILL.md`. Read established product/design context first; use scoped shape, critique and platform-appropriate audit passes. Existing safety, privacy, SEO, editorial, test and deployment rules remain binding. For non-UI work, use conditional guidance rather than creating a UI task.

## UI quality and simplification

Apply this alongside established product, design, safety and verification rules; it is not authorization for a redesign, deployment, or release.

- Understand the audience and task before changing a surface. Review existing components and credible, relevant design references; prioritize a concrete usability problem, not a fashionable look.
- Edit copy and visual chrome for purpose: remove duplication and unnecessary labels, excessive cards, decorative badges or effects. Keep essential disclosure, feedback, affordances and accessible names. Clarify the main action through hierarchy, consistent typography, spacing and existing semantic tokens/components.
- Design for TV distance and remote input: legible typography, reliable focus restoration, directional navigation, clear selected/disabled states, and minimal steps to browse or resume. Keep captions, history, transport shortcuts, playback and account-state behavior intact; use synthetic fixtures only and never introduce private configuration.
- Make justified improvements in small steps; get owner approval before changing structural/navigation concepts or the established design system. Do not change functionality, data, security, or brand simply for appearance.
- Review representative TV resolutions and native focus transitions, loading/error/empty states, readability and long labels; run the existing compiler/package/behavior checks. Compare like-for-like synthetic renders before and after when permitted. Actual device/audio/video claims need authorized native hardware evidence; report unavailable checks.
- Report what improved, who benefits, comparable evidence and open decisions. No gratuitous UI work for non-UI tasks.

Principles adapted from [Karan's UI review checklist](https://x.com/itsmeekaran/status/2136545118132011385).

## Persian writing and localization

For Persian UI copy, documentation and authored labels, consult the upstream [Persian writing skill](https://github.com/ali2000hos/persian-writing/blob/main/SKILL.md) (reviewed 2.1.0), especially its [localization](https://github.com/ali2000hos/persian-writing/blob/main/references/localization.md), [orthography](https://github.com/ali2000hos/persian-writing/blob/main/references/orthography.md), [locale](https://github.com/ali2000hos/persian-writing/blob/main/references/locale.md) and [neutral documentation](https://github.com/ali2000hos/persian-writing/blob/main/references/neutral-documentation.md) references. Keep language natural and brief enough for a TV, with the register suited to the audience, Persian ی/ک, appropriate half-spacing (ZWNJ), punctuation and locale-aware human-facing dates/numbers. Do not convert digits in IDs, URLs, code, account data or timecodes, rewrite supplied subtitles/titles, or alter placeholders, keys, tags or existing search normalization. Preserve RTL shaping and LTR Latin/numeric runs using logical layout and bidi isolation only where supported by the existing renderer; never assume browser bidi behavior on Roku. Verify real copy changes with synthetic Persian/mixed-direction captions and labels, remote focus/navigation, long-text legibility and the established accessibility and package/device gates. This is editorial guidance only, not authorization to install the upstream tooling, alter playback, deploy or run unapproved hardware tests.
