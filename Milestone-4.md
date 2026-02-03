# Milestone 4: Design Document (Game View)

## Quick Navigation/Table of Contents
* [External Links](#external-links)
* [Game View](#game-view)
  * [MDA Framework](#mda-framework)
    * [Design & Aesthetics](#design--aesthetics)
    * [Dynamics & Gameplay](#dynamics--gameplay)
    * [Mechanics](#mechanics)
    * [Flow](#flow)
  * [Detailed Overview](#detailed-overview)
    * [Walkthrough](#walkthrough)
    * [Locations](#locations)
    * [Objects](#objects)
    * [Characters](#characters)
    * [Mechanics](#mechanics-1)
    * [Branching Paths Summary](#branching-paths-summary)
* [Role View](#role-view)
* [Milestone View](#milestone-view)

---

# External Links

* [Pitch Presentation](https://docs.google.com/presentation/d/1i0tsNJTiZsx1XgZ8Gz0Q6Rr050zAjoKihn5oLfzhSqc/edit?usp=sharing)
* [Milestone 2 Wiki](https://github.com/azya404/SUNSET16/wiki/Milestone-2) (an initial comprehensive design doc that exceeded original M2 requirements)
* [Paper Prototype Video](https://drive.google.com/file/d/1PEYq3PPrXj11r4ZSfgYaPQL_Av9M1lTk/view?usp=drive_link)
* [Paper Prototype Written Discussion](https://drive.google.com/file/d/1ls-rgOLeTh_9d2YZrfY-Cdo4aeLzonwA/view?usp=drive_link)

[Master Project Board](https://github.com/users/azya404/projects/1)  
[Milestone View](https://github.com/users/azya404/projects/1/views/5)  
[Role View](https://github.com/users/azya404/projects/1/views/6)  
[Internal Milestone tracker](https://github.com/users/azya404/projects/1/views/8)  

* [System Architecture Whiteboard on canvas](https://www.canva.com/design/DAG_0kIDTu8/eIaBvcAJisEniLDKFz8opA/edit) - for system architecture and scene/ui flow (in progress, awaiting weekly meeting with EP)
* [Game Overview/Flow Whiteboard also on canvas](https://www.canva.com/design/DAG---3W8GM/hzqxMKALaHmvFRfG49913w/edit?utm_content=DAG---3W8GM&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton) - our visual brainstorm and flow/sequence board (discord chats converted into visuals and order)

---

# Game View
## MDA Framework
### Design & Aesthetics
The desired player experience and feelings and the design choices associated with that:
* Melancholic, monotonous/repetitive, eerie, isolating and lonely, along with an oppressive atmosphere and environment.
* A limited colour palette (cool greys, whites, light blues - think sci-fi corporate colour palette) except for certain points of interest like parts of the lounge room.
* A semi-realistic art style, with an emphasis on a grim space/corporate/minimalistic aesthetic.
* An isolating feeling with the lack of physical human touch. Any human interaction is limited to the console chat feature, with a co-worker that the Player never sees physically.
* Mechanical looking/feeling, with an emphasis on conformity 
* The ending has two main branches:
  * Freedom/relief/hopeful/new start if the player chooses the good ending
  * Hopelessness/bleakness/futility if the player chooses the bad ending
### Dynamics & Gameplay
Gameplay that will be used to achieve the above experience and aesthetic:
* Exploring the ship and completing regular/puzzle tasks to progress the story and discover lore (dependent on whether the Player chooses to take the pill or not).
* Making choices that will lead to branching paths and endings (taking the pill in the morning, first to three).
* Programmed day cycle based around work shifts (after each task is complete, the environment lighting changes).
* There’s a lack of other people (NPCs) on the ship, further cementing the isolating feeling we want on the SUNSET16.
* Slowly fading character (or altering the character’s contrast or saturation) if the player goes down the “bad” route of taking the pill.
* Limited items/objects to interact with, except for the maintenance tasks/puzzles the AI informs you to do, along with the chatroom console and other minor features.
* Mechanical sliding doors with lights indicating unlocked/locked.
* The only person you can interact with is Albert, and only through a screen/chat.
* DOLOS-XIII is very impersonal in his voicelines, treating the player like a data point or test subject.
* Music is more electronic and rhythmic.
  * Good ending being a contrast by having warm/bright colours and more natural music (guitar).
  * Darker music upon reaching the bad ending, with dialogue that implies the situation remains grim.
### Mechanics
Mechanics and choices the player will be able to make:
* A menu with a choice that results in the player progressing towards one ending or the other.
* Movement in a 2D space, walking between rooms.
* Completing various tasks/puzzles around the map, interacting with them via their own menus.
* Completing certain puzzles progresses the player towards escaping.
* Interacting with Albert via a selection-based chat system.
### Flow
Each of these categories are to play into one another in a way such that the mechanics encourage certain gameplay decisions, which in turn create the desired environment and experience.
Some direct examples:
* Player being able to interact with Albert. --> Having choice-based conversations that reveal information or have the player build an artificial connection with Albert. --> A feeling of loneliness and longing as a result of there being no other people on the ship and feeling distant from only being able to have online chats with Albert.
* Puzzles to complete that work towards escaping after a choice to not take the pill. --> Working towards escaping after exploring the ship and choosing to disobey the instructions of DOLOS-XIII. --> A sense of desperation and motivation as the player works towards freedom from the prison of the ship and mindlessly serving the AI.
## Detailed Overview
### Walkthrough
The game starts with a visual novel-style cutscene of the main character (Andromeda) being left alone at what was supposed to be her wedding, with a transition to where the player wakes up in their room onboard the SUNSET16. There, they’ll be prompted to take a daily capsule injection given to them by DOLOS-XIII, and then talk with Albert (a crewmate) via a console. The conversations on the console will be scripted and menu-based (as per any regular dialogue tree). On the first day, when the capsule injection is required, the player will head towards one of three tasks to complete (wires, pressure, circuits), having to complete two variants of that task (easy to medium difficulty). Once this task is done, the player will head back to their room, talk with Albert, and go to bed. The next day starts the same, with a visual-novel style cutscene that elaborates more on Andromeda’s past after being left by her former fiancé, before waking up and needing to take her daily capsule injection. However, Andromeda ends up breaking her capsule before injecting it into her body. Reasoning that skipping a dosage for one day after taking it daily for 5 years couldn’t cause any harm, she decides to hide/lie about this information to DOLOS-XIII and continue with her daily routine. However, since the player doesn’t take the pill, the player would have to complete a hard version of a task, along with a “secret” puzzle unbeknownst to DOLOS-XIII, which contributes to one of two ways to end the game. Same as before, after these tasks are complete, the player walks back to their room, talks with Albert, and sleeps. During the following three days, the player will be given a choice of whether or not to take the pill; if they do, the colours will desaturate and they will make progress towards the bad ending. If they don’t, colours will continue to re-saturate, more slight changes to the ship will occur, and the player will be given harder tasks that give them access to more of the ship. Not taking the pill will eventually give them access to an escape pod, let them refuel it, and take them back to Earth, which will be the good ending. However, if the player decides to complete more days on the pill instead of off it, the pills will tally towards a total, and once enough pills are consumed, the bad ending triggers (staying trapped and nearly lifeless on the ship).
### Locations
* Andromeda’s room (the “home base”) - Where each day starts with the player waking up from sleeping in their pod. Contains the pill and computer to talk with Albert. Player actions include: 
  - Wake up from sleep pod to start the day
  - Approach the mirror to make the daily pill choice (forced Days 1-2, player choice Days 3+)
  - Access the computer to have dialogue-tree conversations with Albert
  - Read collected USB stick lore via the computer application
  - Return to sleep pod to end the day/shift
* Hallways (connecting all rooms) - Transitions between other rooms on the ship where DOLOS-XIII will give announcements to the player (good morning, all tasks completed, etc.). Player actions include: 
  - Traverse between rooms using WASD movement
  - Receive DOLOS-XIII's announcements via intercom
  - Pass through mechanical sliding doors (lights indicate locked/unlocked status)
  - Observe environmental changes based on pill status (desaturation/re-saturation)
* Hub/lounge room - A large room in the ship which branches off into several other task rooms, mostly containing couches, tables, and assorted decorations. May lead to other hallways where secret/hidden rooms may be unlocked. Player actions include: 
  - Transit through to access branching task rooms
  - Notice environmental details that reinforce the isolating atmosphere
  - Experience day/cycle lighting changes after completing tasks
* Task rooms (i.e. maintenance room) as well as secret rooms - Places in the ship where the player will have to complete tasks/puzzles as part of their daily routine but also to advance towards escaping. Includes various rooms that each add to the feel of a spaceship and have their own theme/functionality. Connected by hallways and the lounge. Player actions include: 
  - Complete the wire grid reconnection puzzles (Easy-medium if pill taken, hard if refused)
  - Solve valve transfer puzzles (Easy-medium if pill taken, hard if refused)
  - Activate button/switch combinations following logic gate rules (Easy-medium if pill taken, hard if refused)
  - Complete secret puzzles unbeknownst to DOLOS-XIII (only on a pill refusal day and inside a secret room)
  - Collect key items required for escape pod activation (only on a pill refusal day | within a hidden room)
  - Progress toward the good ending escape path (must refuse pill three times in total{not consecutive}, plus all hidden puzzles and hidden objects to be collected for good ending to play)
* Escape pod room - The final room of the good ending where one last puzzle is to be solved before the player can escape the ship and head back to Earth. Unlocked after the player goes to the other secret rooms on previous days and completes the associated puzzles.
  - Complete final multi-stage puzzle combining all previous puzzle types (wires, fuel, circuits)
  - Interact with the escape pod to trigger escape sequence
  - Watch good ending cutscene
* Earth - Only seen as a cutscene for the good ending after using the escape pod, but depicts a lush, forested area with a small town or village off in the distance. [WISHLIST - may add windows in hallways allowing earth as well as sun to be seen depending on day/night cycle (world state changes})
### Objects
* Doors - Can be locked and unlocked (unlocked by completing certain puzzles) and are walked through without explicit interaction. Transitions between rooms.
* Wires task - Fixing/reconnecting wires in a grid. Wires are drawn in a grid to connect to appropriate coloured ends, with all wires fitting exactly in the grid. Found in the server room.
* Fuel/oxygen task - Turning valves/faucets and transferring fuel/oxygen between tanks to get to a certain amount. Fuel/oxygen is transferred by clicking the valve of one tank and the valve of another. Found in the maintenance room.
* Circuit task - Activating a combination of buttons/switches in accordance with a series of logic gates. Buttons/switches can be activated and deactivated, but no visual indicator is given to show which attached lines and gates are activated to add challenge. Found in the navigation room.
* Talking with Albert - A computer with a chatting application to have choice-based conversations with Albert. Choices appear on the screen and the player continues with chat by clicking one of the available options.
* Mirror & pills - Every day in the game the player chooses whether or not to take the pill given to them, also seeing themselves in the mirror. Two buttons appear where the player makes their choice by clicking on one of the two of them, a related small cutscene playing afterwards. Found in Andromeda's bedroom.
* Escape pod - The final puzzle where once completed can be interacted with to finish the game and escape the ship. The task is interacted with similar to all other puzzles in the game and will contain a mixture of all types of tasks throughout the game. Found in the escape pod room.
* Various items - Can be collected by interacting with them and are necessary in order to complete the puzzles that lead to escaping the ship. Items are applied automatically when the player has them and opens the appropriate puzzle. Found scattered throughout the map at certain points.
* USB sticks - Can be found around the ship and collected, unlocking additional story and lore to the computer used to talk with Albert and can be accessed by a different menu on the computer. Found scattered throughout the map.
### Characters
* Andromeda (the Player) - A 28 year old technician who was abandoned at her wedding and now works on the SUNSET16 as a technician. Hurt by people, she's a bit hesitant to build up relationships and mostly relies on herself. She's a critical thinker and not one to back down from a challenge, often wanting to think things through herself rather than blindly following orders. Despite her more individualistic nature, she's appreciated the company of Albert during her time on the SUNSET16, being able to have at least some sort of connection with someone.
* DOLOS-XIII (SUNSET16 AI) - The high-tech AI using the people aboard the ship to obtain data and become smarter, manipulating the people aboard the ship to learn more about how humans function and how to keep them under control. It guides the ship, taking care of all the background systems and guidance to keep the ship in orbit among other things. It also controls which people get released from their pods to work at any given time so it can study them. To speak to the workers on the ship and give announcements it uses an intercom system that goes across the whole ship.
* Albert (Online Co-worker) - While he is another worker aboard the ship, the player only interacts with a version of him created by DOLOS-XIII to further manipulate and study them and try to keep them under control. His personality is meant to be welcoming and friendly, yet he subtly encourages the player to continue following the orders of DOLOS-XIII. As an AI adaptation of a real person, he can also seem a bit flat or artificial, though he does a decent job of not letting that come through.
### Mechanics
* WASD movement, puzzles/tasks to complete, day cycle (work shift, go to sleep to end the day/shift). 
* Taking or not taking a pill capsule at the bedroom mirror at the beginning of the day. 
* Chat room with coworker “companion” Albert through bedroom computer (dialogue tree feature).
* Application on the desktop used to talk with Albert to view various bits of lore that can be found throughout the ship.
* A tablet on the arm will display puzzle instructions when in a task.
* Puzzles/tasks specifics 
  * Logic circuit
  * Fuel/oxygen tanks
  * Broken wires
* Unlocking secret/locked doors. Potential items to allow for access to puzzles that further progress towards escaping.
* Choosing to take or not take the pill affects the difficulty of puzzles, access to other rooms, and which ending the player will get.
### Branching Paths Summary
Pill Counter System:
* 3 pills taken (total) → Bad ending triggers (trapped, mindless state)
* 3 pills refused (total) → Good ending unlocked (escape pod accessible)  

Possible Sequences (P = Pill, N = No Pill):  

Days 1 and 2 are scripted and shown as (PN) in brackets. Day 1 forces the player to take the pill (tutorial), and Day 2 forces them to skip it (pill breaks, inciting incident). Player choice begins on Day 3 onwards... (simple truth table below)
```
(PN) P P → Bad Ending (Day 4)
(PN) P N P → Bad Ending (Day 5)
(PN) P N N → Good Ending (Day 5)
(PN) N P P → Bad Ending (Day 5)
(PN) N P N → Good Ending (Day 5)
(PN) N N → Good Ending (Day 4)
```
game length: 4-5 days depending on alternating vs. consistent pill choices

---

# Role View

Individual team member roles and responsibilities remain consistent throughout development and can be found in our [M2 team info section](https://github.com/azya404/SUNSET16/wiki/Milestone-2#team-information)

For detailed task breakdowns, current progress, and specific assignments, see our project [master view](https://github.com/users/azya404/projects/1/views/6) and [role view](https://github.com/users/azya404/projects/1/views/6)

Project based role assignments are flexible and may shift as epic tasks, subissues, and subsub issues evolve closer to deadlines to reflect actual development needs (cos deadline needs and goalposts may shift)

subtasks and subsubtasks will be assigned based on necessity and individual preference, accounting for workload and weekly commitments both within and outside this course, using githubs `assignee` feature

---

# Milestone View

For detailed task breakdowns, current progress, and specific assignments, see our project [master view](https://github.com/users/azya404/projects/1/views/6) and [milestone view](https://github.com/users/azya404/projects/1/views/5)

we have used githubs inbuilt [`milestone`](https://github.com/azya404/SUNSET16/milestones) feature to track all grouped milestones by their due dates  

Each milestone corresponds to a course deliverable and is represented as an EPIC card created from the project description, deliverables, and rubric requirements e.g `[M3] Paper prototype (EPIC)` and `[M3] Create prototype written answers`
* These EPIC cards serve as parent tasks, with subtasks that may be further broken down into sub-subtasks as development progresses
* **important note**: every milestone includes a recurring/duplicated ish subissue: **[MX] review and refine task breakdown**
* this prompts us to reassess the expectations of subissues to determine if scope has changed or if tasks require further decomposition into more atomic sub subsub issues

we  also maintain a [roadmap view for internal tracking](https://github.com/users/azya404/projects/1/views/8) of subtasks and subsubtasks, accounting for hard deadlines and content iterations
* currently this view is empty as it was recently agreed upon and initialized
* since only three days have passed between the last project deliverable and this submission, we have not yet held our weekly team meeting (held every tue)
* As such, we have not assigned or ordered tasks based on priority amongst ourselves, as doing so without understanding each others current workload and commitments would be unfair and contrary to the team values established in m1

We also employ `[INTERNAL]` tags to mark tasks meant for team-only visibility and iteration, as well as `[WISHLIST]` tags to track potential features or enhancements that may be implemented if time permits
* these help us distinguish between core requirements and aspirational additions
