# Project Roadmap: Quick Flip (Store-Ready)

This list summarizes what has been built (Scaffolding) and what is required to reach a "Store-Ready" launch for iOS and Android.

---

## ✅ PHASE 1: FOUNDATION (ALREADY BUILT)
These are the "guts" of the app. They are functional but need visual and rule-based polish.

- [x] **Project Scaffolding**: React Native (Expo) for Mobile and Node.js for Backend.
- [x] **Authentication (The "User System")**: 
    - [x] Phone, Password, Unique Name, Gender, and Country registration.
    - [x] Secure JWT-based login and persistent sessions.
- [x] **Database Models**: MongoDB schemas for Users and Game Tables.
- [x] **Real-time Engine**: Socket.io set up for live communication between players.
- [x] **Core Game Logic**: 
    - [x] Deck generation and shuffling on the server.
    - [x] Basic card flipping and "Bust" (duplicate) detection.
    - [x] 3D Card flip animation in the mobile app.
- [x] **Credit System (Entry)**: Deducting 1 credit per game entry.

---

## 🎨 PHASE 1.5: VISUAL DESIGN & UX STRATEGY (NEW)
Before we refine the logic, we must define the look and feel to ensure a professional "Store-Ready" appearance.

- [ ] **Branding Identity**:
    - [ ] Choose a primary/secondary color palette (e.g., Deep Poker Blue/Gold).
    - [ ] Select professional typography (fonts) for readability on mobile.
    - [ ] Design the App Logo and Splash Screen concept.
- [ ] **UI Component Design**:
    - [ ] **Custom Buttons**: Standardize the look for "Flip", "Join", and "Create".
    - [ ] **Card Design**: Finalize the visual style of the front and back of cards.
    - [ ] **Modals & Alerts**: Design custom pop-ups that fit the game's theme.
- [ ] **Screen Layouts**:
    - [ ] **The "High-Stakes" Lobby**: A visually rich table list.
    - [ ] **The "Immersive" Game Room**: Dark mode vs. Light mode options, felt-table background.
    - [ ] **User Profile**: Displaying stats, country flags, and gender-specific avatars.

---

## 🛠️ PHASE 2: CORE GAME REFINEMENT (NEXT STEPS)
We need to make sure the game plays *exactly* as you want.

- [ ] **Advanced Game Rules**:
    - [ ] Implement ALL special card effects:
        - [ ] **Freeze**: Stop an opponent's turn?
        - [ ] **Flip 5**: Force 5 flips?
        - [ ] **Skip**: Skip the next player.
        - [ ] **Exchange**: Swap scores/hands?
        - [ ] **Life**: Extra chance after a bust?
    - [ ] **Winning Score**: Set the target score (e.g., first to 100 points) to end the match.
- [ ] **In-Game UI Polish**:
    - [ ] **Central Deck View**: Visual representation of the draw pile.
    - [ ] **Player Avatars**: Show who is currently in the room and their live scores.
    - [ ] **Animations**: "Bust" effect (screen shake/red flash) and "Victory" celebration.

---

## 🤝 PHASE 3: SOCIAL & EXTRAS
These features keep players engaged and returning.

- [ ] **Friend System**:
    - [ ] Search for users by name.
    - [ ] Send, Accept, and View friend requests.
- [ ] **Lobby Enhancements**:
    - [ ] Filter active tables (Local vs Online).
    - [ ] Real-time "Redirect after creation" to the game room.
- [ ] **Leaderboard & History**:
    - [ ] Top players by credits or wins.
    - [ ] Review past matches and scores.
- [ ] **Settings**:
    - [ ] Sound toggle and volume control.

---

## 🚀 PHASE 4: STORE-READY PREP (FINAL POLISH)
Crucial for passing Apple/Google review.

- [ ] **Branding & Assets**:
    - [ ] Professional App Icon and Splash Screen.
    - [ ] Standardized color palette and fonts (Theming).
- [ ] **Security & Validation**:
    - [ ] Finalize Twilio SMS verification for real phone numbers.
    - [ ] Add rate-limiting to prevent hackers.
- [ ] **Production Setup**:
    - [ ] Move server to a cloud host (AWS/DigitalOcean).
    - [ ] Connect to a production database (MongoDB Atlas).
- [ ] **Deployment**:
    - [ ] Build `.ipa` (iOS) and `.aab` (Android) store packages.
    - [ ] Create Store screenshots and descriptions.
