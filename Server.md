# server.js

The main server file holds the [[Express|express]] application with multiple [NPM](https://www.npmjs.com) modules to manage our application. The main configuration is:

```javascript
const express = require('express');
const app = express();

const PORT = process.env.PORT || 5000;
const server = app.listen(
  PORT, 
  console.log(`Server running in ${process.env.NODE_ENV} mode on port ${PORT}`.yellow.bold)
);
```

***
## App Dependencies
* [[Express|Express]] 
* [[Path|Path]]
* [[Dotenv|Dotenv]] 
* [[Morgan|Morgan]]
* [[Helmet|Helmet]]
* [[Colors|Colors]]
* [[File Upload|File Upload]]