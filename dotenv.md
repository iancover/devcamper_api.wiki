# [Dotenv](https://www.npmjs.com/package/dotenv)

An [NPM](https://www.npmjs.com) package for accessing environment variables using `process.env`, this app stores the variables in a configuration file `config.env`. For example to access a custom variable `NODE_ENV` stored in the config file when in development:

```javascript
const dotenv = require('dotenv')
dotenv.config({ path: './config/config.env'});

if (process.env.NODE_ENV === 'development') {
  // Do something in development stage only...
}
```