# Iteration 0: Domain Modeling & Initial Architecture Report

## 1. Project Overview
This project is an online asynchronous multiplayer quiz game inspired by **QuizDuel**. 

The goal of the system is to allow players to challenge each other in turn-based rounds across different trivia categories. Players compete over multiple rounds, answer timed multiple-choice questions, earn points, and track their rankings on a leaderboard.

The primary objective of **Iteration 0** is to establish a solid domain model and software architecture foundation before writing production code.

---

## 2. EventStorming Analysis & Key Concepts

To understand the business domain and user interactions, an **EventStorming** workshop was conducted. The model captures the full lifecycle of a game match, from player registration to final score calculation.


### 2.1 How to read the board

| Color | Meaning | Example from the board |
|---|---|---|
| Orange | **Event**: something that happened | `match started` |
| Blue | **Command**: an action someone asks for | `Start Match` |
| Yellow | **Aggregate**: handles the command and creates the event | `Match` |
| Purple | **Policy**: a "when this happens, do that" rule | `when turn deadline is passed, expire match` |
| Pink | **External system**: a service outside the project | `identity provider` |

Each command shows who starts it: `user`, `invited user` or `system`.

### 2.2 Aggregates on the board

| Aggregate | Commands it handles |
|---|---|
| Player Profile | Create Account, Login, Choose language |
| Lobby | Select game mode, Start Search for random player, Team Formation |
| Invitation | Challenge Friend, Accept challenge, Invite players, Accept Team invitation |
| Tournament | Join Tournament, Assign Tournament group, End Tournament |
| Match | Start Match, Start round, Choose category, Show Question, Complete match, Expire Match |
| Rewards | Create Badge, Create Daily Quest, Claim reward |
| Player invitation | Invite friend, Accept friend request, Expire friend request |

### 2.3 Main flow of a match

Start Match → difficulty level chosen → Start round → Choose category → question ready notification sent / received → Show Question → question answered **or** question time expired → solution revealed → round completed → Complete match.

A match can also end early: turn deadline passed → Expire Match → match expired.

### 2.4 Game mode paths

- **Solo:** the system starts a search for a random player, then a random opponent is found.
- **Solo with Friend:** the player challenges a friend, and the friend accepts the challenge.
- **Teams:** players are invited and accept the invitation, then the system forms teams and finds an opposing team.
- **Tournament:** the player joins, gets a tournament group, and games are assigned. The tournament can reach an elimination phase or end.

All paths lead to **Start Match**.

### 2.5 Business rules (policies)

| Rule on the board | Simple meaning |
|---|---|
| when solo mode selected, start search for random player | Solo mode starts the opponent search. |
| when team mode selected or invited player accepted invitation, then start team selection | Team selection starts after Teams is chosen or an invite is accepted. |
| if difficulty level is agreed by users, then start round | A round starts only when players agree on difficulty. |
| when turn deadline is passed, expire match | A late turn expires the match. |
| mark question as wrong and reveal solution | When question time expires, the answer counts as wrong. |
| when there is a round left -> start next round; otherwise complete match | The next round starts, or the match ends. |
| when match completed and mode is tournament then either end tournament if it was the last match or proceed to elimination phase or go to next match | A tournament match leads to the end, the elimination phase, or the next match. |
| if match completed, calculate score and update daily quest status and badge status | After a match, score, daily quests and badges are updated. |
| when player is invited a notification to this player is sent | Invited players get a notification. |
| when friend is invited and 48h pass, expire friend request | A friend request expires after 48 hours. |

### 2.6 External systems

- **identity provider:** Account/Profile area.
- **notification provider:** Match area (between the "question ready notification" events) and Social area (next to `friend invited`).

## 3. Domain Model (UML Class Diagram)


The domain model illustrates the main domain entities, their attributes, associations, and relationships across the system.
https://github.com/thielpa/DOO-2627/blob/main/docs/DomainModel.pdf
---

## 4. Component Architecture (UML Component Diagram)


The component diagram presents the main software components, their dependencies, and interactions with external systems.
https://github.com/thielpa/DOO-2627/blob/main/docs/ComponentDiagram.pdf
---

