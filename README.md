# Police Thief Chase — 3D Pursuit

A realistic 3D police and thief car chase game built with Three.js, in a large open-world night city.

You play the thief in a red getaway car. Grab 8 glowing cash bags scattered across the city while AI police cars with flashing red/blue light bars, wailing sirens and rubber-band pursuit try to ram and box you in.

- Fill the BUSTED meter by getting pinned and it's over
- Collect all the cash and reach the green hideout in the SW corner to escape
- **Safe house** in the NE suburbs: drive into the garage with no cop right behind you, the door closes, wanted stars clear, health restores (+750) and the heat ends
- Open world, ~2.6× wider than v1: downtown towers around City Bank, midtown commercial ring with neon, a two-lane ring highway, residential suburbs, and a park with a pond
- Realistic streets: cycling traffic lights, crosswalks, wet-looking asphalt with puddles, street lamps, parked cars, trees, bins
- 3 difficulty levels, nitro boost, handbrake drifting, car health
- 5-star wanted system — backup units join as heat rises
- Near-miss bonuses, live minimap, speedometer
- Synthesized engine / siren / crash audio (no audio files needed)
- Desktop: WASD / arrow keys. Phone: touch steering, BOOST, brake and gas

## Cars — procedural fleet (MengTo model-procedural-3d-cars)

The player and police cars are now built procedurally from code, measured in metres (+Y up, +Z toward the nose), on one shared fleet definition: a lofted body from measured stations, glazing in a surround, recessed lamps with housings and lenses, brake discs and calipers, wheel arches, and one steering value driving the car, wheels and steering.

- Player: RX-7-style sports car, signal red, 4.6 m long, wheelbase 2.70 m, full-width front light bar, rear wing
- Police: black body with white doors, flashing red/blue roof light bar, front push bar, 4.4 m long, wheelbase 2.65 m
- Parked / traffic cars use the low-detail level of the same fleet

Fallbacks, in order: procedural build → CC0 GLB from 3DAssets.dev (player https://cdn.3dassets.dev/assets/32495/v1/model.glb, police https://cdn.3dassets.dev/assets/32487/v1/model.glb) → the original box-built cars. Local GLB copies are in `assets/` for reference; the live game loads them from the CDN above only if the procedural build fails.

## Characters (MengTo image-to-3d-character)

Outfits taken from a Kelphy Shop fashion photo Shem chose (man = thief, woman = police officer — see the note in `index.html`; swap if that is wrong). No Kelphy branding is used in the game, and the photo models are not the game characters.

- Thief: grey cargo utility vest over a cream tee, grey cargo shorts, white socks, chunky white sneakers, dark sunglasses, silver chain. A-pose reference sheet: `characters/` (thief-apose-sheet)
- Police officer: olive-green cropped hoodie, olive-green shorts, white chunky sneakers, dark sunglasses, silver chain, long dark hair. A-pose sheet: `characters/` (police-apose-sheet)

Both are procedural low-poly rigs built in code, with a verified idle (breathing chest, slow head scan, arms swaying, feet planted with a contact shadow). The thief stands on the start screen, walks to his car when you start, and celebrates at the hideout on a win; the officer stands by her police car on the start screen and steps in on a bust. No Tripo account exists for this project, so there is no Tripo master / GLB export yet — that step would need Shem to supply a Tripo account.

## Modes

- Open world (default): collect 8 cash bags, reach the SW hideout
- Endless Highway: the road loops forever — recycling road sections, 3 parallax layers, fog; same cops, same 8 bags
- Garage Drift: Tokyo-style parking garage, 2 laps, spiral ramp, scored on sliding; Space / DRIFT = handbrake, tyres burn per set

## World (MengTo build-retrofuturistic-3d-worlds)

Night city upgraded with the reference loop: wetter asphalt (wheel tracks and drain channels), facades with parapets, window reveals and ground-floor shopfronts with lit interiors, shopfront kiosks with goods inside, and fixed real lights on real fixtures (City Bank, spawn plaza) on top of the roaming street-lamp lights.

## Play

Open `index.html` in a browser, or play it hosted — no build step, no server needed. Three.js is inlined in the single file.

Live: https://police-thief-chase.vercel.app/

## Controls

- **W / Up** — gas, **S / Down** — brake / reverse
- **A / D / Left / Right** — steer
- **Shift** — nitro boost, **Space** — handbrake drift
- **C** — camera, **M** — mute, **R** — restart, **P / Esc** — pause
