```
Same native LOS, Survivor PDA and LOS Melee Kite dependencies supplied with
.6a/1d. Unchanged source mods. Native LOS_Cars.capture invoked for snapshots; no
insertion into LOS.Records.data().cars. Existing ModData and mod ID preserved.
Backup before updating; rollback restores pre-update save, not a save after
vehicle removal. Test existing and fresh contract where practical.
```

```
Refactor.3: no dependency changes. Do not install latest LOS yet. No Melee Kite
or RVHooks patch included; optional RV Interior compatibility untouched. Same
mod ID and existing saves; backup before update.
```

```
19.0a supersedes dependency freeze for candidate only: use supplied LOS 1.2.5
(Core.VERSION, not mod.info), unchanged PDA/Melee Kite. Install fresh folders,
backup original save. No new mandatory dependency; Smooth Moves/ZombieBuddy off,
ordinary start only. Refactor.3 and old LOS 1.1 remain rollback with original
backed-up save, NOT upgraded save. See audit for API changes.
```

```
19.0a.1 requires native LOS 1.2.5; no native edits, no Java dependencies. New
Homes.due/Ways.staysInTown and Meet guards; public native board footprint
exclusion and non-destructive cleanup. Keep safe backup of dev19.0a test save.
```

```
19.0b native API uses Relations.homeOf, Memory.note/has and
Standing.add/groupDeed, native Trust.pendingAt, Converse.reply/answer/fallback
and TalkBetween.partnerOf. Native sleep watch and fatigue remain authoritative.
No extra event/scan. Test with same LOS 1.2.5 and dependencies, use copied
19.0a.1 save. No compatibility claim for optional Smooth Moves or Melee Kite
update.
```

```
19.0c targets native LOS 1.2.5 Board/BoardWall/Stock/Standing/Trade APIs. Hooks
use actual collector, no new scheduler; native jobs own native Task List and
rewards. Existing native request and accepted jobs not commandeered. Source mods
and optional modules unchanged. Same mod ID/save keys; save copy recommended,
especially before crate/vehicle handovers. Native board crate APIs and UI layout
require live verification.
```

```
19.0c.1 wraps existing Bd.update cadence, uses saved memberRecs and moving/home
fields. No new event or global NPC scan; saved job iteration every 2s. Native
board and task ownership remain native. Lua source audit and old findings
preserved.
```

```
19.0c.2: native LOS 1.2.5 unchanged; stock materialization/reconciliation
unchanged. Melee Kite and other mods untouched.
```

```
19.0d: preserve native LOS 1.2.5 radio transport, range, group state, and
diplomacy. Existing local Chat wrapper now avoids unanswered out-of-native-talk-
range bystander memory. No PDA emulation of radio hardware, group diplomacy,
orders or distress calls. No native or optional dependency modifications. Future
shared inbox/actions require native matter ID, verified contact and
reachability, and single native transaction. See audit.
```

```
DEV.19.0e.1 — World Initialization & Fitzgerald Reservation (private candidate)
19.0d accepted by user: 5/5 radio coexistence live checks. Accepted rollback
baseline. User approved three-stage world compatibility, and expanded
reservation from service premises to the entire originally drafted red square
(inclusive 13568..14079, 6545..6911; 512 x 367 tiles). Preserve access for
guests, player and native scenario actors. Prospective land selection only;
existing homes and pending moves are logged, not evicted or deleted. No
world/chunk load, native source modification, extra scheduled event or perpetual
population scan. Scope is the established Camp Fitzgerald map coordinates.
```

```
One new server boundary module WorldInit uses actual native final
TenYears.afterStarts return to open resident creation and employment admission.
Hooks private Population home selection via scoped native RV exclusion
(seed/update/farHome), public homeOf (streamed populations/compound selection),
normal Factions relocation building list filter, Camps and Homes.famous results,
historical fixed compound site filter. Error scopes restore state. A single
local meta-grid query during seed caches boundary crossing building
anchors/ground room centers, plus an audit of existing native claims at final
callback. Normal RV detection outside scopes and non-placement world queries
unchanged; public access/board protection remains limited to original policies.
Native scenario-authored explicit placements, existing pending migrations, and
debug/custom direct record writes are not forcibly relocated. Native faction
formation at an existing home not blocked. Existing reserved-area claims require
manual review; old boards outside the established public footprints remain
usable. Native camps may defer if their selected candidate is inside. No forced
cleanup/refactor.
```

```
Life Stages safety: numeric age below 18 or CHILD/TEEN and living group members
of such families excluded from custom independent HUB visitor routing/admission,
work selection and employment. Ordinary native visitation/family behavior and
guest access remain native. Existing jobs, special scenario actors and actual
family/canteen behavior need live testing. Historical resident age adjustment
and utility semantics deliberately deferred to e.2; utility mail startup gate
only. No retroactive historical awards or automatic narrative changes
implemented.
```

```
19.0e.2 uses native historical context, does not modify native clock,
population, sandbox or utility state; facility preparation single-player only,
limited to established original service plots, no generic object deletion. No
additional dependencies.
```

```
19.0e.3 does not change native item grants, world clocks, population, facilities
or paid mission ownership. Native opener exact scoped LOS 1.2.5 capture; restore
constructor on error. Shared safe gate requires loaded engine APIs. New tutorial
independent state; native MailServer broadcast format without sender ID, never
conjures Morgan. Native source not distributed or changed.
```

```
DEV.19.0e.3.1 — Introduction client/server load-order hotfix (private test)
Input: user reports Test A passed, Test B error; console(20261130-202641).zip.
Two load-time require failures for server-only LOSPDA_WorldInit from client
LOSPDA_IntroUI, and 37 Tick exceptions (Ready of non-table: null, IntroUI:81,
Client:353). Fresh session logs deferred native Starts opener and successful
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
DEV.19.0e.3.2 — Safe Dialogue engine method compatibility hotfix (private test)
```

```
Input: console(20261130-203612).zip. User reports startup errors remain after
19.0e.3.1. Actual log: native Starts opener deferred, native startup completed,
existing claims=0. Previous Ready-of-null stack absent. New call stack
SafeDialogue.lua:5 / Raw:21 / Check:49 / Acquire:56 / IntroUI:53 / Tick:81 /
Client:353. 42 distinct "Tried to call nil" messages and 42 top-level expected 1
argument, got 0 Java errors (the latter text is repeated in caused-by lines).
These were caught by pcall but Kahlua logs them. Prior mocks silently tolerated
optional nil calls and did not simulate Java arity. Separate native Survivor PDA
translation errors remain unchanged.
```

```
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
DEV.19.0e.3.3 — Morgan Service Chair Recall (private polish candidate)
Accepted rollback: 19.0e.3.2 introduction campaign. Live report: 12/12 required
introduction checks, 4/4 short startup checks, optional configuration coverage
skipped. Console archive console(20261130-212114).zip contains four startup
sessions, three completed introductions and pinned broadcasts, three completed
orientations, two dialogue suspensions, one deferred native Starts opener. 80
Survivor PDA translation-format exceptions (72 UnknownFormatConversion, 8
IllegalFormatConversion) at PRPGE_PDALang.lua:115 / MainOptions, four engine
TileDepthTextureAssignments index exceptions; no attributable LOSPDA Lua
exception in supplied stack traces. These external issues occur across normal
and scenario sessions, not evidence of a partner-specific bug. Historical native
log LastOnesStanding_dev(20261130-212210).zip latest TENYEARS 421 aged, 191
historical deaths, 77 abandoned homes, 26 groups formed. Resolved
```

```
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
talk/trade/danger/needs. Restore post, request exact tile centre with 0.49-tile
reach via native Seats.find and Seats.sit, require native chair; native stand-up
```

```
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
DEV.19.0e.3.4 — Authoritative Morgan Chair + Early Utility Broadcast (private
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
```

# `until tests pass.` 

```
DEV.19.1 — Final native LOS 1.2.5 compatibility regression candidate (private)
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
```

```
DEV19_1_CONTROLLED_TESTS.txt; TEST A normal no scenario; TEST B Ten Years Later
+ requested vanilla six-month modifier (skip trader branches); same FF2 and 20–
30 real minutes split loaded/offscreen/return. Save/reload; separate logs. Keep
accepted 19.0e.3.4 rollback until both tests accepted. No new gameplay phase
until regression completed.
```

```
Previous files retained: 950; historical byte-identical: 360; 136 runtime Lua
parsed; 478 literal internal requires resolved; 16 harnesses / 471 assertion
executions (25 new; 446 previous, overlap). Changed existing Lua:
['42/media/lua/client/LOSPDA/Debug/LOSPDA_DebugStanding.lua',
'42/media/lua/shared/LOSPDA/Core/LOSPDA_Bridge.lua']; new Lua:
['42/media/lua/client/LOSPDA/Debug/LOSPDA_Regression.lua']. No new runtime
event, native source included/modified, or gameplay modification. Actual game
execution pending.
```

```
DEV.19.1.1 — Recipient lifecycle, researcher residency, regression compiler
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
```

```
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
DEV.19.1.2 — Periodic mission lifecycle and historical facility sanitation
(PRIVATE CANDIDATE)
```

```
Accepted rollback 19.0e.3.4. 19.1.1 controlled main gameplay: Test A user
reports 28/28; Test B 28/29 (damaged window/door check skipped). Focused 19.1.1
retest 5 marked pass (migration qualified as “might be ok”), 2 skipped; missing
NPC mission still reported broken. Naomi permanent residency, diagnostics,
infrastructure, both utility transitions, loaded/offscreen/return and reload
reported passed. Do not treat reported main totals as acceptance of unresolved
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
```

```
mean26.91; B 3238 median29 mean29.37, not controlled hardware benchmark. User
reports potential spare PDA after hostile kill; actual item provenance unknown.
No automatic inventory deletion, no starter grant changes. Native trade
accounting issue deliberately deferred to LMF.
```

```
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
```

```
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
Offline: 18 harnesses passed, 545 assertion executions (prior 525 +20 new;
repeated coverage not unique). New periodic lifecycle harness 51 (39 previous
+12); historical sanitation 49 (42 previous +7); reporter 26 (25 previous +1).
Each extended harness fails at intended new check on exact prior ZIP and passes
here. 137 runtime Lua syntax files, 482 literal internal requires resolved.
Native Lua standing and seat modules/PRPGE mailbox used where harnesses use
them; engine mocked, no Kahlua/live gameplay verification. Changed runtime Lua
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
DEV.19.1.3 — Facility generation protection pilot (PRIVATE CANDIDATE)
```

```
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
```

```
stage console flags for seven sites, visit all seven, inspect
```

```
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
DEV.19.1.4 — Permanent resident protection, standing and corpse sanitation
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
```

```
each bounded batch; no mutation of foreign claims. Deliberately discards
ordinary corpse inventories/loot as approved. Player, animal, fake-dead, unknown
identities, unknown metadata, tagged mission bodies, known
```

```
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
DEV.19.1.5 — Fitzgerald security response and corpse sanitation V2 (PRIVATE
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
```

```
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
```

```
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
DEV.19.1.5.1 — MEDIC SECURITY / NATIVE CORPSE TRAIT FLAG HOTFIX
Live 19.1.5: user reported security 6/6, sanitation 3/5 (automatic office and
trader disposal failed), overall 9/11. Security and prior identity/standing
protections accepted by user. console(20261201-214924).zip, console.txt:
deliberate attack f3218; 9 player full-health recovery events f3876..4524 before
incident ends f4860, expiry f5130; second incident f5974, 3 later player heal
events f7428/f8400/f9036. Total 12 player heal events and one NPC heal event
f5976. No SEVERE: Error found compilation entries. First office corpse removal
succeeded f3481; f6421 rejects corpse at 13778,6686,1
```

```
reason=unknown_native_body_tag:LOS_TraitsSet player=false zombie=false. Later
manual cleanup diagnostics f6736/f7397/f7868 show removed=0 retained=1 (these
are legacy manual cleanup log entries, not evidence of a successful reviewed
disposal); f7081 office removed=0 protected=1. No independent evidence of all
trader cleanup attempts in this console. User confirms remaining bodies. Native
LOS_Background.lua sets LOS_TraitsSet=true on trait initialization. Exact flag
is harmless, not a substitute for identity verification.
```

```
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
DEV.19.1.5.2 — NATIVE CORPSE METADATA AUDIT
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
```

```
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
DEV.19.1.6 — COMPATIBILITY CLOSURE / AUTOMATIC CORPSE SANITATION RETIRED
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
```

```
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

