# Shiftborn — Master Asset List

**Revision:** 0.1 · December 31, 2026  
**Owner / creative approval:** Chaotyk  
**Source of truth:** `shiftborn/Shiftborn-Design-Log.md`, decisions 001–111.  
**Purpose:** One living checklist for the first playable Android prototype, expanded art builds and eventual release. This file tracks assets and their readiness; the design log remains authoritative for gameplay. Proposed quantities, implementation choices and prototype shortcuts in this document are not new approved design decisions.

## 1. Production approach

Start with one complete creature family (Emberling), the approved visual direction (dark industrial fantasy, gold/teal UI, richly illustrated creatures) and a small set of reusable backgrounds, interface components and effects. Build an Android prototype while other content is still being made. Test it on real phones with offline movement/collection, a complete creature progression loop and representative nearby play. Do not wait for a full creature, item or environment library. A prototype may use clearly designated temporary art and test data for unapproved content; the release must not silently omit any confirmed feature.

**Important design rule:** The number of forms varies by species (006). Emberling's three-form concept is liked by Chaotyk, but whether this family has three or four forms remains open. Here a *form* includes the baby; three forms means two evolution transitions, and four forms means three. No fixed count for every family. Support linear paths, forks, later forms and permanent evolution in data from the beginning. Names, specific thresholds, cores, exact colors and roster size are not approved yet.

### Milestones and priority

- **P0 — First playable prototype art.** Enough coherent artwork to install and evaluate the basic game. Build from one family, one or more authorized test locations, all box rarities/sizes, one element-ring family, shared visual components, a small test reward catalog and representative animations. Temporary screens/art may support the other feature tests. Core data must support the final design, even where artwork is temporary.
- **P1 — Expanded alpha art.** Finish the remaining system-specific screens, nearby/social presentations, all three themed minigames, additional approved creatures/items, animations, effects and the full elemental ring set. Additional creatures are approved individually, never generated as an unreviewed batch.
- **P2 — Release content and polish.** Final roster and loot balancing, complete per-form animations/portraits, final environments and audio, legibility/accessibility, performance, content audit and release assets. No fixed launch creature count or release date has been agreed.

P0/P1/P2 are *asset* priorities, not a change to confirmed release gameplay scope. Functional prototypes of GPS, offline save/migration, proximity connection, breeding, trade, wagers and minigames should progress in parallel with artwork. Use test-only controls to accelerate timers, seed boxes and SP or exercise feature branches; remove/disable them in the distributed player build. Never put private geofence recordings, player saves, credentials or signing keys in the public repo.

### Status vocabulary

`NEEDED` = asset missing or not yet verified; `REFERENCE` = existing concept/brand art (not necessarily ready to ship); `REVIEW` = draft awaiting approval; `APPROVED` = visual/design acceptance; `READY` = production export validated; `INTEGRATED` = implemented in the APK; `TESTED` = verified on device. Do not mark every asset in an approved mockup as READY. Record actual file paths and validation as assets are produced.

## 2. Master asset inventory

Each line is an asset group with a stable ID; expand it into individual asset files as needed. Counts are recommended starter scope, or mathematically derived from confirmed mechanics where noted. P0 groups can use shared modular components rather than many separate full-screen images. All entries are NEEDED unless otherwise stated.

### A. Identity, launch and UI art

| ID | Priority | Asset group / required states | Initial quantity or approach | Status |
|---|---|---|---|---|
| BR-01 | P0 | Shiftborn approved logo, transparent title lockup without tagline | 1 master + mobile sizes | REFERENCE — recover exact approved logo |
| BR-02 | P0 | Chaotyk Emberstorm metallic wordmark | 1 supplied original + splash export | REFERENCE — recover exact supplied PNG |
| BR-03 | P1 | Chaotyk neon-green dragon/creative emblem | 1 supplied original + About/Credits version; exact placement open | REFERENCE |
| BR-04 | P0 | Android launcher icon, adaptive background/foreground, monochrome icon | 1 original symbol + platform derivatives | NEEDED |
| BR-05 | P0 | Splash sequence: game logo → Made By → Chaotyk → welcome/home | 1 reusable sequence, about 6 sec, cold launch only | NEEDED |
| BR-06 | P0 | Welcome/title artwork, separate tagline text, loading state | 1 title backdrop; editable text | NEEDED |
| BR-07 | P0 | UI typography, palette, spacing, panel borders, gold embossed buttons, teal selection state | 1 style kit; licensed fonts + fallback | NEEDED |
| BR-08 | P0 | Button states: normal/pressed/disabled/selected; dialogs, toasts, lists, tabs, progress bars, badges, separators, scrollbars | 1 reusable component kit | NEEDED |
| BR-09 | P0 | Navigation icons: Shift, Bag, Sanctuary, Nearby, Codex, Ranch, Settings, Training Grounds, Expeditions | 9 semantic icons; navigation structure subject to UI review | NEEDED |
| BR-10 | P0 | Status icons: SP, package, clock, step, GPS, collection active/inactive, favorite, lock, cooldown, check, warning, back, close, info | 1 consistent icon set, accessible labels | NEEDED |
| BR-11 | P0 | Five rarity colors/emblems/frames and labels + distinct AlterBorn shimmer | 5 rarity styles + 1 independent variant style | NEEDED |
| BR-12 | P1 | Profile avatar choices and default avatar, player profile panels | Small neutral starter set, count TBD | NEEDED |
| BR-13 | P2 | APK download/promotional images, screenshot set, credits and asset license inventory | 1 release kit | NEEDED |

### B. Creature production

| ID | Priority | Asset group / required states | Initial quantity or approach | Status |
|---|---|---|---|---|
| CR-01 | P0 | Emberling family reference sheet: baby, adolescent, adult, normal and AlterBorn | 1 existing sheet; potential fourth form needs a revised concept | REVIEW — liked, exact form count/palette not finalized |
| CR-02 | P0 | Emberling standard full-body transparent master per approved form | 3 if three forms; 4 if four | NEEDED |
| CR-03 | P0 | AlterBorn full-body master per form (cosmetic colors only) | 3 or 4; same anatomy/poses | NEEDED |
| CR-04 | P0 | Thumbnail/Ranch miniature, Codex illustration and duel avatar per appearance | 6 or 8 sets derived from full-body masters; no unnecessary redraws | NEEDED |
| CR-05 | P0 | Idle/breathing/blink and subtle flame motion | 1 tested reusable technique; then per appearance as needed | NEEDED |
| CR-06 | P0 | Feeding reaction: energy orb, happy movement/expression | 1 per form shared by color variant where practical; approximately 2 sec unique action | NEEDED |
| CR-07 | P0 | Touch reaction: pet and poke | 2 distinct reactions for Emberling baby; extend by form after test | NEEDED |
| CR-08 | P0 | Growth within form | Size interpolation and anchors, not separate intermediate illustrations | NEEDED |
| CR-09 | P0 | Evolution transitions including adult emphasis and AlterBorn visuals | 2 or 3 transitions per palette; shared effects/masks; max 15 sec | NEEDED |
| CR-10 | P1 | Expanded creature reactions, species-specific sounds and polished Sanctuary idle loops | Per approved form; prioritize reuse and believable motion | NEEDED |
| CR-11 | P1 | Adult nesting visual, newborn arrival/reveal and birth-only nickname | Shared sequence + existing baby/adult art | NEEDED |
| CR-12 | P1/P2 | Additional creature families, including other elements and selected branches | Roster TBD; concept approval for each, then repeat CR-02–11 | NEEDED |
| CR-13 | P2 | Secret/older or additional branched forms | Only as approved, including matching AlterBorn art, no spoiler placeholders in Codex | NEEDED |

**Per-family deliverable recipe:** family concept(s), transparent source for each standard/AlterBorn form, consistent frame registration, thumbnails, environment, idle and feeding clips, touch reaction(s), each allowed transformation, appropriate sound cues, stable content IDs, lore and discovery metadata. A fork adds one set per distinct form along that branch. A future post-adult form adds a new set, without replacing existing adulthood or breeding eligibility. A creature family may share its environment and rig/effect layer where it looks convincing; two separate colored source files are not required when a validated palette solution gives the approved results.

### C. Environments and screen backgrounds

| ID | Priority | Asset group / required states | Initial quantity or approach | Status |
|---|---|---|---|---|
| ENV-01 | P0 | Shift/home artwork, industrial adventure setting inspired by existing concept | 1 vertical background with safe UI zones | REFERENCE — original UI concept |
| ENV-02 | P0 | Shared Sanctuary overview with room for up to 10 creatures | 1 scene with anchors and depth/foreground layers | NEEDED |
| ENV-03 | P0 | Emberling immersive individual environment | 1 volcanic/ember environment proposal; foreground/background/glow layers | NEEDED |
| ENV-04 | P0 | The Ranch: peaceful fenced pasture, hills, barn | 1 repeatable backdrop + 5×5 slot grid | NEEDED |
| ENV-05 | P0 | Box opening place/table/crate platform | 1 shared backdrop + lighting effects per rarity | NEEDED |
| ENV-06 | P0 | Sacred Codex table/library and open-book reading background | 1 scene + page components | NEEDED |
| ENV-07 | P1 | Nesting and adoption/farewell scene | 1 reusable setting, NPC entering/leaving path | NEEDED |
| ENV-08 | P1 | Expedition setting/portal or destination motifs and three timers | 1 shared scene + 3 slot badges; destinations TBD | NEEDED |
| ENV-09 | P1 | Nearby duel/training arena setting | 1 shared frame + 3 themed game boards | NEEDED |
| ENV-10 | P1/P2 | Other creature environments, including element-mixed evolution layers | Per approved family, not necessarily per form; environment reacts to element changes | NEEDED |

### D. Boxes, rewards and VFX

| ID | Priority | Asset group / required states | Quantity or approach | Status |
|---|---|---|---|---|
| BOX-01 | P0 | Small and Large box designs for Common, Uncommon, Rare, Epic, Legendary | 5 × 2 = 10 appearances | NEEDED |
| BOX-02 | P0 | Sealed/tape intact, tape cut, lid/flaps open for each appearance | 30 visual state combinations, using modular lid/tape/body art if possible | NEEDED |
| BOX-03 | P0 | Swipe cut and tap-open effects and instruction | 1 shared interaction, no Open All | NEEDED |
| BOX-04 | P0 | Common dust/white sparks; Uncommon green swirl; Rare blue burst; Epic purple arc/rune; Legendary gold beam/shake | 5 reusable effects with reduced-motion alternative | NEEDED |
| BOX-05 | P0 | Reward reveal, inspection card, next reward prompt, summary grid | 1 common template for SP, items, creatures and bonus boxes | NEEDED |
| BOX-06 | P0 | Mystery bonus box reveal flash | 1 shared animation, no explanation of hidden trigger | NEEDED |
| BOX-07 | P0 | New creature full-screen reveal and smaller new-item celebration | 2 shared templates | NEEDED |
| BOX-08 | P0 | One-time welcome box presentation | Reuse Common box; distinct welcome framing (no unique starter species) | NEEDED |
| FX-01 | P0 | Particle kit: dust, sparks, glow, burst, orb, rune, flame, energy, impact | 1 reusable effect kit; code-generated particles preferred where suitable | NEEDED |
| FX-02 | P0 | Ring flash, SP orb trail and level-up indication | 1 shared animation + elemental color/shape variants | NEEDED |
| FX-03 | P0 | Evolution transition toolkit: light, silhouette/occlusion, reveal, element layer | 1 shared timeline system + approved per-family effects | NEEDED |
| FX-04 | P1 | Shimmer, favorite, breeding/newborn, expedition return and trade success effects | 1 shared kit | NEEDED |

### E. Items and rings

| ID | Priority | Asset group / required states | Quantity or approach | Status |
|---|---|---|---|---|
| IT-01 | P0 | SP currency icon, glowing feed orb and reward display | 1 currency identity, amounts are data not separate art | NEEDED |
| IT-02 | P0 | Emberling evolution material artwork + icon/description for each approved recipe | 2 if three forms / 3 if four, assuming unique item per transition; recipes TBD | NEEDED — Fire Core reference exists, not approved recipe |
| IT-03 | P0 | Fire ring I–V including working Blaze Ring name | 5 visuals, base ring + four upgrades; tier labels/names TBD | NEEDED |
| IT-04 | P0 | Ring fusion presentation: three inputs → upgraded ring, success/invalid input | 1 reusable sequence and UI | NEEDED |
| IT-05 | P0 | Small representative test reward pool across all five rarities | At least 1 configured test reward per tier; some tiers may use clearly identified test-only entries; labels/icons for each | NEEDED |
| IT-06 | P0 | Eight element icons: Fire, Water, Lightning, Earth (includes Metal), Wind, Shadow, Light, Poison | 8 distinct symbols | NEEDED |
| IT-07 | P1 | All elemental ring families I–V | 8 × 5 = 40 total distinct ring appearances, including 5 Fire; 35 remaining after Fire | NEEDED |
| IT-08 | P1/P2 | Evolution cores/materials and miscellaneous item collection | One icon + high-res detail art + lore/function per approved item; final count TBD | NEEDED |
| IT-09 | P1 | Material/element transformations, recipe unlocked presentation and dual ring activations | Reuse FX kit with distinct combination states | NEEDED |

### F. Sacred Codex and inventory

| ID | Priority | Asset group / required states | Quantity or approach | Status |
|---|---|---|---|---|
| CD-01 | P0 | Codex closed cover/spine, open book, blank parchment and binding | 1 layered book art set | NEEDED |
| CD-02 | P0 | Book arrival/thump, open/close, page turn, new page from spine and artwork flash | 1 shared animation set | NEEDED |
| CD-03 | P0 | Book layout, clickable contents, category tabs, single ribbon bookmark | 1 reusable book UI; bookmark insert/remove/move | NEEDED |
| CD-04 | P0 | Creature, item and recipe pages; discovered art only | 3 templates using actual content and portrait assets | NEEDED |
| CD-05 | P0 | Evolution tree layout, blank ordinary nodes, connectors/forks and discovered node frames | 1 data-driven diagram kit; no undiscovered forms or secret branch spoilers | NEEDED |
| CD-06 | P0 | Bag tabs (boxes, evolution materials, elemental rings, miscellaneous), stack counters and inspection | 4 tab layouts using shared components | NEEDED |
| CD-07 | P0 | Creature detail, favorite toggle, status/locks, element, level, ancestry link | 1 shared screen for Ranch and Sanctuary, correct action availability | NEEDED |
| CD-08 | P1 | Ancestry timelines, birth, evolution and trade origin event styles | 1 event template, viewer-specific unknown names `???` | NEEDED |
| CD-09 | P0 | Ranch manual drag/drop, empty slots, Pasture switching, expansion and Sanctuary swap | 1 grid and controls, not 40 separate images | NEEDED |
| CD-10 | P1 | Adoption confirmation and NPC pet/thanks/farewell (no reward) | 1 NPC sprite/layer or reusable motion sequence plus creature art | NEEDED |

### G. Collection, profile, settings and technical screens

| ID | Priority | Asset group / required states | Quantity or approach | Status |
|---|---|---|---|---|
| SYS-01 | P0 | Home/Shift idle, collecting, paused/permission status, elapsed time, SP and box count | 1 modular screen with states | NEEDED |
| SYS-02 | P0 | Shift/adventure summary with box rarity/size inventory and per-box opening navigation | 1 shared layout; no batch opening | NEEDED |
| SYS-03 | P0 | Opt-in, permission rationale (foreground/background GPS, motion, notifications, nearby), denied/unsupported states | 1 component set with Android permission dialogs where applicable | NEEDED |
| SYS-04 | P0 | Entry/exit notification icon and themed text; quiet required service status when applicable | 1 monochrome icon + 2 routine notification templates | NEEDED |
| SYS-05 | P0 | Username setup/profile, editable avatar selection, own profile ID in Settings only | 1 profile shell; avatar set may be placeholder in prototype | NEEDED |
| SYS-06 | P0 | Settings/About/version, automatic collection control, audio/accessibility preferences as proposed, save export/import warning/result | 1 settings shell + dialogs | NEEDED |
| SYS-07 | P0 | Developer location recorder: password, name, recording, authorized perimeter preview/edit, export, location test diagnostics | 1 utilitarian internal UI; no live player spawn map | NEEDED |
| SYS-08 | P0 | Update check/version/changelog/install flow and failure/offline states | 1 reusable screen/dialog; app remains playable offline | NEEDED |
| SYS-09 | P0 | Loading/empty/error/recovery, resource-lock states | 1 shared component kit | NEEDED |

### H. Breeding, expeditions and multiplayer

| ID | Priority | Asset group / required states | Quantity or approach | Status |
|---|---|---|---|---|
| SOCIAL-01 | P1 | Nearby discovery, requests, accepted/declined, connected/reconnect/end | 1 reusable device-session UI; basic P0 diagnostic UI | NEEDED |
| SOCIAL-02 | P1 | Barter and gifts: both offers, selections, basket lock, accept/edit, success/error | 1 trade interface, reusable item/creature cards | NEEDED |
| SOCIAL-03 | P1 | Nesting setup (solo or cooperative), eligible parents, per-player SP terms, countdown and cooldown | 1 flexible layout, basic P0 countdown/test HUD | NEEDED |
| SOCIAL-04 | P1 | Newborn/twins reveal, optional birth-only nickname, AlterBorn celebration | Reuse baby art + 1 distinct celebration | NEEDED |
| SOCIAL-05 | P1 | Expedition dispatch, 30-minute / 2-hour / 5-hour slots, countdown, return and claim | 3 slot styles; basic P0 timer/test UI | NEEDED |
| SOCIAL-06 | P1 | Friendly Duel and Oathbound Duel badges/menu and mutually agreed game/wager confirmation | 2 mode treatments + shared confirmation | NEEDED |
| SOCIAL-07 | P1 | Win/lose/draw/return wagers/reconnect/cancel and rematch screens | 1 results kit with state variants | NEEDED |
| SOCIAL-08 | P1 | Training Grounds solo opponent selection and practice results | Reuse duel layouts; no rewards | NEEDED |
| GAME-01 | P1 | Reversi 8×8 board, two contrasting disc sets, legal move/turn/pass/result highlights | 1 original themed board + 2 pieces; P0 functional graphics recommended | NEEDED |
| GAME-02 | P1 | Chess board, six piece types × two sides, legal move/check/selection/promotion indicators | 1 original board + 12 distinct piece graphics, reusable | NEEDED |
| GAME-03 | P1 | Five-dice score game, six die faces, rolling/held/unheld states, scorecard, turns/result | 1 reusable set of 6 faces and 1 scorecard; no branded proprietary artwork or text | NEEDED |
| GAME-04 | P1 | Creature avatars, player labels, turn timers/score and opponent status | Reuse CR-04; 1 generic HUD, purely cosmetic avatar | NEEDED |

### I. Audio

Create original music and sounds or use material Chaotyk supplies with permission. No copyrighted game music or ripped commercial game assets. Test sound with phone silent settings/resume behavior; collection stays quiet in the background. Music tracks optional for first prototype; sound cues and basic controls should prove the interaction pipeline.

| ID | Priority | Sound or music group | Quantity or approach | Status |
|---|---|---|---|---|
| AU-01 | P0 | Splash sting, tap/back/select/error/confirm | 1 sting + short reusable UI cue set | NEEDED |
| AU-02 | P0 | Tape cut, lid opening, rarity-tier reveal, bonus flash, reward arrival | 2 base/5 rarity sounds + 2 shared cues | NEEDED |
| AU-03 | P0 | Codex table thump, open and page flip/materialize, ribbon | 1 small foley set | NEEDED |
| AU-04 | P0 | Emberling idle, feed/joy, touch, roar and evolution | A few family cues; per-stage variations as necessary | NEEDED |
| AU-05 | P0 | SP feed, ring flash, level-up, fusion and evolution effects | 1 energy cue toolkit | NEEDED |
| AU-06 | P1 | Atmospheric looping music: title/home, Sanctuary, Codex/Ranch, duels/training, expedition | Proposed 4–5 original tracks, share where sensible | NEEDED |
| AU-07 | P1 | Nesting/birth, AlterBorn, adoption, expedition return, trade and duel results | 1 event cue toolkit, no background alerts for pickups or expeditions | NEEDED |
| AU-08 | P1 | Minigame piece placement, rolls, score and turn/result cues | 3 small cue sets or shared library | NEEDED |
| AU-09 | P2 | Additional creature calls and ambient environments, volume/mix/loop validation | Per approved family; avoid excessive playback in shared Sanctuary | NEEDED |

## 3. Content definitions that must accompany artwork

These are **data assets**, not images. Keep content separate from gameplay code so APK updates may add species, locations and balance changes without rewriting the app. Use stable IDs that never change on renames or palette updates; references should remain valid when save files are migrated. Do not hardcode the size of the creature roster or the number of forms.

| ID | First prototype contents | Later expansion | Design reference |
|---|---|---|---|
| DATA-01 | Emberling family ID, form graph, maturity marker, standard/AlterBorn appearance IDs, elements, approved names/lore or explicit test labels | All approved families and hidden/branch edges | 005–019, 039–045, 059–060 |
| DATA-02 | Evolution recipes, item IDs, min levels, item consumption, reveal rules | Additional recipes and secret paths | 039–050 |
| DATA-03 | Box rarity and size pools, test-tier rewards, per-reward weights, SP values and origin tags | Balanced loot catalog, versioned rates and protection logic | 019–029, 057–058, 105, 107–109 |
| DATA-04 | Fire ring tiers and fusion recipes, ring caps and trigger probabilities (test-only where unconfirmed) | All eight families, dual-element rules | 051–066 |
| DATA-05 | Creature origin/ancestry, birth nickname, event templates, variant/lineage fields | Production lore and complete format migration | 009–018, 034–045, 094 |
| DATA-06 | Authorized test location polygon; export schema; sample synthetic locations and motion traces | Named locations added via app update; keep private recordings out of source | 086–093 |
| DATA-07 | Initial profile, local ID, saved inventory/party/Ranch/Codex/timers/counters/locks | Versioned save and import/export regression fixtures | 069–085, 091, 094–097, 106 |
| DATA-08 | Deterministic test cases for nesting, expeditions, wagers, drops, discovery, interruption and recovery | Complete regression tests and balancing simulations | 012–015, 026–027, 096–109 |
| DATA-09 | Minigame rules and score/result state, avatar selection | All three verified rulesets; computer opponent settings | 098–104, 107 |
| DATA-10 | Asset manifest/version + changelog/update metadata | Release packaging and content migration map | 110 |

## 4. Prototype: what should be playable

**Core visual/functional loop:** create profile → welcome box → discover Emberling → view Codex → collect SP and boxes automatically during an authorized test visit (or via clearly labeled debug simulation) → exit summary → select a box, swipe tape, tap lid, reveal rewards → feed one SP at a time → evolve when eligible → transfer between Sanctuary/Ranch → save, close app, restore and repeat. Test both standard and AlterBorn appearances. No live treasure map. The original early concept's Open All button is superseded; box openings are individual.

**Additional functional test surfaces:** item stacking/sorting, rings and fusion, hidden counters in non-player-facing test harness, nesting/adulthood and birth/ancestry, expedition countdown and claiming, proximity session on two phones, barter, Friendly/Oathbound results and wager recovery, training games, save migration and updater. Where a polished scene is pending, build a plainly labeled temporary UI that exercises real logic. The first APK may be staged if hardware integration needs more iterations. Record what is actually working, mocked, missing or fails; a screenshot is not a functioning app. No launch feature is removed because its final art is P1 or P2.

**Recommended minimum for the first art-based playable build:**
- Original Shiftborn logo and Chaotyk splash source, a shared UI component kit, accessible typography and icon set.
- One approved Emberling family: 6 distinct appearances if three forms (3 standard + 3 AlterBorn); 8 if four. Art derivatives reused in the Codex, Ranch, awards and duel avatars.
- At least one convincing idle, feed, pet/poke proof and evolution visual with reusable effects. Expand the rest after the first device check; avoid pretending a static concept is an animated asset.
- Six core backgrounds (Shift, Sanctuary, Emberling environment, Ranch, box opening and Codex) + a reusable title treatment. These may reuse illustrations where the composition permits.
- All ten box looks, tape open/closed/flap state variants, five tier effects, reward and discovery UI.
- SP identity, Emberling-specific test evolution material(s), five Fire ring tiers, eight element icons and a small five-tier test reward pool. Test-only rewards must not leak into the released loot tables.
- Codex book art, blank page/evolution diagram templates, Bag/creature/Ranch screens, basic profile/settings/location/update screens, and small original audio cue kit.

### First device acceptance checks

1. Run offline on the intended Android device (including an older/low-memory device if available); check launch, touch targets, text sizes, portrait scaling, navigation and restart. Portrait is the reference layout, not a user-confirmed orientation lock yet.
2. Test actual approved location entry/exit, foreground/background location permission behavior, indoor poor GPS, screen locked, step/time progress, and save persistence. Log real fix/step results, including if Android or hardware prevents collection.
3. Test box rarities, sizes, one-at-a-time gesture and reveal states, no background pickup alerts, and counter handling privately. Ensure no hidden paths or undiscovered creature art leak through the Codex, ancestry or recipe views.
4. Validate art transparency/anchors and sprite consistency across all approved Emberling forms, feeding cost/timing, ring flash, evolution duration, and ten-creature Sanctuary performance. Test both look variants at thumbnail size.
5. Test creature storage and lifetime discovery, simulated fast-forward nesting/expeditions, save import/export and migration, and separate two-device local multiplayer spike. Test real timers separately; accelerated time is for developer builds only.
6. Verify the three game rulesets and cosmetic avatars, score/wager integrity and disconnect recovery as those features become available. Test updater downloads and install/migration without losing progress. Track each feature in the implementation/verification matrix before release.

## 5. Production file conventions (proposed)

Use original high-resolution source art, then export optimized runtime PNG/WebP with alpha where needed; separate editable layers for animation (body, horns, eyes, wings, tail and effects where practical). Do not simply cut creatures out of a full concept sheet if edges or hidden parts make a poor production rig. Choose runtime resolutions/frame counts after Android measurements, not arbitrary high-resolution atlases. UI text remains live; do not bake player names, totals, levels or descriptions into background art. Use original or appropriately licensed fonts. Keep color/shape/labels together for rarity distinctions; test reduced motion and muted audio where applicable. Store source, runtime exports, data and licenses separately.

Proposed paths within the Shiftborn project (asset IDs remain stable across updates):

```text
shiftborn/
  Shiftborn-Design-Log.md
  Shiftborn-Asset-Master-List.md
  assets/
    branding/
    ui/{icons,panels,codex}/
    creatures/emberling/{concept,source,runtime,animations}/
    environments/
    boxes/{source,runtime}/
    items/{evolution,rings,misc}/
    effects/
    minigames/{reversi,chess,dice}/
    audio/{music,sfx,creatures}/
  content/{creatures,items,loot,locations,localization}/
  tests/{fixtures,device-reports}/
```

Public distribution must contain only intended release assets/configuration; retain private originals, personal/geofence exports, credentials and signing material outside the public repository. For each production file record: group ID, stable filename/asset ID, source reference/licensing, variant/form, dimensions/format/frame or clip length, review approval, runtime path, APK build number, device verification and known limits. Shared exports are counted once. Example: `emberling_baby_standard_idle` is a stable ID; filename can carry a source revision without changing the content identity. A per-file manifest can be added as soon as the first runtime exports exist.

## 6. Work queue — first batch

1. Archive/recover approved brand references, approved Shiftborn UI mockup, and the Emberling family concept. Current concept is a design reference, not runtime art.
2. **Resolve Emberling's form count (three or four), names and the AlterBorn appearance with Chaotyk.** If needed, generate a four-form comparison alongside the existing sheet; keep both as concepts. Do not force a universal form count.
3. Generate standalone transparent Emberling baby standard and AlterBorn art from the accepted reference; check consistency and small-size readability.
4. Produce idle/feed/touch movement and one evolution proof; integrate in a minimal Android scene. Establish quality, performance and per-creature effort before scaling. If a method falls short, change the pipeline rather than silently promising animation quality.
5. Produce the other approved Emberling forms and transitions, two sizes of boxes and palette/effect kit; build the shared UI, Codex, Ranch and backgrounds. Integrate test content and collection/save pipeline in parallel.
6. Deliver a first playable APK with a clear feature checklist, diagnostic export where appropriate, and limitations. Test and revise. Then approve the next creature family and fill P1/P2 gaps, using the same inventory/status tracking.

## 7. Current decisions and open questions

- Confirmed source design: 111 numbered decisions; art production began with Emberling. No further broad interview required before prototyping.
- Latest review: Chaotyk likes the Emberling family picture. Exact three-/four-form choice remains unresolved; names, palette sign-off, evolution items and level requirements are still open. Proposal: preserve the existing three-form visual design, explore a four-form variant for comparison if wanted.
- Launch roster size, final loot frequencies/weights, ring odds, precise GPS/step thresholds, sleep/phone compatibility, reliable nearby transport, expedition box size rules and final art/audio scope remain implementation/balance questions. No need to settle all of these before producing the starter assets.
- This file is the living master checklist. Update it as assets are approved, generated, exported, integrated and tested. Keep design changes in the design log and sync in the established batches / phase milestones.
