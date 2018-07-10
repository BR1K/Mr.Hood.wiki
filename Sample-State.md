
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
    },

  stocks: {
    1: { 
      id: 1,
      company_id: 1,
      user_id: 1,
      price: $3.22
      day_high: { date: 7/10/2018, price: $4.23 }
      day_low: {date: 7/10/2018, price: $2.89 }
      52wk_high: { price: $6.28 }
      52wk_low: { price: $1.08 }
      volume: { date: 7/10/2018, vol: 8m }
      avg_volume: { 6.5m }
    },
  },
  
  companies: {
    1: {
      id: 1,
      name: 'Mr. Hood',
      CEO: 'Brikend Behrami',
      market_cap: '5.5b',
      industry: 'finance',
      description: 'leading commission free stock/asset trading platform'
    },
  },

  watchlist_item: {
    1: {
      id: 1,
      stock_id: 1
      user_id: 1
    },
  },

  portfolio_item: {
    1: {
     id: 1,
     stock_id: 1,
     user_id: 1
    },
  },
},
session: {
  id: 1
},
ui: {
  loading: boolean
},

errors: {
  login: "invalid credentials"
},
```
