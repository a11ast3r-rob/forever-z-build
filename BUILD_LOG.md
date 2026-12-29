# Forever Z Build Log

This file preserves the chronological history. The website shows the current plan; this log shows how we got there.


## 2026-12-28 — Rear backup camera installation (in progress)

2013 Nissan 370Z NISMO #0662 — aftermarket rear camera integration with the Kenwood DMX7706S and existing iDatalink Maestro RR.

Today's work / wiring plan:
- The original plan used the blue and black speaker wires to run power and ground to the front. I undid that run and connected the black ground lead at the existing rear chassis ground.
- I’m routing the yellow RCA cable along the driver’s side to the Kenwood rear camera input, away from the passenger-side amplifier power cable.
- I connected the inline fuse holder to the tan wire at the driver’s side rear grommet. The connection is intended to power the camera only in reverse.
- The Maestro RR handles reverse detection. Both ends of the small red RCA trigger lead will stay insulated.

With the camera fuse out, both factory reverse lights worked and the Kenwood switched to a blank blue screen in reverse. The next test showed “No Signal” and the camera LEDs stayed dark. I also heard a hum from the speakers in reverse. The connections looked secure on visual inspection.

After I reseated the fuse and connection, the Kenwood displayed a clear rear image and the camera lights worked as expected. The exact cause of the initial failure is unknown.

I first noticed a hum when I installed the NVX amplifier and left it unresolved. I haven’t confirmed whether it’s the same noise I hear in reverse now. Today’s hum seems to come from the front speakers. It stays at the same level when I adjust the volume, and the Kenwood mutes the music in reverse. I heard the hum in reverse with the camera fuse both installed and removed. It stopped in neutral, even with the camera screen open manually. I repositioned the audio RCA cables in the hatch and the hum persisted.

Remaining checks

- Isolate the hum heard in reverse.
- Check the splice, ground and 2A fuse rating. Camera voltage has not been measured.
- Confirm left and right orientation and repeat the reverse-to-neutral test.
- Secure the cables and reinstall trim.

**Status — In progress.** Front camera remains a separate planned upgrade.

[Camera upgrade log](camera-upgrade.html)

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

## 2026-09-07 — GitHub build journal created

Created the build repository as the permanent home for the Z project.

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
