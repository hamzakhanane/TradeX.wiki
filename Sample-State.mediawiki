{
  entities: {
    users: {
      1: {
        id: 1,
        username: "HamzaK"
        email: hamza@gmail.com,
        Stocks_owned: [1,3,5,7],
      },
       2: {
        id: 2,
        username: "Sarah"
        email: sarah@gmail.com,
        Stocks_owned: [10,45,79,7]
      },
       3: {
        id:3,
        username: "DemoUser"
        Stocks_owned: [88,91,4,74]
      },
    },
    stocks: {
      20: {
        id: 20,
        company: "UBER",
        acrynom: "UBER",
        current_price: 24.32,
        ticker_price : 2.1,
        ticker_percentage: 1.876  ,
      },
       31: {
        id: 31,
        company: "Apple",
        acrynom: "AAPL",
        current_price: 108.32,
        ticker_price : 1.89,
        ticker_percentage: 0.92 , 
      },
    },
    Potfolio: {
      2: {
        id: 2,
        user_id: 1
        stock_id: 14 ,
        total-value: 1897.98,
        num_stocks: 98,
      },
       3: {
        id: 3,
        user_id: 1
        stock_id: 77,
        total-value: 1897.98,
        num_stocks: 75,
      },     
    }
    Watchlists: {
      10: {
        id: 10,
        user_id: 11,
        stock_id: 98,
      },
       11: {
        id: 11,
        user_id: 14,
        stock_id: 43,
      },
    }
   Transactions: {
      10: {
        id: 10,
        stock_id: 32,
        user_id: 1,
        total_price: 143.29
      },
      11: {
        id:11
        stock_id: 34
        user_id: 21
        total_price: 87.65
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["buying power is not enough"],
  },
  session: { currentUserId: 25 }
}