![Arch](https://reinvently.com/wp-content/uploads/2019/08/scheme.jpg)
![SA] (https://i.postimg.cc/hvDd5d0k/IMG-0728.jpg)

# Client server: Collect data / receive results
- Action Card: BACKEND call to **TOKEN CARDS**
- Card selected: FRONTEND call to **CARDS DRAWN**
- Score Tally: BACKEND call to sum points of **TOKEN CARDS** + **CARDS DRAWN**

# Web Container: Flask
- AWS Elastic Beanstalk to deliver Python Flask web app

# Frontend: HTML
- Background template with positions to insert cards: Static board
- Cards drawn: BACKEND call to **CARDS REMAINING** to put onto game board
- Cards positioned on screen: CLIENT SERVER to receive BACKEND CALL for **TOKEN CARDS** action
- Cards to update position during each player's turn

# Backend: Python
- Cards remaining: Sneaker cards (random) distributed to game board from static **IMAGES** folder
- Token card: Token cards (random) in action pile distributed to each player at the beginning of each turn from static **IMAGES** folder

# File system: Static Images
- Game Board
- Token Cards
- Sneaker Cards

# Database: MySQL
- [MySQLdb](https://pypi.org/project/MySQL-python/1.2.5/)
- User instance to persist
- User score to persist and tally
- Game instance to persist
- Cards on board to tag with temporary position

# FRONTEND INTERACTIONS: 
- x1 Round = x15 Sneaker Cards on game board
- x5 Rounds = End of the game
- Score tallies at the end of each round
- Each player draws randomly x3 Tokens to begin the game

# USER INTERACTIONS: 
- Each player has only x2 options: Pass or play x1 Token 
- Player must then collect the sneaker on launch day (#1 position in frame) at the end of their turn
- Player collects a new Token at the end of each turn

# MAPPING REQUIRED: 
**TAGGING**
- UNIT TYPE
- POINT VALUE
- POSITION ON GAME BOARD
#
**CARDS**
- TOTAL CARDS: 86
- Card Type 1: 1k Unit +5 points (Total: 13)
- Card Type 2: 25k Unit +4 points (Total: 14)
- Card Type 3: 100k Unit +3 points (Total: 10)
- Card Type 4: 500k Unit +2 points (Total: 17)
- Card Type 5: 1M+ Unit +1 point (Total: 17)
- Card Type 6: Fake Unit Negative points (Total: 3)
- Card Type 7: Goat Multiplier $? 1 point for each card in your collection including this one, e.g. 1 point for 1 card, 4 points for 2 cards, 9 points for 3 cards in your collection (Total: 8)
#
**TOKENS**
- Token Type 1: +1 point for specific sneaker type (Total: 5)   
- Token Type 2: Reshuffle position of sneakers on the game board (Total: 5)   
- Token Type 3: Move position of a specific sneaker forwards (Total: 5)   
- Token Type 4: Move position of a specific sneaker backwards (Total: 5)   
- Token Type 5: Discard sneaker cards on the game board (Total: 5)  
- Token Type 6: Discard token cards and draw new ones (Total: 1)