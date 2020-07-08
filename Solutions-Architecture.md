![Arch](https://reinvently.com/wp-content/uploads/2019/08/scheme.jpg)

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
# Mapping required: 
- Card Type 1: 1k Unit $500 +5 points (Total: )
- Card Type 2: 25k Unit $200 +4 points (Total: )
- Card Type 3: 100k Unit $180 +3 points (Total: )
- Card Type 4: 500k Unit $150 +2 points (Total: )
- Card Type 5: 1M+ Unit $100 +1 points (Total: )
- Card Type 6: Negative points -1 points (Total: )
- Card Type 7: Goat Multiplier $? 1 point for each card in your collection including this one, e.g. 1 point for 1 card, 4 points for 2 cards, 9 points for 3 cards in your collection (Total: 6)
- Token Type 1: 
- Token Type 2:
- Token Type 3:
- Token Type 4:
- Token Type 5: