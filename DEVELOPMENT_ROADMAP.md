```
v1.1.0-dev.18.9e.5b — Medical & dispatcher routines / fixed patrol survey
(PRIVATE TEST)
```

```
- Accepted .5a baseline, user reported 29/29 live checks. Ruth now checks living
customers inside her actual canteen facility (including player), rather than
total HUB visitors; occupancy cached two seconds. Walter unchanged.
- Sienna permanent office bounds 13778..13783,6690..6697,Z0; reception
13773..13775,6696..6699,Z0. Validated loaded indoor free tile selected; no
forced load. Proposed reception windows 10–11 and 17–18, otherwise office.
Existing emergency healing/relocation priority preserved; reception is temporary
and does not overwrite emergency return anchor. Morgan stays at original
dispatcher desk, native seating and brief Read paperwork visual (no verified
pen-writing animation). Interrupt for customers, native needs and danger. No new
wages/items, no guard changes.
```

```
- Debug resident tests (.5b): Sienna office/reception/resume/status; Morgan
arm/pause paperwork/resume/status. Debug-only Guard patrol survey: open at
Planner board, click ordered Z0 waypoints inside Fitzgerald, undo/clear draft,
choose loop or out-and-back, confirm permanent lock, export numbered points to
console. Exactly one survey per save; no overwrite or delete after lock, no
normal player patrol controls. Geometry only, not verified walkability; guard
movement not activated. Back up before locking. Send console WAYPOINT lines for
future fixed built-in patrol. No vehicle system changes.
```

```
- Offline: 124 Lua syntax files, 46 routine assertions, 37 medical desk, 20
medic lifecycle, 44 staff persistence, 233 staff inventory, 208 economy/counter
integration, 12181 territory+locked patrol (25 new). Native seated animation,
medical walkability/emergency return and actual map interaction require live
test. Next guard duties after survey; sanitation/recurring clearance later;
mandatory LOS compatibility after Final HUB; entire UI overhaul except Floating
HUD. Corpse disposal and redundant grounds maintenance cancelled. Vehicle rework
optional backlog only.
```

```
v1.1.0-dev.18.9e.5a — Resident routine controller: Walter & Ruth (PRIVATE TEST)
- Accepted .4c.2a baseline, user confirmed 17/17 focused gameplay tests. No
clearance, generator, water, inventory economy, floating HUD or vehicle changes.
- Extend the existing vendor life/shift controller only for exact registered
Camp Fitzgerald foodVendor/goodsBuyer slots. Walter walks to bounded free same-
room second-floor shop tiles; Ruth uses loaded same-building indoor ground-floor
tiles in x13753..13762/y6688..6704, including kitchen and dining where valid.
Visual native LOSWork Loot/Low tidying, not actual blood/dirt removal. No item
creation, money, XP, loot transfer, world edits or extra NPCs.
```

```
- Provisional daily 1.5 in-game hours of observed work, natural starts 09:00–
13:00 or 18:00–21:00 during existing work shifts; pause for customer, danger,
native needs and off-duty schedule. Ruth requires zero ordinary visitors across
actual HUB (including saved occupants, excluding expired occupancy); Walter
reacts to player or loaded visitor in shop near counter. Spatial occupancy query
cached 2 seconds; bounded local target scans on selection only. No global
records scan or forced chunks. Returning residents refuse physical sales until
counter recovery; same record, no teleport. Bounded path timeout and existing
shift fallback. Persistent daily budget, reload recalls to counter, no offline
work credit. Debug overrides start window/retry only, never customer, shift,
visitor or budget gates.
```

```
- Debug: LOSPDA DEBUG > Resident routine tests (.5a) > Walter / shop or Ruth /
canteen > Arm maintenance now, Simulate customer call (15s), Recall to counter /
pause, Resume automatic routine, Reset daily budget (only inactive), Inspect
routine status. Existing Neutral visitors spawn and cleanup test menus can
exercise Ruth's real visitor gate. Debug holds/armed/paused state session-only.
Step away from counter for start; observe from distance. Native animation and
exact room pathing need live testing.
```

```
- Revised roadmap: corpse disposal and separate grounds maintenance cancelled;
.5a Walter/Ruth, .5b remaining residents, .5c optional physical sanitation and
recurring vegetation maintenance via existing clearance. Resident sleeping
quarters/schedule polish remains Final HUB. Trader relocation, Final HUB,
mandatory New LOS version compatibility, entire UI rework except Floating HUD,
Legacy Technology, finale, regression. Original .4d cancelled; optional SHD,
Lifestyle Instruments, hybrid vehicle arrival/departure rework. Dining utensil
```

```
warning/manual return remains deferred until appropriate polish.
- Offline: 122 syntax files; 45 new routine assertions; 208 economy/counter
adapter assertions (202 baseline +6); 61 supply UI; 301 clearance; 754
employment; 10739 dashboard; 12156 territory; 26 shared storage. Historical
dev18.8b routine harness fails its old player payment assertion on both original
and new builds, so is not a passing current regression. No live PZ execution
here.
```

```
v1.1.0-dev.18.9e.4c.2a — Clearance visibility and debug tree repair (PRIVATE
TEST)
```

```
- Gameplay .4c.2 user confirmed all 34 checks except mature/small tree spawning.
Console verifies NPC 916 physical animation, native bush removal and $50/35 XP;
NPC 665 parked off-screen, completed labor, native bush removed on later load
and $50/35 XP once. Limited other settlement activity captured while user away;
no new gameplay regression independently established for this patch.
```

```
- Territory DESIGN and WORK tabs share saved selection; work tab cannot edit
tiles. Save in DESIGN, select/authorize/cancel in WORK. Minimized window shifted
right to avoid toolbar. Full UI overhaul still deferred.
```

```
- HUB OPS BUILD and KITCHEN use paired reserve/operations cards (wide) or
RESERVES/OPERATIONS subpages (narrow). Worker status, NPC/zone, real game-hour
labor countdown and bars from saved findAt/searchAt, no guessed travel ETA.
Clearance shows survey/labor/physical/pending/review separately; cancelled
projects excluded from totals. Kitchen shows stocks, service readiness,
utilities and procurement.
```

```
- Debug tree spawning first tries the documented native IsoTree constructor,
then tile factory; inspects exact newly inserted object even when API returns
nil; safe exact matching rollback and detailed per-sprite failure logs. Native
assets and Lua exposure still need live verification. Bush path retained. No
changes to clearance authorization, payment, priorities, or world-removal
safety. No new save required; clean replacement recommended, backup before
destructive testing.
```

```
- Original .4d cancelled. Optional backlog: Hybrid Vehicle Arrival & Departure
System rework (virtual travel, registered corridors and checkpoints, saved
identity, natural chunk materialization), SHD, Lifestyle Instruments. Core next
.5 grounds maintenance, sanitation and corpse disposal; mandatory New LOS
compatibility after Final HUB.
```

```
v1.1.0-dev.18.9e.4c.2 — Hybrid autonomous vegetation clearance (PRIVATE TEST)
- Baseline: accepted .4c.1a Territory Planner. Clean-replace the entire
LOSPDA_Compatibility folder; the existing clearance prototype Lua file moved
from client to shared so the same removal primitives can be used by employment.
- Saved designations remain non-destructive until explicitly authorized twice in
Territory / Work Zones. Select saved zone; AUTHORIZE SAVED CLEARANCE, then
CONFIRM CLEARANCE. Unsaved draft is not authorized. Cancel before editing;
clearance history cannot be edited without deletion or debug reset. No automatic
vehicle work, no .4d expansion.
```

```
- Bounded exact-tile survey, saved target markers, up to four ready sections per
shift, existing single expedition slot and same NPC record. Level 1+, verified
home eligibility. Physical approach and optional visual-only chop action with
detached axe model (not inventory cargo); bounded offscreen travel/labor
fallback. Labor payment $50 / 35 XP once on report, independently of physical
apply. Physical removal only after labor, only when squares are loaded; actual
removal and remaining vegetation audit recorded independently. Decorative
```

```
e_newgrass is not an obstruction; unknown/protected objects retained for review.
No wood loot, no automatic regrowth maintenance.
```

```
- Minimize/restore retains draft and map; BACK TO PLANNER reopens infrastructure
Planner through authorized session. BUILD tab and employment board report
survey/labor/physical progress.
```

```
- Debug: right-click empty loaded outdoor ground, LOSPDA DEBUG > Construction /
clearance tests (.4c.2) > Spawn mature tree, Spawn small tree / sapling, Spawn
bush. Inspect tile, remove tagged debug plants, populate saved zone (up to 20,
at most 64 loaded candidate attempts), reset inactive saved clearance. Native
IsoCell:addTileObject, validated result; no fake fallback if factory/classifier
refuses. Spawn does not work on occupied squares or active designations. Reset
```

```
does not restore removed vegetation. Use disposable save copy; removals are
irreversible by mod rollback.
```

```
- Offline validation: 121 Lua syntax files; 287 clearance/debug assertions (103
prototype +184 new); 754 employment assertions (729 prior +25 integrated); 12154
territory assertions (12148 prior +6 minimize/back); 159 existing
Planner/launch; 10455 current dashboard/UI; 26 shared storage. Live Build 42 map
spawn class, visible chopping, same-ID pathing and bush/sapling persistence
require gameplay tests. No road network expansion or vehicles. Next .5 cleaning
after acceptance, then trader relocation and Final HUB, mandatory new LOS
version compatibility, UI redesign, Legacy Technology, finale, regression;
optional SHD and Lifestyle Instruments. Dining utensil warning/manual return
deferred cleaning/polish.
```

```
v1.1.0-dev.18.9e.4c.1a — Territory launch hotfix
Planner button queues launch outside mouse dispatch; direct board context and
explicit schematic fallback; opening/closing diagnostics. Original launch
failure not established in console. No clearance or vehicle logic changes.
```

```
v1.1.0-dev.18.9e.4c.1 — Territory Planner & Work Zone Designation (private
development)
```

```
- Accepted .4b: user passed 25/25; actual immediate and delayed tree removal
verified, saved/unloaded target identity survived. Audits still flagged
decorative e_newgrass_1_* and no explicit bush/sapling removal was logged;
classifier refinement and gameplay verification deferred to .4c.2.
```

```
- Existing HUB Infrastructure Planner opens TERRITORY / WORK ZONES at the board.
Separate native UIWorldMap API v3 widget with native map data and isolated map
settings, labelled coordinate schematic fallback when initialization fails. Fit,
pan, zoom, cursor coordinate, existing surveyed corridor reference, player
marker, saved and draft coverage. Native widget and screen projection require
actual B42.22.2 testing. Normal M map settings/fog not deliberately changed.
- Import existing vehicle survey as read-only geometry (usual preset
initialization if no survey). Clip each tile to Fitzgerald X13568..14079
Y6545..6911 Z0. Draw path via clicks or rectangle via two clicks; 3/5/7/9-tile
corridor widths; exact include/exclude, undo path point, save/update, cycle
saved zones, two-click delete. Preview only; no automatic clearing, no new
worker assignments or payment, no terrain scan. 8 projects, 3072 tiles/project,
4096 total, reject overlap, 64 custom points, bounded rasterization. Sections
partitioned by 8x8 coordinate blocks, <=64 selected tiles each (planning blocks,
not claims about native chunk size). Saved designation is primitive-only, status
designated, actual survey remains pending. Ground marker toggle shows up to 128
nearby boundary tile-center markers for saved zones, not filled polygons; no
world-object highlights/mutations; disabled by default.
```

```
- Default route survey offline widths 3/5/7/9: 729/1222/1709/2205 tiles and
44/49/60/64 sections. These numbers vary for custom saved road surveys. .4d road
network expansion cancelled by user, no driving/towing/vehicle removal. Next
.4c.2 hybrid vegetation clearance, then .5 cleaning/sanitation/corpse disposal.
Mandatory New LOS Version Compatibility after Final HUB. Optional SHD and
Lifestyle Instruments backlog; dining theft/manual return and sleeping quarters
deferred as agreed.
```

```
- Existing debug .4b is unchanged and still destructive only on explicit
authorization (cancel pending .4b orders before testing on a clean backup). New
designations do not invoke .4b. No original LOS/PDA edits. Offline Lua 120
files, territory 12148 assertions (geometry per tile, mock UI and saved state),
original Planner 146, clearance 103, construction 729, storage theft 26,
dashboard 10451, registration 185. Real UI and ground marker rendering not
validated here. Rollback .4b with matching save backup.
```

```
v1.1.0-dev.18.9e.4b — Physical World Modification Feasibility Prototype (private
development)
- Accepted .4a baseline: commissioning, physical material shipments and shared
storage passed in gameplay; user accepted construction phase. One debug-only
ground-level outdoor rectangle within Fitzgerald, max 64 tiles/16 per side and
128 target objects. Preview before explicit authorization. Recognized native
IsoTree and cuttable/bush natural sprite families only; no arbitrary decoration
```

```
deletion or player construction removal. Objects with other mod data are
protected; player-planted natural trees without metadata are not reliably
distinguishable, so survey only expendable road vegetation in a disposable save
copy.
```

```
- Immediate or six-game-hour delayed order. Per-save primitive-only work ledger
and exact target markers in native object mod data; never delete an unmarked
replacement. A missing/ambiguous marker or changed object is reviewed rather
than guessed. Bounded polling (at most four pending squares per 500ms, one
removal each); native getGridSquare only, no forced chunk loads, wait for a
second observation on newly loaded squares. Native removal verified against the
live object list; best-effort neighbor recalc. Debug mode required for
application. Saved unload evidence, cancel, status and separate live audit. No
free loot/payment or NPC integration. A successful order is not proof of
persistent world change until real gameplay save/reload and visual audit pass.
- Offline: 103 clearance assertions including reconstructed Lua save and
recreated marked objects, construction employment 729, exact storage theft 26,
board UI 10451, registration 185. Syntax 118 files. Mocks cannot prove Java tile
removal, native object marker serialization or erosion persistence. .4c
conditional on real feasibility. No road network expansion, vehicles, cleaning
or dining policy changes. Rollback .4a with matching save backup.
```

```
v1.1.0-dev.18.9e.4a — Construction Logistics & Shared Storage (private
development)
```

```
- Accepted baseline .3d.3b.2 (18/21 checks passed, automatic dining boundary
limitation waived). C1 Building Our Future available independently of native
utility shutdown. Accept from Morgan, assign a suitable actual construction
container via HUB Planner or existing registration context, report to Morgan to
commission. Central HUB district and existing survey preserved.
```

```
- Initial physical stock targets: 12 Base.Plank, 20 loose Base.Nails, 4
Base.SheetMetal across at most eight registered construction stores. Use actual
native containers; no free starter materials. Existing one off-site lane,
level-1 eligibility and utility/kitchen priority. Saved manifest, six-item
generation batches, capacity and demand revalidated on return, exact registered
storage visit before report; final approval materializes verified items. $85/50
XP for successful delivery, no payment if demand satisfied before arrival.
Ambiguous native insertion quarantined; no retry without review. Unloaded or
over-limit stock pauses procurement rather than guessing.
```

```
- Operations Board BUILD tab, existing employment board and Arm construction
shipment debug command. No physical construction or vegetation removal in .4a.
.4b world modification feasibility gate: native removal in a small loaded zone,
save/reload persistence, delayed actual application on chunk reload; no forced
chunk loads or direct map file edits. .4c hybrid road clearance conditional on
prototype passing; vehicles deferred.
```

```
- Shared storage withdrawal permission is a saved facility flag, enabled on
explicit fuel, waterkit and materials registrations (including Planner).
Existing registrations migrate once. Native LOS theft callback suppressed only
for the exact registered source container and matching synchronous player
inventory transfer; same-square private storage, unpaid merchandise,
unregistered or unloaded sources and unrelated native theft calls remain
protected. No LOS source edits. Gameplay test of native LOS hook required.
Unregister revokes permission. Other mods bypassing standard inventory transfer
are unverified.
```

```
- Dining return warning/manual return policy deferred to construction/cleaning
follow-up, as accepted. No kitchen/wardrobe or artwork changes.
- Offline: syntax 117 Lua files; construction employment 729 cumulative
including 38 new, registration 185, dashboard 10451, exact-container theft 26,
market 65, SOS 53, economy 202, supply UI 61. Mocked APIs, not native gameplay.
Rollback .3d.3b.2 with matching save backup.
```

```
v1.1.0-dev.18.9e.3d.3b.2 — Kitchen Supply Counter & Dining Boundary Polish
(private development)
```

```
- Ruth physical shop has SUPPLY KITCHEN button, grouped main-inventory matching
ingredients, current category requests, prices, one/group deliveries (at most 20
each), manual refresh and return to shop. Existing right-click individual
```

```
delivery retained. All instances revalidated and removed before credit; new
receipts log physical item IDs.
```

```
- Kitchen suspended reason shown in shop for unavailable power, clean water, low
essential reserves or pending transaction review. Beer and takeaway availability
unchanged.
```

```
- Reclaim tracked servings outside the canteen even with stale action progress;
add local OnTick fallback using only active serving records, reject late
completion of reclaimed native actions. Personal items untouched. Direct native
fluid-pouring bypass reported by user intentionally deferred; not claimed fully
protected.
```

```
- Canteen debug includes completed workers with admitted on-site visit, range 40
tiles same floor, diagnostic candidate list, brief existing visitor extension
and leisure-walk interruption. Active jobs, off-site fieldworkers, departures,
protected residents and companions remain excluded. Normal food availability,
price, danger and job priority retained.
```

```
- A kitchen field shipment whose entire planned category demand was satisfied
before handover closes as demand_already_satisfied (no extra cargo/reward, not a
failed field job). Actual changed_assignment closure on latest NPC 943 was not
conclusively explained; add objective/phase diagnostics, preserve established
routing.
```

```
- Offline tests: 115 Lua syntax files; 202 economy assertions, 61 supply UI, 691
employment, 65 market, 53 resident SOS, 319 wardrobe. Native gameplay
verification outstanding. Prices, procurement yields, original LOS/PDA files,
refrigeration and NPC dining transactions unchanged.
```

```
v1.1.0-dev.18.9e.3d.3b.1 — Partial Serving Identity & Recovery Hotfix (private
development)
```

```
- Base .3d.3b: reported 7/27 gameplay checks passed, remaining tests interrupted
by stuck coffee after partial drinking. Applies to both food and beverage:
preserve exact serving token across native partial actions, same-ID metadata
changes, and unique compatible replacement during a native action. Handle 1/4,
1/2 and full remaining consumption without a second purchase or changing native
portions. Clean up only the identified empty serving and release its slot.
Native NPC dining unchanged.
```

```
- Check live membership instead of trusting stale Lua references; check actual
fluid amount/ratio as well as isEmpty. Rebind exact known ID on load, with known
native serving type compatibility for old records. Missing or ambiguous items
stay quarantined; debug mode inside canteen offers LOSPDA DEBUG: Recover missing
dine-in slot (no refund) on ground context menu once missing is detected. This
releases only an unidentifiable outstanding record, does not delete arbitrary
mugs, and is not a normal gameplay bypass.
```

```
- B42 native perform/complete separation: reconcile after authoritative
consumption, avoid duplicate nested callbacks, clear transient tracking on
stop/reload; polling recovers stale action locks after a short timeout. No
forced consumption, no changed economy, no new global scan. Keep existing no-
takeaway protections. Third-party direct Java mutations remain unverified.
- Offline validation: 114 Lua syntax files; new partial-serving and economy test
180 assertions, employment 673, dashboard 10397, market 65, resident SOS 53.
Native B42.22.2 behavior needs gameplay retest. Historical tests remain
archived; use DEV_110_DEV18_9E3D3B1_DRINK_OFFLINE_TEST.lua.txt for current
manual serving suite.
```

```
- Stable facility save only; back up before replacement. Accepted prior gameplay
rollback baseline .3d.3a with matching save. Construction logistics and physical
road clearance feasibility remain next after .3d.3b economy acceptance.
```

```
v1.1.0-dev.18.9e.3d.3b — Settlement Economy Integration & Player-Controlled
Dining (private development)
```

```
- Accepted rollback: .3d.3a, 35/35 user gameplay checks across stable and post-
shutdown facility saves. New build is a single-player test revision; use backup
of stable-phase save only as requested. Old save data and one-time starter flag
preserved.
```

```
- Player meals/hot drinks/beer now enter main inventory as native tracked
servings with persistent character ledger and exact item ModData token. No
immediate native consumption or visual action on purchase. One active meal and
```

```
one beverage; manually eat/drink using native inventory actions (partial use
supported). Payment/ingredient/water commit on issue, failed insertion rolls
back, ambiguous insertion retains review. Returning or crossing canteen boundary
forfeits unfinished serving without refund. Native consumption replacement
cleanup is scoped to the original serving and one synchronously generated
Base.Bowl; existing personal bowls/mugs unaffected. Missing or ambiguous
servings retain the slot for safety, not automatically reset. NPC detached
consumption and dining walk/animation unchanged.
```

```
- Guard common native transfer, floor drop, fluid-transfer queue, crafting and
LOS trade/mission paths; while a beverage is active, fluid transfer actions are
temporarily blocked, and crafting actions are blocked while any serving is
outstanding. Native action wrappers checked at purchase. No guarantee for
unrelated mods directly mutating Java inventories or fluids; no unloaded area
inventory scans. Active servings only are polled (bounded lookup on rebind);
location checked during active serving; no additional NPC scan. Native timed-
action behavior/replacement/partial consumption must be tested in B42.22.2.
- Glass of Beer now independent of hot kitchen power/water/ingredient readiness;
requires Ruth open, valid native container/fluid and finite stock; six daily
glasses unchanged. Current prices, single-lot recipe portions and established
shipment rewards unchanged; actual beer procurement and comprehensive economy
tuning deferred to later balance, not part of this test build.
```

```
- Physical ingredient requests persist per category below 8 essential lots
(below 2 optional); close at target. Shared ledger, no duplicate payout or
separate SOS. Operations Board Kitchen and Employment Board show shortages. Near
Ruth during working hours, right-click eligible single raw ingredient in main
inventory > Deliver to Ruth / kitchen request ($X). Verified removal credits
bank at existing surplus rate, no XP or Journal quest. Existing native handovers
and NPC shipment revalidation share category targets. No unsolicited PDA mail.
- Conservative virtual refrigeration: 70% slower aging during short (<=0.25 game
hour) intervals observed powered at both ends, sampled about every 0.1 game hour
through existing employment scheduler. Saved credit per ingredient lot; no
retroactive credit for unobserved/unloaded intervals, no reset of original age.
No physical refrigerator installation required in this pilot; offsite generated
cargo ages normally until deposited.
```

```
- No source mods, custom board assets, generator/water logic or visitor cap
changed. Board job descriptions corrected for existing multi-item shipments.
Road clearance next: construction logistics .18.9e.4a and mandatory small
loaded-tile physical vegetation removal/persistence feasibility gate; defer
unloaded application until queued world modifications pass gameplay. No vehicle
removal, no forced chunk loading, no full HUB world scan, no direct unloaded-
save mutation. Preserve all later roadmap milestones.
```

```
- Offline: 114 Lua syntax files parsed; new economy suite 145 assertions,
employment 673, dashboard 10397, resident SOS 53, market 65, wardrobe 319, board
46, water registration 76. Mocked API tests only, not actual game testing.
Historical immediate-player-consumption tests retained as historical references
(their player-specific expectations superseded). Public release TBA.
```

```
v1.1.0-dev.18.9e.3d.3a — Dining Presentation & Beer Service (private
development)
```

```
- Accepted rollback baseline .3d.2b.1: user reported 18/18 gameplay checks
passed. Eating/drinking animations were intentionally deferred; post-shutdown
utility checks remain pending on fresh save.
```

```
- Added Glass of Beer ($7, 0.2 L native Beer fluid in compatible native glass).
Six provisional servings per in-game day, saved daily stock, no refill on
reload. This is a temporary generated bar reserve like the existing packaged
fallback, not a beer procurement or brewing system. Beer requires open/ready
canteen and native glass/fluid validation; no extra clean water or food
ingredient debit. Native effects only, no portable drink or utensil. Declined
native action restores money and beer stock; ambiguous native outcome retains
existing review safety.
```

```
- Native LOSWork presentation action uses Eat/Drink animation, FoodType,
detached serving hand model and EventEating; no second consumption, money,
nutrition, or ingredient operation. Player presentation at counter only if idle
queue. Visitors first walk to existing dining site, then animate standing, or
```

```
stand at counter when no site is available. Danger, higher-priority work,
departure and timeout may cancel visual presentation without replaying settled
sale. Presentation state is ephemeral, not saved. No true seated animation or
player forced movement. Actual animation fidelity depends on installed Build
42/LOS and needs gameplay verification.
```

```
- Added visitor-only beer and hot drink debug options. Rare autonomous beer
option only when an ordinary visitor has completed employment, is not
hungry/thirsty, native intoxication stat is available and indicates sober, and
has not bought beer that day; existing paid shopping eligibility and
employment/danger checks remain. Beer not selected for hydration.
```

```
- No board, wardrobe, market or shipment changes; no additional NPC scanning or
world simulation. Original mods unmodified. Public release TBA. Prior accepted
SOS exclusion preserved.
```

```
- Next .3d.3b: player physical replenishment missions, shortage notifications,
refrigeration and integrated economy balancing/regression. True seated dining,
bar procurement and normalized meal portions remain outstanding. Construction
.18.9e.4 follows; preserve all later roadmap/backlog decisions.
```

```
- Offline: 111 Lua files parsed; 180 combined canteen/dining assertions, 53 SOS,
673 employment, 10393 UI, 65 market, 319 wardrobe, 46 board checks passed
(LuaTeX Lua 5.3, mocked APIs). Native animation and Beer fluid/effects not live-
tested. References for animation channel names: Project-Zomboid-Community-
Modding/ProjectZomboid-Vanilla-Lua shared/TimedActions/ISEatFoodAction.lua and
ISDrinkFluidAction.lua; native LOSWork supplied by required LOS mod. No external
source code bundled.
```

```
1.1.0-dev.18.9e.3d.2b.1 — Visitor Dining Debug & HUB SOS Safety (private
development)
```

```
- .3d.2b live test: 20/25 passed; 4 direct NPC dining checks and post-shutdown
utility regression pending. Console: 19 successful dine-in transactions
including NPC 997 coffee, NPC 651 bottled water; no DINING REVIEW. NPC 916
delivered 25 ingredient lots, ledger restored to 55.
```

```
- Debug only: LOSPDA DEBUG > NPC tests > Canteen tests. Hungry (.65), thirsty
(.30) or both for nearest idle admitted survivor visitor within 20 tiles on same
floor. Native need stats increase; no deletion of personal food, no changes to
residents/guards/traders/player/companions/active workers. Hunger test arms one
prepared meal attempt, thirst arms normal drink, both arms meal first; other
need handled normally. Intent bypasses carried-food preference only, not actual
counter opening hours, price, stock, cooldown, utilities, walking, danger, or
job priority. Three-minute intent window; no repeated need forcing.
```

```
- Immediate narrow SOS safeguard: all eight Fitzgerald permanent residents
(office tags and dedicated group) excluded from LOSPDA ordinary SOS and branch
offers, acceptance, PDA hand-in and trade progress. Retire legacy open resident
supply/branch contracts without rewards (release existing branch escort/rescue
links where applicable); preserve history and native LOS requests/trading.
Independent survivors, ordinary traders, existing infrastructure and employment
unaffected. Future resident-specific missions will be physical-only, no PDA SOS
mail; implement during Final HUB polish.
```

```
- Offline: 110 Lua syntax files; 139 combined dining assertions including actual
debug meal transaction; 53 resident SOS isolation; 673 employment, 65 market and
10393 dashboard assertions. Mocked APIs, no live game verification. Existing
board/wardrobe/cooking/shipment logic unchanged except debug and mission
exclusions. Public release TBA.
```

```
v1.1.0-dev.18.9e.3d.2b — Cooking & Dining Service (private gameplay pilot)
- Accepted rollback baseline 2a.1: user passed all 7 hotfix checks; latest logs
verify NPC 741 delivered 21 ingredient lots after storage/final report, paid $85
and 50 XP, kitchen 55 lots. Existing market and starter stock preserved. Natural
shortage-triggered shipment still needs live observation under meal consumption.
Post-shutdown utility behavior remains a live test.
```

```
- Ruth's existing physical counter now offers Cooked Rice $9, Cooked Pasta $14,
Homemade Soup $12, Meat Stew $16, optional Coffee $5 / Tea $4 if matching native
mug/fluid and ingredient validate. Menu names are LOSPDA display labels, not
global item renames. Functional pagination, bank balance and DINE IN labels; no
visual redesign. Existing packaged menu and delivered portable goods remain
```

```
takeaway, with purchase provenance. Beer in glass and wider menu pending native
fluid/stock verification.
```

```
- Simulated preparation consumes one actual saved ingredient lot per specified
recipe category, earliest expiry first. No normalized portions or detailed
native crafting recipes yet; prepared native bowl items receive conservative
configured nutrition profiles, not ingredient-exact nutrition. Minimum 5
grain/protein/vegetable, proactive shipment below 8, target 15. Same 88-lot
ledger, no new starters. Municipal tap/grid before shutdown; post-shutdown
verified local power and physical clean reserve, 0.25 L per serving, keep at
least 10 L. No arbitrary container scanning or player construction before
shutdown. Optional hot drinks do not gate main meal service. Spoilage still
follows existing saved age/world time; refrigeration deferred (do not assume
cold storage exists).
```

```
- First dining pilot is synchronous counter-side native Eat/DrinkFluid, not
timed seated eating. Serving objects are detached, never intentionally granted
to inventory; bounded before/after comparison removes only new recognized native
serving vessels or the exact transient serving, preserving pre-existing dishes.
No takeout of cooked meals for players or NPCs. Native success required, actual
PDA bank debit (player) or NPC account, real ingredient consumption, no direct
hunger resets. On explicit native refusal refund bank, restore verified water
and release ingredient holds; ambiguous calls freeze dining and log REVIEW, no
blind retry/refund. Requires live API verification, including no unintended dish
creation. NPC selection uses existing needs and counter path; 2h food/1h drink
dine-in cooldown; existing leisure walk after meal; seated consumption/animation
and interruption handling are follow-up work. No physical cooking animation or
autonomous alcohol service.
```

```
- Newly generated commercial/kitchen/physical field cargo and wardrobe factory
objects normalized to maximum condition where native API exposes it; new Food
age reset to zero. No retroactive refresh of stored goods or real surplus.
Wardrobe policy 5 rejects long johns, underpants and similar garments as core
trousers; one migration. Modded visual mismatch remains possible.
```

```
- Offline LuaTeX tests: 110 Lua scripts parsed, 123 combined canteen/dining, 673
employment, 319 wardrobe, 65 market, 10393 current UI, 141 water, 48 regional,
13 recovery assertions. No live game run. Original LOS/PDA untouched; approved
board art/coordinates unchanged. Public release TBA.
```

```
CURRENT WORKING ROADMAP — supersedes all earlier entries
```

```
1. .3d.2b player cooking and natural shipment recovery passed; .3d.2b.1 current
visitor dining debug and HUB SOS safety retest. Direct NPC hot meals and post-
shutdown utility debits pending. Follow-up dining animation, optional beer and
refrigeration before integrated acceptance as feasible.
```

```
2. .3d.3 — Player replenishment missions, shortage notifications, economy
integration and regression; normalization/food balancing, shipment rewards,
physical utility shipment extensions as safely verified.
```

```
3. .3d.4 is NOT a new phase; resume original dev.18.9e.4 construction logistics
and physical road clearance.
```

```
4. dev.18.9e.5 grounds maintenance, sanitation, corpse disposal; trader
relocation (six of seven surveyed houses).
```

```
5. Final HUB Phase: population, autonomy, optimization, board depth polish and
resident sleeping quarters. One-time Morgan clear-room mission before sleeping
bag deployment: NW 13776,6696,1 NE 13783,6696,1 SW 13776,6699,1 SE 13783,6699,1,
8x4 tiles, center 13780,6698,1. Off-clock visual sleeping only, zero ambient
dialogue, morning return, medic off-hours unavailable, guard shifts preserve
security. Resident-specific physical-only missions, no PDA SOS messages;
immediate ordinary SOS exclusion in .2b.1, new physical mission system deferred.
No sleeping quarters implementation yet.
```

```
6. Mandatory New LOS Version Compatibility, then full LOSPDA UI redesign except
Floating HUD minor changes only.
```

```
7. Legacy Technology: hybrid generator, groundwater well, purifier and recon
console/drone; 3D carry assets where appropriate, placed sprites, boards stay
2D, drone stationary prop. Fully revealed map and accepted mission markers only
inside PDA Recon, native M unchanged.
```

```
8. Story Finale — Legacy of Civilization after UI redesign and technology; full
regression/balancing; initial roadmap complete.
```

```
9. Optional Division Gadgets compatibility expansion only after initial roadmap;
not a core dependency. Ongoing development; public release TBA, no fixed version
or deadline. Private authorized testing only; no redistribution, respect third-
party permissions.
```

```
v1.1.0-dev.18.9e.3d.2a.1 — Kitchen shipment activation hotfix (private gameplay
pilot)
```

```
- Fresh-save 2a: 15/23 checks passed, kitchen debug refused twice after
commercial completion despite 34/55 ingredient target lots; kitchen shipment and
post-shutdown utilities unverified in live game. Exact failing runtime condition
not proven by the old generic message.
```

```
- Explicit manifest count replaces next(plan); manual top-up uses freshly
checked category counts and can use validated starter candidates while catalogue
rebuilds. Natural shortage trigger unchanged. Detailed rejection reasons (native
service, starter initialization, cooldown, full storage, targets met, active
expedition); manual authorization intent preserved on job. No free stock, no
bypass of worker/route/payment rules.
```

```
- Offline: 673 employment assertions, including 21-lot manual arm/plan at
starter stock, after catalogue reset, full-target refusal, and full five-
category five-lot manual level-1 route plus earlier automatic route. Existing
UI, canteen and market suites passed; all 108 Lua files parsed. Runtime not
verified. Cooking, full-condition/fresh generation policy and wardrobe lower-
body refinement remain next development work; resident sleeping quarters and
off-duty medic/guard shifts deferred to Final HUB polish (survey X13776..13783
Y6696..6699 Z1, clear-room mission prerequisite). No changes to original mods or
boards. Public release TBA.
```

```
v1.1.0-dev.18.9e.3d.2a — Shipment procurement and kitchen foundation (private
gameplay pilot)
```

```
- Accepted .3d.1c baseline for gameplay; board depth clipping deferred to Final
HUB Phase. All three approved board assets/positions unchanged; vanilla toggles
retained. No changes to original source mods.
```

```
- New commercial shipments use saved manifests; up to 4 weapon or 12 supply lots
to fill the existing market category target, one offsite slot. Existing old
single-cargo contracts remain supported. Kitchen shipment fills deficits across
grain/protein/vegetable/seasoning/drink in one run, max 55 planned lots;
compatible runtime items validated and serialized in batches of six. One
existing physical storage arrival and Morgan/board report required; no inventory
cargo or premature payment. Recalculate capacity/category need before credit,
including a concurrent ordinary handover. Partial valid cargo accepted; no
payment for zero accepted lots, no double credit. Current fixed expedition
rewards retained for pilot. Fuel, repair scrap and water/cookware retain
previous physical delivery system; multi-item physical utility/construction
batches deferred until independently validated.
```

```
- Kitchen targets grain/protein/vegetable 15 each, optional seasoning and
coffee/tea 5 each. Proactive consolidated procurement when an essential category
falls below 8. Minimum 5 each for future cooking. Capacity 88 total, up to 72
ingredients and 16 other lots. One-time starter top-up to 10 each essential, 2
each optional, only using validated installed candidates; no reload
regeneration. Existing valid stock credited towards starter targets. Food
classified with runtime metadata and name fallback; item lots counted, not
normalized nutrition/portion units yet. Freshness uses native serialized age +
world time; bounded expiry check. Unknown modded items may be unavailable or
take up space. No guarantee of every food type or permanent uptime.
- Operations Board/PDA Operations kitchen tab shows reserve readiness (NOT
cooking operational), municipal tap/grid status independently, local power and
verified clean reserve after shutdown. No utility withdrawals in this pilot.
Procurement remains available pre-shutdown. Debug NPC employment can arm kitchen
top-up if space and demand exist; no free stock creation by debug.
```

```
- Scope split for safety: .3d.2a shipment foundation; .3d.2b native cooked
meals, actual ingredient/water consumption, player/NPC dine-in restriction,
native consumption and exact serving utensil cleanup, nutrition and interruption
safeguards; .3d.3 player supply requests, notifications, integrated balancing
and regression. Existing packaged canteen remains unchanged; starter ingredient
```

```
stock is not exposed for takeout. Refrigeration and normalized ingredient
quantities not yet implemented. No final release commitment (TBA), optional
Division Gadgets remains backlog after initial roadmap.
```

```
- Offline LuaTeX mocked tests: 108 Lua files parsed; 640 employment assertions
including autonomous 27-lot kitchen shipment, 26 accepted after concurrent
handover, commercial 12/4-lot shipments, starter persistence and utility status;
10393 current UI assertions, 65 market, 34 canteen, 301 wardrobe, 13 recovery,
46 board, 143 planner, 141 water, 48 recruitment. Historical 3A dashboard test
fails at assertion 3178 line 70 on both baseline and revision; newer dashboard
suite passes. No in-game rendering or runtime verification. Backup required.
```

```
v1.1.0-dev.18.9e.3d.1c — Board render depth pilot (private development)
- User confirms .3d.1b board position and size are satisfactory, but character
clipping persists on all three boards. Preserve all art, coordinates, tile IDs
and Lua board logic. Replace borrowed noticeboard depth with the engine north-
wall preset (preset_depthmaps_01_5) for all three sprites; add VERSION 2
tileGeometry registration in common/media. This is a targeted experimental
renderer fix, not live-verified. No custom geometry, collision or runtime scans
added.
```

```
- References: https://hydecogames.com/tools/mapformats/ and
https://github.com/guspuffygit/project-zomboid-tile-cli (depth registration and
wall preset). If clipping persists, use vanilla toggle and continue kitchen
development; revisit depth maps later. Keep .3d.1b matching save backup. Full
game restart required.
```

```
- Future assets: retain 2D boards; other Legacy Technology props may use FBX
carry models and placed functional sprites. Recon aircraft stationary prop only,
no flight. Optional Division Gadgets compatibility with expanded missions and
new UI belongs after initial roadmap completion, not a core dependency. Survivor
PDA forging resources including Evil Bile remain eligible for market stock;
balance later.
```

```
v1.1.0-dev.18.9e.3d.1b — Three distinct Fitzgerald boards (private development)
- Gameplay acceptance: .3d.1a primary checklist 8/8 reported, but latest logs
contain no confirmed food or kitchen ingredient deposits. Four verified
commercial expeditions and three ordinary market handovers; preserve procurement
unchanged. Food supply verification remains open.
```

```
- Operations map artwork remains index 0; employment public notice artwork index
1; planner blueprint artwork index 2. Retain tiledef ID 7613 and existing sheet
ordinal. Operations and employment coordinates unchanged. Planner interaction
moved from old table to surveyed tile 13779,6685,1, with vanilla fallback, one
placement attempt when loaded and nearby, no table removal or facility state
reset.
```

```
- Increase visible width from 62 to 74 pixels, shift left 18 pixels and adjust
height; new sprites use provisional north-wall attachment property and existing
depth assignment mapping. Render order, lighting and exact alignment require
live testing. Per-board vanilla toggle retained; backup required before
installation or downgrade.
```

```
- No economy, native LOS/PDA, NPC routing or cooking changes. Next phase .3d.2
kitchen service remains planned; public release TBA.
```

```
v1.1.0-dev.18.9e.3d.1a — Custom Fitzgerald board art pilot (private development)
- Board-only revision of untested 3d.1 procurement build; no economy, AI, UI
layout, placement coordinates, or NPC gathering changes. Existing accepted
rollback baseline remains 3c.4.
```

```
- User-provided IMG_3498.png retained under ASSET_SOURCE; resized, sheared for
right-facing wall and aligned on a 128x256 2x tile canvas. Registered PZPK v1
texture pack, tdef v1 tileset (sheet ordinal 1), custom sprite
lospda_fitzgerald_board_01_0, mod tiledef ID 7613 (provisional; collision with
other enabled mods not independently verified). No solid/collision flags. Best-
effort depth borrow from original vanilla board; actual renderer fit/depth
requires live test.
```

```
- Cosmetic in-place sprite swap on the existing Employment Board (13773,6685,1)
and Operations Board (13761,6705,0), using existing proximity checks and
placement logic. Accept both vanilla and custom sprite identities. No extra
```

```
furniture, no mutation of shared sprite, no new world scan. Skip ambiguous
matching objects. Once-per-session migration after finding existing board;
missing texture or failed swap retains existing object. Right-click Toggle board
artwork to choose vanilla/custom per board; preference saved. Back up save
before installation; restore vanilla on both boards before downgrading (or
restore matching save backup). If a missing tile has already been loaded in an
upgraded save, fallback cannot guarantee recovery.
```

```
- Offline: 107 Lua files parsed; 41 custom art migration checks; existing 605
employment, 65 market, 34 canteen and 10339 current UI checks passed. Binary
structure and canvas roundtrip verified. Historical 9D4D board/UI test fails
assertion 13 on both 3d.1 and this revision, before physical board checks. No
Project Zomboid runtime here. Check actual wall alignment, orientation, depth
and tile loading in game.
```

```
- Agreed future kitchen requirements: universal ingredient minimums and
shortage-driven player/NPC procurement; existing Employment Board for requests,
Operations Board for status. Municipal tap water and electricity count
independently before shutdown; no forced container or generator build. After
shutdown use existing restored utilities, not duplicate missions. Ingredient
procurement always available, dine-in no takeout for both player/NPC; packaged
goods remain portable. Thresholds and capacity to be balanced in 3d.2/3d.3; no
cooking changes in 3d.1a.
```

```
v1.1.0-dev.18.9e.3d.1 — Hybrid Procurement & Logistics (private development)
- Accepted rollback baseline: dev.18.9e.3c.4, 13/15 gameplay checks passed, zero
reported failures; direct 30-second stuck recovery remains unobserved. Preserve
staff wardrobe, visitor limits, local employment lanes and fieldworker level 1
eligibility.
```

```
- Ordinary surplus employment now routes eligible real serialized items into
Walter's 80-lot virtual market or Ruth's separate 40-lot kitchen ledger. When an
existing infrastructure procurement need matches eligible native surplus, use
registered physical storage or the clean water reserve first. No generated
substitute for ordinary deliveries. Require actual removal/transfer before
credit; receipts prevent repeat employment payment. Uncertain transfers remain
review-only and are not listed for sale. Reserve one market slot during active
commercial expeditions. Old shop stock retained.
```

```
- Demand-driven field expeditions: low stock target 4 weapon lots and 12 supply
lots; existing 2:1 rotation when both low; stop new commercial expeditions when
both targets met. Regional workers or visitors lacking surplus can accept low-
stock expeditions; after two completed ordinary procurement jobs, next suitable
worker can take a field job. Kitchen ingredient shortage takes priority over
ordinary commercial work when compatible ingredients are carried. Essential
infrastructure work still prioritized. Keep one offsite expedition, two local
lanes, four visitor slots, 12 loaded body budget and level-based search times.
- Commercial route: registered employment board -> Morgan or board fallback ->
expedition -> physically reach upstairs storage (13776,6686,1) -> return to
Morgan or board fallback for final report and credit. Walter approval is
automatic after verified report, not a mandatory physical visit. No merchandise
listed or reward paid at storage arrival alone. Preserve existing in-flight
field contracts; old paid deliveries are not reprocessed.
```

```
- Ruth's kitchen ledger works before utility shutdown and regardless of
Rebuilding Civilization stage. Prefer ingredients when fewer than 12 ingredient
lots are held. Use native surplus for edible items (native protection of two
food items and one drink); bounded supplemental scan for non-ready recognizable
ingredients (rice, raw meat, potatoes, vegetables, grains etc.) excluded by
native surplus. At most 96 inspected inventory entries and two nested levels per
existing offer probe; keep last raw ingredient if fewer than two ready foods.
Reject rotten, burnt, poisoned, purchased, marked cargo and protected/equipped
items. Native Food metadata plus conservative name matching; not every modded
ingredient is recognized. Caps 40 total, up to 32 ingredient and 16 non-
ingredient lots; no infinite food guarantee. Ingredients held for future
cooking; only safe recognized portable goods added to existing takeaway menu.
Perishable stock ages using saved timestamps, invalid lots older than 24 hours
can expire on vendor sweep; not refrigerated. Native serializer preserves age
and supported metadata; reject known mixed fluids. Existing generated packaged
```

```
menu is a temporary fallback, no cooking/ingredient consumption in this build.
- Purchases from Walter and Ruth (players and NPCs) tagged as ineligible for
future paid employment handovers. Tags persist through native LOS serialization
where supported; pre-upgrade purchases, third-party item transformations and
crash-atomicity cannot be fully guaranteed. Food payment is now value-dependent
(60% of provisional resale valuation, minimum $1), with XP 1.5x payment rounded
down, minimum 1. Market non-food handover pay and resale values otherwise
unchanged; full balancing later. Walter player-sell sink unchanged.
- No global world scans added. Kitchen vendor offer reconstruction cached for
ten game minutes, invalidated on confirmed stock changes, purchase revalidated.
No changes to native mods, wardrobe or normal map. No visual UI redesign.
Cooking, dine-in enforcement for both players and NPCs, utensils, preparation
and electricity/water integration deferred to 3d.2.
```

```
- Offline using LuaTeX Lua 5.3.6: 106/106 Lua files parsed; 605 employment
assertions (30 new pre-shutdown ingredient checks), 65 market, 34 canteen, 301
wardrobe, 13 recovery, 48 regional recruitment, 10338 UI, 141 water, 233 staff
inventory assertions. Mocked APIs only. Real native routing, raw food
identification, source serialization, shop rendering and performance need
gameplay verification.
```

```
CURRENT WORKING ROADMAP (supersedes historical entries below)
Public release: TBA / To Be Decided. No fixed date or version; private
development continues independently of release. Personal and authorized close-
friend testing only; no redistribution, public uploads, mirrors or link sharing.
Respect third-party permissions and licenses. Original source mods remain
required dependencies. No promise of release until author permissions and
readiness are resolved.
```

```
1. dev.18.9e.3c.4 — Accepted baseline; stuck recovery watch list.
```

```
2. dev.18.9e.3d.1c — Hybrid procurement and three-board depth pilot; CURRENT
gameplay testing.
```

```
3. dev.18.9e.3d.2 — Canteen kitchen and dining service: ingredient-based
preparation, native cooked meals and prepared drinks, moderate prices, clean
water and cooking power, native NPC consumption, serving utensil cleanup. Both
players and NPCs must consume canteen-owned dine-in meals at the HUB dining
area; no takeout, container transfer or base storage. Only tagged purchased
meals restricted, independently cooked food unaffected. Portable packaged
foods/drinks remain takeaway. Kitchen procurement and operation available before
infrastructure shutdown as well as after; use native utilities before shutdown,
verified restored utilities or suitable cooking source after. Preserve finite
stock and personal reserves.
```

```
4. dev.18.9e.3d.3 — Automated kitchen replenishment assignments using the
existing Employment Board; integrated economy regression, food freshness, stock
and prices, persistence and performance.
```

```
5. dev.18.9e.4 — Construction logistics and physical road clearance.
```

```
6. dev.18.9e.5 — Grounds maintenance, sanitation and corpse disposal.
```

```
7. Trader relocation — six of seven surveyed houses.
```

```
8. Final HUB Phase — autonomy, optimization, population expansion and
stabilization.
```

`9. MANDATORY New LOS Version Compatibility.` 

```
10. Post-compatibility complete LOSPDA UI redesign, including Walter and Ruth;
preserve Floating HUD layout with minor adjustments only.
```

```
11. Legacy Technology — hybrid generator, groundwater well, advanced purifier,
Recon drone/control station (full map and accepted mission markers inside PDA
Recon tab only; vanilla M untouched).
```

```
12. Story Finale — Legacy of Civilization, relocated after UI redesign and
technology development.
```

```
13. Regression, balancing and ongoing development; separate public release
decision TBA.
```

```
HISTORICAL BUILD RECORDS (previous plans superseded by current roadmap)
```

```
v1.1.0-dev.18.9e.3c.4 — Wardrobe suitability and faster worker recovery
(private)
- 3c.3 user marked all 25 checklist items complete, with exceptions: male
```

```
bandeau, one guard visually lacking trousers, low natural commercial throughput,
trapped worker and uncertain concurrent job observation. Console shows all eight
spring, winter, next-year winter, summer and restored live calendar wardrobe
passes. Two completed market supply deposits: NPC 886 Base.WireStack and NPC 815
GunsOfTienPost93.545x39_Carton_7N22, each $85/50 XP; 815 and 1024 explicitly
AUTO FIELD; 1024 later failed walk_timeout. Weapon completion and sale/reload
verified by player report, not independently in supplied logs. Water NPC 874
completed after power NPC 235 assigned; both completed. FPS stable per user. Six
LOS 1993 Survivors Patch LOSKite_Knock.getBuilding null, four Starlit Library
Clothing.DoTooltip null ItemVisual, twenty Survivor PDA lookup formatting
exceptions; no direct LOSPDA stack identified; indirect interactions not ruled
out.
```

```
- Wardrobe policy 4: classify bandeau as female-specific; never select bandeau
as everyday top for anyone; male staff cannot select it in any slot. Reject
groin-only pants and obvious underwear/hosiery substitutes, require recognizable
trouser names for guards, avoid guard/dispatcher sandals/flip-flops/slippers.
Revalidate core coverage from actual planned and equipped items, recheck
candidate compatibility after item construction, repair missing/unsuitable core
clothing on existing staff sweep, preserve suitable pieces in same season. Exact
top/pants/shoes item IDs logged. One migration for all eight when loaded/calm;
marked or ambiguous gear remains protected; name/coverage heuristics cannot
guarantee third-party visual rendering. No new catalogue passes or physical
stock scans.
```

```
- Same-record HUB recovery threshold 90 -> 30 real seconds of insufficient
movement. Include explicit ground-floor travel for active board/desk/market
storage/report contracts even when path enqueue fails. Preserve active
job/token/start time and restart its walking deadline; existing safe outdoor
recovery squares, cooldowns, one recovery per sweep,
```

```
hostile/companion/vehicle/combat/medical/trade/sleep exclusions remain. No
changes to utility or market payout logic. Native map reachability remains live-
test requirement.
```

```
- Commercial economy decision pending user approval: recommend hybrid of
ordinary surplus handovers as stock and supplementary off-site expeditions, not
removal of expedition engine (essential infrastructure procurement still needs
it). Proposed one-time source receipt/provenance and NPC seller exclusion for
resale, actual inventory debit before credit, no synthetic duplicates, stock
caps, low-stock priority and bounded rotation. Proposed route board -> Morgan
(or board self-service) -> expedition -> storage -> Morgan (or board self-
service); Walter approval should be virtual or station fallback, not a second
mandatory physical NPC encounter. No scheduling, route, market stock, UI, or
pricing redesign implemented in 3c.4.
```

```
- Offline Lua 5.4: 105/105 Lua files parse; 301 wardrobe, 13 recovery, 570
employment, 59 market, 48 recruitment, 141 water, 233 inventory, 10335 UI
assertions in executed suites. Mocked APIs; verify actual in-game visual fit,
pathing and performance. No original source mods edited.
```

```
CURRENT WORKING ROADMAP (supersedes older historical roadmap entries)
Public release: TBA / To Be Decided. No fixed version or deadline. Continue
private development, possibly beyond v1.1 or v2.0, pending Survivor PDA author
response, permissions/licenses and release readiness. Original public v1.0.2
remains frozen. Personal and authorized close-friend testing only; no
redistribution, public upload, mirrors or sharing download links. Respect
original mod licenses and author permissions; original mods are separate
dependencies. Teasers may show original LOSPDA features without promising
release.
```

`1. dev.18.9e.3c.4 wardrobe suitability / stuck recovery gameplay; decide hybrid market scheduling and routing.` 

```
2. dev.18.9e.4 construction logistics and physical road clearance.
```

```
3. dev.18.9e.5 grounds maintenance, sanitation and corpse disposal.
```

```
4. Trader relocation to six of seven surveyed houses.
```

`5. Final HUB phase: autonomy, performance, population expansion and stabilization.` 

`6. MANDATORY New LOS Version Compatibility: adapt native dialogue/radio/hooks and regress saves.` 

```
7. Complete LOSPDA UI redesign (Dispatch, Journal, all other LOSPDA interfaces
including Walter; preserve Floating HUD layout with minor adjustments only).
```

```
8. Legacy Technology development: proposed hybrid generator, groundwater well,
advanced water purification station, Recon drone/control station. Recon map in
PDA Mission Journal only: full view and active mission markers; vanilla M map
remains unchanged. Prefer cached event-driven markers, no continuous global
scanning; verify map API separation and custom asset integration before
implementation.
```

```
9. Story Finale — Legacy of Civilization (original dev.18.9e.6 deferred until
after UI redesign and technology development): final ceremony, story unlocks and
player settlement gameplay rewards. Exact version/values TBD.
10. Full regression, balancing, continued feature development. Public release
decision separate and TBA.
```

```
v1.1.0-dev.18.9e.3c.3 — Optional seasonal layers and entry-level field
employment (private)
```

```
- 3c.2 gameplay: all four regression checks passed (simultaneous
water/generator, recruitment, staff health/weight, FPS); ordinary supply
delivery works; Walter Buy stock UI opens but stock is empty. Preview reached
14610 definitions and applied 1/8. NPC 1019 issued 8/retired 6; NPC 1018
deferred no compatible outer, NPCs 1020/1016/1021/1022/1023/1017 deferred no
compatible head. No accepted commercial expedition or deposit in supplied logs;
four NO SURPLUS visits. LOSPDA logs confirm NPC 233 ordinary ammo delivery $8/8
XP. Native LOS getBuilding null, external PDA formatting and missing tile errors
remain external/unconfirmed.
```

```
- Wardrobe policy 3 retries migration once for all eight permanent residents
when calm and loaded. Top, pants and shoes remain mandatory; winter head, hands,
outer and other layers are optional. Try compatible cold outer first, then mild
outer, otherwise retain a healthy compatible old civilian layer where native
slots permit. Guard military helmets are not retained through this fallback.
Missing outer/head/hands logged as optional-missing; no false claim of thermal
protection. Native transaction, protection, rollback and calendar semantics
preserved. Marked or ambiguous equipment may remain; no forced strip, no extra
catalogue passes or storage scans.
```

```
- All eligible level-one and above survivors may accept offsite fieldwork.
Search duration: level 1 = 3 game hours, level 2 = 1.92, level 10+ = 1.30 using
existing capped speed perk. Existing active contracts keep their saved durations
and rewards. Cleaning keeps level 2; utility invitation preference for
experienced workers remains. Ordinary surplus work still available. Regional
recruits with matching saved invitation/native home can use homes up to existing
8000-tile invitation cap, instead of being excluded at 1800; uninvited visitors
retain local limit. Debug force now participates in priority offer routing; no
additional scans, capacity or field slot changes. Commercial
stock/price/drop/credit unchanged.
```

```
- User explicitly deferred all LOSPDA UI redesign until AFTER New LOS Version
Compatibility (post-compatibility Dispatch and Journal redesign expanded to all
LOSPDA UI including Walter, employment board,
```

```
trader/mission/request/relationship/office screens); preserve floating HUD
layout, only limited adjustments if needed. This build updates inaccurate field
eligibility text only. No new visual redesign. Roadmap: finish wardrobe/market
gameplay tests, then 18.9e.4 construction/road clearance, .5 grounds/sanitation,
.6 story/rewards, trader relocation, Final HUB, mandatory New LOS compatibility,
full UI redesign except floating HUD, final regression/release. Public v1.0.2
remains frozen.
```

```
- Offline executed under Lua 5.4: 105/105 files parsed, 288 wardrobe assertions,
570 employment including automatic level-one regional supply and forced weapon
complete lifecycle, 59 goods/market, 10338 UI, 48 regional recruitment, 233
staff inventory, 141 water. Mocked APIs only; in-game clothing fit, thermal
behavior, NPC travel, deposit and purchase require gameplay tests. No original
source mods modified. See DEV_110_DEV18_9E3C3_TESTING.txt.
```

```
v1.1.0-dev.18.9e.3c.2 — Settlement wardrobes and expedition market (private)
- 3c.1 user confirmed 6/6 guard stability and 3/3 regression checks, including
parallel generator/water employment and no FPS drop. Preview commands accepted
```

```
but no issuance logged. Catalogue prewarm now progresses independently of calm
staff eligibility, with bounded 128 definitions/24 probes per existing service
step, readiness and applied-staff diagnostics, same-hour preview retries.
Calendar and temperature override are wardrobe-only; use disposable save; wait
for catalogue ready and applied 8/8 before switching; actual weather remains
unchanged. December/January share a winter key.
```

```
- Policy 2 migrates eight staff once when safe; generated wardrobe only, no
physical garment-stock scan/withdrawal. Four permanent guards use
civilian/workwear-biased seasonal garments, remove ordinary worn helmets and
military uniform layers when safe, retain torso armour/plate carriers,
backpacks, weapons, marked and attached equipment. Unknown/conflicting gear is
left alone. Explicit gender metadata/name heuristics, unisex fallback; no
universal guarantee for third-party items. Guard Care remains wardrobe-managed.
Existing loose wardrobe stock remains untouched.
```

```
- New automatic expedition rotation: two supply jobs then one weapon job, one
serialized compatible item per assignment; $85/50 XP and $100/60 XP
respectively. Existing accepted legacy clothing/supply contracts remain
supported; no new clothing missions; pending offers migrate. Essential
water/fuel/repair procurement remains physical and prioritized. Existing 4
visitors, 12 body budget, two local lanes and one offsite expedition unchanged.
Catalogue bounded at 256 definitions per existing employment tick, 32 runtime
probes per generation. Only useful qualifying installed items, >=70% condition
when applicable, native serializer roundtrip. No NPC physical market cargo;
actual return and desk/board report then loaded upstairs drop area 13776,6686,Z1
within 1.5 tiles; virtual stock and once-only credit only after arrival.
Failed/ambiguous transfers remain review-only. Cap 80 single-item lots, pauses
new market jobs while full.
```

```
- Walter Hayes goods counter now offers Buy stock and Sell items. Existing sale
quotes unchanged; buy = ceiling(1.6 x existing valuation), bank only, one lot
per purchase, validate stock/condition/proximity/inventory capacity and exact
insertion before debit. Player-sold goods remain existing sink, not expedition
stock. No native item price balance or crash-atomicity guarantee; incompatible
items remain unsold. No original mods modified.
```

```
- Executed offline: 105 Lua files parsed; 232 wardrobe, 563 employment
(including reconstructed legacy saved-contract fixtures and both new market
lifecycles), 59 goods/market, 10338 existing UI, 48 recruitment, 233 staff
inventory, 141 water assertions. New market panel native rendering, real
routing, real inventory APIs, third-party garment fit and device performance
require gameplay verification. See DEV_110_DEV18_9E3C2_TESTING.txt. Next 18.9e.4
construction/road clearance, .5 grounds/sanitation, .6 story/rewards, trader
relocation (six of seven surveyed houses), Final HUB optimization, mandatory New
LOS Version Compatibility, post-compatibility Dispatch/Journal redesign, release
prep. Public v1.0.2 frozen pending LOS update.
```

```
v1.1.0-dev.18.9e.3c.1 — Guard wardrobe ownership / season preview (private)
- 3c gameplay: 13/18 checks passed (A 8/8, B 1/5, C 4/5); 4 pending, one guard-
specific repeated appearance issue. Main console records all eight 1993:summer
issues, 44 issued / 35 retired, zero stock used in those entries, catalogue
14,610 definitions. Later Guard Care re-equipped four guards
(1017,1021,1022,1023) with three items apiece on restream. No repeated wardrobe
issue logged in this capture; actual cause of every visual change not proven.
Stable rollback 3b.2 with matching backup; 3c largely accepted but not stable
yet.
```

```
- Guard Care stops its entire legacy clothing/armour kit reissue after a
permanent Fitzgerald guard has a saved wardrobe key or review flag; new guards
without managed wardrobes and non-HUB guard behavior retain old kit
initialization. Existing protective gear, rifle/ammo issue, staff protection,
native acute thermal response and inventory safeguards unchanged. Missing armor
is not automatically replenished by legacy Guard Care once managed. No forced
cleanup/reissue on upgrade; existing displaced garments may remain until next
eligible replacement; do not purge arbitrary loose gear. No change to existing
native clothing offer suppression or other staff.
```

```
- Debug-only single-player right-click LOSPDA DEBUG > Staff wardrobe tests:
March, June, September, December, January of same winter, next preview year,
```

```
inspect, restore live. Session-only calendar and base wardrobe mode override;
real game date, weather, temperature, utility shutdown and work timers
untouched. Preview garments and history are real persisted inventory/record
changes, use a disposable backup; restoring live calendar may issue again.
December and following January share key; do not reroll by toggling month. Same
bounded staff sweep and transactional safety retained. No force equip while
busy; no extra per-tick catalog scans. Preview checks outfit selection, not
native winter physiology or natural sustained weather.
```

```
- Latest LOSPDA log records water NPC 1050 assignment, then unload/expiry
cancellation; simultaneous generator+water not verified. Admission paused at 4.1
ticks/s, resumed at 21.3; guard weight above capacity despite near-full health,
retain for Final HUB review. External PDA formatting errors, vanilla climate
simulation NPE and missing map tiles noted; no directly attributable recurring
LOSPDA Lua exception found. Prior single expedition/interruption and NPC 1025
payment watch remain open.
```

```
- Executed offline validation: 104 Lua files parsed; 199 wardrobe/guard/preview
assertions (114 existing + 85 new); 526 employment, 10338 UI, 48 regional, 233
staff inventory, 141 water. Native gameplay/rendering/thermal/performance still
unverified. No source mods edited. See DEV_110_DEV18_9E3C1_TESTING.txt. Next:
finish wardrobe tests, then 18.9e.4 construction and physical road clearance,
18.9e.5 grounds/sanitation, 18.9e.6 story/rewards, trader relocation, Final HUB
stabilization and optimization, mandatory New LOS Version Compatibility, post-
compatibility Dispatch/Journal redesign and release prep. v1.0.2 remains frozen
pending LOS update.
```

```
v1.1.0-dev.18.9e.3c — Seasonal permanent staff wardrobes (private)
- Baseline 3b.2 accepted with 14/16 gameplay checks: regional recruitment and
independent water/general work verified. Single field expedition and isolated
interruption remain pending natural gameplay verification; NPC 1025 payment
after confirmed transfer remains a watch item. No utility, employment or
recruitment logic changed.
```

```
- Eight permanent Fitzgerald staff only; exact registered office slots, loaded
live body, calm, awake, no ongoing timed action, trading/talking/combat or medic
response. Existing traders, companions and visitors retain native behavior. On
first eligible load and each new calendar season select an appropriate outfit
from installed native Clothing metadata; recognize compatible modded item
definitions without dependencies, reject unknown/special slots, cosmetic items,
invalid coverage, poor condition, missing insulation/protection data and
tactical gear conflicts. Calendar uses zero-based game month; December–February
share December year. Role-biased choice, prefer a different garment from
previous same season when possible; no guaranteed distinct outfit if
alternatives absent. Saved native record history and issue markers preserve
result on reload.
```

```
- Hybrid: eligible unmarked clothing from designated upstairs stock at 13776–
13777,6685,Z1 first (skip native player-marked storage); missing compatible
garments can be issued from installed catalogue. Stage and verify replacements
before retiring prior ordinary worn garments or own obsolete issued pieces;
never purge arbitrary loose clothing, gifts, favorite/marked items, armor,
attachments, backpacks, weapons or trader stock. Native slot conflict checks and
readback, rollback on failed equip; if ambiguous, flag NPC review and do not
repeat destructive action. Use native Records.capture and resetModelNextFrame;
original mod source unmodified. Issued clothing excluded from native
surplus/kept trade and add-on merchant quote; no claim all third-party transfer
paths are covered.
```

```
- Session catalogue discovery only on demand, 128 script definitions and 24
detached item probes maximum per real-second service step, cached until game
start. Existing office reconcile cadence reused; hourly staff sweep, max one
replacement per real-second step. Weather sampled every six game hours with two
matching samples and 24h between climate adjustments; retain suitable layers
during same-season changes. Daily condition inspection of worn issued garments;
replace damaged compatible items when safe. Native acute thermal response
remains available (moodle level >=2); unknown thermal APIs fall back to native
behavior. Seasonal wardrobe is not guaranteed protection from all
damage/temperature extremes. No new assets.
```

```
- Executed offline validation: 104 Lua files parse, 114 wardrobe assertions
(catalogue budget, stock issue, years/seasons, protection, rollback, cold snap,
condition repair, reload, trade), 526 employment, 10338 UI, 48 regional, 112
slots, 429 priority, 141 water, 32 chores, 1847 HUD, 181 electricity, 66
district, 139 planner, 454 lighting, 33 world safeguards, 233 inventory, 51
dispatcher, 37 merchant, 20 medic. Mocked native API only; actual slot/visual
persistence, modded garment coverage, thermal behavior and performance require
gameplay verification. See DEV_110_DEV18_9E3C_TESTING.txt. Next construction
logistics after wardrobe acceptance; subsequent sanitation, rewards, trader
relocation, Final HUB, mandatory LOS compatibility and post-compatibility
Dispatch/Journal redesign unchanged.
```

```
v1.1.0-dev.18.9e.3b.2 — Regional recruitment expansion (private)
```

```
- 3b.1 player verified 10/19 checks, including all cookware procurement checks.
Log confirms NPC 157 deposited Base.Pot and received $65/40 XP once. NPC 874
generator verification and NPC 886 water assignment logged separately; parallel
gameplay not yet confirmed. Ten debug invitations found no eligible survivor
with 1/4 slots occupied.
```

```
- Automatic and debug recruitment use a shared adaptive range: 1800 tiles local,
then 4000 regional, then 8000 extended. Wider search uses one pass over existing
native saved records only when no local candidate qualifies, preferring the
closer ring, then existing supply-level ranking and distance. No force loading,
fabricated NPCs or direct relocation. Local occupancy and recovery scan stays at
1800. A fallback to native Records.near exists if Records.all is unavailable.
Empty searches still use the existing three-game-hour interval; one invitation
per successful check. Debug diagnostics report counts by ring, and repeated
identical empty summaries are suppressed in ordinary logs.
```

```
- Invitation lease remains 48 game hours locally; beyond 1800 add 24h per
additional commenced 1800 tiles (max 144h at 8000). Existing routes retain saved
deadlines, and expired routes use existing native return-home cleanup. Four
visitor reservations, 12 loaded-body budget, 350-tile player proximity,
performance admission, eligibility and 48h invitation cooldown remain;
explicitly exclude already reserved and native-frozen stored records. Distant
inbound reservations can temporarily occupy a slot without a body at the HUB. No
guarantee of arrivals if records are ineligible or native travel fails.
- No changes to water/power work, work concurrency, field expeditions, storage
pathfinding, or offscreen local production. Uncommitted water jobs cancel on
unload/expiry; physical jobs require loaded facilities; existing simulated field
search may continue offscreen. B5 progress retained. No original source mods
changed.
```

```
- Executed offline validation: 103 Lua files parse; 48 regional recruitment
assertions; existing 526 employment, 112 visitor recovery, 10338 UI, 141 water,
32 chores, 429 priority, 1847 HUD assertions passed. Native long-distance travel
and performance require gameplay checks. See DEV_110_DEV18_9E3B2_TESTING.txt.
```

```
v1.1.0-dev.18.9e.3b.1 — Parallel local work pilot / essential cookware
procurement (private)
```

```
- 3b player completed 34/35 checks; missing equipment procurement outstanding.
Logs show NPC 157 and 874 each purified 30 L and received $50/35 XP and $35/25
XP, respectively; NPC 875 cancelled on power loss. At 28.59 L clean water, zero
cookware generated water_kit but urgent=false, so normal level 2+ field
eligibility applied. Zero verified cookware now qualifies as essential level 1+
procurement; emergency drinking water below 10 L still has first priority when
available. Existing field home, safety, cargo, storage and single-expedition
requirements remain.
```

```
- Pilot two simultaneous local work lanes: one purification worker and one
general worker (generator maintenance, ordinary employment, cleaning or field
acceptance/hand-in). One field expedition may run offsite concurrently. Do not
allow two purification shifts or multiple generator workers yet. Each lane has
independent saved ownership; active legacy water job migrates to waterWorker,
release and visitor lease guards recognize both lanes. Water worker reservation
is not stolen on expiry before cleanup. No changes to fluid conversion,
generator servicing, actual oven state, payments, visitor cap (4), body budget
(12), or native LOS navigation. Existing work priority and one contract per
```

# `visit retained.` 

```
- Both operations dashboards and employment board read active lanes. Native
pathing logs show NPC obstruction but do not isolate clean-reserve approach
issue; no path changes. Observe actual concurrency/FPS before further increases.
No original mods modified.
```

```
- Executed mock validation: 103 Lua files parsed; 526 employment assertions
(parallel power + water, ordinary work alongside water, lane exclusion,
migration, level-one pot procurement full lifecycle), 10338 UI assertions
including two-lane snapshot; 141 water, 32 chores, 1847 HUD, 112 slot, 429
historical priority, 454 lighting, 139 planner, 66 district, 33 world safety,
216 briefing, 51 dispatcher, 233 staff, 20 medic, 12 native power. Two
historical standalone power registration fixtures (9E3A_POWER_REGRESSION and
9E2B4_POWER) fail assertion 16 in both untouched 3b and this build; old fixture
expects pre-district registration; not claimed passing. Actual game navigation,
two-lane performance and equipment procurement require gameplay verification.
See DEV_110_DEV18_9E3B1_TESTING.txt.
```

```
v1.1.0-dev.18.9e.3b — Autonomous Water Operations / B5 (private)
- Stable rollback 3a.2f; 24/24 required gameplay checks accepted, 4 visitor cap
retained; two optional pre-shutdown checks still pending. B5 now active after
B4, requires first verified NPC purification deposit then report to Morgan. B1–
B4 and A1–A5 preserve prior state; B5 historical, no recheck after outages.
Construction remains development-locked. Both dashboards show water work,
reserve target, progress, last output, review state and field jobs; HUD story-
only.
```

```
- Shared existing local worker and field expedition limits. Worker walks to
actual registered rain source (including Z1 when native path exists), most
capacious loaded equipment storage, powered stove and safe reserve; 2 game-hour
simulated shift with presence and power checks, no actual stove activation,
cookware moves or heating. Two cycles, max 60 L, actual capacity of selected
kit, source and destination limits. Start below 30 L, emergency below 10 L,
refill latch to 60 L. Commission first shift allowed above 60 if space. Bounded
8h local job, 150s walk timeout renewed while processing; no progress during
long gaps, cancel uncommitted job on unload, retry/cooldown and alternate route
targets. No invented rain or generator fuel consumption; native drinking/washing
remains. Native grid or generator power accepted. No fire immunity changes.
- Debit actual pure native TaintedWater, verify source, add pure native Water,
verify credit. No mutation for mixed/unknown/unsafe destination; unresolved
partial/ambiguous writes freeze water automation for manual review (no retry);
rollback attempted only for verified zero credit. Same transaction supports
clean water procurement and player hand-in. No guarantee of atomicity in native
crash. First successful deposit records B5 evidence; one-time NPC bank/XP on
report. Normal $35/25XP, emergency $50/35XP. Critical generator work
prioritized; critical fuel supply can outrank water, ordinary work behind
utility offers; no preemption of accepted jobs. Four visitors, 12-body budget
and performance safeguards unchanged.
```

```
- Existing timed simulated offscreen field expeditions may generate one
compatible installed portable clean water vessel (1–10 L) or compatible cookware
item, verified native cargo and serialized fluid. Clean water deposited into
safe reserve on desk/board hand-in, empty vessel kept by NPC; cookware stored in
registered kit. $85/50XP water, $65/40XP equipment. Player chores after B4: 5 L
pure clean water (container retained, partial capacity rejected), one cookware
item; actual handover, favorite/equipped protected, daily existing contract
cycle. Emergency level 1+ field, otherwise level 2+. No new dependencies/assets,
optional tablets, wells, LiveWater (approval pending), plumbing, farming and
standalone map remain ideas, not implemented. No source mods changed.
```

```
- Offline validation executed: 103 Lua files parse; 141 water/registry/transfer
assertions, 482 integrated employment incl 429 prior power/ordinary checks and
53 new water/field tests, 32 player chores, 1847 HUD, 10335 dashboard/Dispatch
including repeated geometry, 66 district, 454 lighting, 139 planner, 112
visitor, 33 world safeguards, 181 electricity, 216 briefing, 233 staff, 51
dispatcher, 12 native power, 20 medic. Older B5-locked UI fixtures superseded by
3b variants. Mocked APIs only; full in-game water transfer, rooftop routing,
time compression, field equipment return and performance still require
```

# `verification. See DEV_110_DEV18_9E3B_TESTING.txt.` 

```
v1.1.0-dev.18.9e.3a.2f — Fresh-save regression / public HUB safeguards (private)
- 3a.2e fresh-save checks 9/9 accepted; logs confirm Morgan power-first
briefing, A1–A5 and B1–B4, 3 ordinary jobs before first emergency, 2 power
maintenance jobs and 8 staff in last add-on snapshot. Native Clarke household
dug and sowed 8 furrows. 60 external Survivor PDA lookup exceptions across three
starts; no LOSPDA stack-frame references identified. User identifies separate
Alt+A crash; no crash diagnosis claimed.
```

```
- Light switch management no longer depends on haveElectricity alone: accept
native square hasGridPower or haveElectricity; no artificial power, no story
gate. Ordinary job priority already independent of story acceptance, verified by
source, logs and new pre-commissioning test; retain A4 maintenance unlock. Trial
admission 4 visitors / 12 loaded bodies (global admission count), existing
performance pauses and reservation protections retained. Not a guaranteed four
simultaneous bodies; no increase to worker concurrency.
```

```
- Planner keeps structural map edges but walls/doors/windows are never
selectable objects; container beside a wall selects the actual container. Rain
collectors can be outdoors on Z0 or Z1 inside Central HUB, with native
collector/indoor-outdoor validation unchanged. Generators remain Z0 outdoors; no
roof access/pathfinding guarantee. B5 remains pending. Add planner instructions
to every tracked infrastructure objective, A5 explicitly register any new
generator.
```

```
- HUB-only native LOS Settle.update owner iterator exclusion and Settle.step
guard for non-player households/permanent office staff; no native files changed,
no deletion of existing plots. Native household settlement growth/boarding and
greeting in the excluded households also stop; preserve player faction,
companions and other regions. Hook is limited to native settlement routines, not
a blanket block of all possible third-party farming.
```

```
- First-inspection native IsoDoor unlock within fixed HUB X13568..14079
Y6545..6911, on streamed squares plus bounded fallback around player (64 reads
per 500ms, max 2048 queued candidate squares, 2s delay). Persist marker on door
after successful verification, do not re-unlock later player relocks. No forced
loads, no IsoThumpable/player-built door edits, no padlock edits, no
opening/repairing/smashing. Native random generation after inspection may still
lock/break doors; live test needed. Entire HUB original map doors including
future trader premises as encountered, not distant existing trader sites. Back
up prior save: first inspection may unlock existing native doors not previously
marked.
```

```
- Dispatch Standard/Premium warning: stay near marked LOS storage as arrival
approaches, container must be loaded. Clear separate header alert and in-person
Premium posting refusal; no courier backend changes. Native unloaded
storage/visitor expiry remains possible. PDA Dispatch and Mission Journal 2.0
redesign explicitly deferred until after New LOS compatibility.
```

```
- Deferred separate fresh-world initialization: safe one-time vanilla loot
clearing without touching deposits, NPC job stock or player property, and
reliable native random-story/seed damage prevention before world generation.
Neither feature implemented; no inventory purge, no window/door reconstruction
or indestructibility. Native crop jobs, optional plumbing, seasonal staff
wardrobes retained as future tasks.
```

```
- Offline: 101 Lua parse, 33 native settlement/door assertions, 139 planner, 66
district, 454 lighting, 112 visitor, 429 priority, 181 electricity, 76 water,
9950 dashboard/Dispatch incl geometry, 1845 HUD, 216 briefing, 17 chores, 51
dispatcher, 233 staff inventory, 12 native power. Mocked engine only. Native
door load timing, pre-grid lighting, Z1 collector recognition, no new farming,
four-visitor FPS and native interface require gameplay confirmation.
```

```
v1.1.0-dev.18.9e.3a.2e — Morgan emergency briefing and planner terminology
(private)
```

```
- 3a.2d player accepts planner design and intends a fresh-save test; formal
planner regression remains pending. Use identical mission/registration role
labels in the planner, preserving colors and object rules.
```

```
- One-time per-character briefing: require an accepted electricity or water HUB
project (stage >=1 or completed), live awake Morgan, local player within one
```

```
tile on the same floor or in Morgan's office with him. Native shutdown unlock
and pinned mail alone never open it. No automatic mission acceptance. Existing
saved completed projects qualify if the character has not seen the briefing.
- Five scenarios selected from the existing utility detection timestamps: power
only, water only, same detection time, power followed by water, water followed
by power. Simultaneous means same recorded detection time; old saves or coarse
detection cannot prove exact outage order. No second welcome after first
display. Six pages: introduction, emergency, current utilities, physical table
planner, flexible construction, employment and operations. UI uses native 3D
character portrait when supported, otherwise text fallback. Check at most once
per real second near the local player; skip PDA/map; no additional area scan. No
changes to native utilities, mail behavior, mission acceptance, NPC jobs or
original mods.
```

```
- Offline: 99 Lua files parse, 216 briefing assertions including actual
R.Advance acceptance, 138 strict planner tests, 60 district, 181 electricity, 76
water, 9679 dashboard, 1869 HUD, 372 lighting, 427 priority, 110 visitor, 17
chores, 51 dispatcher, 233 staff. Native popup, portrait, room detection and
timing need gameplay verification. Water automation remains paused until
planner/fresh-save testing.
```

```
v1.1.0-dev.18.9e.3a.2d — Strict object filter and mouse map navigation (private
design build)
```

```
- Fix grass/bush/decorative sprites incorrectly treated as furniture in 2c.
Select positive native inventory container count or primary container, native
generator, or existing W.Collector validation for indoor/outdoor water vessels.
Generic CustomName/moveable properties are labels only, not eligibility. Exclude
ground/floor objects, trees, dropped inventory, corpses and characters. Walls,
doors and windows are inspect-only; generic thumpable decoration is not
automatically structural. Player-built floors remain visible background.
Ordinary non-container chairs/decorations and arbitrary fluid-only objects no
longer selectable; modded containers supported where native capabilities are
exposed. Existing facility registry and eligibility validation unchanged.
- Mouse wheel zooms around cursor (clamped at district edges); left click
selects, left drag pans after 5-pixel threshold, releases outside do not select,
interruption clears drag/capture. Header drag still moves window. Remove
directional and +/- map buttons, keep FIT reset and navigation hint. Role list
scroll remains separate. Cached redraw, 64 tile scan batch and 5s refresh
interval retained; no scanning while collapsed. No source mod changes or
gameplay/backend changes.
```

```
- User screenshot shows recurring require("RVHooks") failed warnings and 11 FPS;
source of warnings and live performance impact cannot be confirmed without
console/source trace. No new console requested for design iteration. Farming
deferred, water automation remains paused, stable rollback 3a.1.
```

```
- Offline validation: 98 Lua files syntax; 138 strict filter/navigation/registry
assertions (supersedes 3a.2c planner test); 60 district, 181 electricity, 76
water, 9679 dashboard, 1869 HUD, 372 lighting, 427 priority, 110 visitor, 17
chores, 51 dispatcher, 233 staff, 12 native power. Native mouse routing, object
recognition and FPS require gameplay verification.
```

```
v1.1.0-dev.18.9e.3a.2c — Central HUB infrastructure manager (private design
build)
```

```
- Player confirms registration/unregistration works in 2b; no new console or
formal checklist. Stable rollback remains 3a.1 with matching save backup. No in-
game performance claim.
```

```
- Remove add/delete/replace area UI and world marking inputs. Fixed Central HUB
map X13743..13798 Y6673..6713 Z0..1; hard outer HUB boundary unchanged. New
physical and planner registration uses central bounds. Previously saved custom
districts and their existing facility IDs remain intact and serviceable via the
registry; legacy facilities outside central can still be physically
unregistered, but cannot receive new registrations or be edited from this
planner. Restore default district coverage once if older replacement removed it.
No automatic structure demolition or deregistration.
```

```
- Only supported native furniture, modded objects exposing native
container/fluid/movable-name properties, generators, stoves and actual structure
```

```
objects can be selected. Ground and dropped inventory are not selectable.
Player-built structures and structural edges are inspection-only, not
infrastructure assignments. Native floor/wall background still needs bounded
scans; 64 tiles/tick, 5 seconds between complete refreshes, expanded only. Saved
facility coordinates indexed per pass, no broad facility marker reads on
irrelevant terrain; selected role validation cached until refresh or 5s; actual
selected object revalidated on commit.
```

```
- Direct register/unregister through the authorized desk session, even on
another floor, if the object is loaded, central, identity-matched and otherwise
eligible. Existing right-click proximity requirement retained. Session stays
open after each successful edit; map marker/selection updates immediately. Stale
objects, invalid roles, protected sites, branch locks, duplicate IDs and
unloaded objects rejected; moving an existing ID still requires original tile
inspection. Remote unregister rejects a moved marker whose saved coordinates do
not match. Opening PDA/map collapses and pauses, X ends session, return to
Morgan's actual table to reopen. No PDA planner.
```

```
- Future farming/food sale via resident jobs deferred: no farming, crop
designation or economy change. Water automation remains postponed until planner
acceptance. Visitor capacity unchanged. No original source mods modified.
- Offline: 98 Lua files parse, 132 new integration assertions using actual
rebuilding registry and mocked native UI/world; 60 district, 181 power, 76
water, 9679 dashboard, 1869 HUD, 372 lighting, 427 employment, 110 visitor, 17
player chores, 51 dispatcher, 233 staff, 12 native power. Prior 3a.2/2b planner
tests superseded by changed lifecycle. Native modded furniture detection,
loaded-square access, rendering and performance remain live-test items.
```

```
v1.1.0-dev.18.9e.3a.2b — HUB Planner visual refinement (private)
```

```
- 3a.2 user reports overall system working but UI unclear; no checklist sign-
off. Console: 20 existing Survivor PDA lookup formatting exceptions, no direct
planner stack trace identified. Fully verified rollback remains 3a.1 with
matching backup.
```

```
- Desk interaction now exclusively X13781,Y6686 or 6687,Z1 (both table tiles),
not chair X13782,Y6686,Z1. Both table tiles protected; existing staff chair
protection retained. Staff post, Operations and power coverage coordinates
unchanged.
```

```
- Larger 960x650 maximum (680x490 minimum, screen clamped) split layout: left
live map, Floor 1 Ground (Z0) / Floor 2 Upstairs (Z1), zoom wheel and +/- (1-
6x), Fit and directional pan; selected tile highlight uses same clipped world
transform as clicks. Shared endpoints rounded to reduce row seams. Right
selected tile details, same color-coded map markers and assignment rows,
scrollable legend with equipment and future construction roles. Dim choices show
validation reason when clicked. Actual object must still be loaded, nearby and
suitable; no remote edits or automatic registration of empty tiles. Multiple
objects on a tile cycle individually. Registered purpose comes from
authoritative facility record. Existing registration and unregister actions
close the session on success. Existing modal/draft behavior and independent
positions retained; zoom saved, pan transient.
```

```
- Add / Delete / Replace Area below map. Delete is explicit confirmed registry-
only transaction; cannot remove last district or strand previously valid
registered facilities. Overlap can retain coverage. Hard HUB bounds,
indoor/outdoor restrictions and branch locks unchanged. No demolition or
furniture deletion. No PDA planner. Dynamic loaded-world scan retains 64
tiles/tick and 5 seconds between complete refreshes; no background scan while
collapsed or in marking mode.
```

```
- Offline: 98 Lua syntax, 256 planner assertions (supersedes 3a.2 chair
fixture), 60 district, 181 power, 76 water, 9679 dashboard, 1869 HUD, 372
lighting, 427 priority, 110 visitor, 51 dispatcher, 17 chores, 233 staff, 12
native power. Mocked APIs; native fonts, zoom/mouse routing, actual context
targeting and floor rendering still need user verification. No gameplay backend
changes except safe district deletion and desk protection, no original source
mods modified.
```

```
- Keep water automation postponed until planner design accepted; next 3b
autonomous water, optional plumbing B6, seasonal wardrobes, construction,
sanitation, rewards, trader relocation, Final HUB and mandatory New LOS
```

# `compatibility, release.` 

```
v1.1.0-dev.18.9e.3a.2 — Physical HUB Planner / temporary tool (private)
- 3a.1 accepted by player: 22/22. New facility:22 independently serviced by NPC
1104; 2.775 L real fuel transferred, $35 and 25 XP once. Two uploaded console
archives identical; 20 external Survivor PDA lookup exceptions, no direct LOSPDA
exception identified. Stable rollback 3a.1 with matching save backup.
```

```
- Planner opens ONLY by context at Morgan desk 13782,6686,Z1, within four tiles
and a valid Camp office. Session is portable within fixed HUB territory;
collapsed badge preserves an unfinished draft, PDA/world map automatically
collapse and suspend editing. Restore manually after closing other UI.
Successful confirm/registration/unregistration closes the tool; explicit exit
discards draft. Death/reload closes session; committed district data and
independent window positions/floor selection persist in world registry. No PDA
or permanent HUD entry.
```

```
- Add or replace districts via world drag or context-menu two-corner selection.
Explicit confirmation; outer fixed bounds checked; invalid edits keep session
open; up to 12 districts, each 2–96 tiles per side, both Z0/Z1. Existing valid
facility registrations cannot be excluded by replacement. No destructive action
or native player base edits. No new district save until confirmation. Original
district and facility IDs retained. NPCs use the existing authoritative
registry.
```

```
- Dynamic loaded-world floor preview shows floors, walls, door/window edges and
facility furniture markers. Scan selected district/floor only while expanded in
overview, 64 tiles per tick, 5s between complete refreshes. Unloaded tiles dark;
no remote chunk loading. Select tile/object; nearby actual object can be
registered/unregistered using unchanged rules and identity checks. No remote
facility edits, no higher floors, no native plumbing yet. Map does not guarantee
NPC path reachability. Native mouse routing, world highlight, map visibility and
native structure recognition require gameplay test. No changes to
water/electricity maintenance or employment backend. Visitor cap three.
- Next: refine planner after gameplay, then 3b autonomous water; optional
plumbing B6, seasonal wardrobes, construction/sanitation, rewards, trader
relocation, Final HUB, mandatory New LOS compatibility, release.
- Offline: 79 planner assertions, 60 district migration, 181 electricity, 76
water, 9679 dashboard, 1869 HUD, 372 lighting, 427 employment, 110 visitor, 17
player chores, 51 dispatcher, 233 staff. Mocked APIs only.
```

```
v1.1.0-dev.18.9e.3a.1 — Infrastructure System 2.0 (private)
- 3a accepted 31/31 by player; manual water purification and B1-B4 verified.
Stable rollback 3a with matching save backup.
```

```
- Replace small mandatory registration rectangles with central district
X13743..13798 Y6673..6713 Z0..1. Absolute outer HUB bounds X13568..14079
Y6545..6911; no registration outside, including when a future district overlaps
the boundary. Original survey coordinates remain optional hints. New outdoor
generators/rain collectors ground floor only; indoor water reserves, electric
ovens, equipment/fuel storage ground or upstairs; legacy outdoor fuel storage
grandfathered at its original registered tile. Protected board/desk/clothing
tiles, grounds/disposal zones and defined central outdoor access strip excluded
as appropriate. This is a fixed initial district, not yet editable. No guarantee
of path reachability or complete road protection beyond explicit exclusions.
- Existing facility registry, IDs, story milestones, prologue and power
operation state migrate from Morgan character data to dedicated world ModData
LOSPDA_HubInfrastructurePlan. Old character copy retained for backup but no
longer authoritative. Migration initializes when character state first
available; native disk persistence and new-character continuation need live
verification. Unpowered stoves may register; B3 still requires at least one
powered stove. Move registration with original object marker only if former tile
loaded and no duplicate marker; otherwise explicit re-registration/cleanup
required. No broad scans; object validation on selected or registered tiles.
Existing indoor/outdoor native property required, unknown fails closed.
- Next 3a.2 physical planner ONLY at Morgan desk (13782,6686,Z1), saved district
editing clipped to HUB, dynamic loaded-world structural scan while open, floor
selection and facility assignments shared with NPC workers; no PDA planner, PDA
```

```
Operations remains read-only. Then 3b autonomous water, optional plumbing B6,
seasonal wardrobes, construction/sanitation, rewards, trader relocation, Final
HUB, mandatory New LOS compatibility, release. No automatic water operations or
graphical planner in this build.
```

```
- Offline tests: 97 Lua syntax, 60 district/world migration assertions, 181
power, 76 water, 1869 HUD, 9679 dashboard, 372 lighting, 427 priority
employment, 110 visitor, 17 player chores, 51 dispatcher, 233 staff. Mock APIs,
not live gameplay. Keep visitor limit three. No original source mods modified.
```

```
v1.1.0-dev.18.9e.3a — Water Independence / native inspection and preparation
(private)
```

```
- 2c.2 accepted by player: 15/15 including carried-over regressions,
disconnection/reconnection, physical board, PDA dashboard, servicing, lighting
and three visitors. Preferred rollback 2c.2 with matching save backup. No
population, electricity service, lighting, staff, employment payment or source-
mod changes in 3a.
```

```
- Unlock revised water branch on native water shutoff, keep pinned prologue and
all registrations. Story schema 4: existing B1/B2 stages retained, prototype B3
becomes station objective; previously completed prototype water marked
prototypeComplete with original completion time and reopened at B3 for missing
new prerequisites. Power achievements/operations untouched; construction still
development-locked. B1 three registered outdoor collectors, B2 at least one
indoor collector and 20 L combined native capacity, B3 at least one powered
indoor non-microwave IsoStove and separately registered indoor equipment storage
containing one usable cookware item, B4 at least 20 L actual clean water and no
unsafe/unknown registered indoor vessels. B4 completion records
facilitiesComplete/time and advances to deferred B5; story is not complete until
future autonomous operation. HUD tracks B1-B4 only, PDA story indicates B5
pending, no retroactive grant of autonomy.
```

```
- Registration zones: original outdoor 13753..13756,6678..6681,Z0 and indoor
13754..13759,6685..6689,Z0 with existing 3-tile tolerance and protection of
other surveyed sites. Station and equipment storage share the reserve footprint;
separate actual objects; outdoor/indoor native flags verified. Accept native
rain-capable world fluid vessels or known collector script with >=10 L capacity;
no arbitrary sink, ground item or forced plumbing. Register existing oven if in
valid area, otherwise place a suitable oven there. Supported initial cookware
list Base.Pot, Base.Saucepan, Base.Kettle with native fluid capacity and safe
empty/pure water contents; modded cookware compatibility can be explicitly
extended after native tests. Store cookware directly in equipment furniture,
return after player boiling. B4 accepts any actual clean water in reserve, no
provenance requirement, no resources consumed by verification. No mandatory
tablets/plumbing.
```

```
- Native read-only inspection: use fluid type string, purity, taint and poison
flags, actual amount/capacity; distinguish empty, clean, tainted, mixed,
unsuitable and unknown. Clean counted only for pure Water with explicit non-
tainted/non-poisonous status; TaintedWater recognized separately.
Unknown/unloaded not assumed clean. No artificial water, no native fluid writes,
no NPC oven switching, no manual water conversion shortcut. Existing LOS water
source drinking/refill/washing and vendor supplies remain unchanged; reserve
depletion by native NPCs is possible. No direct native household world-water
generator found in inspected SignsOfLife module. Need evaluate native
consumption and poison distinctions before automated B5.
```

```
- Shared dashboard adds ELECTRICITY/WATER tabs on both existing hosts. Water
shows clean reserve and untreated rain totals, individual collector/indoor
reserve cards with quantity/capacity bars, unsafe/missing/unloaded state,
powered stations, cookware count/capacity and manual-only state; independent
pages/compact layout; existing two-second read-only cache. No Operations in
mission HUD. Existing physical board coordinates and interaction unchanged.
Electricity content retained, may paginate differently due to tabs.
```

```
- 3b planned: physically targeted NPC collection/purification, timed simulated
boiling with real source/destination transfers and power/equipment checks,
drought/emergency procurement, player water chores, B5 verification. Tablets
emergency backup and plumbing optional future upgrade, not implemented. Seasonal
wardrobes, roads, sanitation, major rewards, trader relocation, Final HUB,
```

```
mandatory New LOS Version Compatibility and release unchanged. All quantities
provisional.
```

```
- Offline tests: 96 Lua files parse; 76 water assertions; 181 power regression;
9679 shared dashboard cumulative assertions (includes existing 2967 electricity
UI assertions); 1866 HUD; 372 lighting; 427 employment; 110 visitor; 17 player
chores; 51 dispatcher; 233 staff inventory; 12 native power. Mocked game APIs,
not actual game runtime. In-game compatibility of native stove, cookware,
collector fluid recognition and actual manual boiling/transfer must be tested.
Prior water-lock tests superseded by 3a variants. No original source mods
changed.
```

```
v1.1.0-dev.18.9e.2c.2 — HUB Operations Dashboard (private)
- Player verified 20/25 checks for 2c.1, all PDA, physical board, HUD migration
and story locks; remaining five gameplay regression checks pending. Latest logs
contain 20 external Survivor PDA lookup exceptions and six external sandbox
translation warnings, no direct LOSPDA exception found. Native log shows 1824 ms
frame stall; short UI session not a performance benchmark. Keep 2c as fully
gameplay-verified rollback; 2c.1 is UI-verified baseline.
```

```
- Shared dashboard follows user sketch: separate fuel and repair reserve cards,
generator panels with native fuel and condition bars, running/service/unknown
labels, persistent facility IDs and coordinates, right-hand paginated coverage
and work status. Independent generator and coverage pages; smaller windows use
compact tabs and cards; unavailable or partial readings explicitly labeled.
Optional native item icons with text fallback; no imported assets. Board
enlarged to fit dashboard while clamped to screen. Two-second read-only cache
retained. No backend, placement, lighting, employment, story locks or HUD
changes.
```

```
- Offline: 95 Lua parse; 2967 dashboard assertions including bounds, pagination,
5 generators, compact sizes and missing textures; 1860 HUD, 181 power, 372
lighting, 427 employment, 110 visitor, 17 chores, 233 staff inventory, 51
dispatcher. Older 2c.1 text-list UI test superseded. Mock APIs only; verify
actual PDA sizing, font metrics, icons, board rendering and remaining gameplay
regression checks. Roll back to 2c.1 with matching backup if UI issues arise.
```

```
v1.1.0-dev.18.9e.2c.1 — Dedicated HUB Operations / story-only HUD (private)
- 2c accepted 25/25 by player; all ten inspection points verified in console;
replacement facility:7 refuel 8 L, NPC 595 paid $35/25 XP once. Three-visitor
performance acceptable. Stable rollback 2c with matching save backup.
```

```
- Move permanent generator, reserve, active infrastructure service/field status
and power coverage into PDA Dispatch HUB OPS tab and independent physical HUB
Operations Board. Shared read-only, paginated status snapshot cached two real
seconds; partial/unloaded data explicitly labeled, no forced streaming. No
changes to electricity maintenance, lighting or jobs. HUD HUB Development
retains only active story objectives (including A5 requirements until
completion); legacy Operations selection migrated to HUB Story. Reserve Shady
HUB expansion for later.
```

```
- Physical Operations Board exact surveyed tile 13761,6705,Z0, same vanilla cork
sprite location_business_office_generic_01_7; one placement per save when
nearby, own placement key, never remove other objects, fallback context on exact
tile, closes when moving away. No dependency on PDA or Morgan for board viewing.
Existing Employment Board untouched. Actual mounting/appearance needs live test.
- Water and construction prototype branches development-locked via
R.BranchAvailable; native shutoff detection, pinned mail, registrations and any
saved stage retained. Cannot accept, advance or register new unfinished branch
facilities until deliberately enabled in their future phases; existing
registered objects remain intact and can be unregistered. No reset or
retroactive grant. Water-only notification does not create an actionable HUD
prologue while water branch paused.
```

```
- Future: revised Water Independence (3a/3b), seasonal staff wardrobe,
construction, sanitation, major story rewards/unlockables, Shady HUB deferred,
trader relocation, Final HUB and mandatory New LOS Version Compatibility before
release. Population remains 3 visitors, 11 loaded budget; no change to native
mods or exterior lighting support.
```

```
- Offline: 95 Lua files parsed, 284 shared status/board/PDA assertions, 1860
```

```
HUD, 181 power/migration/gate, 372 lighting, 427 employment, 110 visitor, 17
player chores, 233 staff inventory, 51 dispatcher. Mock APIs only; older water-
enabled and HUD Operations tests superseded by 2c.1 test variants.
```

```
v1.1.0-dev.18.9e.2c — A5 Power to the People / automatic Central HUB lighting
(private)
```

```
- 2b.4 accepted by player, all 28 checks; three visitors with negligible
additional perceived FPS loss. Keep three visitor admissions, one local worker,
one field worker and performance safeguards unchanged. Later population
increases conditional on measured performance and mandatory new LOS
compatibility.
```

```
- Story version 3 migration: old A4 completion retained as reservesComplete
(including original completion time); opens A5 only, leaves registrations,
operation state, NPC jobs and procurement chores intact. A4 continues to unlock
maintenance for new saves. A5 checks registered fuel storage, at least one
loaded running connected registered generator with fuel, and ten native
haveElectricity inspection points using existing survey, staff and gathering
anchors on both floors. No requirement to replenish A3/A4 quantities again.
Unknown/unloaded points block fresh verification, not previously earned
completion. Both utility stories must complete for new construction story
unlock; existing unlocked/completed construction preserved. A5 does not prove
electricity source or all individual tiles. No new generator site beyond the two
approved sites; if more coverage is needed, survey another safe outdoor site.
- Central HUD story displays all mandatory power points and coordinates; after
completion separate Operations coverage row shows ongoing native power readings
without reopening story. Dispatch story shows current diagnostics. Lighting uses
native IsoLightSwitch:setActive, only powered loaded squares within central
footprint on Z0/Z1 and outdoor ground-floor squares in a two-tile margin.
Day/night exterior window 19:00–06:00; indoor always on. No generator placement,
artificial power or free fuel. Existing native SignsOfLife exclusion retained.
Up to 64 inspected tiles per 500 real ms within 60 tiles of central footprint,
no Java object cache, no changes to distant buildings. Native switch groups may
affect associated fixtures; exterior controller only detects supported switches,
not all lighting objects. Actual fixture response and power coverage need
gameplay checks.
```

```
- Rewards/unlockables deferred for design review: consider permanent settlement
perks and advanced contract tiers following utility commissioning; do not revoke
existing High Risk jobs or active contracts. No new reward/gating in 2c.
Seasonal staff wardrobe, water operations, construction, sanitation, trader
relocation, Final HUB, mandatory new LOS compatibility and release still
planned.
```

```
- Offline: 93 Lua parsed; 191 power/coverage/migration assertions, 372 lighting
assertions (including batching), 2344 HUD assertions, 427 employment, 110
visitor, 17 chores, 51 dispatcher, 233 inventory, 12 native isolation. Mocked
game APIs only. No original source mods changed. Rollback 2b.4 with matching
save backup.
```

```
v1.1.0-dev.18.9e.2b.4 — reserve priority, player procurement and second
generator survey (private)
```

```
- Gameplay 2b.3: 22/24 checks accepted, including staff inventory, counter
recovery, actual refuel/repair and fuel expedition. Logs show NPC 699 fuel cargo
stored, refuel to 10 L, NPC 132 repair 58->68, scrap 20->19. No repair
procurement in log despite 10 L fuel and zero scrap. Nine simulation-pressure
pauses and nine resumptions. Native dispatcher returned to desk after talk
ended; cause of his excursion not conclusively known. Stable rollback 2b.3 with
matching save.
```

```
- Three visitor admissions (previously two), maximum 11 loaded NPCs (previously
ten); existing tick pressure and stale slot recovery unchanged. One local worker
and one active field expedition retained; do not cancel existing cargo or raise
global LOS limits. Native arrivals may exceed admission target. Future 10+
visitor goal conditional on new LOS compatibility and measured performance.
```

```
- Empty fuel or scrap reserves take priority over merely low stock, ordinary
employment and addon leisure (local feasible generator service still wins). Both
empty: fuel first, alternate after successful supply; level 1+ eligible
```

```
independent NPCs with valid regional home can take emergency supply expeditions,
ordinary field jobs level 2+. Prefer qualified level 2+ recruits. Shortage
checks below 10 L fuel or two scrap, zero-stock urgent; separate two-hour retry
per commodity on failure, ignoring legacy shared 12h cooldown. Existing field
assignment must finish or expire first. No extra field slot or invented
deliveries; one scrap per simulated repair expedition. Added supply and field
diagnostics. Same visit receipt and storage checks remain.
- Player Dispatch Chores after A4: HUB Fuel Procurement (one compatible portable
container >=5 L pure gasoline, $85/50 XP/+2 standing), HUB Repair Supplies (five
Base.ElectronicsScrap, $175/125 XP/+3 standing). Normal daily board rotation,
three active chores max; no duplicate active commodity; physical Morgan access.
Verify and transfer original objects to registered fuel storage, not delete;
favorites/equipped excluded, mixed/empty fluids rejected, full/missing storage
leaves unsubmitted items in player inventory, partial delivery tracked and
ambiguous transfer held for review. No automatic free scrap or fuel added.
Rewards/quantities provisional.
```

```
- Second exact outdoor installation site NW 13780,6683,Z0 to SE 13783,6684,Z0,
4x2 inclusive; no extra tolerance at this new site. Original generator site and
tolerance retained. Manual register native outdoor generator, unique facility
ID; existing Operations navigation supports both. Full coverage A5 and automatic
lighting remain 2c; no native lights/generators changed here.
```

```
- Morgan: when outside central footprint or >12 horizontal tiles from his post,
calm and not resting, going to bed, talking, trading, fighting, fleeing or
treating, reassert native rush post order; no visible teleport, no arbitrary
identity recreation. Existing unloaded return safeguards and board fallback
retained. Native pathfinding still required.
```

```
- Offline: 92 Lua parse, 427 priority/employment including urgent level-1 scrap
lifecycle, 177 power/second site/priority, 110 capacity/slot recovery, 17 player
procurement, 51 dispatcher/staff persistence, 233 staff inventory, 2253 HUD. All
mocked; actual runtime navigation, player transfer, performance and second site
outdoor status remain to verify. Historical 18.9b contract fixture fails
obsolete offer-count assertion on unchanged 2b.3 also. No source mods changed.
- Next: A5 full Central HUB coverage + automatic interior lighting when
powered / nighttime exterior where feasible; seasonal staff wardrobe separately
before winter; water, construction, sanitation, story rewards, trader
relocation, Final HUB Phase, mandatory new LOS compatibility, release.
```

```
v1.1.0-dev.18.9e.2b.3 — permanent staff inventory isolation (private)
- 2b.2 gameplay: user confirms urgent refuelling, board fallback, retained
modded cans, no new native generators. Logs show 439, 701, 699 refuelling
facility:3 by 8.3965969, 1.6034031, 8.5333967 L, each paid $35/25 XP once.
Repair/procurement/multi-unit runtime still pending. No direct Lua stack error
found; recurring external formatting errors. Ruth and Walter screenshots 37.2/12
and 36.1/12; native logs repeatedly report no route back to counters; their
carried counts rise on body respawns. Previous cleanup excluded both vendors.
Root cause of all duplication/path failures not established.
```

```
- Exact eight Camp Fitzgerald staff roles now suppress native food, warm and
cover resupply offers, and clothing upgrade offers; outside HUB and normal
visitors unchanged. Non-HUB protected guards retain previous food handling.
Preserve weapons, ammunition, medical kit, water, PDA, ID, containers,
worn/held/attached items and marked gifts/stock/cargo/unknown metadata. Do not
scan nested bags. At most 32 items per 30 real seconds per loaded staff member:
deliberately retire unmarked redundant basic issue clothing/duplicate clothing
types and excess ordinary meals (one modest ration retained). Unknown unique
modded garments retained. This is deletion, not transfer; older unmarked items
cannot be conclusively proven generated. Back up save; do not leave unmarked
personal valuables in staff inventories. No cleanup of mission clothing storage,
no infinite capacity, no corpse changes, no shop stock changes. Pause for
medical response, sleep, native trade, danger and non-walk/non-rest timed
actions; capture updated native record after verified deletion. Staff can remain
overweight from legitimate equipment, no weight/health cheats added.
- Civilian outfit migration uses saved record flag, so streaming the same staff
no longer reapplies the migration. New issue checks worn type,
occupied/exclusive slots via native Gear.displaced, verifies actual inserted and
```

```
worn item. Does not redress existing staff. Native gear fitting/warmth actions
using existing clothes not disabled. Full seasonal role-based wardrobe
intentionally deferred; do not assume this hotfix provides adequate winter
clothing. No vendor pathfinding rewrite; verify return after unloading,
investigate separately if blocked.
```

```
- Offline: 92 Lua files parsed; 233 new inventory and migration assertions
(supersedes 2b1/2b2 staff-food tests), 409 priority/board, 161 power, 2253 HUD,
104 visitor, 53 staff, 20 medic, 12 native power, 9 unstuck, 108 ordinary
employment. Mocked APIs only. No source mods modified. 2b.2 is immediate
functional rollback with backup; 2a earlier stable rollback. Next: confirm staff
cleanup and repair, then 2c coverage + lighting, seasonal staff wardrobe as a
separate milestone before winter, water and remaining roadmap including
mandatory new LOS compatibility.
```

```
v1.1.0-dev.18.9e.2b.2 — priority dispatch, self-service board and HUB native
power isolation (private)
```

```
- User observed no maintenance at 19% fuel, full registered supplies, an
unexpected unregistered generator, and original Sienna's corpse carrying
64.03/12 weight (15 jeans, 16 pants). Native log records two SignsOfLife
generator setups at household home 13782,6686 and Sienna's death without nearby
zombies, bites, bleeding or hunger/thirst. Cause of death remains unknown.
Existing generated objects are not removed or automatically adopted.
- Local generator refuel/repair now open to eligible independent level 1+
guests, still one local worker and one paid job per visit. Offsite expeditions
retain level 2+ requirement. Work checked before canteen/leisure; advisory
cached power alert resets leisure retry, interrupts only our own leisure, and
urgent jobs (fuel <=20% or condition <=25%) get bounded departure hold. No
forced wake/combat interruption. If no service offer and resupply needed, prefer
qualified regional candidates. Ordinary/seasonal jobs remain. Added assignment
and generator/stock status diagnostics. No free fuel or repair stock; existing
verified transfer/payment rules retained.
```

```
- Morgan desk remains preferred when alive, on post, awake, not heading to
bed/trading/unsafe. If unavailable, visitors use registered Employment Board
area to accept jobs and report verified work/return cargo; no fake dispatcher,
player PDA action or UI. Recruitment no longer requires Morgan physically at
desk. If both dispatch options unavailable, field hand-in waits with original
deadline protection. Board hand-in uses same existing ledger and registered
storage; no duplicate payment. Existing completed visits are not reopened.
Native pathfinding still required; fallback is a simulated board transaction,
not an animation.
```

```
- Scope native SignsOfLife owner iteration to exclude group/faction homes within
HUB boundary when camp active, restoring native iterator even on errors. Stops
competing native household generator placement, refuel, activation and lighting
routines there, including abstract generator/fuel acquisition; outside HUB
owners unchanged. Existing unregistered generators remain untouched; no original
mods changed. Native light switch automation for excluded homes is also
disabled.
```

```
- Retain food patch. While overloaded, suppress native warm-clothing resupply
requests for protected staff; transfer surplus unequipped, unheld, unmarked
clothing (keep one spare per body location) for protected HUB guards, Morgan and
Sienna to existing surveyed clothing storage at 13776–13777,6685,Z1. At most 16
garments per 30 real seconds per loaded body; leave items if safe storage
full/missing, protect cargo and equipped items. Log excessive weight/health
drops, no blanket invincibility or corpse resurrection.
```

```
- Offline: 92 Lua files parsed, 409 priority/employment/board assertions
(includes prior 364), 128 food/clothing, 12 native power scope, 161 power, 2253
HUD, 104 slot, 20 medic, 53 staff, 108 ordinary employment with native
LOS_Living, 9 unstuck. Historical 2b employment fixture expecting a wait
whenever Morgan alone is absent superseded by 2b2 test (wait when both
unavailable). Mock tests, not game runtime. 2a remains stable rollback with
matching backup; 2b.2 pending gameplay validation. Next 2c A5 coverage, then
water, construction, sanitation, story conclusion, trader relocation, Final HUB
optimization/population, mandatory New LOS Version Compatibility, release.
```

```
v1.1.0-dev.18.9e.2b.1 — medic record lifecycle and permanent staff food
safeguards (private)
```

```
- Console 20261126-190604: native LOS_Team.pick nil record errors; medic 1038
was replaced by 1135 during response, then stale body returned and was
repeatedly treated. Prevent stale medic respawn/return by checking exact saved
record and current office medic ID before and after native relocation; retire
only confirmed recordless former medic body; native brain guard skips recordless
managed bodies; medical admission ignores recordless NPCs and permanent staff.
No generator transfer failure logged; no power operations changes. Original
reason for record loss is not conclusively established.
```

```
- User reported very heavy inventories, specifically 38 peanuts on Sienna and
excess food on guards. Native personal resupply may keep requesting meals even
if protected hunger is zero or snacks do not qualify as meals. Suppress only
personal food requests via Storage.needs for protected medic, dispatcher and
registered guards; preserve water, warmth, ammunition, medicine and other needs.
Vendors, buyers, traders, visitors, companions excluded. No armor changes.
- Loaded protected staff food cleanup retains up to four ordinary food items / 2
weight units; moves excess actual items, not copies, into suitable native
household kitchen/pantry storage only (not player-marked or LOSPDA facility
storage), 16 items per 30 real seconds per body. Skip during active medical
response, sleep, trade or non-calm brain. Exclude held items, non-nourishing
Food objects, spices, bandages and tagged contract cargo.
Missing/full/unavailable safe storage leaves excess on NPC; failed insert
attempts rollback when verified absent; ambiguous transfer logged for review, no
speculative duplicate. Food buildup origin and runtime transfer still need
gameplay validation; no direct proof it caused record loss.
```

```
- Offline: 91 Lua files compiled, 20 medic lifecycle assertions, 91 staff food
assertions, 161 power, 364 field employment, 2253 HUD, 104 slot, 53 staff
persistence and 52 ordinary employment assertions. Historical 18.8a staff script
fails same no-vendor-on-unloaded-tile assertion on unmodified 2b. Actual game
tests pending. 2a remains verified rollback with matching save; 2b power service
still in gameplay testing. 2c full HUB coverage remains next after power pilot
verified, then water, roads, sanitation, story conclusion, trader relocation,
Final HUB optimization/population, mandatory new LOS compatibility, release.
```

```
v1.1.0-dev.18.9e.2b — registered power operations pilot / persistent visitor
expiry (private)
```

```
- User accepted 2a (20/20 gameplay checks); 2a is verified rollback with
matching save. 2b preserves A1-A4, existing registered IDs and all prior
UI/board/employment mechanics. Full central HUB coverage A5 and additional
surveyed outdoor generator sites are explicitly scheduled for 2c, not required
here. Multiple native generators can be registered in the existing valid
installation area (24 per-role registration limit unchanged).
```

```
- Power service enabled only after A4 commissioned. Each exact facility marker
and saved tile independently resolves a real outdoor generator; no automatic
placement or substitution. Level 2+ independent visitor may accept a local
service job using the existing single-worker employment lock, board and Morgan
desk; physical walk to registered fuel storage then generator then Morgan.
Bounded existing 3-hour and 150-real-second walk deadlines; no new visitor cap.
Resource transfer is simulated at arrival to generator using real stock still in
registered storage (does not physically carry container or invoke native timed
repair/refuel animations). Native fuel and condition setters; debit verified
first; failed/ambiguous transaction enters review, no automatic retry or job
payment, inspect stock and unregister/re-register to clear target review. An
ambiguous partial failure may consume stock without completing service; no
speculative refund/duplicate stock. Native fuel consumption and deterioration
remain enabled.
```

```
- Per-target priorities: condition <60 repair using one Base.ElectronicsScrap
for +10 condition; fuel <=30% refill from one pure gasoline container up to
native tank capacity. Repair/ordinary refuel stop unit first; restart only if
previously running, recorded fuel exhaustion or emergency-off, condition >=60
and fuel >0. EveryTenMinutes emergency shutdown of loaded registered units at
<=25 condition; no offscreen intervention, no guarantee against rapid
deterioration between samples. Manual stopped fueled units normally left alone.
```

```
Job verified before one-time $35/25 NPC XP at Morgan. Thresholds and pay
provisional.
```

```
- Low-stock automatic expeditions: below 10 L pure gasoline -> filled compatible
installed fuel can (up to 10 L from runtime capacity, chosen by can-type name
then actual fluid check), below two Scrap Electronics -> one native scrap.
Existing saved LOS serializer retains actual fuel and token; same ID simulated
gate return, verify actual cargo and deposit directly into registered fuel
storage after Morgan handover. $85/50 XP fuel, $35/25 XP scrap; no pay on full
storage/failure; 12-hour retry cooldown on failed resupply. Existing
supply/clothing rotation is not advanced by stock jobs. No extra field slot.
Fuel container naming discovery is not guaranteed for every mod, storage accepts
compatible pure native fluids regardless of item type. No free maintenance
supplies except explicit simulated expedition cargo.
```

```
- Floating HUD HUB > Operations shows one row per generator with ID, location
distance, actual fuel/capacity, condition and status, independent navigation;
unknown when unloaded. Employment Board shows power service and procurement
labels. HUD only reads state. No new player rewards or water operation changes.
Visitor lease expiry marker persists through saved ambient relocation and time
changes, clears on real body or new invitation; active
```

```
route/field/job/vehicle/explicit nonambient native work remains protected.
Existing 2/10/1 limits retained. Background records still exist; true live
arrivals may temporarily exceed cap.
```

```
- Offline: 90 Lua files parsed with texlua; 161 facility/power assertions (58
new), 364 field/employment assertions (40 new), 104 visitor assertions (11 new),
2253 HUD assertions (170 new including geometry), 108 ordinary employment using
supplied native LOS_Living.lua, 53 staff, 9 unstuck, 12 gathering. Mock engine
only; actual physical paths, fluid mutation and generator restart need gameplay
verification. No original mods changed.
```

```
- Next 2c A5 full Central HUB coverage, additional safe outdoor generator sites
and room surveys; then 3a/b Water Independence and operations, 4 road clearance,
5 grounds/sanitation, 6 story conclusion/rewards, six-house trader relocation,
Final HUB optimization/population expansion/final polish, mandatory New LOS
Version Compatibility, final regression and release.
```

```
v1.1.0-dev.18.9e.2a — electricity reserve and maintenance preparation (private)
- 1e.1 accepted 19/19 gameplay checks. Logs show leases expired for 383/384,
invitations 530/699/700/701, ordinary jobs 699 $100/60 XP, 700 $8/8 XP, 701
$65/40 XP. No direct LOSPDA exceptions; 20 external Survivor PDA formatting
exceptions and 1777ms native frame spike. User confirmed pinned power/water
emergency messages, menu priority and registration persistence.
```

```
- Preserve A1/A2 and prior commissioning timestamp; one-time schema v2 migration
opens A3 for legacy commissioned power projects. Existing water/materials
progress and facilities unchanged. A3 requires 20 L of pure Petrol/gasoline in
portable fluid containers placed directly inside registered fuel storage; A4
additionally requires five native Scrap Electronics (Base.ElectronicsScrap). No
stock removed; nested bags and ground items excluded. Unloaded/missing
facilities are not guessed. Generator installation not repeated; no auto
maintenance yet.
```

```
- Show diagnostic actual native haveElectricity at three representative surveyed
points: public area, water reserve and Morgan desk. No mandatory coverage gate
or claim of attribution to the registered generator or full-building coverage.
Unknown when unavailable. HUD detailed mode and completed power story show
sampled status. Actual runtime fluid APIs and power points need gameplay
verification.
```

```
- Next: 2b autonomous maintenance, 3a/b water, 4 roads, 5 grounds/sanitation, 6
story rewards/conclusion, trader relocation, Final HUB optimization and
population expansion, mandatory New LOS Version Compatibility, release.
```

```
v1.1.0-dev.18.9e.1e.1 — targeted visitor lease, emergency pin and menu priority
(private)
```

```
- User confirmed manual generator registration works. Latest console: generator
facility:3 at 13764,6705,0; power stage 2 true, fuel 10/10 L, condition 100%; no
direct LOSPDA Lua exception found. Latest dev log: 2/2 saved scavenge occupants
383,384; 8 staff loaded, zero live visitors.
```

```
- Keep native same-ID recovery first. Persist six-game-hour stationary saved
occupancy lease, expire inactive ambient records from admission count when safe
recovery cannot move them. No deletion/relocation in lease fallback. Live
bodies, valid routes/active jobs, explicit nonambient orders and vehicles retain
protection. Existing capacity and level threshold unchanged.
- Native mail pin=true before delivery; one-time migration for existing tagged
Prologue mail. Native Delete All protects pins, explicit deletion/unpin allowed.
Do not recreate deleted mail.
```

```
- Prioritize existing HUB shop/Dispatch, Employment Board and infrastructure
options using native addOptionOnTop, fallback addOption. No global menu
interception or debug changes. Clarify exact registration label in generator
HUD. Other mods can affect final ordering.
```

```
- 89 Lua files parsed; 93 recovery+lease assertions, 88
facility/prologue/pin/menu assertions, 1999 HUD assertions, 324 field, 12
gathering migration, 53 staff persistence. Mocked tests, not engine validation.
Historical 1a board/UI script fails old HUD assertion 17 on unchanged 1e too
(superseded).
```

```
- Next: 18.9e.2a electricity reserves and coverage; 2b autonomous maintenance;
3a/b water; 4 roads; 5 sanitation; 6 story; trader relocation; Final HUB
expansion/polishing; mandatory New LOS Version Compatibility; release.
```

```
v1.1.0-dev.18.9e.1e — Rebuilding Civilization / emergency Prologue and facility
registration (private)
```

```
- 1d.1 accepted all 11 gameplay checks; preferred rollback with matching save.
Latest 165350 console: no direct LOSPDA exception, 40 external Survivor PDA
format exceptions. Short dev log shows seven loaded staff (not proof of missing
permanent record), native stalls; monitor in Final HUB phase.
```

```
- Native power and water triggers retained. Morgan sends personalized native PDA
emergency mail via existing SendMail; one per utility, combined if both pending,
saved sent flags and mailbox event dedup. Requires existing dispatcher record,
enabled mail and player PDA. No proximity requirement. Pending events retry on
ten-minute cadence. Prologue appears in HUB tracker until an available project
is accepted at Morgan. No forced expansion of a deliberately minimized HUD.
```

```
- Replace corner-wall and exact-size verification with explicit right-click
registration of real objects; +/-3 tile tolerance, original survey precedence,
shared buffers assigned to nearest surveyed site (ties rejected), no other
facility/work-zone overlap. Ground floor and correct outside/inside conditions
enforced for generators/collectors. Facility marker and saved coordinates used
to resolve loaded objects; missing objects do not count; unregister or forget
missing registration at old site. Existing completed story stages retained;
ongoing legacy projects may require registration of their existing assets, not
rebuilding. Cap 24 registered objects per role. No automatic placement/deletion.
Existing Employment Board/seasonal rotation/gathering/visitor recovery
unchanged.
```

```
- Generator reads current fuel / native getMaxFuel * 100, no assumed tank size.
Commissioning 50% fuel and 80% condition, outside, connected, active and
registered fuel storage. No actual power-coverage verification yet; reserved for
2a. Water: three outdoor registered collectors, at least one indoor reserve
collector, 20 L actual clean water. Existing water shutoff timing and native
fluid capability checks require live verification. Construction shed needs
registered real storage, no mandatory walls. No mission rewards or autonomous
infrastructure maintenance yet.
```

```
- HUD 2.0 remains unchanged structurally; new per-stage checks, clear next
action, accurate nearest valid-area navigation, optional original four-corner
survey. Inspect only registered tiles, two-second runtime cache, forced fresh
verification at Morgan. Unloaded registered sites labelled unknown/visit site.
PDA briefing and compact requirements; full details in scrollable HUD. No world-
wide scan. Read-only UI except existing explicit acceptance/verification and
existing mission backends.
```

```
- Offline: 88 Lua files compiled; 78 facility/prologue/context assertions, 1999
HUD assertions (including geometry; not distinct gameplay scenarios), 324
employment, 73 slot recovery, 12 gathering migration. Older 1b infrastructure
tests superseded by explicit registration; actual game object identity
persistence, context availability, mail delivery and fuel units need gameplay
```

```
test. Original mods unmodified.
```

```
- Next: 18.9e.2a complete electricity storyline/fuel reserve and coverage; 2b
autonomous generator maintenance; 3a/b water independence/operations; 4
construction and physical road clearance; 5 grounds maintenance/sanitation; 6
story conclusion/rewards/integration; trader relocation six houses; Final HUB
optimization/polish/population expansion; mandatory New LOS Version
Compatibility; release preparation.
```

```
v1.1.0-dev.18.9e.1d.1 — Floating HUD 2.0 / navigation and visual polish
(private)
```

```
- User accepted all 30 gameplay checks of 1d on new save; preferred HUD rollback
1d with matching backup, infrastructure commissioning still unverified. Console
20261126-163517 contains five HUD category-arrow exception events (attempted
index: id of non-table: null at MissionHUD.lua:330) and 40 external Survivor PDA
lookup exception events. Replace negative modulo category and mission wrap with
explicit bounded index selection; capture valid category IDs when constructing
buttons. Do not modify external mods.
```

```
- Minimized icon defaults to bottom-right with 12px inset. Click/release
restores the full tracker; drag more than four pixels to reposition without
opening. Expanded and minimized positions saved independently in journalHUD2,
preserving existing expanded coordinates and other preferences; positions
clamped to current resolution on layout/initialization. Empty expanded
preference also saved. Add framed, subtly shaded sections, 10px gutters and
horizontal dividers before mission details and footer controls. Clip frame
drawing to viewport, no additional hit targets or world scans. Existing scroll,
journal links, independent selections, 43-tick refresh and gameplay backends
retained.
```

```
- Offline: 86 Lua files parsed, 1823 HUD assertions including geometry and
rendered arrow clicks, separate position persistence, icon drag, empty-to-active
transition; 62 infrastructure, 324 field, 73 recovery, 12 gathering assertions
passed. Standard Lua mocks do not replicate Kahlua or actual input capture;
gameplay retest required. New-save log reports two saved scavenge occupants
#383/#384 and eight staff; not enough elapsed evidence to establish a
reservation fault. One native courier failure no charge; leave for final review.
No changes to original mods.
```

```
- Next remains revised 18.9e.1e: emergency Prologue, flexible facility
registration, fuel-unit correction and live requirements; subsequent roadmap
unchanged. Do not test generator commissioning until corrected.
```

```
v1.1.0-dev.18.9e.1d — Floating HUD 2.0 / Unified Mission Tracker (private)
- User approved the permanent three-section HUD design and will start a fresh
save for gameplay testing. Based on 1c, UI-only; 4e remains last fully verified
gameplay baseline. New character starts with a small PDA icon if no active
tracked objectives; clicking it shows empty sections. Active objectives appear
in full tracker unless manually minimized. Minimize/restore, independent section
collapse, direct category buttons, category and mission arrows, LOG/title links,
font cycling (Aa), Less/More, independent width/height, mouse-wheel and
draggable scrollbar. Default 420x620, clamped to screen; window position, size,
selected category/mission IDs, section collapse, font and details persist in
separate journalHUD2 character data. Existing legacy pin and position migration
retained. Operations category reserved; no independent NPC employment panel in
HUD.
```

```
- Missions: Survivor, Trader, Chores, High Risk. Logistics: Delivery, Premium,
NPC Job. HUB: Story, Operations (reserved). Each section holds an independent
selection; existing Journal and Dispatch link routing retained. Completed
objectives advance within category or to another active category; explicit empty
category selection remains possible. Existing Unfollow suppresses
survivor/trader tracking until pinned in Journal again. HUB uses existing task
names, current site distance and floor, optional four-corner survey, last
verification marked stale, next-step hints. No live construction inspection in
this build. Existing contract and request APIs still run at the old 43-tick
cadence (one request List per refresh, selected contract Progress only); user
interactions can refresh immediately. Those legacy APIs can sync jobs and verify
clearance; no new backend effects, reward logic or world scans added by
```

```
rendering. Historical HUD layout-specific test scripts superseded by HUD2 test.
- Known generator fuel-unit bug in 1c remains unchanged for UI isolation: Build
42 reports native litres, old verification compares against 90. Do not try to
finish generator commissioning in this UI-only test. The new HUD labels this
limitation. Next 18.9e.1e: personalized emergency PDA Prologue on each native
utility shutdown, flexible registration of real storage/generator/collector
objects, surveyed area tolerance with no required corner walls, clear live
requirements and native getMaxFuel normalization (move fuel fix forward with
registration). Then 18.9e.2a complete power story, 2b autonomous generator
fuel/repair; 3a/b water story and collection/purification; 4 construction and
physical road clearing; 5 grounds/sanitation/corpse disposal; 6 story
integration; trader relocation six houses; Final HUB optimization, population
expansion, final polish; mandatory New LOS Version Compatibility; release
preparation. All prior survey, board, 4x3 gathering, late-month clothing
priority and automatic employment preserved. No source mod modifications.
- Offline: all 86 Lua files parsed using LuaTeX compiler; 1216 HUD2 assertions
(includes repeated geometry/hit bounds, not 1216 independent scenarios); 62
infrastructure, 324 employment, 73 slot recovery, 12 gathering migration. Mocks
only, actual engine rendering, wheel direction, input capture and scroll require
gameplay verification. Old HUD-specific tests not counted.
```

```
v1.1.0-dev.18.9e.1c — Rebuilding Civilization / floating corner navigation
(private)
```

```
- User found shed corner placement unintuitive in 1b. Existing movable/resizable
floating Mission HUD now has a HUB mode for accepted infrastructure projects
(power, water, materials). Accept/verify at Morgan automatically focuses the
next active stage; existing 1b saves with active projects receive one automatic
focus on upgrade. NEXT cycles active branches; LOG opens the selected HUB STORY
branch; mode, selected branch, position and scale persist. HUB mode is available
from DISPATCH in the HUD mode cycle while an infrastructure project is active.
No additional floating window.
```

```
- Displays all four surveyed NW/NE/SW/SE corner tile coordinates, horizontal
Euclidean tile-to-tile distances rounded upward and relative compass directions.
Green 0t HERE requires exact X/Y tile and correct Z; matching X/Y on another
floor shows 0t / Z0 and a floor warning. Distances follow current project stage
and update using existing 43-tick refresh; no map markers, pathfinding or
world/object scans added. All existing HUD visibility settings and original
mission modes retained; HUB mode always shows construction navigation. Panel
expands only in HUB mode.
```

```
- No changes to construction verification, native utility detection, sites,
employment, board, clothing rotation, caps or saved mission progression. The
shed still needs one constructed corner wall and one storage container within
the surveyed area, verified at Morgan. Distances are straight-line, not walkable
route distances. Real game UI and native construction remain to be verified. 4e
remains fully verified rollback with matching backup; 1b is the immediate
parent.
```

```
- Offline: 86 Lua syntax checks, 36 new HUD assertions (238 cumulative
board/Dispatch/HUD), 62 infrastructure, 324 field/rotation, 73 slot recovery.
Mocked APIs, no game runtime. Next 18.9e.2 generator maintenance, then water
logistics, road and grounds cleaning, story integration, trader relocation,
Final HUB optimization/capacity expansion, mandatory New LOS Version
Compatibility, release preparation. Original mods unchanged.
```

```
v1.1.0-dev.18.9e.1b — Rebuilding Civilization / surveyed utility foundation
(private)
```

```
- User completed infrastructure survey and asked to include the 4e follow-up
tweaks. Base 1a code (not gameplay tested); 4e remains verified rollback with
matching save. Retain 1a exact one-shot cork board placement, 4x3 gathering
migration and days 20-end clothing priority (2 clothing : 1 supply; normally
1:2); level 2+ and visitor 2 / loaded 10 / field 1 unchanged.
```

```
- New independent native utility triggers: global hydro state and resolved
native water shutoff day compared to GameTime nights survived (requires real
runtime verification; unknown locks); periodic 10-minute updates, persistent
detection. Separate saved morganDispatch.infrastructureStory; preserve old
```

```
experimental chapter. Player accepts/verifies at Morgan, PDA HUB STORY shows
native status, branch and coordinates. No new player rewards yet. Power: shed
corner+container then native outside connected active generator (fuel >=90%,
condition >=80%). Water: >=3 outdoor collectors, >=1 indoor reserve (1-2
recommended), >=20 L native clean water, reverify actual counts. Both
commissioned unlock construction storage shed verification. Actual loaded native
objects only; no creation, deletion, forced power or fluid changes. Shed check
intentionally permissive, not full enclosure/roof/size inspection; generator
coverage, repair/fuel logistics, water source provenance, recurring NPC
purification and infrastructure monitoring are next phases. Native B42 fluid
detection uses capacity >=100 and rain catcher or known collector script; exact
engine behavior requires gameplay test.
```

```
- Exact survey registry: generator (13763,6704)-(13765,6705); fuel/maintenance
(13748,6686)-(13751,6690), desired 5x5 shed anchored on any corner; rain
(13753,6678)-(13756,6681) >=3; indoor clean reserve/purification (13754,6685)-
(13759,6689) 1-2; grounds (13754,6707)-(13770,6720); public (13762,6688)-
(13777,6699); disposal (13732,6654)-(13735,6656); construction/timber/equipment
(13786,6692)-(13792,6698), shed anchored on one corner. All Z0 inclusive. Reuse
live HubInfrastructure.State saved vehicle corridor and bay points, and actual
four DispatchField.ZoneFor Silent Roads squares (21x21, outside HUB); references
only, not authorization to destroy. User protects all outside-HUB vegetation;
exterior road clearance exception not assumed. Physical cleanup pilot dormant
until proper surveyed zone, object/tool and NPC safety implementation. No
removal of trees, vehicles, buildings, debris or corpses in this build.
- Roadmap: 18.9e.1 native utility triggers + surveys/initial player construction
verification; 18.9e.2 generator acquisition/installation refinement, real fuel
reserve and condition maintenance; 18.9e.3 rain/reserve integration and
recurring water purification; 18.9e.4 physical NPC authorized road
clearance/tree chopping; 18.9e.5 grounds/public cleaning, disposal and equipment
logistics; 18.9e.6 story integration/persistence. Then trader relocation six of
seven houses, Final HUB optimization/capacity stress testing/holdout
exclusion/clothing polish, MANDATORY New LOS Version Compatibility, release
prep. v1.0.2 frozen. Original mods unchanged.
```

```
- Offline: 86 Lua parsed, 62 new infrastructure checks, 202 board/Dispatch UI,
324 field/rotation/legacy local-job integration (local pilot explicitly enabled
only in mock), 12 migration, 73 visitor slot, 53 staff, 9 unstuck, 82
standing/access, 108 employment. Mocked native APIs and supplied native source
where applicable; game runtime not available. Historical 1a story-specific test
superseded by 1b test; retain old script for historical reference.
```

```
v1.1.0-dev.18.9e.1a — Rebuilding Civilization / settlement foundation pilot
(private)
```

```
- User accepted 4e: 11/11 checks, cork board correct, visitor slots recycled,
automatic level 2+ fieldwork verified. Logs show 642/935 native return and
subsequent home arrival; 333/138 completed automatic supplies ($85/50 XP each).
4e is verified rollback (matching save backup). No direct LOSPDA exception found
in current console; external PRPGE_PDALang and LOSKite_Knock exceptions remain.
Short 1.2 ticks/s sample retained for Final HUB performance review.
```

```
- Exact confirmed cork board at 13773,6685,1 is auto-installed once per save
when approached on Z1 and loaded; recognizes existing exact sprite, no metadata
scan, no automatic legacy deletion, failed lookup limited to one
attempt/session. Existing tile UI/manual repair retained. Migrate known legacy
and 4a-4e gathering rectangles to 13772,6685,1..13775,6687,1 (4x3, capacity 3;
ID preserved, skip custom overlap). Visitor 2 / loaded budget 10 / field worker
1 unchanged.
```

```
- Automatic field rotation days 1-19 supplies/supplies/clothing; days 20-end
supplies/clothing/clothing, using native zero-based game day. Catalogue fallback
remains, actual outfit climate category still current weather at acceptance.
Manual jobs and accepted contracts unchanged. This is preference, not next-month
forecast or automatic distribution.
```

```
- HUB STORY now starts a persistent player chapter at Morgan. Chapter 1: two
newly completed field expeditions. Chapter 2: choose public cleanup (one HUB
stain and one road stain) or clothing reserve (two new completed bundles).
Report to Morgan to finish pilot; no duplicate money/standing/XP from story, no
```

```
retroactive credit. Future chapters and broader story narrative still pending.
Clean branch (or completed pilot) enables local jobs for eligible level 2+
visitors carrying actual cleaning fluid and stain tool. Physical board/desk,
bounded loaded-square scan (12 tiles on current floor), native standing
square/walking/ISCleanBlood, verify native action removed existing stain, report
to Morgan for $25/20 NPC XP once. Distinguishes road via native Roads.isStreet;
never removes corpses, vegetation, furniture, wrecks or debris.
Unloaded/interrupted/missing tool work fails safely; no payment. Existing
expedition and ordinary jobs unchanged unless a valid local job offered. No auto
tool supply, corpse hauling, wider road zones or full story implemented; test
these in later 18.9e increments. No actual game runtime available.
- Offline test results: 85 syntax checks; field/rotation/local-job integration
324; story and native-action mock 33; board/UI and auto placement 192 plus story
UI test; gathering migration 12; saved slot 73; ordinary employment 108; access
82; staff 53; anti-stuck 9; gathering visitor integration 8; dispersal 29.
Original mods untouched. Next: 18.9e story and physical cleaning expansion,
trader relocation six houses, Final HUB Phase (optimization, clothing polish,
population stress tests, holdout exclusion), MANDATORY New LOS Version
Compatibility, release prep. Deferred regional network/Shady HUB/PDA bank
looting; v1.0.2 frozen.
```

```
v1.1.0-dev.18.9d.4e — Saved Visitor Reservation Recovery (private)
- User reports no visitors despite 2/2 capacity. Current LOSPDA log shows ids
642,935; loaded=8 staff=8 nativeVisitors=0, NPC 642 saved trip at 13789,6630.
Native Travel does not advance trip objectives offscreen. NPC 935 exact current
objective/position was not logged; capacity includes regional saved positions
beyond the visit ledger. Console confirms exact cork board installed at
13773,6685,1. Do not increase capacity to conceal the blockage.
- Before existing invitation/admission checks, reconcile nearby saved occupants
including untracked records. Resolve actual native owner home outside the
shield; known interrupted trip visits start native return immediately, otherwise
observe no >2 tile movement for 2 game hours. If native return stalls for
another 2 game hours, relocate only the same unloaded saved record to its known
external unstreamed home >120 tiles from player. No new body, deletion,
inventory/health/bank/XP changes or welcome payment. Active field/ordinary jobs,
invitations, live bodies, staff, traders, companions, vehicles, hostile records,
native frozen stored records, local households and unrelated explicit native
assignments are protected. Recovery may defer if home unknown/loaded or safety
cannot be established. Keep existing admission pause, visitor limit 2, loaded
budget 10, field limit 1 and level 2+ rule. Log each counted ID's
saved/live/invited/field source, objective and coordinates. No board changes.
Automatic scheduler retained. Use existing affected save after backup.
- Offline: 83 Lua syntax checks; 73 new slot recovery assertions; 302 automatic
field, 179 board UI, 108 employment, 44 staff persistence, 9 anti-stuck, 82
access/standing, 9 gathering migration and 29 visitor dispersal assertions
passed. Mocked engine APIs, some supplied native LOS modules; actual save
recovery and automatic admissions remain gameplay tests. Stable rollback 3c with
matching save. Next 18.9e Rebuilding Civilization + physical road/HUB cleaning
after autonomous employment verification, then trader relocation, Final HUB
Phase (capacity stress test and polishing), mandatory New LOS Version
Compatibility, release preparation.
```

```
v1.1.0-dev.18.9d.4d — Confirmed Cork Board Replacement (private)
- User's in-game Tile Report confirms location_business_office_generic_01_7,
Cork Noteboard, Facing S, WallObject. At (13773,6685,1), manually choose
Employment Board - Replace old board if the 4c school sprite remains; otherwise
Install vanilla board if absent. Add and verify exact new sprite before removing
only the obsolete location_community_school_01_16 at that same square via native
transmitRemoveItemFromSquare. No metadata scan, no background attempts, no
changes to other objects or tiles (including original board near Morgan). One
explicit attempt per session. If new sprite unavailable, old board remains.
Failed legacy removal may leave both sprites; restart and use replacement menu
or remove obsolete object manually. Tile UI remains usable. Actual wall
orientation and save persistence require gameplay verification.
```

```
- Employment backend, automatic level 2+ offers, gathering migration and PDA
cleanup unchanged. Stable rollback 3c with matching save backup. Roadmap
unchanged: 18.9e Rebuilding Civilization / physical cleaning, trader relocation,
Final HUB Phase, mandatory New LOS Version Compatibility, release prep.
- Offline: 83 Lua syntax checks, 179 board/Dispatch assertions, 302 automatic
fieldwork assertions and 9 gathering migration assertions passed with mocked
APIs. No actual game runtime test.
```

```
v1.1.0-dev.18.9d.4c — Exact Vanilla Board Placement (private)
- User supplied location_community_school_01_16 as candidate vanilla board
sprite. Exact ID only, no property metadata scanner. Right-click surveyed tile
13773,6685,1 and choose Employment Board - Install vanilla board once if the
intended wall is clear. Explicit placement rather than automatic while sprite
identity/facing is unverified; uses vanilla IsoObject.new(cell,square,sprite)
and AddTileObject. Checks exact sprite name and loaded floor, prevents duplicate
same-sprite placement, limits placement attempt to once per game session, never
removes existing objects. Other furniture/orientation not auto-validated;
visually check before placement. If the lookup or placement fails, use
Employment Board - View as before. No automatic retry or sprite lookup in
OnTick. Existing manually placed exact board recognized. Single-player only.
- Automatic level 2+ fieldwork, PDA cleanup, gathering migration, visitor limits
and all employment logic unchanged from 4b. 3c remains preferred verified
rollback. Mandatory New LOS Version Compatibility remains after Final HUB Phase.
- Offline validation: 83 Lua syntax checks; 152 board/Dispatch UI assertions,
302 automatic fieldwork assertions, 9 migration assertions passed with mocked
APIs. Exact sprite appearance and save persistence need gameplay verification.
```

```
v1.1.0-dev.18.9d.4b — Employment Board Sprite Scan Hotfix (private)
- User reports 1000+ errors but standalone board UI works. Supplied console
shows repeated nil calls in EmploymentBoard.safe/prop/boardSprite/TryInstall.
Remove speculative sprite metadata scanning, automatic placement, and install
menu entirely. Board context is now bound only to surveyed tile 13773,6685,1,
whether empty or manually furnished. No furniture removal or save migration.
Await user-confirmed exact sprite before considering automatic installation.
- Automatic employment, level 2 gate, gathering migration, population limits and
all other gameplay logic unchanged. 3c remains verified rollback; 4a autonomous
employment not yet gameplay verified. Mandatory New LOS compatibility remains
after Final HUB phase.
```

```
v1.1.0-dev.18.9d.4a — Physical Employment Board + Automatic Level-Gated
Fieldwork (private)
```

```
- User accepted dev18.9d.3c: 25/26 gameplay checks, no stuck NPC observed in
this test. Supply worker 333 completed GunsOfTienPost93.46x30_Crate_DM21 for
$85/50 XP; clothing worker 642 deposited all 12 pieces for $120/80 XP.
Save/reload and local return recovery accepted. Preferred stable rollback 3c
with matching save backup.
```

```
- Surveyed physical board tile (13773,6685,1); move original 3x3 mission
gathering area to (13772,6686,1)..(13774,6687,1), capacity 1. Preserve existing
site ID; custom overlaps skip migration rather than overwrite. NPCs walk to
gathering area then Morgan. Storage unchanged at (13776,6685,1)/(13777,6685,1).
Standalone movable, local-use read-only board window: Workers, Assignments,
History (30 latest field closures), Statistics; remove NPC employment tab/link
from player's PDA only. Player Dispatch Job Board and contracts unchanged.
- At target tile recognize existing noticeboard by runtime sprite metadata or
attempt to install a compatible non-solid single wall-mounted vanilla board
(only known candidate sheets, verified wall facing and clear tile). No bundled
sprite asset or verified vanilla exact tile ID; if unavailable, use right-click
marked tile fallback, or place vanilla board manually. Never replace existing
furniture. Actual sprite, wall orientation, and physical walkability require
gameplay verification. UI closes beyond four tiles or on another floor. No PDA
needed for board use.
```

```
- Automatic invitation tick fallback uses saved nextInvite (existing native
Visits.update scheduler retained), player near HUB (350 tiles), dispatcher
ready, pressure admission and 2 visitor/10 loaded limits; no debug command
```

```
required. Regional workers may be invited regardless of level for ordinary
employment; new field contracts require persistent NPC PDA level >=2 for both
automatic and debug-armed offers. Level 1 ordinary employment still grants XP;
level 2+ invited regional workers prioritize field when free; natural visitors
without surplus may volunteer, natural visitors with surplus retain ordinary
jobs unless debug arm or invited. Existing accepted contracts unchanged. One
active field worker, two supply offers then one clothing offer (saved rotation,
clothing only if catalogue available), same rewards, 24h deadline and existing
streamlined expedition lifecycle. No automatic payment or teleport changes. Not
guaranteed to run when player is away or no eligible regional workers/slots
available. Debug controls remain optional.
```

```
- Final HUB Phase polish: exclude impractical outfit footwear (e.g. stiletto),
check stale visitor reservations (935 occupied a slot in latest log, 642 ended
saved trip), examine tick dips and stress-test capacity increases while
preserving dynamic admission gate; review clothing distribution if needed. Next
dev18.9e Rebuilding Civilization and physical road/HUB cleaning jobs; then
trader relocation (six of seven houses), Final HUB Phase (optimization,
population expansion), mandatory New LOS Version Compatibility, release
preparation. v1.0.2 frozen; regional network, Shady HUB, NPC bank looting
deferred.
```

```
- Offline: 83 Lua syntax, 302 field/auto/eligibility, 132 board UI + player
Dispatch, 9 board migration, 108 ordinary employment, 82 access/standing, 53
staff, 9 anti-stuck, 8 gathering visitor integration. Older 18.7a gathering test
fails historical capacity assertion identically on 3c baseline; final review.
Mocked game APIs and supplied native source, not actual gameplay. Original mods
unchanged.
```

```
v1.1.0-dev.18.9d.3c — Streamlined Simulated Expeditions (private)
- User log: 3b same-ID anti-stuck recovered NPC 914 from 13768,6690 to
13776,6707; normal employment still succeeded (642 and 138). NPC 935 generated
GunsOfTienPost93.46x30_Crate, then admission pressure delayed inbound until near
expiry. Twelve-piece live delivery remains unverified. Keep 3a + matching save
backup as verified rollback.
```

```
- New field supply and clothing jobs: 24 game-hour deadline, walk toward
designated gate, park same native record at saved outside home after gate
passage or after 1 game hour (when safe to capture). Native capture preserves
inventory and health. Off-site phase uses a token-matched objective and scoped
spawn guard; no rendered search or regional travel, no additional NPC creation.
Two-hour base procurement with existing PDA speed perk (max 35% faster). Cargo
is generated once in saved inventory via native serializer.
```

```
- Return moves same record to existing gate waypoint (13680,6744,0), then issues
short native return to office approach (13765,6690,0). After 2 game hours of
stalled return, one same-record office approach fallback. Loaded targets must be
free outdoors; known unstreamed waypoints are allowed when player is far;
blocked destinations retry until deadline. No force spawn or bypass of native
body manager. Busy/combat/sleep/trade live captures deferred; incompatible
external orders cancel. Existing reserved slot bypasses performance admission
pause for return; new visitor admissions still capped at 2, loaded budget 10,
one field worker. New 24h cutoff does not retroactively shorten existing active
contracts; historical jobs retain saved lifecycle/timing but their reserved
inbound is no longer gated by admission pressure. Failed jobs not revived.
- Supply $85/50 XP and 12-piece clothing $120/80 XP unchanged. Physical Morgan
handover, storage at (13776,6685,1) / (13777,6685,1), exact token/index cargo
validation, partial deposits, one-time bank/XP receipt, no duplicate welcome
retained. Off-site UI explicitly simulated; distance available during actual
departure and local return only. No automatic outfit distribution yet.
```

```
- Next dev18.9d.4 physical Employment Board/PDA cleanup after field polish.
dev18.9e Rebuilding Civilization: add observable local NPC road cleaning and HUB
cleaning missions; do not restore regional physical scavenging for procurement.
Trader relocation (six of seven surveyed houses), Final HUB Phase (capacity
stress tests and optimization), MANDATORY New LOS Version Compatibility, release
preparation. v1.0.2 frozen; regional network, Shady HUB and NPC bank looting
deferred.
```

```
- Offline: 82 Lua parsed; combined 271 field historical/new assertions, 105 UI,
```

```
9 anti-stuck, 108 ordinary employment, 82 public standing/access, 53 staff
persistence/chatter, 37 visitor routes + 8 gathering, 37 goods, 33 canteen, 38
player field, 66 procurement, 74 vehicle, 105 premium, 49 courier. Tests use
mocked engine APIs, some supplied native modules; actual rendering, cargo
restoration, gate and local handover require gameplay verification. Original
mods unchanged.
```

```
v1.1.0-dev.18.9d.3b — Outfit Bundles, Employment Progression and HUB Anti-Stuck
(private)
```

```
- User accepted 3a gameplay: clothing stored and ordinary systems work. Stable
rollback 3a with matching save backup. Log: NPC 138 delivered Spongie.Vest_Puffy
for $65/40 XP, NPC 935 delivered GunsOfTien.762x25_Crate_Subsonic for $85/50 XP;
NPC 914 remained at 13768,6690 repeatedly failing exit routing and occupying a
visitor slot. Console contains existing external PDA and LOSKite_Knock.lua:59
errors. No external files changed.
```

```
- New clothing contracts require 12 actual garments: aim for ten outfit roles
(top, pants, footwear, outerwear, head, hands, socks, underwear, mid-layer,
neck) and two spare pieces. Six core roles mandatory, optional missing layers
filled by appropriate spare core garments, never invalid vanilla fallback.
Runtime clothing metadata, condition >=70%, weather-appropriate insulation
(role-specific), non-cosmetic, installed item catalogue. Two-hour base search,
48-hour contract, one active worker, native outbound/return and physical Morgan
hand-in. Level at acceptance uses existing Q.Perks speed bonus (up to 35%,
search only); fixed money/XP. New bundle reward $120/80 XP (provisional); prior
single-garment jobs keep saved amount and behavior.
```

```
- Each garment uses the same contract token plus unique piece index. Persist
full-type/role manifest, one-time generation latch, native serialized or live
inventory cargo, per-piece stored count. Verify all pieces before ordering
inbound. Transfer one piece at a time to the two surveyed upstairs furniture
squares (13776,6685,1 and 13777,6685,1). A full cabinet pauses with remaining
items in worker inventory; split storage, save/reload and existing receipt guard
supported. Pay only after all 12 transfers. Partial deposits remain in storage
if assignment expires or fails; no replacement cargo or partial payout. Existing
native gear hooks reserve tagged garments. No automated resident outfitting yet;
actual equipment coverage and storage capacity depend on installed mods.
```

```
- Anti-stuck: outside native brain hook, observe loaded peaceful NPCs on owned
HUB walk tags or first two exit legs; require 90 real seconds with no >2 tile
progress and regular sampling. Ignore idle, companions, hostile, vehicle
visitors, sleeping/trading/combat, active non-walk actions, guards, mission
actors. Eligible permanent office staff on known add-on walk tags can recover.
Find closest verified loaded free outdoor square 3–5 tiles near a live
registered guard, inside HUB, >5 tiles from actor. Native capture/despawn and
same-ID re-streaming preserve inventory/health/objective; reset employment walk
retry, not mission or pay. One recovery per scan; cooldown one game hour and
runtime delay. No free guard square => no relocation. Native spawn failure
leaves saved record for ordinary body manager. Not a universal pathfinder fix;
verify in engine.
```

```
- Temporary PDA interface shows level, 12 acquired and stored count. Physical
Employment Board/PDA cleanup still 18.9d.4. Automated resident outfit allocation
not yet implemented; separate follow-up only after bundle verification. Next
18.9d.4 physical vanilla noticeboard, then 18.9e Rebuilding Civilization, six of
seven surveyed houses trader relocation, Final HUB Phase (including user-
requested controlled visitor and loaded-NPC cap increases; keep 2/10 for now,
measure simulation and retain dynamic pressure gate), MANDATORY New LOS Version
Compatibility, release preparation. v1.0.2 frozen; Regional Contract
Network/Shady HUB/PDA bank looting deferred.
```

```
- Offline: Lua syntax 82/82; field 210, UI 98, new anti-stuck 9, ordinary
employment 108, native standing 82, staff 53, visitor routes 37 + gathering 8,
canteen 33, goods 37, player field 38, procurement 66, vehicle 74, courier 49.
Mock engine/native source where applicable, no actual game runtime testing.
```

```
v1.1.0-dev.18.9d.3a — Seasonal Field Employment (private)
```

```
- User accepted 2c: all 26 gameplay checks; extended absence >8 days and >7 days
with reload; console confirms same-ID recovery of group 611 and all eight staff,
```

```
and worker 138 completed HBAC.ReloadingTool for $85/50 XP once. New stable
rollback is 2c with matching save backup.
```

```
- Scoped Voice.pick guard for permanent staff, registered traders/guards:
suppress native oFood_low/mid, replies and oDoubt_food only. Ordinary household
chatter, clothing/seasonal needs, trades and duties remain. Existing office-only
stock/relocation protection unchanged; deeper trader group persistence belongs
to relocation phase.
```

```
- New jobs search 2 game hours instead of 6; active saved search deadlines not
rewritten. One active worker, native travel, simulated real cargo, 48h deadline,
same receipt safeguards. Seasonal clothing job mixed in ~1/3 of unforced
eligible no-surplus field offers if catalogue candidates exist; separate debug
arm option; existing supply force remains. Climate at acceptance locks
cold/warm/mild; installed non-cosmetic clothing, actual insulation and condition
checked. $65/40 XP, persistent clothing completion counters (NPC and HUB). No
new level-based speed scaling or separate reputation yet.
```

```
- Clothing returns physically to Morgan; same item transferred into existing
furniture container at (13776,6685,1) or (13777,6685,1), not consumed or floor-
dropped. Full/unloaded/missing storage waits within deadline without payout;
verified removal and insertion required; failed insertion attempts rollback only
if confirmed absent; ambiguous transfer review closes without payment. Active
garment reserved through native Gear.offer and Warmth.layerGain hooks, released
on completion; native seasonal outfit selection otherwise unchanged. Does not
implement forced dressing from storage. Actual container identity and engine
behavior require gameplay testing.
```

```
- Temporary PDA interface displays assignment, season, storage waiting, distance
and clothing completion count. Physical vanilla noticeboard/PDA cleanup remains
dev18.9d.4 after field system polish.
```

```
- Offline: 82 Lua compile, 140 field, 53 staff, 95 UI, 108 ordinary employment,
82 access, 37 goods, 33 canteen, 38 player field, 66 procurement, 74 vehicle
procurement, 105 premium, 49 courier. Mocks and supplied native modules where
applicable; no engine test.
```

```
- Next: validate 3a and complete employment progression as needed -> 18.9d.4
physical Employment Board -> 18.9e Rebuilding Civilization -> relocate traders
to six of seven surveyed houses -> Final HUB Phase -> MANDATORY New LOS Version
Compatibility -> release preparation. Regional Contract Network, Shady HUB, PDA
bank looting deferred; v1.0.2 frozen.
```

```
v1.1.0-dev.18.9d.2c — HUB staff persistence and simulated field employment
(private)
```

```
- 2b gameplay: 18/24 checklist items checked (all A/B); worker 642 returned with
GunsOfTien.BoxBulletsRifleMSP, received $85/50 XP once (bank $196). Worker 916
acquired MarzGuns.556x45_Box_Overpressured while loaded and physically returned,
but closed departed_before_turnin because Morgan was absent. Actual save/reload
test pending. Native LOS log: eight office bodies unloaded normally, office
household group 611 moved from 13778,6687 to 14354,5956 (931 tiles) after seven
days without food. All eight IDs reached their new native home
(1036,1037,1038,1039,1040,1041,1062,1069). No evidence in these entries of
deletion. This is the native background household stock/hunger and relocation
path, not a simulated cargo failure.
```

```
- Scoped Camp office persistence: only registered group with exact office-site
tags, unique recognized slots and matching native group membership qualifies.
Wrap native Stock.update to keep office abstract stock day current and clear
hunger count; suppress its hungerDay and fleshPick, and block native
Factions.moveOn. Hourly private relocation uses a temporary post objective for
the office only when no post already exists, restored synchronously even on
native error. Other households retain their native simulation. No source files,
group stock supplies or standing/Dispatch ledgers rewritten. Existing physical
staff need protection remains intact; bodies still unload normally.
```

```
- Same-record recovery: if office home/moving state was displaced, restore
registered group anchor and clear moving/nomad/leaveAt. Unloaded living non-
faction staff with valid saved post and outside-HUB/move/travel state are reset
to their saved post via Records.moved; no duplicate creation or forced live
teleport. Live displaced staff receive native rush post order; after natural
unload saved position recovery applies. Existing dead/fallen/lost records are
```

```
not revived by this repair. Exact-ID repair requires intact group membership and
saved post; game backup recommended. Native spawn caps and square availability
still apply.
```

```
- Per user decision: simulated cargo after six game-hour search is the sole new
contract acquisition path. Remove LOSLoot.perform interception; ordinary native
loot behavior unchanged, pre-existing tagged cargo honored. Keep universal item
catalogue, real native saved/live inventory, physical return/removal, 48h total
deadline, $85/50 XP, one field worker, no duplicate allowance/payment. Returning
worker waits for Morgan if unavailable; routine visit expiry no longer forces
departure during active hand-in, local desk timer resets on availability; total
deadline and explicit departure/changed orders remain. Closed jobs are not
automatically reopened or paid. PDA displays WAITING FOR MORGAN and simulated
countdown; physical board deferred until field system polish.
```

```
- Offline: 82 source Lua files compile; 44 staff persistence, 104 field, 92 UI,
108 ordinary employment, 82 standing/access, 14 existing staff identity, 34
staff schedule, 6 buyer routine, 37 goods, 33 canteen, 37 visitor routes, 8
gathering visitor integration, 38 player field, 66 procurement, 74 vehicle
procurement assertions passed (Lua 5.4 mocks and native modules where
applicable). Actual save repair, re-streaming and extended away-time need
gameplay test. No full engine test available. Historical 2a/2b native loot
assertions superseded by 2c test; historical tests preserved as records.
- Roadmap: 2c staff recovery/regression + full field cycle/save reload ->
dev18.9d.3 expanded employment/progression -> dev18.9d.4 physical Employment
Board / remove temporary PDA view -> dev18.9e Rebuilding Civilization -> trader
relocation (six of seven surveyed houses) -> Final HUB Phase -> MANDATORY New
LOS Version Compatibility -> release prep. v1.0.2 frozen; dev18.9d.1d last fully
verified rollback (restore matching save backup). No new progression work in 2c.
```

```
v1.1.0-dev.18.9d.2b — simulated field procurement and distance tracking
(private)
```

```
- dev18.9d.2a gameplay: 13/22 user checks passed, including all existing
regression and acceptance checks; NPC 915 Jonah Rose walked to the gate,
unloaded, travelled 1608 tiles and reached saved home at 14023,5478. Native
scavenging was not observed; search closed changed_assignment (not expiry).
Ordinary NPCs 935 and 333 completed food and modded boxed-ammo jobs. No direct
LOSPDA exception found in reviewed logs; external PDA format and missing
vegetation tile messages remain. Field return/hand-in and live save/reload
unverified.
```

```
- Six game-hour search window after reaching field area. Prefer genuine native
LOS loot transfers when observed; then simulate ONE compatible installed
medical/tool/ammo-box item if still empty. Uses installed script catalogue and
runtime GoodsValue validation (no fixed vanilla IDs), tags cargo by assignment
token. For unloaded worker, serialize via native LOS.Items.save into actual
rec.carried; native LOS restores it when body loads. For loaded worker, add to
real inventory and verify object. No remint after insertion or if cargo later
lost; no payment before actual return and desk surrender. No forced
spawn/teleport; native combat, travel, loaded capacity and pathfinding remain
authoritative. Simulated source explicitly labeled in debug PDA and logs.
Existing active 2a search initializes a six-hour timer; failed historic job is
not revived.
```

```
- Scoped temporary reservation around native Visits.update prevents competing
social/trade visits from stealing active idle field worker; existing Living
guard retained. Unrelated explicit orders, recruitment, hostility, death and
timeout still close without payment. Temporary door/sleep/rest and native return
home during search are allowed. Field closure logs native objective for
diagnosis. One field worker, 48h deadline, $85/50XP, no duplicate welcome or
reward; other HUB systems unchanged.
```

```
- PDA NPC EMPLOYMENT now displays distance to player and HUB entry using live
body coordinates or estimated native saved coordinates, source label, fallback
countdown and remaining deadline. No exact home coordinates in UI. Still a
temporary testing screen: after field system polish, move to vanilla-sprite
physical Camp Fitzgerald Employment Board context menu and standalone HUD;
remove NPC employment from player PDA.
```

```
- Offline validation: 82/82 Lua source files parsed, 98 field lifecycle
```

```
assertions (including original 56), 91 Dispatch UI, 108 ordinary employment, 82
standing/access, 81 bounty, 35 combat, 38 player field, 66 player procurement,
74 vehicle procurement, 105 premium logistics, 33 canteen, 37 goods, 8 gathering
visitor integration. Mocked engine/native inventory lifecycle; actual in-game
save/load, body spawning, item retention, return and handover need gameplay
validation.
```

```
- Roadmap: 2b gameplay verification -> dev18.9d.3 expanded independent
employment and progression -> dev18.9d.4 proposed physical Employment Board/PDA
cleanup -> dev18.9e Rebuilding Civilization -> relocate traders into six of
seven surveyed houses, preserve identities/standing/shop/mission progression ->
Final HUB Phase (stabilization, performance, holdout exclusion, staff
positioning) -> MANDATORY New LOS Version Compatibility (new
dialogue/radio/hooks, saves, regression) -> release preparation. v1.0.2 remains
frozen; Regional Contract Network, Shady HUB, NPC bank looting deferred. Keep
dev18.9d.1d stable rollback.
```

```
v1.1.0-dev.18.9d.2a — NPC field employment pilot (private)
- dev18.9d.1d accepted in gameplay by user: all seven checks passed, native
public standing restored -24 -> 0; three Trade interfaces, peaceful staff,
independent Dispatch standing, visiting NPC behavior and ordinary
employment/departure verified. Log: NPC 138 received $25 welcome and surrendered
real MarzGuns.308_Box for $65/40 XP; native admission paused/resumed. External
LOSKite_Knock.lua:59 null building error and Survivor PDA PRPGE_PDALang.lua:115
startup formatting exceptions identified, not patched. Tick cadence fluctuates;
no claim of permanent FPS fix.
```

```
- New scoped field procurement pilot: friendly independent pedestrian survivors
with an actual ground-floor home outside the HUB, within 1800 tiles of office,
can volunteer if no regular spare-inventory offer. One persistent field worker,
reserves one existing visitor-cap slot, 48 game-hour deadline, one qualifying
freshly acquired medical item/tool/ammunition box, $85 and 50 NPC XP after
actual surrender only. Existing regular spare-item pay and welcome allowance
unchanged. Debug option can arm next eligible field volunteer even if surplus
exists; debug-generated NPCs, vehicles, raiders, companions and
protected/mission staff excluded from field pilot.
```

```
- Native board/desk acceptance, existing HUB gate/dispersal, then native travel
to own home. Native LOSLoot.perform observation tags only real successful
transfers into worker inventory that qualify as native trade surplus. No new
items, no stock generation or forced loot focus. Native LOS saved carried-item
metadata can prove acquired cargo during subsequent unloaded travel; offscreen
acquisition from abstract stock is NOT implemented. Native scavenging may fail
to find required supplies and unloaded workers may expire without a physically
observed acquisition. Returning worker reuses visit sequence (no second
welcome), physically reports to Morgan, exact tagged surplus removed and
existing idempotent bank/XP receipt credited once. No NPC/player standing
changes, no player cash. Changed orders, death, lost cargo, timeouts, path
retries and unavailable APIs fail closed; native combat/needs remain in control.
- Dispatch OVERVIEW -> NPC EMPLOYMENT read-only active worker, stage, target,
home coordinates, deadline, reward, verified find, latest result and counts.
Existing player job board, HUD and reputation unchanged. No global HUD field
tracker yet. Debug LOSPDA DEBUG -> NPC employment -> Arm next eligible field
assignment.
```

```
- Offline: 82 Lua files compile; 56 focused field state/loot/ledger assertions
with mocked native actions; 89 Dispatch UI assertions (80 previous + 9 new);
ordinary employment 108, access/standing 82, bounty 81, combat 35, player field
38, procurement 66, vehicle procurement 74, premium 105, courier 49, canteen 33,
goods 37, vehicle lifecycle 64. No live PZ run available. Functional changes
limited to add-on HubEmployment, DispatchUI, DebugStanding plus Bridge and mod
metadata. Native source mods unchanged.
```

```
- Next: gameplay validate field pilot before expanding. dev18.9d.2b investigate
verified native offscreen acquisition/source-backed cargo, field HUD and
independent NPC employment reputation if needed; then dev18.9e Rebuilding
Civilization story; trader relocation into six of seven outlying Camp houses
after employment/story (preserve identities and standing), final HUB
stabilization. Regional Contract Network deferred; original v1.0.2 frozen. No
```

# `Shady HUB or NPC bank looting yet.` 

```
v1.1.0-dev.18.9d.1d — public HUB standing safety net (private)
```

```
- Gameplay 1c accepted: user verified all three native Trade menus, stable
staff/native-visitor performance and recovery after debug removal; natural
invitations work. Current log NPC 916 welcome visit 2, $65/40 XP procurement,
exit. Native final samples 24–35 frames/sec; not a controlled benchmark.
- Registered dedicated office group (Morgan, Sienna, Ruth, Walter, guards):
suppress native Standing.add negative events, preserve positive values, recover
existing negative standing to zero and clear legacy hostility flags. One-time
negative personal trust recovery for tagged staff, not a continuous trust
freeze. No Dispatch reputation/PDA reputation/personal rapport ledger changes.
Native standing reductions for theft against dedicated public staff are also
suppressed by this policy; actual theft code and existing safety shield remain
unchanged.
```

```
- Visiting survivors: protect exact native trespass reasons only in the public
office footprint or configured trader public zones inside the HUB, with a living
loaded visitor and recognized visit marker. Use native talkedAt guest timestamp;
suppress matching trespass turnHostile entry. No general visitor reputation
reset, no private-home immunity, no erasing existing raider hostility, no
suppression of genuine theft or combat penalties against visitors. Other groups
and current remote traders unchanged.
```

```
- Future seven-house trader relocation: dedicated registered trader safehouse
groups with configured site inside HUB and exclusively tagged traders/guards
qualify for the same permanent standing policy. This does not relocate traders
or modify sites, mission thresholds or geometry. Regional Contract Network
remains deferred; frozen LOS source version until HUB stable.
```

```
- Offline: 82 Lua files compile; 82 access/standing/performance assertions using
original native LOS modules and supplied Kite code; employment 108, bounty 81,
combat 35, UI 80, procurement 66, field 38, current vehicle 74, premium 105,
courier 49, canteen 33, goods 37, vehicle lifecycle 64. Historical dev18.9c.2
vehicle test fails identically on 1c and 1d because it predates split board IDs;
updated test passes. Historical 1c standing assertions intentionally superseded
by 1d test. No in-game test yet.
```

```
- Only functional change: LOSPDA_TraderAccess.lua. No additional per-frame
diagnostics or AI optimization, no invitation-cap changes, no new employment
features. Original source mods untouched.
```

```
v1.1.0-dev.18.9d.1c — public office Trade and diagnostic fast path (private)
- Gameplay 1b: native work seekers 642 and 643 each completed a real modded
ammunition assignment ($65/40 XP and $8/8 XP) and purchased water ($4 each).
Both departed and dispersed; previously stranded 333/914 recovered. New 916
invitation succeeded. Two debug NPCs 1117/1118 were spawned, departed and
cleaned; slowdown persisted with seven staff. Baseline native brain cost also
rose before debug spawns. No proof of sole cause or measured FPS fix.
- Native LOS recorded mistaken trespass penalties for the Vale household, -8 ->
-16 -> -24, disabling native Trade at wary threshold. Public office guest
renewal now uses native Brain.talkedAt guest timestamp instead of artificial
tradeUntil holds; the original private LOS Theft visitor predicate reads it and
native trade behavior does not clear it. Refresh only the registered office
owner while player is in the HUB. Ignore only exact native walked-into/would-
not-leave-home negative standing events for that public owner while player is
within HUB. Real theft, damage, other standing, private homes and traders retain
native rules. Existing negative standing is not reset.
```

```
- Scoped native Talk.addOptions guard exposes the service Trade action only for
the three registered service NPCs within same floor and 3.2 tiles. Restore the
native Trade.canTrade predicate immediately after menu construction even on
exception. Existing barterWith routing and physical UI access checks remain
unchanged; ordinary native barter eligibility is not globally bypassed.
- Optional supplied KiteSelfDef.check performs scans and logs before rejecting
non-companion/non-panel survivors. Skip that unused path for living non-party
survivors inside HUB only if the actual panel-members API returns a table;
otherwise delegate. Preserve native AI, companions, panel members, raiders and
outside-HUB behavior. No global log filter or third-party file edits. One-time
```

```
hook and aggregate skip counter in debug log at 60s cadence. The running game
log includes kiteUnload, not found in supplied Kite archive; broader
accumulating native brain overhead remains unresolved.
```

```
- Offline tests: 82 Lua files compiled; 52 new access/performance assertions
with supplied native LOS Standing, Trade, Talk, Theft and KiteSelfDef source +
mocked APIs. Employment 108, combat 35, bounty 81, UI 80, procurement 66, field
38, vehicle 74, premium 105, courier 49, canteen 33, visitor recovery 37,
vehicle lifecycle 64. No gameplay validation yet. Keep 2 visitor cap, no field-
employment changes.
```

```
v1.1.0-dev.18.9d.1b — work visitor departure recovery and buffered diagnostics
(private)
```

```
- Gameplay 1a: NPC 333 completed modded firearm job ($100, 60 XP); NPC 914
received welcome credit but had no surplus. Native Living assigned both a trip
during their visit; they walked north and unloaded inside the shield. Capacity
2/2 remained after tick-rate recovery. No new test NPC observed in latest
session. Native brain cost still rose after population returned to eight; no
confirmed root cause for sustained load.
```

```
- Guard only existing scheduler-tagged, friendly pedestrian work visitors during
native Living.update. Temporarily withhold scavenge eligibility during the
hourly native trip selection; restore the exact objective after the call,
including on error. Other NPCs retain native behavior. Existing interrupted work
trips with saved employment home and visit latch are recovered through native
return travel if unloaded, or designated gate departure if live. No teleport,
forced despawn, new NPC, vehicle, inventory or reward change. Slots remain
occupied until actual departure. Saved records without the required markers are
not guessed at or rewritten. Debug-generated NPCs are excluded from regional
invitation candidates, not from normal welcome or on-site employment.
```

```
- Debug-only LOSPDA_dev.txt in Zomboid/Lua: selected employment, departure,
canteen sale, 30s population/admission snapshots and 60s HUB timings. Buffered
max 64 pending lines, max 900 event characters, at most one write per 10
seconds, max 256 KiB per Lua session; first successful flush replaces previous
log, file failures disable logger. No global print interception or new per-frame
file writes. A hard exit may lose unflushed lines. No log I/O outside debug
mode. Keep normal console and LOS native log for full context. Timings now flush
on existing visitor tick even after all visitors leave.
- Invitation radius/interval/cap, allowance, NPC account/XP receipts, canteen,
jobs, traders, vehicles and combat unchanged. Performance improvement and actual
movement/recovery pending gameplay verification.
```

```
v1.1.0-dev.18.9d.1a — employment admission and diagnostic hotfix (private)
- Gameplay dev18.9d.1: six welcome credits, two verified ammo-box jobs, one
canteen purchase; native visitor 935 departed and returned home. Sustained
native simulation slowdown remains under investigation; no employment exception
confirmed. Third-party LOSKite_Knock null-square error is outside this patch.
- Invite search 1800 tiles, every 3 game hours; retains cap of 2
managed/ordinary visitors and counts departures and in-flight routes. Defers
invitations at 10 loaded LOS NPCs or sustained tick rate below 15/s (two 5s
windows); resumes after two windows >=18/s. Tick cadence is not measured
graphical FPS. No forced eviction or native NPC spawning. Debug invitation
respects admission. Existing pending routes reconciled even when admission is
blocked. Blocked checks retry in 1 game hour.
```

```
- Early completed/retry checks, one-time NO SURPLUS diagnostic per visit,
welcome/exit coordinates, separate employment timings in HUB PERF. Payments, XP,
prices, native departure, vehicles and existing contracts unchanged. Actual
performance improvement not yet measured in-game.
```

```
- Roadmap revision: dev18.9f Regional Contract Network deferred; consolidate
existing clinic (3+1), military (3), four solo traders into six of seven
outlying houses in the existing HUB shield after employment/story work, seventh
reserved. Preserve existing core and shops, identities, standing and saves;
custom map undecided. Optional survey, clearance and player-built emergency
supply shed missions deferred. Shady HUB and account looting deferred.
```

```
v1.1.0-dev.18.9d.1 — NPC employment pilot and recurring welcome allowance
```

```
(private)
```

```
- Existing eligible unloaded regional survivors receive a bounded native travel
order toward Camp Fitzgerald, not a fabricated NPC or vehicle. Scan interval six
game hours, radius 1200 tiles, target visitor cap two; no guarantee of daily
arrivals.
```

```
- $25 welcome credit to the existing NPC bank per observed independent visitor
session, including admitted raiders. Rearm after a recorded exit at least 35
tiles outside the boundary and two game hours away. No reload/boundary spam.
Permanent staff, companions and mission targets excluded.
```

```
- Friendly idle visitors with actual native trade surplus visit the existing
board, approach Morgan, accept and surrender one eligible spare item. NPC
bank/XP receipt per visit. No player offer consumed, no timer-only payments, no
new items or cash spawned, no inventory added to Morgan. Native reserves, food,
combat, courier and departure take precedence.
```

```
- Debug NPC employment submenu: regional invitation and employment totals.
Physical route and game behavior pending testing; no autonomous field scavenging
or high-risk NPC assignments in this pilot.
```

```
UPDATE: dev18.9c.3a bounty gameplay accepted 8/8, native HUB neutrality retested
by user. dev18.9c.3b cosmetic tagged-PDA identity and timer labels; pending
focused retest. Next 18.9d independent NPC employment. Ignition-key gameplay
check still pending. Post-HUB Shady HUB and NPC account looting remain deferred.
UPDATE: dev18.9a.2 social suppression accepted, premium gameplay verified;
dev18.9b implements standard delivery failure recovery and initial physical
procurement contract board. Gameplay pending. Next dev18.9c advanced objectives;
then NPC employment, HUB story, regional network, final stabilization.
UPDATE: dev18.9a.1 premium logistics accepted by player (7/7); dev18.9a.2 scoped
native courier social suppression, gameplay pending. Next dev18.9b high-risk
contracts.
```

```
UPDATE: dev18.9a.1 targeted premium generation and UI hotfix; ordinary logistics
verified by player; premium cargo and payment pending gameplay.
UPDATE: dev18.8b.1 goods buyer gameplay verified. dev18.9a premium logistics +
Morgan state/HUD implemented, gameplay pending. Next dev18.9b high-risk player
contracts; 18.9c advanced objectives; 18.9d NPC employment; 18.9e HUB story;
18.9f regional network; final stabilization (holdout exclusion and staff
positioning).
```

```
UPDATE: dev18.8a.1 vendor working area and daily schedule implemented, focused
gameplay validation pending. Next: general goods buyer after canteen accepted.
UPDATE: dev18.7b gathering gameplay verified (10/10). dev18.8a physical food
vendor implemented; gameplay pending. Next: general goods buyer, then dev18.9
Dispatch Office. No further vehicle redesign.
```

# `LOSPDA v1.1.0 PRIVATE DEVELOPMENT ROADMAP` 

```
Frozen release candidate v1.0.2. Preserve separate compatibility mod.
```

```
Verified vehicle baseline: dev18.6d.4 (user gameplay confirmation: all seven
acceptance criteria passed). Freeze vehicle features; dev18.7a only tunes
automatic recovery timing. dev18.6c.7 remains the driving foundation. Preserve
neutral HUB, medical care, ambient dialogue, leisure and
pedestrian departure/dispersal.
```

- `18.6c — persistent parking and vehicle visitor lifecycle.` 

- `18.6c.1: parking footprint hotfix; user verified arrival to bay 2, disembark blocked by clearance validation; re-test still pending. 18.6c.2: embedded Camp road preset, automatic new-save initialization, editable parking count and positions; no traffic capacity change.` 

- `18.6c.3: new-save preset verified; bounded local bypass and spawn footprint validation for wider vehicles; user verified both bypasses, parking and disembarking.` 

- `18.6c.4: separate native boarding from outbound clearance; same-car return and parked outbound maneuver still require gameplay testing. 18.6c.5: same-car boarding gameplay verified; directional recovery, entrance maneuver allowance and optional approach/drive-through paths.` 

```
  User confirmed one full neutral same-car round trip after revised survey.
  18.6c.6: embed revised survey, proactive road-surface/obstacle preview,
  actual vehicle dimensions, reorganized debug menu. Large vehicle round
  trip and save/reload remain pending.
```

- `18.6c.7: c.6 neutral round trip confirmed by console; universal dirt sprite family preference, staged path search, lower repeated engine calls and driving performance diagnostics. Gameplay FPS and wider vehicles pending. First controlled pilot: same-car reservation, disembark/visit/reboard, reverse route, saved identity and recovery controls. Validate physically before adding native group/passenger trips and automatic admission/handoff. 18.6d — traffic management, capacity, admission queue, congestion and vehicle recovery; long-term dynamic vegetation/obstruction detection. 18.6d.1: one moving corridor, multiple reserved parking bays, departure priority, FIFO queue, direction-specific same-record recovery with deferred loaded-destination validation. Fresh single-driver native admission/handoff pilot. Gameplay test before broader native group/passenger adoption and active passing-trip integration; retain c.7 fallback.` 

- `18.6d.3: unify nearby NPC and vehicle departure commands; recovered foot departures independent of moving corridor. Gameplay retest pending. 18.6d.2: preserve normal HUB visitor behavior, reuse pedestrian exit for recovered drivers, separate stored recovery from physical bays, and transfer debug cars to native onward road travel. User verified d.1 basic recovery and normal round trip; multi-bay and onward behavior pending. 18.6d.4: approved final scoped vehicle stabilization. Keep c.7 navigation, ordinary visitor activities, one moving corridor and independent bays. Recovered pedestrians use ordinary departure; save cars separately and return them to abstract LOS ownership after exit. Retire queues and trip interception. Debug-initiated visits for now; automatic mixed arrivals, passenger groups, active native group adoption and advanced traffic are optional later expansion, not blockers for gathering sites and missions. Gameplay acceptance: normal round trip, independent bays, ordinary recovery, outbound handoff, save/reload and neutral/hostile behavior. No perfection requirement for steering, parking angles, or visible off-screen transfers. 18.7 — NPC Gathering Site Location System. 18.7b: user verified area painter and supplied seven surveyed rectangles and two future vendor positions. Permanent Camp preset, activity rotation, native seating, rain shelter, Z-aware walking, initial needs and activity banter. Gameplay acceptance pending; 18.7c only if essential behavior needs adjustment.` 

- `Goods selling NPC at 13764,6687,1 (buy player inventory) reserved for economy design; food vendor at 13757,6691,0. No vendor spawning yet. 18.7a: implemented per-save rectangle registration, reusable debug area painter, same-floor native walking and capacity-limited gathering for ordinary visitors. No automatic site coordinates: survey in game. Gameplay validation pending; furniture/animation and cross-floor pathing are not requirements for this phase. Move to food/drink vendor after gathering functionality is verified. Vehicle development frozen. 18.8 (proposed numbering) — NPC Food/Drink Vendor.` 

- `Persistent vendor identity, stock and real food/drink items; native/PDA trade and NPC purchase/consumption integration to be designed and tested. 18.9 (proposed numbering) — Dispatch Office mission system completion. Restore original purpose of Camp Fitzgerald HUB: persistent Morgan Vale, protected four guards, dispatcher interface and Open Contract Board, dedicated DISPATCH tab separate from Survivor Missions; PDA always usable. Original office foundation already supports OVERVIEW/SECURITY, CONTRACTS, COURIERS and HISTORY; existing worldwide open delivery contracts and native group couriers operate even if office NPC unloaded. Existing cargo categories mixed, food/water, medical, ammo, tools; Request Delivery LOS storage and companion dispatch retained. Expand dispatcher-specific mission lifecycle, NPC identity/XP/bank/rapport, office reputation, commission/urgency/failure and upgrades (earlier proposals; design pending). Later shady dispatcher was in original proposal; deferred for design. HUB stabilization — full regression checks before mission expansion. Mission expansion AFTER HUB completion — road clearing/trees, wreck removal,` 

```
  infrastructure inspection, parking maintenance, supply-route security,
  and subsequent survivor/trader mission types. No automatic erosion removal.
```

```
Source basis: prior Update Clinic Missions chat context; existing package
DEV_110_DEV18_1_DISPATCH_OFFICE_FRAMEWORK_TESTING.txt,
DEV_110_DEV18_1_4_VERIFIED_DESK_CLEAN_DISPATCH_UI_TESTING.txt,
42/media/lua/client/LOSPDA_DispatchUI.lua, and CHANGELOG.txt.
New phase numbers and feature mechanics are proposals, not implemented yet.
```

# `Current milestone update — dev18.8b` 

```
  Vehicles, gathering, canteen and vehicle spawn guard gameplay accepted.
General Goods Buyer implemented for testing. Next: Dispatch Office after goods
acceptance.
```

```
  HUB FINAL STABILIZATION backlog: exclude temporary HUB visitor groups from
native holdout construction and home establishment; retain localized vehicle
safeguard; tighten Ruth preferred standing location without reducing shop
radius; review staff routines and population/pathfinding; full regressions. Do
not change source mods.
```

```
Current milestone update — dev18.9c.3
```

```
  Dev18.9c.2 accepted (carried-key handover); ignition-key gameplay pending.
  Dev18.9c.3 replaces planned Dispatch rescue/escort with native hostile bounty
  targets, tagged PDA evidence, two board categories and bay distance hints.
  Next: dev18.9d Independent NPC employment; dev18.9e Rebuilding Civilization
  branching story; dev18.9f Regional Contract Network; HUB Final Stabilization.
  After all HUB systems complete: Shady HUB and optional NPC-owned PDA bank
  looting. Bind actual PDA ownership to persistent NPC ID, require verified
death
```

```
  and possession, make transfers one-time and atomic, evaluate faction/standing
  consequences. Do not implement ordinary bank looting in the bounty build.
```

# `DEV 18.9e.6a — Fitzgerald trader district` 

```
Six surveyed workplaces, ten original traders plus rescue-gated Naomi, two exact
district guard posts, shared HUB shield. Stable site identifiers retained.
Former sites retired, native ownership moved, old guard posts and bed
assignments released; pending actors held until safe loaded placement. Surplus
guards released at new district as ordinary survivors. Legacy siege disabled
with compatibility facade; active obsolete trader perimeter missions retired
safely and future branch objective replaced. .6b: native sleeping
validation/polish and unified Morgan/Gus/SOS vehicle handover (not in .6a).
Final HUB stabilization then newest LOS compatibility, UI overhaul except
floating HUD, legacy tech/story, optional backlog. No native source mod edits.
```

```
=== Current authoritative sequence — user approved 2026-11-30 ===
1. Refactor.1d accepted fresh-save Gates A–F; rollback baseline. No repeat
entire checklist required.
```

```
2. Refactor.2 mission rework (this candidate): validate SOS virtual vehicle
registration/key transfer/removal and Gus hints, preserve Morgan and ordinary
generators. Targeted gameplay verification before proceeding.
```

```
3. Refactor.3 remaining legacy code cleanup (separate build): audit dead branch
vehicle origin code, legacy compatibility facades, duplicated logic, wardrobe
classifications and warning/performance findings. Keep save migration and native
hooks required by old saves. Verify targeted regression and close remaining
Final HUB stabilization items, do not reopen unrelated feature scope.
```

```
4. New LOS Version Compatibility: user wants current LOS release immediately
after legacy cleanup is accepted. Obtain actual current source and compare APIs;
do not silently upgrade now. Retest native hooks, migration, escort,
recruitment, trading, UI, persistence, infrastructure and performance. Source
mods remain unchanged.
```

```
5. Release readiness and deferred feature roadmap; v1.0.2 freeze remains until
compatibility/release decisions. Optional Division expansion later (design
archived), not a prerequisite. Any historical roadmap sequencing that differs is
```

# `superseded only by this appended entry, not deleted.` 

```
=== 2026-11-30 Refactor.2 acceptance / Refactor.3 candidate ===
Refactor.2 accepted for seven executed live checks; generator test separately
unexecuted. Refactor.3 focused legacy cleanup next, then New LOS Version
Compatibility immediately after user acceptance. Final HUB stabilization already
covered by accepted Refactor.1d gates; remaining nonblocking findings retained,
no unrelated features inserted. New LOS source supplied as
LOSNEWUPDATE+CHANGELOG.zip but not installed or integrated in Refactor.3. Public
release freeze remains.
```

```
=== User-approved dev.19 staged compatibility / 2026-11-30 ===
Refactor.3 accepted 5/5. Final HUB regression/legacy work accepted. 19.0a core
compatibility current candidate. 19.0b memory/dialogue/Trust response/native
banter; 19.0c full board and Task List contract ownership and crate delivery;
19.0d radio/PDA coexistence; 19.0e Ten Years Later and months-later
initialization/utility detection; 19.1 complete live regression and performance.
No Smooth Moves or ZombieBuddy; no microphone integration. Preserve full audit
and prior archive. No new gameplay features before compatibility accepted.
Public 1.0.2 freeze retained.
```

```
19.0a core live pass with exceptions; 19.0a.1 public safety focused hotfix
pending. Then 19.0b Memory/Dialogue/Trust and native NPC conversation
coexistence; 19.0c stock-driven supply SOS + native crate and one-contract
ownership + Task List; 19.0d radio; 19.0e ALL native start scenarios incl Ten
Years Later, private population seed reservation and utility detection; 19.1
extended regression. No ZombieBuddy/Smooth Moves or Melee Kite changes.
```

```
19.0a.1: six focused checks passed, native trust drift issue addressed in 19.0b;
medical trader untested. 19.0b current candidate: trust home, native memory and
dialogue, native banter coexistence, bedtime loop prevention, Morgan +2 native
household standing. Separate relationship score consolidation proposed; awaiting
agreement, not a migration in this build. Next 19.0c native stock/boards/crates,
then radio, all starts including Ten Years Later, full regression.
```

```
19.0b accepted (8/8 executed; clinic deferred). 19.0c stock/board/crate and
read-only native Task List candidate; ambient frequency polish included. Pilot
stock categories food/water/medical/ammo; native guns/melee/tools/materials/fuel
kept native until safe independent adapter. After 19.0c acceptance: 19.0d radio;
19.0e all starts/Ten Years Later and utilities; 19.1 full integration
regression. Relationship score consolidation, staff sleeping quarters and
deferred roadmap remain backlog; no optional Java or Melee Kite modification.
```

```
19.0c: 7/9 checklist pass, 1 failed Journal, 1 skipped Naomi. 19.0c.1 recipient
lifecycle and native task/contribution follow-up candidate; observe ammo
reconciliation recurrence without changing accounting. Then 19.0d radio, 19.0e
world/scenarios, 19.1 regression. Existing backlogs unchanged.
```

```
19.0c.2 — recipient identity and native contribution follow-up; keep 19.0d radio
gated until retest. Stock disappearance is an unresolved separate investigation.
```

```
19.0c.2 accepted 5/5. Ammunition stock behavior accepted, no patch. 19.0d radio
coexistence candidate: targeted memory routing fix only, preserve native radio
interactions. Then 19.0e all native starts/world initialization and utility
detection, 19.1 full integration regression. After compatibility, approved UI
Redesign Stage 1 Floating HUD 2.0 (Mod Options display modes and validated quick
actions); Stage 2 Journal/Dispatch/relationship consolidation. Resume deferred
feature roadmap afterward.
```

```
19.0d accepted 5/5. Approved: 19.0e.1 startup barrier, full red-square
reservation, Life Stages safeguards; 19.0e.2 historical ages once,
normal/months-later/Ten Years Later utility detection (municipal vs local),
calendar/time separation, existing saves and unchanged reconstruction
progression; 19.0e.3 scenario-specific PDA origin and era layer, Survivor.NET
tutorial, pinned Morgan broadcast, A Place to Start optional no-deadline
introduction, safe narrative gate (proposed nearby zombie radius 15, five safe
seconds, non-pausing, defer during combat/aiming/running/driving/timed actions,
preserve progress if danger returns, no repeat/duplicate device/reward; existing
players not forced). 19.1 extended regression. UI Redesign Stage 1 Floating HUD
2.0 approved, modes in Mod Options plus shared validated quick actions. Stage 2
Journal/Dispatch/relationship consolidation. PDA Communications 2.0 proposed:
native free-text Type-to-Talk, hybrid loaded/offscreen record-safe topics,
configurable 900/2500/5000/unlimited coverage independent of SOS radius and
physical handovers, no forced body/chunks, audit parser topics, optional
verified known hostile-contact native diplomacy mirror. Resume deferred features
after compatibility.
```

```
19.0e.1 accepted 13/13. 19.0e.2 candidate: historical resident ages, independent
utility detection, one-time conservative facility preparation, clocks unchanged.
Next e.3 introduction campaign and reusable Safe Dialogue Gate; investigate
native opener safe deferral only if narrow supported hook; then 19.1 full
regression. Preserve vines and reserved red square; unknown debris and absent
structures deferred until validated. UI Redesign and long-range Type-to-Talk
remain approved/proposed as previously documented.
```

```
19.0e.2 accepted 10/10. 19.0e.3 candidate: scenario introduction, safe dialogue,
read-only Fitzgerald broadcast and optional tutorial. Next 19.1 full regression
after live validation; keep approved Floating HUD 2.0 Mod Options and contextual
actions, UI redesign Stage 2, record-based long-range native Type-to-Talk,
historical site/age regression, remaining HUB/Legacy Technology and Operation
Second Dawn. New LOS version compatibility must complete before feature roadmap
resumes.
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
```

```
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
```

```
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
Device-independent mission engine: PDA is an adapter/interface, not authority.
Include ordinary SOS, special equipment, Trading Middleman, clearance,
escort/rescue, branching stories, Gus, Morgan Dispatch, Rebuilding Civilization;
include adjacent shared safety/transaction/persistence services for NPC
employment/logistics, without forcing autonomous simulation into player mission
model. Audit all categories first. Shared registry/configuration for future
mission balancing and additions, namespaced IDs, explicit
lifecycle/recipient/destination policies, common verified
objective/handover/one-time reward services, saved mission identity/history and
```

```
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
```

```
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
```

```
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
Offline: 18 unchanged previous regression harnesses (545 assertions), 26 new
native combat/standing assertions (actual native LOS_BulletHit, Relations,
```

```
Standing with mocked game objects), 27 sanitation and flag-retirement
assertions, 11 retained debug assertions from previous combined harness (21
harnesses, 609 assertion executions). The original 19.1.3 pilot harness and logs
remain archived; its mutator expectation intentionally obsolete. 141 runtime Lua
syntax parsed in Lua5.4; static internal requires checked. No game-engine launch
or Kahlua verification. Prior integration passes retained, not repeated live.
Focused retest only. Source: exact supplied native LOS 1.2.5 update archive,
LOS_Die, LOS_Bodies, LOS_BulletHit, LOS_Relations, LOS_Standing, LOS_Factions,
LOS_Corpses;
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
```

```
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
```

```
new-character reputation reset, and resident protection. Live 19.1.5.2
sanitation retest: 2/4 (automatic ordinary NPC body removal failed in office and
traders; player bodies protected; exterior protection corrected by user as
passed). console(20261201-222224).zip: 13778,6686,1 rejected by
native_player_or_companion_death_location; 13773,6685,1 rejected by
unknown_native_body_tag:FancyHands,LOS_PlayerSeen,lospdaCompatGranted. Do not
expand allowlist or retry automatic deletion. User approved deferral and asked
to remove automatic code only, no clean-house refactor, no additional gameplay
retest required by user.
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
NEXT: Internal Mission Framework (LMF), incremental
```

```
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
```

```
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
```

```
offer/accept/decline/briefing/approach/encounter/objective/rescue/escort/
arrival/handover/completion/failure/expiry/follow-up events, multi-character
sequences, localization keys, validated placeholders from actual mission
records, persistent selected variants and narrative history. LMF.2c Campaign &
Branching Configuration: chapter prerequisites, alternate routes, dialogue
choices with verified effects, conditional content. LMF.2d Existing Content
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
LMF.1b.1 ACCEPTED — 2026-12-02 (fresh-save development baseline). User reported
TEST B–G PASS (6/6 executed), TEST A existing-save migration SKIPPED due to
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
LMF.1b.2 — SETTLEMENT & INFRASTRUCTURE LIFECYCLE / PRIVATE TEST CANDIDATE
Baseline: accepted LMF.1b.1 fresh-save tests, older-save migration deferred. New
shared LOSPDA_SettlementLifecycle.lua binds stable settlement owner kind/ID on
Dispatch records and canonical infrastructure story; legacy ledgers stay in
place (player Dispatch ledger, world infrastructure ledger). No new duplicated
contract or story database. Dispatch Accept/Abandon/TurnIn and active
progress/tick checks refuse conflicting owner metadata; legacy records lazily
bind on use, completed history untouched. Existing Morgan office registry
authorizes physical endpoint: missing body/record or pending post waits;
invalid/dead/hostile saved record rejected without cancelling mission; same
floor, 3.2 tile distance, upstairs desk and security remain mandatory. No new
remote handover or replacement NPC. Native clearance, vehicle, bounty objectives
and existing rewards retained. Inconsistent active records with recorded money
or XP attempt cannot pay again and TurnIn holds them for review. This is not
crash-atomic transaction recovery.
```

```
Facilities resolve via exact saved role, coordinates, marker, geometry and
suitability; distinguish unloaded and confirmed missing; duplicate same-tile
```

```
markers rejected, including same-location re-registration. Power/material
inspection and existing water inspection use same resolver; ambiguous water
reserve is unknown and cannot count as verified clean water. Dispatch
infrastructure cargo preflight requires a valid registered endpoint before
removing goods; unloaded, missing/ambiguous or unregistered storage waits,
preserves active state and already handed amounts. Native capacity, item
eligibility, fluid purity, transaction review and partial-delivery checks remain
authoritative. If full delivery already verified, don't require the facility
again solely to pay. Existing world infrastructure milestone flags, stage
receipts, native operation schedules and maintenance eligibility preserved; no
utility outage reset. Existing historical migration logic unchanged. No new
events, periodic scans, facilities, balancing or UI redesign. No native source
modifications. No live PZ/Kahlua or Java test here.
Remaining: LMF.1b.3 logistics and residential registration foundation (Player
Requests, premium procurement, Group Courier, physical dispatch, employment
audit; no new houses without verified coordinates). LMF.2 registry and
narrative; LMF.3 transactional recovery; LMF.4 presentation-independent actions;
LMF.5 full integration regression.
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
updates every 90 ticks; pressure gates new admissions, not established field
```

```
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

