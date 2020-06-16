# Welcome to the Quarantine Sneaker Game wiki!

This is an originally created game that was born from quarantine lockdown.

An MVP version of this game will allow users to deal the set of cards, persist the selection per user and tally the points scored at the end of each round as well as the overall game.

----
## [Sprint Planning Overview] (https://github.com/christineylu/PythonCapstone/wiki/Overall-Sprint-Planning)


As gamemaster, I want to {deal out the sneakers}, So that I {display which sneakers have been launched for the week}.
AC: Given {the start of each full round}, When {the launch day button is clicked} Then {cards to fill in the open # of slot will be filled}

As gamemaster, I want to {tally players points}, So that I {can keep track of the game to determine a winner}.
AC: Given {the end of each player's round}, When {player ends their turn} Then {input points into scoreboard}

As gamemaster, I want to {statistically derive how cards should display}, So that I {create levels for different age groups}.
AC: Given {the difficulty level selected}, When {each round starts} Then {algorithm adjusts to easier point system}

----

As a player, I want to {view and understand the sneakers that have launched}, So that I {build the most valuable collection}.
AC: Given {the sneakers have launched for the week}, When {I hover over a sneaker card} Then {a magnified view of the card appears (genie)}

As a player, I want to {select the most valuable sneaker card I can afford}, So that I {can multiply the value of my collection}. 
AC: Given {the amount of money I can spend} When {I confirm a sneaker} Then {the sneaker enters my collection}