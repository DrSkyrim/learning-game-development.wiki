List of all scheduled meetings and their notes.   
Unless otherwise stated in the meeting Overview, Erik handles note taking and documentation.   

Since the game is using fruits and vegetables, and the conversation (prior 4.4.2026) has been using both terms, in the Meeting Notes the term Produce is used for both fruits and vegetables. If a topic had specific focus on either fruits or vegetables, it is highlighted by using the respective focused word.   

Retrospective notes are highlighted as [Retro]   
Note: if anything else was discussed during this meeting that I did not remember to collect, please ping me.   


# Post-Seminar Analysis Meeting [Retro]
## Overview
Meeting description: Design meeting, going over the Mikhail/Leonardo feedback and making a draft of Game Design Document (from Discord)   
Date: 23.03.2026   
Time: 13:30 - 16:00   
Location: A209 (Study Center's Group Rooms)   

Participants (first name):   
Alesia   
Cadgas   
Erik (assumed note taker)   
Martin   

## Notes
* analyzed the feedback received from the previous Friday (19.03.2026) seminar
* overall feeling: the direction is good for the serious and ludic goal, framing device needs to be correct
> * MDA => A is failing while M has a solid ground
> * main issue: points do not make sense if the player does not care about the replayability or highscores (/leaderboards)
* Erik presented one idea before the meeting: frame the game as a local grocery store trying to have a market edge against bigger chains
> * GMO produce would be easier to collect but reduce customer points, organic produce would increase/hold customer points
* Marting presented two ideas during the meetings
> 1. a sick being that needs proper food to survive
> > * making an emotional attachment for the game,
> 2. something shop and power-up related
> > * these notes are written 4.4.2026 so my memory of that idea is a bit fuzzy
> > * "The shop was basically to award player currency based on how well they performed which they could spend on power-ups" (Martin, 2026, Discord clarification [trust me, it happened])
* Martin's sick being was liked by other group members
> easy narrative decision
> easy to attach a mascot to the mix
* idea got polished as: an animal needs to be fed by one of the produce types (GMO or Organic) within the moves
> combines both Erik's "losing customer" and Martin's narrative hook
* GMO vs Organic food is less associated with points and more with the resources for the next level
> * initially discussion was about making point gaps/thresholds that the player would need to match in order to continue
> * this was seen a bit overwhealming and challenging for the core message perspective
> * core message: "local organic food is better but sometimes GMOs has to do"
> * discussion flourished towards restricting movement for the next levels, mimicking the idea that organic foods are more nutritious and thus recovering more
> * additionally, the team wanted to keep the time pressure out of the design
* Capybara as the mascot and the being for being sick
> * FIX: Martin joked about capybara but Erik picked up the idea when Cadgas was hyping it
> * chosen as the central character
> * discussion about having capybara with outfits (hats and shirts) to let the player to customize their process
> * Cadgas started to visualize how the web page can be implemented for that purpose
* agreed to have a Godot/GitHub-centered meeting next day (24.03.2026
   
_End of the meeting_   
    
# Godot/GitHub Meeting [Retro]
## Overview
Description: Martin gives basics about Godot and GitHub for rest of the team   
Date: 24.03.2026   
Time: 18:00 - 19:45   
Location: A207 (Study Center's Group Room) [Hybrid]   

Participants:   
Alesia   
Cadgas   
Erik   
Martin [online]   

## Notes
* the meeting starts late
> * the study group room was occupied by a person who had no booking
> * it took two reminders and 20 minutes before they left the group room 
* Martin provided an overview on Godot through Discord streaming
* First half: to assure that Erik and Cagdas had an overview of the engine
> * both have been working with Unity and other engines, thus connecting the dots with previous knowledge with the Godot logic
> * both have been working with some programming language, thus Martin showed how the programming part looks in Godot
* Second half: to assure Alesia has an overview of the engine
> * to streamline the process, the intention was to calibrate Alesia to use Godot's asset folders for presenting their art
> * Martin familiarized Alesia with Godot's art part and folder structure
* GitHub section
> * Martin promoted the idea that GitHub's issues could be used as a task manager
> * Erik was onboard with the idea, to limit the platforms used for the project
> > * Moodle
> > * Discord
> > * Gmail
> > * Classroom for other courses
> > * Too many platforms to keep track in
> * Martin provided an overview for Erik to issue and pull request structure
> * Martin provided an overview for Alesia how to push and pull via GitHub
* Level Builing discussion
> * Martin promoted the idea that levels could be build in JSON format
> * Erik hoped to have something like PuzzleScript type level building for more module approach
> * insert here tired and heated conversation that was circling in the middle of the Baltic Sea like Helsinki-Tallinn tunnel plan
> * both Erik and Martin realized that tilemapping is the solution
*  Martin & Alesia calibrating on tile size
> * agreed tile size: 64x64
> * Cagdas was included in the discussion, yet the screen resolution was left as their homework
* Following role updates
> * After Martin gets the first prototype done with tilemap, they can focus better with the mechanics and performance of the product
> * Alesia updates the tilemap according to polishes and inclusions 
> * Cadgas assumes Level Designer role with the tilemaps and scene structure
* Erik created some tasks in GitHub to test the feature
* Agreed that GitHub's Wiki serves the documentation place for
> * Meeting Notes
> * Game Design Document
> * Wish list (Designer), and
> * Open Q&A matters related to project (aka Wishlist for Artist and Programmer)
* The meeting ended up with more detailed conversation about the web page and capybara
> * Cadgas got really excited with the possibilities
> * Capybara's outfits were agreed to be reduced from hat+outfit combo to just hat for the MVP
> * the team encouraged to the designer to focus on core matters but include any potential ideas to wish list
> > * shops and using promotion codes from the web page to unlock stuff in the game was seen as wish list material until the team is confident to continue with the idea
* Minimum Valuable Product (MVP) was restated as
> * 10 levels
> * 3 different fruits/vegetables
> * playable on both PC and Mobile
   
_End of the meeting_   
    
# Easter Check-In Meeting
## Overview
Description: Check-in meeting regarding the progress and design matters   
Date: 03.04.2026   
Time: 18:30 - 19:45   
Location: Astra Ground Floor   

Participants:   
Alesia   
Cadgas   
Erik   
Martin   

## Notes
* Erik was late for the meeting about 15 minutes
> * if someone can, please provide me a summary about the event
* taking an overview of Cadgas's level design brainstorming and Alesia's prototype assets
> * Cadgas demonstrated level and game design ideas in an engine I was not familiar with
> * Demonstration was using Alesia's prototype assets
* Martin focused on keeping Cadgas in the "10 levels and 3 mechanics" realm
> * In 10 level structure, the game should introduce only 3 mechanics, addition to the core slide mechanic
> * During the meeting, ice-physics was the only additional mechanic discussed (see later bullet point)
> * In the One Pager, rotating the organic basket was presented as a potential mechanic (not discussed further yet) 
* Core mechanic discussion
> * Martin was in the belief that the game is using ice physics
> * Erik and Alesia were in the belief that the game is using tile-based movement
> * after a small and cold discussion between North and South Baltic Sea representatives, it was agreed that the game should use the tile-based movement and ice-physics would be introduced as a new mechanic 
* The core mechanic discussion also intersected with if the game should count tile movements or slides
> * both were seen doable and having own advantages
> * it was agreed that Martin chooses what they prefer for the next Friday (10.04.2026) prototype
> * if needed, the could mechanic can be A-B tested in the future
* Narrative build
> * it was discussed that the game should present in-game narration to tell the player about
> > * the premise of the game
> > * the new mechanic
> > * the end of the game
> narration was suggested to be cutscene-based
> > * Erik had a concern that cutscenes break the game flow for the bus game design
> > * Martin and Cadgas assured that cutscenes would not appear after each level
> > * flag to have the cutscene skipped if the player has already seen it (wishlisted?)
* the team brainstormed the idea to use comic strips as cutscenes
> > * four panels
> > * no text
> > * focus on what is ahead
* aesthetics of the game
> * Erik had another concern about what is the setting for the puzzles
> > * how does the puzzle area look like
> * the two premise ideas were discussed: a grocery store and a farmland
> * for now, the grocery store layout was chosen
> > * due to the ice-physic idea, the grocery store made the most sense with "wet floor" idea
> > * it was difficult to think what would be slippery in the farmland
* Alesia and agreed sheets
> * what was presented in front of Erik, it seemed that all assets were in the same sheet
> * it was agreed to separate visual assets in following categories
> > * tile map (the area where puzzle happens) [Level]
> > * baskets (the object the player can control) [Token]
> > * produce (objects the player collects) [Collectables]
> * all sheets should be 640*192 (10x3 when calculated by the agreed tilesize)
> * there should be 5 sheets
> > * tile map
> > * GMO Produce
> > * Organic Produce
> it was agreed that the sheets should be created but there should be only the bare minimum for the Friday prototype
> > * wall for the tilemap
> > * one fruit per type (GMO/Organic)
> > * different sized baskets
> * NOTE: on 4.4.2026, it was further discussed that the basket could/should be categorized even deeper due to the different sizes and how they occupy tiles
> > * 1x1 baskets
> > * 2x2 baskets
> > * 3x3 baskets
> > this topic will be returned later
* focus of the Friday 10.04.2026 Prototype
> * it was agreed that the project is skipping the graybox stage
> > * it could be argued that graybox does not make sense in 2D environment
> * the Friday 10.04.2026 prototype was defined as "white-ishbox"
> * scope
> > * simple slide puzzle mechanic
> > * keyboard to control baskets
> > > * WASD for one basket, arrow keys for the other
> > * 3 levels
> > > * simple levels to test the mechanics and baskets
* Martin requested more time to research and play with how mouse and touch controls can exist at the same time in Godot
> * this was also reason to use keyboard for the white-ishbox
> * Erik had a comment about the unintented multiplayer aspect with the keyboard layout
> > * this increased a 5 minute discussion
> > * the main concern was that the multiplayer aspect would conflict with the serious goal
> > * the comment was taken as a side note and agreed to be relevant only if the course responsible makes an interdisciplinary action to force the project the re-evaluate the idea
* Level design discussion over the reference game
> * Alesia presented the 10 reference pictures of the first 10 levels in the Drop the Cat game (later the reference game) 
> * Slight discussion if those level should be recreated directly or not
> * Martin tested the reference during the meeting
> > * Cadgas had tested it prior the meeting
> > * Erik saw 5-minutes of playtime when Alesia pitched the idea
> * it was agreed that the reference pictures should be used as a direction but not the foundation
> > * the reference game and our game do not share the goal
> > > * the reference game's goal: collect all cats in respective baskets
> > > * our game's goal: collect either all GMO or organic produce in their respective baskets
> > * the reference game and our game do not share the focus on the mechanic
> > > * the reference game's focus: multiple different shaped baskets depending on the level
> > > * our game's focus: only two baskets per level (as for now)
> * the focus should be to get the white-ishbox prototype done so a proper understanding of the level design challenges could be studied
   
_End of the meeting_   

# Post-Team Assignment 2 Meeting
## Overview   
Date: 28.04.2026   
Time: 14:15 - 15:15   
Location: A210 (Group Class Room)  
Description: [Agenda]  
* Review playtest observations   
* Calibrate the design direction   
* Establish art/code targets for next on class playtest   
* Plan playtest session for this Friday   
   
Participants:   
Alesia   
Cadgas   
Erik   
Martin   

## Notes
* meeting started with the Producer checking how the team members are, and none of them responded by stating a state of feeling   
* all members shared their observations from the playtest   
> * general consensus was that the lack of story heavily impacted the playtest plan   
> * the onboarding levels were seen too easy
> * the programmer raised the observation feedback that the first 5 levels can be implemented as Tutorial Mode
> * the latter half of the build was not perceived happily by the team yet it provided a good opportunity to collect bug fixing data
* observation feedbacks which team agreed to ignore for the current scope of the project
> * the designer raised the observation feedback about a mode where the player would compete against the AI
> * this feedback was chosen to be included in the "further development wish list" because the mode was not seen relevant for the serious goal the project has
> * the producer requested to ignore the feedback from one of the 3 "new to the concept" playtesters entirely because lack of the attitude of the tester and how the tester did not provide any valuable insights/feedback
> * the only unique information that the tester provided which was not documented by that time was that the first iteration cannot be classified as a game nor even a mini-game
> * the same tester was the only tester who refused to have any brainstorming conversation with observers to tackle potential issues they perceived during their gameplay
> * all other points that the same tester provided (such as narrative guidance, onboarding, control information and difficulty curve) were already brainstormed with the previous testers (one of them being "new to the concept")
> * the producer saw this particular playtesters feedback being unrespectful for the work that the team has done, especially when other non-course related projects affecting the workload of this project are considered
> * rest of the team approved the producer's wish
* design related focus
> * artist was directed to have focus more on the story introduction and end of the level images instead of animations, to tackle better the main concern of the playtest
> * programmer was requested to focus this week on bug fixes and creating placeholders for the artist's work, so for the next week the programmer can focus properly on the touch screen inputs
> * programmer agreed to implement the first 5 levels as the Tutorial Mode
> * designer was requested to focus on polishing the latter 5 levels to feel like they are in the same game
> > * levels were broken for many purposes, thus it was difficult to evaluate if they were working
> > * as the general feedback of the playtest was that the game was too easy, a proper level design focus can be applied
> > * the producer asked the designer to redesign levels to meet 8x8 tile structure and have specific purpose (onboarding, verify, challenge)
> > * the designer asked if they can design up to 20 levels; producer stated that they can but the designer should be ready to cut those level to 10 in the later iterations so they have a proper time to focus on polishing the game feel for each level
> * the designer was also requested to specify how the gameplay screen looks like, so rest of the team has a better understanding how UI elements fit the game
* other design related topics
> * the programmer requested the information about new mechanics to be implemented, as they should be there now or we are out of time
> * only ice physics were asked to be implemented if there is a time
> * the designer asked if the tile size can be reduced
> * for the time being, the producer stated the 48x48 can be tested; the programmer saw the request easy to do but they did not see a proper validation for it; the artist's work was seen more snowballing
> * the producer asked about the itch.io build to be done by this Friday so another playtest can be arranged; the programmer was willing to make any build that the producer requests (there might be some issues to recognize sarcastic tones in the transcription)
> * the artist requested the verification for their list of assets needed; the producer asked if they are in the GitHub and promised to check that later
> * the programmer requested to the producer to list all agreed tasks with pen and paper so they are not forgotten
* tasks and upcoming Friday testing
> * the producer stated for programmer and artist that they do not need to get all tasks done by Friday, the priority should be in the story introduction and level ending scenes
> * itch.io build was also stated as a priority despite not having the touch input, so on Friday the itch.io page can be tested with the playtesters
> > * screen size adjustments
> > * removing the need of 48x48 tiles due to the target hardware
> * for the upcoming Friday, there has to be something changed from the previous Friday to justify the playtest plan and session
> * the producer reminded the mentality that a game should be ideally tested at least once a week
* since the time ran out, the proper discussion on arranging the play testing for Friday will be handled later
   
_End of the meeting_   
     