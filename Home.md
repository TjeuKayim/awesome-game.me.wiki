# Het framework van awesome-game.me
De backend van AwesomeGame.me maakt gebruik van het framework [Flask](http://flask.pocoo.org), en deze extensies:
- [flask-socketio](http://flask-socketio.readthedocs.io), voor de WebSocket verbinding
- [flask-login](https://flask-login.readthedocs.io), om gebruikers in te loggen
- [flask-dance](http://pythonhosted.org/Flask-Dance/), voor de Google-authenticatie
- [flask-sqlalchemy](http://flask-sqlalchemy.pocoo.org), als database

Voor de Javascript van Pong hebben we verder gebouwd op deze code: http://codeincomplete.com/games/pong/.

De koppeling van deze extensies hebben we zelf geschreven. Ook hebben we zelf een generiek framework ontwikkeld voor variaties op het spel Pong. In deze documentatie wordt uitgelegd hoe onze site werkt.

## De mapstructuur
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

## Initiatie
In `__init__.py` wordt de server gestart en wordt alle code geïmporteerd. De code voor elk spel is gescheiden in een eigen map. De games worden geladen in `games/__init__.py`. Uit elke map wordt de `Game`-klasse opgehaald en aan de array `Games` toegevoegd. Die klasse bevat de attribuut `game_info`, waarin o.a. de naam van de game, de url en een beschrijving van het spel staan.
Elke game moet ook een keer de functie `game_over()` aanroepen, maar elke variant van Pong heeft een ander doel.

Vervolgens word voor elke game de *metaclass* `New_Game` getriggerd, die wat variabelen initialiseert en een URL aanmaakt. Ook definieert hij *WebSocket Handlers* die luisteren op een eigen namespace.

## WebSocket verbinding
Met JavaScript wordt er een verbinding gemaakt met de server via het protocol 'WebSocket'. Iemand wordt eerst op de wachtlijst gezet: `Game.waiting_users`. Wanneer een andere speler hetzelfde spel wil spelen, worden ze gekoppeld. Er wordt dan een room aangemaakt met de twee spelers: een instance van de `Game`-klasse. Ook komt er een pointer naar de instance in de array `room`, en de spelers worden in de array `user_room` geplaatst.

## Een nieuwe variant toevoegen
Dit framework is zo ontworpen dat er erg makkelijk nieuwe varianten kunnen worden gemaakt. Een stappenplan voor het maken van een nieuwe game variant:
- Maak een nieuwe map aan in `./awesome_game/games` (de mapnaam mag **geen streepjes** bevatten, wel underscores)
- Plaats een (animated) gif in de map met de naam `linkfoto.gif` voor op de homepagina
- Kopiëer deze Python code in een bestand genaamd `server.py`, en vul de `game_info` aan.
  ```python
  from awesome_game.game_framework import Game_super
  class Game(Game_super):
      game_info = {
        'naam_spel' : '',
        'omschrijving' : '',
        'url' : '',
      }
      (...)
  ```
- Verzin wanneer het spel moet eindigen, en zorg ervoor dat dan de functie `game_over()` dan wordt aangeroepen.
- Andere aanpassingen zijn ook mogelijk, bijvoorbeeld een andere puntentelling of een singleplayer modus.

Veel succes ermee!
