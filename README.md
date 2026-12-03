<div align="center">

# Incursio

**English** | [Türkçe](README.tr.md)

*Latin for "invasion".* A fast-paced top-down shooter that runs right in your browser.<br>
Built from scratch with vanilla JavaScript and the HTML5 Canvas API — no game engine, no libraries, no build step.

### [▶ Play Now](https://enes0102.github.io/incursio/)

![Gameplay](assets/gameplay.gif)

</div>

## About

Survive as long as you can against endless waves of enemies that get faster, tougher and more numerous over time. Collect XP to level up and build your own loadout from stackable upgrades, take down a new boss every minute, and chase the high score.

## Why I Built This

I built Incursio to learn JavaScript. Instead of using a game engine, I wanted to understand what an engine does for you: the game loop, rendering on a canvas, collision detection, input handling and generating sound in code.

I used AI tools during development to speed things up, explain concepts and help track down bugs. The gameplay design, testing, balancing and decisions about what to add next were mine.

## Controls

| Key | Action |
| --- | --- |
| `W` `A` `S` `D` | Move |
| Mouse | Aim |
| Left click (hold) | Shoot |
| `F` | Toggle autofire (on by default) |
| `Space` | Dash (after unlocking the Dash upgrade) |
| `1` `2` `3` (`4`) / Click | Choose an upgrade on level up |
| `R` (level up) | Reroll the cards (after unlocking it in the Workshop) |
| `Enter` / Click | Start game |
| `←` `→` / `A` `D` / Click arrows | Choose danger level on the main menu |
| `W` (main menu) | Open the Workshop |
| `R` / Click | Play again after game over |
| `Esc` / `P` | Pause / resume |
| `R` / `Q` (paused) | Restart / quit to menu |
| `Esc` (game over) | Back to menu |
| `M` | Mute / unmute sound |

### Touch (phones and tablets)

| Touch | Action |
| --- | --- |
| Drag on the left side | Move with a floating joystick |
| Drag on the right side | Aim with a second joystick, fires while held |
| Dash button (bottom right) | Dash (after unlocking the Dash upgrade) |
| Pause button (top right) | Pause; sound can be toggled from the pause menu |
| Tap | Menus, cards, Workshop and buttons |

Play with your phone held sideways; the game goes fullscreen when you start it (where the browser allows).

## Features

- **XP and level-up system** — defeated enemies drop glowing XP gems; every level lets you pick one of three random upgrades from a pool of 17, and maxing the right pair unlocks one of 3 evolutions
- **Boss fights** every 60 seconds, each boss tougher than the last
- **Large fenced meadow** (about 3×3 screens) surrounded by forest, with a camera that follows the player and a minimap
- **Pixel art world**: grass with natural light and dark patches, wooden fences, trees, flowers, mushrooms, stumps, bushes and rocks
- **Smooth movement and aiming** with frame-rate independent physics (delta time)
- **Automatic fire** with a fire-rate limit, so holding the button is as fair as clicking
- **Six enemy types plus elite variants**, including ranged, charging and splitting enemies
- **Seven power-ups** dropped by defeated enemies
- **Balanced difficulty curve** — enemies grow in number, speed and health over time, arriving in groups later on, while XP rewards scale so your build can keep up
- **Health bar** with 100 HP, damage numbers and a trailing "ghost" bar that shows how much you just lost; different enemies hit for different amounts
- **Invincibility frames** after taking damage
- **Pixel art sprites** with hit flashes
- **Damage numbers** pop up on every hit; critical hits show bigger orange numbers
- **Game feel effects**: particle explosions, screen shake, damage flash and floating text
- **Procedural sound effects** generated in real time with the Web Audio API — no audio files
- **Danger levels 0–10**: survive 10 minutes to unlock the next, tougher level
- **Gold and Workshop**: collect gold during runs and spend it on permanent upgrades between runs
- **Persistent high score** for each danger level, saved in the browser with `localStorage`
- **Game states**: start menu, pause menu, level-up and game over screens
- **Mobile support**: twin-stick touch controls and a screen that scales to fit any device
- **English and Turkish** — switch languages by clicking the flags on the main menu
- **Autofire** — shoots toward your cursor without holding the mouse (toggle with `F`)

### Enemies

| Enemy | Description |
| --- | --- |
| 🔴 Normal | The standard enemy. Appears from the start. |
| 🟠 Fast | Small and quick. Appears after 15 seconds. |
| 🟣 Tank | Big, slow and takes 4 hits. Appears after 30 seconds and drops power-ups more often. |
| 🩷 Splitter | A pink slime that splits into two small, quick splitlings when killed (three if elite). Appears after 1:30, replacing some of the normal enemies. |
| 🟡 Spitter | Keeps its distance and spits poison from range. Appears after 5:00. |
| 🔴 Charger | Stops, telegraphs its path with a red line, then charges at high speed. Appears after 7:00. |
| ✨ Elite | Any enemy can spawn as a golden elite after 8:00: bigger, 3× health, 1.5× damage, 3× rewards. Starts at 5% and grows every minute. |

All enemy damage increases by 5% every minute, so a maxed-out build still has to keep moving.

### Boss

A crowned giant appears every 60 seconds after a warning. It slowly chases you and alternates between two attacks: a ring of bullets in every direction and an aimed spread shot. Each new boss has more health (also scaling with time), fires more bullets and attacks more often. From the 3rd boss on it adds a spinning spiral barrage, and from the 5th it summons minions. Defeating it gives a big score bonus, lots of XP, guaranteed power-ups and a **treasure chest**. Walk over the chest to open it and get a free random upgrade (an evolution if one is unlocked); a banner at the top of the screen shows exactly what you got. If everything is maxed, it fully heals you and gives bonus score.

### Danger Levels

Pick a danger level on the main menu. Everyone starts at Danger 0; surviving 10:00 on your highest unlocked level unlocks the next one, up to Danger 10. Each level adds:

| Per level | Effect | At Danger 10 |
| --- | --- | --- |
| Enemy health | +12% (bosses too) | +120% |
| Enemy damage | +8% | +80% |
| Spawn rate | enemies spawn 2.5% more often | 25% more often |
| Boss interval | bosses arrive 1.5 s sooner | every 45 s |
| Elites | appear 30 s earlier (from 3:00 at the earliest), +1% chance | from 3:00, +10% |
| Gold | +25% | ×3.5 |

Every danger level keeps its own high score.

### Gold and Workshop

Enemies sometimes drop gold bars: ordinary enemies rarely, elites always, bosses a lot. Gold is saved as soon as you pick it up, so dying never loses it. Spend it in the **Workshop** on the main menu. The Workshop is deliberately small: maxing everything adds only a little power, so the real long-term challenge comes from the danger levels.

| Workshop upgrade | Effect | Max |
| --- | --- | --- |
| Sturdy Build | +4 max health per level | 5 |
| Light Step | +1.2% move speed per level | 5 |
| Wisdom | +2% XP per level | 5 |
| Greed | +5% gold per level | 5 |
| Second Thoughts | +1 card reroll each run (`R` on level up) | 3 |
| Wide Choice | Level-ups offer 4 cards instead of 3 | 1 |
| Head Start | Start every run with a random upgrade | 1 |

### Upgrades

| Upgrade | Effect | Max |
| --- | --- | --- |
| Power Shot | +1 bullet damage | 5 |
| Quick Trigger | Shoot 15% faster | 5 |
| Multishot | +1 bullet per shot | 3 |
| Piercing Rounds | Bullets pass through +1 enemy | 3 |
| Swift Boots | Move 10% faster | 5 |
| Velocity | Bullets fly 20% faster | 3 |
| Vitality | +20 max health and heal 20 | 5 |
| Magnet | Collect XP from farther away | 3 |
| Regeneration | Regenerate 0.8 / 1.4 / 2 health per second | 3 |
| Orbiting Blades | 1 / 2 / 3 shuriken blades spin around you and cut enemies | 3 |
| Critical Hit | 10% / 20% / 30% chance to deal double damage | 3 |
| Explosive Rounds | Enemies explode on death, damaging others nearby (can chain) | 3 |
| Armor | Take 10% / 20% / 30% less damage | 3 |
| Dash | Press `Space` to dash, invincible while dashing; cooldown 3 / 2.2 / 1.5 s | 3 |
| Lifesteal | Heal 0.5 / 1 / 1.5 health per kill | 3 |
| Frost Aura | Enemies near you are slowed by 25% / 35% / 45% (half effect on bosses) | 3 |
| Lucky | Power-ups drop ×1.4 / ×1.8 / ×2.2 as often | 3 |

Every level-up offers at least one offensive upgrade, so your damage can always keep up.

### Evolutions

When both upgrades in a pair are maxed, the evolved version is guaranteed to show up on your next level-up, on a glowing purple card. Each evolution can be taken once.

| Evolution | Requires | Effect |
| --- | --- | --- |
| Railgun | Multishot + Piercing Rounds | Bullets pierce every enemy and deal 25% more damage |
| Frost Blades | Orbiting Blades + Frost Aura | +1 blade, and blades freeze the enemies they cut (60% slow for 1.5 s) |
| Detonation | Explosive Rounds + Critical Hit | +10% crit chance, and critical hits explode on impact |

### Power-ups

| Power-up | Effect |
| --- | --- |
| 🟢 `+` Health | Restores 25 health |
| 🟡 `R` Rapid Fire | Shoots 2.5× faster for 6 seconds |
| 🔵 `3` Triple Shot | Fires three bullets at once for 8 seconds |
| 🟣 `S` Shield | Blocks the next hit you take |
| 🧲 Magnet | Pulls every XP gem on the map to you |
| ❄️ Freeze | Freezes all enemies in place for 4 seconds (bosses are slowed by half) |
| 💣 Bomb | Destroys every enemy on screen, clears enemy bullets and deals 8% of a boss's max health |

Health is the most common drop and the bomb is the rarest.

## Running Locally

No installation needed. Clone the repository and open `index.html` in any modern browser:

```bash
git clone https://github.com/Enes0102/incursio.git
cd incursio
```

For automatic reloading while editing, you can use the **Live Server** extension in VS Code.

## Project Structure

```
incursio/
├── assets/
│   ├── gameplay.gif   # Gameplay preview
│   └── sprites/       # Pixel art sprites (PNG)
│       └── tiles/     # Grass, fence, tree and decoration tiles
├── index.html         # Page and canvas element
├── style.css          # Page layout and styling
├── game.js            # All game logic: input, entities, effects, sound and rendering
├── README.md          # English documentation
└── README.tr.md       # Turkish documentation
```

## Built With

- JavaScript (ES6+)
- HTML5 Canvas API
- Web Audio API
- CSS

## Author

**Enescan Güleryüz** — [@Enes0102](https://github.com/Enes0102)

## License

This project is licensed under the [MIT License](LICENSE).
