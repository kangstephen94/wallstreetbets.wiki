## FrontEnd Routes
* /login 
* /signup
* /dashboard -homepage: includes user's portfolio, watchlist, portfolio performance chart
* /asset/:symbol - asset's show page: includes asset performance chart, buy/sell functionality, company info

## API Endpoints

### users
* POST /api/users - create new user

### sessions
* POST /api/session - signin
* DELETE /api/session - signout

### assets
* GET /api/assets/:asset_id - gets single asset
* GET /api/assets/search?:query=query_val - searches assets

### watchlist 
* GET /api/watchlists/:watchlist_id - gets the current user watchlist

### watchlistitem
* GET /api/watchlistitems/:watchlist_id 
* POST /api/watchlistitems/:watchlist_id 
* DELETE /api/watchlistitems/:watchlist_id 

### portfolio
* GET /api/portfolios/:portfolio_id - gets the user portfolio(and associated assets)

### assetownership
* GET /api/assetownerships/ -gets entire user 'orderbook' 
* GET /api/assetownerships/:assetownership_id  -gets one specific asset purchase from 'orderbook'
* POST /api/assetownerships - 'buying a stock', adds asset purchase to 'orderbook'
* DELETE /api/assetownerships/:assetownership_id - 'selling a stock', deletes asset purchase from 'orderbook'

