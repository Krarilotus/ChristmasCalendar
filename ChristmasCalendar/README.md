# A Crusader's Christmas

Once a year the old portal to the world of Crusader creaks open, and this December someone left it ajar. Behind it wait twenty-five doors, and behind every door a castle in trouble. The Snake razed your keep before you even arrived, the Rat smells an opportunity, and Saladin swears he only came for the snow. Your friend the Emir lent you an army. Try to bring it back.

From 1 December one more door opens each day. Win the map behind it, or bribe your way past with a chicken, and the next door is yours. The calendar starts about where the game's own trail ends and gets harder every day. The red presents tell one story from the first door to the last; they ask for more cunning and bring more hints.

## Before you start
In the **Store** tab, select **A Crusader's Christmas: Normal** and click **Install**; this brings Normal and everything it needs. To play **Story** or **Hard** as well, expand that row with ▸ and install them too. In **Content**, activate one difficulty at a time (each keeps its own progress), then start Stronghold Crusader Extreme and open the Extreme trail: the calendar has taken its place.

Read a door's story before you play it. Open a hint only when you are stuck, and if a map still beats you, skip it with a chicken or switch to Story.

## Doors
Each day's update adds that day's present to this plugin's description in the launcher. Click a present there to open its door's story and hints.

![A Crusader's Christmas](trail/background.png)

## Thanks
**Monsterfish**'s snow textures, Conquering Christmas, give the calendar its winter flavour. Monsterfish also made many of the modules the calendar runs on: Smooth Zoom, Smarter Walls, Improved Siegeengines, Improved Tunnelers, Outpost Control, Smarter Buildings, Smarter Pathing, Smarter Recruits, Gatehouse Fixes, Attack Move, Themed Buildings, Autosave, Build Over Workers and Map Editor Improvements.

**gynt** and **TheRedDaemon** made the UCP3 framework and AI Swapper. Custom Skirmish Trails, which runs the calendar's trail, is by gynt with Monsterfish, Heroesflorian and Krarilotus. gynt also made Running Units, Citizens, Worker improvements, Auto market, Start Resources and Steam Multiplayer. TheRedDaemon also made Graphics API Replacer and Time Provider.

Thanks also to **CIO** for Rebalancer, **Daniel Fleger (Samurai)** for AI fixes, **americanpotato** for AutoClicker and all UCP contributors for UCP2-Legacy and the game fixes.

Special thanks for ideas, translations and playtesting to CIO, CrusaderPilaw, GRhin, Hawk, Shadowknight, DerZigeuner, Heroesflorian, Zenace, drawk, Kimberly, Corsair_89, sid, np123, Loaf Cat and everyone else who helped.

by Krarilotus

## About this plugin
The Christmas calendar by Krarilotus as a plugin for the Unofficial Crusader Patch 3: 25 single-player scenario maps for Stronghold Crusader Extreme 1.41. One door opens per day from 1 December. The sections above mirror its English description, `locale/description-en.md`; the door pages open only in the launcher.

## Family
The calendar is the root of the difficulty family and has no settings of its own; of the plugins it depends only on the maps and Monsterfish's snow textures (`ConqueringChristmas`), neither of which applies settings. Each difficulty (`ChristmasCalendar-Story`, `-Normal`, `-Hard`) depends on the calendar and on the other plugins in the folders next to it, which are not family members, so that exactly one family plugin carries settings (launcher 1.0.17: a family member that applies settings, or depends directly on a plugin outside the family that does, counts as a choice, and two choices conflict). Maps, AI and Balance are each usable alone:

| Plugin | Owns |
|---|---|
| `ChristmasCalendar-Maps` | `maps/` (`Door01–25.map`, the bonus maps `DoorNNBonus.map`, `availability.json` with the day each map is listed from), the maps of Normal and of the plugin alone; `maps-story/` and `maps-hard/`, the same for Story and Hard; `init.lua` registers the folder of the option `difficulty`, which each difficulty sets, with the files module (Extreme only) |
| `ChristmasCalendar-AI` | `resources/ai/hard/<Lord>/`, the author's AI for each of the 16 lords (v1.2.1: AIC, lord strength, start troops); `resources/ai/normal/`, `resources/ai/story/`, made by `tools/build_ai_tiers.py`; the AI Swapper choice (Hard), the AI options of ucp2-legacy and AIC Tactics |
| `ChristmasCalendar-Balance` | `resources/balance/calendar.json` for Rebalancer, spearmen running in Running Units, the bug fixes and troop options of ucp2-legacy |
| `ChristmasCalendar-Settings` | `config.yml`: startResources, the interface options of ucp2-legacy and the scenario modules |

## Contents
| Path | What |
|---|---|
| `definition.yml` | Plugin definition and dependencies |
| `doors/DoorNN/` | The overview picture of each released door (`DoorNN_preview.jpg`), shown on its door page, and its present (`DoorNN_box.png`), its button in the description; written by `tools/build_doors.py` |
| `locale/` | The description with the presents of the released doors, and the pages of the released doors (`<lang>.yml`, written by `tools/build_doors.py`) |
| `trail/` | The trail art of every difficulty: `background.png`, the door pictures `doors.gm1` and any `buttons/`; written by `tools/build_trail.py` |

## Players coming from the UCP2 calendar
The UCP2 version of the calendar copied its maps into the game's maps folder. Remove the old Door01.map … Door21.map and Türchen01.map … Türchen21.map files from that folder. Otherwise the old copies are listed from the first day on, all at once, and may be played instead of the maps of this plugin.

## Notes for authors
- **Dates.** `ChristmasCalendar-Maps/maps/*/availability.json` lists each map with its first day (format of the files module 1.5.0).
- **Testing a date.** The files module's setting `map-availability-date: YYYY-MM-DD` makes that day count as today, for the in-game map list. A small test plugin can suggest it:
  ```yaml
  config-sparse:
    modules:
      files:
        config:
          map-availability-date:
            contents:
              suggested-value: "2026-12-05"
  ```
- **Door texts.** The launcher shows the door pages inside this plugin's description (a launcher with description pages). Everything of door NN is in `tools/doors/DoorNN/`: its pages in `<lang>.yml` (language codes as in the launcher: de, en, fr, ru, hu, tr, ch, es, fa), `DoorNN_preview.jpg` and an optional `DoorNN_box.png`. The door's page is `doorNN_story`, in markdown: the title, the picture `![…](doors/DoorNN/DoorNN_preview.jpg)`, the story, the links `[Hint K](#hint:doorNN_hintK)` and the closing text. Each hint `doorNN_hintK` is its own key; the launcher shows it in place when its link is clicked. Coloured names are links such as `[Emir](#color:#0000ff)`. The launcher removes every `&` from locale texts, so write characters such as ’ or … directly. A missing key falls back to English. A difficulty plugin can add a hint for a door: `tools/doors/DoorNN/ChristmasCalendar-<Difficulty>/<lang>.yml` with `doorNN_hintK`; the hint shows where the calendar's `doorNN_story` links it. An optional `doorNN_video` block holds one markdown link, such as a let's play. It is added as the last line of the door's page, from English when a language has none, and an empty block shows nothing. The launcher opens it in the browser. Use a link without `&`, such as `https://youtu.be/<id>`. `tools/build_doors.py` copies the pages and files of doors 1 to `RELEASED_DOORS` (at its top) into the plugins, removes the others and writes the line of door links in `locale/description-<lang>.md`: one present per released door, `[![<page title>](doors/DoorNN/DoorNN_box.png)](#page:doorNN_story)`, so each door appears with its update. A door's present is its `DoorNN_box.png`, or else the default present with its number (see "Replacing the art"); the doors in `STORY_DOORS` get the red ribbon. `--check` tells whether the shipped files are up to date.
- **Releasing a door.** `tools/build_releases.py` builds one branch per door, `release/2.0.N`, with doors 1 to N only: their pages, maps, dates, trail missions and texts. It gives the Maps plugin and the three difficulties the patch version N. The daily steps are under "Releasing doors" in the repository's `README.md`.
- **Playing on a difficulty.** The preset plugins `ChristmasCalendar-Story`, `-Normal` and `-Hard` form the launcher family "A Crusader's Christmas: difficulty" (launcher 1.0.17). The calendar is the family root. Choose Story, Normal, or Hard in Available. Normal is the family default. A preset brings in the calendar, `ChristmasCalendar-Settings`, `ChristmasCalendar-AI` and `ChristmasCalendar-Balance`, and stays above them in the active list, so that its suggestions win over the AI's own (Hard). Hard keeps the AI's choice and adds its portrait. The calendar chosen without a preset brings no settings. Each preset sets its own trail, `trail/` in its folder, as the Extreme trail of Custom Skirmish Trails, and the maps of its difficulty (`ChristmasCalendar-Maps.difficulty`). The trail's `trail_id` keeps each difficulty's progress apart from the others and from the game's own. Saved games load with any of them; the game doesn't save AI values, so a loaded game plays with the preset that is active then.
- **AI and difficulty.** `ChristmasCalendar-AI/config.yml` selects `resources/ai/hard/<Lord>` in AI Swapper for the AIC, the lord and the start troops. In the launcher a lord is named "Rat (ez)" for Story and "Rat" for Normal and Hard; in game the lords keep their own names. The Hard preset also chooses the portrait of the same Hard AI: `portrait.png` (72 px) and `portrait_small.png` (36 px), the lord's Conquering Christmas portrait with red eyes, made by `tools/build_ai_tiers.py` from that plugin's `interface_icons2.gm1` at the strength `RED_EYES` and the eye points of `tools/red-eyes.json`. The lords in `SANTA_HATS` at its top (all 16) instead get their painted Santa hat portraits from `tools/santa-hats/<Lord>/` in all three difficulties, with the red eyes on Hard; Story and Normal choose those lords' portraits too. Normal and Story are made from Hard by `tools/build_ai_tiers.py` with the factors at its top; running it again overwrites hand edits of `resources/ai/normal` and `resources/ai/story`, so tune the factors there, or stop using the script once you edit the files by hand. In the Hard AI (and so in the other two), three recruitment groups don't add up to 100 as AIC Loader documents: Frederick's RecruitProb*Strong (110), Nizar's RecruitProb*Default (110) and Wazir's RecruitProb*Weak (90).
- **Trail.** The doors are also the Extreme trail of Custom Skirmish Trails (Skirmish, then the Extreme trail). `tools/build_trail.py` writes the `trail/` of each difficulty from the Maps plugin's `availability.json` and the texts in `tools/trail/`, which every difficulty shares; `CHILDREN` at its top holds what differs: the maps folder, `trail_id`, `chickens` and `unit_limit`. It writes the dates of `maps/availability.json` into the `availability.json` of all three maps folders; run it after changing doors or dates, and `--check` tells whether the files are up to date. It requires door N to open N-th. The trail starts a door only from its date (files 1.5.0) and moves on when the door is won. A door's start gold works as for skirmish scenarios in the Custom Skirmish Trails docs (`docs/trail-files.md`). Its briefing shows a short brief cut from the door's story; after loading, the game shows the door's story, `scenario_briefing` of the mission file or of `texts/german.json`.
- **Trail art.** The art of `trail/` is made for this calendar: a generated winter painting, edited and composited with Pillow, with the door pictures cut from it. It contains no pixels from the game. Locked doors have no picture; the background shows them closed. See "Replacing the art" below.
- **Bonus doors.** `BONUS` in `tools/build_trail.py` holds the side missions door05bonus (opens when door 5 is won with yellow, blue and black alive), door08bonus (door 8 won with green alive) and door20bonus (door 20 won); each has no date and gives one chicken at its first win. They sit on the bonus spots 26–28 of `DOOR_POSITIONS`. The tool adds one once its spot has an available picture (a side mission is shown and played only through its pictures), its map `DoorNNBonus.map` is in all three maps folders and `tools/trail/missions/doorNNbonus.json` has a `mission_name`, neither its map nor its texts are placeholders and the door it follows is in the trail and not its last door; until then it prints why it leaves it out, and the trail screen has nothing to click there. A language without the bonus's texts in `tools/trail/texts/` shows the English ones.
- **Editing a door.** Edit `tools/trail/missions/doorNN.json` (`mission_name`, `text_description`, `scenario_briefing`, or other keys of Trails' `mission.schema.json`), then run `tools/build_trail.py`; it keeps every value there and only adds missing ones. `unit_limit` is set per difficulty. To give a difficulty its own map, replace its copy in `maps-story/`, `maps/` or `maps-hard/` and run the tool.

### Adding a door

1. Fill `tools/doors/DoorNN/` as the folder of a released door: `en.yml` and the other languages with `doorNN_story` and its hints, `DoorNN_preview.jpg` and, if the door gets its own present, `DoorNN_box.png`.
2. Run `python tools/build_doors.py` (it needs Pillow 10.1 or newer). It lists what each door folder lacks; a language without a page shows the English one.
3. Put the door's map and trail texts in place as under "Placeholders" below and run `python tools/build_trail.py`.
4. Commit on `main` and release as under "Releasing doors" in the repository's `README.md`; release 2.0.N shows the presents of doors 1 to N.

### Adding a door map

- **Where:** `ChristmasCalendar-Maps/maps-story/`, `maps/` and `maps-hard/`, as `DoorNN.map` (a bonus door: `DoorNNBonus.map`). Use the same file in all three, or one per difficulty. It replaces the placeholder there.
- **What the map is:** a skirmish saved as a map, then edited as a scenario. Place exactly the army the player starts with: every door has `difficulty_scaling: none`, so the trail's Start and Restart don't apply the game's Normal starting-army cut. Custom Scenarios → Load a Map still applies it at Normal.
- **Already set:** the date in `maps/availability.json` (doors 1–25), the trail entry and its door pictures, `mission_type`, `difficulty_scaling`, each difficulty's `unit_limit` and chickens. `tools/build_releases.py` adds the map to its door's release.
- **To edit:** in `tools/trail/missions/doorNN.json`, `mission_name`, `text_description` and `scenario_briefing` without "(placeholder)", and the door's entries in `tools/trail/texts/<language>.json`. Add the door page as under "Adding a door".
- **Check:** `python tools/build_trail.py`, then `python tools/build_trail.py --check` and `python tools/build_doors.py --check`. The door must no longer appear under `placeholders:`.

### Replacing the art

The source of the art is `tools/trail/art/`:

| File | Size | What |
|---|---|---|
| `background.png` | 1024 × 768 | The trail screen. |
| `doors/DoorNN_available.png`, `doors/DoorNN_won.png` | 100 × 100 | Door N while it can be played and after it is won. `DoorNN_locked.png` is optional; without it a locked door shows only the background. Door26–Door28 are the bonus spots. A picture is centred at background pixel (112 + x, 84 + y) for the door's (x, y, click_half) in `DOOR_POSITIONS` of `tools/build_trail.py`, so a new background needs door pictures cut from it. |
| `background-small.png`, `doors-small/` | 800 × 600, 100 × 100 | The same art for screens smaller than 1024 × 768: the background scaled by 0.78125, and the door pictures by the same names, each centred at `floor(background pixel × 0.78125 + 0.5)`. A new background needs both made again. |
| `launcher/present.png`, `launcher/present-story.png` | 144 × 144 | The default present of a door in the launcher, with a green or, for `STORY_DOORS`, a red ribbon. `tools/build_doors.py` writes the door's number centred at (72, 92) on its tag. `tools/doors/DoorNN/DoorNN_box.png`, square and with its number, replaces it for one door. The launcher shows a present at 72 × 72. |
| `buttons/<key>.png` | see right | Optional; replaces a button of the trail screen: `chicken_idle` and `chicken_highlighted` 185 × 185, `skirmish_masters_idle` and `_highlighted` 96 × 88, `back_idle`, `back_highlighted`, `next_idle` and `next_highlighted` 180 × 180, `trail_button_idle` and `_highlighted` any size. |

All are .png. In the trail art a pixel with alpha 0 is transparent, every other pixel is drawn opaque, and the door pictures keep 5 bits per colour.

1. Replace or add pictures in `tools/trail/art/`, keeping the names.
2. Run `python tools/build_trail.py`. It needs Pillow and [gm1-sheet-packer](https://github.com/Krarilotus/gm1-sheet-packer), cloned next to this repository or named by `GM1PACK` (the path of its `gm1pack.py`). It writes `trail/` here (the backgrounds, `doors.gm1` and `doors-small.gm1` packed from `doors/` and `doors-small/`, the buttons) and each difficulty's `trail_visuals` and door `icon`s, and removes art whose source is gone. `--check` tells whether all of it is up to date. For the presents, run `python tools/build_doors.py` instead.
3. Commit on `main` and release as under "Releasing doors" in the repository's `README.md`; the art goes out with the next door. When the difficulties' trail files changed (a button or a door state added or removed), raise their versions there too.

### Placeholders

Doors 22–25 and the bonus doors door05bonus, door08bonus and door20bonus have placeholder content until theirs is ready: their maps are copies of each difficulty's `Door01.map`, and their texts and pages say "(placeholder)". Every run of `tools/build_trail.py` lists the doors whose map or texts are still placeholders; `tools/build_doors.py`, and so `tools/build_releases.py`, lists the released door pages that still say "(placeholder)". To replace a placeholder, replace its file and run the tool:

| What | File | Tool |
|---|---|---|
| Map | `ChristmasCalendar-Maps/maps-story/`, `maps/` and `maps-hard/`: `DoorNN.map` or `DoorNNBonus.map` (the same map in all three, or one per difficulty) | `tools/build_trail.py` |
| Trail texts | `tools/trail/missions/doorNN.json` or `doorNNbonus.json` (English: `mission_name`, `text_description`, `scenario_briefing`) and the door's entry in `tools/trail/texts/<language>.json`; a bonus door without texts in a language shows the English ones | `tools/build_trail.py` |
| Door page | `doorNN_story` in `tools/doors/DoorNN/<lang>.yml`, with hints and `DoorNN_preview.jpg` in that folder as for the other doors; bonus doors have no page | `tools/build_doors.py` |

A placeholder never ships. A bonus door is left out of the trail and of every release until its map and texts are real; it ships from the first release built after that in which the door it follows is released and is not the last door (a trail mission can't need the end). Bonus maps have no date, so a shipped bonus map is also listed in Custom Scenarios. Custom Skirmish Trails keeps each door's wins from the first release on, so a bonus door that ships later reads the wins of earlier releases.

Then commit and release as under "Releasing doors" in the repository's `README.md`. A door's page, map, date and trail entry ship with its update: release 2.0.N holds doors 1 to N.

### Troop limits

Each difficulty's `unit_limit` is in `CHILDREN` of `tools/build_trail.py`. Story has `{"formula": {"base": 9900, "offset": 40}}`, Extreme's skirmish limit: 9900 divided by the number of living lords, minus 40. Normal and Hard have base 2500, near Crusader's limit. Scenario maps have no limit of their own, so leaving `unit_limit` out means no limit. `{"by_alive": [{"lords": 8, "limit": 400}, {"lords": 4, "limit": 800}, {"lords": 1, "limit": 3000}]}` sets the limit at the listed numbers of living lords and interpolates between them.
