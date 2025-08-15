# Python Adventure Game

A text-based adventure game inspired by Fighting Fantasy, featuring exploration, combat, puzzles, and treasure hunting.

## How to Play

Run the game:
```bash
python3 adventure_game.py
```

Run tests:
```bash
python3 tests/test_game.py
```

## Story

You are an adventurer seeking the legendary Dragon's treasure hidden in ancient caves. Explore the underground maze, collect weapons and items, solve puzzles, and find the hidden lever to awaken the Ancient Dragon for the final battle!

## Sample Commands

**Movement & Exploration:**
- `look` - Examine your surroundings
- `go north` - Move in a direction (north, south, east, west)
- `take rusty sword` - Pick up items
- `drop bread` - Drop items from inventory

**Combat:**
- `attack goblin` - Start combat with enemies
- `fight` - Continue attacking in combat
- `flee` - Attempt to escape combat

**Inventory & Items:**
- `inventory` - Show your items (5 slot limit)
- `use healing potion` - Consume food/potions to heal
- `use iron sword` - Equip weapons for combat bonus

**Character:**
- `stats` - View SKILL, STAMINA, LUCK
- `test luck` - Roll 2d6 vs LUCK (for traps/special situations)

**Game Management:**
- `save` - Save your progress
- `load` - Load a saved game
- `help` - Show all commands
- `quit` - Exit game

## Game Features

- **Fighting Fantasy Stats**: SKILL (7-12), STAMINA (14-24), LUCK (7-12)
- **Turn-based Combat**: Roll 2d6 + SKILL, highest total wins and deals 2 damage
- **5-Slot Inventory**: Manage limited space for weapons, food, potions, keys
- **10 Explorable Rooms**: Cave system with puzzles, traps, and secrets
- **NPCs & Trading**: Talk to characters, some may have items to sell
- **Save/Load System**: JSON-based game state persistence
- **Progressive Story**: Find the ancient lever, awaken the dragon, claim victory!

## Map Overview

```
[Entrance] ─ [Merchant Camp]
     │
[Tunnel] ─ [Storage Room] (Goblin + Bronze Key)
  │   │
  │   [Chamber] ─ [Armory]
  │      │ (locked with Bronze Key)
  │   [Deep Cave] ─ [Hermit Cave] (Ancient Lever)
  │      │ (Orc + Silver Key)
  │   [Treasure Room]
  │      │ (locked with Silver Key)
  │   [Dragon Lair] (locked with Gold Key)
```

## Tips

1. **Collect the Rusty Sword** from the entrance for combat advantage
2. **Fight the Goblin** in the storage room to get the Bronze Key
3. **Defeat the Orc** in the deep cave for the Silver Key  
4. **Find the Ancient Lever** in the hermit's cave and use it
5. **Get the Gold Key** from the treasure room to access the dragon
6. **Heal frequently** with food and potions between fights
7. **Test your luck** when facing traps to avoid damage

Good luck, adventurer!# python_adventure
