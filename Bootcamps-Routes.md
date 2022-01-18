### [bootcamps.js](https://github.com/iancover/devcamper_api/blob/master/routes/bootcamps.js)

This module handles routes for bootcamp requests to simply call the controller function when route is requested:

1. Init [[Express|Express]] Router
```javascript
const express = require('express')
const router = express.Router()
```

2. Import bootcamp controllers so import those functions
```javascript
const { /* bootcamp controllers... */ } = require('../controllers/bootcamps')
```

3. Import Bootcamp model for database
```javascript
const { /* bootcamp controllers... */ } = require('../controllers/bootcamps')
const Bootcamp = require('../models/Bootcamp')
```

4. Import middleware to handle the paginations
```javascript
const advancedResults = require('../middleware/advancedResults')
```

5. Need additional routers to access the courses and reviews
```javascript
const courseRouter = require('./courses')
const reviewRouter = require('./reviews')
```