# PIXIE - Virtual Pet Game

A browser-based virtual pet game built with HTML5 Canvas and vanilla JavaScript.

Created by **JH Games**

## How to Play

1. Open `index.html` in any modern browser
2. Choose your pet from 6 species
3. Name your pet and adopt it
4. Keep your pet happy by feeding, playing, and caring for it

## Features

- **6 Pet Species**: Cat, Dog, Dragon, Bunny, Robot, Jerry the Alpaca
- **Pixel Art Pets**: Hand-drawn on canvas with animations (idle, eating, playing, sleeping, sick, happy, sad)
- **Stats System**: Hunger, Happiness, Energy, Health - all decay over real time
- **7 Care Actions**: Feed, Play, Sleep, Medicine, Pet, Clean, Treat
- **Growth Stages**: Baby, Teen, Adult - pets evolve with playtime
- **10 Accessories**: Hats, glasses, capes, bow ties - buy and equip on your pet
- **3 Mini-Games**: Catch the Ball, Memory Match, Feed Frenzy - earn coins
- **15 Achievements**: Track milestones and earn bonus coins
- **Multiple Pets**: Own up to 5 pets, switch between them
- **Cloud Save**: Login with JH Games account for cross-device saves
- **Auto-Save**: Local save every 60 seconds, cloud sync when logged in
- **Audio**: Chiptune music and sound effects via Web Audio API
- **Time-Based Decay**: Stats decrease based on real elapsed time
- **Admin Panel**: Type "admin" to access debug tools

## Tech Stack

- HTML5 Canvas (400x400 pet rendering)
- Vanilla JavaScript (no frameworks)
- CSS3 with Press Start 2P pixel font
- Web Audio API for sound
- LocalStorage for saves
- Cloud API for JH Games login

## File Structure

```
pixie/
  index.html    — Complete game (single file, inline JS)
  styles.css    — All styling
  README.md     — This file
  .gitignore    — Git ignore rules
```
