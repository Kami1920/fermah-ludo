# FERMAH — Ludo × KERNEL

A browser-based, four-player Ludo game with a Web3-inspired visual identity and an optional KERNEL price-prediction mini-game. You play as Green against three local AI opponents.

## Play

- Open [index.html](./index.html) in a modern browser, or enable GitHub Pages for this repository.
- Roll the dice, release pawns on a six, capture opponents, and move all four pawns to the finish.
- Landing on a KERNEL tile lets you make a BTC, ETH, or SOL UP/DOWN prediction using virtual points.
- KERNEL rounds run in the background while the Ludo match continues.

## Important notes

- This is a local, single-player demo. There is no multiplayer server, wallet connection, deposit, or real-money wagering.
- The starting balance and all stakes are virtual points stored in the browser's local storage. Clearing site data resets the balance.
- Prices are requested from Binance's public ticker API. If the live feed is unavailable, the interface uses clearly labelled demo prices. A prediction is refunded if its price source changes before settlement.
- Daily missions, match history, and achievements are not implemented yet; they are not presented as working features.
- Browser autoplay restrictions may require a first click before background music starts.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | GitHub Pages entry point; complete playable game |
| `fermah555.html` | Main editable single-file game source |
| `DEPLOY.txt` | Deployment instructions |

## Deploy with GitHub Pages

1. Open repository **Settings → Pages**.
2. Select **Deploy from a branch**.
3. Choose `main` and the `/(root)` folder, then save.
4. Wait for the Pages build, then open the published URL shown in Settings → Pages.

## Credits

Made by [@bitbox50](https://x.com/bitbox50) · Discord: `kami195`

**Demo only. Not financial advice.**
