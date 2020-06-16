# Set of user stories to achieve MVP

# Outcome
An MVP solution that will allow multiple users to play the Quarantine Sneaker Game.

![Design Drawing](file:///Users/christinelu/Pictures/QSneak.png)

# Set of User Stories

## WebApp

* [QSG - 01X] Web App (UI/UX)
> * [[QSG - 010]](https://github.com/christineylu/PythonCapstone/projects/1#card-39879089) Create the Web App Container
> * [[QSG - 011]](https://github.com/christineylu/PythonCapstone/projects/1#card-39879666) Create UI/UX for the landing page
> * [[QSG - 012]]() Create UI/UX for the Admin portal
> * [[QSG - 013]]() Create UI/UX for the Player portal 
> * [[QSG - 014]]() Create UI/UX for Game play
> * [[QSG - 015]]() Chat box functionality
> * [[QSG - 016]]() Lorem Ipsum Dolor

## Authentication

* [QSG - 02X] Authentication (Permissioning)
> * [[QSG - 020]]() Homescreen (hyperlink landing page) + password access required
> * [[QSG - 021]]() Password 1 = Admin Access
> * [[QSG - 022]]() Password 2 = Game Access
> * [[QSG - 023]]() Admin portal: Collection of game rooms + create new room with password
> * [[QSG - 024]]() User portal: Create an account: username + password; forgot password
> * [[QSG - 025]]() Logged in user page + game access
> * [[QSG - 026]]() Lorem Ipsum Dolor

## Scorekeeping

* [QSG - 03X] Scorekeeping (Tally + Statistics)
> * [[QSG - 030]]() Create UI/UX of container to collect scores per player per round
> * [[QSG - 031]]() Link API calls to container to tally scores per player per round
> * [[QSG - 032]]() Lorem Ipsum Dolor
> * [[QSG - 033]]() Lorem Ipsum Dolor

## Admin

* [QSG - 04X] Admin (Dealer) functionality
> * [[QSG - 040]]() Admin game view UI/UX
> * [[QSG - 041]]() Admin functionality - shuffle + deal
> * [[QSG - 042]]() Lorem Ipsum Dolor
> * [[QSG - 043]]() Lorem Ipsum Dolor

## Player

* [QSG - 05X] Player functionality
> * [[QSG - 050]]() Player game view UI/UX

As a player, I want to {view and understand the sneakers that have launched}, So that I {build the most valuable collection}.
**AC:** Given {the sneakers have launched for the week}, When {I hover over a sneaker card} Then {a magnified view of the card appears (genie)}

As a player, I want to {select the most valuable sneaker card I can afford}, So that I {can multiply the value of my collection}. 
**AC:** Given {the amount of money I can spend} When {I confirm a sneaker} Then {the sneaker enters my collection}

> * [[QSG - 051]]() Player hand view (unique to instance)

> * [[QSG - 052]]() Player collection storage (unique to instance)

> * [[QSG - 053]]() Lorem Ipsum Dolor





**User Story Title**: Authentication

**Priority**: I

**Level of Effort (LOE) Estimate**: [TBD]

**As a web developer**, **I want** to create an instance of the quarantine board game with API calls
**So that I** can have multiple players enter and play while socially distant.

**AC**

**Given** API calls

**When** entered,

**Then** user authentication will allow players to enter.

### Sub-tasks
* ...

**User Story Title**: Results presented in a secure web app

**Priority**: [TBD2]

**Level of Effort (LOE) Estimate**: [TBD2loe]

**As a software engineer**, **I want** to present the game of the 

**So that I** can have data from which to analyze and determine visiting bird.

**AC**

**Given** a simple browser,

**When** players enter game,

**Then** results are shown.

### Subtasks
* Decide which client-side MVC system to use (React, Angular, etc)
* Create initial web app project
* Add simple user authentication to project
* ...


As gamemaster, I want to {deal out the sneakers}, So that I {display which sneakers have been launched for the week}.
AC: Given {the start of each full round}, When {the launch day button is clicked} Then {cards to fill in the open # of slot will be filled}

As gamemaster, I want to {tally players points}, So that I {can keep track of the game to determine a winner}.
AC: Given {the end of each player's round}, When {player ends their turn} Then {input points into scoreboard}

As gamemaster, I want to {statistically derive how cards should display}, So that I {create levels for different age groups}.
AC: Given {the difficulty level selected}, When {each round starts} Then {algorithm adjusts to easier point system}

----
