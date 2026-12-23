# IRC:37 Pavement Design Game

A browser game that teaches civil engineering students two ideas behind flexible pavement design under IRC:37: how much damage each axle does to a road, and how traffic is shared across its lanes.

Built with Unity 6 and exported to WebGL. Accounts and progress use Supabase.

## What you learn

### Checkpoint 1: Vehicle Damage Factor (VDF)

Rotate a 3D vehicle, identify each axle, work out its VDF and add them up to get the total for the vehicle.

| Axle type | Tyres | VDF |
|---|---|---|
| Single axle, single tyre | 2 | (W / 65)⁴ |
| Single axle, dual tyre | 4 | (W / 80)⁴ |
| Tandem axle | 8 | (W / 148)⁴ |
| Tridem axle | 12 | (W / 224)⁴ |

W is the axle group load in kN. Because of the fourth power, a small increase in load causes much more damage: doubling the load gives 16 times the VDF.

### Checkpoint 2: Lateral Distribution Factor (LDF)

Play as a highway engineer. For each road, enter the commercial traffic volume (CVPD), choose the LDF percentage and calculate the design traffic. There are seven road types:

1. Single-lane road
2. Four-lane single carriageway
3. Dual carriageway, 2 lanes each way
4. Dual carriageway, 3 lanes each way
5. Dual carriageway, 4 lanes each way
6. Intermediate-lane road
7. Two-lane two-way road

After each checkpoint, a review shows which answers were right and what to revise.

## Tech stack

| Part | Technology |
|---|---|
| Game | Unity 6 (6000.5), C# |
| Rendering | Universal Render Pipeline |
| Interface | Unity UI Toolkit |
| Accounts and data | Supabase: sign-in, student profiles, attempts, progress and level leaderboards |
| Hosting config | Vercel (`vercel.json`) |

## Run it locally

The build has to be served over HTTP. Opening `index.html` directly will not work.

```bash
git clone https://github.com/Parth2632/gamified-civil-engineering-game1.git
cd gamified-civil-engineering-game1
python -m http.server 8000
```

Then open http://localhost:8000. The build is about 80 MB, so the first load takes a moment. You need an account to play.

## What is in this repository

This repository holds the compiled WebGL build, not the Unity project source.

```text
index.html       # Page that loads the game
Build/           # Compiled game (data, WebAssembly, loader)
TemplateData/    # Loading screen styles and icons
vercel.json      # Serves the .wasm file with the right content type
```
