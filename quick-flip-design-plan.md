# Quick Flip - Design Plan

> **Goal:** Transform the current flat dark theme into a premium casino-grade UI inspired by Zynga Poker, but tailored for our fast-paced "Flip 9" card game.

---

## 1. Design Direction

**Style:** Premium Casino / Vegas Card Table  
**Vibe:** Dark, rich, glossy — like sitting at a high-stakes poker table  
**Key Inspiration:** Zynga Poker website (glossy cards, gold accents, dark surfaces, green felt, glowing CTAs)

---

## 2. What Changes — File by File

### 2.1 `src/constants/Theme.ts` — Full Overhaul
**What to change:**
- **Background:** Replace flat `#0f0c29` with a **vertical gradient** (deep navy → charcoal black) — define gradient stops as constants
- **Surface:** Replace `#1e1e2f` with a richer card surface color (`#1a1a2e` or similar) with subtle border glow
- **Primary accent (gold):** Keep `#f2994a` but add a brighter gold variant `#f5c842` for hover/glow states
- **Table green:** Upgrade `#2d5a27` to a richer casino green (`#1b5e20` with a radial gradient feel)
- **Add new color tokens:**
  - `goldPrimary: '#d4a017'` (buttons, badges, highlights)
  - `goldLight: '#f5c842'` (glow/hover states)
  - `goldDark: '#8b6914'` (depth/borders)
  - `feltGreen: '#1b5e20'` (game table)
  - `feltGreenDark: '#0d3b0f'` (table inner shadow)
  - `feltGreenLight: '#2e7d32'` (table edge highlight)
  - `woodBrown: '#3e2723'` (table border — poker table wood rim)
  - `chipRed: '#c62828'` (decorative chips)
  - `chipBlue: '#1565c0'`
  - `chipGreen: '#2e7d32'`
  - `textGlow: 'rgba(245, 200, 66, 0.4)'` (gold text shadow effect)
  - `overlay: 'rgba(0,0,0,0.85)'` (modal backgrounds)
- **Add gradient helper objects** (start/end color pairs for common surfaces)
- **SHADOWS:** Upgrade to layered shadows for depth:
  - `goldGlow: { shadowColor: '#d4a017', shadowOpacity: 0.3, ... }`
  - `cardLift: { shadowColor: '#000', shadowOpacity: 0.5, ... }`
  - `tableDepth: { shadowColor: '#000', shadowOpacity: 0.8, ... }`

---

### 2.2 `src/screens/auth/LoginScreen.tsx` — Casino Splash
**What to change:**
- **Background:** Full-screen gradient overlay feel (dark navy top → near-black bottom)
- **Logo / Title:** "QUICK FLIP" text with gold gradient effect (use `Text` with gold color + text shadow). Add a subtitle like "THE FLIP 9 GAME" in smaller muted text.
- **Card-style input fields:** Each input on a dark elevated "card" surface with subtle gold border on focus
- **Login button:** Full-width, glossy gold button with slight gradient (`goldPrimary` → `goldLight`), rounded corners, large bold text "PLAY NOW" or "DEAL ME IN"
- **Register link:** "New here? **Sign Up**" — subtle gold "Sign Up" text
- **Add decorative elements:** Subtle card suit unicode symbols (♠ ♥ ♦ ♣) as faint background watermark elements
- **Status bar:** Dark with light icons

---

### 2.3 `src/screens/auth/RegisterScreen.tsx` — Casino Registration
**What to change:**
- Match LoginScreen visual language (gradient bg, gold accents)
- **Header:** "CREATE YOUR ACCOUNT" in gold, bold
- **Input fields:** Same card-style dark elevated fields with rounded corners
- **Country picker:** Gold-themed dropdown with darker dropdown background
- **Gender selector:** Toggle buttons styled as casino chips (circular, colored — Red chip for Male, Blue chip for Female)
- **Register button:** Same glossy gold "JOIN THE TABLE" button
- **Login link:** "Already a player? **Log In**"
- **Add visual divider** between form sections (thin gold line)

---

### 2.4 `src/screens/lobby/LobbyScreen.tsx` — VIP Lobby
**What to change:**
- **Header:** 
  - Player name in gold, with a "VIP" badge or rank indicator
  - Credits displayed as a **casino chip** (circular, colored background, chip-like border with dashed inner ring)
  - Logout button → smaller, icon-style or subtle text
- **Search bar:** Dark glass-style input with gold border, magnifying glass icon
- **List header:** "ACTIVE TABLES" in uppercase, gold text, with a thin gold underline
- **Table cards:** Redesign to look like **mini table invitations**:
  - Dark card with subtle gold border
  - Table name in bold white, large
  - Creator name in muted gold
  - Player count as a **chip badge** (circular pill shape, green bg)
  - JOIN button → gold pill button, bold text
  - Add a subtle glow/shadow behind each card for depth
- **Empty state:** "No tables open" with a card icon and "Be the first to deal!"
- **Create Table FAB:** Redesign as a **golden chip/button** — circular, gold gradient, "+ CREATE" text, pulsing glow shadow
- **Create Table Modal:** Dark elevated modal with gold accents, styled like a "Table Reservation" card:
  - Title: "NEW TABLE" in gold
  - Subtitle: "Cost: 1 Credit" with a mini chip icon
  - Input field: dark card style
  - Buttons: Gold "DEAL" + muted "CANCEL"

---

### 2.5 `src/screens/game/GameScreen.tsx` — Real Poker Table
**What to change:**
- **Header:**
  - Exit button → small "X" icon with red tint
  - Table info → small gold "TABLE #XXXX" label
  - Status badge → colored dot + text (green = LIVE, yellow = WAITING)
- **Table / Felt area:**
  - Realistic **oval poker table** with wood-grain border (use gradient to simulate wood texture)
  - Inner felt with subtle radial gradient (lighter center, darker edges)
  - Inner border highlight (gold thin ring around the felt)
  - Score display → "ROUND SCORE" in small gold uppercase, score number large with gold color + glow
- **Card area:**
  - Better placeholder card — realistic card shape with subtle shadow
  - "FLIP TO START" text inside a translucent card-back shape
- **Controls:**
  - FLIP button → Large **casino chip** shape (circular, layered border — gold outer, green inner, dark center with "FLIP" text)
  - STAY button → Pill shape, dark bg, gold border, gold text
  - START MATCH button → Full-width gold gradient button, large, with glow shadow
- **Waiting state:** "Waiting for players..." in gold italic with a subtle loading animation
- **Bust alert:** Keep Alert, but consider a custom overlay later with card-shatter animation

---

### 2.6 `src/components/Card.tsx` — Realistic Playing Card
**What to change:**
- **Card back:** Replace flat dark with a **patterned card back** — dark blue/navy with gold geometric pattern or diamond grid (can use CSS-like pattern or SVG-style background)
- **Card front:** Clean white card face with:
  - Proper card suit icons (♠ ♥ ♦ ♣) in red (hearts/diamonds) and black (spades/clubs)
  - Corner pips (value + suit in top-left and bottom-right, bottom-right rotated 180°)
  - Center value large and bold with suit icon
  - Subtle drop shadow for lift effect
- **Special cards:** Gold border instead of orange, with "SPECIAL" badge in gold/black
- **Flip animation:** Enhance with slight bounce/easing, maybe add a subtle shadow change during flip (shadow grows during animation)

---

### 2.7 `src/navigation/AppNavigator.tsx` — Minor
**What to change:**
- Set dark/light status bar style consistently
- Add transition animations (slide for auth → lobby, fade for lobby → game)
- Header styling for Lobby screen (gold text, dark header)

---

## 3. Assets Needed

| Asset | Purpose | Source |
|---|---|---|
| Card back pattern | Geometric/diamond pattern for card reverse | Generate or use unicode patterns |
| Casino chip icon | Credits display in lobby | SVG or CSS-drawn circles |
| Wood texture | Table border | CSS gradient (brown tones) |
| Suit icons (♠♥♦♣) | Card faces | Unicode (no external assets needed) |
| Gold gradient texture | Button backgrounds | CSS gradient |

**All assets can be done with code** — no external image files needed (CSS gradients, borders, shadows, unicode).

---

## 4. Implementation Order

1. **Theme.ts** — New color tokens, shadows, gradients (foundation for everything)
2. **Card.tsx** — Realistic playing card (core game component)
3. **LoginScreen.tsx** — Casino splash login
4. **RegisterScreen.tsx** — Match login visual style
5. **LobbyScreen.tsx** — VIP lobby with chip badges, gold accents
6. **GameScreen.tsx** — Realistic poker table
7. **AppNavigator.tsx** — Status bar, transitions
8. **Polish pass** — Micro-animations, consistency check, edge cases

---

## 5. Technical Notes

- **No external images required** — everything achievable with gradients, borders, shadows, and unicode
- **Performance:** Keep shadows minimal; use `elevation` on Android as fallback
- **Cross-platform:** Test on iOS, Android, and Web (React Native Web may render gradients differently)
- **Accessibility:** Maintain sufficient contrast ratios (gold on dark bg is fine, avoid gold on white)
- **Current functionality preserved** — only visual changes, no logic alterations

---

## 6. Post-Design Enhancements (Future)

- Custom bust animation (card shatter or flame effect)
- Sound effects on card flip (use Expo AV)
- Haptic feedback on button press
- Animated confetti on game win
- Custom modal for game results (replacing Alert)
- Player avatar system with chip-based rank badges
- Animated background particles on game screen
