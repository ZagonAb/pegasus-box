# Contributing translations to Pegasus Box

Original theme: **Gonzalo Abbate (ZagonAb)**.  
Multilingual implementation contributed by **Sergio Silvestri (neocronos666)**.

## Current language status

| Code | Language | Status |
| --- | --- | --- |
| en | English | Human-tested |
| es | Español | Human-tested |
| pt | Português | Human-tested |
| fr | Français | AI-assisted draft, awaiting human review |
| de | Deutsch | AI-assisted draft, awaiting human review |
| it | Italiano | AI-assisted draft, awaiting human review |

A human application test is not necessarily a linguistic audit by a native speaker.

## How to contribute

1. Copy English entries in `i18n/translations.js` and translate the **values** while keeping keys and placeholders (`{0}`, `{1}`) unchanged.
2. Register a language code, display name, and optional tested flag icon in the `languages` list in `CollectionsPanel.qml`.
3. Verify menu and filter controls, game details, translated notifications, exit confirmation, and persistence after restart.
4. Submit a PR that states the language, whether AI assisted, and whether a human or native speaker has tested it.

The menu's internal identifiers (such as `All Games`, `Favorites`, `Last Played`) must remain unchanged. Translate only their visible labels. Game titles and descriptions depend on external game metadata and are not translated by this theme.

The picker and exit controls intentionally avoid modal QtQuick Controls dialogs, since a previous variant caused input focus to remain blocked when dialogs were dismissed in a tested Pegasus Frontend configuration. The native settings menu remains accessible using Esc/Back from the collections screen.
