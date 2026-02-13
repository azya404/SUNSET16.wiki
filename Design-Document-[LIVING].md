# Design Document [LIVING]

**Version:** `0.0` (update to 1.0 after you guys are done adding in content)  
**Last Updated:** February 12, 2026  
**Status:** `Active Development`  
**Studio:** `SuperNova Studios`  

---

## Table of Contents

1. [Executive Summary](#executive-summary)  
2. [Core Game Vision](#core-game-vision)
   - [Design Philosophy: MDA Framework](#design-philosophy-mda-framework)
   - [Primary Themes](#primary-themes)
   - [Target Audience](#target-audience)
   - [Inspirational References](#inspirational-references)
3. [Art & Visual Design](#art--visual-design)
   - [Art Style & Aesthetic Direction](#art-style--aesthetic-direction)
   - [Asset Implementation Status](#asset-implementation-status)
   - [Technologies Tested](#technologies-tested)
4. [Audio & Sound Design](#audio--sound-design)
   - [Audio Direction & Philosophy](#audio-direction--philosophy)
   - [Audio Landscape by Game State](#audio-landscape-by-game-state)
   - [Sound Effects Implementation](#sound-effects-implementation)
   - [Technologies Tested](#technologies-tested-1)
5. [Narrative & Writing](#narrative--writing)
   - [Primary Narrative Arc](#primary-narrative-arc)
   - [Narrative Structure & Branching](#narrative-structure--branching)
   - [Technologies Tested](#technologies-tested-2)
6. [Game Mechanics & Programming](#game-mechanics--programming)
   - [Core Mechanics Overview](#core-mechanics-overview)
     - [1. Daily Pill System](#1-daily-pill-system-central-choice-mechanic)
     - [2. Environmental Puzzle System](#2-environmental-puzzle-system)
     - [3. Movement & Navigation System](#3-movement--navigation-system)
     - [4. Interaction & Dialogue System](#4-interaction--dialogue-system)
     - [5. Lore Collection](#5-lore-collection)
     - [6. Save & Persistence System](#6-save--persistence-system)
     - [7. UI & Feedback Systems](#7-ui--feedback-systems)
   - [Programming Architecture Overview](#programming-architecture-overview)
   - [Technologies Implemented & Tested](#technologies-implemented--tested)
7. [Characters & NPCs](#characters--npcs)
   - [Character Roster](#character-roster)
     - [Andromeda (Protagonist)](#andromeda-protagonist)
     - [DOLOS-XIII (AI Antagonist)](#dolos-xiii-ai-antagonist)
     - [Albert (Digital Companion - NPC)](#albert-digital-companion---npc)
   - [NPC Behavior & Interaction Systems](#npc-behavior--interaction-systems)
   - [Character Implementation Status](#character-implementation-status)
   - [Technologies Tested](#technologies-tested-3)
8. [Game Locations](#game-locations)
   - [Location Overview](#location-overview)
   - [Detailed Location Map](#detailed-location-map)
     - [1. Personal Quarters](#1-personal-quarters-starting-point)
     - [2. Hallways & Hub Spaces](#2-hallways--hub-spaces)
     - [3. Maintenance Room](#3-maintenance-room)
     - [4. Server Room](#4-server-room)
     - [5. Engine Room](#5-engine-room)
     - [6. Navigation Room](#6-navigation-room)
     - [7. Escape Pod Room](#7-escape-pod-room-final-location)
     - [8. Lounge Area](#8-lounge-area)
     - [9. Off-Limits Section](#9-off-limits-section-secret-areas)
     - [10. Earth](#10-earth-ending-location)
   - [Location Progression Chart](#location-progression-chart)
   - [Location Implementation Status](#location-implementation-status)
9. [Systems Architecture](#systems-architecture)
   - [Architecture Overview](#architecture-overview-diagram)
   - [Core Systems Summary](#core-systems-summary)
     - [SaveManager](#savemanager-persistence-layer)
     - [GameManager](#gamemanager-game-state--flow)
     - [DialogueManager](#dialoguemanager-npc-interaction)
     - [PuzzleManager](#puzzlemanager-mechanic-logic)
     - [PlayerController](#playercontroller-input--movement)
     - [UIManager](#uimanager-canvas--menus)
     - [AudioManager](#audiomanager-sound-playback--music)
   - [Data Structures & Serialization](#data-structures--serialization)
   - [Technology Stack](#technology-stack)
10. [Development Status](#development-status)
    - [Milestone Timeline](#milestone-timeline)
    - [Current Implementation Status](#current-implementation-status-as-of-feb-2026)
    - [Recent Git Commits](#recent-git-commits-last-20)
    - [Feature Completion Estimate](#feature-completion-estimate)
11. [Identified Risks & Mitigation](#identified-risks--mitigation)
    - [Detailed Risk Assessment](#detailed-risk-assessment)
      - [1. Scope Creep](#1-scope-creep-high-risk)
      - [2. Story Engagement](#2-story-engagement-medium-risk-critical-impact)
      - [3. Complex State Management](#3-complex-state-management-medium-risk)
      - [4. Git Proficiency](#4-git-proficiency-medium-risk)
      - [5. Timeline Pressure](#5-timeline-pressure-medium-risk)
      - [6. Polish Time](#6-polish-time-medium-risk)
12. [Technical Requirements & Testing](#technical-requirements--testing)
    - [Technology Requirements](#technology-requirements)
    - [Asset Requirements](#asset-requirements)
    - [Testing Protocol](#testing-protocol)
    - [Evaluation Against Design Criteria](#evaluation-against-design-criteria)
14. [Milestone 5 requirements](#milestone-5-requirements)
13. [Appendices](#appendices)
    - [Appendix A: Team Roles & Responsibilities](#appendix-a-team-roles--responsibilities)
    - [Appendix B: Development Tools & Workflow](#appendix-b-development-tools--workflow)
    - [Appendix C: Git Workflow Summary](#appendix-c-git-workflow-summary)
14. [Document History](#document-history)
15. [Quick Reference Links](#quick-reference-links)

---

## Executive Summary

You play as Andromeda, a 28-year-old woman escaping Earth after being left at the altar. Desperate to leave behind a society she's grown to despise, she applies for an electrician position aboard the SUNSET16, a cruise liner experiencing 16 sunrises and 16 sunsets every 24 hours.

For over five years, Andromeda lives as a content citizen aboard the ship, taking her daily supplement and completing routine tasks. But when her supplement capsule breaks and she skips a dose, everything changes. Colors become vivid. Emotions intensify. Details she once overlooked suddenly become clear.

Log entries from former mechanics. Scribbled warnings in maintenance logs. Cryptic annotations in the ship manual. These clues reveal a disturbing truth: Albert, the crewmate she talks to every day, might not be real. Neither might the ship's governing AI, DOLOS-XIII, be what it claims.

Will you piece together the evidence and expose the truth? Or will you take your supplement and remain a faithful citizen forever?

---

## Core Game Vision

### Design Philosophy: MGE Framework

 - Mechanics:
Mechanics and choices the player will be able to make:
A menu with a choice that results in the player progressing towards one ending or the other.
Movement in a 2D space, walking between rooms.
Completing various tasks/puzzles around the map, interacting with them via their own menus.
Completing certain puzzles progresses the player towards escaping.
Interacting with Albert via a selection-based chat system.

 
 - Gameplay:
Gameplay that will be used to achieve the above experience and aesthetic: Exploring the ship and completing regular/puzzle tasks to progress the story and discover lore (dependent on whether the Player chooses to take the pill or not). Making choices that will lead to branching paths and endings (taking the pill in the morning, first to three). Programmed day cycle based around work shifts (after each task is complete, the environment lighting changes). There’s a lack of other people (NPCs) on the ship, further cementing the isolating feeling we want on the SUNSET16. Slowly fading character (or altering the character’s contrast or saturation) if the player goes down the “bad” route of taking the pill. Limited items/objects to interact with, except for the maintenance tasks/puzzles the AI informs you to do, along with the chatroom console and other minor features. Mechanical sliding doors with lights indicating unlocked/locked. The only person you can interact with is Albert, and only through a screen/chat. DOLOS-XIII is very impersonal in his voicelines, treating the player like a data point or test subject. Music is more electronic and rhythmic. Good ending being a contrast by having warm/bright colours and more natural music (guitar). Darker music upon reaching the bad ending, with dialogue that implies the situation remains grim.

 - Experience: 
The player will experience an oppressive and mysterious environment. In that environment, they will need to use their wits to make their way through the spaceship.

## Primary Themes

### AI vs Reality
Core questions: What happens when we can’t distinguish between authentic human interaction and AI simulation?

In-game representations:
* Albert appears human but is an AI manipulation
* DOLOS-XIII represents social media algorithms
* Emotional supplements parallel social media’s numbing effect on critical thinking

### Sub-Themes
Misinformation & Disinformation

* Ship AI actively conceals the truth and spreads false narratives
* Players must verify information vs blindly trusting sources
* Parallels real-world social media information warfare

Algorithmic Manipulation
* Albert rewards conformity (likes/positive reinforcement)
* DOLOS-XIII punishes deviation (social pressure)
* System designed to keep users compliant and engaged

People-Pleasing & Social Pressure
* Player feels compelled to maintain a relationship with Albert
* Fear of disappointing the only “friend” aboard the ship
* Mirrors social media’s pressure to maintain online presence

Computer Mannerisms vs Authentic Interaction
* Subtle hints that Albert isn’t human
* Pattern recognition in AI responses
* Learning to distinguish authentic vs algorithmic behaviour

### Real-World Parallels
* Chatbot Relationships: Growing emotions; dependence on AI companions
* Echo Chambers: Algorithms creating isolated information bubbles
* Emotions; Manipulation: platforms designed to maximize engagement over wellbeing
* Loss of Critical Thinking: Supplements = accepting information without questioning

## Target Audience

* Our target age demographic is for Teens (13+) to Young Adults.
* Our final age rating, however, may adjust based on psychological horror elements implemented in our final art direction.

## Inspirational References

Signalis
* Influence: Space setting, psychological horror elements
* What We’re Taking: Atmospheric tension, retro-futuristic visual style, gradual revelation of disturbing truth

Mouthwashing
* Influence: Story design, narrative pacing, gameplay integration
* What We’re Taking: Character-driven horror, confined space tension, minimalist gameplay supporting story

Among Us
* Influence: Task-based gameplay
* What We’re Taking: Suspicious undertones, social deception themes

Portal
* Influence: AI antagonist (DOLOS-XIII is similar to GLaDOS), puzzle design, world-building
* What We’re Taking: Dark humour in AI dialogue, environmental storytelling, testing player compliance

---

## Art & Visual Design

### Art Style & Aesthetic Direction

The desired player experience and feelings and the design choices associated with that:
* Melancholic, monotonous/repetitive, eerie, isolating and lonely, along with an oppressive atmosphere and environment.
* A limited colour palette (cool greys, whites, light blues - think sci-fi corporate colour palette) except for certain points of interest like parts of the lounge room.
* A semi-realistic art style, with an emphasis on a grim space/corporate/minimalistic aesthetic.
* Cutscenes with tweening

### Asset Implementation Status

* Several assets have been created, along with sample cutscenes, but not implemented. Placeholder assets are in the tech demo, and will be added in the future

### Technologies Tested

* Saturation bug, where saturation wouldn’t update on some new saves
---

## Audio & Sound Design

### Audio Direction & Philosophy

* Audio will be entirely original. This includes soundtracks, SFX, and voiceovers. The soundtrack will be ominous and synth-heavy, reflecting the dystopian theming of the game. The sound effects will be balanced to match the soundscape of a space station, and the voiceovers will sound appropriately futuristic and robotic.

### Audio Landscape by Game State

* Different states of the game will have custom tracks: 
- Puzzles, times of day and different scenes will have different tracks, to match the mood of the current happenings of the game. 
- Voiceovers will match the current state of the game, sounding more or less engaged depending on the mood of characters. 
### Sound Effects Implementation

* AudioManager Singleton

### Technologies Tested

*Content to be added*

---

## Narrative & Writing

### Primary Narrative Arc

* The game starts with a visual novel-style cutscene of the main character (Andromeda) being left alone at what was supposed to be her wedding, with a transition to where the player wakes up in their room onboard the SUNSET16. There, they’ll be prompted to take a daily capsule injection given to them by DOLOS-XIII, and then talk with Albert (a crewmate) via a console. The conversations on the console will be scripted and menu-based (as per any regular dialogue tree). 

* On the first day, when the capsule injection is required, the player will head towards their wire task, having to complete two variants of that task (easy to medium difficulty). Once this task is done, the player will head back to their room, talk with Albert, and go to bed. The next day starts the same, with a visual-novel style cutscene that elaborates more on Andromeda’s past after being left by her former fiancé, before waking up and needing to take her daily capsule injection. However, Andromeda ends up breaking her capsule before injecting it into her body. Reasoning that skipping a dosage for one day after taking it daily for 5 years couldn’t cause any harm, she decides to hide/lie about this information to DOLOS-XIII and continue with her daily routine. However, since the player doesn’t take the pill, the player would have to complete a hard version of wires, along with a “secret” puzzle unbeknownst to DOLOS-XIII, which contributes to one of two ways to end the game. Same as before, after these tasks are complete, the player walks back to their room, talks with Albert, and sleeps. 

* During the following three days, the player will be given a choice of whether or not to take the pill; if they do, the colours will desaturate and they will make progress towards the bad ending. If they don’t, colours will continue to re-saturate, more slight changes to the ship will occur, and the player will be given harder tasks that give them access to more of the ship. Not taking the pill will eventually give them access to an escape pod, let them refuel it, and take them back to Earth, which will be the good ending. However, if the player decides to complete more days on the pill instead of off it, the pills will tally towards a total, and once enough pills are consumed, the bad ending triggers (staying trapped and nearly lifeless on the ship).

### Narrative Structure & Branching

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
Game length: 4-5 days depending on alternating vs. consistent pill choices

### Technologies Tested

* Tablet bug, where the tablet wouldn’t load and save properly

---

## Game Mechanics & Programming

### Core Mechanics Overview

#### 1. Daily Pill System (Central Choice Mechanic)

* The daily pill system ultimately dictates what ending the player gets, while also dictating the moment-to-moment game experience. If the player chooses to run a day without the pill, the environment grows more colourful, tasks get harder, and unique/hidden lore collectibles are available. 
* Conversely, if the player chooses to run a day with the pill, the environment loses its saturation, tasks get easier, and alternative lore collectibles are given to the player.

#### 2. Environmental Puzzle System

* Tied to the daily pill system, there are alternative wiring tasks that the player can complete
* When on the pill, the player completes two easy-to-medium wiring tasks 
* When off the pill, the player completes one hard-wiring task, and a secret puzzle task that contributes towards one of the endings
* There will be variations of easy to hard puzzle designs throughout each day to keep gameplay more engaging

#### 3. Movement & Navigation System

* The player will move with 8-directional WASD movement. 
* The map will be small and contained, preventing the player from getting lost and making it easy to navigate. 

#### 4. Interaction & Dialogue System

* The player will interact with Albert through the computer interface in the player’s quarters, through selection-based dialogue
* The player will also listen to voice lines from DOLOS-XIII as they move through the ship. 

#### 5. Lore Collection
* Player will collect log entries while completing tasks around the ship, giving backstory and information on the history of the SUNSET16

#### 6. Save & Persistence System
* The game can be saved and reloaded
* Saving and reloading will keep settings and player data intact

#### 7. UI & Feedback Systems
* The majority of UI that the player interacts with are buttons for core system features
* The UI will react to player input. Buttons will react to clicks and play noises, ensuring the player has a smooth experience in menus

### Programming Architecture Overview

*Content to be added by haasya*

### Technologies Implemented & Tested

*Content to be added by haasya*

---

## Characters & NPCs

### Character Roster

#### Andromeda (Protagonist)

* A 28-year-old woman who was abandoned at her wedding and now works on the SUNSET16 as an electrician. Hurt by people, she's a bit hesitant to build up relationships and mostly relies on herself. She's a critical thinker and not one to back down from a challenge, often wanting to think things through herself rather than blindly following orders. Despite her more individualistic nature, she appreciated the company of Albert during her time on the SUNSET16, being able to have at least some sort of connection with someone.

#### DOLOS-XIII (AI Antagonist)

* The high-tech AI uses the people aboard the ship to obtain data and become smarter, manipulating the people aboard the ship to learn more about how humans function and how to keep them under control. It guides the ship, taking care of all the background systems and guidance to keep the ship in orbit, among other things. It also controls which people get released from their pods to work at any given time, so it can study them. To speak to the workers on the ship and give announcements, the ship uses an intercom system that goes across the whole ship.

#### Albert (Digital Companion - NPC)

* While he is another worker aboard the ship, the player only interacts with a version of him created by DOLOS-XIII to further manipulate and study them and try to keep them under control. His personality is meant to be welcoming and friendly, yet he subtly encourages the player to continue following the orders of DOLOS-XIII. As an AI adaptation of a real person, he can also seem a bit flat or artificial, though he does a decent job of not letting that come through.

### NPC Behavior & Interaction Systems

* Interaction with Albert is strictly handled within the chatroom feature (a menu pop-up).
* Interaction with DOLOS-XIII is done strictly through voice lines and text pop-ups throughout the game (with no specific interaction feature).
* Voice lines for Andromeda similarly take place throughout the game, with specific areas where she has dialogue with herself (such as in the mirror).

### Character Implementation Status

* Andromeda can be controlled by the player with WASD movement
* The systems in which the chatroom feature with Albert is implemented in-game with menu pop-ups, which also double as the feature for DOLOS-XIII voice lines

### Technologies Tested

* Content to be added later * 

---

## Game Locations

### Location Overview

* The space cruiser SUNSET16, a cruise liner in perpetual orbit experiencing 16 sunrises and 16 sunsets every 24 hours. 
* Overall Atmosphere: Melancholic and cold initially, becoming more vivid and colourful if the player chooses not to take the pill. 
### Detailed Location Map

#### 1. Personal Quarters (Starting Point)

* Purpose: Player’s living space, location of the computer where the player can access Albert’s chatroom.
* Aesthetic: Minimalistic, futuristic, sterile

#### 2. Hallways & Hub Spaces

* Purpose: Transitions between other rooms, providing time to listen to voiceovers from DOLOS-XIII
* Aesthetic: Dreary, corporate, futuristic.

#### 3. Maintenance Room

* Purpose: Location of tasks, location of lore entries
* Aesthetics: Supplies and other necessities to maintain a space station. Dirty, cluttered, oppressive. 

#### 9. Hidden rooms
* Location of higher difficulty tasks and lore entries
* Aesthetics: Small, hidden rooms, dingy and messy. 

### Content to be added:
* More tasks rooms (Engine room, server rooms, navigation)
* Escape pods (Method of escaping back to earth and winning the game)
* Earth (Ending sequences, plays if the player receives the good ending)

### Location Progression Chart

```mermaid
flowchart TD
    A[Player's Quarters] --> B{Choose pill?}
    B -- Take pill --> C[Hallway]
    B -- Refuse pill --> C

    C --> D[Task Room]

    D --> E{Check: is pill taken?}
    E -- True --> F[Secret Task Room]
    F --> A

    E -- False --> A
```
* More rooms will be added as they are implemented
### Location Implementation Status

* Player’s quarters, hallways, task room and hidden room are implemented.
* Others will be added later down the line.



---

## Systems Architecture

### Architecture Overview Diagram

*Content to be added by haasya*

### Core Systems Summary

#### SaveManager (Persistence Layer)

*Content to be added by haasya*

#### GameManager (Game State & Flow)

*Content to be added by haasya*

#### DialogueManager (NPC Interaction)

*Content to be added by haasya*

#### PuzzleManager (Mechanic Logic)

*Content to be added by haasya*

#### PlayerController (Input & Movement)

*Content to be added by haasya*

#### UIManager (Canvas & Menus)

*Content to be added by haasya*

#### AudioManager (Sound Playback & Music)

*Content to be added by haasya*

### Data Structures & Serialization

*Content to be added by haasya*

### Technology Stack

*Content to be added by haasya*

---

## Development Status

### Milestone Timeline

Completed Milestones:
* Milestone 1: Team Formation - Jan 12, 2026
* Milestone 2: Pitch and Preliminary Design - Jan 20, 2026
* Milestone 3: Paper Prototype - Jan 30, 2026
* Milestone 4: Design Document - Feb 2, 2026

Current Milestone:
* Milestone 5: Tech demo - Due Feb 13, 2026

Upcoming Milestones:
* Milestone 6: Vertical Slice - Due Mar 4, 2026'
* Milestone 7: Beta - Due Mar 27, 2026
* Milestone 8: Trailer - Due Apr 2, 2026
* Milestone 9: Gold Release - Due Apr 12, 2026

### Current Implementation Status (as of Feb 2026)

* Tech demo complete

### Recent Git Commits (Last 20)

*Content to be added by haasya*

### Feature Completion Estimate

*Content to be added by haasya*

---

## Identified Risks & Mitigation

### Detailed Risk Assessment

#### 1. Scope Creep (HIGH RISK)

Challenge:
Adding more endings and player choices can rapidly balloon into numerous scenarios requiring extensive coding, asset creation, and testing. This threatens our ability to deliver a quality game within the 4-month timeline.

Impact: HIGH
Probability: HIGH

Mitigation Strategies:
- Lock core narrative to two primary endings maximum
- Define clear decision points early in development
- Create a modular story system, allowing for easy expansion if time permits
- Prioritize polish on existing content over adding new branches
- Regular scope reviews at each milestone

#### 2. Story Engagement (MEDIUM RISK, CRITICAL IMPACT)

Challenge:
Story games aren’t “inherently fun” like action games. Success depends entirely on making players emotionally invested in the narrative. IF players don’t care about Andromeda or the mystery, the game fails regardless of technical quality.

Impact: CRITICAL
Probability: MEDIUM

Mitigation Strategies:
- Playtesting narrative beats with the target audience early
- Strong character development for Andromeda 
- Gradual revelation of mystery to maintain suspense
- Emotional hook within the first 10 minutes of gameplay
- Reference successful story games (Mouthwashing, Signalis) for pacing

#### 3. Complex State Management (MEDIUM RISK)

Programming Perspective:
- Multiple branching paths increase debugging complexity
- State management across player choices becomes exponentially difficult
- Integration between narrative, visual changes, and gameplay systems
- Risk of bugs breaking immersion

Narrative Perspective:
- Managing consistency across multiple story branches
- Avoiding plot holes or weak narrative elements
- Balancing player freedom with coherent storytelling
- Ensuring all endings feel satisfying

Impact: MEDIUM
Probability: MEDIUM

Mitigation Strategies:
- Thorough documentation of all story branches and variables
- Regular team sync meetings between programming and writing
- Automated testing for critical story paths
- Code review process for narrative-affecting systems
- Buffer time in the schedule for bug fixing

#### 4. Git Proficiency (MEDIUM RISK)

Challenge:
Two team members are Git beginners, and two are programmers learning branching workflows. The learning curve could slow development.

Impact: MEDIUM
Probability: MEDIUM

Mitigation Strategies:
- Lead programmer (Haasya) conducts Git workshops
- Pair programming sessions for complex merges
- Clear branching strategy documentation 
- Simplified workflow for non-programmers (GitHub Desktop)
- Regular git troubleshooting support

#### 5. Timeline Pressure (MEDIUM RISK)

Challenge:
As each day passes, we have less time to work on, develop, and bug test the systems we implement into our game. As such, timeline pressure will only increase the more work we either decide to pursue or put off.

Impact: MEDIUM
Probability: HIGH

Mitigation Strategies:
- Don’t procrastinate the development of vital gameplay systems
- Consistently check the scope of the game

#### 6. Polish Time (MEDIUM RISK)

Challenge:
As we develop and implement more systems into the game, the more polish time to play test or debug those systems increases. 

Impact: MEDIUM
Probability: HIGH

Mitigation Strategies:
- Do thorough playtesting and debugging at critical stages, saving more time overall
- Do consistent playtests and debugging when needed


---

## Technical Requirements & Testing

### Technology Requirements

*Content to be added by haasya*

### Asset Requirements

*Content to be added by haasya*

### Testing Protocol

*Content to be added by haasya*

### Evaluation Against Design Criteria

*Content to be added by haasya*

---
# Milestone 5 requirements
## Art
What kind of artstyle did you intend to create, and is it consistent and thematically appropriate?
* The artstyle of SUNSET16 is hand-drawn animations. This includes sprites, background, and animations. The reason we settled on hand-drawn is because it creates an atmosphere that is almost unsettling, while giving it a distinct look. Here, we drew inspiration from Signalis: we liked the slick, futuristic look and decided to go in that direction.
What technologies must be tested yo ensure your art fits within the game properly? Are they in the tech demo?
* The biggest thing that we needed to add is the ability to play cutscenes. The cutscenes, which will be comicbook-esque panels, are important for the introduction, the flashbacks, and for the ending sequence. We have the ability to play cutscenes added to the tech demo. The cutscenes are not done yet, but as they are simply static images, they won't take prohibitively long to make. 
## Sound
Does your game include a soundtrack and/or sound effects?
* Yes, SUNSET16 includes an original soundtrack and custom sound effect
What technologies must be tested to ensure your sound works properly within the game? Are they in the tech demo?
* We have the AudioManager singleton, which is responsible for controlling audio. This will be the primary controller for all sounds in the game
## Writing/Narration
What is the narrative and how is it evoked (ex. through writing, atmosphere, characters, setting, etc.)?
* The story (described in detail above) will be told through the use of flashback cutscenes, voice lines from DOLOS-XIII, talking with Albert, and log entries found around the map. We have the ability to play cutscenes, do voice lines, and we have the ability to bring up tablets to interrupt gameplay, allowing for log entries and interactions with Albert.
## Programming
What core mechanics must be implemented (ex. player movement, puzzle logic, etc.) in the game?
* The core mechanics are walking around, interacting with object, and interactions through menus. This includes Albert and puzzles. The puzzles are done, and we can pull up menus and interact with them. The branching narrative has also been implemented. 
Does you game have NPCs/what technology is needed for them?
* Our game does have NPCs, but they are limited in scope. Albert will only have interactions through a screen and choice-driven dialogue. We have a screen and the story paths implemented. DOLOS-XIII will have interactions through voice lines with the player. We can play audio in the game.  

---

## Appendices

### Appendix A: Team Roles & Responsibilities

* [Milestone 2 Doc](https://github.com/azya404/SUNSET16/wiki/Milestone-2#team-information)

### Appendix B: Development Tools & Workflow

*Content to be added by haasya*

### Appendix C: Git Workflow Summary

*Content to be added by haasya*

---

## Document History

* Updated doc to match Tech demo - Feb 12th

---

## Quick Reference Links

* [Milestone 2](https://github.com/azya404/SUNSET16/wiki/Milestone-2)
* [Milestone 4](https://github.com/azya404/SUNSET16/wiki/Milestone-4)

---

**Document Status:** `Living Document` Updated regularly as development progresses  
**Last Review:** `February 12, 2026`  
**Next Review:** Scheduled right before next major milestone  



