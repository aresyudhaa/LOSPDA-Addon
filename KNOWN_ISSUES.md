```
Refactor.2 is an offline-tested candidate, not live verified.
- Actual Kahlua/Java vehicle removal, ignition key handling, saved ModData
ordering, UI layout, modded vehicle API differences and save/reload need
gameplay validation.
```

```
- Transaction journal fails closed; interruption across game files cannot be
guaranteed atomic. If removal or key consumption is uncertain, keep logs/backup
and do not retry or replace; no automatic repair or payment.
```

```
- Existing mission mail may retain old wording; updated Operations and Trader
Stories are authoritative.
```

```
- SOS registration refuses multiple nearby cars and favorited keys (unfavorite
first), consistent with conservative safety. No new context menu; use mission
UI.
```

```
- Household ownership uses saved native owner key; ordinary relocation with
stable owner ID retains records. Household dissolution/merge does not yet
transfer ownership to successor household.
```

```
- Existing previously completed SOS cars are not retroactively removed. Existing
parked Gus cars retained.
```

```
- Older build binaries not included unless supplied; all supplied historical
development archive files preserved.
```

```
Refactor.3: previous seven vehicle gameplay checks passed in Refactor.2.
Generator test not executed. New pants coverage criteria may exclude mods with
unusual body-part identifiers; safe existing wardrobe repair remains, live
confirmation needed. Legacy saved records and compatibility stubs deliberately
retained. RVHooks warnings and dependency errors remain unchanged by user
request/third-party scope. No controlled performance benchmark.
```

```
19.0a limitations: offline candidate only; native aged/months-later starts
unsupported pending 19.0e; optional Java and Life Stages not tested. Provisional
board guard postpones new board refresh while PDA supply pending, may reduce PDA
supply frequency; existing physical boards not removed; independent overlapping
branch and board item objectives not fully isolated. Native radio
```

```
memory/expanded dialogue/banter semantics not yet integrated. No claim that all
native Lua paths are manually or live verified. Previous third-party PDA
translations/RVHooks still known.
```

```
19.0a.1 pending live: board suppression existing unmarked/orphaned boards and
crates with cargo or accepted tasks deliberately retained; standing decrease
source not proven; native NPC-to-NPC talk pauses not addressed; resident day-
seven+ migration and clinic story remain untested; old third-party warnings
remain.
```

```
19.0b: Native trust can still legitimately drift downward above target; previous
red trust popup not proven for every individual. No automatic restoration of old
lost trust. Existing Morgan Dispatch score and Personal Rapport remain
independent for compatibility. Missing/hostile/mixed households not awarded;
receipt REVIEW requires manual review, no automatic replay. Native overnight
rest, generic memory dialogue and real PZ handover remain unverified. No global
native speech suppression. Medical story untested. No Melee Kite update or
patch.
```

```
19.0c candidate limitations: stock-driven SOS limited to native verbal request
kinds; native ammunition requires box/carton classifier, food/water native needs
checks; legacy direct missions retain old matching. Native crates require marked
exact owner, neutral/friendly and nearby player; specific branch sender must be
physically loaded. Unrelated native jobs can collect their own items even if not
PDA goals. Existing overlapping accepted native/PDA jobs preserved rather than
deleted; competing crate delivery held. Native job settlement stays native.
Trade reservations and pending queue transient, no crash-window recovery
certification; REVIEW lines should be investigated, not automatically repaid.
```

```
Journal docking/render and real Java container removal/transfer need live tests.
No raw logs bundled; prior review findings recorded. Naomi rescue and branching
against LOS 1.2.5 not yet tested.
```

```
19.0c.1: ammo stock reconciliation cause unresolved; do not replenish. Existing
mail may retain old wording. If native request disappears during relocation,
expiry remains fallback; native jobs may be cancelled when issuer moves. Actual
LOS TASKS layout and recipient safeguards pending live retest. Naomi untested.
```

```
19.0c.2: Unresolved native ammo physical stock loss (not confirmed source mod
alone); contribution archive cannot recover already discarded native jobs;
recipient UI and archive not live verified.
```

```
19.0d: native ammo stock-loss symptom accepted by user as likely household
withdrawal; exact actor unproven, no corrective patch. Remaining: Naomi
storyline, dead-household closure live test, prior loose-round REVIEW, aged
starts/utility initialization. Radio forwarding not implemented; existing PDA
communications still require loaded body and normal coverage. Native
RF/diplomacy and radio visits need focused live coexistence test. Third-party
RVHooks and PDA translation warnings remain; no third-party patch.
```

```
19.0e.1: Live startup order, Kahlua/Java metadata, cross-boundary building
queries and existing native claim audit unverified in game. Native final
callback missing/failing: resident creation remains deferred and REVIEW emitted
after 30s; no timed fallback. Native ordinary placement paths covered; explicit
story/army placements, previously saved moves, direct third-party record writes
not overridden. Existing claims logged and retained; no automatic
relocation/eviction. Native household can still form faction at already claimed
home. Custom maps with different Fitzgerald geography require separate policy.
New historical age adjustment, municipal water/elec detection and narrative
safety deferred to e.2/e.3. Native youth/family real behavior and older in-
flight custom assignments need live observation. Previous Naomi, all-dead
closure and loose-round warning remain documented.
```

```
19.0e.2 candidate: Ten Years Later water negative modifier fix needs live
validation; native window flags/health and visual sprite restoration, native
door health APIs and interior cleanup not game-tested. Retained trash, corpses
and absent map objects intentional. Foreign claims skip preparation. One-time
receipts prevent repair after later damage; previous historical saves may
contain intentional damage indistinguishable from aged damage. No fix for native
scenario popup yet. Existing normal negative water semantics unchanged; engine
day boundary needs live verification.
```

```
19.0e.3 candidate: live event OnNewGame and native opener hook order, Java
modal/timed action detection, threat checks, UI fit, mail sync and persistence
unverified. Conservative defer on unknown danger list/over-cap; may hold
indefinitely in crowded world, no danger-free guarantee, third-party popups not
comprehensively detected. Immersive no usable PDA delays acquisition; mail-
disabled skips invitation but Journal optional objective remains. Native opener
only exact LOS 1.2.5 signature; no global UI override. Previously completed
emergency briefing remains seen. Native Survivor PDA Mod Options translation and
RVHooks external warnings unchanged.
```

```
DEV.19.0e.3.1 â Introduction client/server load-order hotfix (private test)
Input: user reports Test A passed, Test B error; console(20261130-202641).zip.
Two load-time require failures for server-only LOSPDA_WorldInit from client
LOSPDA_IntroUI, and 37 Tick exceptions (Ready of non-table: null, IntroUI:81,
Client:353). Fresh session logs deferred native Starts opener and successful
```

```
native startup, but UI retains nil. Existing characters skip pending tutorial
branch. Separate 40 native Survivor PDA lookup formatting exceptions retained as
pre-existing; no dependency changes. Root cause: original offline harness
preloaded fake WorldInit and did not reproduce realm load order.
Fix: shared Introduction registers transient authoritative WorldInit.Ready
callback from server module, and IntroMail.Send callback from server mail
module. Client UI imports only shared dependencies at boot; absent providers
defer rather than throw, readiness is queried dynamically and remains tied to
actual native final callback. Mail unavailable stays pending with existing five-
second retry; native mail module nil guard. No persisted readiness flag, no new
events, no new modules, no new rewards or dialogue policy changes. Single-player
only. Original WorldInit land reservation behavior unchanged. Existing character
state untouched; retry failed fresh save from backup or retained pending
tutorial (native scenario hook needs a fresh start to verify its capture). No
new native edits. Actual PZ boot, safety, UI, mail, and saved tutorial still
require live retest. 19.1 remains on hold. Previous accepted baseline 19.0e.2;
19.0e.3 partial pass only.
```

```
DEV.19.0e.3.2 â Safe Dialogue engine method compatibility hotfix (private test)
Input: console(20261130-203612).zip. User reports startup errors remain after
19.0e.3.1. Actual log: native Starts opener deferred, native startup completed,
existing claims=0. Previous Ready-of-null stack absent. New call stack
SafeDialogue.lua:5 / Raw:21 / Check:49 / Acquire:56 / IntroUI:53 / Tick:81 /
Client:353. 42 distinct "Tried to call nil" messages and 42 top-level expected 1
argument, got 0 Java errors (the latter text is repeated in caused-by lines).
These were caught by pcall but Kahlua logs them. Prior mocks silently tolerated
optional nil calls and did not simulate Java arity. Separate native Survivor PDA
translation errors remain unchanged.
Fix: SafeDialogue resolves method existence/type before invoking, retaining
pcall as a last defense. Remove speculative isClimbingFence and incorrect zero-
argument isClimbingThroughWindow(IsoWindow); use documented isClimbing() and
action-context state name matching climb/vault/hopfence. Source:
https://projectzomboid.com/modding/zombie/characters/IsoGameCharacter.html
(isClimbing(), isClimbingThroughWindow(IsoWindow));
https://projectzomboid.com/modding/zombie/characters/IsoPlayer.html (player
attack predicates); supplied native LOS LOS_Orders/Formation uses
running/sprinting, LOS_Engage/LOS_Beds use getCurrentActionContextStateName(),
LOS_Brain uses current climbing state. Optional absent methods are skipped, not
deliberately invoked. IntroUI optional UI-method helper receives the same
existence guard. The remaining safety policy, 15-tile danger radius, 5-second
wait, 250ms cadence, startup providers, native popup hook, mail, HUD/Journal and
saved tutorial state unchanged. No new runtime modules/events; no native or PDA
source changes.
```

```
Validation: new 85-assertion harness extends previous 75 with strict invocation
instrumentation (counts even swallowed pcall failures, mocks
isClimbingThroughWindow with mandatory window argument). It fails against
19.0e.3.1 on idle-player invalid-call assertion and passes 19.0e.3.2 including
six simulated climb/vault states, generic climbing flag, and full UI/reload path
with no caught invocation errors. Eleven other harnesses passed (303
```

```
assertions); total 388 current focused behavioral assertions. Actual game engine
not run; API documentation and source audit cannot certify every Java binding or
UI path in installed B42.22.2. Retest failed fresh save (if pending state was
saved) or fresh scenario; test first popup, console, danger pause, resume and
pinned mail. 19.1 remains on hold. Accepted rollback remains 19.0e.2, Test A
passed 19.0e.3; introduction builds are not accepted.
```

```
DEV.19.0e.3.3 â Morgan Service Chair Recall (private polish candidate)
Accepted rollback: 19.0e.3.2 introduction campaign. Live report: 12/12 required
introduction checks, 4/4 short startup checks, optional configuration coverage
skipped. Console archive console(20261130-212114).zip contains four startup
sessions, three completed introductions and pinned broadcasts, three completed
orientations, two dialogue suspensions, one deferred native Starts opener. 80
```

```
Survivor PDA translation-format exceptions (72 UnknownFormatConversion, 8
IllegalFormatConversion) at PRPGE_PDALang.lua:115 / MainOptions, four engine
TileDepthTextureAssignments index exceptions; no attributable LOSPDA Lua
exception in supplied stack traces. These external issues occur across normal
and scenario sessions, not evidence of a partner-specific bug. Historical native
log LastOnesStanding_dev(20261130-212210).zip latest TENYEARS 421 aged, 191
historical deaths, 77 abandoned homes, 26 groups formed. Resolved
TimeSinceApo=13 in historical session; independent six-month modifier, permanent
mode, no-starter and disabled mail coverage remains open. No external source
edits.
```

```
Morgan: native logs show NPC 1010 and 440 selecting Mahogany Chair 13778,6687,
instead of registered Black Office Chair 13782,6686,1 (also confirmed in
previous logs and office registry). Old recall only reset objective and
sitAtPost; native post leash is 4 tiles and native seat choice permits
alternatives. Existing dispatcher behaviour now detects player within 8 tiles of
registered post, same floor. End sole own paperwork/inspection or identified
native idleLife reading; interrupt sole wrong-chair native rest only for known
behaviour; preserve multi-action and unrelated queues, active
```

```
talk/trade/danger/needs. Restore post, request exact tile centre with 0.49-tile
reach via native Seats.find and Seats.sit, require native chair; native stand-up
and pathing only, no teleport. Existing active service path is retained. Retry
at most every 5 seconds (1 second while getting up); missing/occupied/unloaded
chair falls back to ordinary native behavior; no furniture generation. While
correctly seated and player nearby, hold desk; normal reading and inspection
resume on leaving radius. Existing NPC-customer handling unchanged. Only Morgan,
not Sienna/guards/traders. No new event/module or global scan.
Validation: 19 new assertions exercising actual native LOS_Seats functions with
mock engine/queue; reproduces failure on prior source, passes candidate. All 12
previous harnesses rerun (388 assertions); 407 total focused behavioral
assertions. 135 runtime Lua parse. Actual seat animation, Lua/Java engine, path
completion, exact seat position in modified map and customer interaction require
live verification. Native needs/danger may delay service; chair occupancy must
not cause teleport or auto replacement. No introduction changes. 19.1 remains
next after focused Morgan polish retest.
```

```
DEV.19.0e.3.4 â Authoritative Morgan Chair + Early Utility Broadcast (private
test candidate)
```

```
19.0e.3.3 focused live test: 0/4 passed (user report), not accepted. Accepted
introduction rollback remains 19.0e.3.2. Logs console(20261130-215231).zip and
LOSPDA_dev(20261130-215244).zip: f18061 created dispatcher Morgan Vale id=1012
at 13775,6686,Z=1; f18950 SERVICE player arrived; desk chair 13775,6686,1; no
SERVICE native chair path queued. Native log NPC1012 selected Mahogany Chair
13778,6687 twice. Registry desk is 13782,6686,1; S.FindPost chooses a nearby
free spawn tile and previous create saved that spawn tile as duty post. Last
regression mocked post == desk and missed the real divergent state. Fix: new
dispatcher spawn position remains free tile, saved service anchor is registered
office desk; existing validated dispatcher records migrated in reconciliation
and medical desk Step using ServicePost. Do not mutate actual record coordinates
or replace body/chair. Interrupt sole wrong-chair rest and explicitly wrong
native furniture path, maintain existing service path, hold service layer
through retry when exact seat was available, leave unrelated queues,
hunger/thirst, active conversation/trade and native danger priority intact. No
forced teleport, new event or global scan. Missing/occupied/unloaded chair falls
back to native behavior, diagnostic on transition. Registered custom desk
respected.
```

```
Utility mail: f1 water native shutoff detected (WaterShutModifier=0,
ElecShutModifier=14), f2 native ready, f645 PDA introduction completed, f650
pinned Fitzgerald invitation, f17547 HUB reached, f18061 Morgan created, f18523
water emergency prologue sent. Existing RebuildingPrologue required a valid
dispatcher record; not caused by the save nor intentionally added introduction
gating. Keep existing EveryTenMinutes cadence, World.Ready, independent branch
flags and native utility detection. Reuse the native read-only broadcast
envelope in IntroMail when a valid living Morgan record does not exist; existing
```

```
personal mail route retained when record exists. Broadcast uses existing
prologue tag, pin, saved receipt before notification, destination and native
inbox retention, no fake contact, remote spawn or chunk loading. Use native
PDAMode access: permanent no item needed, immersive requires usable carried PDA;
mail-disabled setting respected. Already sent notices are not reissued; later
utility failure gets its own message. No utility, campaign acceptance or reward
changes. Messages can arrive before introduction finishes when access is
available; no modal popup added. No new module/event or native modifications.
Validation: 135 Lua files parsed. 13 previous harnesses rerun (407 assertions),
22 anchor assertions using actual native LOS_Seats and 17 shutdown assertions
using actual supplied PRPGE_MailServer with mocked startup/utility/mode/record
and personal route; 446 assertion executions including repeated prior seating
assertions, not 446 unique behaviors. Both new harnesses fail against exact
19.0e.3.3 ZIP, pass on candidate. No actual PZ engine execution. Live pathing,
furniture identity/availability and actual EveryTenMinutes notice timing need
retest. Existing save with sent water receipt cannot demonstrate early delivery;
use fresh day-zero water or historical start away from HUB. No deletion/reset of
old receipts to force a test. Dispatch and Type-to-Talk failures in user report
not independently traced; retest them after chair correction. 19.1 stays on
hold; previously accepted intro unchanged. No claim of fully resolved gameplay
until tests pass.
```

```
DEV.19.1 â Final native LOS 1.2.5 compatibility regression candidate (private)
19.0e.3.4 accepted: user reports 5/5 focused tests passed. console(20261201-
021549).zip confirms corrected service anchor NPC1012 at 13782,6686,1 and queued
native chair path, emergency prologue both via settlement broadcast, three
startup audits with zero existing claims. No gameplay changes in 19.1. Add one
client debug-only read-only report module, integrate into existing right-click
debug menu, update Bridge/mod.info version. No new scheduler, event, persisted
state, native hook, or native/third-party source edits. Existing debug trader
standing and employment controls retained. No paired runtime utility mutation or
destructive recipient command: safe supported API not established, use real
early sandbox shutdown settings and native/disposable ordinary-group tests if
available. Reports inspect saved tables directly via ModData.get; avoid state
getters that migrate/create data, stock queries that reconcile/purge, or native
startPicks() that can initialize state. Inspect loaded registered objects by
exact marker; unloaded is unknown, not zero. Reports are point-in-time evidence,
not automated verdicts. Saved kitchen rows are not verified freshness; duplicate
indicators may count both shared registry ID and duplicate identity; deadlines
flag overdue, not proof of stall. Native household anchors audited, not a
complete geometry audit. The native saved start picks may override sandbox
selection; record requested choices manually. No runtime PZ execution; live
menu, Java calls and checkpoint export need validation. See
DEV19_1_CONTROLLED_TESTS.txt; TEST A normal no scenario; TEST B Ten Years Later
+ requested vanilla six-month modifier (skip trader branches); same FF2 and
20â30 real minutes split loaded/offscreen/return. Save/reload; separate logs.
Keep accepted 19.0e.3.4 rollback until both tests accepted. No new gameplay
phase until regression completed.
```

```
DEV.19.1.1 â Recipient lifecycle, researcher residency, regression compiler
correction
```

```
Status: candidate; Test A of 19.1 reported 15/28 checks passed, stopped before
infrastructure and autonomy following user's power outage. These are partial
user-reported results, not final acceptance. Test B not started. Accepted
rollback 19.0e.3.4. Source evidence console(20261201-124005).zip: startup
reservation claims=0; native startup completed; 3828 Melee Kite FPS samples
median 27, mean 29.21; two Kahlua compiler exceptions at LexState.new_localvar
index 200 in LOSPDA_Regression.lua, 18 translation formatting exceptions from
Survivor PDA, no checkpoint output. Naomi NPC #1059 created frame 84494, escort
began 98972, released/handover and shop unlocked at 107414, $550 and 260 XP; no
subsequent VR district assignment logged. Exact reason for missing placement not
established (crowded site is plausible); source assigned trader ID before
```

```
district residency and normal placement depended on all slots being allocated.
User observes visitor-like behavior, not a logged custom visitor assignment.
Changes: split Regression.Report into five smaller functions to avoid Kahlua
cumulative local-variable limit. Read-only behavior retained. New
RecipientLifecycle module validates persisted giver/owner, named trader and
courier destination, escort target and receiving household. Ordinary household
errands reassign only within original household; named stories fail on lost
issuer instead of impersonating another giver. Migration waits and updates home,
resets clearance safety timer and generator baseline; escort destination copy
synced. Failures release owned branch route without reward or penalty, clear
temporary escort via existing release; already recorded vehicle transfer states
remain owned by transaction recovery. Hooked branch accept/action, native
handover, crate candidate, verified trade credit, periodic branch progress and
Gus dedicated story. Mission periodic scan waits for authoritative native
startup. Navigation shows relocation and Journal/HUD progress indicates wait. No
new events or continuous world scan. Existing native supply, native boards and
HUB dispatch mechanics unchanged. Player requests/physical dispatch and group
couriers have separate lifecycle/timeout logic; not blanket rewritten or claimed
exhaustively verified (legacy manually issued interrupted group requests may
require existing fallback). No refund fabricated for previous real deliveries or
sealed manifest; expired contracts cannot award completion. Historical branch
lacking saved owner can only recover from current living original record; no
unsupported ownership guessing for missing named giver. Unvisited site is not
dead, so still waits for real arrival; missing known registry with living
courier record waits. Facility/utility behavior unchanged.
```

```
Naomi: mark exact rescued VR as permanent district resident immediately after
verified group transfer, pending validated shop post; use existing placement,
allow fourth distinct free reachable interior square closer than normal three-
tile separation if necessary, never overlap other posts; other posts remain
valid if VR has no available tile. Restore exact already-unlocked VR and her
clinic membership where living eligible noncompanion survivor; no replacement,
no repeat rescue, money or XP. Missing/occupied interior can defer assignment;
no automatic resurrection. Native identity and equipment preserved. Actual in-
game movement and placement pending.
```

```
Offline: 137 runtime Lua files parse with Lua 5.4. 39 focused lifecycle
assertions using actual native LOS Standing with mock records plus actual
Branch.Action failure path; 15 focused researcher assertions using actual
GroupTransfers and TraderSites, including crowded placement and existing
identity recovery. 16 prior harnesses passed (471 prior assertion executions,
including updated copy of 35-assertion vehicle harness supplying native
household APIs absent in original mock; original test and initial failure
retained). Total 525 assertion executions, not unique behavior counts. Actual
Kahlua engine not available; compiler fix must be verified in live game. No
native edits. Final Test A and B not accepted.
```

```
Retest existing Test A after backup: boot console no Regression.lua LexState
error; run read-only checkpoint; confirm exact VR #1059 in clinic, assigned post
and registry stable after leave/reload, no duplicate payout; test active branch
with migration, dead named giver, all-dead receiving household, surviving same-
household errand, courier destination, no completion against abandoned site; use
normal game or existing debug controls, no newly introduced destructive
commands. Then continue utility, infrastructure, autonomy and final reports.
Keep Test B separate. If save lost, recreate Test A and recheck essentials;
don't claim skipped items passed. Existing previous records not reset. Full
historical archive preserved.
```

```
DEV.19.1.2 â Periodic mission lifecycle and historical facility sanitation
(PRIVATE CANDIDATE)
```

```
Accepted rollback 19.0e.3.4. 19.1.1 controlled main gameplay: Test A user
reports 28/28; Test B 28/29 (damaged window/door check skipped). Focused 19.1.1
retest 5 marked pass (migration qualified as âmight be okâ), 2 skipped; missing
NPC mission still reported broken. Naomi permanent residency, diagnostics,
infrastructure, both utility transitions, loaded/offscreen/return and reload
reported passed. Do not treat reported main totals as acceptance of unresolved
```

```
issues.
```

```
Evidence TEST A.zip / TEST B.zip console.txt: final unique registered residents
21/20, duplicateIndicators=0 missingRecords=0 unregistered=0, unwanted native
claim anchors=0 both. A VR #1059 saved-alive age30 at 13830,6657,0 and clinic
stage3 unlock persists across final reports. A elapsed 27.3325 days, waterDay17
electricityDay26, both offline. B native resolved StartYear=11 StartMonth=12
StartDay=9 TimeSinceApo=13 ErosionSpeed=1, effectiveStartScenario=12, native
modifier days -1, both offline. Six-month option requested; not independently
effective beyond native resolved decade scenario. B completed seven historical
facility receipts, 15 repaired windows, 7 glass removed, 77 retained trash
(office74, Bell3), 0 verified door repairs. A 4763 FPS samples median24
mean26.91; B 3238 median29 mean29.37, not controlled hardware benchmark. User
reports potential spare PDA after hostile kill; actual item provenance unknown.
No automatic inventory deletion, no starter grant changes. Native trade
accounting issue deliberately deferred to LMF.
Mission correction: prior 19.1.1 actual Branch.Tick omitted lifecycle call
despite documentation claiming periodic coverage; TradeDelivered also bypassed
it. 19.1.2 invokes existing shared validator for offered and active branch
contracts before any automatic objective work; failure closes once, releases
route, no reward; waits suppress automatic completion and reset quiet timer;
same-household replacement/migration preserve identity/partial progress, named
giver not impersonated. Known courier destination record pinned when offered,
legacy first validation pins if registered. Unvisited site remains valid pending
actual arrival. Vehicle transfer/review receipt preserved. Native trade credit
now validates branch before crediting; does NOT change native LOS supply
accounting. Gus already had periodic validation. Existing MissionTick native
initialization gate/cadence retained. No new scheduled events or scans of
world/chunks. Existing unrelated native missions, HUB contracts, player
request/courier systems not rewritten.
Facility sanitation: version2 uses same historical store and keeps
previousPreparation receipt. Old completed sites eligible for one new bounded
pass; fresh historical sites run v2 only. Existing native readiness, historical
age>=30, registered seven facility bounds/building identity, proximity40, 64
tile batch/500ms, foreign ownership exclusions, partial loaded-only receipts.
Remove only standalone vanilla trash_01_<digits> IsoObject with verified zero
containers, no world inventory/corpse/IsoThumpable/window/door, not
floor/wall/player-moved/tagged. Verify tile removal before credit. Preserve
actual items, corpses and their loot, containers, other furniture, exterior
vegetation and foreign buildings. Unknown/unsafe trash retained and logged. This
is post-initialization sanitation, NOT a global randomizer hook or permanent
anti-trash immunity; later generated trash and non-allowlisted/attached overlays
are not automatically removed. Existing glass/blood/window preparation retained.
Native IsoDoor health getter/setter preferred, documented public
health/maxHealth or legacy Health/MaxHealth numeric fields fallback, only
surviving non-moved native doors; verify state after repair. Door counters
seen/intact/repaired/destroyed/review/protected and location diagnostics.
Missing door object cannot be detected/recreated reliably without original map
inventory; no guessed construction, no lock/open changes, no repairs of
IsoThumpable/player built doors. Public Javadocs are not exact engine runtime
proof: https://projectzomboid.com/modding/zombie/iso/objects/IsoDoor.html ;
https://projectzomboid.com/modding41/zombie/iso/objects/IsoDoor.html .
PDA acquisition: user considers hostile loot likely; no grant changes. On-demand
read-only mission/all checkpoint scans player and nested inventory (max4096
inspected, depth12, cycle guard), logs actual item ID/display name and existing
bounty contract/target tags where available. Untagged origin unknown, no
retroactive claim of acquisition provenance. No new scheduled scanner, no
automatic PDA deletion or restriction.
```

```
Offline: 18 harnesses passed, 545 assertion executions (prior 525 +20 new;
repeated coverage not unique). New periodic lifecycle harness 51 (39 previous
+12); historical sanitation 49 (42 previous +7); reporter 26 (25 previous +1).
Each extended harness fails at intended new check on exact prior ZIP and passes
here. 137 runtime Lua syntax files, 482 literal internal requires resolved.
Native Lua standing and seat modules/PRPGE mailbox used where harnesses use
them; engine mocked, no Kahlua/live gameplay verification. Changed runtime Lua
```

```
files: Branches, FacilityPreparation, Regression, Bridge version. No new runtime
module/events or native source changes. Original harnesses/logs preserved; use
extended sanitation harness instead of v1 expected-trash-retained assertions.
Next: targeted 19.1.2 retest existing A and B after backup; short fresh
historical arrival if feasible. No need repeat both full autonomy runs unless
new regression found. Close compatibility only after lifecycle and sanitation
live checks; prior native warnings documented. Completely missing door
restoration and unexplained untagged PDA origin remain limitations.
```

```
DEV.19.1.3 â Facility generation protection pilot (PRIVATE CANDIDATE)
19.1.2 focused gameplay: user reports 11/12, all 6 mission safeguards pass;
sanitation, preservation, reload and fresh historical pass, door repair failed.
Naomi accepted. Latest exact console archive console(20261201-185618).zip:
office prepared windows=0 doors=0 glass=0 interiorBloodChecks=912
removedTrashSprites=74 doorsSeen=22 intact=22 destroyed=0 review=0 protected=0
version=2 unloaded=0; Gus workshop prepared doorsSeen=4 intact=4. Remaining
missing doors likely absent rather than damaged, not established individually by
log. User reports corpses remain and random location stories can produce intact
or damaged HUB on fresh historical saves. Corpse preservation was deliberate.
Separate gameplay observations for other checklist passes; not every pass
independently logged. 19.1.2 is accepted for validated mission/lifecycle and
sanitation behavior; 19.1.3 pending; 19.0e.3.4 remains original pre-regression
rollback archive.
```

```
User approved generation protection for office AND all trader sites. New shared
FacilityStoryProtection module uses existing fixed office desk and six
TraderSites anchors, exact IsoMetaGrid.getBuildingAt(x,y) (native LOS uses this
API; no loaded tiles required), validated BuildingDef bounds inside fixed HUB,
skips unresolved/cross-boundary metadata, no adjacent fallback or generic
territory protection. At documented OnLoadMapZones, OnLoadedMapZones,
OnPreMapLoad (where exposed), single-player only, sets native BuildingDef
visited flag when false and reads back; repeat checks idempotent. No all-
explored flag, no global sandbox/story weights, native source, Java patches or
per-tick events. Earliest callbacks are before normal map loading per event
descriptions, but precise Java story ordering and whether visited suppresses all
stories in B42.22.2 are unverified. Native LOS source LOS_Starts.lua uses
metadata at OnLoadMapZones; LOS_Live/Population also use visited state, so
possible native visited-dependent behavior/loot or stash effects must be
checked; not claimed absent. The logged flag is not evidence of story exclusion.
Ordinary loot, outside stories, erosion and player-caused damage are intended to
remain normal, not guaranteed engine behavior. Flag may persist on saves and
disabling mod does not necessarily undo it. Back up saves; use fresh isolated
tests. No mutation of prior facility preparation or mission logic.
Facility debug module: LOSPDA DEBUG > 19.1.3 Facility generation / cleanup >
Export nearby facility door layouts to console. Reports only loaded registered
plot/one-tile boundary near player (40 tile radius); both office floors and
ground floors of six trader sites; matching building def, native IsoDoor
objects, position, current sprite, north orientation, open/destroyed/moved,
loaded/missing counts. Actual observed layout not guaranteed original map,
compare with clean untouched reference; missing doors not rebuilt. Same menu
clicked tile cleanup requires explicit confirmation, debug-only SP, same floor
within 4 tiles, verified dedicated registered interior and no foreign native
claim. Only remove verified empty untagged non-fake-dead corpse with known empty
container, worn/attached items and no held items; unknown or nonempty corpses
retained. Manual opt-in may remove a later gameplay death if player explicitly
selects it; never assume provenance, never automatically remove, never delete
loot. Native getDeadBodys/removeCorpse(body,false) observed in supplied
LOS_Corpses.lua; engine behavior needs gameplay. Original sanitation V2
preserved unchanged, no repeat cleanup receipts. No door reconstruction or
automatic corpse removal.
```

```
Sources: https://projectzomboid.com/modding/zombie/iso/BuildingDef.html ;
https://projectzomboid.com/modding/zombie/iso/IsoMetaGrid.html ;
https://projectzomboid.com/modding/zombie/randomizedWorld/randomizedBuilding/
RandomizedBuildingBase.html ;
```

```
https://demiurgequantified.github.io/ProjectZomboidLuaDocs/md_Events.html ;
https://projectzomboid.com/modding/zombie/iso/objects/IsoDeadBody.html . Public
docs verify API signatures/events, not actual engine story guard. Exact B42.22.2
game Java implementation not supplied. All previous 18 harnesses pass (545
assertions), new pilot/debug harness 37 assertions, 582 total; 139 runtime Lua
parsed, 490 literal internal require refs resolved. Mocked metadata/corpse APIs
do NOT prove Java story suppression, real corpse deletion, Kahlua or event
timing. No new periodic scheduling. Two new runtime modules; existing
DebugStanding and Bridge changed; version mod.info updated. Native dependency
code untouched.
```

```
Next: 2-3 fresh historical starts from away from Fitzgerald, check early map
stage console flags for seven sites, visit all seven, inspect
doors/trash/corpses/ordinary loot, outside world retains normal stories. Include
at least a normal fresh start if practical. Existing damaged historical save:
export observed doors, manually empty a corpse and explicitly clean that clicked
tile, ensure nonempty corpse retained; compare clean reference export, no
missing door rebuilding. Do not repeat whole two-world regression unless new
issues. If flags do not suppress stories, or side effects affect loot/native
behavior, revert to 19.1.2 sanitation and defer exact engine exclusion until
supported; no new mandatory Java dependency. Public LMF and device-independent
internal framework roadmap remains as documented.
```

```
DEV.19.1.4 â Permanent resident protection, standing and corpse sanitation
(PRIVATE CANDIDATE)
```

```
Prior gameplay: Dev19.1.2 user reported 11/12, all six mission lifecycle checks
passed, Naomi, sanitation and persistence accepted; missing doors unresolved.
Dev19.1.3 maximum-randomization historical start (console(20261201-194137).zip,
LOSPDA_dev (2).zip): OnPreMapLoad metadata not ready, OnLoadMapZones
visitedVerified=7 newlySet=7 review=0, OnLoadedMapZones readback 7. Nevertheless
all seven sites prepared with 28 decorative trash sprites removed, 14 windows
repaired, seven glass removed and zero door repairs; military site saw zero
surviving doors. Visited flag ineffective; remove all three startup callbacks
and mutator, retain read-only metadata registry and door observation/debug
functions. No rollback write to old flags (provenance unknown); existing visited
flags can persist. Sanitation V2 is unchanged and still one-time;
destroyed/missing doors need a verified map layout and are deferred. No global
sandbox mutation or Java patches.
```

```
Friendly-fire observation: native log and developer logs show six creation
replacements after deaths (Ruth 433->453, Sienna 437->454->456, Gus 441->455,
Evelyn 443->457, Miriam 444->458). Native LOS removes dead records in
LOS_Bodies; recreated staff can lose original equipment and progress. Existing
engine flags insufficient for native LOS Lua bullet wound/health bypass. New
server ResidentProtection module wraps native BulletHit.note (suppress private
delayed queue; original relation event continues), PlayerBulletHit (handles
explicit callback and matching native note), BulletHit.playerShot and npcShot
(return native handled status without direct wound application); native
playerHit for standalone paths preserves native accident/trust/standing/memory
handling and cooldowns. Scoped to living LOS survivor records with existing
permanent office/district tags, excludes party/escort, dead/fallen/lost,
already-dying, ordinary NPCs, player and MP. Reasserts engine GodMod,
zombiesDontAttack and avoidDamage on intercepted hits. Native hardenBlow, goDown
and fallDead guarded; pre-death fallback uses verified
BodyDamage.RestoreToFullHealth only when living record not already dying; no
resurrection, corpse duplication, equipment issuance or historical ID recovery.
Native Factions.moveOn is blocked for permanent survivors (native playerHurt
fear path), otherwise delegated. No new damage amount/reputation algorithm.
Direct Java death, vehicle impact, explosions, fire, third-party code and live
Kahlua order not exhaustively verified; protection candidate, not absolute
invulnerability. Native source files untouched. Need fresh/backup save to verify
same NPC IDs, outfits/kit and services after attacks; cannot recover dead
original IDs already deleted by native LOS. Native LOS standing penalty attempts
in prior log were blocked by broad public staff immunity. TraderAccess now
suppresses only native public-entry trespass reasons in verified public context;
```

```
no negative-standing floor, no negative-trust reset. Preserve numeric
trust/standing, native cooldowns and native positive rewards, while existing
neutral-service protections clear physical hostility flags and prevent
retaliatory warfare/migration. Native standing may affect native trade
eligibility as designed, no new service restrictions, no new parallel penalty;
PDA commercial rep and legacy scores unchanged in this hotfix.
Automatic corpse sanitation: new module, all seven registered interiors, normal
and historical, no map-wide or outside cleanup. Existing office update loop, at
most 64 loaded tile lookups per 1 real second, revisit site after 60 real
seconds (actual speed depends on existing 60-tick cadence), near within 40
tiles, no forced loading or new periodic event. Site ownership checked before
each bounded batch; no mutation of foreign claims. Deliberately discards
ordinary corpse inventories/loot as approved. Player, animal, fake-dead, unknown
identities, unknown metadata, tagged mission bodies, known
mission/escort/companion/lost bodies, nested known bounty/mission item tags, and
actively assigned native corpse jobs protected. Native LOS removes its record,
so hook Corpses.noteDeath captures eligible NPC identities at verified
registered interior before removal (native hook still called; bounded 256 saved
receipts). Known native NPC corpse IDs with missing records require this
receipt; old unknown tagged NPC corpses may remain, as may arbitrary or
unsupported corpse metadata. Plain untagged non-player corpses with known
inventory eligible even if full. No automatic loose floor item removal or
storage edits. Uses native removeCorpse(body,false) and verifies disappearance.
Native removal/Java corpse identity APIs and live cleanup need gameplay check.
Existing empty-corpse manual debug and read-only door export retained. No
simulated/animated workers now; later HUB Resident Life & Maintenance phase
combines sleeping quarters, schedules, sanitation, facility upkeep, guard duty
rotations and leisure. Test first with backup: ordinary corpse loot
intentionally lost inside the facilities.
```

```
Agreed architecture: native LOS personal trust and household/faction standing
ONLY for social relationship scores. PDA Trader Reputation retained exclusively
for PDA traders/commercial progression and their branch gates. Retire
independent LOSPDA Personal Rapport and Morgan Dispatch reputation after audited
safe migration; preserve histories/achievements, no other progression score;
migrate old unlock gates including Operation Second Dawn Morgan rep >=30 to
appropriate native Fitzgerald standing, preserve completed unlocks. Internal LMF
after regression includes Morgan Dispatch and settlement/infrastructure,
ordinary SOS, trader stories, shared lifecycle/handovers/objectives/reward
transactions/mission balancing, existing-save preservation and native supply
credit through native trade; native LOS retains native mission ownership.
Device-independent execution and interface policies: physical Morgan/HUB
contracts need no PDA, PDA civilian network, separate future SHD Watch/ISAC
interfaces. Floating HUD 2.0 and Journal/physical UI overhaul after internal
framework; relationship display consolidation and score migration during
framework/UI phases. PDA Communications 2.0 after UI. HUB Resident Life &
Maintenance groups sleeping quarters/schedules/cleaning/maintenance. Remaining
HUB expansion and Legacy Technology before primary completion. Public LMF
API/SDK and external mission pack support deferred until primary development;
Operation Second Dawn later independent watch. No unrelated gameplay features or
public API in this patch.
```

```
Offline: 18 unchanged previous regression harnesses (545 assertions), 26 new
native combat/standing assertions (actual native LOS_BulletHit, Relations,
Standing with mocked game objects), 27 sanitation and flag-retirement
assertions, 11 retained debug assertions from previous combined harness (21
harnesses, 609 assertion executions). The original 19.1.3 pilot harness and logs
remain archived; its mutator expectation intentionally obsolete. 141 runtime Lua
syntax parsed in Lua5.4; static internal requires checked. No game-engine launch
or Kahlua verification. Prior integration passes retained, not repeated live.
Focused retest only. Source: exact supplied native LOS 1.2.5 update archive,
LOS_Die, LOS_Bodies, LOS_BulletHit, LOS_Relations, LOS_Standing, LOS_Factions,
LOS_Corpses;
```

```
https://projectzomboid.com/modding/zombie/iso/objects/IsoDeadBody.html documents
corpse identity API, not exact live B42.22.2 behavior.
```

```
DEV.19.1.5 â Fitzgerald security response and corpse sanitation V2 (PRIVATE
CANDIDATE)
```

```
19.1.4 live evidence: console(20261201-211650).zip,
LastOnesStanding_dev(20261201-211703).zip. 978 logged protected native bullet
calls in console, two office sanitation passes removed=0 protected=1, no SEVERE
Lua-file compilation error. User reports bodies still remain even after
emptying, and requests guards enforce peace against deliberate attacks;
screenshot shows Morgan native standing -100, alive. Resident protection and
numeric native relationship penalty corrections carried forward. Exact corpse
rejection reason not present in old log; do not claim it was known. User
accepted security/cooldown design and reviewed cleanup policy.
Security: shared LOSPDA_HubSecurity uses actual single-player character ModData
(LOSPDAHubSecurity), not a reputation score. Native LOS_Relations.playerHurt
calls native LOS_Standing.onHit(rec,accident) after its local accident
classification, and our observer runs before original onHit, with original
trust/standing/memory and cooldown policy intact. Only deliberate native-
classified hit against a living non-party survivor with loaded body and
player/victim both inside registered HUB triggers alert. No attack just for
firing, no synthetic penalty, native accident warning unchanged. Native raider
and companion hit paths which do not invoke Standing.onHit not included; no
broad hostile-faction wars, no NPC-vs-NPC security incident engine. Current
local player only; not multiplayer. Four office guards + two assigned district
guards (registered identity, living, loaded, within 45 tiles and both within
HUB), not all residents, may use native LOS hostile query, perception, target
filter, weapon/resolveHit and timed action path. Public truce remains for other
human pairs. Native sight, weapon availability, pathing, Melee Kite friendly-
fire options and engine mechanics remain authoritative; actual lethal
retaliation not guaranteed until live test. Native watchPost no longer preempts
sensing for nearby responding guards, guard leisure prevented while authorized.
Native permanent protection and resident moveOn prevention retained; stable
overlapping BulletHit.playerShot/npcShot hooks now single-install to prevent
stacking. Native player shots reach relationship/damage path, protected
residents still intercept damage, ordinary visitors not granted invulnerability
by simulation wrapper. No native source changes, no extra timed event, no guard
spawning or full territory scan.
```

```
Alert while player remains in HUB. Leaving boundary immediately disallows guard-
versus-player execution; existing TrackLoaded refresh ends alert, starts 24 in-
game hour cooldown. Returning early permits renewed local guard response;
expired cooldown restores peaceful access without resetting trust/standing. A
fresh attack can open new incident. Existing native guard movement and post-
return remain authoritative; no forced path, scripted shots, teleport, lethal
damage formula or guaranteed physical expulsion. Native LOS may make its own
safety decisions. Dispatch M.Access, physical premium counters, canteen and
goods buyer entry/transaction checks and native staff Trade.deal gate during
restriction; underlying histories, storage, missions, jobs and infrastructure
unchanged. Native barter entries/UI may remain visible but blocked at action
boundary. Not all independent native/PDA services, already queued trades or
civilian forced retreat implemented; no blanket remote PDA restriction. Actual
combat and service availability require live check. Security is distinct from
native trust/standing; no new reputation score and no Rapport/Morgan migration
in this candidate.
```

```
Corpse V2: retain original seven loaded registered facility interiors, 64 tiles
per 1s, 60s revisit, no new scheduler. Add reason code per rejected tile
(bounded log cache) and native player/companion death-location protection
matching native LOS_Corpses ownDead radius/time; positive isZombie permits
ordinary zombie cleanup if isPlayer unavailable, explicit player flag remains
protected automatically unless verified native NPC identity. Ordinary untagged
non-player body or verified LOS native death receipt allowed, including loot.
Old ambiguous tagged IDs remain auto-protected. Capture exact transient
inventory reference from eligible native death before Records.remove; match
exact Java inventory identity + same tile, 32 bounded 60-second entries; no
positional guess or saved object refs. This may not match if engine copies
inventory; reasons printed and manual option remains. Missing current square
```

```
fallback only already loaded grid square. All known player/companion death
markers, mission/bounty/escort records and nested known item evidence, unknown
metadata, animals, fake-dead, native reserved bodies, foreign ownership remain
protected. New debug Reviewed corpse disposal requires explicit confirmation
that one selected body is NOT player/companion/mission, same floor within four
tiles and exactly one corpse, permits old missing receipt or untagged player-
type native body only on user's identification; known personal death location,
live/mission record, known evidence, unknown tags still block. Ordinary loot
permanently discarded; operator must identify ambiguous body correctly (cannot
verify player vs NPC if no native receipt/marker). Legacy empty-body debug
remains and checks new policy when service is loaded. No automatic deletion of
unknown player-type corpse, no loose floor items/storage changes, no door
reconstruction. Native IsoDeadBody.isZombie/isPlayer signatures documented at
https://projectzomboid.com/modding/zombie/iso/objects/IsoDeadBody.html; precise
Java binding and actual corpse inventory reference behavior unverified. Ongoing
animated sanitation, repairs, sleeping quarters, schedules grouped under HUB
Resident Life & Maintenance. Failed visited flag stays retired.
```

```
Roadmap: finish focused 19.1.5 then internal LMF including native trade credit,
shared device-independent mission definitions and rewards, Morgan/HUB physical
interactions; native LOS trust/standing plus PDA reputation only for PDA
traders, retire old scores safely; HUD2/Journal and physical UI, remote civilian
communication, resident life/maintenance, remaining HUB and Legacy Technology.
Public framework/SDK and SHD watch later. No broad refactor, balancing or
interface migration in this build.
```

```
Offline: 21 previous harnesses rerun (609 assertion executions), 31 focused
security assertions and 43 expanded sanitation V2 assertions (includes original
sanitation checks); total 683 assertion executions including overlap. Actual
native LOS Standing/Relations/BulletHit note with mocked game objects; mocked
native combat execution in focused security harness. Actual native pathing,
Kahlua/Java combat, external Melee Kite and corpse removal unverified. All old
tests retained; no full live game launch.
```

```
DEV.19.1.5.1 â MEDIC SECURITY / NATIVE CORPSE TRAIT FLAG HOTFIX
Live 19.1.5: user reported security 6/6, sanitation 3/5 (automatic office and
trader disposal failed), overall 9/11. Security and prior identity/standing
protections accepted by user. console(20261201-214924).zip, console.txt:
deliberate attack f3218; 9 player full-health recovery events f3876..4524 before
incident ends f4860, expiry f5130; second incident f5974, 3 later player heal
events f7428/f8400/f9036. Total 12 player heal events and one NPC heal event
f5976. No SEVERE: Error found compilation entries. First office corpse removal
succeeded f3481; f6421 rejects corpse at 13778,6686,1
reason=unknown_native_body_tag:LOS_TraitsSet player=false zombie=false. Later
manual cleanup diagnostics f6736/f7397/f7868 show removed=0 retained=1 (these
are legacy manual cleanup log entries, not evidence of a successful reviewed
disposal); f7081 office removed=0 protected=1. No independent evidence of all
trader cleanup attempts in this console. User confirms remaining bodies. Native
LOS_Background.lua sets LOS_TraitsSet=true on trait initialization. Exact flag
is harmless, not a substitute for identity verification.
Changes: existing HubMedic uses HubSecurity.Restricted for local player
admission, health primitive, treatment and visual response, and interrupts
active visual player response using existing return path. Denied observations
discard stale injury windows; after restriction expires a fresh observation may
treat wounded player. NPC treatment not globally disabled. Same active/cooldown
policy and boundaries as security, no new reputation or wanted score, no new
events. CorpseSanitation accepts only boolean true LOS_TraitsSet in already-
validated native identity branch. Unknown tags, absent death receipt, protected
ownDead locations, player/companion/mission/bounty evidence, reserved/fake
dead/animal corpses and unsafe inventory still protected. No blanket tag
deletion or removal of loose items. Ordinary corpse loot permanently discarded
as agreed. Manual reviewed disposal remains available; no other rules relaxed.
This is a targeted correction, not proof that all old ambiguous bodies can now
be removed. Missing doors and animated sanitation deferred. Previous visited-
flag experiment remains disabled.
```

```
Verification: all 23 prior harnesses freshly rerun successfully, 683 assertion
executions including overlaps. New medic harness 11 checks and expanded
sanitation harness 50 checks (43 prior checks plus 7 additional executions),
total 744 assertion executions over 25 harnesses. Both new harnesses fail at
intended regression checks against original 19.1.5 ZIP. Actual Java corpse
metadata/identity and Kahlua execution require live retest. No native source
modifications. Next: focused medic and corpse retest only, then LMF audit.
Existing roadmap remains, native LOS trust/standing and PDA trader reputation
only, device-independent mission framework including Morgan Dispatch, physical
interfaces and future SHD Watch, resident life/maintenance with sleeping
quarters and schedules, public SDK after primary development.
```

```
DEV.19.1.5.2 â NATIVE CORPSE METADATA AUDIT
```

```
Live 19.1.5.1: 4/6 user checks passed; medic admission, security denial and
recovery after cooldown accepted; automatic office and trader cleanup still
failed; player/exterior corpses protected. Additional new-character-after-death
test reports no inherited negative reputation. console(20261201-220648).zip
shows LOS_TraitsAt rejected at 13778,6686,1 frames 1021,3001,4561. At frame 4176
medic withdrew from player and suspended admission, frame 4284 returned to
standby. Frame 4020 verified full-health treatment after earlier cooldown
expired at 3510. Frame 7441 two corpses rejected at 13778,6686,1 and
13778,6687,1 due native_player_or_companion_death_location; the native spatial
protection may also retain nearby ordinary bodies. No claim that old bodies in
these protected locations can be removed. No separate trader removal proof in
supplied log; user reports failure.
```

```
Audited core metadata: LOS_Background.lua captureTraits sets LOS_TraitsAt
numeric timestamp; LOS_TraitsSet=true initialization; LOS_Brain.lua,
LOS_Gear.lua, LOS_Looks.lua, LOS_Share.lua store LOS_Holstered item ID;
LOS_Ways.lua stores LOSWatch={x,y,z}. Accept those fields with expected types
only after positive native death identity validation. Preserve existing identity
and ownDead location safeguards, unknown tags and
mission/bounty/companion/player protection. Reject native LOS_Letter in corpse
inventory (LOS_Board.lua uses this to identify native job letters). Report up to
12 unknown keys together in sorted order rather than repeatedly exposing one at
a time. No blanket LOS_ prefix allowlist. Optional third-party metadata remains
protected. No scanner frequency or area expansion; all seven interiors use same
predicate. No medic/reputation changes. Ordinary eligible loot is discarded
permanently. Missing doors and animated maintenance deferred. Preserve 19.1.5.1
rollback and prior accepted systems; LMF next after short sanitation check.
Existing roadmap unchanged.
```

```
Verification: all 25 previous harnesses rerun plus expanded 60-assertion
sanitation harness (804 assertion executions, overlapping checks); new harness
reproduces failure on original 19.1.5.1 source. Offline Lua 5.4 with mocked game
objects, not Kahlua or live Java. Actual native corpse metadata and deletion
require gameplay test. Unknown bodies and spatial overlap with protected death
locations may still need manual review; manual disposal cannot bypass known
protected locations.
```

```
DEV.19.1.6 â COMPATIBILITY CLOSURE / AUTOMATIC CORPSE SANITATION RETIRED
User accepted 19.1.5.1 medic, guard security, persistent native Trust/Standing,
new-character reputation reset, and resident protection. Live 19.1.5.2
sanitation retest: 2/4 (automatic ordinary NPC body removal failed in office and
traders; player bodies protected; exterior protection corrected by user as
passed). console(20261201-222224).zip: 13778,6686,1 rejected by
native_player_or_companion_death_location; 13773,6685,1 rejected by
unknown_native_body_tag:FancyHands,LOS_PlayerSeen,lospdaCompatGranted. Do not
expand allowlist or retry automatic deletion. User approved deferral and asked
to remove automatic code only, no clean-house refactor, no additional gameplay
retest required by user.
```

```
19.1.6 removes the automatic scan, tick/reset paths, transient native inventory
matching and Corpses.noteDeath wrapper. The old complete module is archived
byte-identically under Development/Dev19_1_6_Retired_Automatic_Sanitation.
```

```
Existing save receipt data is left untouched and read-only for manual policy.
Both manual debug cleanup commands and door export remain available, with the
same explicit review/identity/mission protections; automatic exact native
inventory receipt matching is no longer available. Known player/companion death
locations and unknown body metadata may still block manual cleanup. Native LOS
ordinary corpse handling remains unmodified. No new event, no changes to
security, permanent resident protection, medical service, mission safeguards,
facility trash/glass/blood cleanup, trader behavior or native mods. This does
not restore previously removed bodies or inventory. Retain 19.1.5.2 ZIP as
rollback. Accepted systems retain prior live evidence; 19.1.6 itself is offline-
verified only, not a new live acceptance claim. No repeat test requested.
NEXT: Internal Mission Framework (LMF), incremental
audit/lifecycle/registry/configuration, shared objective and transaction
services, tracking/action API, save compatibility. Include ordinary survivor and
trader missions, Morgan Dispatch, Rebuilding Civilization, and adjacent
settlement employment/logistics safeguards; preserve native LOS mission
ownership, address native supply-request trading credit, support physical
NPC/board interactions without PDA, device-independent mission execution and
future independent SHD Watch. Native LOS Trust/Standing authoritative, PDA
Trader Reputation only for PDA traders; retire independent Rapport/Morgan score
safely after dependency audit; preserve job history. No public API/SDK until
primary development complete. UI redesign (Floating HUD 2.0, Journal, physical
HUB, relationship consolidation), PDA Communications 2.0, HUB Resident Life &
Maintenance (sleeping quarters, schedules, native physical corpse
collection/disposal, housekeeping, guard rotations), remaining HUB expansion,
Legacy Technology, primary completion, public LMF/SDK, Operation Second Dawn.
Missing doors and deeper randomized-building suppression deferred. Private
release arrangements unchanged. No additional runtime changes in this build.
```

```
LMF.1a candidate: shared ordinary supply / branch recipient lifecycle, migration
pause, same-household ownership, exact request credit guards; offline
verification only. See Development/LMF_1a_Lifecycle/IMPLEMENTATION.txt and test
results. Next LMF.1b after focused testing. No other roadmap scope changed.
```

```
LMF.1a ACCEPTED â 2026-12-02. User reported 6/6 gameplay checks passed: existing
save/history, ordinary supply SOS and single rewards, migrating supply household
destination/pause/resume, missing/dead giver replacement or safe closure, non-
supply branching mission, reload without progress/reward/error regression.
Remaining mission blocker from Regression TEST A CLOSED. Supplied evidence:
console(20261202-100620)(1).zip and LOSPDA_dev(20261202-100636)(1).zip;
migration/replacement acceptance rests on the player's report. Accepted LMF.1a
ZIP is rollback, with matching save backup.
LMF.1b.1 â TRADER ESTABLISHMENT LIFECYCLE / PRIVATE TEST CANDIDATE
Baseline: accepted v1.1.0-dev.LMF.1a. This is the first focused slice of
approved LMF.1b, not its completion and not LMF.2 implementation.
New LOSPDA_TraderLifecycle.lua reads the existing TraderSites, native Records
groups and registry. RecipientLifecycle applies common named-giver establishment
checks to every registered trader including Gus and clinic/Naomi. Existing
legacy routes, named giver replacement policy, deadlines, stock, reputation,
mission objectives and rewards remain authoritative. Stable establishment key
and owner kind are lazily recorded on valid active/offered jobs. Missing
registry waits; contradictory group/identity or hostility fails safely; pending
post waits. Existing branch delivery to other registered same-site traders is
retained, but now checks actual registry identity, live record, group membership
and same floor for PDA proximity. Native trade uses same authorized recipient
check. Gus remains exact named specialist. Courier registered destination
membership is checked. Site escort destination pins native group ID once known
and rejects remapping; strict arrival and temporary escort release validation
checks the registered native group and living registered trader before transfer.
Original peace/sanitization resolution is deliberately unchanged. Completed site
recruitment records native membership provenance without creating new shop,
fixed post or parallel household. District migration protection recognizes
```

```
proven ordinary site recruits (including legacy trusted-resident tags with exact
membership) while requiring a genuine fixed resident in the group; the native
whole-group moveOn hook refuses relocation through such a recruit. Unrelated
members do not qualify. No new per-tick events or global scans. Existing native
group creation still belongs to GroupTransfers and district maintenance.
Existing branch reward/transfer execution remains legacy; crash-atomic
transactions and general owner-kind transfers remain LMF.3 work.
```

```
Limits: No new rescue content, campaign routes, dialogue registry, separate
residence mapping or bed/capacity reservations, staffing roles, or new UI.
Current registered native group.home remains the existing shop/site anchor. No
actual move to a separate house until locations and native housing integration
verified; no fictional home coordinates. Existing named issuer death still
closes its mission safely rather than reassigning shared clinic issuer;
alternate same-site handover is allowed when original contract remains valid.
Morgan, Rebuilding, requests/courier employment settlement adapters are still
pending. No live Kahlua/Java/gameplay available. Existing saves should be backed
up before installation. Keep accepted LMF.1a as rollback with matching save. No
native mod file changes.
```

```
LMF.1b.1 ACCEPTED â 2026-12-02 (fresh-save development baseline). User reported
TEST BâG PASS (6/6 executed), TEST A existing-save migration SKIPPED due to
accidentally deleted trader story mail on previous save. No claim of older-save
migration acceptance; retain that check for next opportunity and final
regression. User reports all six establishments, branch delivery, Gus, rescue
transfer, unload/reload, SOS and Morgan Dispatch worked. Supplied logs:
console(20261202-115337).zip and LastOnesStanding_dev(20261202-115347).zip;
previous review identified successful Naomi recruitment and persistent NPC ID
1058, Gus procurement, survivor branch and Morgan clearance reward evidence.
Existing-save migration and orphaned offers remain outstanding. Accepted
LMF.1b.1 ZIP is rollback with matching save.
```

```
APPROVED MISSION OFFER SAFEGUARDS â 2026-12-02 (design only, NOT implemented in
this build)
```

```
Important persistent branching story offers cannot become inaccessible because a
PDA message was deleted. LMF.2: stable offer identity, saved briefing/narrative,
recover existing orphaned offers without duplicating targets, requirements,
rewards or chapters. LMF.4: same authoritative accept/decline and Request
Briefing via authorized interfaces. Presentation: auto-protect pending important
story offers including Delete All, release protection after response when
narrative is archived; preserve permanent Journal history. Do not force player
to use mail to accept a mission. Existing long-term save should be retained for
recovery testing.
```

```
Separate policies by mission identity, not sender: SURVIVOR_SOS temporary needs-
based; SURVIVOR_ERRAND repeatable cooldown; SURVIVOR_BRANCHING and
TRADER_BRANCHING persistent campaigns; TRADER_ERRAND repeatable commerce;
HUB_DISPATCH settlement contract; INFRASTRUCTURE_STORY persistent world
progression; PLAYER_REQUEST procurement; NPC_EMPLOYMENT autonomous assignment.
Names are proposed registry families, not new runtime constants. SOS mail NOT
automatically protected; recovery only while request genuinely current and
eligible. Expired, obsolete, fulfilled or declined SOS cannot be resurrected or
extend deadlines. Asking What do you need? checks actual current
needs/eligibility and cooldown; valid existing requests may resume, otherwise
generate a fresh eligible need or reply no need. Accepted SOS normal
completion/failure rules unchanged; historical records never become active
offers. Test deleted important offer recovery, no duplicate encounters/rewards,
ordinary and trader repeatable expiration, cooldown, and NPC no-longer-needs-
old-SOS separately. No code changes to mail or SOS in LMF.1b.2.
```

```
Existing-save migration, Naomi intermittent bed assignment, external PDA
formatting and equipment compatibility observations, and actual Kahlua/Java
testing remain outstanding. No separate residential coordinates or capacity
implemented.
```

```
LMF.1b.2 ACCEPTED â 2026-12-02. User reported TEST AâE and G PASS (6/6
executed); TEST F unavailable storage SKIPPED, requested console review.
LMF.1b.1 -> LMF.1b.2 existing-save migration passed. Direct LMF.1a -> LMF.1b.1
migration still unverified. Evidence supplied: console(20261202-130830).zip and
LastOnesStanding_dev(20261202-130820).zip. Previous review found ordinary
medical Dispatch, high-risk clearance and vehicle contracts, electricity and
water operations, construction registration, native survivor and trader
persistence; no attributable new LOSPDA exception reported. No failed gameplay
checks. TEST F: construction storage readiness changed from zero to registered,
but no verified rejected cargo-delivery attempt; keep test outstanding. Offline
LMF.1b.2 mocked unavailable/restored storage check passed. LMF.1b.2 is accepted
rollback baseline with matching save backup.
```

```
Observations: consecutive errand:19 offer logs for different household SOS
events (not proof of duplicate saved records): investigate in LMF.2a. NPC 94
construction shipment: accepted at f:36373 deadline 80.61768341064453, parked
f:37530 cargo due 76.92230529785157, f:38790 FIELD SIMULATION DEFER ...
construction gathering, f:38880 expired. Source shows six-item batches and field
updates every 90 ticks; pressure gates new admissions, not established field
jobs. Exact cause of timing in game not established. LMF.1b.3 addresses bounded
batch progress grace; live reproduction remains pending.
```

```
LMF.1b.3 candidate â See LMF_1b_3_Logistics_Residential/IMPLEMENTATION.txt and
VERIFICATION.txt; offline-only candidate, live testing pending. Unavailable-
storage actual Dispatch test, older migration, orphaned mail, errand ID
investigation, partial transaction recovery and actual residential surveys
remain outstanding. Batch grace is bounded and may still expire after long
jumps. Housing registration internal only; no actual capacity enforcement on
current campaigns. New master registers are authoritative for outstanding
tracking.
```

