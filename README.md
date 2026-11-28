# VirtualCasino

A play-money casino website: Crash, Mines, Slots and Roulette, user accounts with a balance and a
transaction history, and an admin panel for users and game settings. No real money is involved;
watching an ad video adds 1,000 credits. The interface is in Russian.

**Live demo:** https://ivanikra.github.io/VirtualCasino/. It is a static port on the `gh-pages`
branch: the games run in the browser and accounts are kept in `localStorage`, so each visitor has
their own data. Demo admin: `admin` / `admin`.

## The Flask version (`main`)

- Flask, Flask-SQLAlchemy (SQLite) and Flask-SocketIO; Bootstrap 5 on the front end.
- Slots and Roulette are plain HTTP requests (`/play/slots`, `/play/roulette`); Crash and Mines run
  over Socket.IO (`place_bet`, `reveal_position`, `cashout`), with the game state on the server.
- Game settings (symbols, weights, payouts) are edited as JSON in the admin panel.
- On first start the app creates an `admin` user with the password `admin`: change it before showing
  the site to anyone.

## Run

1. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Run the development server:
```bash
python app.py
```

4. Open your browser and navigate to `http://localhost:5000`

## Project Structure

```
casino/
├── app.py              # Main application file, Flask routes, Socket.IO handlers
├── models.py           # Database models (User, Transaction, GameConfig)
├── requirements.txt    # Project dependencies
├── config/
│   └── slots_config.py # Example game configuration
├── games/
│   ├── __init__.py     # Initializes game modules
│   ├── base.py         # Base class for games
│   ├── crash.py        # Crash game logic
│   ├── mines.py        # Mines game logic
│   ├── roulette.py     # Roulette game logic
│   └── slots.py        # Slots game logic
├── static/
│   ├── ad/             # Advertisement video files
│   ├── css/            # CSS files
│   └── js/             # JavaScript files
└── templates/
    ├── base.html       # Base template
    ├── index.html      # Main page with game links
    ├── login.html        # Login page
    ├── register.html     # Registration page
    ├── profile.html      # User profile page
    ├── admin/          # Admin panel templates
    │   ├── index.html
    │   └── users.html
    └── games/          # Game templates
        ├── crash.html
        ├── mines.html
        ├── roulette.html
        └── slots.html
```

## Games

### Crash
- A multiplier increases until it crashes.
- Players bet and try to cash out before the crash.

### Mines
- Players choose a bet amount and the number of mines.
- Click cells to reveal multipliers, avoiding mines.
- Players can cash out at any time for accumulated winnings.

### Slots
- 3x3 grid with various symbols.
- Winning combinations on horizontal, vertical, and diagonal lines.
- Configurable payout multipliers.

### Roulette
- Classic roulette with bets on numbers, colors, even/odd.
- Configurable payouts.

## License

MIT, see [`LICENSE`](LICENSE).
