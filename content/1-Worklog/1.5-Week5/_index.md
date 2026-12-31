---
title: "Week 5 Worklog"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---


### Week 5 Objectives:

* Implement player's defense system
* Improve attack system
* Develop in-match systems:
    * `Grace` period: The time where players are frozen and not allowed to do anything
    * `Timer`: Duration of the match
    * `Result`: Display results after either the match ends or a player loses
* Develop stamina systems:
    * The amount of stamina lost depends on the punch type
    * Stamina only regenerate after an amount of time and must not recieve damage during that.
    * Exhaustion reduce speeds after stamina is below a threshold 

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                   | Start Date | Completion Date | Reference Material                        |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | --------------- | ----------------------------------------- |
| 1   | Implement and test attack delay logics | 11/16/2026 | 11/16/2026      |
| 2   |  Develop in-match systems: <ul><li>`Grace` period to freeze players before the match starts</li> <li> `Timer`: run the match within a predefined duration (1 minute 30 seconds) </li></ul>  | 11/17/2026 | 08/12/2025      |  |
| 3   | Improve defense system: <ul> <li>Add a small duration of ducking (0.1s)</li> <li> Not taking damage while blocking</li> <li> Not taking damage at the ducking moment</li> <li> `Ducking` and `Blocking` cannot happen at the same time</li></ul>| 11/18/2026 | 11/18/2026      |  |
| 4   |  Develop stamina systems: <ul><li>Stamina bar</li> <li>Regeneration logic</li> <li> Stamina cost logic</li> <li>Implement logic to only attack when having sufficient stamina</li></ul>| 11/19/2026 | 11/19/2026      |  |
| 5   |  Conduct tests on new systems    | 11/20/2026 | 11/20/2026      |  |

### Week 5 Achievements:
* Players can only attack the dummy after the attack cooldown
* The grace period successfully prevent players from doing anything before the match starts
* The match successfully ends after:
    * The timer run out
    * Either player loses first
* The result correctly displays:
    * `The winner` when:
        * The opponent's health reaches 0 first
        * The opponent leaves mid-fight
        * The opponent's health is lower when the match ends.
    * `Tie` when the timer runs out **and** both players have the same health
* Players correctly slow dow when reaching exhaustion state
* Player cannot defend while in exhaustion state
* Punch correctly happens when having sufficient stamina
* Stamina bars updates correctly

### Goals for Week 6:
* Research multiplayer logic in Unity
* Research Unity WebGL
* Transform game codebase to operate multiplayer logics
* Test multiplayer using WebGL locally