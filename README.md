# lodsmith

[![lodsmith on OSSDrop](https://ossdrop.com/badge/lodsmith)](https://ossdrop.com/tool/lodsmith)
![License](https://img.shields.io/badge/license-Apache--2.0-blue)
![Blender](https://img.shields.io/badge/Blender-4.2%2B-orange)

Local, recipe-driven **low-poly props** for indie games: 136 recipes and 18 full sets, built inside Blender. You install a Blender add-on, pick `crate`, hit Build, and get named mesh parts with a known triangle budget — no cloud account, no `exec()` of arbitrary `bpy`.

[Download latest lodsmith-\*.zip](https://github.com/saengha/lodsmith/releases/latest) — drag and drop into Blender 4.2+.

## Demo

https://github.com/user-attachments/assets/abafca40-edd1-44c6-9edf-cc3af8e0bce3

![Blender 4.2 with the tavern set built by lodsmith: viewport statistics read 588 triangles, and the outliner lists lodsmith.set.tavern with its ten named parts](docs/viewport-tavern.png)

## Install (Blender 4.2+)

Tested on Blender 4.2.9 LTS.

Download the latest `lodsmith-*.zip` from [Releases](https://github.com/saengha/lodsmith/releases/latest) and drag it into Blender, or install it from the preferences:

1. **Edit → Preferences → Get Extensions** → drop-down in the top right → **Install from Disk** → pick the zip.
2. Enable **Lodsmith**.
3. Open the panel and build:
   - 3D Viewport → sidebar (N) → **Lodsmith**
   - Type a prompt (`tavern`, `smithy`, `anvil`, `campfire`) → **Plan** or **Build prompt**
   - Or pick a single recipe → **Build**
   - **Validate** checks names and triangle count
   - **Export GLB** writes the active parent and its children

You should get a parent like `lodsmith.crate` with named parts (floor, walls, lid) — not a single cube. Builds go in a `lodsmith` collection. Building the same recipe again replaces the previous parent. A set lands under `lodsmith.set.tavern`. **Snap Z to ground** keeps the 3D cursor's XY and plants props at Z=0. **Clear lodsmith** deletes lodsmith objects. Build hides the factory `Cube` so a 0.8m crate is not swallowed by the 2m default mesh.

**Working from a clone.** **Install from Disk** only takes a `.zip`, so a cloned repository folder cannot be installed as-is. Either build the package yourself:

```bash
blender --command extension build --source-dir . --output-dir dist
```

and install `dist/lodsmith-*.zip` with **Install from Disk** — or add the clone as a local repository: **Edit → Preferences → Get Extensions → Repositories** (top right) → **+ → Add Local Repository**, and point it at the folder that *contains* your `lodsmith` clone. Blender treats each subfolder holding a `blender_manifest.toml` as a package, so a clone at `~/dev/lodsmith` needs `~/dev` as the repository.

Shipped recipes: 136 ids — `python -m addon list`. Includes kitchen, smithy, camp, farm, dungeon, furniture, armory, plus harbor (`anchor`, `buoy`, `oar`), bard (`lute`, `drum`, `flute`), garden (`flower_pot`, `beehive`, `mushroom`), and more weapons/tools (`bow`, `spear`, `shovel`).

Shipped sets: `tavern`, `warehouse`, `yard`, `camp`, `market`, `entrance`, `crate_stack`, `wellside`, `facade`, `smithy`, `inn`, `kitchen`, `dungeon`, `armory`, `farm`, `harbor`, `bard`, `garden`.

## Why this exists

**Most 3D asset workflows are heavy before you even open the file.** The usual path: visit a marketplace → create an account → search through listings → read the license → download a zip → import and re-optimize until the mesh fits your poly budget. What you get at the end is one fused, unnamed mesh built for someone else's use case, which you then have to cut down to size yourself.

Indie games shipping to mobile, WebGL, or VR need the opposite: **props that are light by construction, not lightened afterward.** lodsmith skips the marketplace step entirely.

| Typical asset workflow | lodsmith |
| --- | --- |
| Visit a marketplace site | Open the Blender sidebar |
| Create an account | — |
| Search/browse for the right asset | Type a prompt (`tavern`, `anvil`) |
| Read the license | Apache-2.0, always, no exceptions |
| Download a zip | — |
| Import, then retopo/optimize to hit your budget | Built to `target_tris` from the start, named parts, ready to export |

Most Blender + AI tools take one of two other roads instead: let an agent run arbitrary Python in your scene, or hand you a fused mesh from a hosted generator (Rodin, Tripo, Hunyuan) — a new, unnamed mesh every prompt. Indie pipelines need the opposite of both: **separate parts, predictable poly counts, GLB you can drop in a game.**

lodsmith starts as JSON recipes plus Blender operators. A local LLM planner can come later; today `lodsmith plan` is a keyword matcher that never leaves the machine. It is not a wrapper around those cloud mesh APIs.

## CLI (no Blender)

From the repo root:

```bash
python -m addon new recipe stool_tall --name "Tall stool"
python -m addon new set dock crate barrel pallet
python -m addon list
python -m addon sets
python -m addon validate
python -m addon compile crate
python -m addon compose tavern
python -m addon plan "wooden keg for a tavern"  # keyword-matched against recipe metadata (budget & rules)
python -m addon plan "선술집"
python -m addon plan "모루"
python -m addon plan "blacksmith anvil"
```

`validate` is what CI runs. `compile` prints the scene graph JSON the Build operator consumes. `plan` ranks shipped recipes **and sets**; it does not call a model. Korean aliases (`선술집`, `모루`, `모닥불`, `의자`, `상자`) are built in and map onto the same catalog. `72 tris` ranks the shipped crate — that is its triangle budget.

## Contribute / Add a recipe

The useful indie vocabulary is small (tavern, warehouse, camp, smithy, inn, dungeon, farm, harbor) and the catalog is **136 recipes / 18 sets**. A merged `id` is a public name. Build already creates `lodsmith.crate` with `crate.lid` (72 tris), plus names like `anvil.horn`, `bed.pillow`, `bellows.nozzle`, `wardrobe.door_l`. Agents type those same ids. Each asset ID is shared by humans and AI agents alike, so we keep names canonical and avoid near-duplicates. Kenney ships meshes you consume. Hosted generators ship a new unnamed mesh each prompt. Here you ship a **rebuildable recipe** — named cube parts, meters, `target_tris`. Don't exec bpy.

A first PR is one JSON file, and you do not need Python:

```bash
python -m addon new recipe stool_tall --name "Tall stool"
```

Edit the JSON (`id` = filename, `target_tris` = `12 ×` part count), run `python -m addon validate` and `python -m pytest`, add a [CREDITS.md](CREDITS.md) line, open a PR, tag **@saengha**. You do not need to edit Python, planner synonyms, or the README shipped list.

Near-duplicate crates and 1 cm-taller stools will be closed. Offensive or troll ids are closed by maintainers; CI also rejects reserved slugs. Credit is git plus [CREDITS.md](CREDITS.md). `plan` already accepts Korean (`선술집`, `모루`, `모닥불`, `의자`, `상자`); aliases for a new id are optional maintainer follow-up.

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Free vs later (hosted)

| Layer | Status | What it is |
| --- | --- | --- |
| Recipes, sets, add-on, local build, GLB export, CLI | **Free, forever** | This repo. Apache-2.0. |
| Local LLM planner | Planned, OSS | Keyword `plan` / **Build prompt** is the stand-in. Still on-device. |
| Team recipe library, poly/naming gates, generation history | Later, hosted | Team ops. Individuals must still ship a game on OSS alone. |

Recipes will not be paywalled. The add-on will not require a login to Build.

Built by [@saengha](https://github.com/saengha) · Contact: saengha0212@gmail.com

Bug reports or recipe requests: open an [Issue](https://github.com/saengha/lodsmith/issues)

## License

Apache License 2.0. See [LICENSE](LICENSE).
