```js
{
  entities: {
    user: { name, email, homeAddress, workAddress, workArrive, departWorkBy, coords},
    weather: [ 7: 0, 8: 0, 9: 0 ]
    transit: { 
      morning: {...route details},
      afternoon: {...route details}
    },
    events: [ 
      '9:am': details...
      ... full day of events
    ]
  },
  session: {
    isAuthenticated: false,
    user: {
      userId: 1
    }
  },
  errors: {
    session: []
  }
}
```
