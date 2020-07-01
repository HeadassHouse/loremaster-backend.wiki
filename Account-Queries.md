# Account Query

## GraphQL Spec
```gql
type Account {
    _id: ID
    userName: String
    name: String
    email: String
    friends: [ ID ]
}

type Query {
    login(userName: String!, password: String!): Account
}
``` 

## What a Query Would Look Like
In base GraphQL:
```gql
query {
    login(userName: "user", password: "password") {
        _id
        name
        userName
        email
        friends {
            _id
        }
    }
}
```

What the return looks like:
```json
{
  "data": {
    "login": {
      "_id": "000000000000000000000000",
      "name": "John Smith",
      "userName": "jsmith",
      "email": "jsmith@test.com",
      "friends": [
        "000000000000000000000001",
        "000000000000000000000002"
      ]
    }
  }
}
```