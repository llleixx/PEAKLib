# Improve ModConfig navigation and search

## Summary

ModConfig now lists mods vertically below the search box. In the example below, all 13 mods fit on screen. The horizontal tabs are still available for switching sections.

| Before | After |
| --- | --- |
| ![Horizontal tabs with only a few mod names visible](https://raw.githubusercontent.com/llleixx/PEAKLib/315314a0cbf7b4bf0c3ff20792b2c5a32f65cda0/before.png) | ![All 13 mods visible with Free Fly selected](https://raw.githubusercontent.com/llleixx/PEAKLib/315314a0cbf7b4bf0c3ff20792b2c5a32f65cda0/after.png) |

## Search behavior

- **Find a mod.** When the selected mod's name matches every term, the sidebar filters the list and the right pane keeps its section tabs. If you are already on that mod, the controls and scroll position stay in place.
- **Find a setting.** When the query also needs a section or setting name to match, the right pane groups editable results by section. The sidebar shows the number of matching settings in each mod.

| `FREE_fly` keeps the Movement tab open | `freefly speed` finds four settings in two sections |
| --- | --- |
| ![Free Fly with Movement selected and all section tabs available](https://raw.githubusercontent.com/llleixx/PEAKLib/315314a0cbf7b4bf0c3ff20792b2c5a32f65cda0/navigation-name.png) | ![Speed controls and movement settings grouped by section](https://raw.githubusercontent.com/llleixx/PEAKLib/315314a0cbf7b4bf0c3ff20792b2c5a32f65cda0/navigation-groups.png) |

Search checks mod names, section names, setting keys and display names. Terms can appear in any order and match different fields of the same setting. Matching ignores case, spaces, underscores and hyphens. Descriptions and values are excluded. The type filter applies throughout.

## Clearing search

**Clear keeps the current mod**, whether you picked it or the search selected it automatically. For grouped results, ModConfig opens the section you last edited, keeps the current section if it matched, or falls back to the first matching section. If the search returned no results, clearing it returns to the pre-search selection when the active type filter allows it.

| Search for `speed` in Free Fly | Select Free Ghost, then clear the search |
| --- | --- |
| ![Three mods match speed, with Free Fly selected](https://raw.githubusercontent.com/llleixx/PEAKLib/315314a0cbf7b4bf0c3ff20792b2c5a32f65cda0/search.png) | ![The full list returns and Free Ghost stays on Movement](https://raw.githubusercontent.com/llleixx/PEAKLib/315314a0cbf7b4bf0c3ff20792b2c5a32f65cda0/navigation-clear.png) |

## Review guide

1. [Fix tab visibility and selection](https://github.com/llleixx/PEAKLib/commit/dd2f7de1bd30d3c453e62ff501722fd1b8641c90) when filters change or only the first mod matches.
2. [Move mod navigation to the sidebar](https://github.com/llleixx/PEAKLib/commit/bf60fdc1f93c5b4a208219ef35d3b4b3ddc602d9) using the existing scrolling and tab components.
3. [Add multi-term search](https://github.com/llleixx/PEAKLib/commit/32ee8a86b817458956a7078228591a3dcb831f36) across mod, section and setting names.
4. [Choose the results view and preserve navigation](https://github.com/llleixx/PEAKLib/commit/66e16845362f4e72f3896e71c1757620946bf26a) with match counts, a clear button, empty states and a 150 ms debounce.

Only ModConfig changes. Public APIs, configuration files, dependencies and package versions are unchanged.

## Testing

- Built each commit in Release on Windows with .NET 10. The latest build had no warnings or errors.
- Passed 55 local matcher checks and 19 in-game checks on the latest revision using an isolated BepInEx profile. These covered name-only and mixed queries, manual and automatic selection, edits across sections, clearing with and without matches, type filters, scrolling and reopening the menu.
- Captured the screenshots at 2560 × 1600. Also checked the sidebar layout at 1600 × 900 and 2100 × 900 before the final search behavior change.

The test profile logged the same FreeFly and ItemSpawnerEnhanced input initialization errors on startup as the baseline. The menu checks passed. The pause menu, Controls shortcut, physical gamepad navigation, interactive rebinding, conflict warnings and live plugin reload still need manual verification.
