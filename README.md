# Periscope Depth

Version 3.0 (shown as **v3.0** next to the title in the game). See the version history at the bottom.

A WW2 submarine stealth game, played through the periscope. North Atlantic, 1942: you command an Allied submarine on a campaign against the German surface fleet. Hunt warships, raid harbours and rescue downed airmen without being found.

## Play
Open `index.html` in any browser, on a computer or a phone (on-screen buttons included). The game is that one file; the crew's recorded voice lines live in `voice/voices.js` next to it.

## New here?
Pick **Training** on the title screen: a short guided attack that teaches aiming, firing, diving, the hydrophones and surfacing.

## Campaign
Ten hand-built missions (including **Arctic Gate** with 3D drifting icebergs), then endless generated ones, tracked on a map of the North Atlantic:

| Mission type | Goal |
|---|---|
| Convoy attack | Sink the cruisers and tankers before they steam out of range |
| Arctic Convoy | Navigate drifting 3D icebergs (cover & collision hazards) in northern waters |
| Capital ship | Sink a battleship that takes five hits, behind a strong destroyer screen |
| Harbour raid | Slip past mines and coastal searchlight batteries, bottom on the seabed if hunted, and sink ships at anchor |
| Rescue | Reach a life raft and pick up four airmen before German patrol boats do |
| Submarine duel | Hunt a U-boat that is hunting you, and dodge or decoy its torpedoes |

Some convoys sail near **neutral merchant ships** flying their colours — and occasional disguised German **Q-ship raiders** that drop cover and open gunfire if shelled or approached surfaced.

Each mission has day or night, its own weather (clear, fog, rain or heavy seas), and a dynamic **thermocline depth** (42–58 m).

## How to attack
- **Find them.** Marks around the periscope rim, binaural L/R hydrophones, allied wolfpack radio intercepts, and orange lines on the plotting table point to ships you can *hear*.
- **Plot a solution.** Keep a ship in view and the crew works out a firing solution (or dial target Speed, AoB and Fan spread yourself in **Captain (TDC)** mode). Toggle the **Stadimeter rangefinder (`F`)** for optical split-horizon range calibration.
- **Fire.** Choose **1× / 2× / 3× fan salvos (`E`)**, **Steam vs Electric (`X`)**, and **Contact vs Magnetic keel detonators (`B`)** (+45% damage on large hulls, slight dud risk in rough seas).
- **Listen.** The hydrophone station (`H`) gives 3D stereo binaural panning around a dial and identifies ships, decoys and incoming torpedoes.
- **Surface.** On the surface the diesels recharge your battery and air, and the deck gun (`G`) can finish off ships. You are loud and easy to see, so do it at night.

## Stealth
The **Detection** meter shows how close the enemy is to finding you.
- A raised periscope is spotted faster the longer it stays up, the closer the enemy is, and the faster you move.
- **Thermal layers & seabed bottoming:** dive below the mission's thermocline (`C`) to cut active ASDIC ping chance by ~70%; in harbours, settle quietly on the seabed at Stop to vanish from active sonar.
- **Acoustic decoys (`K`):** eject Pillenwerfer bubble screens while submerged to mask your screws and lure hunting escorts and enemy torpedoes away.
- Destroyers hunt in pairs, sweep volumetric **night searchlights**, and fire **parachute star shells**.
- By day, patrol aircraft hunt for periscopes and surfaced boats, bomb them and call in the escorts.
- Finish a mission without ever being detected for a **+50% ghost bonus**.

## Your crew
Five named crewmen gain experience every mission and get better at their jobs: the First Lieutenant plots solutions faster, the sonar operator hears farther, the torpedo gunner's mate reloads faster, the lookout sees farther and spots aircraft sooner, and the engineer repairs faster and stretches the battery. Depth charges can injure them (someone less skilled covers the station while they recover) or kill them, and a green replacement joins.

## Time and weather
The clock runs during a mission (one second of play is one minute aboard). Afternoon attacks can run into sunset and night; night attacks into dawn. Weather can change mid-mission: fog rolls in, rain squalls pass, seas build.

## After each mission
A captain's patrol report lists everything that happened with times, plus archival **1942 Admiralty stamped sepia periscope photographs** with one-click **Save PNG** download buttons. Eighteen achievements track special feats, from Night Owl to Clean Sweep.

## Views and controls
- **Interactive control room (`R`):** clickable brass gauges (Depth with thermocline/seabed marks, Speed telegraph), glowing TDC console, Pillenwerfer decoy ejector, animated leaking hull rivets under depth charges/flooding, and reactive crew stations.
- **Game controller:** Xbox, PlayStation and other standard controllers work. Left stick turns the periscope, right stick steers, A fires, B raises or lowers the periscope.
- **Phones:** vibration on depth charges and hits (Android), and a sideways layout with the buttons in a column beside the periscope.

## Between missions
Earn command points and spend them on refits: silent motors, a slim periscope, faster torpedo loading, extra torpedoes, a reinforced hull and better batteries. Earn nine decorations and promotion from Lieutenant to Commodore; the service record shows your medals, mission log and campaign map. Your career saves automatically in the browser, so you can close the game and continue later.

## Settings
Four difficulties (Easy, Normal, Veteran, **Captain (TDC)**), background music and spoken crew callouts. Turn music and voices on or off from the pause menu.

| Key | Action |
|---|---|
| ← → (Shift = faster), or drag | Turn periscope |
| Z / mouse wheel | Zoom 1.5× / 6× (with lens breathing focus) |
| F | Split-image optical stadimeter rangefinder |
| Q | Raise / lower periscope |
| Space | Fire torpedo / fan salvo |
| E | Cycle 1× / 2× / 3× fan salvo |
| B | Switch Contact / Magnetic keel detonator |
| X | Switch steam / electric torpedoes |
| A / D | Steer the boat |
| W / S | Speed up / slow down |
| C | Dive below thermal layer / harbour seabed / rise |
| K | Eject Pillenwerfer acoustic decoy |
| V | Surface / dive |
| G | Deck gun (when surfaced) |
| H | Binaural hydrophone station |
| R | Interactive control room view |
| N · [ ] · − = | Toggle & dial manual TDC (AoB / Speed) |
| T | Time compression (1× 2× 4× 8×) |
| M | Enlarge plotting table |
| P / Esc | Pause and settings |

## Crew voices
The crew's lines are pre-recorded audio clips made with [Piper](https://github.com/rhasspy/piper), an open-source neural voice engine (MIT licence), so they sound the same on every device. They play through a ship's-intercom filter. Bearings are read digit by digit.

| Crewman | Voice | Source and licence |
|---|---|---|
| Officer of the watch | VCTK speaker p226 | [VCTK corpus](https://datashare.ed.ac.uk/handle/10283/3443), CSTR, University of Edinburgh, CC BY 4.0 |
| Sonar operator | Northern English male | [OpenSLR 83](http://www.openslr.org/83/), CC BY-SA 4.0 |
| Lookout | VCTK speaker p279 | VCTK corpus, CC BY 4.0 |

## Version history
- **3.0** — Major photorealism & submarine-sim expansion: procedural **true 3D WebGL warships** (`GL3D`) with depth buffering, flared clipper bows, Baltic camo, rotating 3D gun turrets tracking your submarine, and live wave-displaced 3D water reflections; **sinking midships break-up physics** with jackknifing bow/stern halves, boiler steam vents, iridescent oil slicks and floating debris; **physical periscope optics** (split-image stadimeter rangefinder `F`, zoom lens breathing/defocus, WebGL water-spray droplet refraction); **dynamic volumetric night searchlights** (escorts & coastal harbour batteries) and **star-shell parachutes**; **interactive Control Room (`R`)** with clickable gauges, TDC console, decoy lever and pressurized leaking rivets; **Captain's manual TDC mode**, `1×/2×/3×` **torpedo fan salvos (`E`)** and **magnetic keel detonators (`B`)**; **Pillenwerfer acoustic decoys (`K`)**; **per-mission thermal layers & harbour seabed bottoming**; **Arctic Convoy** mission with 3D WebGL icebergs, **disguised Q-ship raiders**, and **allied wolfpack radio intercepts**; **3D binaural stereo hydrophone audio**, deep-pressure hull creaks, bilge drips & underwater depth-charge shockwave precursors; and **archival 1942 Admiralty stamped PNG photo export** in the Patrol Report.
- **2.7** — Next-level photorealism: 3D parallax trochoidal North Atlantic ocean swells with capillary micro-facets, 6-octave Beer-Lambert/Henyey-Greenstein volumetric clouds and crepuscular sunbeams, procedural weathered-steel naval textures, live wave-occluded ship waterlines, true wave-displaced offscreen water reflections, naval deck fittings (lifeboats, railings, anchor hawsepipes, fluttering ensigns, bridge window glints, cast shadows), water-surface blast shockwave rings, sun prism lens-ghosting, draining lens water meniscus, and knurled brass eyepiece hardware.
- **2.6** — Photorealistic rendering overhaul: real-time WebGL North Atlantic ocean with multi-octave swells, Fresnel sky reflections, subsurface scattering, sun/moon glitter and whitecaps; volumetric self-shadowed cloud decks; 3D-shaded warships with waterline reflections, anti-fouling boot-topping, Baltic/Atlantic camouflage, weathering and frothy wakes; refractive water droplets, coated-glass optics, and machined brass control-room gauges.
- **2.5** — Fix: buying refit upgrades no longer jumps the end-of-mission screen to the bottom.
- **2.4** — Controls regrouped into the boat's stations (Periscope, Torpedo firing, Helm & engines, Diving, Sonar & nav), each with a brass nameplate, plain-English labels with captions, indicator lamps, an engine-telegraph readout and hover tooltips.
- **2.3** — Named crew with experience and injuries; time of day passes and weather changes during missions; captain's patrol report with periscope photographs; 18 achievements; control room view; game controller support; phone vibration; sideways phone layout.
- **2.2** — Recorded crew voices: every line is a pre-generated audio clip played over the intercom, with three distinct crewmen. "Test crew voices" button in the sound settings.
- **2.1** — More natural male crew voices with a voice picker; realistic shellfire (whistle, splash, delayed gun report); explosions as ships sink, bigger for bigger ships; on phones, pop-up messages show one at a time in a small strip at the top.
- **2** — Torpedo types, battery and air, aircraft, hydrophone station, deck gun, U-boat duel, system damage, neutral ships, training mission, campaign map, medals and ranks.
- **1** — Campaign, refits, weather, smarter destroyers, music and crew callouts, realistic effects, sinking close-up.
