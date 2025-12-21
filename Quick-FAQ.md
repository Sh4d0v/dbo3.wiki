# Random questions and answers

<details><summary>What language is this engine created with?</summary>C# + Monogame</details>
<details><summary>Is there scripting support?</summary>No. Only the full source code is available.</details>
<details><summary>How many players can play at the same time?</summary>We know of documented and stable situations where there were around 200 players online on the server. There was no opportunity to test this with a larger number.</details>
<details><summary>How many maps, items, spells, classes, etc. can I create?</summary>Short answer: More than you'll ever need. Long answer: Potentially up to 2,147,483,647 of each. We don't think you will ever reach these limits - if you find any let us know!</details>

<details><summary>It's possible to change the sprite frame value?</summary>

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

<details>
<summary>How can I add a splash screen to my game?</summary>

1. Open `config.json` _(\Client and Editor\resources)_
2. Go to the last line and find `"IntroImages": []`
3. Add your images that will be in the splash screen in the `images` folder _(Client and Editor\resources\images)_
4. Copy your images's names between the two `[]` with double quote follow by the image's extension and a `,` between each image\
          ```Ex. "IntroImages": [] to "IntroImages": ["AGDPresents.png","bg.png","Intersect.png"]```
5. Save everything
</details>

<details>
<summary>How do I send an announcement to all players?</summary>

* In the console of the running server, type: `announcement “announcement content”`
</details>

<details>
<summary>How to fix the position of the logo in the main menu at 2K and 4K resolutions?</summary>

* Open `Client and Editor/resources/gui/layouts/menu/Logo.json`

Change:\
  `"AlignmentTransform": "0,-180",`\
to:\
  `"AlignmentTransform": "0,0",`\

and change:\
`  "Alignments": "Center",`\
to:\
`  "Alignments": "CenterH",`
* Save
</details>

<details><summary>How do I place the HotBar at the bottom center?</summary>

* Open `Client and Editor/resources/gui/layouts/game/HotBarWindow.json`

Change:\
`  "Alignments": "Top,Right",`\
to:\
`  "Alignments": "Center,Bottom",`
* Save
</details>