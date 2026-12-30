Baganator Refresh Button v0.9.4 — WoW Forever
================================================

Built from https://github.com/jeremyregnerus/BaganatorRefreshButton
(main, v0.9.2). This package does not change GitHub directly.

NEW: Two more assignable hotkeys (existing Refresh is unchanged)
  Refresh       Clear Recent items and rebuild the Categories layout, including
                empty-slot placeholders, without closing bags or sorting items.
  Change Layout Toggle backpack between Categories and Single Bag. Leaves the
                bank view setting unchanged. (/bgrlayout)
  Sort          Performs exactly the backpack's visible Sort-button left-click,
                using Baganator's configured sorting method. (/bgrsort)
                The backpack must be open for this action.

All three appear under Options > Keybindings > Baganator Refresh Button.
The existing Refresh binding identifier is unchanged so assigned keys remain.

Original features retained:
- Native Baganator button template, gold refresh icon and hover/pressed styles.
- Button remains to the left of Sort or Transfer, with bank avoidance.
- Persistent /bgrgap override; /bgrgap 0 remains saved in SavedVariables.
- Existing manual Refresh and clearing the Recent category.
- /bgrrefresh, /bgrr, /bgrdebug, /bgrtest, /bgrgap commands.
- No automatic vendoring/loot refresh.

Installation:
1. Exit WoW completely.
2. Replace Interface/AddOns/BaganatorRefreshButton with the contained folder.
3. Restart WoW and assign Change Layout and Sort in the keybinding options.

Test commands:
  /bgrlayout  Toggle only backpack's Categories / Single Bag.
  /bgrsort    Same action as clicking backpack Sort.
  /bgrr       Existing Refresh action.

Implementation notes:
- Uses Baganator's existing config command for bag_view_type, so its normal
  setting-change notifications handle layout updates.
- Uses the existing visible backpack Sort button's Click handler, respecting
  user-selected sort modes and third-party sorting implementations.
- Untested in the live Forever client; please verify in-game.
