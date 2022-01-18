# [path](https://nodejs.org/dist/latest-v11.x/docs/api/path.html#path_path_join_paths)

A [Node](https://nodejs.org) built-in module providing utilities for working with files and directory paths. 

For example in this app it is used to link our static files in the `/public` directory:

```javascript
const path = require('path')

app.use(express.static(path.join(__dirname, 'public')))
```