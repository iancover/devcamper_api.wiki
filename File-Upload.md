# [express-fileupload](https://www.npmjs.com/package/express-fileupload)

A simple [[Express|Express]] middleware for uploading files using `req.files`.

### Install
```
$ npm i express-fileupload
```

### Usage
Used in this app to load static image files from `/public/uploads` directory when a user uploads an image file:

```javascript
// server.js
const fileUpload = require('express-fileupload')
app.use(fileUpload())

// /controllers/bootcamps.js > bootcampPhotoUpload() line: 170
const file = req.files.file;
```