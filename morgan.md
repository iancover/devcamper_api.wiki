# [Morgan](https://www.npmjs.com/package/morgan)

***
An [NPM](https://www.npmjs.com) middleware module to log application activity to the console. For example in this app we configure this dependency to log when in development stage:

```javascript
const morgan = require('morgan')

if (process.env.NODE_ENV === 'development') {
  app.use(morgan('dev'));
}
```