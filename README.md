Using Claude to generate this app... unbeliveable.
Using JSONBIN.io free account to enable common memory database to fetch and push data to between multiple users.
Using Netlify account to publish a website publicly.
Web address for game= sscratcher.netlify.app
-------------------------------------------------
# 🏀 NCAA Scratch-Off Game — README

A real-time multiplayer scratch-off game for NCAA basketball watch parties. Players join from their own phones, claim lines, and watch the coin scratch animation reveal random numbers assigned to each player. The person whose number matches the winning calculation wins the pot.

---

## How the Game Works

### The Concept
Each game has one scratch-off card with 10 lines. Players pay a set amount per line (default $5), making the total pot up to $50. Whoever holds the winning number wins the pot.

**Winning number formula:**
Take the ones digit of each team's final score and add them together. If the result is 10 or more, take the ones digit of that sum.

> Example: 72–65 → ones digits are 2 and 5 → 2 + 5 = **7 wins**
> Example: 88–75 → ones digits are 8 and 5 → 8 + 5 = 13 → ones digit = **3 wins**

---

### Game Flow

#### Step 1 — Admin Creates the Game
The host opens the app, taps **Create New Game**, and fills in:
- Game name (optional)
- Team 1 and Team 2 names
- Price per line (default $5)
- A secret 4-digit Admin PIN

The game is created in the cloud and the admin gets a shareable link.

#### Step 2 — Players Join
The admin shares the link via iMessage, WhatsApp, or any app. When players open the link, they land directly in the game — no setup required. Each player types their name and taps any open line to claim it. Players can see all other claimed lines update in real time.

#### Step 3 — Admin Locks and Scratches
When all desired lines are claimed, the admin taps **Lock Sign-Ups & Start Scratching**. The app:
1. Randomly assigns numbers 0–9 to all 10 lines (each number used exactly once)
2. Automatically runs a coin scratch animation on each line one by one
3. Reveals the number under each line with a pop-in animation
4. Pauses with a celebration if a winner is found mid-sequence

#### Step 4 — Enter the Final Score
Once the game ends, the admin enters the final score for both teams in the Score Entry section. The app instantly calculates the winning number and highlights the winner.

---

## Admin Controls

Only the person who knows the Admin PIN can access admin functions. To log in as admin on any device, tap the **🔑 Admin** button in the top-right corner and enter the PIN.

Admin-only actions:
- Lock sign-ups and trigger the auto-scratch sequence
- Enter final scores
- Delete and reset the game

---

## Screens

| Screen | Purpose |
|---|---|
| Home | Create a new game or join an existing one |
| Join | Paste a game link to join someone else's game |
| New Game Setup | Enter game details and admin PIN |
| Game | Main playing screen — lines, scratch animation, scores |

---

## External Tools & Services

### 1. JSONBin.io
**What it is:** A free cloud data storage service designed for small JSON datasets.

**Role in this app:** This is the app's database. All game state — team names, player names, line assignments, revealed numbers, and scores — is stored as a single JSON object on JSONBin's servers. Every player's phone reads from and writes to the same JSONBin record, which is what makes the game collaborative and real-time.

**How it works:**
- When a game is created, a new record (called a "bin") is created on JSONBin and a unique Bin ID is returned
- That Bin ID is embedded in the share URL so all players point to the same data
- Every 5 seconds, each player's phone silently polls JSONBin for the latest game state and updates the screen if anything changed
- When a player claims a line or the admin scratches a number, the updated game state is written back to JSONBin immediately

**Free tier limits:** 10,000 requests/month — more than enough for any number of game nights.

**Website:** jsonbin.io

---

### 2. Netlify
**What it is:** A free static website hosting service.

**Role in this app:** Netlify hosts the HTML file so that it has a real public URL on the internet that anyone can open on their phone. Without Netlify, the app would only exist as a file on one device.

**How it works:**
- The entire app is a single self-contained HTML file (no server, no backend)
- The file is uploaded to Netlify (via GitHub or drag-and-drop)
- Netlify serves it at a permanent URL like `your-game.netlify.app`
- The URL never changes, so the same link works for every future game night

**Free tier:** Unlimited for static sites like this one.

**Website:** netlify.com

---

### 3. GitHub
**What it is:** A free code hosting and version control platform.

**Role in this app:** GitHub stores the HTML file so that Netlify can deploy it. When the HTML file is pasted into a GitHub repository, Netlify connects to that repository and deploys automatically. If the app is ever updated, pushing a change to GitHub causes Netlify to redeploy within seconds.

**Why GitHub instead of Netlify Drop:** Netlify Drop requires uploading a file from your device, which is difficult on iPhone. GitHub's web interface allows pasting code directly in Safari, making it the iPhone-friendly path.

**Free tier:** Unlimited public repositories.

**Website:** github.com

---

## Architecture Summary

```
Player's Phone
      │
      ▼
 Netlify CDN ──── serves the HTML/CSS/JS app file
      │
      ▼
 App runs in browser (no install needed)
      │
      ▼
 JSONBin API ──── reads & writes shared game state
      │
      ▼
 All other players' phones poll the same JSONBin record
```

The app has no backend server of its own. JSONBin acts as the shared database, Netlify serves the app file, and all game logic runs directly in each player's browser.

---

## Security Notes

- The JSONBin API key is embedded in the HTML file. Anyone who views the page source can see it. For a party game storing only player names and scores this is acceptable, but the key should not be reused for sensitive data elsewhere.
- The Admin PIN protects game management actions (locking, scratching, resetting) but is stored in the game data on JSONBin. It is intended as a simple access control for casual use, not high-security protection.
- When a game is deleted, the data is cleared from JSONBin. No player data persists after a reset.

---

## Quick Start Checklist

- [ ] Sign up free at **jsonbin.io** — no credit card required
- [ ] Sign up free at **github.com**
- [ ] Sign up free at **netlify.com**
- [ ] Paste the `ncaa-scratch-off.html` code into a GitHub repo as `index.html`
- [ ] Connect the GitHub repo to Netlify and deploy
- [ ] Open your Netlify URL sscratcher.netlify.app and tap **Create New Game**
- [ ] Share the game link with your players and enjoy the game!
