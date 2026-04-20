# Game title: Organic Slide
## Overview
> * Organic Slide is a free singleplayer tile-sliding puzzle game that aims to entertain people while showing them differences and the flaws of the Non-organic products that appear flawless to people. 
* Theme
> * Common point of laboratory and nature
* Setting 
> * Players: Singleplayer 
> * Time estimation: Approximately 2 minutes per level 
> * Gameplay: The game takes place on a square-based grid where fruits must be arranged in a specific pattern. 
> * Prototype Scope: 10 different levels will be designed to test the mechanics and difficulty curve in the prototype phase. 
> * Atmosphere: A relaxing environment that focuses on logical solutions rather than time pressure. 
* Ludic Genre
> * Main Genre: Tile-Sliding Puzzle 
> * Sub Genre: Grid-based Puzzle
* Ludic Goal
> * To collect all the fruit and vegetables at each level by the movable boxes according to their type (Organic or Non-organic). The winning condition is satisfied when there is no fruit left. Player’s main motivation is to solve the puzzle in the fewest number of moves possible and pass to the next level. 
* Serious Game Genre
> * Educative & Entertainment (Edutainment) - Awareness raising
* Serious Goal
> * To create awareness among players about the difference between "organic" and "non-organic". Their looking will let players understand and separate each.
* Target platform(s)
> * Priority is Mobile(.apk format), also will be playable on PC through itch.io.
* Target Audience
> 1. People who interested in puzzle games
> 2. Children in school age that needs to be raised awareness about non-organic products and organic product differences 
* Elevator Pitch
> * Short elevator pitch here
* Product Scope
> * Engine: Godot Engine
> * Amount of Levels: 10 handmade levels for the prototype.
> * Grid System: Dynamic grid sizes that change depending on difficulty curve and level (e.g. 5x5 for the first level, 5x6, 6x6, etc. for further ones).
> * Ideal Playtime: Approximately 20 minutes for the prototype. (~2 minutes per level)
> * Resolution & Aspect Ratio: 1080x1920, 9:16 Fixed
> * Learning Curve: The first 2 levels are simple tutorials, further 8 levels are having progressive difficulty depending on difficulty curve
> * Performance Target: Easy access and stable 60 FPS even on mid PCs

## Mechanics

### Player Actions & Controls

**Movement Input:** The player uses WASD and Arrow Keys to choose a direction, movements are separated to identify organic and non-organic products. In mobile, movements are swipe based.
**Undo System:** If the player makes an accidental move, they are able to undo their move using Z button. In mobile, there will be button for undo option.
**Restart R:** A quick R key shortcut to instantly reset the level. In mobile, there will be button for restart option.

### Core Movement: Slide Mechanic
**Sliding:** Simple movement on grid, when player inputs the command through WASD or Arrow keys, boxes slide. The grid doesn’t move, but the object being targeted moves.

## Narrative

Elaborate here all in-game narrative related elements, such as characters, items and locations (missing yet)

## Visuals

* Sprites of non-organic and organic fruits and vegetables 
* Grid cell 
* Grid’s frame (walls) 
* UI 
* Background images and game cover image 
* Game mascot capybara 
* Separate boxes to collect organic and non-organic products 

## Gameplay & Flow

* Level Start: Level loads, the move counter is reset to 0, and the boxes and non-organic and organic products appear in the grids.
* Core Loop: Player uses the WASD and arrow keys to move the boxes across the designed grid.
* Feedback: When a fruit is collected by correct box, a simple "pop" sound and a visual effect shows up.
* Win Condition: When all the fruits on the grid have collected by correct boxes, the "Congratulations" screen appears and player can continue to next level.

## Assets

> * Volume slider
> * Mute/unmute music (also a keyboard button could work) 🔇
> * Credits
> * Saturation settings(this is little bit detail but if we can do this, would look so professional)
> * Resolution (again detail)
> * Grid Background (made by grid cells)
> * Fruits and Vegetables (organic & non-organic)
> * UI elements
> * Game cover and background images
> * Colorblind Mode (only if we complete the game early, we can consider doing it)

* Audio Assets
> * Sound effects for winning scene celebration
> * Sound effects for level complete
> * Sound effects for capybara
> * Sound effects for capture/collecting moment
> * UI Sound effects (Button click, slider arrange etc.)
> * 2 Soundtracks for general

## Placeholder

> * Grayboxing(?)




I am attaching the core loop scheme on [Miro board](https://miro.com/welcomeonboard/WmQ2cnR3enIzV2pLS3VNbmlBK2JXb0JDcXhNdU1zSmZyUXFRVHQyVWV1U1BSc2xkbVV0Z294NWdUblhtVW1RTlJPcXdaTHVKbHpQQ2k2SkRqQWU2Q056b1FDL2JTaW8wNmRBMG5SK1l2TTAyOXBmaHhodnkyV2NvWTJrdk9UenhzVXVvMm53MW9OWFg5bkJoVXZxdFhRPT0hdjE=?share_link_id=388488765706) if a problem happens, please let me know.

