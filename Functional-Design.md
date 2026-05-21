## Table of Contents
 
- [Game Overview](#game.overview)
- [Gameplay Loop](#gameplay.loop)
- [Win Condition & Scoring](#win.condition..scoring)
- [Players & Connection](#players..connection)
- [Controls](#controls)
- [Items & The Alarm](#items..the.alarm)
- [Camera](#camera)
- [Animations & Visual Feedback](#animations..visual.feedback)
- [UI Overview](#ui.overview)
- [Out.of.Bounds](#out.of.bounds)

---
 
## Game Overview
 
The player uses their **phone as a controller** to move a bug character displayed on a **TV screen**. The game takes place inside a art gallery inside of a tree. The bug is a trespasser. The goal is to steal as many trinkets from the gallery as possible before being caught.
 
Up to **4 players** can join the same session, each controlling their own bug from their own phone.
 
---
 
## Gameplay Loop
 
```
Players connect via phone
        ↓
All bugs spawn in the art gallery
        ↓
Players explore and find items
        ↓
A player picks up an item → alarm triggered → timer starts
        ↓
Players race to collect as many items as possible before time runs out
        ↓
Timer expires → round ends → score screen
        ↓
Stars awarded based on total items collected
```
 
---
 
## Win Condition & Scoring
 
The round ends when the timer runs out. Players are scored on how many items they collected during the run. The score is converted into a **star rating out of 3**.
 
| Stars | Condition |
|---|---|
| ⭐⭐⭐ | Collected a lot of items |
| ⭐⭐ | Collected a moderate amount |
| ⭐ | Collected few items |
  
---
 
## Players & Connection
 
The game supports **1 to 4 players**. The game is hosted on a TV, which would be cast to a TV to be played. Each player connects from their phone by scanning a **QR code** or filling in an **IP Address** displayed on the TV screen.
 
Once scanned, the phone becomes the controller for that player's bug.
 
| Step | What the player sees |
|---|---|
| 1 | QR scanner opens automatically on the phone |
| 2 | Player scans the QR code shown on the TV |
| 3 | Phone connects and the controller UI appears |
| 4 | Bug spawns in the gallery on the TV screen |
 
If a player disconnects, the QR scanner reopens automatically so they can rejoin.
 
---
 
## Controls
 
All input comes from the player's **phone**. The controller UI consists of two elements:
 
| Control | Input | Action |
|---|---|---|
| Movement | Joystick (left side of screen) | Moves the bug in any direction |
| Grab | Button (right side of screen) | Picks up or drops an item |
 
The TV screen shows the game world. The phone only shows the controller UI. Players watch the TV to see what their bug is doing.
 
---
 
## Items & The Alarm
 
Items are **trinkets** scattered around the tree gallery. They are placed at spawn points at the start of each round.
 
### Picking up an item
 
When any player picks up an item:
 
1. The item attaches to the bug and is carried visually
2. An **alarm is triggered**
3. A **countdown timer starts**. The heist is now on
Players should try to grab as many items as possible before the timer runs out.
 
### Item properties
 
Each item has a rarity tier. Higher rarity items contribute more to the score.
 
### Dropped or lost items
 
If a bug goes out of bounds while carrying an item, the item is removed. The bug is respawned at a set spawn point.
 
---
 
## Camera
 
The camera follows **all active players at once**, automatically adjusting its zoom and position to keep every bug in frame. As players spread out across the gallery, the camera zooms out to show the full play area. When players are close together, it zooms back in.
 
Players cannot control the camera. It is fully automatic.
 
---
 
## Animations & Visual Feedback
 
The bug has three animation states visible to all players on the TV screen:
 
| State | Trigger | What the player sees |
|---|---|---|
| Idle | Player is not moving | Bug stands still |
| Walking | Player moves the joystick | Bug walks in the input direction |
| Carrying | Player is holding an item | Bug carries the item visually |
| Special idle | Player has been idle for a random duration | Bug plays a unique idle animation |
 
The special idle triggers automatically after the bug has been still for a few seconds, adding personality to the character when players are not moving.
 
---
 
## UI Overview
 
### On the phone (client)
 
| Screen | When it appears |
|---|---|
| Home screen | On launch |
| QR scanner | After clicking `Play` on the home screen, and after a disconnect | 
| Manual connection | Player taps the `manual` button |
| Controller | After successfully connecting |
| Settings | Accessible from Home screen |
| Control settings | Accessible from settings |
 
### On the TV (host)
 
| Screen | When it appears |
|---|---|
| Lobby | Waiting for players to connect & displays QR Code |
| Game | Once the session is running |
 
---
 
## Out-of-Bounds
 
A trigger zone below the map catches anything that falls off the play area.
 
. **Items** that fall out of bounds are removed from the world
. **Bugs** that fall out of bounds are teleported back to a set spawn point
This prevents players from getting permanently lost outside the play area.