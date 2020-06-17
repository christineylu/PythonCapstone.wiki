# Set of user stories to achieve MVP

# Outcome
An MVP solution that will allow multiple users to play the Quarantine Sneaker Game.

![Design Drawing](file:///Users/christinelu/Pictures/QSneak.png)

# Set of User Stories

## WebApp

* [QSG - 01X] Web App (UI/UX)
> * [[QSG - 0100]](https://github.com/christineylu/PythonCapstone/wiki/QSG-0100) Create the Web App Container
> * [[QSG - 0110]](https://github.com/christineylu/PythonCapstone/wiki/QSG-0110) Create UI/UX for the landing page
> * [[QSG - 0120]](https://github.com/christineylu/PythonCapstone/wiki/QSG-0120) Create UI/UX for the Admin portal 
> * [[QSG - 0130]](https://github.com/christineylu/PythonCapstone/wiki/QSG-0130) Create UI/UX for the Player portal 
> * [[QSG - 0140]](https://github.com/christineylu/PythonCapstone/wiki/QSG-0140) Create UI/UX for Game play 
> * [[QSG - 0150]](https://github.com/christineylu/PythonCapstone/wiki/QSG-0150) Chat box functionality 
> * [[QSG - 0160]]() Lorem Ipsum Dolor

## Authentication

* [QSG - 02X] Authentication (Permissioning)
> * [[QSG - 0200]](https://github.com/christineylu/PythonCapstone/wiki/QSG-0200) Homescreen + password access required 
> * [[QSG - 0210]](https://github.com/christineylu/PythonCapstone/wiki/QSG-0210) Password 1 = Admin Access 
> * [[QSG - 0220]](https://github.com/christineylu/PythonCapstone/wiki/QSG-0220) Password 2 = Game Access 
> * [[QSG - 0230]](https://github.com/christineylu/PythonCapstone/wiki/QSG-0230) Admin portal: Collection of game rooms + create new room with password 
> * [[QSG - 0240]](https://github.com/christineylu/PythonCapstone/wiki/QSG-0240) User portal: Create an account: username + password; forgot password 
> * [[QSG - 0250]](https://github.com/christineylu/PythonCapstone/wiki/QSG-0250) Logged in user page + game access 
> * [[QSG - 0260]](https://github.com/christineylu/PythonCapstone/wiki/QSG-0260) Lorem Ipsum Dolor

## Scorekeeping

* [QSG - 03X] Scorekeeping (Tally + Statistics)
> * [[QSG - 0300]](https://github.com/christineylu/PythonCapstone/wiki/QSG-0300) Create UI/UX of container to collect scores per player per round 
> * [[QSG - 0310]](https://github.com/christineylu/PythonCapstone/wiki/QSG-0310) Link API calls to container to tally scores per player per round
> * [[QSG - 0320]]() Lorem Ipsum Dolor

## Admin

* [QSG - 04X] Admin (Dealer) functionality
> * [[QSG - 0400]](https://github.com/christineylu/PythonCapstone/wiki/QSG-0400) Admin game view UI/UX 
> * [[QSG - 0410]](https://github.com/christineylu/PythonCapstone/wiki/QSG-0410) Admin functionality - shuffle + deal 
> * [[QSG - 0420]]() Lorem Ipsum Dolor

## Player

* [QSG - 05X] Player functionality
> * [[QSG - 0500]](https://github.com/christineylu/PythonCapstone/wiki/QSG-0500) Player game view UI/UX

As a player, I want to {view and understand the sneakers that have launched}, So that I {build the most valuable collection}.
**AC:** Given {the sneakers have launched for the week}, When {I hover over a sneaker card} Then {a magnified view of the card appears (genie)}

As a player, I want to {select the most valuable sneaker card I can afford}, So that I {can multiply the value of my collection}. 
**AC:** Given {the amount of money I can spend} When {I confirm a sneaker} Then {the sneaker enters my collection}

> * [[QSG - 0510]](https://github.com/christineylu/PythonCapstone/wiki/QSG-0510) Player hand view (unique to instance)
> * [[QSG - 0520]](https://github.com/christineylu/PythonCapstone/wiki/QSG-0520) Player collection storage (unique to instance)

> * [[QSG - 0530]]() Lorem Ipsum Dolor






As gamemaster, I want to {deal out the sneakers}, So that I {display which sneakers have been launched for the week}.
AC: Given {the start of each full round}, When {the launch day button is clicked} Then {cards to fill in the open # of slot will be filled}

As gamemaster, I want to {tally players points}, So that I {can keep track of the game to determine a winner}.
AC: Given {the end of each player's round}, When {player ends their turn} Then {input points into scoreboard}

As gamemaster, I want to {statistically derive how cards should display}, So that I {create levels for different age groups}.
AC: Given {the difficulty level selected}, When {each round starts} Then {algorithm adjusts to easier point system}

----
