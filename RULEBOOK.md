# Treasure Island - Complete Rulebook

## Table of Contents
1. [Components](#components)
2. [Setup](#setup)
3. [Turn Structure](#turn-structure)
4. [Market Phase](#market-phase)
5. [Action Phase](#action-phase)
6. [Interception Phase](#interception-phase)
7. [Intel Auction](#intel-auction)
8. [End Game & Scoring](#end-game--scoring)

---

## Components

### Game Board
- Caribbean map divided into sea zones
- 4 starting ports (player bases)
- 12 neutral islands
- Trade route indicators

### Cards (80+ total)
- 20 Route Cards
- 25 Cargo Cards  
- 20 Event Cards
- 10 Intel Cards
- 10 Treasure Cards

### Tokens
- 40 Territory markers (10 per player, 4 colors)
- 60 Goods cubes (7 types)
- 30 Gold coins
- 4 Ship pawns
- 1 Round marker
- 1 Price tracker board

### Player Boards
- Warehouse (6 cargo slots)
- Treasury (gold storage)
- Fleet status

---

## Setup

1. **Board**: Place central board, shuffle all decks separately
2. **Players**: Each player takes:
   - 1 Ship pawn → place on starting port
   - 10 Territory markers in their color
   - 3 Gold coins
   - 1 Player board
3. **Market**: Set all goods prices to starting values
4. **Routes**: Draw 3 Route cards face-up
5. **First Player**: Youngest player goes first

---

## Turn Structure

Each round consists of 5 phases:

```
1. EVENT PHASE      → Draw and resolve Event card
2. MARKET PHASE     → Buy/Sell goods, prices adjust
3. ACTION PHASE     → Move ship, claim territory, trade
4. INTERCEPTION     → Resolve route interceptions
5. INTEL AUCTION    → Bid for next round's navy intel
```

---

## Market Phase

### Buying Goods
- Pay current market price
- Take goods cube → place in warehouse
- **Limit**: Max 6 goods in warehouse

### Selling Goods
- Sell goods at current market price
- Receive gold to treasury
- **Price Drop**: After ANY sale, that good's price drops 1

### Price Recovery
- At end of Market Phase:
- Any good NOT sold this round → price rises 1
- Prices cannot exceed MAX or drop below MIN

### Decay Check
At end of each round, check decay:

| Good | Decay Timer |
|------|-------------|
| Sugar | 2 rounds |
| Coffee | 2 rounds |
| Dyes | 3 rounds |
| Tea | 3 rounds |
| Silk | 4 rounds |
| Rum | Never |
| Gold | Never |

Expired goods are discarded!

---

## Action Phase

Each player gets **3 Action Points** per turn.

### Available Actions

| Action | Cost | Description |
|--------|------|-------------|
| Move | 1 AP | Move ship 1 zone |
| Claim Territory | 2 AP | Place marker on current zone |
| Trade | 1 AP | Buy/Sell at port (if at port) |
| Fortify | 2 AP | Add defense to territory |
| Attack | 2 AP | Contest enemy territory |

### Territory Control
- Place marker → you control that zone
- Control benefits:
  - Intercept passing trade routes
  - Block enemy movement
  - End-game victory points

### Combat (Attacking)
When attacking enemy territory:
1. Attacker rolls 2d6 + Attack bonus
2. Defender rolls 2d6 + Defense bonus
3. Higher total wins
4. Loser removes territory marker
5. Tie = defender wins

---

## Interception Phase

### Route Resolution
1. Reveal this round's active Route cards
2. For each route, trace the path on the board
3. Any player territory adjacent to route = INTERCEPTION

### Interception Rules
```
Route passes your territory?
→ Roll 1d6:
   1-2: Miss (ship escapes)
   3-6: Success! Gain 1 random Cargo card
```

### Multiple Interceptors
If multiple players can intercept same route:
- Each rolls separately
- Successful interceptors SPLIT the loot
- Only 1 Cargo card total per route

### Commission Rule ⚠️
If your territory is **adjacent to enemy base**:
- Enemy takes 50% of your interception profit
- Rounded down (minimum 0)

---

## Intel Auction

### Navy Patrol Threat
Each round, Navy patrols certain routes.
Ships caught by Navy lose ALL cargo!

### Auction Process
1. Draw top Intel card (keep face-down)
2. Starting with first player, bid gold:
   - Bid any amount, or pass
   - Bidding continues until all pass
3. Winner pays gold to bank
4. Winner SECRETLY views Intel card
5. Winner may share info (or lie!)

### Intel Card Contents
Shows which routes Navy will patrol NEXT round.
- Players can avoid those routes
- Or bluff others into bad positions

---

## End Game & Scoring

### Game End Triggers
Game ends immediately when ANY occurs:
- Treasury deck (Cargo cards) depleted
- One player controls 5+ territories
- 12 rounds completed

### Final Scoring

| Category | Points |
|----------|--------|
| Gold coins | 1 point each |
| Goods (at current price) | Market value |
| Territories | 2 points each |
| Largest trade network | +5 bonus |
| Most diverse goods | +3 bonus |

### Tiebreaker
1. Most territories
2. Most gold
3. Shared victory

---

## Quick Reference

### Price Track
```
MIN ←─────────────────────→ MAX
 1   2   3   4   5   6   7   8   9   10   11   12
```

### Decay Timers
- 🟫 Sugar/Coffee: 2 rounds
- 🟪 Dyes/Tea: 3 rounds  
- 🟨 Silk: 4 rounds
- 🟡 Gold/Rum: Never

### Action Costs
- Move: 1 AP
- Trade: 1 AP
- Claim: 2 AP
- Fortify: 2 AP
- Attack: 2 AP

---

## Designer Notes

This game emerged from wanting to capture the tension of real commodity markets while adding player interaction through territory control.

Key design decisions:
1. **Decay creates urgency** - Can't just hoard forever
2. **Commission rule prevents turtling** - Must expand carefully
3. **Intel auction adds bluffing** - Pure euro + social deduction
4. **All randomness hedgeable** - Skilled play rewarded

Playtest feedback welcome!

---

*Version 1.0 - January 2025*
