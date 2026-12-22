# CShot — 2-Player Arcade Shooter (Pygame)

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![Pygame](https://img.shields.io/badge/Engine-Pygame-green.svg)](https://www.pygame.org/)

A local two-player arcade shooting game built with Python and **Pygame** (`800x600` canvas), featuring dark-theme visuals, timed power-up bonuses (extra time and arrow bonuses), and persistent player accounts. Built for Advanced Programming at IUST (Spring 2025).

## Overview & How It Works

- **Entry Point (`Run.py`):** Launches the authentication flow (`Account_Handling.py`, `Signup_Login.py`), menu selection (`Menu.py`), and Pygame loop (`CShot.py`).
- **Gameplay Engine (`CShot.py`, 320 lines):** Object-oriented entity hierarchy (`GameObject`, `Player`, projectiles, and time/arrow bonus items) running on a fixed Pygame clock.
- **Account System (`Account_Handling.py`, `Signup_Login.py`):** Validates credentials with regex and `hashlib`, storing user records in `account.json`.

## Tech Stack

- Python 3.10+
- `pygame`, `printy`, `keyboard` (plus Python stdlib: `hashlib`, `json`, `random`, `re`, `sys`, `os`, `time`)

## Quickstart

```bash
git clone https://github.com/AlirezasDev/CShot.git
cd CShot
pip install pygame printy keyboard

python Run.py
```

## Project Structure

```text
CShot/
├── Run.py               # Main entry point
├── CShot.py             # Pygame 2-player game engine & rendering loop
├── Menu.py              # Terminal menu & player selection
├── Signup_Login.py      # Interactive account signup/login screens
├── Account_Handling.py  # Credential hashing & account.json persistence
└── account.json         # Local player profile storage
```

## Demo

<!-- TODO: Add gameplay screenshot or short GIF of CShot in action -->

## License & Contact

- **License:** See repository `LICENSE` file (if present); otherwise all rights reserved for educational/portfolio viewing.
- **Author:** [Alireza Sepehri](https://github.com/AlirezasDev) · [LinkedIn](https://www.linkedin.com/in/alsep/) · [alsep.ir](https://alsep.ir)
