# Random questions and answers

<details>
 <summary>It's possible to change the sprite frame value?</summary>

 * Open `Server -> Resources -> config.json` and change:
```json
"Sprites": {
    "IdleFrames": 4,
    "NormalFrames": 8,
    "CastFrames": 4,
    "AttackFrames": 4,
    "ShootFrames": 4,
    "WeaponFrames": 4,
    "NormalSheetAttackFrame": 3,
    "NormalSheetDashFrame": 1,
    "MovingFrameDuration": 200,
    "IdleFrameDuration": 200,
    "TimeBeforeIdle": 4000
```
</details>

<details>
 <summary>Where are all the .JSON files located?</summary>

**In Game:** `.\Client and Editor\resources\gui\layouts\game\*.json`\
**In Main Menu:** `.\Client and Editor\resources\gui\layouts\menu\*.json`\
**Language (client):** `.\Client and Editor\resources\client_strings.json`\
**Credits:** `.\Client and Editor\resources\credits.json`\
**Text colors:** `.\Server\resources\colors.json`
</details>

<details>
<summary>What values can I set for the “Alignments” attribute in .json files for the GUI?</summary>

```markdown
You need to change the value of “Alignments”: “<value>”,

   To the Right Top -> "Alignments": "Right,Top",
   To the Left Top -> "Alignments": "Left,Top",
   To the top center -> "Alignments": "CenterH",
   To the Center -> "Alignments": "Center",
   To the Center Right -> "Alignments": "Center,Right",
   To the Center Left -> "Alignments": "Center,Left",
   To the Right Bottom -> "Alignments": "Right,Bottom",
   To the Left Bottom -> "Alignments": "Left,Bottom",
   To the Center Bottom -> "Alignments": "Center,Bottom",
```
</details>