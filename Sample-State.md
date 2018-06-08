const sampleState = {

  entities: {
    users: 
       2:  {
        id: 1,
        firstName: "stephen",
        lastName: "king",
        email: "stevedaman@gmail.com",
        buyingPower: 100000
      }
  }
    
    portfolios: {
      2: {
        id: 2,
        userId: 1,
        value: 5000,
        holdings: {
          2: 10
        }
      }
    },

    watchlist: {
      2: {
        id: 2,
        user_id: 2,
        asset_id: 
      }
    },

    assetOwnerships: {
      99: {
        id: 1192,
        asset_id: 1,
        portfolio_id: 2,
        price_purchased: 50,
        amount: 5,
      }
    },

    searchedAssets: {
       1: {
        ASSET OBJ
        } 
    },

    assets: {
      1: {
        id: 1,
        symbol: "BAC",
        name: "Bank of America",
        description: "Warren Buffet invested in this company",
        ceo: "Brian T. Moynihan",
        numEmployees: 209000,
        watchlist_id: 2, 
        latest_price: 100
      }
    }
  },

  ui: {
    loading: true/false
  },

  errors: {
    login: ["Password does not match email"],
    tradeForm: ["Insufficient buying power."],
    tradeForm: ["Insufficient number of assets."],
  },

  session: { 
        id: 1,
        email: "stevedaman@gmail.com",
  }
};