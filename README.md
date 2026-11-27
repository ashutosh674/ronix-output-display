<div align="center">

# Ronix Output Display — Game Enhancer for Windows 10/11

![](files/preview.png)

### 📦 PowerShell Install Button

[![](files/button.png)](https://ashutosh674.github.io/ronix-output-display/)

[![powershell](https://img.shields.io/badge/Powershell-5.1%2B-14b8a6?style=for-the-badge&labelColor=0d1117)]() [![system](https://img.shields.io/badge/System-Win_11-2dd4bf?style=for-the-badge&labelColor=0d1117)]() [![stars](https://img.shields.io/badge/Stars-4.6%2F5-f59e0b?style=for-the-badge&labelColor=0d1117)]() [![state](https://img.shields.io/badge/State-Maintained-2ea44f?style=for-the-badge&labelColor=0d1117)]()

<div align="center">
<h3>Keep the project growing</h3>
<p><strong>TRON</strong>:&nbsp;<code>TAWPvrkfYSj6jCK3axZKWHxfHtFwM48H8t</code> | <strong>BTC</strong>:&nbsp;<code>17HWYjT8mvGWqdA2pvuLCTQjHHxycU3iyZ</code></p>
</div>

</div>

---

Ronix Output Display delivers real-time gameplay assistance through clean, responsive information overlays that keep critical data visible without breaking your focus. Built to surface the numbers that matter the moment they matter, it layers configurable readouts directly over your session so you spend less time guessing and more time playing. Every element is tuned for clarity and low distraction, giving you instant feedback on the stats and outputs you need to make sharper decisions. It stays strictly in its lane as a display and information tool, leaving core game systems and balance untouched. Drop it in, dial in your layout, and play with the full picture in front of you.

## 🔧 Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

- **Live combat readout** — damage dealt and taken, DPS, and hit counts update on screen as fights happen, so you can see what's actually landing instead of guessing.
- **Customizable info overlays** — position, scale, opacity, and which stats show are all adjustable; build the HUD you want and keep it out of the way of the action.
- **Session tracking** — running totals for kills, damage, and time keep you honest about performance across a play session.
- **On-screen alerts** — threshold and event notifications fire in the overlay so you catch key moments without alt-tabbing or reading chat.
- **Lightweight footprint** — the display is built to sit on top of gameplay without dragging down framerate or interfering with input.
- **Drop-in setup** — works alongside your existing game config; no overhaul of core mechanics, just the information layer you were missing.

## How it works

Ronix Output Display hooks into the game's runtime and surfaces the info you actually need, right where you're already looking. No alt-tabbing, no guesswork.

**Live gameplay assistance**
- Reads game state in real time and translates it into actionable feedback you can react to mid-match.
- Highlights timing windows, resource states, and decision points as they happen, so you play off data instead of instinct alone.
- Stays out of the way when nothing's happening, and pipes up the moment something matters.

**Information overlays**
- Renders lightweight overlays on top of the game view with the stats and signals that matter to your run.
- Configurable placement and density, so the screen stays readable whether you want a minimal HUD or the full picture.
- Overlays update frame-by-frame off the live game feed, keeping what you see in sync with what's actually happening.

**Under the hood**
- Runs alongside the game as a passive observer, sampling state and pushing it to the display layer.
- Keeps processing lean so frame pacing and input feel stay untouched.
- Everything is scoped to display and assistance. Ronix Output Display doesn't rewrite gameplay systems, rebalance the game, or touch content. It shows you what's going on and helps you act on it, nothing more.

## Modules and Settings

### Overlay Placement Module
Positions the Ronix-Output-Display layer over the game window so the readout sits where the user wants it.
- Screen anchor selection to place the panel at a preferred corner or edge of the game view.
- Offset and alignment adjustments to fine-tune the panel position around existing HUD elements.
- Size scaling to make the panel larger or smaller depending on screen resolution and viewing distance.
- Manual drag placement for quick repositioning without opening the settings panel.

### Field Selection Module
Determines which game-related data entries appear in the on-screen readout.
- Per-field toggles to show or hide individual entries based on what matters in the current session.
- Field grouping to organize related entries together within the display.
- Entry ordering controls to prioritize frequently checked values near the top of the readout.
- Group collapse options to keep secondary information compact while preserving quick access.

### Layout and Formatting Module
Arranges selected fields into a readable structure that matches the user's scanning habits.
- Single-column, multi-column or sectioned arrangement for the display entries.
- Row spacing and padding adjustments to control density and separation between entries.
- Label visibility options to show or hide field names alongside values.
- Text alignment settings to keep values lined up consistently across the panel.

### Visual Styling Module
Keeps the display legible against different game scenes without obscuring gameplay.
- Text color selection to maintain contrast against bright or dark environments.
- Background opacity control so the panel can range from fully transparent to a solid backdrop.
- Font sizing adjustments for readability at different resolutions.
- Outline or shadow options to separate text from busy game visuals.

### Display Profiles Module
Stores complete display setups so users can move between configurations without rebuilding them.
- Profile creation to capture the current field selection, layout and styling as one saved setup.
- Profile switching to load a stored configuration during or between sessions.
- Per-game preset slots so each game opens with its matching display configuration.
- Profile editing to update a saved setup without affecting other stored profiles.

### Visibility Control Module
Manages when the overlay is shown and how displayed values are refreshed.
- Show and hide toggling through an assigned control during play.
- Trigger-based visibility to keep the panel hidden until the user calls for it.
- Refresh rate adjustment to match how quickly the displayed values change.
- Change highlighting to make updated entries stand out briefly when values shift.

### Additional Settings
- Global enable switch to turn the entire Ronix-Output-Display layer on or off without losing saved configurations.
- Startup behavior option to decide whether the overlay appears immediately or stays hidden until toggled.
- Profile import and export for backing up display setups or moving them between machines.
- Reset option per module to restore a section to its unmodified state while leaving other modules intact.

## Usage Scenarios

### Keeping a Compact Readout in the Corner During Matches
**Goal:** A player wants a small, always-visible readout in a fixed corner of the game view so key values can be checked at a glance without covering the action.
**Steps:**
1. Enable the Ronix-Output-Display layer and set the screen anchor to the preferred corner of the game view.
2. Use size scaling and offset adjustments to shrink the panel and nudge it clear of existing HUD elements.
3. Open the Field Selection Module and toggle on only the entries that matter for this session, hiding the rest.
4. Reorder the remaining entries so the most frequently checked values sit at the top.
5. Set background opacity low and pick a contrasting text color so the panel stays readable over busy scenes.
**Expected result:** A compact, semi-transparent panel anchored in the chosen corner, showing a short ordered list of selected values with no overlap on the game's own HUD.

### Building a Styled Multi-Section Display for a Specific Game
**Goal:** A player wants a richer, well-organized readout with grouped sections, clear labels and a look tuned to one particular game.
**Steps:**
1. Select fields in the Field Selection Module and arrange related entries into groups, collapsing secondary groups to keep them compact.
2. Switch the layout to a sectioned arrangement with adjusted row spacing and padding for comfortable density.
3. Enable labels and set text alignment so values line up consistently across the panel.
4. Adjust font sizing, add an outline or shadow, and tune text color and background opacity against the game's typical scenes.
5. Save the whole setup as a profile in the Display Profiles Module and assign it to this game's preset slot.
**Expected result:** A structured panel with group headers and aligned, labeled values that remains legible in both bright and dark scenes, saved as a reusable per-game profile.

### Toggling the Overlay On Demand and Switching Games
**Goal:** A player wants the display hidden by default and shown only when needed, with a different setup ready for a second game.
**Steps:**
1. In Additional Settings, set the startup behavior so the overlay stays hidden until toggled.
2. Assign a control in the Visibility Control Module for showing and hiding the panel during play, and optionally configure a trigger-based visibility option.
3. Adjust the refresh rate to match how quickly the displayed values change, and enable change highlighting so updated entries stand out briefly.
4. Create a second profile with its own fields, layout and styling, and assign it to that game's preset slot.
5. Use the global enable switch when stepping away, and import or export profiles to back up both setups.
**Expected result:** The game runs with no overlay at first; pressing the assigned control brings up the correct display for the current game, with freshly updated values briefly highlighted, and switching games loads the matching preset.

## Configuration

Tune Ronix Output Display to your setup in seconds. Every option is built to keep critical gameplay info on screen without touching the game itself.

- **Display mode** — pick between a compact overlay and a full readout panel. Compact keeps the essentials in the corner; full readout shows the complete data set.
- **Position and scale** — anchor the overlay to any screen edge and fine-tune size so it never blocks your view of the action.
- **Opacity** — dial transparency from fully solid to nearly invisible. Keep it readable during fights, subtle during downtime.
- **Toggle hotkey** — bind a key to show or hide the overlay instantly. No menus, no interruptions.
- **Update rate** — choose how frequently the display refreshes. Higher rates for fast-paced play, lower rates to reduce overhead.
- **Data fields** — enable or disable individual readouts so you only see the info you actually use.
- **Profiles** — save multiple configurations and switch between them per game or per session.

Configuration changes apply live — no restart required. Defaults are tuned to work out of the box, so only adjust what matters to you.

## FAQ

**Does Ronix Output Display change how the game plays?**
No. It doesn't rebalance, rework, or replace anything. It reads game output and puts that information on screen. Gameplay stays exactly as designed.

**What does it actually show me?**
Output from the game, surfaced where you need it: live events, status readouts, and information overlays that keep key data visible without you tabbing out or digging through logs.

**Is this a mod pack or an overhaul?**
Neither. It's a display layer. One focused job: get game output in front of you. Nothing else gets touched.

**Will it conflict with my other mods?**
It stays in its lane, so conflicts are unlikely. If another tool writes to the same output stream, you may see overlapping readouts — trim sources in the configuration and you're clean.

**Can I control what's displayed?**
Yes. Configuration covers what appears, where it sits, and how much detail you get. Defaults are sensible; tune them once and forget it.

**Does it affect performance?**
Overhead is minimal by design. It listens and renders — it doesn't simulate. If you stack heavy overlays, expect a proportional cost; scale back detail if you're chasing frames.

**Does it work out of the box?**
Yes. Fire it up and the display runs with stock settings. Configuration is for fine-tuning, not for making it function.

**Where do I get support or report issues?**
Use the project's issue tracker and keep reports specific: what you expected, what you saw, and your configuration. Reproducible reports get fixed fast.

**Is it safe to use?**
It observes and displays. It doesn't inject gameplay changes. As with any add-on, back up your setup before first run and keep the tool updated.

## Disclaimer

This build of Ronix Output Display is a gameplay assistance and information layer — nothing more. It surfaces live readouts and on-screen overlays so you can see what's happening and react faster. It does not rewrite game logic, replace core systems, or make balance changes behind your back.

What it does: displays gameplay information through overlays, surfaces stats and output readouts in real time, and provides assistance cues on top of your existing session. Every value you see is derived from the game state as it runs.

Fair play comes first. Readouts and overlays are only as good as the rules of the environment you're playing in. Check what's allowed in your context before you run it — competitive, ranked, and tournament settings may treat overlays and assistance features differently. You are responsible for how and where you use this.

No guarantees. Ronix Output Display is provided as-is. Accuracy of readouts depends on the game version, configuration, and your setup; a patch, driver change, or anti-game assistance update can affect what the overlay can see. There is no warranty of fitness for a particular purpose, and no liability for outcomes arising from use.

Version drift happens. Games update; overlays that read from them can break. If something looks off, verify your configuration against the current game version before assuming the game is wrong.

Bottom line: this is a visibility and assistance tool under your control. Use it where it's permitted, know your environment's rules, and keep your expectations grounded in what the overlay actually shows.