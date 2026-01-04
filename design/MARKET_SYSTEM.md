# Market System Design Document

## Overview

The Dynamic Market is the economic heart of Treasure Island. This document details the design rationale and mathematical foundations.

## Design Goals

1. **Create meaningful timing decisions**
2. **Prevent dominant strategies**
3. **Enable player interaction through market manipulation**
4. **Balance risk/reward across goods tiers**

---

## Price Elasticity Model

### Base Formula
```
New Price = Current Price + (Supply Modifier) + (Demand Modifier)

Supply Modifier:
  - Each unit sold: -1
  - No units sold: +1

Demand Modifier:
  - Event cards may add ±1 to ±3
```

### Price Bounds

| Good | Min | Start | Max | Range |
|------|-----|-------|-----|-------|
| Sugar | 1 | 2 | 5 | 4 |
| Coffee | 1 | 3 | 6 | 5 |
| Dyes | 2 | 3 | 6 | 4 |
| Tea | 2 | 4 | 7 | 5 |
| Silk | 3 | 5 | 9 | 6 |
| Rum | 4 | 6 | 10 | 6 |
| Gold | 6 | 8 | 12 | 6 |

### Design Rationale

**Tight ranges for common goods (Sugar, Coffee)**:
- Quick price swings
- Forces rapid decisions
- Low risk, low reward

**Wide ranges for precious goods (Silk, Rum, Gold)**:
- Slower price movement
- Rewards patience
- High risk, high reward

---

## Decay System

### The Problem
Without decay, players would simply hoard goods and wait for maximum prices. This creates:
- Boring gameplay (no decisions)
- Runaway leader (first to max price wins)
- No interaction (everyone plays solitaire)

### The Solution: Time Pressure

```
Decay Timer by Tier:

Tier 1 (Common):    ██░░░░ 2 rounds
Tier 2 (Medium):    ███░░░ 3 rounds  
Tier 3 (Precious):  ██████ Never

Sugar ──┐
Coffee ─┴── 2 rounds (most pressure)

Dyes ───┐
Tea ────┴── 3 rounds (moderate)

Silk ───────── 4 rounds (patience rewarded)

Rum ────┐
Gold ───┴── Never (storage cost instead)
```

### Decay Creates Decisions

Every turn with decaying goods, players face:

```
Current: Sugar at price 3, decays in 1 round

Option A: Sell now
  → Guaranteed 3 gold
  → Price drops to 2

Option B: Wait
  → IF no one sells: price → 4
  → IF someone sells: price → 2
  → IF timer expires: lose everything

Expected Value Analysis:
  P(no sell) × 4 + P(sell) × 2 + P(expire) × 0
```

---

## Market Crash Mechanic

### Trigger Condition
When 3+ players sell the same good in one round:
```
MARKET CRASH: Price drops to MINIMUM immediately
```

### Purpose
- Punishes herd behavior
- Creates "chicken" game dynamics
- Rewards reading opponents

### Example Scenario
```
Round 5: Silk at price 8 (near max)

Player thoughts:
- "Everyone wants to sell at 8..."
- "But if we all sell, crash to 3!"
- "Should I sell at 7 before the crash?"
- "Or bluff that I'll sell to scare others?"
```

---

## Storage Constraints

### Warehouse Capacity
Each player: **6 cargo slots**

### Design Purpose
1. **Prevents infinite hoarding**
2. **Forces sell decisions**
3. **Creates opportunity cost** (can't buy new if full)

### Strategic Implications
```
Full warehouse scenarios:

Option A: Sell low-value goods
  → Free space for better goods
  → Accept loss on current stock

Option B: Hold and pass
  → Miss buying opportunities
  → Wait for better prices

Option C: Upgrade storage (expansion)
  → Costs 5 gold
  → +2 slots permanently
```

---

## Goods Tier Analysis

### Tier 1: Common (Sugar, Coffee)
```
Characteristics:
- High availability
- Fast decay (2 rounds)
- Low profit margin
- Quick turnover strategy

Best Strategy: Volume trading
- Buy low, sell at +1 or +2
- Don't hold, keep rotating
```

### Tier 2: Medium (Dyes, Tea, Silk)
```
Characteristics:
- Moderate availability
- Medium decay (3-4 rounds)
- Good profit potential
- Balanced risk/reward

Best Strategy: Market timing
- Buy during crashes
- Sell during peaks
- Watch opponent behavior
```

### Tier 3: Precious (Rum, Gold)
```
Characteristics:
- Rare availability
- No decay
- High profit potential
- Takes storage space

Best Strategy: Long-term investment
- Buy whenever available
- Hold for maximum price
- Use as auction currency
```

---

## Interaction With Other Systems

### Route Interception
```
Intercepted cargo enters at BASE price
→ If market is high: immediate profit
→ If market is low: storage burden

Creates decision: intercept or let pass?
```

### Intel Auction
```
Intel costs GOLD
→ Depletes trading capital
→ Trade-off: information vs. purchasing power
```

### Territory Control
```
More territories = more interception chances
BUT
Commission rule = profit sharing with neighbors

Optimal territory count depends on market state
```

---

## Balancing Levers

For playtesting adjustments:

| Parameter | Effect of Increase |
|-----------|-------------------|
| Decay timer | More hoarding, slower pace |
| Price range | More volatility, bigger swings |
| Starting gold | Faster early game |
| Warehouse size | Less pressure, more hoarding |
| Crash threshold | Easier crashes, more chaos |

### Current Tuning Philosophy
- Decay timers: **Aggressive** (forces action)
- Price ranges: **Moderate** (readable but dynamic)
- Warehouse: **Tight** (constant pressure)
- Crash threshold: **3 players** (common but not trivial)

---

## Playtest Observations

### Issues Found & Solutions

**Issue**: Sugar/Coffee too weak, ignored by players
**Solution**: Reduced decay to 2 rounds, making them viable for quick flips

**Issue**: Gold hoarding dominated late game
**Solution**: Added storage cost (Gold takes 2 slots)

**Issue**: Market too predictable
**Solution**: Added Event cards with price modifiers

---

## Future Considerations

### Potential Expansions
1. **Smuggler variant**: Black market with different prices
2. **Contract cards**: Guaranteed buyers at fixed prices
3. **Weather events**: Regional price modifiers

### Complexity Budget
Current complexity: ★★★☆☆ (Medium)
Target complexity: Stay at medium for accessibility

---

*Document version 1.0 - For designer reference*
