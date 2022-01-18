# [Colors](https://www.npmjs.com/package/colors)

***
An [NPM](https://www.npmjs.com) module for coloring the console output created by the logger. For example to specify log output to be yellow and bold text like example below:

```javascript
 const colors = require('colors')

const server = app.listen(
  process.env.PORT, 
  console.log(`Server running in ${process.env.NODE_ENV} mode on port ${PORT}`.yellow.bold)
);
```