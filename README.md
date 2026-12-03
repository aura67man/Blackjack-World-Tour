# 🃏 Blackjack World Tour

A mobile-first Blackjack game that runs in your browser. Play your way through casinos around the world: start at the London tables and level up until you unlock the high-roller tables on the Las Vegas Strip.

Everything is in a single `index.html` file: no installs, no build step and no external images. It plays best on a phone in portrait mode, and on desktop it shows in a phone-sized window.

> **Virtual chips only.** No real money, no ads, no in-app purchases.

---

## ▶️ Play

**Live:** `https://<your-username>.github.io/<repo-name>/`

To play locally, download `index.html` and open it in any modern browser.

---

## ✨ Features

- **Classic Blackjack rules:** 4-deck shoe, Blackjack pays 3 to 2, and the dealer peeks for blackjack
- **Player actions:** hit, stand, double down, split (up to 3 hands) and optional insurance
- **5 themed locations:** each has its own felt colour, chips, card backs and table design
- **XP and levels:** every hand earns XP, and levelling up pays out chip bonuses and unlocks new tables
- **Daily challenge:** a new goal every day with a 5,000-chip reward, tracked on a monthly calendar
- **Free chips:** a 1,000-chip top-up every 4 hours (no wait if you go broke)
- **Hints:** basic-strategy tips via the lightbulb button, plus an optional Auto Hint
- **Synthesised audio:** sound effects, ambient casino noise and lounge music, all made in code
- **Haptics:** vibration feedback on supported phones
- **Auto-save:** progress is stored in your browser automatically

---

## 🌍 Locations

| Location | Unlocks at | Min Bet | Chips | Hints |
|---|---|---|---|---|
| London | Level 1 | 5 | 5 – 100 | ✅ |
| Las Vegas | Level 10 | 250 | 250 – 5K | ✅ |
| Monte Carlo | Level 20 | 5K | 5K – 100K | ❌ |
| Macau | Level 30 | 25K | 25K – 500K | ❌ |
| Las Vegas Strip | Level 60 | 100K | 100K – 2.5M | ❌ |

All tables use 4 decks.

---

## 🎮 How to Play

1. **Place your bet:** tap chips on the rail to add them to your bet. Tap the stack to clear it.
2. **Deal:** you and the dealer each get two cards. One of the dealer's cards stays face down.
3. **Make your move:**
   - **Hit:** take another card
   - **Stand:** keep your hand
   - **Double:** double your bet, take exactly one more card, then stand
   - **Split:** split a pair into two separate hands
4. **Dealer plays:** the dealer must stand on 17. You can switch on "Dealer Hits On Soft 17" in Settings.
5. **Get paid:**
   - Blackjack pays 3:2
   - A regular win pays 1:1
   - A tie is a push, so your bet comes back

The goal is to get closer to 21 than the dealer without going over. Number cards count as their number, J/Q/K count as 10, and Aces count as 1 or 11. A total like **4/14** means you're holding a soft hand with an Ace.

---

## ⚙️ Settings

| Setting | What it does |
|---|---|
| Sound Effects / Music / Ambient Noise | Turn each audio layer on or off |
| Vibration | Haptic feedback on supported phones |
| Insurance | Offer insurance when the dealer shows an Ace |
| Dealer Hits On Soft 17 | Changes the dealer rule (slightly harder for you) |
| Auto Hint | Highlights the best move automatically |
| Hand Count | Shows hand totals above the cards |
| Reset Game | Wipes all progress and starts fresh |

---

## 🚀 Deploy to GitHub Pages

1. Create a new public repo on GitHub.
2. Upload `index.html` (and this `README.md`).
3. Go to **Settings → Pages**.
4. Under **Source**, choose **Deploy from a branch**, then pick `main` and `/ (root)`.
5. Save, wait a minute, and your game is live at the link shown.

---

## 🛠️ Tech

- Vanilla HTML, CSS and JavaScript in one file
- Inline SVG and CSS for all art (cards, chips, city scenes)
- Web Audio API for every sound
- `localStorage` for save data

---

## 📝 Notes

- Save data lives in your browser, so clearing site data or switching browsers starts a fresh game.
- Made with the help of Claude.
- This game is for fun only and doesn't involve real gambling.
