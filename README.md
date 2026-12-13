# Chess.com → Lichess Import

> A Tampermonkey userscript that adds a one-click "Lichess Import" button to the Chess.com sidebar, automatically extracting the current game's PGN and opening it on Lichess.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Tampermonkey](https://img.shields.io/badge/Tampermonkey-compatible-blue)](https://www.tampermonkey.net/)

---

## Why This Exists

Analyzing a Chess.com game on Lichess requires manually downloading a PGN, navigating to Lichess, and uploading it. This script eliminates that manual copy-paste flow.

## Installation

1. Install [Tampermonkey](https://www.tampermonkey.net/) for your browser.
2. Open [Install Chess.com → Lichess Import](https://raw.githubusercontent.com/Puhhh/chesscom-to-lichess-import/main/chesscom-to-lichess-import.user.js) and confirm in Tampermonkey.
3. Open a Chess.com game or analysis page to use **Lichess Import**.

## Updating in Tampermonkey

If you installed version 2.1.3 or earlier by pasting the script into Tampermonkey, open the installation link above once and confirm the update to your existing script.

To check for a new version, open **Tampermonkey → Dashboard → Installed userscripts** and click **Last updated** in the script's row. Tampermonkey can also check on the schedule configured under **Settings → Userscript Update**.

## How It Works

The script inserts a **Lichess Import** button above the Search entry in the Chess.com left sidebar. The button is only shown on `/game/*` and `/analysis/*` pages. It handles two scenarios automatically:

**Scenario 1 — Share icon** (live games and most game pages)

The script clicks the Share icon in the sidebar, waits for the Share dialog to open, selects the PGN tab, reads the PGN text, and closes the dialog.

**Scenario 2 — Analyze → More → Share game** (Game Review and analysis pages without a Share icon)

The script clicks the Analyze button, then the "..." (more) button in the game controls, then the "Share game" menu item, and reads the PGN from the resulting dialog. It supports the current Game Review controls without `data-cy` attributes as well as the previous layout. The new control lookups skip hidden or disabled buttons.

Both paths save the extracted PGN in userscript storage, open `https://lichess.org/paste`, then submit Lichess's own import form from that Lichess tab. This avoids Chess.com's cross-origin form restrictions. The Lichess API import endpoint is not used because current Lichess API documentation shows it as token-authenticated.

## Compatibility

| Browser | Extension |
|---------|-----------|
| Chrome / Chromium | Tampermonkey, Violentmonkey |
| Firefox | Tampermonkey, Violentmonkey, Greasemonkey |
| Edge | Tampermonkey, Violentmonkey |

The script uses `GM_addStyle`, `GM_setValue`, `GM_getValue`, `GM_deleteValue`, and `GM_openInTab`, which are available in Tampermonkey and Violentmonkey. Greasemonkey 4+ supports similar APIs but is less tested.

## Features

- One-click PGN extraction and import — no manual download needed
- Handles both Share icon and Analyze→Share flows automatically
- Button blends into the native Chess.com sidebar design
- Keyboard accessible (`focus-visible` outline, proper `disabled` state)
- No API tokens and no login required; PGN is stored only temporarily while opening the Lichess tab
- Uses Lichess's public import form instead of a token-authenticated API call
- Avoids cross-origin form submission from Chess.com by completing the import on `lichess.org/paste`

## Troubleshooting

If the button does not appear, confirm you are on a Chess.com `/game/*` or `/analysis/*` page. The script intentionally hides the button on other pages.

If the script reports that PGN was not found, Chess.com may have changed the Share dialog or menu selectors. Re-test both the Share icon path and the Analyze → More → Share game path before changing selectors.

If Lichess opens but does not import the game, confirm the userscript is allowed to run on `https://lichess.org/paste`. Then paste the same PGN into <https://lichess.org/paste>. If manual import also fails, the extracted PGN is invalid or Lichess rejected it.

## Disclaimer

This is an unofficial tool with no affiliation with Chess.com or Lichess. Use it for your own games only — it is not intended for bulk import or scraping. Use at your own risk.

## Contributing

Pull requests and issues are welcome. Keep in mind that Chess.com redesigns can break the CSS selectors and DOM traversal this script relies on — if something stops working after a Chess.com update, a bug report or fix PR is the fastest path to a repair.

To contribute:

1. Fork the repository.
2. Make your changes in `chesscom-to-lichess-import.user.js`. Increase `@version` when publishing a script update so Tampermonkey can detect it.
3. Test on both `/game/*` and `/analysis/*` pages, covering both share scenarios.
4. Open a pull request with a clear description of what changed and why.

## License

MIT © [Aleksei Blinov](https://github.com/puhhh)
