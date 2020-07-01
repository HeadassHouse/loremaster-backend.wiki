# General Query Writing

## General querying Structure
The general structure is broken into two main pieces, the query, and the optional variables portion. 
```js
{ 
    "query": "query { login(userName: 'username', password: 'password') { _id userName } }",
    "variables": null  // Not using the variables portion
}
```
```js
{ 
    "query": "mutation($account: AccountInput!) { createAccount(account: $account) { code } }",
    "variables": {  // Using the variables portion
        "account": {
            "userName": "bsmith382",
            "name":"Bob Smith",
            "email": "bsmith@gmail.com",
            "password": "password"
        }
    }
}
```
This query is then sent as a post request to the ```/graphql``` endpoint.