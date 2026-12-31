---
title: "Week 4 Worklog"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---


### Week 4 Objectives:

* Research and learn how to develop character's movement and actions in Unity Engine
* Develop Character/Fighter Mechanics of `Movement`, `Defense`, and `Attack`
* Test character inputs

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                   | Start Date | Completion Date | Reference Material                        |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | --------------- | ----------------------------------------- |
| 1   | <ul><li>Learn player `movement` and `health system` development</li> <li> Initiate project in Unity Engine</li></ul>   | 11/09/2026  | 11/09/2026       | [Unity 2D Platformer - Player Movement](https://youtu.be/TcranVQUQ5U?si=ykGYt6Z7Fk9fl9po) <br> [Unity 2D Platformer - Health Systemn](https://youtu.be/yxzg8jswZ8A?si=ANl6PvDDE2i-ORXI) |
| 2   | Create and attach `physics collider` to temporary ground <br> Create a box to simulate players <br> Develop player movement input: <ul><li> `A` and `D` to move left and right</li><li> `J`, `K`, `L` for attacks</li> <li> `S` for ducking and `Space` for blocking</li><li> Stop moving while defending</li></ul>| 11/10/2026 | 11/10/2026      |  |
| 3   | Develop player's health system: <ul><li> Health bar UI</li> <li>Health Update</li><li> Taking Damage</li></ul>| 11/11/2026  | 11/09/2026       |  |
| 4   | Develop Attacking System: <ul> <li> Damage Stats based on punch type</li> <li> Hurtbox (Oppenent in range) detection</li> <li>Inflicting damage</li></ul> | 11/12/2026  | 11/12/2026      | |
| 5   | Conduct tests: <ul> <li>Player inputs</li> <li> Create dummy object and assign health script to it</li> <li> Test attacking system on the dummy</li> <li>Health bar update</li></ul>  | 11/13/2026 | 11/13/2026      |  |


### Week 4 Achievements:
* Understand the logic to develop 2D player's movement and health system
* Successfully control player object:
    * Move left and right using `A` and `D` in keyboard
    * Standing still in one position despite pressing `A` and `D` while defending
* Successfully inflicted damages on the dummy
* The dummy health bar succesfully updated the moment it got hit.

### Week 4 Screenshot:

![Unity Engine](/images/1-Worklog/1.4-Week4/W4-Unity.png)

![Project script](/images/1-Worklog/1.4-Week4/W4-Script.png)

### Goals for Week 5:
* Implement defense system
* Implement attack delay to prevent spamming
* Develop timer and result system
* Develop punish-and-reward system of stamina