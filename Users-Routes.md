### [users.js](https://github.com/iancover/devcamper_api/blob/master/routes/users.js)

```javascript
const express = require('express');

// Import controllers & model
const { 
  getUsers, 
  getUser, 
  createUser, 
  updateUser, 
  deleteUser
} = require('../controllers/users');

const User = require('../models/User');

// Setup router merging params
const router = express.Router({ mergeParams: true });

/** 
 Middleware
 'advancedResults' sorts and handles pagination
 'protect' protects private routes access
 'authorize' grants role specific access
*/
const advancedResults = require('../middleware/advancedResults');
const { protect, authorize } = require('../middleware/auth');
router.use(protect);
router.use(authorize('admin'));

// Routes
// -------------
// @route Get all users and create user
// @access Private admin - logged in protected and auth admin only access
router
  .route('/')
  .get(advancedResults(User), getUsers)
  .post(createUser);

// @route Get/Update/Delete user
// @access Private admin - logged in protected and auth admin only access
router
  .route('/:id')
  .get(getUser)
  .put(updateUser)
  .delete(deleteUser);

module.exports = router;
```