# GDIM 31 Final: 2D
## Devlogs
### Milestone 1
· I chose 2D platform game
· I created the bubble diagram by dividing it in five parts, UI, GameController, Cat, Tile map and items.
· I mainly created cat parts and connection for tile map and other actions like players need to hit items.
· [Bubble Diagram](https://docs.google.com/drawings/d/1Uz9IH4kHUC908dmnnynaFP_cJwf06g-x0o47f8q6RdM/edit)


When I started working on my final, I forgot how to write private void Update() and was not sure what code belonged inside it. I remembered that the cat in MG6 could also move and jump, so I opened my old Player.cs to see how I checked keyboard input. After reading it again, I remembered that Update() runs every frame, so I put the movement, jump, and kick input there. For example, I used Input.GetAxis("Horizontal") to change the cat’s horizontal speed while keeping its current vertical speed. This lets the cat move left or right without stopping its jump or fall. I also understood the difference between Start() and Update() better. I only need to get the Rigidbody2D and Animator once in Start(), but I need to keep checking the player’s input in Update().


I also got stuck on the two Lists for my checklist because I was not sure what to put in each one. I worked through it with one mushroom. The mushroom on the platform is the object the cat needs to kick, while the mushroom picture in the checklist belongs to a separate UI row. I put the actual mushroom in GameController’s requireditem List and the UI row in HUD’s _checklistItems. Then, in HUD.SetRequiredItems(), I used a for loop to match the first item with the first row and the second item with the second row. I called SetItem(item) to give each row its item. I then understood that this method does more than show a picture. It also saves the actual item in _requiredItem, so the row remembers which object it represents. When the cat kicks that object, KickedItem() can find the right row and call FoundItem() to show the check mark. I also checked the Inspector to make sure both Lists had two entries and that their order matched.

### Milestone 2
· I added more details about item rarity to my diagram.
· I worked on common, uncommon, and rare items.
· I worked on showing the points and final score in the UI.
Breakdown Chart:<img width="1435" height="804" alt="截屏2026-11-30 下午6 04 45" src="https://github.com/user-attachments/assets/e4765c7f-3e64-4e98-983e-17fb41baf0e8" />


## Playtesting Reports
### Milestone 1
#### Report 1
For MingXuan Wang: During playtesting, I noticed that the player could jump repeatedly in midair without touching the ground.

#### Report 2
For Madden Jerome Vennes: The countdown timer stops at -0.0012 instead of 0.

### Milestone 2
#### Report 1
TODO.

#### Report 2
TODO.

## Open-Source Assets
- [Interior sprites](https://rcpstd.itch.io/interior-tileset-asset-pack-16x16)
- [Ninja cat sprites](https://opengameart.org/content/cat-fighter-sprite-sheet)
- [Food sprites](https://ghostpixxells.itch.io/pixelfood)
- [More food and item sprites](https://ipixl.itch.io/pixel-art-items-part-1)
