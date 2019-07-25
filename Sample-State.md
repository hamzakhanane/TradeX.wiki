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
        company: "UBER,
        acrynom: "UBER"
        
        authoredChirpIds: [1, 3],        
      },
      25: {
        id: 25,
        username: "blue_toucan",
        authoredChirpIds: [2],
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    },
    Potfolio: {
      10: {
        likerId: 11,
        chirpId: 1,
      },
      11: {
        likerId: 25,
        chirpId: 1,
      },
      12: {
        likerId: 25,
        chirpId: 3,
      },
    }
    Watchlists: {
      10: {
        likerId: 11,
        chirpId: 1,
      },
      11: {
        likerId: 25,
        chirpId: 1,
      },
      12: {
        likerId: 25,
        chirpId: 3,
      },
    }
   Transactions: {
      10: {
        likerId: 11,
        chirpId: 1,
      },
      11: {
        likerId: 25,
        chirpId: 1,
      },
      12: {
        likerId: 25,
        chirpId: 3,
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