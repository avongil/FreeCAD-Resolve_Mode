# Resolve_Mode

A FreeCAD addon that finds **broken PartDesign references** (fillet or chamfer edges that no longer exist, pocket up-to faces, sketch attachment faces, and so on) and helps you repair them from one panel.

![Resolve Mode panel](docs/images/panel.png)

- **Detects** every reference FreeCAD has marked missing (`?Edge14`), plus references to elements that no longer exist.
- **Suggests** a replacement by geometric similarity (type, size, position, direction, radius), for example *"Suggested match: Edge13, geometric similarity 89%"*.
- **Preview** shows the feature as it would regenerate with the suggestion, without changing anything. **Before** goes back to the model before that feature and highlights the suggested edge or face there, as when you first picked it.
- **Accept** relinks it as one undo step. **Accept all suggested** fixes every confident match at once.
- **Show candidates** lists the near-ties when no match is clear. **Pick in 3D view** lets you click the replacement yourself.
- **Auto mode** opens the panel after any recompute that breaks something. Turn it off with the checkbox in the panel header or in the preferences.

### In a real model

A VarSet change breaks a fillet's edge reference. The panel opens by itself and suggests the matching edge (97%). **Preview** shows the fillet regenerated with that edge, and **Before** shows the candidate on the model before the fillet. Nothing changes until you accept.

<p align="center">
  <img src="docs/images/real-model-broken.png" width="32%" alt="Bumper trim model with the Resolve Mode panel: one broken reference, suggested match Edge47 at 97% similarity">
  <img src="docs/images/real-model-preview.png" width="32%" alt="Preview on: the fillet drawn in blue as it would regenerate with the suggested edge">
  <img src="docs/images/real-model-before.png" width="32%" alt="Before on: the suggested edge highlighted on the model before the fillet">
</p>

**Demo video** (2 min, narrated, 1080p): https://avongil.github.io/FreeCAD-Resolve_Mode/#demo

How it works, with answers to questions from FreeCAD's topological naming developers: **https://avongil.github.io/FreeCAD-Resolve_Mode/**

## Requirements

FreeCAD 1.1 or newer. Developed and tested on FreeCAD 27.1 dev (weekly 2026.11.04). PartDesign only.

## Install

### With the Addon Manager (recommended)

Resolve_Mode isn't in the official addon list yet, so add it once as a custom repository:

1. **Edit > Preferences > Addon Manager > Custom repositories**: add
   `https://github.com/avongil/FreeCAD-Resolve_Mode` with branch `main`.
2. Open **Tools > Addon Manager**, find **Resolve_Mode**, and click **Install**.
3. Restart FreeCAD.

The Addon Manager also tells you when there's an update.

### By hand

1. Click **Code > Download ZIP** on this page and unzip it.
2. Rename the unzipped folder from `FreeCAD-Resolve_Mode-main` to **`Resolve_Mode`**.
3. Move it into the `Mod` folder of your FreeCAD user folder:

   ```
   <your FreeCAD user folder>/
   └── Mod/
       └── Resolve_Mode/            <- the unzipped folder, renamed
           ├── package.xml
           └── freecad/
               └── Resolve_Mode/
                   ├── init_gui.py
                   └── ...
   ```

4. Restart FreeCAD.

<details>
<summary>Where is my FreeCAD user folder?</summary>

In FreeCAD, open *View > Panels > Python console* and type `App.getUserAppDataDir()`. It prints the path. Usually it is:

- Windows: `%APPDATA%\FreeCAD\vXX-Y` (for example `C:\Users\<you>\AppData\Roaming\FreeCAD\v1-1`)
- Linux: `~/.local/share/FreeCAD/vXX-Y`
- macOS: `~/Library/Application Support/FreeCAD/vXX-Y`

`vXX-Y` is your FreeCAD version. If there's no `Mod` folder yet, create it.

</details>

## Use

- **PartDesign toolbar → Resolve broken references**, or **Tools → Resolve broken references**, opens or closes the panel.
- Click a feature name on a card to select it in the tree.
- A card marked *Waiting on …* depends on a feature that failed to recompute. Fix that feature first, and the card updates.
- **Resolve manually** opens the first broken feature in its normal FreeCAD editor (Attachment Editor for sketches).

### How suggestions work

While your model is healthy, Resolve_Mode stores a small fingerprint (about 100 bytes) of every referenced edge or face. The fingerprints go in a hidden property of the feature that holds the reference, and are saved with the file. When a reference breaks, the fingerprint is compared with the elements that exist now. A match is suggested only when it is at least 80% similar and clearly ahead of the runner-up. Otherwise the candidates are listed for you to choose from.

References that were already broken before the addon first saw the file have no fingerprint. For those you pick the replacement yourself, except sketches, which are matched by the plane they sit on.

## Preferences

**Edit → Preferences → Resolve_Mode**:

- Auto-open the panel
- Remember geometry, needed for suggestions
- Suggestion threshold (default 80%)
- Lead over the runner-up (default 8%)
- Candidate threshold (default 55%)

## Development

```
python -m pytest -q tests                 # scoring logic, no FreeCAD needed
freecadcmd tests/fc_scenario.py           # end-to-end inside FreeCAD
python -m ruff check .
```

## License

LGPL-2.1-or-later. See [LICENSE](LICENSE).
