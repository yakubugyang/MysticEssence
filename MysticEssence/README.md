# MysticEssence Token Contract

## Overview
MysticEssence is an arcane magic token system governed by celestial moon cycles. Wizards harness mystical essence through spell casting, arcane repositories, and collaborative rituals aligned with lunar phases.

## Token Details
- **Name:** MysticEssence
- **Symbol:** MYSE
- **Max Supply:** 99,999,999,999 MYSE
- **Theme:** Fantasy Magic & Celestial Cycles

## Core Features

### 1. Celestial Moon Cycle System
The contract operates on moon-based timing where each cycle represents a lunar phase. Advance cycles through the `advance-moon-cycle` function to progress through time.

### 2. Spell-Based Transfers
- Essence transfers require a 12-moon cooldown between castings
- Prevents magical exhaustion from rapid spell usage
- Each casting updates the wizard's spell chronicles

### 3. Arcane Repository
Wizards can seal their essence in protected repositories:
- **Seal:** Lock essence for preservation (measured in moon cycles)
- **Unseal:** Retrieve essence once the designated moon arrives
- Essence remains protected during preservation period

### 4. Mystical Rituals
Ritual masters can propose ceremonies with wizard participation:
- Rituals have conjuring and performance moon phases
- Community wizards can join before performance moon
- Time-locked based on celestial progression

## Functions

### Public Functions
- `advance-moon-cycle()` - Advances the celestial moon counter
- `cast-transfer-spell(essence, target-wizard)` - Transfer with cooldown
- `seal-in-repository(essence-stored, preservation-moons)` - Lock essence
- `unseal-from-repository()` - Retrieve sealed essence
- `join-mystical-ritual(ritual-id)` - Participate in rituals
- `propose-mystical-ritual(incantation, preparation-moons)` - Create new ritual

### Read-Only Functions
- `get-moon-cycle()` - Returns current moon cycle number

## Error Codes
- `u300` - Forbidden spell (unauthorized)
- `u301` - Mana drained (insufficient essence)
- `u302` - Spell recharge required (cooldown active)
- `u311` - No repository record found
- `u312` - Unseal moon not reached
- `u313` - Ritual not found
- `u314` - Ritual no longer accepting participants

## Usage Example

```clarity
;; Advance the moon cycle
(contract-call? .mysticessence advance-moon-cycle)

;; Cast a transfer spell
(contract-call? .mysticessence cast-transfer-spell u2000 'ST1WIZARD...)

;; Seal essence for 25 moons
(contract-call? .mysticessence seal-in-repository u7500 u25)

;; Propose a ritual
(contract-call? .mysticessence propose-mystical-ritual u"Summon the ancient guardians" u18)
```

## Lore
In the realm of MysticEssence, wizards draw power from celestial alignments. The moon's phases govern magical activities, ensuring balance between the arcane forces. Those who master the cycles become legendary spellcasters.

## License
MIT License