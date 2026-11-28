# OpenYAMM DualS

An unofficial build of [OpenYAMM](https://github.com/pjasicek/openyamm), the open rebuild of
**Might and Magic VI, VII and VIII**, made for dual-screen Android handhelds like the **AYN Thor**.

The game plays on the top screen as usual. The bottom screen becomes a touch companion:

- **Map:** the explored map, big. Pinch or use **+ / −** to zoom, drag to look around, double-tap to zoom in on a
  spot. The arrow is your party. **◎** makes the map follow the party again after you've dragged it. Dungeons show
  their line map.
- **Quests:** your current quests.
- **Notes:** your notes, with buttons to show one kind at a time (Potion, Fountain, Obelisk, Seer, Trainer and so
  on).
- **Party:** a card for each party member (portrait, hit points, spell points) and the chosen member's pack and
  worn items:
  - Tap a portrait to look at that member's inventory.
  - Tap an item to see its name.
  - **Drag** an item to move it in the pack, onto **another portrait** to give it to them, or onto **Worn** to put
    it on. **Put on** does the same for the item you tapped.
  - Drag a worn item onto the pack, or tap it and press **Take off**, to take it off.
  - **Sort pack** tidies the pack.
- **Awards:** each member's awards.

Every item change goes through the game's own rules (who can wear what, what fits where), the same as doing it in
the game's inventory screen. If something doesn't fit or can't be worn, the reason shows on both screens. Nothing
can get lost: an item with nowhere else to go is handed to the party to give out when there's room.

Your controller keeps controlling the game while you use the touch screen.

## Download

Get **OpenYAMM-DualS.apk** from the latest [release](../../releases/latest) and install it on the Thor.

It installs as a **separate app called OpenYAMM DualS**, next to the official OpenYAMM if you have it. On first start
it downloads the game content, just like the official app.

> This is a community build. It is not made by, or affiliated with, the OpenYAMM project or its developer.
> Please don't report problems with this build to them: use this repo's [Issues](../../issues) page instead.

## Moving your saves from the official app

The two apps keep their saves apart. To bring your saves over, connect the Thor to a PC with USB and copy the saves
folder from `Android/data/org.openyamm.android/files/` to the same place under `Android/data/org.openyamm.duals/files/`
(start OpenYAMM DualS once first so the folder exists).

## Updates

New builds of OpenYAMM DualS appear on the [releases](../../releases) page and install over the old one (your saves
stay). They follow OpenYAMM's own updates when this build is moved to a newer OpenYAMM version.

## How it's made

`duals.patch` holds every change to OpenYAMM. GitHub Actions (`.github/workflows/build.yml`) downloads OpenYAMM at
the commit named in the workflow, applies the patch and builds the APK the same way OpenYAMM's own builds are made.

- `game/companion/CompanionBridge.cpp`: reads the map, journal and party for the bottom screen, and runs its item
  moves through the game's inventory and equip rules, on the game's own thread.
- `android/.../companion/`: the bottom-screen app (shown with Android's second-display support).
- Small hooks: one line in the game's frame, the second screen started with the game's window, its own app name and
  id, and the in-app updater stops offering the official APK.

## License

GPL-3.0-or-later, like OpenYAMM. Might and Magic is a trademark of its owners; game content is downloaded by the app
and is not part of this repository.
