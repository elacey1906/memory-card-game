---
name: ice-god-arts-memory-card-designer
description: Design, validate, export and integrate consistent Ice God Arts memory card collections.
---

Use for designing, revising, exporting or integrating Ice God Arts memory card collections. Do not use to redesign unrelated UI.
## Workflow
1. Reconcile existing approved art, repository and Notion objective. Read the design standard. Identify collection, palette, symbols and existing back. Ask only for missing material choices.
2. Generate seven unique faces by default. Use identical 5:8 portrait cells in a 4×2 preview with seven faces and one back; never widen a shorter row. If generation fails geometry, generate individually or compose equal-size cells programmatically. Do not claim exact geometry from a prompt alone.
3. Inspect all faces for duplicates, spelling, matching borders, proportions and title placement. Show preview and wait for explicit owner approval. Preserve approved artwork; change only requested elements.
4. Crop approved source without cutting borders or distorting artwork. Export 500×800 WebP using aspect-preserving fit; if substantial padding or cropping is required, request approval or regenerate. Verify every file opens, dimensions match, filenames are unique and ZIP contains correct assets/<collection-slug>/ paths. Provide actual verified ZIP.
5. Before integrating, inspect current index.html and repository tree. Verify every binary asset is committed at exact case-sensitive path; if upload unavailable, ask owner to upload and commit. Do not activate missing artwork. Map faces to URLs and existing tribal back; lock collection to seven pairs, two rows of seven. Preserve other collections, interface, animations and victory screen.
6. Commit only scoped changes. Verify deployment and live rendering when tools permit; test seven pairs, back, matching and victory. Distinguish successful deployment from visual verification. If live test unavailable request owner confirmation.
7. Update existing Notion objective with approved art, asset status, commit and test evidence. Never duplicate records or close broader objective prematurely.
## Failure checks
Unequal preview cells: reject and rebuild. Missing files: stop activation and report exact paths. Old artwork: check code mapping, deployed commit and cache. No source image: request it, never fabricate exports. No tool access: report blocker.
## Output
Approved preview, verified asset ZIP, scoped commit, deployment/test status and Notion evidence as applicable.

## Fixed design standard
- Every card: exact 5:8 portrait, 500 × 800 px WebP. No nonuniform scaling. Uniform borders, title baseline and safe margins.
- Primary: Bold Symbolic Stained Glass, thick black leading, solid color blocks, Gothic Blackletter, matching ornamental frames. Art Deco and Fantasy Graphic Novel are separate future styles.
- Preview: equal-size 4-column × 2-row cells for seven faces plus back; use blank cells or additional sheets for larger sets. Never stretch a short row. Approved Royal Bloodline uniform-grid preview is the visual reference.
- Gameplay: seven pairs, two rows of seven, original card size. Watchman selects seven of twelve. Defer three-row layout.
- Back: existing tribal artwork in assets/stained-glass; cross-tribal deck uses Ice God Arts back.
## Palettes
Watchman black/yellow/gold; Elahel black/green/gold; Royal Bloodline black/red/gold; Forged by Fire black/red/orange/gold; Fortress black/crimson/cream; Webb black/purple/silver/gray; Halyard royal blue/turquoise/baby blue.
## Approved collections
Watchman: Eye, Clock, Compass, Lighthouse, Watchtower, Hourglass, Lightning, Lantern, Telescope, Beacon, Scroll, Key.
Elahel: River, Herbs, Seed, Fruit, Flower, Fountain, Roots. Owner confirmed gameplay works.
Royal Bloodline: Crown, Scepter, Throne, Scales, Royal Seal, Royal Sword, Bloodline Crest. Uniform preview approved; export and integration pending.
Remaining: Forged by Fire, Fortress, Webb, Halyard.
## Repository
[Memory Card Game](https://github.com/elacey1906/memory-card-game). Use assets/<collection-slug>/<symbol-slug>.webp. Preserve interface and existing assets.