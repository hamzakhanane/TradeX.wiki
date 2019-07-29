## HTML
GET / StaticPagesController#root

## API Endpoints

### users
GET  /api/users/id - returns the user information like, total potfolio value, transaction, trades made.

POST /api/users - sign up 

### session
POST  /api/session/id - log in returns user information same as users/id

DELETE /api/session/id - log out 

### stocks

GET  /api/stocks/:id - shows information about the stock, news
GET /api/stocks - index for the all the stocks

### transactions
POST /api/user/:user_id/transactions - shows all the transactions made by the user

