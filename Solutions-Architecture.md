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