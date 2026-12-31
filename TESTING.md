# Verification record — 2026-11-20

This record covers v0.3.11 and retains earlier verification history. The tables distinguish executed tests from
items that still require acceptance testing. Tests use a separate local sandbox.

## Current acceptance summary

The v0.3.12 **Damage roll hooks (Advanced)** option was checked with the
installed Improved Critical 10.2 Lua script and the local CoreRPG clause
helpers in a Lua 5.1 fixture. With PC damage modifiers on and normal weapon
dice maximized, a critical longbow roll of `2 + 3 + 4` was 9 without the
additional hooks and 15 with them. Rerolling the critical die to 7 produced
19 while retaining the original weapon roll of 2. A synthetic doubling hook
verified that recalculation starts from the retained dice and that Apply
dispatches the displayed roll without invoking the hook again. A hook that
removed a die was rejected. The fixture substituted the FG runtime and
health dispatch.

On Fantasy Grounds 5.1.20 with 5E/CoreRPG 2026-10-06, a separate local GM
sandbox loaded both extensions. A targeted longbow critical in Default
mode rejected an out-of-range value, canceled the edit on Esc, recorded a
valid d8 edit from 1 to 8, and dispatched 18 damage as shown in the panel
and chat. The synthetic training target did not have a meaningful HP
record for checking remaining wounds. After the input field was corrected,
a second native run verified direct entry (2 to 7, panel total 9 to 14).
The native harness also verified the Improved Critical 10.2 hook result
of 15 from the original 9. All 32 automated tests passed. A connected
player session and Improved Critical 10.4 remain unverified for v0.3.12.

The two Manual Dice Entry guide images were taken from the local FG 5.1.20
QA panel. Each image is cropped to the relevant result dice. The pointer
and automation halo were moved outside the crop before capture.

The v0.3.11 release changes only packaging/build validation and version metadata.
The live runtime/UI checks and screenshots below were captured with v0.3.10.
The release extension packages the unchanged MIT license as LICENSE.txt and all
22 entries pass the Forge file-extension allow-list; source archives retain LICENSE.

Read this section before the historical records below. Older statements about
unverified ownership or removed menus describe their named revisions, not the
current release.

- All **31 automated tests** pass, including the native attack-wrapper regression
  for string-valued ammo metadata and the correct full-leaf-path DB.getValue signature.
- Live testing reproduced a ranged-attack error in v0.3.9: the weapon path was
  passed to the node/field overload of DB.getValue, returning a string default.
  v0.3.10 reads `<weapon path>.ammo` and normalizes serialized before-count metadata.
  The remaining ammo reads use actual DB nodes; no ammo DB.setValue calls were added.
- The final candidate was loaded in a separate **Damage Workbench QA 0.3.10**
  package selected only in Damage_Workbench_Sandbox. Its runtime files match the
  release candidate; only the extension display name differs. No test harness is
  included. The shared released extension and real campaign selection were untouched.
- FG Unity **5.1.15 (2026-10-28)**, native CoreRPG/5E **2026-10-06**, BCE Gold
  **7.17**, Advanced Effects **8.0**, Equipped Effects **1.101**, Requested Rolls
  **2.22.2**, Table Tools Portal and 5e Undo Last **1.4.2** were loaded.
- Native Demo longbow attacks now land without the comparison error. The live
  Confirm HIT panel displays the already-spent-ammo Cancel notice without clipping.
  The prepared panel contains 1d8 + 2d6 Sneak Attack + 6 and opens with Auto Apply checked.
- Turning Critical on and rolling manually produced exactly **2d8 + 4d6 + 6**,
  six retained dice, with raw total **20**. x2 displayed **Apply 40 Damage**.
  Undo logged the discarded six values and raw total, then returned to setup.
  A second throw totalled **35** and native Apply published the same dice and total.
  This live critical check toggled Critical after a hit; it was not a natural-20
  attack. Natural-20 routing was observed in v0.3.9 without Sneak Attack; the
  critical Sneak Attack preparation path is also covered by automated/native Lua tests.
- A fresh localhost player connected as the existing sandbox owner. GM approval
  opened the panel on that client. The player's previously saved Auto Apply **off**
  preference survived a full process restart. Its manual 2d6 + d8 + 6 throw totalled
  **19** in both GM and player chat. Player Undo sent the same three discarded
  values and total to the GM and owner. With Auto Apply switched on, a new throw
  applied **13** automatically and closed the panel; both chats showed 13.
- The saved sandbox counter ended at **6** for six attack-button activations,
  including the two earlier failing attempts and the final targetless shot.
  Roll, Undo and Apply did not add another ammo use. Target wounds were **457**
  before the accepted damage, and ended at **500**, capped at max HP: native
  chat reported the final 13-damage application exceeded remaining HP by 5.
  No new script errors occurred after the full-leaf-path correction.
- The already-spent Cancel notice was checked visually. Cancel's no-mutation
  behavior remains covered by automated tests; the last additional live shot
  was targetless after the native death/target-removal flow, so it did not
  create another approval request and was not a live Cancel acceptance check.
- Product images under `docs/forge/images` are native, cropped captures with a
  synthetic Demo Archer label. Pointer and automation halo were moved outside the
  captured panels; UI content was not redrawn. Auto Apply, x2 and the ammo notice
  are visible. Every Forge image is below 300,000 bytes. The separate cover is an
  AI-generated illustration, labelled as such, with its prompt retained.
- The fresh startup screenshot shows the v0.3.10 native red announcement and logo.

Remaining acceptance limits: inventory-stack ammunition integration, two separate
player clients observing one another and exclusion of other players from private Undo, simultaneous
owners/multiple targets, exhaustive 2014/2024 class-feature coverage, all optional
effect syntaxes/themes/scales and paid dice skins. Native weapon used-ammo counting
is distinct from removing arrows from inventory; Table Tools Portal is not an
inventory ammunition component. Earlier FG/ruleset versions are not a supported
baseline. Current compatibility statements do not claim those unexecuted tests.

## Historical verification

## 0.3.9 Auto Apply, ammunition and critical Sneak Attack

All 30 automated tests passed. The new tests cover the default and change-only
client preference, auto and manual Apply, repeated landing messages, invalid
results, Undo, and one ammo count per shot when one attack has multiple targets.
They also cover ammo already counted by the attack or damage handler and the
restoration of critical preview callbacks after an error.

A separate Lua integration check used the installed CoreRPG critical routine,
Better Combat Effects Gold's Sneak Attack routine, and the 5E ammunition
routine. A longbow with 2d6 Sneak Attack produced 2d8 + 4d6 on a critical and
retained its fixed bonus and effect die color. The native ammo routine advanced
the weapon counter and warned when it reached capacity. These checks simulated
the FG runtime.

A live Fantasy Grounds 5.1.15 host and player connected over localhost in the
sandbox. GM confirmation opened the panel on the character owner's client.
The first longbow shot opened with Auto Apply checked, applied 10 damage after
Roll, and displayed the same total in GM and player chat. On a natural 20,
the player unchecked Auto Apply. The result waited for manual Apply and showed
two d8s plus one fixed +6 for a total of 20 in both chats. The next panel opened
with the box still unchecked during the same connection. The sandbox target's
wounds increased from 427 to 457 after the two damage applications.

The weapon's used-ammo counter advanced once on each of three attack rolls,
including the shot with no damage applied, and did not advance again on Apply.
The two inventory arrow stacks remained unchanged at 20 and 134. The sandbox
loaded Table Tools Portal, which handles map portals. The inventory-backed
ammunition component was not exercised. The live critical test used the
weapon's dice only; the BCE Gold Sneak Attack check above used the Lua runtime.

The follow-up Cancel notice passed automated checks for ammo already spent,
ammo counted by another target of the same shot, and ammo deferred to Apply.
Cancel left damage and the ammo count unchanged in both cancel cases. The new
notice has not been checked visually in Fantasy Grounds.

## 0.3.8 roll totals and Apply audience

All 27 automated tests passed. Added checks cover Roll/Reroll chat totals,
fixed modifiers, immutable previous messages, public delivery without duplicate
owner copies, private GM/owner delivery, hidden GM delivery, and Apply callback
cleanup on both success and native-handler error. Unrelated native messages
retain their original recipients and secrecy. Existing x2 and once-only Apply
checks still pass.

An additional local integration check loaded createActionMessage and
ActionDamageD20.onRoll directly from the installed CoreRPG.pak into the Lua
test runtime (the third-party code is not bundled). With host REVL=off, the
actual native roll message was delivered publicly for a visible player throw,
and privately to the GM plus a non-secret addressed owner copy for a private
throw. Dice and modifier were retained, native notifyApplyDamage was called
once per invocation, and both temporary callbacks were restored. This checks
the installed native message pipeline with simulated chat delivery, not live
network rendering. No multi-client visual test was performed for this revision.

The native damage handler still applies damage and runs existing result hooks.
Only the roll message identified by this DWB request is rerouted; native target
defense/outcome messages keep their existing policy. Screenshot UI controls are
unchanged from the earlier examples; current guides describe the new chat output.

## 0.3.7 player dice visibility regression

The 0.3.6 physical-throw policy incorrectly reused SHRR (Show results to
players), which controls native result messages. A read-only check of the
reported campaign found REVL=off and SHRR=off; no campaign setting was changed.
Current installed CoreRPG source was checked on 2026-11-02: buildThrow assigns
rRoll.bSecret directly to rThrow.secret, while getShowResultToPlayer is a
separate result-message policy. The correction removes SHRR from physical
throw decisions and retains explicit secrecy, tower, hidden-source and GM
REVL handling.

All 25 automated tests passed. The new regression routes both initial throws
and rerolls to Alice with REVL off and every SHRR value (off/on/pc/pconly),
checks that bSecret is false, and fails if the result-message policy is called.
Existing tests retain GM hidden-roll and explicit secret/tower checks. The
native sandbox harness was updated to check the corrected policy; it was not
rerun for this revision. No multi-client visual acceptance test was performed.
Earlier 0.3.6 live-test observations below are historical, including the
incorrect SHRR-dependent visibility assertion now superseded by this fix.

## 0.3.6 visibility, Undo audit, automatic rerolls and x2

Twenty-four automated tests passed, including compilation of all Lua and inline
XML scripts. Added cases cover native per-die modes/skins after clause decoding,
once/repeated reroll metadata and saved layouts, context-menu choices through
d20 (and no menu on d100), selected-state markers, discarded reroll chains,
private GM/owner audit recipients and native x2 application without changing dice.

Executed `/dwbtest revision` in Damage_Workbench_Sandbox using FG 5.1.14
(2026-10-19), CoreRPG/5E rulesets 2026-10-06, and the existing third-party stack
(including BCE Gold 7.9). The test enables DWB temporarily and restores prior
DWB/REVL/SHRR options afterward. Only DWB Training Target receives test damage.

- Compared the visibility decision against FG's native Show results to players
  implementation for on/off/friendly/friendly-only.
- Intercepted Undo delivery and checked exact discarded results and the GM-only
  destination for a host-owned request. The separate GM/player recipient pair
  is covered by automated transport tests.
- Verified the native x2 button starts off, toggles on, and applies 14 damage
  from an unchanged d6=4 plus 3, through native ActionHealthD20.
- Exercised native die-context callbacks and saved-layout round trips.
- Opened the real right-click menu: reroll appeared above Delete, No auto reroll
  appeared first, values ran upward, and the selected threshold was marked.
  Selected 2 through the actual menu without console errors.
- Threw twelve real d6 with `r5#1`. FG inserted discarded attempts before each
  retained die. DWB accepted twelve retained results in the original order;
  its raw total of 58 matched FG's total. x2 then displayed Apply 116 Damage.
  A fresh run after the final menu changes also passed.

The new auto-reroll-results.png is a cropped native development-build capture
for this revision, with the pointer and automation halo outside the panel.
Older setup/save images remain examples from 0.3.4; startup-version.png explicitly
shows the 0.3.5 announcement example. Current version text is specified separately
in the guides. No UI content was redrawn in the new capture.

Remaining acceptance: observe throw visibility and private Undo delivery from
two separately connected player clients. Native repeated `rN` and every optional
paid dice skin were not separately exercised in a live client; their metadata
transport and repeated-chain handling are covered by automated tests.

## Documentation image cleanup

The Critical type-editing screenshot was retouched with image_gen to remove
the mouse pointer and blue automation halo. Visually checked that its labels,
dice, controls and overall layout remain represented. FG was not opened and
no runtime code changed.

## 0.3.5 load version and release documentation

Added a native FG extension announcement. The build rejects an announcement/
extension metadata version mismatch. English and Turkish
usage guides identify v0.3.5; the existing screenshots show the same UI in v0.3.4.
CHANGELOG.md starts at this release, with Unreleased reserved for future changes.
Seventeen automated model/compilation tests passed. The runtime includes a
transparent 40px chat logo; the guides include its 256px counterpart.
After a full FG restart, the sandbox chat visibly showed the logo and red
"Damage Workbench v0.3.5 loaded." announcement. A cropped capture is included
in both guides. A full restart refreshed cached announcement metadata.

## Native documentation capture — 0.3.4

On 2026-10-19, the current demo panel was opened in Damage_Workbench_Sandbox.
Pointer input worked after correcting a stale screenshot-state reference in the
automation session. The earlier input errors below describe previous attempts.

Observed the initially locked native toolbar, clicked it to unlock the type
list, and clicked Critical to separate eligible dice from the fixed bonus.
Clicked Roll and waited for native dice to settle: piercing 1+3=4, radiant
4+6+6+8=24, and the non-critical fixed bonus 5 produced a total of 33.
Setup and results occupied separate cards with Undo between them. Save remained
visible after rolling and opened the layout-name and draggable-handle dialog.
Cropped captures are embedded in both usage guides under docs/screenshots/.

This targetless demo intentionally disables Apply. It does not verify target
health changes, separate-player transport, pointer drag/drop or wheel panning.

## 0.3.4 compact results spacing

The upper card ends 12 pixels before Undo; a further 12 pixels separates Undo
from the results or critical section heading. The separate result cards retain
their existing size. The results height is 760 pixels without critical headings,
814 with them, instead of 874. Status and Apply/Save move up with the window.
Native demo visual acceptance is recorded above; the earlier Windows input
issue is recorded under 0.3.3 below.

## 0.3.3 compact layout and wheel panning

Seventeen model/compilation tests passed. The new scrollbar regression checks
linear drag movement, no drift with a stationary pointer, both travel limits
and forwarding wheel input to the panel. The native toolbar toggle supplies
theme frames/icons and starts locked; it edits only the damage-type list.
Confirm Hit uses 230 pixels for one row and grows with additional requests.
The edit panel is 520 pixels high, with Critical and context sharing a row.
Native pointer acceptance remains unverified: FG launched, but the control tool
returned `foreground window did not report a process id` on the My Campaigns
click. No campaign was opened or changed during this attempt. The native theme
appearance, wheel routing over live controls and track/disabled-thumb hit testing
still require in-app acceptance.

## 0.3.2 direct cantrip targeting

Sixteen model/compilation tests passed. New regression checks direct damage
with an explicit drop target, exact damage-action selection, native evalAction,
pending-request reuse, disabled-user bypass, untargeted fallback, committed-roll
bypass and client-to-host request metadata. Interception uses the native
onActionPostTargeting event, before effects and dice are consumed.
`/dwbtest directcantrip` was added for sandbox acceptance testing, but was not
executed: the Windows control tool returned `foreground window did not report
a process id` when attempting to open My Campaigns. Real pointer drag/drop and
separate-client execution of this change remain unverified.

## 0.3.1 user preference checks

Fifteen model/compilation tests passed. Preference coverage includes independent
Alice/Bob/GM values, owner routing, disconnect/reconnect synchronization queries,
immediate client option-change announcements and bypassing request creation for
disabled users. The option uses FG's native bLocal/CampaignRegistry storage.
Late automatic-open responses are ignored after the user switches Off.
Native `/dwbtest prefs` passed: Off kept the normal attack without queuing DWB,
On queued an approval, and switching Off removed unconfirmed approvals.
After `/dwb off` and `/reload`, the sandbox CampaignRegistry.lua contained
`OptDWB_ENABLED = "off"`. A post-reload in-app assertion could not be run:
the UI control tool twice returned `foreground window did not report a process id`
after refreshing the window binding. The sandbox was left with DWB Off.
A separate player connection remains unverified end to end.

## 0.3.0 current checks

Fourteen model/compilation tests passed. The older automatic-class-feature
cases were retired because feature inference and suggestions were removed.
A new regression ensures appended damage never moves manual Non-critical dice.

Native `/dwbtest suite` passed UI callbacks, effect drops and exact Apply:
- Native DMG parsing preserves weapon/radiant types and melee filters.
- Divine Smite adds 2d8 against humanoid and 3d8 against fiend/undead.
- Native ELSE, AND and inverted conditionals are evaluated.
- Native UPCAST=2 with `{_[UPCAST]+2_}d6 radiant` yields 4d6.
- The real effect drag decoder and host import path run without adding a CT effect.
- No automatic class damage or optional-damage suggestions are supplied.
- A 37-pixel scroll retains all control identities; track/drag callbacks work.
- Repeated unapplied closes call local chat only, with one reminder per close.
- Reroll → Undo → Roll → reroll → Apply retains Save and produces the same
  accepted panel/chat/native dice and 51 wounds.

Real pointer clicks on the horizontal track and dragging its thumb moved the
clipped cards continuously. Real top-right X produced the local reminder.
The old session-id shortcut did not resolve a native window data source; it was
replaced with an opaque session-link DB record containing only the request id.
No damage plan is persisted. The link mapping is cleared at reload and its
record is removed after Apply. Other users receive no closure chat message.
The updated native suite passed again, including opening the real chat-link
window class. Real pointer clicks on both the initial reference and the new
close reminder reopened the same unapplied panel with its edited layout.

Physical effect dragging from an Actions sheet and a separate connected player
client remain unverified; serialized native drag callbacks and evaluation were
executed with Advanced Effects, Equipped Effects and BCE Gold loaded. Older
verification sections below describe the version named in each section.

## Environment

Windows; Fantasy Grounds Unity 5.1.14 (2026-10-17); 5E and CoreRPG rulesets
2026-10-06. The Updater completed with 262 products up to date. All Fantasy
Grounds clients were closed while it ran.

Tests used a separate `Damage_Workbench_Sandbox` campaign with private character
copies and an explicitly named training target. The original campaign was not
opened or written by the test harness. Campaign content and console logs stay
private and are excluded from the package and source archive.

## Automated Lua/model tests

`python tests/test_model.py`: **17 tests passed**, using Lua 5.4 through lupa 2.8.

Coverage includes critical toggling and fixed-value redistribution, non-critical
dice, critical tags, Piercer's extra die, selection/move/delete, unique types,
blank-type validation, invalid results, irreversible rerolls, preset replacement,
declarative slot choices, unsupported-die rejection without partial imports,
native roll flags, feature precedence, duplicate-effect suppression, Blessed
Strikes cadence, Improved Divine Smite, Sneak Attack cadence and Surprised.
Every runtime, development harness and inline XML Lua script compiles.

## Actual Fantasy Grounds tests

| Test | Result |
| --- | --- |
| Load with only Damage Workbench | Passed |
| Load with Advanced Effects 8.0, Equipped Effects 1.100, BCE Gold 7.6, Requested Rolls 2.2.2 and 5e Undo 1.4.2 together | Passed |
| Native weapon attack queues GM approval | Passed |
| Confirm announces HIT and opens the adjustment panel | Passed |
| Closing and using the chat reference reopens session-only damage | Passed |
| Private animated 3D throw, results remain out of chat until Apply | Passed by UI observation |
| Damage-type 3D skin and green critical result dice | Observed |
| Undo restores the original editing state | Passed by UI observation |
| Confirmed single-die reroll updates total and disables Undo | Passed by UI observation |
| Fixed-value direct editing and die selection outline | Observed |
| Active native DMG effects enter the plan | Passed by native harness |
| Preview leaves single-use effects intact; Apply consumes them | Passed by native harness |
| Blessed Strikes selected from Abilities, suppresses Divine Strike | Passed |
| Blessed Strikes blocked until next own turn, then resets | Passed |
| Improved Divine Smite added to melee weapon | Passed |
| Failed damaging-cantrip save creates magical plan | Passed |
| Native natural critical state survives preparation | Passed |
| Resistance and immunity: 10 raw becomes 6 actual wounds | Passed through native damage application |
| Critical immunity removes critical dice before resistance | Passed; expected 4 wounds |
| Duplicate Apply dispatches native damage once | Passed |
| Saved layout cannot reuse a spent turn-limited feature | Passed |
| Saved Divine Smite validates slots at Roll, spends one at Apply | Passed |
| Actual window save/drop/hotkey callbacks with serialized drag records | Passed |
| Callback preset replacement includes critical, magical and all zones | Passed |
| Preset activation without an open panel only prints usage | Passed |

The native deterministic suite temporarily replaces the 3D throw with values of
2 and routes the asynchronous damage notification synchronously into the real
native damage handler. Both functions are restored even if an assertion fails.
This checks damage arithmetic and hooks; it does not replace the separate real
animated-dice checks above.

Reproduction: create a fresh private sandbox with `tools/sandbox.py`, build with
`--test-harness`, enable it in that sandbox, then run `/dwbtest suite`,
`/dwbtest ui` and `/dwbtest exact`. Never distribute or enable that development package for live play.
The commands refuse to operate without the explicitly named training fixture.
Release packages exclude the harness entirely.

### 0.1.1 UI correction checks

The 14 model/compilation tests still pass. In the actual FG sandbox, the window
callback suite also passed with the DTZ edit lock closed: dropping dice over a
fixed-value cell adds dice without changing the fixed modifier, and dropping
over the dice list routes into that DTZ. Native window-menu close buttons and
inventory add/delete templates replace the custom text buttons. Padding and
vertical centering of the green add icon were checked in the running UI.
These callback checks do not certify physical mouse delivery by the Windows
automation tool; that limitation listed below still applies.

At the end of the earlier 0.1.1 work, all 33 recorded top-level source-campaign
file hashes matched that run's initial baseline. This historical check does not
cover the user's subsequent manual campaign testing.

### 0.2.0 correction checks

The 17 model/compilation tests include stable die ordering, canonical accepted
values, compact group widths with independent add buttons, and connected
selection segments. In the actual FG sandbox with all six extensions enabled,
`/dwbtest exact` passed: mixed d6/d8/d20 dice, critical copies and a single-die
reroll produced identical individual accepted/native/chat values and a total of
51; native wounds also increased by 51 on the undefended target. No post-roll
handler ran a second time at Apply. The existing native suite passed again,
including resistance, immunity, critical immunity and resource consumption.

The UI callback suite confirmed that Magical preserves the exact DTZ control
instances, dice drops work with type editing locked, selected dice move, and
presets replace the entire layout. FG reserves the right button for its context
menu; deletion uses its native Delete dice menu, not a fabricated button-2
click event (button 2 is the middle button).

See the [FG control API](https://fantasygroundsunity.atlassian.net/wiki/spaces/FGCP/pages/996644833)
for that mouse-button boundary. Release packages exclude the development harness.

Physical pointer checks in the running 0.2.0 UI also passed: the die context
menu shows Delete dice without Close Window and deletes a die; adjacent selected
dice form one continuous highlight; the eight-row dropdown scrolls internally
without shifting the card; Critical and Non-critical have external headings
and small centered add icons. A real animated critical throw displayed separate
upper dice and lower result frames aligned in the same columns, with Undo in
the gap. The themed top-right X closed the panel successfully.

## 0.2.2 context menu restoration

Restored Delete dice on setup die faces at radial menu slot 6, with the native
onMenuSelection callback routed to selection-aware deletion. Result dice and
fixed values do not register this menu. No additional confirmation is shown.
The 17 model/compilation tests passed. The native UI harness now exercises the
menu callback rather than calling panel removal directly; this updated harness
has not yet been run inside FG. Earlier 0.2.1 menu removal notes are historical.

## 0.2.1 correction checks

The 17 model/compilation tests passed again. Native `/dwbtest ui` additionally
invoked the real combo's `onOptionClicked` for poison and fire while Critical
was enabled. The DTZ host and dropdown remained alive until the callback
completed. Real pointer selection of both poison and fire in a newly added
Critical DTZ also passed with no console errors. The earlier error was caused
by rebuilding the panel inside the native combo's selection callback; native
code then tried to hide a control whose Lua context had already been destroyed.

Native `/dwbtest exact` passed the reroll → Undo → Roll → reroll → Apply flow.
Undo clears the whole result set and returns to setup, preserves the turn's
reroll count, and does not restore a prior individual die value. The result
screen's Undo is enabled and Save is visible and opens its dialog. Accepted
panel/chat/native values and 51 wounds still match.

The requested direct right-click delete is **not implemented**. The native
control engine consumes the right button before invoking Lua click handlers.
A scoped hover/button-state attempt did not detect stationary right clicks and
was removed. No application binaries were changed. The Delete dice menu was
removed as requested; Ctrl + left-click provides immediate die/selection deletion.
That fallback's physical modifier-plus-pointer delivery is not verified by the
automation tool. The underlying selection deletion is covered by native tests.

The preceding 0.2.0 menu observations describe that older build only.

## Remaining acceptance coverage

- Physical drag-and-drop into Quick Actions, from the hotbar into a panel, and
  between die cells. The Windows automation tool delivered no effective drags,
  including the application's own window-title drag. Callback behavior passed;
  mouse delivery and persistence across a restart have not been verified.
- A separate connected player client, owner disconnect/reconnect, simultaneous
  owners and several targets. Host-local ownership was tested; OOB transport is
  implemented but has not been verified end to end with a second client.
- Every BCE conditional syntax and paid Automated Effects data package, equipped
  item activation changes, all reroll/minimum/maximize effects, concentration,
  wards and Undo reversal. Combined loading and the native DMG/defense examples
  passed; that is not a claim of exhaustive extension compatibility.
- Other themes, UI scales, 240-die/28-zone limits and custom dice skins.
- Manual checks of zone-delete confirmation cancellation, Ctrl-wheel and
  overflowing dice lists. The type dropdown's internal scrolling was verified.

## Known implementation boundaries

Optional class damage is supplied through active effects or explicit drops;
there is no feature-name inference, suggestion dropdown or automatic slot spend.
Dropped effect conditions are sampled at drop time for the pending target.

The panel displays standard native 2D die icons; the 3D throw uses configured
damage-type skins. Full skin artwork inside editing/result cells is not
implemented. Horizontal navigation uses a continuous scrollbar and wheel.
The current UI uses a labelled Magical toggle rather than a checkbox glyph.

Pending plans and reroll counters are in memory and reset on reload. Only opaque
request ids for native chat links are stored in temporary DB records.
Single-use effect expiration is deferred, but arbitrary third-party callbacks
that mutate other state during modifier calculation cannot be made transactional
by this extension. Effects changed after preview require a fresh action.

The panel permits manual damage editing and is not an anti-cheat system.
Spell slots and concentration for manually dropped effects remain in the normal
character action workflow. Targets must retain their native combat-tracker health link.
