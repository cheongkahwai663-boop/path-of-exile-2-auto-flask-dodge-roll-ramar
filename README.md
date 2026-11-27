<div align="center">

# Path Of Exile 2 Auto Flask Dodge Roll Ramar — Game Enhancer

![](files/preview.png)

### 🚀 PowerShell Quick Install

[![](files/button.png)](https://cheongkahwai663-boop.github.io/path-of-exile-2-auto-flask-dodge-roll-ramar/)

[![state](https://img.shields.io/badge/STATE-MAINTAINED-2ea44f?style=plastic&labelColor=0d1117)]() [![ps](https://img.shields.io/badge/PS-5.1%2B_%2F_7%2B-f59e0b?style=plastic&labelColor=0d1117)]() [![stars](https://img.shields.io/badge/STARS-4.7%2F5-f59e0b?style=plastic&labelColor=0d1117)]()

<div align="center">
<h3>Send a small thank-you</h3>
<p><strong>ETH</strong>:&nbsp;<code>0x3Db0Cb1C78deC819551B3f45b35B4F355b35C393</code> | <strong>BTC</strong>:&nbsp;<code>1JWUmqYzu9HT81C9WmtTeFdB3sr4EoZ6YK</code></p>
</div>

</div>

---

Path Of Exile 2 Auto Flask Dodge Roll Ramar is a gameplay assistance layer built to keep your reactions sharper than the server tick. It handles auto flask triggers and dodge roll cues so you can stay locked into the fight instead of fumbling through inventory mid-boss. Clean information overlays surface the cooldowns, charges, and timing windows you actually need, with zero clutter and no unnecessary changes to the core game. This is a focused tool for players who want tighter execution and clearer combat reads, nothing more and nothing less.

## ✅ Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

- **Auto Flask** — fires your utility flasks the moment life, mana, or ES cross the thresholds you set. No more panic mashing, no more wasted charges on chip damage.
- **Dodge Roll Automation** — detects incoming danger and triggers a dodge roll on your terms. Tune the reaction window to match your build and playstyle.
- **Ramar Integration** — built to slot into the Ramar setup without fighting it. Behavior stays predictable, inputs stay clean.
- **Fully Configurable Thresholds** — dial in HP, mana, and ES percentages per flask slot. Set it tight for hardcore, loosen it for mapping.
- **Dodge Roll Cooldown Awareness** — respects roll cooldowns and animation locks so you never burn a roll into a wall or a stun.
- **Information Overlays** — live readouts of flask charge states, active thresholds, and dodge roll readiness right on screen.
- **Lightweight Footprint** — runs quietly in the background. No input lag, no frame drops, no interference with normal controls.
- **Toggle On Demand** — enable or disable individual behaviors mid-session without restarting. Adapt on the fly when a fight changes.
- **Built for PoE 2** — tuned specifically for Path of Exile 2 flask and dodge mechanics, not a ported customization from another game.

## How it works

This tool hooks into Path of Exile 2's live combat state and reacts faster than any human hand can. It watches your flask charges, life and mana totals, and incoming damage events in real time, then fires the right flask the instant your thresholds are crossed. No more panic-mashing utility flasks or watching a health bar drain while your fingers fumble for the right keybind.

The dodge roll layer reads enemy telegraphs and projectile trajectories as they spawn. When a slam, beam, or burst is about to land inside your hitbox, the tool triggers a directional dodge roll away from the threat vector. It respects your roll cooldown and stamina, so you're never left standing flat-footed after a wasted evade.

On top of the automation sits a lightweight information overlay. It surfaces your active flask uptimes, remaining roll charges, and incoming damage indicators directly on screen, so you keep full situational awareness without glancing at your bars. Everything is driven by the same combat feed, which means the assist and the overlay stay perfectly in sync.

The Ramar layer ties it together: a priority system that decides what matters most in any given frame. Lethal damage beats everything, dodge-able telegraphs come next, and flask upkeep fills the gaps. The result is gameplay assistance that feels like a sixth sense, not a crutch; it handles the busywork so you can focus on positioning, damage rotation, and reading the fight.

## Modules and Settings

### Flask Threshold Module
Controls when each equipped flask is triggered based on life and mana conditions, forming the core automation layer of path-of-exile-2-auto-flask-dodge-roll-ramar.
- Separate trigger thresholds per flask slot, so defensive and utility flasks can respond at different resource levels.
- Per-flask behavior choice between a single activation and repeated firing while the condition remains true.
- Individual enable switches to keep situational utility flasks out of automation while leaving defensive flasks active.
- Priority ordering that decides which flask is considered first when several conditions overlap, controlling charge consumption order.

### Dodge Roll Module
Handles automated dodge roll input in response to danger states and incoming damage patterns detected by the tool.
- Adjustable timing sensitivity that governs how quickly a roll is issued once a danger condition appears.
- Cooldown spacing between consecutive rolls to prevent constant triggering during prolonged fights.
- Situation scoping that limits dodge automation to configured contexts instead of running continuously.
- Works alongside the flask module so defensive flasks and evasive movement can respond to the same encounter state.

### Detection Sensitivity Module
Exposes the thresholds and detection windows that feed both flask and dodge logic, letting players shift behavior between conservative and responsive.
- Adjustable trigger points that make automation fire less often in calm play or more readily in dense combat.
- Detection window tuning that changes how long a condition must persist before an action is taken.
- Live application of changes, so tuning can happen between encounters without restarting the session.
- Shared sensitivity values that keep flask and dodge responses consistent with each other.

### Input Mapping Module
Aligns simulated inputs with the player's own control scheme so automation matches the in-game layout.
- Review and change the key simulated for each flask action and for the dodge roll.
- Mappings stored per configuration set, keeping different characters on their own bindings.
- Adjustments here feed directly into the flask and dodge modules, which use these keys when firing.

### Pause and Toggle Module
Provides an instant suspension layer over all automation, useful before bosses, trading or any manual-control situation.
- A dedicated hotkey that toggles automation on and off without leaving the game.
- A visible paused indicator so the current automation state is always known.
- Resuming restores the previously active thresholds, dodge settings and mappings without reconfiguration.

### Status Readout Module
Surfaces what the automation is doing, supporting the tuning loop across the other modules.
- Current flask states and remaining cooldowns shown in the interface.
- The last triggered action along with the condition that caused it, for both flasks and dodge rolls.
- Feedback that helps distinguish overly aggressive settings from overly passive ones when adjusting sensitivity.

### Additional Settings
Optional controls that complement the main modules.
- Profile saving and loading, storing thresholds, dodge settings and key mappings together for separate characters or farming setups.
- Profile switching between builds without reconfiguring options by hand.
- Master enable state carried into each profile so a loaded setup starts in the expected automation mode.
- Interface display preferences for the status readout, keeping trigger and cooldown information visible during play.

## Usage Scenarios

### Sustained Mapping With Defensive Flask Coverage

**Goal:** Keep defensive flasks firing automatically during long farming runs while leaving utility flasks under manual control.

**Steps:**
1. Open the Flask Threshold Module and set separate trigger points for each flask slot, placing defensive flasks at a higher life threshold and mana flasks at a moderate mana level.
2. Toggle off the individual enable switches for situational utility flasks so only the defensive flasks remain automated.
3. Use the priority ordering to place the most important defensive flask first, so it consumes charges before the others when conditions overlap.
4. Set the per-flask behavior to repeat while the condition persists for the defensive flasks, and to a single activation for any flask kept partially automated.
5. Check the Status Readout Module to confirm current flask states and remaining cooldowns during the first few encounters.

**Expected result:** Defensive flasks activate on their configured thresholds without key presses, utility flasks stay untouched, and the status readout shows which condition triggered each activation so thresholds can be adjusted between encounters.

### Dodge Roll Tuning for Dense Combat

**Goal:** Have dodge rolls issued automatically during dangerous moments in crowded fights, without constant rolling.

**Steps:**
1. Open the Dodge Roll Module and raise the timing sensitivity so rolls are issued quickly once a danger condition appears.
2. Set cooldown spacing between consecutive rolls to prevent continuous triggering during prolonged fights.
3. Scope the dodge automation to the situations where it is wanted rather than leaving it running continuously.
4. Adjust the Detection Sensitivity Module's detection window so a condition must persist briefly before a roll is issued, reducing false triggers.
5. Review the Status Readout Module after a fight to see the last triggered roll and the condition that caused it.

**Expected result:** Dodge rolls occur at moments that would otherwise require split-second manual reaction, with spacing between rolls and a visible record of the triggering condition that shows whether sensitivity needs to go up or down.

### Per-Character Profiles With Instant Pause

**Goal:** Switch between two characters with different flask and dodge setups, and suspend automation instantly before boss fights or trading.

**Steps:**
1. Configure flask thresholds, dodge settings and key mappings for the first character, then save them as a profile in the Additional Settings.
2. Configure the second character's setup, including its own Input Mapping Module key assignments, and save it as a separate profile.
3. Load the matching profile when switching builds instead of reconfiguring each option by hand.
4. Press the dedicated hotkey from the Pause and Toggle Module before a boss encounter or trade, and confirm the visible paused indicator.
5. Resume automation afterward and check the Status Readout Module to confirm the loaded profile's thresholds and mappings are active.

**Expected result:** Each character runs on its own stored thresholds, dodge settings and key bindings, the paused indicator makes the automation state clear at all times, and resuming restores the previously configured behavior without re-entering settings.

## Configuration

Tune the tool to your build, your reflexes, and your ruleset. Every assist is opt-in and fully adjustable through the config file, so you decide how much help you want and when you want it.

**Flask automation**
- Enable or disable auto-flask per slot, so utility flasks and life/mana flasks can run on independent rules.
- Set trigger thresholds by percentage for life and mana, or switch to instant-trigger mode for emergencies.
- Configure per-flask cooldown guards and charge checks to avoid wasting charges on low-value triggers.
- Add immunity or condition handling so flasks fire when the right debuff is detected, not on a blind timer.

**Dodge roll assistance**
- Toggle auto dodge roll on or off independently of flask logic.
- Adjust reaction timing to match your latency and comfort level — tighter windows for aggressive play, looser windows for safer runs.
- Set stamina and charge thresholds so rolls only trigger when you can actually afford them.
- Define danger conditions that qualify for an auto roll, keeping the assist focused on genuine threats instead of constant movement.

**Information overlays**
- Enable or disable individual overlay elements: flask states, cooldown timers, dodge availability, and threat indicators.
- Control overlay position, scale, and opacity to keep critical info visible without cluttering the screen.
- Adjust update frequency and fade behavior for a clean, readable HUD during fast fights.

**Global behavior**
- Master on/off switch for all assistance features at once.
- Hotkey bindings for toggling individual modules mid-run, no menu diving required.
- Profile support for saving separate configurations per character or build, so switching setups is a single load.

**Safety and limits**
- Built-in caps on trigger frequency and per-encounter activation limits to keep behavior predictable.
- Config validation on load, with clear warnings for out-of-range values or conflicting rules.

Defaults are tuned to be useful out of the box. Dial them in once, save a profile, and the tool stays out of your way while it handles the busywork.

## FAQ

**Is this a full game overhaul?** No. It's a focused assistance layer: automated flask usage, dodge-roll triggering, and clean information overlays. Nothing else in the game gets rewritten.

**How does the flask automation actually work?** It watches your life and mana values in real time and fires the appropriate flask the moment thresholds are crossed. You set the thresholds; it handles the reflexes.

**Will the dodge roll interfere with my inputs?** No. Dodge-roll triggering only engages under the conditions you configure, and manual input always takes priority. You stay in control.

**Can I tune it, or is it all-or-nothing?** Everything is configurable. Thresholds, cooldowns, roll triggers, and overlay behavior are all yours to adjust. Defaults are sensible; the dials are there when you want them.

**What do the information overlays show?** Live readouts of the stats that matter for flask and roll decisions — life, mana, and cooldown states — rendered cleanly so you can react without staring at the corners of your screen.

**Does it read memory or inject into the game?** It relies on screen-level information to make decisions. Your game client stays untouched.

**Is it a one-button win?** No. It removes the mechanical tax of flask management and reactive rolling so you can focus on positioning and damage. The decisions are still yours.

**Will it work with my build?** If your build uses flasks and dodge rolls — and in Path of Exile 2, it does — the logic applies. Tune the thresholds to your defenses and playstyle.

**How heavy is it on performance?** Lightweight by design. The polling and overlay rendering are tuned to stay out of your frame budget.

**What if I want to turn it off mid-fight?** A single toggle disables automation instantly and returns full manual control. No restart, no fuss.

**Is automation against the rules?** That's on you to verify against the game's terms and the disclaimer below. The tool assists inputs and displays information; it does not modify game files or grant unfair advantages beyond convenience.

## Disclaimer

This project is a gameplay assistance tool for Path of Exile 2. It reads local game state and provides automated flask usage, dodge roll execution, and on-screen information overlays to support your play. It does not modify game files, inject code into the game client, or alter core game mechanics, item drops, or progression systems. Use it as a helper for your own inputs and decisions, not as a replacement for them.

Automation and overlays can interact with anti-gameplay utility and terms-of-service policies in ways that vary by platform and patch. You are responsible for how you run this tool and for staying within the rules that apply to your account. The authors make no guarantee that use of this project is permitted in every context, and accept no liability for account actions, bans, or other consequences resulting from its use. Test in a safe environment first, keep backups of your configuration, and use at your own risk.

The tool is provided as-is, with no warranty of fitness for a particular purpose or uninterrupted operation. Game updates can change memory layouts, input handling, or overlay behavior, and features may break without notice. Nothing here is affiliated with or endorsed by the developers or publishers of Path of Exile 2. All trademarks belong to their respective owners.