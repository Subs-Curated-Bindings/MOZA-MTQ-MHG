# MOZA MTQ + MHG: SC 5.0 update (proposal, not released)

Branch `feat/5.0-moza`, 2026-12-24. One commit per change, so each can be dropped on
its own. The edit lists beside this file are what `Bindings-Tools/dev/edit-layout-binds.py`
applied to the layout. The Joystick Gremlin profile is unchanged. The rules behind each
placement are in the sc-curated-bindings skill, `references/placement-logic.md`.

Charts: `E:\06. Dev Projects\.recycle\2026-12-24\moza-5.0\` (A = live 4.8.1, B = this branch).

## Required (5.0 broke it)

| Commit | Control | Change | Why |
|---|---|---|---|
| `96f234f` | T-A1, T-A2, T-A3 | Doors, door locks and port locks rebound in `seat_general` | 5.0 moved all three actions out of `spaceship_general` / `vehicle_general`. In the old maps they would do nothing. **Evidence:** the 5.0 LIVE game binds. |

## Additions (veto any)

| Commit | Control | Added | Why |
|---|---|---|---|
| `93dfb3a` | T-MODE mining detent, hold | Set Refuel Mode | Mining and salvage mode-set already live on that detent; refuel is the third operator mode of the same kind. **Evidence:** NXT puts refuel beside them (`69cd50c`). |
| `d96997b` | R-TGT press-in [M] | Pin Selected; Unpin Selected (hold) | [M] carries the second-tier targeting actions on R-TGT already. **Evidence:** NXT has them on the same press-in [M] of its targeting hat. |
| `9d1d741` | Main trigger stage 1 | Fire Focused Salvage Beam | Stage 1 is "primary fire for whatever the seat does". **Evidence:** NXT, GF and SOL-R bind it there. The chart lists it under "+3 more". |
| `a22e69e` | R-DATA [M] all four ways | MFD movement up/right/down/left (long press) | **Evidence:** NXT, VMAX and SOL-R bind MFD movement. **Guess:** the hat choice. R-DATA's [M] layer was free. |
| `b4d5651` | T-E2 left/right | Handheld tractor beam distance | T-E2 already carries the ship's tractor distance; the ship and handheld versions of one action share a control on every pack. **Evidence:** that rule, plus NXT, GF and SOL-R bind it. (The commit message calls the placement a guess; it isn't.) |

## Already on `main`, not yet on the public chart

- T-HDG-4: docking is now Docking Request (`dca52d1`, for 4.9). The live chart still shows Invoke Docking and Toggle Docking Mode.

## Considered, not added

- **Freelook (hold):** NXT, GF and SOL-R put it on the camera hat press. MOZA's R-POV press is the hardware analog toggle (that's your mouse free-look), so I left it.
- **Mining / salvage mode toggles:** four packs bind them. MOZA sets modes with the T-MODE dial instead.
- **VTOL / landing-gear toggles:** MOZA uses the T-SW1 / T-SW3 on/off switches.
- **Strafe-trim reset:** dual-stick packs only.

## Questions for Sub

1. Do you want freelook somewhere, or is the MHG analog mode enough?
2. Does turning T-MODE off the mining detent take you out of mining mode? If not, the toggles may be worth adding.
3. R-DATA down now holds 8 rows, so the chart hides 2 behind "+2 more". Do you want me to raise that box to 8 rows (a layout setting the public chart shares) or move MFD movement?
4. Missile mode (R-LNCH) is now a **tap** action in 5.0. A long press may not register. Worth checking in game.
5. Eight slots carry two tap actions on one button (e.g. R-BB-6 Emergency Exit + MFD IFCS select, R-REV Repair All + Bomb Impact). They are the same in 4.10.3, so 5.0 didn't cause them. Do any misbehave in game?

## Not done yet (at release)

- SC FFB (agreed with the SC FFB session 2026-12-24): link it, don't bundle it. The zip gets an `SC FFB - Force Feedback for the AB6.url` shortcut to its latest release. The README gets a Force feedback section: SC FFB's "What you need" text, "start MOZA Cockpit before SC FFB", and "pick the Curated Bindings MOZA layout under Flight inputs" (the exact button label, SC-FFB `045486e`; the fire buttons still go through SC FFB's "Press your trigger"). SC FFB's 5.0 release goes out first or the same day. Sub's tuned strengths are already the app defaults, so there is no settings file.
- Rebadge 481 to 5.0 and the JG release badge; zip; GitHub release.
- The site's Binding Database still holds 4.10.3. Labels still resolve, but the 5.0 seed is a separate patch-day job.
- NXT, GF, SOL-R and VMAX also bind doors, door locks and port locks in the old maps. They need the same fix.
