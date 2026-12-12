# Battleship Lab

A single-player ship-hunting game in the style of Battleship, built as one self-contained HTML file with no dependencies, no build step and no internet connection needed.

The computer hides a fleet on a grid you design. Your job is to sink every ship in as few shots as possible. An optional **cheat** shows the exact probability that each tile hides a ship.

## Run it

- **Locally:** download `index.html` and open it in any modern browser.
- **GitHub Pages:** push this folder to a repository, then go to **Settings → Pages → Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save. The game will be live at `https://<your-username>.github.io/<repo-name>/`.

## Features

### Customizable setup
- **Grid:** set rows and columns from 4 to 26 each. The grid can be square or rectangular.
- **Fleet:** mix any number of ship types:
  - **Straight ships:** a name, a length and a count. They can sit horizontally or vertically.
  - **Custom shapes:** draw any connected shape (L, T, plus sign, square, …) on a 5×5 editor and choose whether it can be rotated.
- **Presets:** Classic (10×10, 5 ships), Quick game (7×7), Mixed shapes (10×12).
- **Cheats:** allow them or disable them all for the game. When disabled, the cheat panel doesn't appear.

### Rules
- Ships may touch but never overlap.
- After each shot the game reports a hit or a miss. When a ship is fully hit, the game announces which one was sunk and reveals its tiles.

### Cheat: probability of a ship behind each tile
Press **Show probabilities** and choose how they're displayed:
- **Heat map:** tiles are coloured from cool (unlikely) to dark red (most likely).
- **Numbers:** each tile shows its probability as a percentage.
- **Both** at once.

The most likely tile is outlined, and hovering a tile shows its exact value to one decimal place.

### Reward
```
base reward  = max reward × (tiles − shots) ÷ (tiles − ship tiles)
final reward = base reward × (1 − penalty × shots with cheat on ÷ total shots)
```
- A perfect game (every shot a hit) earns the full reward. Firing at every tile earns 0.
- Shots taken while a cheat view is on lower the reward in proportion. The penalty is set at setup (50% by default).
- During play, the side panel shows the best reward still possible.
- The end screen compares your shot count with the fewest possible and with the average for random firing, `S(N+1)/(S+1)` for `S` ship tiles on `N` tiles. It also shows your best score for that exact setup, which is saved in the browser's local storage.

## How the probabilities are calculated

The cheat values are **Bayesian posterior probabilities**: the chance that a tile is covered by a ship, given every hit, miss and sunk ship observed so far.

1. **Model.** Every legal fleet layout is equally likely in advance. The hidden fleet is drawn from that same uniform distribution, so the cheat's model matches how the game actually places ships.
2. **Constraints.** A layout agrees with the evidence when no ship covers a miss or a sunk ship's tiles, every unsunk hit is covered, and no ship still afloat is already fully hit (it would have been announced as sunk).
3. **Sampling (Markov chain Monte Carlo).**
   - A randomized backtracking search finds a starting layout that fits the evidence.
   - A Gibbs sampler then repeatedly re-places one ship uniformly among its legal positions.
   - Occasional joint moves re-place two ships at once, so the chain doesn't get stuck on crowded boards.
   - Periodic restarts help it move between separate groups of layouts.
4. **Estimate.** A tile's probability is the fraction of sampled layouts that put a ship on it. The estimate keeps improving while the cheat is open, up to 60,000 samples per board state.

**Check:** on a crowded 5×5 test board, all 1,276 layouts consistent with the evidence were counted by brute force. Every tile's sampled probability was within 0.34 percentage points of the exact value. On a classic 10×10 board the sampler draws about 4,000 layouts per second in a typical browser.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app: HTML, CSS and JavaScript |
| `README.md` | This file |
