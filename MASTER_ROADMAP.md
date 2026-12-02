```
LOSPDA MASTER ROADMAP — 2026-12-02
```

```
Authority: user-approved consolidated roadmap in conversation, LMF.1 audit,
accepted development decisions and prior master documentation. This file is the
concise current index; detailed chronological history remains in
DEVELOPMENT_ROADMAP.txt and archives. Status is relative to accepted LMF.1b.2;
LMF.1b.3 is a candidate pending gameplay. No release date. Private single-player
development. v1.0.2 public freeze/release arrangements unchanged. Do not
distribute source-mod code/assets. Native LOS 1.2.5 compatibility completed
previously; final supported-LOS compatibility check required before release
readiness.
```

```
01 COMPLETE — Original LOSPDA: survivor/PDA contacts, mission integration, six
PDA trader sites, Camp Fitzgerald HUB, employment, infrastructure,
trade/canteen, physical territory work and seasonal wardrobe.
02 COMPLETE (tested scope) — Final HUB stabilization, native LOS 1.2.5
compatibility, historical starts, regression and compatibility closure.
Regression TEST A remaining mission blocker closed in LMF.1a. Retain future full
integration regression.
```

```
03 CURRENT — Internal LOSPDA Mission Framework (LMF).
  LMF.1 audit DONE; .1a universal recipient DONE; .1b.1 trader establishment
DONE (fresh save; old migration deferred); .1b.2 settlement and infrastructure
DONE (existing-save migration passed, unavailable-storage delivery deferred);
.1b.3 logistics and residential foundation CURRENT CANDIDATE.
  .1b.3: character request ledger, premium settlement procurement, native
courier ownership, physical dispatch guards, employment batch expiry audit,
residential registry foundation. No new houses without verified coordinates; no
automatic change to current homes, story gates or daily routines. See
implementation and tests. Upon gameplay acceptance close LMF.1 foundation, not
all housing/logistics debt.
```

```
  LMF.2a Mission Definition Registry: stable namespaced definition IDs, distinct
persistent instance IDs and migration aliases, versioned conditions,
balance/config, independent temporary SOS vs persistent story policies, recover
orphan offers. Audit errand IDs and Dispatch indexed definitions. Preserve old
IDs and payloads. No duplicate targets, rewards or story resets.
```

```
  LMF.2b Modular Narrative System: content separate from engine; title,
information, backstory, dialogue, localization, placeholders resolved from
authoritative records, multiple speakers, saved variants and event history.
Archive critical briefings independently of mail.
```

```
  LMF.2c Campaign & Branching Configuration: chapters, prerequisites, alternate
routes, persistent choices and registered effects, establishment vs personal
ownership, recruitment, progression.
```

```
  LMF.2d Existing Content Migration: existing survivor, trader, Gus, Morgan and
Rebuilding content without rerolling missions, dropping receipts, losing Naomi,
changing balance or resetting gates.
```

```
  LMF.3 Objectives, Transactions & Rewards: common typed handlers, verified
item/vehicle/key/fluid/storage/encounter/escort/recruitment transfers; native
supply-request credit through LOS trade (LMF.3a), attribution/arbitration,
receipts, uncertainty review; player payout vs player debit vs autonomous NPC
credit remain distinct. No claim of atomic engine saves. Preserve native mission
authority.
```

```
  LMF.4 Device Independence: authoritative action APIs, read models, physical
NPCs/boards and Journal acceptance/retrieval, Request Briefing, PDA and future
separate SHD device adapters, access/security/range checks. Physical missions
without PDA item; retain Survivor PDA mod dependency. Resolve bank access
requirements without inventing accounts.
```

```
  LMF.5 Integration Regression: all mission families, existing/fresh/historical
saves, old orphan offers, native tasks, reward and transfer failure cases, new-
character social reset, recruitment/residence and persistence. Framework gate
before substantial campaign rewrites.
```

```
04 — LOSPDA Presentation 2.0: Floating HUD 2.0 (manual/hover/pinned, aiming
protection, configurable delays/layout); Universal Journal
(available/active/history/failed, campaigns, narrative and requirements);
physical Dispatch/Employment/Infrastructure/Territory/market/canteen interfaces;
```

```
protected story offers and safe Delete All; acceptance independent of mail;
relationship consolidation. Native LOS Trust, native household Standing, PDA
Trader Reputation retained. Retire separate Rapport and Morgan scores only after
all gates/rewards migrated; preserve history and employment levels. No automatic
SOS mail protection, expired/obsolete/completed/declined SOS never reactivated.
Current needs/cooldown authoritative. Preserve access rules.
```

```
05 — PDA Communications 2.0: record-based remote Type-to-Talk where supported,
persistent messaging/calls/contacts, native radio coexistence, range/access
rules; no fabricated unloaded physical actions, no unrestricted diplomacy
bypass.
```

```
06 — HUB Resident Life & Maintenance: surveyed sleeping quarters
(13776..13783,6696..6699,Z1; verify in game); room clearance, bed assignment,
day/night work/rest and ambient dialogue, medical emergency priority, Morgan
native seated reading and bounded planner activity, guard duty rotation/patrol
with posted coverage and native visual weapon cleaning, physical corpse
collection/disposal, housekeeping and vegetation maintenance as feasible. Retire
automatic corpse deletion; preserve historical decisions. Reusable scheduling
and residential system for traders.
```

```
07 — Rebuilding Civilization: Regional Development (approved direction 2026-12-
02). Expand beyond HUB into six independent trader establishments after
LMF/presentation and reusable resident life. User observed traders dark after
utility shutdown. Pilot proposed Medical Clinic; order and balancing TBD. RC-R.1
generalize HUB-specific infrastructure; RC-R.2 real native electricity,
generators/fuel/storage and maintenance; RC-R.3 rainwater/clean
```

```
storage/purification; RC-R.4 housing/capacity/permanent group recruits; RC-R.5
local employment/procurement; RC-R.6 rewrite all six campaigns via LMF; RC-R.7
multi-establishment autonomy and performance regression. Own facility IDs,
ledgers, resources and personnel per site; no shared consumption or global per-
tick scans. Off-screen simulation bounded and reconciled with native loaded
objects. Shortages create temporary requests, never restart completed story.
Campaign concepts: Military Restoring the Arsenal; Medical Keeping Hope Alive;
Mechanic Back in Business (retain existing Gus progression); Dusty Restoring the
Supply Chain; Hunter Beyond the Walls; Bell Feeding Fitzgerald. These names,
coordinates beyond registered sites, requirements and roles are proposals.
Ordinary recruits need not open shops or become mandatory reputation gates.
Regional commerce/farming discretionary.
```

```
08 — Remaining HUB expansion: visitor/population and concurrent work limits
gradually raised with measured performance, staff roles, economic balancing,
canteen utensil theft warning/manual return (no complex automatic reclaim),
food/recipe/ingredient/refrigeration polish, optional agriculture, construction
and autonomy. No infinite stock.
```

```
09 — Legacy Technology: hybrid generator, groundwater well, advanced
purification station, stationary recon drone/controller and dedicated PDA Recon
map (not vanilla M); use supplied assets appropriately, 3D carry/2D placed as
applicable; three board sprites stay 2D. No physical drone flight simulation.
Exact technology recipes/rewards TBD.
```

```
10 — Legacy of Civilization story finale: original primary campaign milestone
retained explicitly; narrative, requirements, reward and permanent unlocks TBD
after preceding systems.
```

```
11 — Primary LOSPDA completion: economy/mission balance, performance, long-term
multi-settlement runs, fresh/old/historical starts, new-character reset, modded
items, transaction and access regressions, final native supported LOS version
compatibility, documentation. Release TBA, private development continues.
12 — Post-primary Public LMF API / SDK: versioned registration, missions,
narrative, campaigns, objectives, reward/access adapters, dependency checks,
examples and migration documentation. Developer Mission Creator/editor optional,
not in current LMF scope. No premature public API.
```

```
13 — Optional Operation Second Dawn: Division Gadgets dependency only for
expansion; design bible in Future_Expansion_Designs. DIV.1 Gord Howard,
alternate 1.A/1.B; DIV.2 ISAC + independent SHD Watch; DIV.3
Rogue/Hunter/bounties; DIV.4 Rebecca, Marcus, HQ; DIV.5 intelligence/choices;
DIV.6 finale; DIV.7 recruitment/deployments; DIV.8 dynamic endgame; DIV.9
regression. 12 missions, 5 chapters. Migrate legacy Morgan-reputation gate to
agreed authoritative Standing before implementation. No dependency on Division
```

# `for core.` 

```
14 — Optional/backlog: Lifestyle Instruments Only, gatherings and music; saved
vehicle metadata/virtual arrivals/parking/limited physical travel; virtual
household vehicles; Regional Contract Network; Shady HUB; NPC bank looting;
deeper native Life Stages and scenario narratives; external mission packs. Not
primary gates. Cancelled road expansion, retired automatic sanitation and siege
missions, rejected continuous global scanning, no broad clean-house refactor, no
forced Smooth Moves/ZombieBuddy dependency.
```

```
Near-term priority: accept LMF.1b.3 -> LMF.2a -> .2b -> .2c -> .2d -> .3 -> .4
-> .5. Existing source debt and feature/verification debt have separate stable
planning IDs in CODE_DEBT_REGISTER.txt and
FEATURE_AND_VERIFICATION_DEBT_REGISTER.txt; these are planning labels, not
runtime IDs. Counts are overlapping tracking items, not confirmed defects or an
automated source analysis.
```

