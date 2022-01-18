### [auth.js](https://github.com/iancover/devcamper_api/blob/master/routes/auth.js)

This module routes the requests that require the user to be authenticated and logged in:

1. Create the [[Express|Express]] Router.
```javascript
const express = require('express')
const router = express.Router()
```

2. Import Auth Controllers and Middleware
```javascript
const { /*  auth controller functions... */ } = require('../controllers/auth')
const { /* auth middleware... */ } = require('../middleware/auth') 
```
3. Route Requests and Export Router
```javascript
router.post('/register', register)
router.post('/login', login)
router.get('/logout', logout)
router.get('/me', protect, getMe)
router.put('/updatedetails', protect, updateDetails)
router.put('/updatepassword', protect, updatePassword)
router.post('/forgotpassword', forgotPassword)
router.put('/resetpassword/:resettoken', resetPassword)
```