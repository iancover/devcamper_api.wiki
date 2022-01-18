# [Express](http://expressjs.com/)
Is a minimal and flexible framework for [Node](https://nodejs.org) that provides a robust set of features for web and mobile applications.
### Install
```
$ npm i express
```
### Setup
```javascript
const express = require('express')
const app = express()

// example: to parse JSON with the built-in method
app.use(express.json())

// example: to setup a server
const port = '3000'
app.listen(port, console.log(`Server running on port: ${port}`))
```