
```js
entities: {
  users: {
    1: {
      id: 1,
      first_name: "Robin",
      last_name: "Hood",
      email: "rhood@robinhood.com",
    },

    2: {
      id: 2,
      first_name: "Little",
      last_name: "John",
      email: "ljohn@robinhood.com",
    }

  stocks: {
    1: { 
      id: 1,
      company_id: 1,
      user_id: 1,
      price: $3.22
    }
  },

  watchlist_item: {
    1: {
      id: 1,
      stock_id: 1
      user_id: 1
    }
  }

  portfolio_item: {
    1: {
     id: 1,
     stock_id: 1,
     user_id: 1
    }
  }
},
session: {
  id: 1
},
ui: {
  loading: boolean
},

errors: {
  login: "invalid credentials"
}
```
