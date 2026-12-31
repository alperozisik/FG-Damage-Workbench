# Damage Workbench

[Forum and support](https://www.fantasygrounds.com/forums/showthread.php?88612) · [Forge — Live](https://forge.fantasygrounds.com/shop/items/3793/view)

As of **2026-11-20**, the free Forge item is approved, **ACTIVE/listed**, and v0.3.11 **build #1 is on Live**, as verified by the publication coordinator. The forum thread is published. An independent end-to-end Forge Updater download has not been tested.

<img src="docs/assets/damage-workbench-logo.png" alt="Damage Workbench" width="128" />

This usage guide covers **v0.3.12**. [Changelog](CHANGELOG.md).

**New in v0.3.12** · [Manual Dice Entry with screenshots](#edit-a-damage-die-by-hand) · [Damage roll hook compatibility](#damage-roll-hook-compatibility)

On load, chat shows **Damage Workbench v0.3.12 loaded.**

![Damage Workbench v0.3.10 announcement](docs/screenshots/startup-version.png)

Review weapon and cantrip damage in Fantasy Grounds Unity 5E, adjust the dice,
roll, and apply the result when you are ready.

[Türkçe kullanım](README.tr.md) · [MIT License](LICENSE)

Tested baseline: **FG Unity 5.1.15**, **CoreRPG/5E 2026-10-06**. Earlier versions
are outside the supported baseline. DWB uses native 5E action records; exhaustive
2014/2024 class-feature coverage is not certified. Request interception covers
**PC weapons and cantrips**, not general levelled spells or NPC attacks. Inventory
ammunition-stack integrations are not certified. [Current checks and limits](TESTING.md#current-acceptance-summary).

[Forge description and distribution information](docs/forge/description.md).

![Damage Workbench conceptual cover — illustration, not a screenshot](docs/forge/images/damage-workbench-cover-forge.jpg)

![Targeted damage panel with Auto Apply enabled](docs/forge/images/damage-auto-apply.png)

Current targeted screenshots use a synthetic Demo Archer in a sandbox. Older demo examples are labelled below. Appearance follows your active FG theme.

## Get the whole hit right before applying it

"Wait, I forgot Sneak Attack." The same weapon hit can deal different damage every turn. Add the missing dice before applying the hit, rather than applying each forgotten bonus separately. Separate damage events can change concentration checks or a threshold-based ruling such as System Shock. DWB prepares one damage application; follow-up checks still depend on your ruleset, extensions and DM.

- **Sneak Attack, Hex, Hunter's Mark or Divine Smite:** increase the dice directly, drop a damage action, or drop a supported **DMG** effect into the unrolled panel. Matching components include their damage types. Add only eligible bonuses that are not already included. For example, prepare **1d8 piercing + 3d6 piercing Sneak Attack + 1d6 necrotic Hex** together, keeping piercing and necrotic in separate groups.
- **A low damage die:** turn **Auto Apply off** before rolling. Double-click an eligible result die and confirm the reroll; the new result stands. The prompt shows the character's reroll count for the combat turn. You enforce a feature's limits, such as Piercer's once-per-turn use; DWB does not enforce feat eligibility. Automatic per-die reroll thresholds are a separate option.
- **An extra die on a critical:** put dice that should double in **Critical** and dice added once in **Non-critical**. A Piercer critical's extra weapon die belongs in the latter so it is not doubled again. The section controls multiplication, not whether that extra die was granted by a critical hit. Fixed bonuses do not double.
- **Mixed damage types:** keep piercing, necrotic, radiant and other components in their correct groups. Unlock the type list to add or change groups and drag dice between them. Native FG defenses resolve resistance, immunity and supported absorption effects; the applied damage can differ from the raw panel total.
- **Your regular big hit:** prepare a layout, click **Save**, enter a name such as **Rapier + Sneak Attack + Hex**, and drag the named handle into **Quick Actions**. On a later hit, activate it with an unrolled panel open, or drop it into that panel. It replaces the entire layout, so review the target, conditions and critical state. Save retains the setup and automatic reroll thresholds, not previous results.

### Optional for each player

An individual player can keep the classic FG workflow while everyone else uses DWB. Set **Options → Damage Workbench → Use Damage Workbench (this user)** to Off, or enter `/dwb off`. Use `/dwb on` to enable it again during play. This preference affects only that user.

## Settings: Options → Damage Workbench

| Setting | All values and practical effect | Scope and persistence |
| --- | --- | --- |
| **Use Damage Workbench (this user)** | **On (default):** use DWB for supported subsequent actions. **Off:** use classic FG actions and dismiss unconfirmed requests; prepared or rolled panels remain available. | Each GM/player controls their own preference. Saved on that computer for this campaign; changes are sent to the GM immediately. An online character owner's preference applies; otherwise the GM's applies. `/dwb on` and `/dwb off` change this same setting during play. |
| **Confirm hits before damage adjustment** | **Ask GM (default):** GM confirms before the owner's damage panel opens, allowing late modifiers to be resolved. **Automatic:** open without separate GM confirmation; this does not automatically apply damage. | GM-controlled campaign option, saved with the campaign and retained across reloads. |
| **Manual Dice Entry** | **None (default):** disable edits. **Critical only:** allow edits to all result dice on a critical hit. **All:** also allow edits on normal hits. [How to edit a result die](#edit-a-damage-die-by-hand). | GM-controlled campaign option. |
| **Damage roll hooks (Advanced)** | **Default:** use DWB's usual roll flow. **Compatibility:** allow selected FG damage hooks to change results before review. [Compatibility example and limits](#damage-roll-hook-compatibility). | GM-controlled campaign option. |

**Auto Apply** is a separate personal panel checkbox: **checked (default)** applies damage when the roll lands; **unchecked** leaves results pending for review, manual rerolls, Undo or x2 before Apply. On a targeted panel, clicking **Roll** saves the choice locally for this campaign only if it differs from the saved value. Merely toggling the box does not save it. The next panel restores that saved choice; the demo leaves results open for practice.

### Edit a damage die by hand

1. Ask the GM to enable **Manual Dice Entry** for the hit. Uncheck **Auto Apply** before clicking **Roll**.
2. In the results section, right-click the die you want to change and choose **Edit Result**.

   ![The Edit Result menu on a rolled d8](docs/screenshots/manual-entry-menu.png)

3. Type the new value in the box over the die. For a d8, enter a whole number from **1 to 8**. Press **Enter** to save it or **Esc** to cancel.

   ![A value of 5 typed in the box over the d8](docs/screenshots/manual-entry-value.png)

On Enter, DWB updates the pending damage total and reports the old and new values privately to the GM and roller. Manual edits leave the reroll count unchanged. Click **Apply Damage** when you're ready.

### Damage roll hook compatibility

**Compatibility** runs selected FG `damage` hooks before DWB shows the results. For example, when Improved Critical 10.2 maximizes the PC's normal weapon die, a critical longbow roll of `2 + 3 + 4` becomes `8 + 3 + 4`. Rerolls recompute from the retained dice. Apply uses the accepted result.

Other extensions can have unexpected effects in this mode. DWB handles changes to die values and fixed damage. If a hook adds, removes or reorders dice or damage clauses, DWB may reject the result and show an error. Try **Compatibility** in a test campaign with **Auto Apply** off so you can review the result.

## Open a damage panel

1. Target a creature and make a weapon or cantrip attack, or have the target
   roll a save against a damaging cantrip.
2. A hit or failed save creates a damage request. With **Ask GM**, the GM resolves
   late modifiers and clicks **Confirm HIT**. **Cancel** dismisses the request.
   With **Automatic**, the panel opens without this confirmation.
3. Adjust damage and click **Roll**. With **Auto Apply** checked, damage is applied
   as soon as the dice land. Uncheck it before rolling to review the result first.

![Confirm HIT explains already-spent ammunition](docs/forge/images/confirm-hit-ammo.png)

The GM chooses **Ask GM** or **Automatic** under **Options → Damage Workbench →
Confirm hits before damage adjustment**.

- **Ask GM (default):** require GM confirmation before the owner's damage panel opens, allowing late modifiers to be resolved first.
- **Automatic:** open the panel without separate GM confirmation. This does not automatically apply damage; **Auto Apply** is a separate panel checkbox.

This is a GM-controlled campaign setting, saved with the campaign across reloads. The other Settings entry, **Use Damage Workbench (this user)**, is a local preference described below. DWB registers no other Settings entries.

You can also use a cantrip's **Damage** action directly: activate it with a target
selected, or drag it onto a creature. A drop does not require selecting that
creature first. The selected damage action is retained; an existing pending
request for the same action and target is reopened. A damage action activated
without a selected or drop target follows the classic FG flow.

For save-based cantrips, a successful save normally produces no DWB request.
Directly using Damage is a separate action; it does not make a new attack or save.

Tracked ranged weapons use the 5E weapon's ammo counter. If the attack already
spent the shot, including on a miss, the counter keeps that use. If counting
is deferred to the Workbench, only applying damage spends the shot. Roll and
Undo leave ammo alone. The GM's confirmation panel shows what Cancel means for
that shot. Cancel dismisses the damage request and leaves the ammo counter as is.

## Choose whether to use DWB

Each user can change **Options → Damage Workbench → Use Damage Workbench
(this user)** during play. The default is **On**. The choice is saved on that
user's computer for the campaign and sent to the GM immediately. It takes effect
for subsequent actions.

**Off** uses the classic FG workflow and dismisses unconfirmed DWB requests.
An already prepared or rolled panel remains available to finish or reopen.
For an online character owner, their preference is used; for unowned characters
or characters whose owner is offline, the GM's preference is used.

## Adjust damage types and dice

Each damage type has its own box (DTZ). The attack name is beside **Critical**.
The lock in the top-right toolbar starts locked. Click it to edit the **damage
type list**; dice can be dropped and edited while the list is locked.

| Action | How to use it |
| --- | --- |
| Add a damage type | Unlock, click **+**, then choose a type from the dropdown. |
| Change a type | Unlock and use its dropdown. A type cannot repeat in the same section. |
| Remove a damage type | Unlock and click its red trash button twice. |
| Add dice | Drag desktop dice into the desired type box. |
| Add a damage action | Drop the action anywhere in the unrolled panel. |
| Select dice | Click dice in one type box. Click again to deselect. |
| Move dice | Drag the selected dice into another type box. |
| Delete dice | Right-click a die and choose **Delete dice**. A selected group is deleted together. |
| Delete with a shortcut | **Ctrl + left-click** a die to delete it or its selected group. |
| Change a fixed bonus | Edit the number directly, or use **Ctrl + mouse wheel** over it. |
| Scroll horizontally | Use the vertical mouse wheel over the boxes or dice, or drag/click the bottom scrollbar. |

An open damage-type dropdown scrolls within its own list. Dice stay sorted from
the smallest die type to the largest; results preserve their order.

**Critical** separates Critical and Non-critical damage. Eligible Critical dice
are doubled; fixed bonuses are not. Put dice in **Non-critical** if they should
not be doubled. Turning Critical off merges the sections; turning it on again
classifies the current dice as eligible for critical damage.

**Magical** starts from the original action and can be toggled before rolling.
Later drops do not change it automatically. Choose a damage type for every box
before rolling.

![Unlocked Critical and Non-critical damage types](docs/screenshots/damage-types-critical.png)

With the list unlocked, use each section's **+** to add a type and its dropdowns to change types.

## Automatic rerolls

Before rolling, right-click a die and choose a threshold under **Reroll if lower or equal than**. **No auto reroll** is selected by default. Choices run from 1 to one below the die maximum; dice larger than d20 have no auto-reroll menu. Larger dice group choices into number ranges to fit FG's menu limit. Reopening the menu marks the current selection.

A result at or below the threshold is rerolled **once** by FG's native dice engine; the second result stands. For example, `r2#1` rerolls 1s and 2s once. Dropped native reroll metadata is imported automatically, including repeated `rN` mode when present. Marked dice use a distinct setup color; dropped colors/skins and native result colors are retained. **Save** also preserves the threshold.

Hover a result die to see its discarded automatic-reroll attempts. Only the retained value contributes to damage.

![Automatic reroll results with x2 enabled](docs/screenshots/auto-reroll-results.png)

This example retains 12d6 for a raw total of 58; x2 shows 116 on Apply. The demo cannot apply damage.

## Add Smite, Sneak Attack and other damage effects

Drop an effect action from the character's Actions sheet, or an effect entry,
into a targeted panel before rolling. DWB adds matching **DMG** components,
including damage types. You add these bonuses yourself; DWB does not offer
automatic class-feature suggestions.

| Effect text | Added damage |
| --- | --- |
| `Sneak Attack; DMG: 2d6 weapon;` | 2d6 using the weapon's damage type. |
| `€ Improved Divine Smite; DMG: 1d8 radiant, melee` | 1d8 radiant for a matching melee action. |
| `$ Divine Smite (lvl 1); DMG: 2d8 radiant, melee; IFT: TYPE(undead, fiend); DMG: 1d8 radiant, melee` | 2d8 radiant against a humanoid, or 3d8 against a fiend/undead, for a matching melee action. |
| `Branding Smite (Caster); (C); DMG: {_[UPCAST]+2_}d6 radiant` | With UPCAST=2, 4d6 radiant. Drag the caster's actual effect action so its upcast value can be resolved. |

Conditions such as **IF/IFT**, **ELSE**, target type and melee/ranged filters
are evaluated for the current attacker and target using the installed effect
system. If an upcast expression cannot be resolved, the drop is rejected.
Conditions are checked on drop; remove the added damage and drop the effect
again if the relevant situation changes.

Added dice remain editable and removable. Dropping an effect does not add it to
the combat tracker, spend spell slots, or start concentration. Manage those
through the character's normal spell/effect controls.

## Roll, reroll, Undo and Apply

**Auto Apply** starts checked beside **Roll**. Uncheck it if you want to review
each die, reroll, undo the throw, or use **x2** before applying. Clicking **Roll**
saves the choice on your computer for this campaign and restores it in the next
damage panel. The demo always leaves the results open for practice.

**Roll** throws the dice. Ordinary player throws and rerolls are visible to other players, even when **Chat: Show GM rolls** is Off. GM throws still respect that GM setting; explicit secret/tower throws stay private. **Chat: Show results to players** (On, Off, Friendly or Friendly only) continues to govern native target-outcome messages separately. In manual mode, results appear in separate boxes below the original dice until you click **Apply Damage**.

In manual mode, each accepted Roll or Reroll shows the dice and their total in chat with **PENDING APPLY**. When damage is applied automatically or manually, chat shows the native damage-roll card. Anyone who can see the throw can see the total. Secret or tower throws go privately to the GM and the roller. Target defenses can change the damage actually taken.

Double-click a result die and confirm to **reroll** it. You must use the new
result: you cannot restore that die's previous value. The prompt shows the
character's reroll count for the current combat turn. This is a counter, not automatic enforcement of feat eligibility or once-per-turn limits such as Piercer.

**Undo** discards the entire throw and returns to dice setup, including after
a reroll. Use it when you chose the wrong dice and want to prepare damage again.
The turn's reroll count is retained. Each Undo sends the discarded dice, values, damage types and total to **the GM and the undoing player only**.

**x2** sits to the left of Apply and starts off. Turning it on doubles the amount shown on Apply without changing the dice results. It uses native damage multiplication, so target resistance/immunity still apply normally. This is a per-request choice and is not stored by Save.

**Apply Damage** publishes the accepted results and applies damage to the target.
The panel shows raw damage; resistance, immunity and other target defenses may
reduce damage actually taken. Supported native **ABSORB** effects also resolve through FG; DWB does not implement a separate absorption system. The pending DWB request ends after Apply.

![Critical damage results with x2, Undo and Save](docs/forge/images/damage-results-x2.png)

The setup stays above the results. This synthetic targeted example has a raw total of 20; **x2** changes Apply to 40 without changing the dice.

## Close and reopen a panel

Closing with **X** does not apply damage. Every close before Apply adds a reminder
and reopen link to **your chat only**. Click the link, or use `/dwb`, to reopen
pending damage. Unrolled edits are retained when you reopen it.

Pending panels and rolled results last for the current session. Reloading or
restarting clears them; finish pending damage before doing so.

## Save a damage layout

**Save** is available before and after rolling. Enter a name and drag the named
handle into **Quick Actions**. This saves the layout, not rolled results.

Drop the saved layout into an unrolled panel, or activate its Quick Action while
an unrolled panel is open, to replace that panel's entire layout. Activating a
layout without an open panel only displays a usage message.

![Name the damage layout and drag its handle into Quick Actions](docs/screenshots/save-layout.png)

## Chat commands

| Command | Action |
| --- | --- |
| `/dwb` | Reopen pending damage. |
| `/dwb on` | Enable DWB for this user. |
| `/dwb off` | Use classic FG actions for this user. |
| `/dwb demo` | Open an example panel without a target. You can try Roll and Undo; Apply is disabled. |

Current targeted screenshots and the startup announcement were captured with v0.3.10; older demo examples are retained above. v0.3.11 changes packaging and version metadata only.
