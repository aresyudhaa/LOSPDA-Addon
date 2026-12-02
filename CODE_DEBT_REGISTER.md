```
LOSPDA CODE DEBT REGISTER — 2026-12-02
```

```
52 tracking entries from approved consolidated roadmap; not 52 confirmed bugs.
Prior source audit: LMF_1_Audit/LMF_1_MISSION_AUDIT.md; recent observations and
prior limitations in KNOWN_ISSUES.txt. Priorities are planning decisions.
LMF.1b.3 remains candidate; no item fully closed solely on mocked tests. Native
source mods untouched. Keep IDs stable, append evidence/status on closure.
Format: ID | issue | priority | target/status.
```

- `CD-01 | Separate legacy mission ledgers and handlers | High | LMF.2–4 CD-02 | Potential duplicate mission instance IDs; investigation, not confirmed | High | LMF.2a CD-03 | Offers coupled to deletable PDA mail | High | LMF.2/4 CD-04 | Offer creation coupled to successful mail creation | High | LMF.2 CD-05 | Hardcoded narrative inside execution functions | Medium | LMF.2b CD-06 | Separate Gus and generic trader story engines | Medium | LMF.2c–d CD-07 | Scattered mission requirements/rewards | Medium | LMF.2a CD-08 | Legacy Dispatch IDs depend on definition indexes | High | LMF.2a CD-09 | Separate SOS/story policies not fully implemented | High | LMF.2 CD-10 | Read-only mission views mutate saved state | Medium | LMF.4 CD-11 | Named shared-campaign issuer death can close missions | Medium | LMF.2–3 CD-12 | Household dissolution/merge successor ownership | Medium | Future lifecycle policy CD-13 | Native supply-request credit through LOS trade | High | LMF.3a CD-14 | Overlapping native/PDA objective credit arbitration | High | LMF.3 CD-15 | Ordinary handover consumes item before native acceptance | High | LMF.3 CD-16 | Partial item/fluid/vehicle transfer recovery | High | LMF.3 CD-17 | Duplicated reward logic | High | LMF.3` 

- `CD-18 | Money/XP/relationships separate failure windows | High | LMF.3 CD-19 | Unified typed transaction receipts | High | LMF.3 CD-20 | Uncertain payment recovery | High | LMF.3 CD-21 | Asynchronous native trade attribution | High | LMF.3 CD-22 | Physical mission banking dependency | Medium | LMF.3–4 CD-23 | Inconsistent payment channel/descriptions; audit actual money vs direct bank | Medium | LMF.3` 

- `CD-24 | Recruitment not crash-atomic | High | LMF.3 CD-25 | Independent Personal Rapport score | Medium | LMF / relationship redesign CD-26 | Independent Morgan reputation | Medium | LMF / relationship redesign CD-27 | Old requirements tied to scores to retire | High | Dependency migration CD-28 | Player Requests grant independent Rapport | Medium | Reward policy migration` 

- `CD-29 | Multiple tracking projections | Medium | LMF.4 CD-30 | Mission actions spread across UI | Medium | LMF.4 CD-31 | Legacy mission mail may retain old instructions | Medium | Narrative migration` 

- `CD-32 | Inconsistent available/active/history views | Medium | Journal redesign CD-33 | Journal/HUD synchronization | Medium | Presentation 2.0 CD-34 | Employment expiration after deferred batch processing | High | LMF.1b.3 candidate partial fix; verify live; pressure causality unproven CD-35 | Shared logistics ownership/delivery validation | High | LMF.1b.3 candidate partial implementation; full registry/transactions LMF.2–3 CD-36 | Courier and cargo transaction recovery | High | LMF.1b.3 initial safeguards; full LMF.3` 

- `CD-37 | Separate workplace and residential destinations | Medium | LMF.1b.3 metadata foundation; Resident Life` 

```
CD-38 | Accommodation capacity and recruitment reservations | Medium | LMF.1b.3
opt-in internal registry; integrate with campaigns later
CD-39 | Inconsistent native bed availability | Medium | Resident Life
CD-40 | HUB-specific infrastructure assumptions | Medium | Regional Development
CD-41 | Multi-establishment resource isolation | High | Regional Development
CD-42 | Loaded/off-screen resource reconciliation | High | Regional Development
CD-43 | Scheduler profiling/optimization | Medium | Final optimization
CD-44 | Legacy compatibility facades/migrations | Monitor | Preserve until
proven unnecessary
```

```
CD-45 | Unused helpers/duplicated runtime logic | Low | Targeted cleanup only
CD-46 | Missing native doors after randomized buildings | Deferred | Reliable
original map reference required
CD-47 | Reliable prevention of randomized facility stories | Deferred | No
ineffective visited-flag pilot
```

```
CD-48 | Native household ownership edge cases | Monitor | Lifecycle regression
CD-49 | Modded clothing classifier edge cases | Monitor | Later polish
CD-50 | Native hooks across LOS versions | High | Final compatibility
CD-51 | Actual Kahlua/Java behavior unverified offline | High | Live gameplay
CD-52 | Long-term performance not formally benchmarked | Medium | Final
optimization
```

```
External compatibility observations (not automatically our defects): Survivor
PDA formatting exceptions; RVHooks warnings; native getBuilding null; Fancy
Handwork/Melee Kite equip exception; missing vehicle templates, animation
skeleton and vegetation warnings. Monitor; no source changes. Preserve existing
native supply stock accounting unless evidence requires repair. Earlier deleted-
offer save retained for recovery testing. No unsafe retry of uncertain native
transactions.
```

