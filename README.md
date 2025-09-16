# SMPStat

**Version:** 1.0  
**Author:** Colerorel  
**Description:** SMPStat is a Minecraft plugin that allows players to earn and spend stat points to upgrade their abilities. Players gain stat points by killing other players and can use them to upgrade Strength, Health, Speed, and Wealth.

---

## Features

- Earn **Stat Points** by killing other players  
- Upgrade **Strength**, **Health**, **Speed**, and **Wealth**  
- Interactive **Stat Upgrade Menu** with clickable items  
- **Food Command:** Receive 16 steak if Health stat is level 2+ (5 min cooldown)  
- Upgrades affect player abilities (strength potion effects, regeneration, speed, etc.)

---

## Commands

### `/smpstat [help]`
- Shows help for SMPStat commands  
- **Usage:** `/smpstat help`

### `/stats`
- Opens the **Stat Upgrade Menu** to spend Stat Points  
- **Usage:** `/stats`

### `/food`
- Gives 16 steak if Health stat is level 2+  
- **Usage:** `/food`  
- **Cooldown:** 5 minutes per player  

---

## Stats Overview

| Stat     | Effect                                                                 |
|----------|------------------------------------------------------------------------|
| Strength | Increases damage or adds Strength potion effect (levels 1–3)          |
| Health   | Adds regeneration or increases max health                               |
| Speed    | Increases movement speed                                                |
| Wealth   | Adds Hero of the Village effect (higher levels give better effects)    |

---

## Installation

1. Download the plugin jar file  
2. Place it in your server’s `plugins` folder  
3. Start or restart your server  
4. Check console for the message: `SMPStat Enabled Created by Colerorel`  

---

## Notes

- Stat Points are earned by killing other players  
- Stat Points are used to upgrade stats via the `/stats` menu  
- All stat upgrades are **persistent** during the server session  
