# Forever Z Build Log

This file preserves the chronological history. The website shows the current plan; this log shows how we got there.


## 2026-11-04 — Brakes and filters complete; weekend plan

- Front and rear Z1 Ceramic Street pads installed October 31 and bedded in; brakes now reported feeling good.
- Z1 drop-in engine air filters and OEM cabin filter confirmed installed. Exact filter installation date and mileage not recorded.
- Planned for November 7–8: six Denso VQ37VHR spark plugs and Z1 hood struts. These remain pending, not completed.

## 2026-09-29 — ANCEL confirms both-bank catalyst codes + Phase 0 repair order

New evidence:
- standalone ANCEL scanner is now in use,
- exported DTCs confirm **P0420 Bank 1** and **P0430 Bank 2** catalyst-efficiency faults,
- P0420 also appeared on a separate scan,
- owner reports there are **no maintenance papers/receipts in the car** beyond the owner manual.

Plan change:
- six correct spark plugs move to **do now** because the actual 2013 NISMO CARFAX does not document plug replacement,
- inspect plug wells, coil boots/connectors and coils while open; do not shotgun coils,
- save Mode $06/freeze-frame/readiness evidence and check misfire data, fuel trims, intake/exhaust leaks and both-bank sensor behavior,
- after baseline work, clear the DTCs once and run a normal drive cycle,
- if P0420/P0430 return with engine-side checks clean, proceed toward **Fast Intentions resonated HFCs** with fresh gaskets/hardware,
- verify the repair with a rescan, leak check and completed readiness monitors.

Temporary-use rule added:
- steady CEL with smooth running, normal power and normal temperature: gentle short-term use while diagnosing,
- stop/reassess for flashing CEL, active misfire, major power loss, abnormal heat, converter rattle/glow or strong sulfur odor,
- repeated code clearing is not the workaround because it resets readiness and hides useful pattern data.

Site pages updated to show the exact step order and the current catalyst decision gate.

## 2026-09-24 — Ride feedback + phased chassis refresh

New real-world observations:
- highway cruising remains good,
- no steering-wheel vibration noticed at highway speed,
- normal roads can feel semi-jarring / rough,
- some feedback is felt under harder braking.

Plan update:
- condition-based inspection before buying suspension parts,
- cold tire pressure / tire condition first,
- inspect dampers, bump stops, control-arm bushings, ball joints, tie rods, rear links/bushings, sway hardware, wheel-bearing play and rear diff bushing,
- inspect pads, rotors, caliper hardware and hoses; measure rotor runout / thickness variation if the feedback points there,
- do not assume shocks/bushings/bearings have failed because of 144k mileage,
- subframe collars remain optional chassis stiffening rather than maintenance,
- temporary stock-style dampers are acceptable only if current dampers are actually worn and the full air build is still far away.

Final air direction refined:
- Air Lift 76010 front + 76510 divorced rear,
- ALP4 management with optional height sensing,
- measured 2.5–3 gallon stealth tank target,
- compact rubber-isolated compressor setup,
- serviceable sound-deadened false floor,
- eventual corner 10-inch sub frees under-floor/spare-well space for air management.

Site and source docs were updated together so the live tracker and repo plan stay aligned.

## 2026-09-23 — Ownership phase + front-first audio plan

The Z is home and the project has moved out of acquisition / transport mode.

Real-world update:
- 150+ miles driven after delivery.
- Car drives and sounds great mechanically.
- Oil temperature observed around 220°F while driving.
- Front speakers sound shot / weak.
- Factory Bose sub still sounds decent.

Audio decisions:
- Kenwood Excelon DMX809S + required radio/install/interface parts are ordered.
- Front-stage target is now KICKER KSS650 / 51KSS6504 components.
- Front-stage amp target is KICKER KEY200.4.
- Keep the Bose sub for now and judge it only after the front stage is fixed and tuned.
- If bass later becomes the weak link, preferred upgrade is Wicked C.A.S. 370Z Corner 1×10 + KICKER CompRT 10 / 48CWRT104 + dedicated ~400–500 W RMS @ 2Ω mono amp.
- Old JL C2 / JD400/4 and dual-8 direction is retired.

Site / repo changes:
- Homepage moved from transport status to delivered / 144k baseline.
- Current-state, roadmap, parts, decisions and audio documents updated to match the owned car.
- Parts shelf now reflects ordered / next / future audio stages.

## 2026-09-07 — Red Georgia car becomes finalist B

Added VIN `JN1AZ44EX9M410384` from Global Auto Gallery as a second serious finalist.

Current listing/cross-listing facts:
- 87,011 miles
- 6-speed manual
- $15,999 retail + $599 dealer fee
- Cars.com classifies the VIN as Touring
- Global listing explicitly lists limited-slip differential and rear spoiler
- photos appear to show factory 19-inch Sport RAYS
- JD Power seller notes call it a Sport and claim a documented engine/transmission-out refresh about 3,000 miles ago with new clutch, flywheel, gaskets, seals, belt and fluids

That claim is potentially a major advantage, but it must be supported by invoices and a PPI. Red's CARFAX/history is still unknown.

Created `CANDIDATE_COMPARISON.md`. On paper, red now has a slight lead because it is 25,552 miles lower, likely better-equipped, and only roughly $1k–$1.2k more before tax based on current/listed figures.

## 2026-09-07 — CARFAX review integrated

Reviewed the supplied CARFAX report and folded the actual history into Mission Control and the repo.

Major facts now documented:
- 9 previous owners and 25 service-history records
- minor right-rear damage in 2019
- sideswipe collision in 2023
- no total loss, airbag deployment, or odometer rollback indicated by CARFAX
- clutch master + slave replaced in 2017
- cold-air intake installed in 2019
- upper radiator hose replaced in 2021
- major power-steering work, fuel pump replacement, ignition coil(s), and spark plugs in 2024
- water pump + engine timing/front-cover work in Feb 2026
- recent oil/filter + coolant service at 112,498 mi in Aug 2026

Plan changes:
- spark plugs are removed from the immediate baseline replacement list
- recent oil/coolant service should be verified, not blindly repeated
- the Feb 2026 front-cover repair order becomes a top-priority document because CARFAX does not say whether oil-gallery gaskets were replaced
- accident repair quality and rapid 2025–2026 ownership turnover move into the PPI/body-inspection questions
- cold-air intake is now a known existing modification
- warm mechanical oil-pressure testing remains in the baseline

Created `CARFAX_HISTORY.md` as the source-of-truth summary.

## 2026-09-07 — Interactive Mission Control

Rebuilt the GitHub Pages homepage as one interactive project dashboard.

Added:
- candidate known/unknown summary
- end-to-end browser-saved checklist
- stage selector and progress meter
- longevity/bushing priorities
- direct Harbor Freight tool links
- Air Lift / SPC / Z1 / factory-document research links
- wheel/tire, air, geometry, diff, cooling, audio, brake and wrap modules
- browser-saved owned-tool checks
- browser-saved rough budget board
- searchable page content
- local scratchpad
- copyable project snapshot
- print / Save PDF support

The interactive state is browser-local; verified project facts still get committed to the repository.

## 2026-09-07 — Total-plan research gut check

Cross-checked the acquisition, maintenance, cooling, wheel/tire, air-suspension, alignment, bushing, clutch/CSC, brake, differential, audio and wrap plans against current dealer data, Nissan factory information, Air Lift/SPC/Z1 documentation, independent testing, real-world fitment data and community experience.

Main refinements:
- Dealer configuration is consistent with a non-Sport Base car, pending physical verification.
- Warm mechanical oil-pressure testing is elevated in the early-car baseline.
- Spark plugs become baseline service if no 105k-mile replacement can be documented.
- Aging heater-hose plastic connector/bleeder is added to the cooling inspection.
- Exact 57DR wheel specs are validated in real 370Z builds, but tire sizing remains provisional until Air Lift/brake/clearance measurements.
- Brake path is now a decision gate before final wheel ordering.
- Air Lift front/rear installation modification notes are explicitly tracked.
- Spring-bucket-delete true-style rear toe arms remain prohibited with the planned rear Air Lift layout.
- Rear differential bushing remains a high-priority inspection, not an automatic solid-bushing conversion.

Created `PLAN_AUDIT.md` as the research-backed master gut check.

## 2026-09-07 — Master intake checklist + evidence-driven expansion plan

The project now has a full end-to-end workflow from candidate-car research through purchase, as-acquired documentation, first-drive baseline, modification inventory, maintenance gate, measurements, build modules, and ongoing forever-car maintenance.

Added:
- `CHECKLIST.md` — the master acquisition-to-build checklist
- `CURRENT_STATE.md` — what is known, unknown, and what evidence we want next
- `EXPANSION_PLAN.md` — rules for expanding the repo/site only when real information arrives

Key rule: **learn the car before changing the car.** Fitment-critical purchases stay gated until the actual car is acquired, inspected, and measured.

## 2026-09-07 — Current candidate: 2009 Pearl White Base 6MT

The active purchase candidate changed from the earlier 2013/silver direction to the dealer-listed 2009 Nissan 370Z Base at Larry H. Miller Nissan Mesa.

Listing snapshot:
- Pearl White exterior
- Black interior
- 6-speed manual
- Rear-wheel drive
- 112,563 miles
- 3.7L VQ37VHR, 332 hp listed
- Dealer advertised retail price: $14,895
- Dealer documentary fee shown: $549
- Dealer displayed selling price: $15,444 before taxes/title/registration or other applicable charges
- VIN: JN1AZ44E29M409293
- Stock: MNIT9M409293

Status remains **candidate / waiting on sales**, not purchased.

Because this is a 2009, pre-purchase inspection should include verification of the Nissan P3208 electronic steering-column-lock service campaign status in addition to the normal high-mileage mechanical baseline.

Dealer listing:
https://www.lhmnissanmesa.com/used/Nissan/2009-Nissan-370Z-Mesa-dec6cfb8ac185c3035c89e237be65479.htm

## 2026-09-07 — GitHub build journal created

Created `a11ast3r-rob/forever-z-build` as the permanent home for the Z project.

The goal is to keep:
- the current build plan easy to browse,
- dated decisions preserved,
- tool purchases and part changes documented,
- and future installs recorded rather than scattered across chats.

## 2026-09-07 — Garage planning

Started turning the waiting period into garage prep.

Already owned:
- One pair of jack stands
- Pry bar
- Metric impact sockets

Direction:
- Prefer cordless/battery shop tools over pneumatic shop tools.
- Build around one battery ecosystem where practical.
- Prioritize tools useful for maintenance, cooling, suspension, brakes, sound treatment, stereo, air suspension, and fabrication.

## 2026-09-07 — Hidden air-management concept

Leaning toward two smaller hidden reservoirs instead of one large visible tank.

Goals:
- Preserve useful hatch space.
- Integrate air management with the future audio/subwoofer layout.
- Use dual electric compressors.
- Keep compressors ventilated and serviceable.
- Keep tanks, manifold, drains, wiring, and plumbing accessible.
- Treat the two reservoirs as one shared air reserve.

## 2026-09-07 — Air suspension philosophy

The Z should be able to air out when parked without becoming a compromised highway car.

Current principles:
- Establish a repeatable normal drive height.
- Align the car at that drive height.
- Keep sensible tire sidewall and road manners.
- Use a separate lift/clearance preset.
- Correct camber/toe as needed rather than accepting bad tire wear.

## 2026-09-06 — Wheel direction

Current favorite:
- RAYS Gram Lights 57DR
- Gunblue finish
- 18×9.5 +22 front target
- 18×10.5 +12 rear target

Target tire direction:
- Approximately 255/40R18 front
- Approximately 285/35R18 rear
- Real street/highway tire, not extreme stretch

Final fitment will be verified against the actual car before buying.

## 2026-09-06 — Audio direction

The target Z appears to already have an upgraded head unit.

Current plan:
- Assess/keep the head unit if it makes sense.
- Upgrade speakers.
- Custom subwoofer setup.
- Sound deadening where it produces real benefit.
- Coordinate audio packaging with hidden air management from the beginning.


## 2026-09-28 — CEL diagnosis + cheap-maintenance plan + site expansion

Real-car update:
- CEL/catalyst-related code(s) appeared.
- Comers found one side flowing better than the driver side, found no obvious major problem, suggested Sea Foam, and did not clear the light.
- Driver-side converter is a diagnostic suspect, not a confirmed failed part.
- Standalone handheld ANCEL scanner direction chosen so diagnosis does not require a phone app.
- Road behavior remains: good highway cruising, no steering-wheel vibration at speed, rough/semi-jarring normal-road feel, some hard-braking feedback.

Maintenance:
- ~$25 cabin filter.
- ~$50 cumulative engine filters + cabin filter + MAF cleaner only if useful.
- ~$100 cumulative belt by condition + engine/cabin filters.
- next bucket PCV inspection/renewal and plugs if ~120k NISMO interval cannot be proven.
- Nissan 2013 NISMO plug interval verified at 60k miles / 48 months.
- 2013 NISMO brake circuit uses R35 Special II factory-fill fluid.

Audio:
- DMX809S + install parts ordered.
- KICKER 51KSS6504 fronts ordered/inbound.
- NVX NDA11005 selected, not yet marked purchased.
- NVX XKIT46 selected; user plans to get it, shipment not yet treated as confirmed.
- Bose sub stays for now.
- phase-1 treatment: ~36 sq ft butyl + 1/8-inch CCF + roller + Tesa 51608; no MLV yet.

Site:
- added Roadmap, Maintenance, Diagnostics, Audio and Chassis/Air pages,
- updated homepage page-hub/navigation through site-extra.js,
- updated current-state, mechanical, audio, roadmap, parts and decisions docs.
