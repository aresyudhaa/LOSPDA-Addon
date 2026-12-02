```
User decisions: keep Gus unique generator and physically parked workshop car;
add native door-knock hint, no generator rewrite. Ordinary SOS and non-Gus
branch cars use explicit registration and handover with key in
hand/inventory/ignition, then remove actual car and store household metadata; do
not render or simulate stored cars. No additional continuous vehicle scans.
Refactor.3 legacy cleanup after rework, then new LOS compatibility. All private
builds retain full changelog, findings, test history, roadmap changes, backlog
and design notes.
```

```
2026-11-30: leave LOS Melee Kite as-is, including RV Interior compatibility;
investigate only. User requested legacy cleanup after mission rework, then
current LOS update. Avoid deleting historical saved-state or API shims simply
because unused internally.
```

```
User accepted staged dev.19 roadmap and requested full Lua system audit, not
only headline concerns. No Smooth Moves or ZombieBuddy; no Melee Kite edits.
Keep all development history. Native-first survivor simulation, LOSPDA advanced
contracts/progression. 19.0a decisions: conservative temporary board isolation
instead of full bridge; scout uses one native willingness roll before committing
job; preserve ordinary radio dispatch and tagged speech. These are
implementation decisions for live evaluation; full board/Trust/memory work
deferred.
```

```
2026-11-30: retain native boards for unrelated ordinary homes; suppress them at
actual public HUB premises and permanent service groups. Integrate native stock-
driven SOS and physical board crate hand-ins in 19.0c. Preserve ordinary
household migration and native explicit dialogue. Do not alter third-party mods.
```

```
DEV.19.0b — Memory, Dialogue, Trust & Fitzgerald Standing / private test
candidate
```

```
Input: accepted 19.0a.1 focused gameplay (6/7 checks; trust popup issue
remaining), 30 Nov 2026 console(20261130-114137).zip and
LastOnesStanding_dev(20261130-114126).zip and 3 screenshots. 19.0a.1 public
board removal, ordinary boards, passive Meet, explicit dialogue/trade and >=7
in-game-day migration protection passed. Medical trader story remains untested.
User confirmed Melee Kite has not updated; no Melee Kite modifications. Prior
review identified red popup as personal rec.trust change, not native household
standing; hourly LOS Relations drift likely cause (not per-NPC causally traced).
No new LOSPDA exception reported in prior review. Prior median FPS 22, 778
samples, RVHooks 1203; mixed gameplay, not controlled benchmark.
```

```
- Use native trustHome for established permanent staff/traders/guards only
(office 30, district trader 20, district guard 10; new numeric baselines for
district are design choices). Preserve existing numeric native trustHome,
existing numeric actual trust, native regard and kin floor. Initialize nil trust
to 0 only for eligible registered residents to participate in native hourly
drift. No periodic reset, no new schedule; native drift can still decrease trust
above memory-adjusted target. Scope excludes temporary escorts, companions,
ordinary visitors, dead/lost/pending records. Existing public safety rules
unchanged.
```

```
- Native group deed memory: non-item branching contract and Gus workshop
completion reason uses native recognized 'did the job asked' phrase on existing
standing transaction. Existing ordinary supply delivery not re-credited.
Item/supply branch reason retained pending board ownership and dedup in 19.0c.
Verified completed rescue gives rescued target a native saved memory only if not
already present; persistent per-contract receipt; do not replay historical
contracts, do not label normal escort as rescue. No generic migration of PDA
facts, promises or all historical memory.
```

```
- Native-first personal dialogue; native pending persuasion wins over add-on
help; established SOS request phrase and explicit PDA/mission recall retained;
native generic fallback restored. Existing contact/voice/radio adapters
untouched. Native generic promises recognized by native reply first. Actual
parser/phrase coverage and live memory recall still need testing.
```

```
- Native TalkBetween owns paired ambient exchanges. Add-on retains infrequent
(15s minimum) named service NPC lines only; excludes sleeping, en route to bed,
active native partner, trade and talk hold. Suppresses own trader advertisements
23:00-06:00. Native chatter itself not globally suppressed, simultaneous native
conversation startup during an addon line still possible. Lodge bedtime now
avoids repeatedly re-sending rested (fatigue <= .05) traders to bed, nearby
danger, wake cooldown, active trade/talk; do not override native wake or combat.
Native bed animation previously observed; full uninterrupted sleep and morning
reopening unverified.
```

```
- User suggested completing Morgan missions should benefit entire HUB. Add +2
native standing per eligible registered dedicated resident household once per
newly verified Dispatch completion, premium delivery and verified infrastructure
stage. No per-member multipliers, no visitor awards, mixed/hostile/pending
groups excluded. Premium supplier gets existing supplier award rather than
duplicate +2 if eligible; new recognized group-deed reason. Existing Morgan
Dispatch progression ledger, bank, XP, PDA trader rep and Personal Rapport
unchanged. Receipt recorded before foreign call, uncertain credit logged REVIEW
and not replayed automatically. No retrospective rewards, absent/not yet
registered households receive no credit; autonomous NPC jobs not player standing
awards. Existing public negative-standing protection remains unchanged. Native
owner standing may cap at 100. No direct +2 personal trust/merchant-tier award.
- User raised merging LOSPDA relationship standing with native LOS. Proposed
future single authoritative native household standing and native individual
trust; retain PDA shop rep, historical Job Memory, and legacy scores until
gating/migration agreed. Do not blindly convert Rapport or Morgan Dispatch
ledger; separate audit of thresholds and consumers first. Not implemented.
- 19.0c native stock-driven SOS and native crate arbitration remains next after
19.0b acceptance. 19.0d radio; 19.0e initialization and native scenarios; 19.1
full regression. No Smooth Moves/ZombieBuddy, no native or third-party code
edits. Public release freeze retained.
```

```
- Offline: Lua 5.4 syntax 128/128; new 29 relationship tests using actual native
Relations/Standing/Memory functions and mocked dialogue parser; 12 social/bed
mock tests; existing 25 native19, 23 public HUB, 35 SOS vehicle, 17 legacy
cleanup rerun passed. No PZ runtime, no controlled FPS test. Native trust
baseline, mission handover, sleep, actual UI dialogue and real-world save
persistence need live verification.
```

```
User approved 19.0c following 19.0b gameplay pass. Agreed native shortages and
crate delivery; implement native-owned vs PDA-owned contract boundary, one item
one credit. Initial four categories and 2–40 caps/65–45% preference are
implementation balancing decisions; keep all other native board tasks. Restore 5
–8s ambient chatter, visitors, fair selection, no interruption of active native
conversations. Maintain permanent history and all earlier plans. Relationship
score consolidation and HUB sleeping quarters not part of this build.
```

```
User requests next test to see if ammo disappearance repeats; retain same stock
fields/transfer logic. Ordinary migrating households stay native; retarget PDA
supplies, close unreachable native accepted tasks using native gone state.
Native contributions separate from written tasks; no duplicate reward.
Native/third-party mods untouched.
```

```
19.0c.2: strict household identity; no cross-household credit. Native
contribution display is an archive, not a reward system. No speculative
ammunition stock replenishment.
```

```
DEV.19.0d — Radio Coexistence (private candidate)
```

```
19.0c.2 accepted by user: 5/5 executed checklist passes. Logs console(20261130-
165431).zip and LOSPDA_dev(20261130-165420).zip. Olivares g477:298 native crate
PDA increments 1/3, 2/3, 3/3; $62 and 102 XP exactly once in latest console;
native contribution j23 g497 and j26 g477 snapshots. Native j26 completed with 1
materials reward in native log. User verifies contribution reload persistence.
```

```
No new LOSPDA exception or transfer REVIEW line identified. Native ammo reserve
drops after marked physical items disappear; user accepts as household stock
withdrawal behavior, exact removal actor not independently verified. No stock
accounting changes. Naomi medical storyline, all-dead recipient cancellation and
prior loose-round transfer warnings remain separate pending tests.
Radio source review: LOS_Radio, LOS_RadioTalk, LOS_RadioDesk, LOS_Hail,
LOS_Yours, LOS_Visits, LOS_Chat, LOS_RadioWindow. Previous native log has
Vultures tribute refusal (1796055763497), routed through native Yours and
RadioDesk; not a PDA message. Preserve native frequency, working two-way
hardware, range, hostile taunts, false distress, diplomacy, native orders and
trade visits. Do not mirror broadcast messages into PDA, expose hidden false
distress identity, or invoke native diplomacy via free-text PDA replies.
Optional future addressed-contact correspondence proposal; one native matter ID,
same ownership and reachability rules, explicit response, one settlement, read-
only history first. Not implemented. No new scheduler or native radio hook.
One runtime behavior change in LOSPDA_Client.lua: face memory records a captured
reply or speech within normal native TALK_RANGE+2 (6 tiles in LOS 1.2.5), not an
unanswered exchange with a distant bystander selected by the broader 12-tile PDA
face radius. Explicit PDA contact/supply phrases and named-away native
forwarding unchanged. This only reduces spurious memory attribution; does not
prove exact recipient for every local conversation. Version updated in mod.info
and Bridge. No mission/stock/trade/reward changes.
Offline: all 128 runtime Lua files parsed using liblua5.4; 18 new radio
assertions (actual RadioDesk and RadioTalk, actual add-on chat wrapper, mocked
Hail/Chat/engine/Yours/Radio transport) + 203 existing assertions rerun = 221.
Tests do not exercise full native diplomacy consequences, RF/Java UI or actual
play. Historical files preserved, previous documentation snapshot retained. See
Development/DEV19_0D_LIVE_TEST.txt and
LOS_1_2_5_Audit/RADIO_COEXISTENCE_19_0D.txt.
```

```
User-approved UI Redesign Stage 1 after dev19.1: Floating HUD 2.0 manual/auto-
hover/pinned in Mod Options, aim suppression, opening/closing delay, contextual
quick actions via existing validated mission handlers
(recipient/range/item/key/escort identity, no duplicate rewards), persistent
preferences, irreversible transfer confirmation and disabled reasons. Stage 2
Journal/Dispatch/relationship consolidation deferred. No HUD redesign
implemented now. Next 19.0e all native starts/world init/utilities after focused
radio verification; 19.1 integration regression. Melee Kite, Smooth Moves and
ZombieBuddy untouched. Public release freeze retained.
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
```

```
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
DEV.19.0e.2 — Historical World & Facility Preparation (private candidate)
Accepted rollback: 19.0e.1, user 13/13. Historical context separated from actual
game clock and sandbox state. New shared Historical module uses native
tenYears()/daysBefore() with sandbox fallback, floor whole historical years. At
creation assign adult base ages (Morgan 42, Ruth 38, Walter 40, Sienna 30,
guards 28, traders 35; future Naomi 30), capped 75; ten-year additions are 10.
Historical existing living custom residents lacking age can backfill once
through known registries, numeric ages never changed. No ordinary existing nil-
age migration, no ordinary mission actor changes, no historical native
skill/death replay, no forced trait, call native Ages.born if supported. Receipt
prevents re-aging; native age progression remains authoritative. Naomi new named
rescue only; existing unlocked Naomi preserved. No body spawning or extra scan.
Historical utility negative water modifier treated offline only in native Ten
Years Later context (native scenario explicitly sets -1); ordinary negative
remains indefinite. Positive day uses native getWorldAgeDaysSinceBegin (same as
native News) with getNightsSurvived fallback; day 0 works; unknown unavailable.
Power remains actual isHydroPowerOn municipal flag, not local generator state.
Preserve existing unlocks, stages, prologue pins and reward receipts; no new
water/power or auto-completion. No changes to sandbox, calendar, elapsed
mission/employment clocks. Existing campaign notification logic retained,
historical wording deferred to e.3.
```

```
New dedicated FacilityPreparation module invoked via existing office staff
cadence; only historical contexts >=30 days, native ready, loaded registered
original office footprint (Z0,1) and six registered trader plots (Z0), within 40
tiles of site anchor. 64 tile positions per batch, at least 500ms between calls;
no global square scan, force load or extra event. One tile halo only for native
doors/windows belonging to exact registered indoor building; no outside
blood/glass cleanup. Use native IsoWindow setters, optional health access,
verify smashed/glass/destroyed flags; repair damaged surviving native IsoDoor
via supported health API only. Interior IsoBrokenGlass removal verified against
object list, removeBlood attempted; no physical inventory deletion. Generic
trash_01 sprites counted and retained, all
```

```
corpses/loot/furniture/containers/unknown tiles/vegetation/player IsoThumpable
construction retained. Missing/destroyed doors, furniture, unknown debris and
replacement of absent map objects explicitly deferred; no universal building
invulnerability. Pre-existing foreign native claims in plot block facility
preparation. Existing historical saves eligible for one initial pass (cannot
reliably distinguish old player-caused damage to existing native map
windows/doors; back up, use disposable test save). Per-tile saved receipts claim
before mutation, completed site receipt stops work; unloaded ground retries
bounded intervals, upper missing with ground loaded treated as void. On API
failure log REVIEW, do not replay claimed tile automatically. Unverified visual
sprite/health state, late engine deterioration and true Java runtime behavior
require live test. No native or third-party modifications. No changes to land
reservation. Source audit: LOS_Core.tenYears/daysBefore; LOS_ScenarioScreen
historical settings; LOS_TenYears; LOS_Records.add; LOS_Ages.born; LOS_News;
LOS_World/Aftermath/Fallen; add-on
```

```
Missions/Branches/HubEmployment/StaffWardrobe. Public API docs checked:
https://projectzomboid.com/modding/zombie/iso/objects/IsoWindow.html ;
https://projectzomboid.com/modding/zombie/iso/objects/IsoDoor.html ;
https://projectzomboid.com/modding/zombie/iso/IsoGridSquare.html . Java/Kahlua
exposure and semantics not guaranteed by JavaDocs.
Offline: 131 Lua5.4 syntax, 42 new focused actual add-on module assertions with
```

```
mock engine, 249 prior focused assertions rerun = 291; no game-runtime
validation. Test e.2 before e.3 intro campaign. No new scheduled events, native
source changes or forced chunks. Outstanding: actual all-dead recipient and
Naomi medical branching, facility visual/door/unknown rubbish verification,
translation exception in native Survivor PDA mod options, previously approved
long-range communications and HUD redesign. Keep full development archive.
```

```
DEV.19.0e.3 — Scenario Introduction & Fitzgerald Orientation (private test
candidate)
Accepted rollback 19.0e.2, user 10/10. New modules: shared Core/Introduction
(per-character tutorial state, scenario text, journal projection, narrow native
opener hook); client Core/SafeDialogue (central pending-window gate); client
HUB/Missions/IntroUI (non-modal paged introduction); server
```

```
HUB/Missions/IntroMail (pinned settlement broadcast). Uses existing client
update and startup install cadence; adds OnNewGame and OnGameStart lifecycle
callbacks, no new scheduled tick event. Native LOS and Survivor PDA files
unmodified. No item grants, NPC spawning, forced chunks, generic mission
records, payment, XP, relationship, contact or infrastructure state mutation by
tutorial. Fresh status from OnNewGame only; existing characters without intro
state untouched. Native resolved start context for
```

```
camp/hospital/police/heli/road/church, spouse home/work, National Guard; no
scenario fallback if native placement failed. Historical context uses current
Historical module (months-later and ten years); intro text frozen when first
opened. Permanent PDA mode is virtual access, no physical item claim. Immersive
mode requires carried/powered usable device, uses existing native starter
flag/settings for narrative, otherwise generic acquisition text; never changes
item grants. Historical/utility warning based on read-only Rebuilding.Utilities
at first display; does not unlock any campaign. Text English only; titles/prose
authoring decisions provisional. Skip acquisition still creates optional
tutorial; explicit Journal Dismiss Tutorial or orientation Skip ends it; no
forced visit or deadline. Replay from completed/dismissed Journal record after
closing PDA includes acquisition and orientation, no reward or new quest.
SafeDialogue gate 15 tile radius (same or adjacent floor), check loaded zombie
list including pursuit target, nearby native hostile survivors,
aiming/attacking/running/sprinting/sleeping/climbing/fire, vehicle, available
timed-action API, known PDA/map/modal/chat/trade UI. 250ms throttled while
eligible pending/open, five continuous real seconds safe, exclusive owner lock,
resets after danger/owner release/gap. Max 4096 loaded zombies/bodies; defer if
list exceeds cap or required API unavailable/errors. This is bounded loaded-
world scan, not world-wide scan; cost in crowded worlds and actual UI/Java
method exposure require gameplay verification. Does not guarantee all possible
threats or every third-party modal is recognized. Non-modal, no game pause;
automatic panels close at next safety check and keep current page. Native
scenario capture scope limited to actual LOS 1.2.5 Starts.start, Spouse.start,
Squad.start; exact current 460x190 / 460x170 non-confirmation ISModalDialog
constructor with nil target/callback, player index 0. Scoped temporary
constructor substitutes a no-op display object only for exact signature;
original scenario functions execute with unchanged arguments/returns,
constructor restored on success/error, captured text persisted on successful
return. No broad ISModalDialog patch or native scenario replacement. Unknown
version/signature, very early invocation before hook availability, and unrelated
native popups are not intercepted. Live test required. Emergency Morgan existing
planner introduction now shares gate and persists page until explicit
finish/dismissal; previously seen stays seen.
```

```
Pinned Morgan broadcast uses native PRPGE_MailServer.Data/Box/Clean/Reply
mailbox format, empty sender key and attributed display name, read-only/no reply
or fake LOS ID. This is necessary because the actual Morgan record is created
only when player approaches office. No spawn or remote simulation; native
body/identity needed only to start actual orientation within 2 tiles on same
floor. Native pin respects Delete All; player can manually unpin/delete, no
resend. Saved receipt plus tag dedup; inbox retention keeps pinned/active
offers/locked gifts. Mail-disabled setting respected (no broadcast; optional
Journal quest still accessible). Fixed office destination 13782,6686,Z1. Journal
```

```
projects separate saved tutorial as Accepted/History and existing HUD
rangefinder; no modifications to normal mission ownership or rewards. Generic
intro text in mail instructs player where to find Journal. Auto-activation after
acquisition (optional dismiss), not manual mail accept. No new map marker or HUD
action interface. Existing legacy saves receive no forced onboarding; replay
available for characters with tutorial history. No new portraits/assets;
existing panel-style dark text UI. No new per-world timer or aging behavior.
Existing power/water prologue untouched.
```

```
Offline verified 135 Lua 5.4 syntax, 67 focused intro/state/gate/UI/controller
assertions with mocked engine and transport, 8 additional using actual supplied
Survivor PDA MailServer (Delete All, pin, no contact), ten previous harnesses
291 assertions rerun, total 366. Original radio harness run with only new intro
UI stub (separate focused tests); original harness untouched. Native modal hook
mock mirrors exact audited call signature, not a full native scenario start
simulation. Actual Kahlua/Java UI layout, timing during real danger, native
event ordering, save serialization, native modal capture and performance remain
live requirements. No claim of game runtime verification.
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
```

```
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
```

```
https://projectzomboid.com/modding/zombie/characters/IsoPlayer.html (player
attack predicates); supplied native LOS LOS_Orders/Formation uses
running/sprinting, LOS_Engage/LOS_Beds use getCurrentActionContextStateName(),
LOS_Brain uses current climbing state. Optional absent methods are skipped, not
deliberately invoked. IntroUI optional UI-method helper receives the same
```

```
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
DEV.19.0e.3.4 — Authoritative Morgan Chair + Early Utility Broadcast (private
test candidate)
19.0e.3.3 focused live test: 0/4 passed (user report), not accepted. Accepted
introduction rollback remains 19.0e.3.2. Logs console(20261130-215231).zip and
```

```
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
until tests pass.
```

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
```

```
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
```

```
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
```

```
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
AGREED NEXT DEVELOPMENT SCOPE — INTERNAL MISSION FRAMEWORK (LMF), after 19.1.x
compatibility acceptance
```

```
Device-independent mission engine: PDA is an adapter/interface, not authority.
Include ordinary SOS, special equipment, Trading Middleman, clearance,
escort/rescue, branching stories, Gus, Morgan Dispatch, Rebuilding Civilization;
include adjacent shared safety/transaction/persistence services for NPC
employment/logistics, without forcing autonomous simulation into player mission
model. Audit all categories first. Shared registry/configuration for future
mission balancing and additions, namespaced IDs, explicit
lifecycle/recipient/destination policies, common verified
```

```
objective/handover/one-time reward services, saved mission identity/history and
per-accepted-contract frozen requirements/rewards. Migrate incrementally, keep
native LOS task ownership and rewards; no whole-codebase rewrite, no per-tick
global scanner. Native trading menu transfer reconciliation for native supply
request deferred here per user; verified transfers, explicit credit routing, no
unintended double credit. Missing providers/adapters must not fabricate rewards.
Shared mission action API and read-only tracking; interface policies enforce
actual physical range/authentication/device permissions. Morgan/HUB physical
missions and boards must work without player owning PDA, with optional
notification only, no remote handover bypass. Bank/PDA XP persistent record
audit; removal of Survivor PDA MOD dependency is distinct and NOT agreed. UI
redesign follows internal framework: universal device-independent Floating HUD2,
Journal, physical Morgan Dispatch/HUB interfaces and relationship consolidation.
PDA Communications2 remains civilian remote access. Remaining HUB and Legacy
Technology primary development next. Defer public mission registration/custom
objectives, stable API/versioning/missing packs, external interface adapters,
developer documentation/example SDK until primary development complete. Future
Operation Second Dawn separate optional SHD Watch (not a reskinned PDA), own
ISAC, agent operations, recon, intelligence and progression; SHD Watch access
policy, no PDA ownership requirement. Use LMF for future SHD campaigns; public
API/SDK deferred. No mission balance or UI changes in 19.1.2.
```

```
DEV.19.1.3 — Facility generation protection pilot (PRIVATE CANDIDATE)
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
```

```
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
```

```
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
DEV.19.1.5 — Fitzgerald security response and corpse sanitation V2 (PRIVATE
CANDIDATE)
```

```
19.1.4 live evidence: console(20261201-211650).zip,
LastOnesStanding_dev(20261201-211703).zip. 978 logged protected native bullet
calls in console, two office sanitation passes removed=0 protected=1, no SEVERE
Lua-file compilation error. User reports bodies still remain even after
emptying, and requests guards enforce peace against deliberate attacks;
```

```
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
fallback only already loaded grid square. All known player/companion death
markers, mission/bounty/escort records and nested known item evidence, unknown
metadata, animals, fake-dead, native reserved bodies, foreign ownership remain
protected. New debug Reviewed corpse disposal requires explicit confirmation
that one selected body is NOT player/companion/mission, same floor within four
tiles and exactly one corpse, permits old missing receipt or untagged player-
type native body only on user's identification; known personal death location,
live/mission record, known evidence, unknown tags still block. Ordinary loot
```

```
permanently discarded; operator must identify ambiguous body correctly (cannot
verify player vs NPC if no native receipt/marker). Legacy empty-body debug
remains and checks new policy when service is loaded. No automatic deletion of
unknown player-type corpse, no loose floor items/storage changes, no door
reconstruction. Native IsoDeadBody.isZombie/isPlayer signatures documented at
https://projectzomboid.com/modding/zombie/iso/objects/IsoDeadBody.html; precise
Java binding and actual corpse inventory reference behavior unverified. Ongoing
animated sanitation, repairs, sleeping quarters, schedules grouped under HUB
Resident Life & Maintenance. Failed visited flag stays retired.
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
```

```
only, device-independent mission framework including Morgan Dispatch, physical
interfaces and future SHD Watch, resident life/maintenance with sleeping
quarters and schedules, public SDK after primary development.
```

# `DEV.19.1.5.2 — NATIVE CORPSE METADATA AUDIT` 

```
Live 19.1.5.1: 4/6 user checks passed; medic admission, security denial and
recovery after cooldown accepted; automatic office and trader cleanup still
failed; player/exterior corpses protected. Additional new-character-after-death
test reports no inherited negative reputation. console(20261201-220648).zip
shows LOS_TraitsAt rejected at 13778,6686,1 frames 1021,3001,4561. At frame 4176
medic withdrew from player and suspended admission, frame 4284 returned to
standby. Frame 4020 verified full-health treatment after earlier cooldown
expired at 3510. Frame 7441 two corpses rejected at 13778,6686,1 and
```

```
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
```

```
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
LMF.1a ACCEPTED — 2026-12-02. User reported 6/6 gameplay checks passed: existing
save/history, ordinary supply SOS and single rewards, migrating supply household
destination/pause/resume, missing/dead giver replacement or safe closure, non-
supply branching mission, reload without progress/reward/error regression.
Remaining mission blocker from Regression TEST A CLOSED. Supplied evidence:
console(20261202-100620)(1).zip and LOSPDA_dev(20261202-100636)(1).zip;
migration/replacement acceptance rests on the player's report. Accepted LMF.1a
ZIP is rollback, with matching save backup.
APPROVED ROADMAP REVISION — 2026-12-02
```

```
LMF.1b = Unified Trader & Settlement Lifecycle. A Morgan Dispatch (settlement
owns contracts; issuer/recipient separate); B all six PDA establishments
(Military, Clinic, Mechanic, Dusty, Hunter, Bell) rather than Gus only; C
Rebuilding Civilization facility/storage/world ownership; D Player Requests and
premium procurement, Group Courier/physical dispatch; E focused NPC Employment
ownership audit, not a rewrite. Split into focused sub-builds for regression
isolation. LMF.1b.1 delivers first trader lifecycle slice; remaining settlement
and logistics adapters, residence/capacity foundation and any necessary trader
follow-up remain LMF.1b work. Preserve old personal and clinic shared campaign
IDs, active mission objectives/receipts, current reputation gates, Naomi unlock
and native membership. Common establishment ownership distinct from
giver/recipient/beneficiary/target. Future recruitment: registered native group,
approved accommodation/capacity/reservation, verified temporary escort/transfer
and permanent residence; ordinary recruits not automatically shops or reputation
gates. Separate work and home destinations only when explicitly
mapped/validated; daily routines via later resident-life phase. Do not invent
homes or introduce broad scans. No new campaigns or balancing during
consolidation.
```

```
LMF.2a Mission Definition Registry: stable namespaced IDs/version,
requirements/objective references, configuration and balance. LMF.2b Modular
Narrative: titles, backstories, mission info,
offer/accept/decline/briefing/approach/encounter/objective/rescue/escort/
arrival/handover/completion/failure/expiry/follow-up events, multi-character
sequences, localization keys, validated placeholders from actual mission
records, persistent selected variants and narrative history. LMF.2c Campaign &
Branching Configuration: chapter prerequisites, alternate routes, dialogue
choices with verified effects, conditional content. LMF.2d Existing Content
```

```
Migration: preserve saved mission IDs, authored routes, progress, mail/history,
rewards, completed chapters; use adapters/aliases/versioning rather than
regenerate. Content packs separate from execution; no arbitrary text-driven
effects. LMF.3 shared objectives, verified recruitment/world-state effects,
transactions and one-time rewards, native supply-request trade credit,
review/recovery. LMF.4 device-independent physical/PDA/watch access and
presentation; LMF.5 integration regression. Native LOS Trust and Standing
authoritative, PDA Trader Reputation retained; independent Rapport/Morgan score
retirement after dependency migration. Original later roadmap remains: UI
overhaul, communications, resident life and maintenance, remaining HUB
expansion, Legacy Technology, primary completion/final regression (including
current LOS compatibility), public SDK, optional Division. Developer mission
creator/editor remains optional after core framework, not promised in LMF.2. No
public API yet.
```

```
APPROVED MISSION OFFER SAFEGUARDS — 2026-12-02 (design only, NOT implemented in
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
LMF.1b.2 settlement ownership metadata and existing ledger preservation accepted
as implementation approach; remaining logistics/residential slice follows.
```

```
LMF.1b.2 ACCEPTED — 2026-12-02. User reported TEST A–E and G PASS (6/6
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
```

```
updates every 90 ticks; pressure gates new admissions, not established field
jobs. Exact cause of timing in game not established. LMF.1b.3 addresses bounded
batch progress grace; live reproduction remains pending.
```

```
LMF.1b.3 candidate — See LMF_1b_3_Logistics_Residential/IMPLEMENTATION.txt and
FOCUSED_GAMEPLAY_TEST.txt. New MASTER_ROADMAP.txt, CODE_DEBT_REGISTER.txt,
FEATURE_AND_VERIFICATION_DEBT_REGISTER.txt approved as current consolidated
planning index. Earlier history retained. Regional Development after LMF,
presentation and reusable Resident Life: six independent self-sufficient trader
establishments, own native electricity/water/reserves/staff;
pilot/order/coordinates/balance TBD. Existing story protection vs ordinary SOS
policy unchanged, planned LMF.2–4 and presentation. No new campaigns, housing
movement, or public API. Next after acceptance LMF.2a.
```

