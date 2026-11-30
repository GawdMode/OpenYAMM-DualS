<p align="center">
  <img src="docs/header.png" alt="OpenYAMM DualS: Might and Magic VI-VIII on the AYN Thor, with the inventory on the bottom screen" width="100%">
</p>

An unofficial build of [OpenYAMM](https://github.com/pjasicek/openyamm), the open rebuild of
**Might and Magic VI, VII and VIII**, made for dual-screen Android handhelds like the **AYN Thor**.

The game plays on the top screen as usual. The bottom screen shows the game's **own** Journal and Character
screens, drawn by the game itself, and you use them by touch while you keep playing up top:

- **Journal:** the Map (the same map as the game's, with its zoom buttons and your notes), Quests, Story, Notes and
  Progress, on the tabs down its side.
- **Character screen:** the inventory with the party's portrait bar under it (tap a portrait to show that member,
  drop an item on one to give it), plus Stats, Skills and Awards.
  - **Drag** an item to move it, onto the paper doll to wear it, or onto a portrait to give it.
  - **Tap** an item to see its details; they stay up until you tap again (the same item, another one, or anything
    else). Holding a finger on an item also works.
  - Sort, the Workbench and the bags work as they do in the game.
- **Switching:** the Journal's **Close** button switches the bottom screen to the Character screen, and the Character
  screen's **Exit** button switches it back to the Journal.
- Opening the Journal or the inventory in play (with its key or button) shows it on the bottom screen instead of
  over the game, so play never stops for it.
- Outside play (menus, loading) the bottom screen shows the title card and the controller settings.

Everything goes through the game's own rules, exactly as on its normal screens. Messages from the bottom screen
("Pack is Full!") show in the game's status bar up top. Your controller keeps controlling the game while you use the
touch screen.

## Controller

The Thor's own buttons and sticks work in DualS without a key mapper app (turn off any key mapper you used for
OpenYAMM, or buttons press twice):

| Button | Does |
|---|---|
| Left stick | Walk |
| D-pad | Walk forward / back, turn left / right |
| Right stick | Look around |
| A (bottom) | Talk, open, pick up (Trigger) |
| B (right) | Attack |
| X (left) | Cast the ready spell |
| Y (top) | Spellbook |
| L1 / R1 | Next party member / Turn-based combat |
| L2 / R2 | Rest / Jump |
| Select / Start | Journal (on the bottom screen) / Menu, and Back out of shops, talks and screens |
| L3 / R3 | Always run / Centre the view |

**Your own layout:** outside play (the main menu, the pause menu) the bottom screen shows the OpenYAMM DualS title
card with **Controller settings**: tap any button (the d-pad's four directions too) to choose what it does, and set the look speed, both sticks' dead
zones and inverted looking. Changes work at once and stay on the device. The buttons press the game's own actions,
so changing an action's key in the game's controls settings keeps the button working.

**Back:** Start already backs out of a shop, a conversation or an open screen. If you want a separate back button,
give any button the **Back** action: it closes whatever is open and does nothing during plain play, so it never
opens the pause menu by accident.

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

OpenYAMM DualS checks for new versions itself, like the official app: when the main menu's update check finds a newer
DualS build here, it offers **Update to OpenYAMM DualS build N**; the update downloads and installs over the old one
(your saves and game data stay). The same screen also keeps the game's content up to date from OpenYAMM's own
update server.

You can always get the newest build from the [releases](../../releases) page too.

## How it's made

`duals.patch` holds every change to OpenYAMM. GitHub Actions (`.github/workflows/build.yml`) downloads OpenYAMM at
the release named in `openyamm.txt`, applies the patch and builds the APK the same way OpenYAMM's own builds are made.

- `game/companion/SecondScreen.cpp`: draws the game's Journal and Character screen into a second framebuffer with
  their own UI state and touch input, on the game's own thread, while play goes on.
- `android/.../companion/`: gives the game a surface on the second display (Android's second-display support) and
  passes its touches on.
- `android/.../companion/DualsAppUpdate.java`: finds a newer DualS build from this repo's latest release
  (`duals-update.json`, written by the workflow) for the app's update screen.
- Small hooks: the HUD's view and UI state can be switched for the second screen, one line in the game's frame,
  its own app name and id, and the in-app updater stops offering the official APK.

## License

GPL-3.0-or-later, like OpenYAMM. Might and Magic is a trademark of its owners; game content is downloaded by the app
and is not part of this repository.
