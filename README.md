# Tetris met Salsa Muziek 🎮🎵

Een klassiek Tetris-spel gemaakt met HTML, CSS en JavaScript, compleet met salsa muziek!

## Features

- ✅ **Klassieke Tetris gameplay** - Alle bekende Tetris-blokken en mechanica
- 📊 **Level systeem** - Moeilijkheid neemt toe naarmate je meer lijnen maakt
- 👀 **Next piece preview** - Zie welk blok er hierna komt
- 🏆 **High score opslag** - Je beste score wordt opgeslagen in je browser
- 🎵 **Salsa muziek** - Speel met achtergrondmuziek!
- 🎨 **Moderne UI** - Mooi gradient design met glasmorfisme effecten

## Hoe te spelen

### Besturing

- **Pijltje links (←)** - Beweeg blok naar links
- **Pijltje rechts (→)** - Beweeg blok naar rechts
- **Pijltje boven (↑)** - Roteer blok
- **Pijltje beneden (↓)** - Versnel het vallen
- **Spatiebalk** - Hard drop (blok valt direct naar beneden)
- **P** - Pause/Resume

### Doel

- Maak complete horizontale lijnen om punten te scoren
- Voorkom dat de blokken de bovenkant bereiken
- Haal zo veel mogelijk punten!

### Score systeem

- 1 lijn: 100 × level
- 2 lijnen: 300 × level
- 3 lijnen: 500 × level
- 4 lijnen (Tetris!): 800 × level

### Levels

- Elke 10 lijnen ga je een level omhoog
- Hogere levels = snellere blokken = meer punten!

## Installatie & Gebruik

### Optie 1: Direct openen

1. Download of clone deze repository
2. Open `tetris.html` in je webbrowser
3. Klik op "Start" om te beginnen spelen!

### Optie 2: Lokale server

```bash
# Als je Python hebt geïnstalleerd
python -m http.server 8000

# Of met Python 3
python3 -m http.server 8000

# Open dan http://localhost:8000/tetris.html in je browser
```

### Optie 3: Live Server (VS Code)

Als je VS Code gebruikt met de Live Server extensie:
1. Klik rechts op `tetris.html`
2. Selecteer "Open with Live Server"

## Muziek

Het spel bevat een muziek toggle knop rechts onderin. Klik op "Start Muziek" om de achtergrondmuziek af te spelen tijdens het spelen.

## Browser Compatibiliteit

Het spel werkt in alle moderne browsers:
- ✅ Chrome/Edge
- ✅ Firefox
- ✅ Safari
- ✅ Opera

## Technische Details

- **Geen dependencies** - Pure HTML, CSS en JavaScript
- **Canvas API** - Voor de game rendering
- **LocalStorage** - Voor het opslaan van high scores
- **Responsive design** - Past zich aan aan verschillende schermformaten

## Licentie

Dit is een educatief project en vrij te gebruiken.

## Credits

Gemaakt met ❤️ voor alle Tetris-liefhebbers!

Veel speelplezier! 🎮
