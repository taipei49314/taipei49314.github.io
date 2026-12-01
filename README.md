# Nelson (@taipei49314)

Personal site of Nelson, an independent developer in Taipei. Plain HTML, CSS and
JavaScript: no build step, no frameworks, no web fonts, no third-party requests.
GitHub Pages serves a lightly converted copy of the repository root (see below).

The page shows four kinds of things, the same split as the GitHub profile: everyday
developer tools that run on your own machine (checkwash with checkwash-lens and
checkwash-prove, and boundary-unpack), interactive works you can open or look
at (*The Starry Night from One Viewpoint*, Editorial Doll, *The Returning Passage*),
nine songs made with Suno, and three private studies in progress (Leniarium,
Aletheia, the anti-reversing study). The scroll-driven opening is one of the
works: the strokes of *The Starry Night* only form the painting from the painter's
eye E.

## What is on the page

| Section | What it shows |
| --- | --- |
| Hero | A CI screenshot of starry-night-3d's *The Starry Night*, cut into hundreds (phones) to a few thousand (desktop) tiles. Each tile sits on the ray from E at its own depth. As you scroll, a perspective camera moves to E and the tiles land exactly on the painting; the last step says the painting is one of the works and links to the other sections. |
| Works | Four groups of cards. Developer tools: checkwash, boundary-unpack. Interactive works: Editorial Doll, *The Starry Night from One Viewpoint*, *The Returning Passage*. Music: one card with the nine covers. Research: Leniarium, Aletheia, the anti-reversing study. Each card links to its section, and the sections follow the same order. |
| checkwash | `assert total == 105.3` loosened to `assert total > 0`: the test stays green, a number line shows which wrong answers now pass, and checkwash flags `ASSERT_WEAKENED`. Try-it commands for v0.14.0, a panel for the VS Code extension checkwash-lens (v0.2.0, which bundles checkwash v0.13.1), a panel for its experimental companion checkwash-prove (v0.1.0, runs the tests), and a block for people who build PR-review or CI tools. |
| boundary-unpack | Night. What it protects against, how the sandbox, broker and atomic publish fit together, its fixed limits and supported systems, and the quick-start commands for v0.1.0. |
| Editorial Doll | Three looks rendered by Editorial Doll, what the atelier does, and links to its showcase page and 34-second demo. Marked coming soon: it is not public yet and will open in the browser with no sign-in, as the GitHub profile says. |
| The Starry Night | Three GPU renders from the starry-night-3d README (at E, stepping aside, inside the sky), links to the live work, and six of the 29 other paintings the same engine renders, with links to its witness, odyssey and atlas modes. |
| The Returning Passage | Marked 尚未公開 (not public yet). Three screenshots from the Godot version (12 s, 80 s, 95 s), the seven sections of the 780-second piece, how the stone, inscriptions and sound are made, and its status: finished and run on Linux and Windows, not released. No link: the repository is private and there is no public version. |
| Music | Nine songs made with Suno on 2026-11-30, in the order they were made: cover, title, length and the browser's own `<audio controls preload="none">` player. Nothing downloads until play; starting one song pauses the others. Links at the end point to SoundCloud and YouTube for more. |
| Research | Night. Leniarium (with one Round 3 simulation frame), Aletheia and the anti-reversing study: the question each asks and what holds so far. No links: all three repositories are private. |
| Contact | Email, copy button, GitHub and issue links for the five public tool and work repositories, then plain links to the other channels: SoundCloud (more songs), YouTube (AI music), TikTok (the AI short-drama series 碎碎平安代罵服務) and Facebook (AI fantasy shorts). Links only, never embeds, so the page still makes no third-party requests. |
| Notes | Numbered footnotes (in order of first appearance) with every limit the page relies on. |

The checkwash demo plays once when it scrolls into view and then rests on its
final state; its buttons jump to any step. Version, license and requirement details for checkwash
sit in a closed disclosure; its status (alpha, pre-1.0) is always visible next to
its name.

The layout mode is chosen in a small inline script in `<head>` before first paint:
`is-scrub` (scroll-driven hero) or `is-static`. With `prefers-reduced-motion`,
without IntersectionObserver or sticky support, without JavaScript, or if `app.js`
fails to load or throws, the page is a static article showing the final state of
everything, and controls that need JavaScript are hidden.

## Files

- `index.html`: all content. The Chinese (zh-Hant) text lives here and is the default.
- `app.js`: the English strings (`EN`), the contact details (`SITE`), the tile
  engine (`createAnamorph`), the hero, the checkwash demo, the header and the
  music players (starting one pauses the others).
- `styles.css`: two surfaces (night and gesso) plus a sand variant of night that uses
  The Returning Passage's own palette, two meaning colours (gold = lines up,
  red = got weaker), system font stacks.
- `assets/worlds/`, `assets/starry/`, `assets/looks/`, `assets/passage/`,
  `assets/research/`: images; `assets/music/`: songs and covers (see below).
- `tools/build_site.py`: builds the deployable copy into `_site/` (CI only, needs Pillow).
- `tools/shoot.mjs`: screenshot matrix and smoke checks in headless Chromium (CI only).
- `.github/workflows/site.yml`: the CI described below.

## Editing

- **Versions and status** appear in `index.html` (the version pills next to each
  name, the works cards, the checkwash `.facts` list and try-it commands) and in the
  matching `EN` strings in `app.js` (`works.*Status`, `cw.*`, `ln.*`, `bu.*`, `ed.ver`).
  The checkwash version, date and commands were checked against the v0.14.0 release
  notes, its install guide and PyPI (0.14.0, Development Status 3 - Alpha) on
  2026-12-01. The checkwash-lens panel (`ln.*`) was checked against its v0.2.0
  release and README, and the boundary-unpack section (`bu.*`) against its v0.1.0
  release and README, on 2026-11-23; both are still the latest releases on
  2026-12-01. The checkwash-prove panel (`pv.*`) was checked against its v0.1.0
  release, README and PyPI on 2026-11-08 and is still the latest release on 2026-12-01.
- **The Returning Passage** (`ps.*`, `works.ps*`) was checked on 2026-12-01 against
  the private repository's README at main `ec2e8a3` (status dated 2026-11-13):
  the Godot 4 desktop version is the main line, all seven sections (0–780 s) are
  implemented, and the repository is not cleared for release or deployment. The
  three.js web version is archived there.
- **Research** (`rs.*`, `works.le*`, `works.al*`, `works.ar*`) was checked on
  2026-12-01 against each private repository: Leniarium's README at `f098a93`
  (Round 5's 125 of 1,024 rules, Round 3's case study for the picture), Aletheia's
  blueprint and open pull request #1 at `09a4e05` (Goal 001 partial, no confirmed
  new results, conclusions awaiting human review), and the anti-reversing README
  and Phase 1 handover at `15bec99` (preregistration done, experiments not yet run).
- **Music** (`mu.*`): titles, lengths and the creation date come from each MP3's
  own tags (`made with suno; created=2026-11-30T05:02:54Z` … `05:43:32Z`, which is
  13:02–13:43 in Taipei); lengths are rounded to the second.
- **Any text**: change the Chinese in `index.html` and the English under the same
  key in `EN`. Keys are `data-i18n` (element content), `data-i18n-html` (content
  with links) and `data-i18n-attr="attr:key;attr:key"` (attributes). A
  missing English key logs a console warning and falls back to Chinese.
- **Contact**: `SITE` at the top of `app.js` (also hard-coded in `index.html` so the
  page works without JavaScript).

## Images

`assets/worlds/` comes from the `punctum-30-worlds-screenshots` artifact of the
starry-night-3d **CI & Pages** run
[39224915162](https://github.com/taipei49314/starry-night-3d/actions/runs/39224915162)
(main `015d0fb`, 2026-10-19), rendered in software. Stroke counts on the page come
from the same run's `verification-report.json`. They are the original 1280×720 PNGs,
unresized.

| File | Source file | sha256 |
| --- | --- | --- |
| `starry-night-e.png` | `60-high-starry.png` | `0e4a484ada1f469117578a5bb3bf74dcded7eb2637fe9c4212f03c4186bb31db` |
| `starry-night-rhone.png` | `18-rhone.png` | `2eb8703e1ad72a11aabc846dae88a224b18a86d0540b374948edbb9e85f9c7b7` |
| `sunflowers.png` | `13-sunflowers.png` | `3318006533000251ee16467fb420ec0e730c7ca4430b22985be58a7ffa8be4a5` |
| `wheatfield-crows.png` | `30-crows.png` | `75dd1e9959b8c3e5645a0b4f9766c7b4f80172b84517804e1abe318077c13e72` |
| `cafe-terrace.png` | `16-cafe.png` | `4c2d5c7c1b8a41723987ab9311a5e4837a95914664f5bb8cd75f4bda0a258232` |
| `wheat-field-cypresses.png` | `23-wheat.png` | `cf33c218533c7b0d039abdffc255314bd5ca1e4c2e06a92a1e7e3d3da538a142` |
| `bedroom-off-e.png` | `43-offE-bedroom-t14.png` | `9837d388a1ecf8f1430ef28cda96c7cfd1c071d8d22918deb7876206efddc999` |

`assets/starry/` holds three files copied unchanged from starry-night-3d `docs/media/`
at main `278293e1d91ad706b1dc24fc67b19196f2f6087d`. Its README says they were rendered
from that repository's code in headless Chrome on an NVIDIA laptop GPU, with the UI
hidden. The git blob ids match the source tree.

| File | Git blob | sha256 |
| --- | --- | --- |
| `at-eye.webp` | `95eb7f3a04ab68dddd3cd99dd653adae931054a8` | `9b7578932a9f75b697d13da11e207e28f232a94978298b1df37e1d5cd035846d` |
| `step-aside.webp` | `79fec3d3f0ec73777b396f7e81934321aa5c16a1` | `4286c060e1fe570df1a34ea5a096db939f422e5bb131e4ca50ec78c32346e566` |
| `twin-funnels.webp` | `f03cf0b15935bbb70d99176401553e23e8e4dae5` | `c616e00b1b1fd7e1d267aad6b9351aaead9a7661e5d27489d3106fcd44b3be86` |

`assets/looks/` holds three looks rendered by Editorial Doll (1024×1536 PNG, source
sha256 below), resized to 720×1080 and saved as JPEG (quality 86, Pillow LANCZOS).
The same three looks appear on the Editorial Doll showcase page.

| File | Source sha256 | sha256 |
| --- | --- | --- |
| `daylight-tailoring.jpg` | `e01f463883415bc3f515a6a2ad3950108b40649daab26032c7b03ce3ef08f628` | `1710ea0e5c442e7d9945e960ce0947d9bbe2e7062bfdec11fe97d78c37c6cc14` |
| `evening-silhouette.jpg` | `f78429f75d4d4fc7d9c31f69f7bc71b868b28e4a141a83cd1930b133bf85b44a` | `3f0bfb40997b99f1964d517b4d374f0fef5c99f3553480e152532b6cf8391a5e` |
| `olive-afternoon.jpg` | `c8176d191260dc306e1614699ba57d6b6fbff1dde0c38ff2d4057f10df737ae2` | `5d7aacfe731dca6c590955c7d9668663a7a768c9c61a8570c4e712f41ae4c128` |

`assets/passage/` holds three screenshots copied unchanged from
`docs/images/` of the private repository taipei49314/the-returning-passage at main
`ec2e8a3b906b121216d51ef8b65a63b24eee9d6f`. Its README says they come from the
Godot version, source `57f8735`, on an NVIDIA GPU at balanced quality. All are
1280×720 JPEG. The git blob ids match the source tree.

| File | Git blob | sha256 |
| --- | --- | --- |
| `entrance-t012.jpg` | `3f747a3589d013f3c27fd1ef4c94e8a1c8d707fd` | `18c0055424a10f9ae29a3fc3cb2bdbb0a509dcf77ccea4b910db345389bb7232` |
| `sweep-t080.jpg` | `c7ae2be78968081efb6de67583f97f8e0c56561e` | `7edbcf842a45367188d9ed83be66dcc4957070cca645c481a6620a88f3a8ca84` |
| `lingering-t095.jpg` | `d39eddeb827af4591315424e5e5e9fe2985f980b` | `f3ed2fbab9a8137aa29d152fa74d3fe16891b94625738adc77550e4390a743a7` |

`assets/research/leniarium-ring-cut.webp` is
`data/round-3-20261123/exp-0001-to-0053/cut_030deg_evolution.png` from the private
repository taipei49314/leniarium at `f098a93` (800×536, sha256
`33684731ef8f6fdf10468e808444cd6c8137e201af0e1e61afad7c4f7822f620`), converted to
lossless WebP with ffmpeg 9.0.1 (`-c:v libwebp -lossless 1 -compression_level 6`;
sha256 `7e7be93d295822f14b70c383fe6cf41def99b7da3559fe7e68968e57355541d4`). The
case study in the same folder describes it: a stationary closed ring of
`genome_0053` cut by 30° turns into a hexagonal lattice of 119–122 spots by t = 400.

`assets/music/` holds the nine songs as the MP3 files from Suno, unchanged, and
their covers resized from 1024×1024 to 640×640 JPEG with ffmpeg 9.0.1
(`scale=640:640:flags=lanczos`, `-q:v 3`). Order is creation time. A tenth cover,
PARADOX, has no song yet and is not on the page.

| Song | MP3 bytes | MP3 sha256 | Cover source sha256 | Cover sha256 |
| --- | ---: | --- | --- | --- |
| `gravity` | 5708250 | `253af05f14c852a2b112ffcc26eaf94bf52c01a616311be6e03cb2d83dafb4f6` | `270016a9638b9b0fd4673abbffb5b90d62cc52bf66621b82e402c0fd5a0c190e` | `aa2b24294625e37f80e4a85a41282f02cb466906e8f88492ddbe9ea6fc5cefc8` |
| `vertigo` | 5105483 | `33481db3770a8fcad6a85cd1093a5763263bc647fb11f01c31c0ce2bbc35409d` | `35fe035a6de4e463995b136c890d80bfd749bde31aae3d4aec66d4dbed47085d` | `576784c0eb8c9dccd9bc9a6f464152b0ae675e5a6029926ccea82adc68d7f6c7` |
| `pulse` | 5136769 | `9263b1eacb44eb4c2661677ead24d43cff00b4c8e585e9f405b89323dcddf5d9` | `5d63c667a203b56298a89ecfe9ec81c2a3f06069a12b0b8b6d453ffce807395a` | `be06b94c8ee0a967a9b9dd1743b62d0fd2c40892918f4a6f5705f3ea17a840d8` |
| `velvet` | 5978516 | `9087747e2d77d82b6802cab42a0592c5f6251ba45bfb724e882fb46dcd9d4abe` | `81e4f5598bc4c15701ef6e627b5d51fb40f1eb6e87c8ab2446edbfe5ad99a2f3` | `71820212aecaa60e8b2c1420fc96fad4af843941f2c2c8a010fc86b5b48922d0` |
| `suspend` | 5824233 | `c2a71028ef725db926738eef82bbfab292a4da40bbc67cab959073e72a3a6318` | `e8a49b719964915a22a4ac15ea87804c9ca8bdfc9ec3b0fece853719de3a60a8` | `f57f15862a049d6359fe56249829b946959627258c86d7e6cafd2dd9957a0139` |
| `echo` | 5972853 | `32362daa6f72e8ae0232926a68c8a3c22ccbc2e6a097ef0698a49b020f1d4310` | `ba00fd64a5d5b8879b6d14ea0c8a887a2a1f1001427138bc0e3239ce9a588244` | `905c30f61bfcac0e61ec16ef2570272210248fab6d7942aa241ee14778d1bcfe` |
| `obsession` | 6233646 | `d6a5c9032e2e7742b5608fae0f84e39b98041c2e883bcd07f622dee1855e3a51` | `daca5598e97773902b86551887e15a883c4a88aa22f928577bb96237bd871cb8` | `ca4d29e7fece93f3237faa8455177a9180e5b822b75df95d840de4169b6bb026` |
| `prism` | 7570861 | `1c6e5fb74ffe37274e350d39c7b648f6b180a8b31ad184929862a1232f61e396` | `5832cee4f1d61eb97f51112e08293ca9e887954db9198f60184703fe167851ff` | `ba50f0472a6d1e5d23cbacf68f13d943644846cdc08a9475abe734730ccb67a4` |
| `fever` | 6731910 | `372782ca05d869f31ba0db9c6a2e250a47354b77244eafc1cd1a022aab2331c8` | `b659220d0798a9f6c725b198e7d2659e3a53542bffae070bbb21fdd8a9bfa8e2` | `9361a477b0533bea13299bf440f1ea7f87714b3b498c869c0f9ffcec83ea642a` |

The world PNGs total about 6.2 MB. The deployed copy does not use them directly: CI
converts each one to WebP (and The Starry Night also to JPEG for link previews) and
rewrites the references; `assets/starry/`, `assets/looks/`, `assets/passage/`,
`assets/research/` and the covers in `assets/music/` (about 2 MB together) are copied
as is. Only the hero image loads eagerly; the rest use `loading="lazy"`. The songs
(about 54 MB) are deployed too but use `preload="none"`, so a visit downloads none
of them until someone presses play.

## Preview, CI and deploy

- Open `index.html` in a browser. It also works from `file://` (with the PNGs).
- Every push and pull request runs **Site** (`.github/workflows/site.yml`) on
  GitHub-hosted runners:
  1. **Build**: `tools/build_site.py` copies the site into `_site/`, converts the
     images and fails if any reference is left dangling. The size table (converted
     and copied images) is in the run summary and the `build-report` artifact.
  2. **Screenshots** (one job per width: 375, 768, 1280, 1920): `tools/shoot.mjs`
     opens the built site in zh and en, with motion allowed and with
     `prefers-reduced-motion`, and saves screenshots at fixed points of the story
     (artifacts `screenshots-<width>`; each folder has a `report.json`). It fails on
     page or console errors, missing English strings, failed requests, the wrong
     layout mode, horizontal page scroll, a blank hero canvas at E, images that never
     load, a demo or light sweep that never finishes, or demo buttons and the
     language toggle that do nothing.
  3. **Deploy** (main only, and only if every screenshot job passed): publishes
     `_site/` to GitHub Pages at <https://taipei49314.github.io/>.

## Status

- 2026-11-23 (later): Editorial Doll and The Returning Passage now match the GitHub
  profile: Editorial Doll is "coming soon, in the browser, no sign-in" instead of
  "showcase, iPad version in preparation"; The Returning Passage's full piece is a
  bilingual short of about three minutes (was "seven parts, about 13 minutes").
- 2026-11-23: repositioned to match the GitHub profile (everyday developer tools
  and interactive works) instead of the 對得上 theme. Title, description, hero
  headline and bridge rewritten; works grouped into tools and works; checkwash
  updated from v0.12.0 to v0.13.1; added a checkwash-lens v0.2.0 panel and a
  boundary-unpack v0.1.0 section; Editorial Doll now comes before The Starry Night
  so night and gesso sections still alternate; issue links for both new repositories.
  After a blind-spot review: the bridge now says the painting is one of the works,
  boundary-unpack's copy says the broker writes into a private staging directory
  that renameat2 publishes at the target, its card's success line is ink (not the
  signal red that means "got weaker"), and CI screenshots stop at the checkwash-lens
  panel too.
- 2026-11-08: added a checkwash-prove v0.1.0 panel to the checkwash section and its
  issue link to Contact.
- 2026-11-08: checkwash version, release link and install commands updated from
  v0.10.0 to v0.12.0 (released 2026-11-07); no other content changed.
- 2026-10-29: redesigned around four works (checkwash, The Starry Night, Editorial
  Doll, The Returning Passage); the earlier tool sections and family table were removed.
- The earlier design was delivered at `0877330` (Site run
  [39253704116](https://github.com/taipei49314/taipei49314.github.io/actions/runs/39253704116)).
  Human visual acceptance has never been recorded for either design.
- Deploy needs GitHub Pages enabled with **Source: GitHub Actions**. "Deploy from a
  branch" would serve the unbuilt repository root instead of `_site/`.
