FERMAH — Ludo × Crypto Predictions
==================================================

https://fermah-ludo7.vercel.app/

## 🎲 What is FERMAH?

A single-file HTML Ludo board game with a neon-green Web3 identity and an original crypto-prediction mechanic called KERNEL.

- **You (green)** vs 3 AI opponents (blue, red, yellow)
- Roll dice, release pawns on a 6, capture opponents, reach the finish
- **LAND ON A "K" (KERNEL) TILE** → predict BTC/ETH/SOL UP or DOWN with a stake
- **LIVE PRICES** from Binance public API (no API key needed)
- Wallet, daily missions, achievements — all persisted to localStorage
- Background music + mute toggle
- Large whale mascot character in bottom-left

## 🚀 How to Play

### Option 1: Direct (Easiest)
Download `fermah.html` and double-click it. The game opens in any modern browser.

### Option 2: GitHub Pages
1. This repo already has `index.html` (rename `fermah.html` to `index.html`)
2. Go to Settings → Pages → Source: Deploy from a branch → main / root
3. Wait 1-2 minutes
4. Play at `https://kami1920.github.io/fermah-ludo/`

### Option 3: Vercel / Netlify
- **Netlify Drop**: https://app.netlify.com/drop — drag `fermah.html` in
- **Vercel**: Import this repo, set Framework to "Other", Output Directory to "."

## 📦 Files

| File | Size | Description |
|------|------|-------------|
| `fermah.html` | 3.7 MB | Single-file game (all CSS/JS/images inlined) |
| `fermah-game.zip` | 1 MB | Static export (HTML + assets folder, for hosting) |
| `fermah-game.tar.gz` | 988 KB | Same as zip, for Linux |

## 🎮 Game Features

### Ludo Board
- Classic wooden Ludo board with circular colored cells
- 4 colored corner bases (green, blue, red, yellow)
- Safe spaces (★) and KERNEL tiles (K)
- 16 KERNEL tiles distributed around the board

### KERNEL Predictions
- Land on a K tile → prediction modal opens
- Choose asset: BTC / ETH / SOL
- Choose direction: UP / DOWN
- Choose stake: 5, 10, 25, 50, or custom
- 60-second countdown runs in background (game continues!)
- Result toast appears in top-left with price chart

### Economy
- Starting wallet: 1000 pts (virtual, not real money)
- Entry stake: 100 pts per player → 400 pts prize pool
- Dice six bonus: +5 pts
- Capture bonus: +10 pts
- KERNEL correct: stake × 2 (stake back + profit)
- Winner takes the entire prize pool

### Polish
- Splash screen with "Made by X: @bitbox50 · Discord: kami195"
- Background music (Web Audio API synthwave loop)
- Large mascot character floating in bottom-left
- Victory screen with rankings
- Activity log
- Daily missions

## Credits

Made by **X: @bitbox50** · **Discord: kami195**

## ⚠️ Not Financial Advice

All staking uses VIRTUAL points only. No real money, no wallet, no deposit.
