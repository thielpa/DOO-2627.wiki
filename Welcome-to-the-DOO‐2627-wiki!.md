# Iteration 0: Domain Modeling & Initial Architecture Report

## 1. Project Overview
This project is an online asynchronous multiplayer quiz game inspired by **QuizDuel**. 

The goal of the system is to allow players to challenge each other in turn-based rounds across different trivia categories. Players compete over multiple rounds, answer timed multiple-choice questions, earn points, and track their rankings on a leaderboard.

The primary objective of **Iteration 0** is to establish a solid domain model and software architecture foundation before writing production code.

---

## 2. EventStorming Analysis & Key Concepts

To understand the business domain and user interactions, an **EventStorming** workshop was conducted. The model captures the full lifecycle of a game match, from player registration to final score calculation.

### Highlights & Key Elements from the EventStorming Model:

* **Domain Events (Orange Cards):**
  * Core lifecycle events were identified: `PlayerRegistered`, `MatchmakingRequested`, `GameCreated`, `CategorySelected`, `QuestionPresented`, `AnswerSubmitted`, `RoundCompleted`, and `GameFinished`.
  * These events represent immutable facts that drive the application flow.

* **Commands (Blue Cards):**
  * Direct actions initiated by actors, such as `RegisterPlayer`, `StartGame`, `SelectCategory`, `SubmitAnswer`, and `SurrenderGame`.

* **Aggregates (Yellow Cards):**
  * **Game Aggregate:** The central domain boundary responsible for maintaining game state, current round index, turn ownership, and score calculation.
  * **Quiz/Catalog Aggregate:** Manages questions, categories, and correct answers.
  * **Player Aggregate:** Handles player profile metadata, stats, and active matches list.

* **Policies & Business Rules (Purple Cards):**
  * **Turn Timeout Policy:** If a player does not answer within the time limit (e.g., 20 seconds), an automatic zero-score answer is submitted (`AnswerTimedOut`).
  * **Match Completion Policy:** When all rounds are finished, the system calculates the winner and updates player ratings.

* **External Systems (Pink Cards):**
  * **Push Notification Service:** Alerts players when it is their turn to play or when a match finishes.
  * **Authentication Provider:** Handles player login and identity verification.

---

## 3. Domain Model (UML Class Diagram)

---

## 4. Component Architecture (UML Component Diagram)

---

