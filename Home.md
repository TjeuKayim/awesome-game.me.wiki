# Het framework van awesome-game.me | Documentatie

AwesomeGame.me maakt gebruik van het framework [Flask](http://flask.pocoo.org), en deze extensies:
- [flask-socketio](http://flask-socketio.readthedocs.io), voor de WebSocket verbinding
- [flask-login](https://flask-login.readthedocs.io), om gebruikers in te loggen
- [flask-dance](http://pythonhosted.org/Flask-Dance/), voor de Google-authenticatie
- [flask-sqlalchemy](http://flask-sqlalchemy.pocoo.org), als database
De koppeling van deze extensies hebben we zelf geschreven. Ook hebben we zelf een generiek framework ontwikkeld voor variaties op het spel Pong.

## De mapstructuur

```
├── awesome_game
│   ├── __init__.py
│   ├── database.py
│   ├── game_framework.py
│   ├── views.py
│   ├── google_login.py
│   ├── database.db
│   ├── games
│   │   ├── __init__.py
│   │   ├── pong_1min
│   │   │   ├── linkfoto.gif
│   │   │   └── server.py
│   │   ├── pong_arcade
│   │   │   └── ...
│   │   ├── pong_score
│   │   │   └── ...
│   ├── static
│   │   ├── css
│   │   ├── images
│   │   └── js
│   └── templates
│       ├── game.html
│       ├── Highscore.html
│       ├── home.html
│       ├── layout.html
│       ├── Team.html
│       └── verantwoording.html
├── requirements.txt
└── setup.py
```
## Initiatie
In `__init__.py` wordt de server gestart en wordt alle code geïmporteerd. De code voor elk spel is gescheiden in een eigen map. De games worden geladen in `games/__init__.py`. Uit elke map wordt de `Game`-klasse opgehaald. Die klasse bevat de attribuut `game_info`, waarin o.a. de naam van de game, de url en een beschrijving van het spel staan.
```python
# Pong-1min
from awesome_game.game_framework import Game_super
class Game(Game_super):
    game_info = {
      'naam_spel' : 'Pong 1',
      'omschrijving' : '...',
      'url' : 'pong1',
    }
    ...
```
Vervolgens word voor elke game de *metaclass* `New_Game` getriggerd, die wat variabelen initialiseert en een URL aanmaakt. Ook definieert hij *WebSocket Handlers* die luisteren op een eigen namespace.
