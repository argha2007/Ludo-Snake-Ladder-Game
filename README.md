# 🎲 Ludo & Snake Ludo

<p align="center"><em>Made by <strong>Zentrum</strong> development studio</em></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/argha2007/Ludo-Snake-Ladder-Game/main/assets/game-logo.png" alt="Ludo and Snake Ludo game logo" width="360">
</p>

<p align="center"><strong>Two boards. One table.</strong></p>

<p align="center">
  <a href="https://argha2007.github.io/Ludo-Snake-Ladder-Game/">
    <img src="https://img.shields.io/badge/PLAY_NOW-Live_Demo-39ff14?style=for-the-badge&logo=github" alt="Play the games">
  </a>
</p>

A browser board game arcade from Zentrum with two games: **Ludo & Dice** and **Snake Ludo**. It uses plain HTML, CSS and JavaScript, with no build step and no backend.

## 🏠 Home Page

- A card with a board preview for each game.
- **Can't decide?** Roll the die: 1–3 picks Ludo, 4–6 picks Snake Ludo.
- An **About** dialog introducing the developer.
- An animated Zentrum studio logo button.
- Light and dark appearance that follows your system setting.

## 🎲 Ludo & Dice

- 15×15 board with 2-player and 4-player modes.
- Pass & Play or Smart Bot.
- Safe stars, two-coin barriers and optional Snake & Ladder jumps.
- House rules: must cut, bring a coin out on a 1, cut before entering the home lane, barriers, three 1s and three 6s.
- Coin styles and colours, dice patterns, board themes and sound volume.

## 🐍 Snake Ludo

- 10×10 board, solo against a bot or 2–4 players.
- Milestone rewards at squares **25, 50, 75 and 100**.
- Board themes, coin shapes, dice colours and rotation effects.
- Match history with per-player charts, saved in your browser.
- Menus in English, বাংলা, Español, Français and 日本語.

## ✨ What's New

### Across the arcade
- New **Zentrum** studio branding, favicon and glass-style design.
- **← Home** button in both games, which asks for a second tap during a match.
- Custom dropdowns, tabbed menus and icons in place of emoji and symbol buttons.

### Home page (`index.html`)
- Rebuilt layout with board previews, a die-based game picker and an About dialog.
- Google Fonts replaced with system fonts.

### Ludo & Dice (`ludo_2.html`)
- Menus split into **Play / Style / Rules** and **General / Look / Rules** tabs.
- New snake artwork, and animated coin hops, snake slides and ladder climbs.
- A coin now moves automatically when every legal move starts from the same position.
- Players can no longer roll or pick coins during the bot's turn.
- The game pauses while the Start Menu confirmation is open.
- The three-1s streak is now counted separately for each player.
- Snake and ladder jumps now respect an opponent's barrier at the destination.
- Player names are escaped before being shown in the player list.

### Snake Ludo (`Snake&Ladder_2.html`)
- New **Match history** screen with statistics (history screen text is in English).
- New sound effects volume slider.
- Start menu reorganised into **Play / Style / Rules** tabs.
- Dark/light toggle added to the start menu.
- The game holds while you confirm ending a match.
- Player names are escaped before being shown.

## 🚀 Play Online

- [Game Arcade](https://argha2007.github.io/Ludo-Snake-Ladder-Game/)
- [Ludo & Dice](https://argha2007.github.io/Ludo-Snake-Ladder-Game/ludo_2.html)
- [Snake Ludo](https://argha2007.github.io/Ludo-Snake-Ladder-Game/Snake%26Ladder_2.html)

## 💻 Run Locally

```bash
git clone https://github.com/argha2007/Ludo-Snake-Ladder-Game.git
cd Ludo-Snake-Ladder-Game
```

Then open `index.html` in a modern browser.

## 📁 Project Structure

```text
Ludo-Snake-Ladder-Game/
├── assets/
│   └── game-logo.png          # README logo
├── index.html                 # Game Arcade home page
├── ludo_2.html                # Ludo & Dice
├── Snake&Ladder_2.html        # Snake Ludo
└── README.md
```

## 🤝 Contributing

Bug reports and suggestions are welcome. Fork the repository, create a branch, test your changes and open a pull request.

## 👨‍💻 Author

**Argha Ghosh**, CSE student at United International University (UIU), Bangladesh.

- Studio: **Zentrum**
- GitHub: [@argha2007](https://github.com/argha2007)

---

<p align="center">⭐ If you enjoy the games, consider starring the repository!</p>
