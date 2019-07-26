## HTML
GET /  SHOW StaticPagesController#root

## API Endpoints

### users
GET  SHOW /api/users/id - returns the user information like, total potfolio value, transaction, trades made.

POST CREATE /api/users - sign up 

### session
POST SHOW /api/session/id - log in returns user information same as users/id

DELETE /api/session - log out 

### stocks

GET SHOW /api/stocks/:id - shows information about the stock, news

### transactions
POST /api/user/:user_id/transactions - shows all the transactions made by the user

