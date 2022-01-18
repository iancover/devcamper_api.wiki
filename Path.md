# [Path](https://nodejs.org/dist/latest-v11.x/docs/api/path.html#path_path_join_paths)

A [Node](https://nodejs.org) built-in module providing utilities for working with files and directory paths. In this app used to configure [[dotenv|Dotenv]] linking the path to the `config.env` file:

```javascript
const path = require('path')

dotenv.config({ path: './config/config.env'})
```