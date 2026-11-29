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

## Cars

Real 3D models, free CC0 from 3DAssets.dev, loaded with GLTFLoader (with the original box-built cars as an automatic fallback if a model can't load):

- Player: mid-engine sports car — https://cdn.3dassets.dev/assets/32495/v1/model.glb
- Police: city car repainted black-and-white with a flashing roof light bar — https://cdn.3dassets.dev/assets/32487/v1/model.glb

Local copies are in `assets/` for reference; the live game loads them from the CDN above.

## Play

Open `index.html` in a browser, or play it hosted — no build step, no server needed. Three.js is inlined in the single file.

Live: https://police-thief-chase.vercel.app/

## Controls

- **W / Up** — gas, **S / Down** — brake / reverse
- **A / D / Left / Right** — steer
- **Shift** — nitro boost, **Space** — handbrake drift
- **C** — camera, **M** — mute, **R** — restart, **P / Esc** — pause
