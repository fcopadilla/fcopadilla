# Table of Contents

1. [Lesson 198: Section Intro](#lesson-198-section-intro)
2. [Lesson 199: Image Uploads Using Multer: Users](#lesson-199-image-uploads-using-multer-users)
3. [Lesson 200: Configuring Multer](#lesson-200-configuring-multer)
4. [Lesson 201: Saving Image Name to Database](#lesson-201-saving-image-name-to-database)
5. [Lesson 202: Resizing Images](#lesson-202-resizing-images)
6. [Lesson 203: Adding Image Uploads to Form](#lesson-203-adding-image-uploads-to-form)
7. [Lesson 204: Uploading Multiple Images: Tours](#lesson-204-uploading-multiple-images-tours)
8. [Lesson 205: Processing Multiple Images](#lesson-205-processing-multiple-images)
9. [Lesson 206: Building a Complex Email Handler](#lesson-206-building-a-complex-email-handler)

# Lesson 198: Section Intro

In this section we will include advanced features like: file uploads, image processing, sending emails and accepting credit card payments using Stripe.

# Lesson 199: Image Uploads Using Multer: Users

We will use the "Multer" package for uploading images. We will start by the users photos, starting in the "User" router ("userRoutes.js").

Multer is a very popular middleware to handle "multi-part form data", which is a media type (or content type) used to encode binary data in HTTP requests. So far, we have user url-encoded form in order to update the user data, and for that we also had to include a special middleware. Multer is basically a middleware for multi-part form data.

What we want to do here is to alow the user to upload a photo in the "/updateMe" route.

First we need to use NPM to install the "Multer" package:

```shell
npm i multer
```

Once the package is installed, we will see it on our "package.json" file:

```json
{
  "name": "natours",
  "version": "1.0.0",
  "description": "Learning node, express and mongoDB",
  "main": "app.js",
  "scripts": {
    "start:dev": "nodemon server.js",
    "start:prod": "NODE_ENV=production nodemon server.js",
    "debug": "ndb server.js",
    "watch:js": "parcel watch ./public/js/index.js --out-dir ./public/js --out-file bundle.js",
    "build:js": "parcel watch ./public/js/index.js --out-dir ./public/js --out-file bundle.js"
  },
  "author": "Curro Padilla",
  "license": "ISC",
  "dependencies": {
    "@babel/polyfill": "^7.12.1",
    "axios": "^1.10.0",
    "bcryptjs": "^2.4.3",
    "cookie-parser": "^1.4.7",
    "dotenv": "^16.4.5",
    "express": "^4.19.2",
    "express-mongo-sanitize": "^2.2.0",
    "express-rate-limit": "^7.4.1",
    "helmet": "^8.0.0",
    "hpp": "^0.2.3",
    "jsonwebtoken": "^9.0.2",
    "mongoose": "^5.13.22",
    "morgan": "^1.10.0",
    "multer": "^2.0.2",
    "nodemailer": "^6.9.15",
    "pug": "^3.0.3",
    "slugify": "^1.6.6",
    "validator": "^13.12.0",
    "xss-clean": "^0.1.4"
  },
  "devDependencies": {
    "eslint": "^8.57.0",
    "eslint-config-airbnb": "^19.0.4",
    "eslint-config-prettier": "^9.1.0",
    "eslint-plugin-import": "^2.29.1",
    "eslint-plugin-jsx-a11y": "^6.8.0",
    "eslint-plugin-node": "^11.1.0",
    "eslint-plugin-prettier": "^5.1.3",
    "eslint-plugin-react": "^7.34.2",
    "parcel-bundler": "^1.12.5",
    "prettier": "^3.3.0"
  }
}
```

Now we can import Multer in "userRoutes.js":

```javascript
const express = require('express');
const multer = require('multer');
const userController = require('../controllers/userController');
const authController = require('../controllers/authController');
```

The next step is to configure a so called "Multer upload" and then use it, calling the `multer()` function we have just importer:

```javascript
// BUILD THE MULTER UPLOAD:
const upload = multer();
```

Then we have to pass in an "options" object. The only option we are going to specify is the **destination** ("dest"), that we are going to set to `'public/img/users'` (this is where we have all the user images in our database):

```javascript
// BUILD THE MULTER UPLOAD:
const upload = multer({ dest: 'public/img/users' });
```

> [!NOTE]  
> Later on we will add some more options, in order to add extra functionalities to the file upload.

We could have called the `multer()` function without specifying any destination, and then the uploaded image would have been stored in memory and not saved anywhere to the disk.

We can now use this "upload" to create a middleware function that we can add to the "/updateMe" route. for that, we can use the `single()` function on "upload" ("single" because we want to upload just one file), passing in the name of the field in the form that is going to hold the file to be uploaded ("photo" in our case):

```javascript
// Protected routes:
router.use(authController.protect);

router.patch('/updateMyPassword', authController.updatePassword);

router.get('/me', userController.getMe, userController.getUser);
router.patch('/updateMe', upload.single('photo'), userController.updateMe);
router.delete('/deleteMe', userController.deleteMe);
```

Recapping:

1. We imported the "Multer" package.
2. We created the "upload", defining the necessary settings (just the destination in our case).
3. We use that "upload" to create a new middleware that we can add to the stack of the route that we want to use to upload the file. For that we use `upload.single()`, because we only want to upload one file, and then we pass in the form field that is going to hold this file ("photo").

This middleware will take care of taking the file and copying to the specified location. Next, it will call the next midleware in the stack, that will be `updateMe()`. It will also put the file (or some information about the file) on the "request" object. We can put a `console.log()` in `updateMe()` to check it out. We will also check out `req.body`:

```javascript
// UPDATE THE CURRENT USER DATA:
exports.updateMe = catchAsync(async (req, res, next) => {
  console.log(req.file);
  console.log(req.body);

  // 1. Create an error if the user tries to update the password:
  if (req.body.password || req.body.passwordConfirm) {
    return next(
      new AppError(
        'This route is not for password updates. Please use "/updateMyPassword" instead',
        400
      )
    );
  }

  // 2. Filter out unwanted field names:
  const filteredBody = filterObj(req.body, 'name', 'email');

  // 3. Update the user document:
  const updatedUser = await User.findByIdAndUpdate(req.user.id, filteredBody, {
    new: true,
    runValidators: true,
  });

  res.status(200).json({
    status: 'success',
    data: {
      user: updatedUser,
    },
  });
});
```

With this we are ready to test it in Postman. For that, we can make the `/updateMe` request. We wanto to update the user called "Leo Gillespie". So first we will need to login with that user, using the `/login` endpoint, with the following credentials in the body payload:

```json
{
  "email": "leo@example.com",
  "password": "{{password}}"
}
```

Once we have successfully logged in, we can make the request to the `/updateMe` endpoint, changing just the user's name, and specifying the "photo" property. We should do that using the "form-data" tab in Postman, because that is the way we can send multi-part form data. In htere, we just specify the key and value for "name" (as "Text" type) and "photo" (as "File" type, enabling a file selector which allows us to select a file from our computer).

We can then send the request, getting a "200 OK" status, with the response body:

```json
{
  "status": "success",
  "data": {
    "user": {
      "role": "guide",
      "_id": "5c8a1f292f8fb814b56fa184",
      "name": "Leo J. Gillespie",
      "email": "leo@example.com",
      "photo": "user-5.jpg",
      "__v": 0
    }
  }
}
```

The photo was not updated yet in the database output, because that is something we still need to implement. For now we only wanted to upload the image to the folder we specified, and we can also take a look at the output for `req.file` and `req.body` in the console:

```shell
{
  fieldname: 'photo',
  originalname: 'leo.jpg',
  encoding: '7bit',
  mimetype: 'image/jpeg',
  destination: 'public/img/users',
  filename: 'e8252a2caa10d77c092389fc0f25256c',
  path: 'public/img/users/e8252a2caa10d77c092389fc0f25256c',
  size: 207078
}
[Object: null prototype] { name: 'Leo J. Gillespie' }
PATCH /api/v1/users/updateMe 200 122.552 ms - 167
```

We can see that we got a lot of information about the file in `req.file`: its original name, type, size and new filename.

In `req.body` we only got the "name" property. This is because the body parser is not able to handle files (this is the reason we need the "Multer" package).

If we now go to the target folder (/public/img/users), we can see the file named "e8252a2caa10d77c092389fc0f25256c" has been created there. We will not be able to see it, because it does not even have an extension. So the file upload worked, although we are not really where we wanted yet: we want to give it a better file name and re-organise the code before actually saving the file to the database.

# Lesson 200: Configuring Multer

We can configure Multer to our needs:

1. Give images a better file name.
2. Only allow image files to be uploaded to our server.

To start, we are going to move all the Multer stuff from the "User" router to the "User" controller:

```javascript
const multer = require('multer');
const User = require('../models/userModel');
const catchAsync = require('../utils/catchAsync');
const AppError = require('../utils/appError');
const factory = require('./handlerFactory');

// MULTER SET UP:
// Build the Multer upload:
const upload = multer({ dest: 'public/img/users' });
```

Now we need to create a middleware function (`uploadUserPhoto()`), which will be equal to `upload.single('photo')`:

```javascript
const multer = require('multer');
const User = require('../models/userModel');
const catchAsync = require('../utils/catchAsync');
const AppError = require('../utils/appError');
const factory = require('./handlerFactory');

// MULTER SET UP:
// Build the Multer upload:
const upload = multer({ dest: 'public/img/users' });

// Middleware for uploading photos:
exports.uploadUserPhoto = upload.single('photo');
```

We can then use this middleware in the "User" router:

```javascript
const express = require('express');
const userController = require('../controllers/userController');
const authController = require('../controllers/authController');

// ROUTES:
const router = express.Router();

// Unprotected routes:
router.post('/signup', authController.signup);
router.post('/login', authController.login);
router.get('/logout', authController.logout);
router.post('/forgotPassword', authController.forgotPassword);
router.patch('/resetPassword/:token', authController.resetPassword);

// Protected routes:
router.use(authController.protect);

router.patch('/updateMyPassword', authController.updatePassword);

router.get('/me', userController.getMe, userController.getUser);
router.patch(
  '/updateMe',
  userController.uploadUserPhoto,
  userController.updateMe
);
router.delete('/deleteMe', userController.deleteMe);

// Administrator actions:
router.use(authController.restrictTo('admin'));

router
  .route('/')
  .get(userController.getAllUsers)
  .post(userController.createUser);

router
  .route('/:id')
  .get(userController.getUser)
  .patch(userController.updateUser)
  .delete(userController.deleteUser);

module.exports = router;
```

Once we have moved everything to the controller, we can start configuring Multer to our needs. For that, we are going to create one Multer **Storage** and one Multer **Filter**. Then we are going to use that storage and filter to create the upload from there.

For the **Multer Storage** we use `multer.diskStorage()`. Here we can take a couple of options:

- `destination`: here we cannot simply define the path as we did before. It is a callback function that has access to the current request, the currently uploaded file and a "callback" function (`cb`), which is like the `next()` function in Express. To actually define the destination we need to call that callback, adding the following arguments:
  - Error: if there is one or `null` it there is not.
  - The actual destination (`'public/img/users'`).
- `filename`: we need to define yet another callback function with a similar signature. We want to give our files a unique filename. For that, we will name them as "user" dash user id dash current timestamp followed by the file extension. This ensures uniqueness for the file names.
  - First up, we will need to extract the file type from the uploaded file, which is on the `mimetype` property in the "file" object ("image/jpeg" in our case). From there, we can split the string and get the second element.
  - After this we need to call the "callback" function with `null` error and then the file name we want to specify, using a template literal for that:

```javascript
// MULTER SET UP:
// Build the Multer Storage:
const multerStorage = multer.diskStorage({
  destination: (req, file, cb) => {
    cb(null, 'public/img/users');
  },
  filename: (req, file, cb) => {
    // user-userId-timestamp.extension
    const ext = file.mimetype.split('/')[1];
    cb(null, `user-${req.user.id}-${Date.now()}.${ext}`);
  },
});

// Build the Multer upload:
const upload = multer({ dest: 'public/img/users' });

// Middleware for uploading photos:
exports.uploadUserPhoto = upload.single('photo');
```

> [!NOTE]  
> We could also choose to store the file in memory as a buffer so that we could use it in other processes.

The Multer Storage is a complete definition of how we want to store our files: destination and file name.

The next step is to create a **Multer Filter**, which will be a callback function like the ones we had before, accessing the request, file and "callback". In this function the goal is to test if the uploaded file is an image. It it is, then we pass "true" into the callback function and if it is not, we pass "false" into it along with an error.

For the test we will use the `mimetype` property, checking it starts with "image". For error passed to the callback function in the `else` block, we will create an `AppError()`, with a "400" status code for "Bad Request":

```javascript
// MULTER SET UP:
// Build the Multer Storage:
const multerStorage = multer.diskStorage({
  destination: (req, file, cb) => {
    cb(null, 'public/img/users');
  },
  filename: (req, file, cb) => {
    // user-userId-timestamp.extension
    const ext = file.mimetype.split('/')[1];
    cb(null, `user-${req.user.id}-${Date.now()}.${ext}`);
  },
});

// Build the Multer Filter:
const multerFilter = (req, file, cb) => {
  // Test if the file type is an image:
  if (file.mimetype.startsWith('image')) {
    cb(null, true);
  } else {
    cb(new AppError('Not an image! Please upload only images', 400), false);
  }
};

// Build the Multer upload:
const upload = multer({ dest: 'public/img/users' });

// Middleware for uploading photos:
exports.uploadUserPhoto = upload.single('photo');
```

Now we can use our Storage and Filter to create our **Multer Upload**. For that, we will replace the current options object by these variables. In `multer()` we can specify the `storage` and the `fileFilter`:

```javascript
// MULTER SET UP:
// Build the Multer Storage:
const multerStorage = multer.diskStorage({
  destination: (req, file, cb) => {
    cb(null, 'public/img/users');
  },
  filename: (req, file, cb) => {
    // user-userId-timestamp.extension
    const ext = file.mimetype.split('/')[1];
    cb(null, `user-${req.user.id}-${Date.now()}.${ext}`);
  },
});

// Build the Multer Filter:
const multerFilter = (req, file, cb) => {
  // Test if the file type is an image:
  if (file.mimetype.startsWith('image')) {
    cb(null, true);
  } else {
    cb(new AppError('Not an image! Please upload only images', 400), false);
  }
};

// Build the Multer Upload:
const upload = multer({
  storage: multerStorage,
  fileFilter: multerFilter,
});

// Middleware for uploading photos:
exports.uploadUserPhoto = upload.single('photo');
```

We can now delete the odd file we got from the test before and repeat it, to see what we get now. Again, we get no error, and the file in our target folder (/public/img/users) is now named "user-5c8a1f292f8fb814b56fa184-1756069213873.jpeg". We can now open this file.

If we check what it has been logged to the console, we now see:

```shell
{
  fieldname: 'photo',
  originalname: 'leo.jpg',
  encoding: '7bit',
  mimetype: 'image/jpeg',
  destination: 'public/img/users',
  filename: 'user-5c8a1f292f8fb814b56fa184-1756069213873.jpeg',
  path: 'public/img/users/user-5c8a1f292f8fb814b56fa184-1756069213873.jpeg',
  size: 207078
}
[Object: null prototype] { name: 'Leo J. Gillespie' }
PATCH /api/v1/users/updateMe 200 121.382 ms - 167
```

We can also test the filter, trying to upload a file that is not an image. We get a "400 Bad Request" error as expected, with the following on the message body:

```json
{
    "status": "fail",
    "error": {
        "statusCode": 400,
        "status": "fail",
        "isOperational": true,
        "storageErrors": []
    },
    "message": "Not an image! Please upload only images",
    "stack": ...
}
```

All of our Multer configuration works fine, and now we can proceed with linking the user with the newly uploaded image.

# Lesson 201: Saving Image Name to Database

We want to save the name of the uploaded image to the corresponding updated user document. We can do that in the `updateMe()` middleware. there, the data that will be updated is in the `filteredBody` object, where we filter `req.body` of unwanted field names, keeping only the `name` and `email`:

```javascript
// UPDATE THE CURRENT USER DATA:
exports.updateMe = catchAsync(async (req, res, next) => {
  console.log(req.file);
  console.log(req.body);

  // 1. Create an error if the user tries to update the password:
  if (req.body.password || req.body.passwordConfirm) {
    return next(
      new AppError(
        'This route is not for password updates. Please use "/updateMyPassword" instead',
        400
      )
    );
  }

  // 2. Filter out unwanted field names:
  const filteredBody = filterObj(req.body, 'name', 'email');

  // 3. Update the user document:
  const updatedUser = await User.findByIdAndUpdate(req.user.id, filteredBody, {
    new: true,
    runValidators: true,
  });

  res.status(200).json({
    status: 'success',
    data: {
      user: updatedUser,
    },
  });
});
```

In order to add the file name, we can check if there is a file uploaded and, if there is one, we can assign the uploaded file name (because that is what we assign to the user, not the entire path) to `filteredBody.photo`, which will add the `photo` property to the `filteredBody` object:

```javascript
// UPDATE THE CURRENT USER DATA:
exports.updateMe = catchAsync(async (req, res, next) => {
  // 1. Create an error if the user tries to update the password:
  if (req.body.password || req.body.passwordConfirm) {
    return next(
      new AppError(
        'This route is not for password updates. Please use "/updateMyPassword" instead',
        400
      )
    );
  }

  // 2. Filter out unwanted field names:
  const filteredBody = filterObj(req.body, 'name', 'email');

  // 3. Update the photo (if there is one coming in the request):
  if (req.file) filteredBody.photo = req.file.filename;

  // 4. Update the user document:
  const updatedUser = await User.findByIdAndUpdate(req.user.id, filteredBody, {
    new: true,
    runValidators: true,
  });

  res.status(200).json({
    status: 'success',
    data: {
      user: updatedUser,
    },
  });
});
```

We can test this in Postman, selecting again "leo.png" as the image. After successfuly sending the request, we get a new iamge on the target folder (/public/img/users), and the user updated in the "Users" collection:

```json
{
  "status": "success",
  "data": {
    "data": {
      "role": "guide",
      "_id": "5c8a1f292f8fb814b56fa184",
      "name": "Leo J. Gillespie",
      "email": "leo@example.com",
      "photo": "user-5c8a1f292f8fb814b56fa184-1756311430161.jpeg",
      "__v": 0
    }
  }
}
```

New users do not have any photo at the beginning. For that, we have a "default" in the /public/img/users folder, "default.jpg". So we can go to the "User" model, and define a default for the `photo` field:

```javascript
// Define the "user" schema:
const userSchema = new mongoose.Schema({
  name: {
    type: String,
    required: [true, 'Please tell us your name!'],
  },
  email: {
    type: String,
    required: [true, 'Please provide your email'],
    unique: true,
    lowercase: true,
    validate: [validator.isEmail, 'Please provide a valid email'],
  },
  photo: {
    type: String,
    default: 'default.jpg',
  },
  role: {
    type: String,
    enum: ['user', 'guide', 'lead-guide', 'admin'],
    default: 'user',
  },
  password: {
    type: String,
    required: [true, 'Please provide a password'],
    minlength: 8,
    select: false,
  },
  passwordConfirm: {
    type: String,
    required: [true, 'Please confirm your password'],
    validate: {
      validator: function (el) {
        return el === this.password;
      },
      message: 'Passwords are not the same!',
    },
  },
  passwordChangedAt: Date,
  passwordResetToken: String,
  passwordResetExpires: Date,
  active: {
    type: Boolean,
    default: true,
    select: false,
  },
});
```

We can now create a new user in Postman, making the request to the `/signup` endpoint, with the following body:

```json
{
  "name": "Monica",
  "email": "monica@example.com",
  "password": "pass1234",
  "passwordConfirm": "pass1234"
}
```

After successfully sending the request, we will get the following response:

```json
{
  "status": "success",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY4YWYzOTYwMzFiNGM5NDM5Y2Y0ODRkZiIsImlhdCI6MTc1NjMxMzk1MywiZXhwIjoxNzY0MDg5OTUzfQ.CS_CkZ0tB7q854u8OAzu_3CbirMVUQMpE81xgzF0-Mk",
  "data": {
    "user": {
      "photo": "default.jpg",
      "role": "user",
      "active": true,
      "_id": "68af396031b4c9439cf484df",
      "name": "Monica",
      "email": "monica@example.com",
      "__v": 0
    }
  }
}
```

And if we log in in our web application we will be able to see the "default" image as her user image. we can now go ahead and update her in Postman, adding a new image, using the `/updateMe` endpoint, getting:

```json
{
  "status": "success",
  "data": {
    "user": {
      "photo": "user-68af396031b4c9439cf484df-1756314369515.jpeg",
      "role": "user",
      "_id": "68af396031b4c9439cf484df",
      "name": "Monica",
      "email": "monica@example.com",
      "__v": 0
    }
  }
}
```

And the newly updated photo is now visible in the web application.

# Lesson 202: Resizing Images

We have to control the situation in which the user uploads an image that is too big or is not square at all. For that, we need to resize and format the image so that if fits our needs in our application.

Anywhere in our application we assume that the uploaded images are square, so that we can easily display them as circles. But in the real world user will rarely upload images that are squares. We need to provide the functionality for resizing the images to be squares.

For that, we will add yet another middleware before `/updateMe()`, which will take care of the image processing:

```javascript
// MULTER SET UP:
// Build the Multer Storage:
const multerStorage = multer.diskStorage({
  destination: (req, file, cb) => {
    cb(null, 'public/img/users');
  },
  filename: (req, file, cb) => {
    // user-userId-timestamp.extension
    const ext = file.mimetype.split('/')[1];
    cb(null, `user-${req.user.id}-${Date.now()}.${ext}`);
  },
});

// Build the Multer Filter:
const multerFilter = (req, file, cb) => {
  // Test if the file type is an image:
  if (file.mimetype.startsWith('image')) {
    cb(null, true);
  } else {
    cb(new AppError('Not an image! Please upload only images', 400), false);
  }
};

// Build the Multer Upload:
const upload = multer({
  storage: multerStorage,
  fileFilter: multerFilter,
});

// Middleware for uploading photos:
exports.uploadUserPhoto = upload.single('photo');

// Middleware for resizing user photos:
exports.resizeUserPhoto = (req, res, next) => {};
```

Before continuing we can add this middleware to the stack in the `/updateMe` route, just after the photo has been uploaded:

```javascript
router.patch(
  '/updateMe',
  userController.uploadUserPhoto,
  userController.resizeUserPhoto,
  userController.updateMe
);
```

Back to the "User" controller, at this moment we already have our image file in the request (if there is any). In case there is no upload, we do not want to do anything:

```javascript
// Middleware for resizing user photos:
exports.resizeUserPhoto = (req, res, next) => {
  // Go to next middleware if there is no upload:
  if (!req.file) return next();
};
```

If we have an upload, we will of course want to do the resize. We are going to use the "sharp" package for that. We will need to install it using NPM:

```shell
npm i sharp
```

Once it is installed we will be able to see it as a dependency in our "packsge.json" file:

```json
{
  "name": "natours",
  "version": "1.0.0",
  "description": "Learning node, express and mongoDB",
  "main": "app.js",
  "scripts": {
    "start:dev": "nodemon server.js",
    "start:prod": "NODE_ENV=production nodemon server.js",
    "debug": "ndb server.js",
    "watch:js": "parcel watch ./public/js/index.js --out-dir ./public/js --out-file bundle.js",
    "build:js": "parcel watch ./public/js/index.js --out-dir ./public/js --out-file bundle.js"
  },
  "author": "Curro Padilla",
  "license": "ISC",
  "dependencies": {
    "@babel/polyfill": "^7.12.1",
    "axios": "^1.10.0",
    "bcryptjs": "^2.4.3",
    "cookie-parser": "^1.4.7",
    "dotenv": "^16.4.5",
    "express": "^4.19.2",
    "express-mongo-sanitize": "^2.2.0",
    "express-rate-limit": "^7.4.1",
    "helmet": "^8.0.0",
    "hpp": "^0.2.3",
    "jsonwebtoken": "^9.0.2",
    "mongoose": "^5.13.22",
    "morgan": "^1.10.0",
    "multer": "^2.0.2",
    "nodemailer": "^6.9.15",
    "pug": "^3.0.3",
    "sharp": "^0.34.3",
    "slugify": "^1.6.6",
    "validator": "^13.12.0",
    "xss-clean": "^0.1.4"
  },
  "devDependencies": {
    "eslint": "^8.57.0",
    "eslint-config-airbnb": "^19.0.4",
    "eslint-config-prettier": "^9.1.0",
    "eslint-plugin-import": "^2.29.1",
    "eslint-plugin-jsx-a11y": "^6.8.0",
    "eslint-plugin-node": "^11.1.0",
    "eslint-plugin-prettier": "^5.1.3",
    "eslint-plugin-react": "^7.34.2",
    "parcel-bundler": "^1.12.5",
    "prettier": "^3.3.0"
  }
}
```

Then, we will need to import it in our "User" controller:

```javascript
const multer = require('multer');
const sharp = require('sharp');
const User = require('../models/userModel');
const catchAsync = require('../utils/catchAsync');
const AppError = require('../utils/appError');
const factory = require('./handlerFactory');
const { xContentTypeOptions } = require('helmet');
```

Sharp is a very simple image processing library for NodeJS. It can do a lot of stuff, but it really shines in resizing in a very simple way. For that, we use `sharp()`, passing in the photo to resize. For this type of action (resizing a file right after uploading it) it is best to not even save it to the disk first, but to memory instead. For that we will need to change our Multer configuration, replacing our Multer Storage by `multer.memoryStorage()`:

```javascript
// MULTER SET UP:
// Build the Multer Storage:
// const multerStorage = multer.diskStorage({
//   destination: (req, file, cb) => {
//     cb(null, 'public/img/users');
//   },
//   filename: (req, file, cb) => {
//     // user-userId-timestamp.extension
//     const ext = file.mimetype.split('/')[1];
//     cb(null, `user-${req.user.id}-${Date.now()}.${ext}`);
//   },
// });
const multerStorage = multer.memoryStorage();

// Build the Multer Filter:
const multerFilter = (req, file, cb) => {
  // Test if the file type is an image:
  if (file.mimetype.startsWith('image')) {
    cb(null, true);
  } else {
    cb(new AppError('Not an image! Please upload only images', 400), false);
  }
};

// Build the Multer Upload:
const upload = multer({
  storage: multerStorage,
  fileFilter: multerFilter,
});

// Middleware for uploading photos:
exports.uploadUserPhoto = upload.single('photo');

// Middleware for resizing user photos:
exports.resizeUserPhoto = (req, res, next) => {
  // Go to next middleware if there is no upload:
  if (!req.file) return next();
};
```

the uploaded file will then be available in `req.file.buffer`, and that is what we need to pass into the `sharp()` function:

```javascript
// MULTER SET UP:
// Build the Multer Storage:
// const multerStorage = multer.diskStorage({
//   destination: (req, file, cb) => {
//     cb(null, 'public/img/users');
//   },
//   filename: (req, file, cb) => {
//     // user-userId-timestamp.extension
//     const ext = file.mimetype.split('/')[1];
//     cb(null, `user-${req.user.id}-${Date.now()}.${ext}`);
//   },
// });
const multerStorage = multer.memoryStorage();

// Build the Multer Filter:
const multerFilter = (req, file, cb) => {
  // Test if the file type is an image:
  if (file.mimetype.startsWith('image')) {
    cb(null, true);
  } else {
    cb(new AppError('Not an image! Please upload only images', 400), false);
  }
};

// Build the Multer Upload:
const upload = multer({
  storage: multerStorage,
  fileFilter: multerFilter,
});

// Middleware for uploading photos:
exports.uploadUserPhoto = upload.single('photo');

// Middleware for resizing user photos:
exports.resizeUserPhoto = (req, res, next) => {
  // Go to next middleware if there is no upload:
  if (!req.file) return next();

  // Resize the uploaded image (in memory):
  sharp(req.file.buffer);
};
```

Working in memory is much more efficient than storing the file to the disk and having to write the complete path as argument. Calling the `sharp()` function like this will create an object to which we can chain multiple methods in order to do our image processing. The first one that we are going to use is `resize()`. as arguments, we can specify the width and the height:

```javascript
// MULTER SET UP:
// Build the Multer Storage:
// const multerStorage = multer.diskStorage({
//   destination: (req, file, cb) => {
//     cb(null, 'public/img/users');
//   },
//   filename: (req, file, cb) => {
//     // user-userId-timestamp.extension
//     const ext = file.mimetype.split('/')[1];
//     cb(null, `user-${req.user.id}-${Date.now()}.${ext}`);
//   },
// });
const multerStorage = multer.memoryStorage();

// Build the Multer Filter:
const multerFilter = (req, file, cb) => {
  // Test if the file type is an image:
  if (file.mimetype.startsWith('image')) {
    cb(null, true);
  } else {
    cb(new AppError('Not an image! Please upload only images', 400), false);
  }
};

// Build the Multer Upload:
const upload = multer({
  storage: multerStorage,
  fileFilter: multerFilter,
});

// Middleware for uploading photos:
exports.uploadUserPhoto = upload.single('photo');

// Middleware for resizing user photos:
exports.resizeUserPhoto = (req, res, next) => {
  // Go to next middleware if there is no upload:
  if (!req.file) return next();

  // Resize the uploaded image (in memory):
  sharp(req.file.buffer).resize(500, 500);
};
```

This will then crop the image so that it covers a square of 500x500 px. But we can change this standard behaviour if we want to. For that we can add an options object in which we can set the type of fit, position (which is "center" by default), etc.

In the next step we want to conver the omages always to JPEG format. For that we use the `toFormat()` method, passing in the type extension as a string:

```javascript
// Middleware for resizing user photos:
exports.resizeUserPhoto = (req, res, next) => {
  // Go to next middleware if there is no upload:
  if (!req.file) return next();

  // Resize the uploaded image (in memory):
  sharp(req.file.buffer).resize(500, 500).toFormat('jpeg');
};
```

We can also define the quality of this JPEG, to compress it a little bit so that it does not take so much space. For that we use the `jpeg()` method, setting an option object with the "quality" property on it. We can set 90%, for instance:

```javascript
// Middleware for resizing user photos:
exports.resizeUserPhoto = (req, res, next) => {
  // Go to next middleware if there is no upload:
  if (!req.file) return next();

  // Resize the uploaded image (in memory):
  sharp(req.file.buffer)
    .resize(500, 500)
    .toFormat('jpeg')
    .jpeg({ quality: 90 });
};
```

And finally, we want to write the processed image to a file in our disk. For that we use the `toFile()` method. This method needs the entire path to the file, including the file name. So we will have to build it using a template literal, like we previously did in the Multer Storage. We can then save it to `req.file.filename` and then use that in the template literal for the path.

We need to do it like this because right now this file name is not defined (it is not set when we decide to store the image in memory), but we wtill need it in the `updateMe()` middleware function (and previously it was defined by the Multer upload):

```javascript
// Middleware for resizing user photos:
exports.resizeUserPhoto = (req, res, next) => {
  // Go to next middleware if there is no upload:
  if (!req.file) return next();

  // Define the file name:
  req.file.filename = `user-${req.user.id}-${Date.now()}.jpeg`;

  // Resize the uploaded image (in memory):
  sharp(req.file.buffer)
    .resize(500, 500)
    .toFormat('jpeg')
    .jpeg({ quality: 90 })
    .toFile(`public/img/users/${req.file.filename}`);
};
```

All we need to do now is to call the next middleware in the stack, which will be `updateMe()`:

```javascript
// Middleware for resizing user photos:
exports.resizeUserPhoto = (req, res, next) => {
  // Go to next middleware if there is no upload:
  if (!req.file) return next();

  // Define the file name:
  req.file.filename = `user-${req.user.id}-${Date.now()}.jpeg`;

  // Resize the uploaded image (in memory):
  sharp(req.file.buffer)
    .resize(500, 500)
    .toFormat('jpeg')
    .jpeg({ quality: 90 })
    .toFile(`public/img/users/${req.file.filename}`);

  // Call the next middleware in the stack:
  next();
};
```

We need to await for the `sharp()` function, which will return a promise. We will also have to make the function asynchronous and wrap it into `catchAsync()`. This makes sense, since all the methods we are chaining take some time to be executed:

```javascript
// Middleware for resizing user photos:
exports.resizeUserPhoto = catchAsync(async (req, res, next) => {
  // Go to next middleware if there is no upload:
  if (!req.file) return next();

  // Define the file name:
  req.file.filename = `user-${req.user.id}-${Date.now()}.jpeg`;

  // Resize the uploaded image (in memory):
  await sharp(req.file.buffer)
    .resize(500, 500)
    .toFormat('jpeg')
    .jpeg({ quality: 90 })
    .toFile(`public/img/users/${req.file.filename}`);

  // Call the next middleware in the stack:
  next();
});
```

We can test this in Postman updating another user, Aarav. We have a rectangular photo for him in "dev-data", aarav.jpg (1000x1500 px). We can upload this file and compare that to the resized uploaded image. After successfully logging in wuth this user and updating his data (including the picture), we get the following response:

```json
{
  "status": "success",
  "data": {
    "user": {
      "photo": "user-5c8a21f22f8fb814b56fa18a-1756486285984.jpeg",
      "role": "lead-guide",
      "_id": "5c8a21f22f8fb814b56fa18a",
      "name": "Aarav Lynn",
      "email": "aarav@example.com",
      "__v": 0
    }
  }
}
```

If we go to the "public/img/users" folder we can check that now we have a square image (500x500 px), with the specified file name. We can see the updated user photo when logging in with the user in our web application.

Summarising:

- We created a new middleware function that is going to run right after the photo is actually updated.
- That upload is happening to a buffer, and no longer directly to the file system. We use the `memoryStorage()` method for that.
- The Multer filter is still working, so we are still limiting the upload to images.
- In the new middleware, we build and put the file name in `req.file.filename` so that we can then use in the `updateMe()` route handler and after that we do the actual image processing:
  - Resize it to a square
  - Change the format to JPEG
  - Reduce a little bit the image quality
  - Finally, store the file to disk

# Lesson 203: Adding Image Uploads to Form

Now we need to allow our users to upload their photos right from the website. We want o build a functionality that, when the user clicks on the "Choose new photo" button opens a new window where the user can select a new image to upload. Then, when he clicks on the "Save Settings" button and the form is submitted, we want to upload the photo to the backend and update the user.

The first step is to create a new input element to our Pug template which will allow the file selector to open when we click on the "Choose new photo" button.

So we need to go to the "account.pug" file. In there, we have a link with the "Choose new photo" text, but we want to change it. We need an `input` element of the type "file". On it, we can also specify what kind of files we accept, all types of images in this case (`accept='image/*`). We will give it the class name "form\_\_upload" (that we already have in our CSS). And we will also give it an id ("photo"), so that we can select in Javascript and finally the name "photo", because it is the name in our "User" document and also the name Multer is expecting.

We also need to specify a label for the upload input, with the text "Choose new photo". When we click on this label, the input element (file selector) will be activated.

```javascript
extend base

mixin navItem(link, text, icon, active)
    li(class=`${active ? 'side-nav--active' : ''}`)
          a(href=`${link}`)
            svg
              use(xlink:href=`img/icons.svg#icon-${icon}`)
            | #{text}

block content
    main.main
        .user-view
            nav.user-view__menu
                ul.side-nav
                    +navItem('#', 'Settings', 'settings', true)
                    +navItem('#', 'My bookings', 'briefcase')
                    +navItem('#', 'My reviews', 'star')
                    +navItem('#', 'Billing', 'credit-card')
                .admin-nav
                    - if(user.role === 'admin')
                        h5.admin-nav__heading Admin
                        ul.side-nav
                            +navItem('#', 'Manage tours', 'map')
                            +navItem('#', 'Manage users', 'users')
                            +navItem('#', 'Manage reviews', 'star')
                            +navItem('#', 'Manage bookings', 'briefase')

            .user-view__content
                .user-view__form-container
                    h2.heading-secondary.ma-bt-md Your account settings
                    //- WITHOUT API:
                    //- form.form.form-user-data(action='/submit-user-data' method='POST')

                    //- WITH API:
                    form.form.form-user-data
                        .form__group
                            label.form__label(for='name') Name
                            input#name.form__input(type='text', value=`${user.name}`, required, name='name')
                        .form__group.ma-bt-md
                            label.form__label(for='email') Email address
                            input#email.form__input(type='email', value=`${user.email}`, required, name='email')
                        .form__group.form__photo-upload
                            img.form__user-photo(src=`/img/users/${user.photo}`, alt='User photo')
                            input.form__upload(type='file', accept='image/*', id='photo', name='photo')
                            label(for='photo') Choose new photo
                        .form__group.right
                            button.btn.btn--small.btn--green Save settings
                .line &nbsp;
                .user-view__form-container
                    h2.heading-secondary.ma-bt-md Password change
                    form.form.form-user-settings
                        .form__group
                            label.form__label(for='password-current') Current password
                            input#password-current.form__input(type='password', placeholder='••••••••', required, minlength='8')
                        .form__group
                            label.form__label(for='password') New password
                            input#password.form__input(type='password', placeholder='••••••••', required, minlength='8')
                        .form__group.ma-bt-lg
                            label.form__label(for='password-confirm') Confirm password
                            input#password-confirm.form__input(type='password', placeholder='••••••••', required, minlength='8')
                        .form__group.right
                            button.btn.btn--small.btn--green.btn--save-password Save password
```

now we have two ways of sending the photo to our backend:

**Without the API**, as we did initially, where we define the action we want to take and the method. With that the data is sent directly to the server. If we want to send a file using this option we will need to specify another option which is the `enctype` and we need to set it to "multipart/form-data":

```pug
form.form.form-user-data(action='/submit-user-data' method='POST' enctype='multipart/form-data')
```

If we do not specify this, the form will ignore the file and will not send it.

> [!NOTE]  
> We will need the Multer middleware to handle multipart data. In fact, the name "Multer" comes from "multipart data".

**With the API**. We are currently using the API for sending the form data, so we will continue with this way. With the API, we do not need to specify the `enctype` property, but we will do it programmatically. For that, we will build an API call like the ones we have been doing previously in Postman.

For that, we need to work on the "index.js" file. We send the form data to the server in the event listener for the user data form submission:

```javascript
// LISTEN TO USER DATA FORM SUBMISSION:
if (userDataForm) {
  userDataForm.addEventListener('submit', (e) => {
    // Prevent form default behaviour:
    e.preventDefault();

    // Get the email and email from the form:
    const name = document.getElementById('name').value;
    const email = document.getElementById('email').value;

    // Call the "updateUserData" function:
    updateSettings({ name, email }, 'data');
  });
}
```

In there, we are selecting the updated data from the form and then calling the `updateSettings()` function, which makes the API call itself.

Here is where we need to programmatically re-create the multipart form data. For that, we need to add `new FormData()` and store that into a variable ("form"):

```javascript
// LISTEN TO USER DATA FORM SUBMISSION:
if (userDataForm) {
  userDataForm.addEventListener('submit', (e) => {
    // Prevent form default behaviour:
    e.preventDefault();

    // Multipart form data:
    const form = new FormData();

    // Get the email and email from the form:
    const name = document.getElementById('name').value;
    const email = document.getElementById('email').value;

    // Call the "updateUserData" function:
    updateSettings({ name, email }, 'data');
  });
}
```

Then, on that "form" we need to append new data, one `append` for each of the data that we want to send:

```javascript
// LISTEN TO USER DATA FORM SUBMISSION:
if (userDataForm) {
  userDataForm.addEventListener('submit', (e) => {
    // Prevent form default behaviour:
    e.preventDefault();

    // Get the name, email and photo from multipart form data:
    const form = new FormData();
    form.append('name', document.getElementById('name').value);
    form.append('email', document.getElementById('email').value);

    // Call the "updateUserData" function:
    updateSettings({ name, email }, 'data');
  });
}
```

Then in the call to `updateSettings()` we can just pass in the `form`:

```javascript
// LISTEN TO USER DATA FORM SUBMISSION:
if (userDataForm) {
  userDataForm.addEventListener('submit', (e) => {
    // Prevent form default behaviour:
    e.preventDefault();

    // Get the name, email and photo from multipart form data:
    const form = new FormData();
    form.append('name', document.getElementById('name').value);
    form.append('email', document.getElementById('email').value);

    // Call the "updateUserData" function:
    updateSettings(form, 'data');
  });
}
```

Our API call using "Axios" will recognise this `form` as an object just the same as it did before. We do not have to change anything in the `updateSettings()` function.

For the photo we will need to create another `append` with the name "photo". Then we select the element using `getElementById('photo'), but this time we do not use `value`on it but`files`instead.`files` in an array and, since there is only one element on it, we need to select the first element.

We can also log this `form` to the console so we can take a look at it:

```javascript
// LISTEN TO USER DATA FORM SUBMISSION:
if (userDataForm) {
  userDataForm.addEventListener('submit', (e) => {
    // Prevent form default behaviour:
    e.preventDefault();

    // Get the name, email and photo from multipart form data:
    const form = new FormData();
    form.append('name', document.getElementById('name').value);
    form.append('email', document.getElementById('email').value);
    form.append('photo', document.getElementById('photo').files[0]);
    console.log(form);

    // Call the "updateUserData" function:
    updateSettings(form, 'data');
  });
}
```

With this we have all we need: we do not have to change anything on the `updateSettings()` JS function, and the `updateMe()` Express middleware is already working and ready to accept and process images.

We can test this putting back the original image for Aarav (user-11.jpg). The changes are not reflected immediately but after we reload the page. The photo is successfully updated, and we can see the `form` object logged to the console.

# Lesson 204: Uploading Multiple Images: Tours

Now we are going to implement the functionality for uploading tour pictures. This will involve uploading multiple pictures at the same time.

We can go to our "Tour" model to see what type of images we need there:

```javascript
  ...
    imageCover: {
      type: String,
      required: [true, 'A tour must have a cover image'],
    },
    images: [String],
    createdAt: {
      type: Date,
      default: Date.now(),
      select: false,
    },
  ...
```

We have the tour cover for one hand, which is a single image, and then the tour images, which is an array of images. Those are the 3 images displayed in the tour details page.

We are going to upload and process these images in a very similar way than the user photo. So we can copy the Multer configuration from the "Users" controller into the "Tours" controller.

But first we need to import "Multer" and "Sharp" into the "Tours" controller:

```javascript
const multer = require('multer');
const sharp = require('sharp');
const Tour = require('../models/tourModel');
const catchAsync = require('../utils/catchAsync');
const AppError = require('../utils/appError');
const factory = require('./handlerFactory');
```

Then we can proceed with the Multer configuration. Such as before we will store the images in memory and also we will only allow images to pass our filter. We also have to build the "upload" as before:

```javascript
// MULTER SET UP:
// Build the Multer Storage:
const multerStorage = multer.memoryStorage();

// Build the Multer Filter:
const multerFilter = (req, file, cb) => {
  // Test if the file type is an image:
  if (file.mimetype.startsWith('image')) {
    cb(null, true);
  } else {
    cb(new AppError('Not an image! Please upload only images', 400), false);
  }
};

// Build the Multer Upload:
const upload = multer({
  storage: multerStorage,
  fileFilter: multerFilter,
});
```

Now we need to build the middleware for uploading the images, out of the "upload". For that, we will use the
`fields()` method on`upload`, instead of `single()`. This is because we do not have a single form field from whech we want to upload images, but 2: one for one single file and a second one with an array of images. We can pass in an array, in which each one of the elements is an object containung the field name (`name`) and the maximum number of files allowed (`maxCount`):

```javascript
// MULTER SET UP:
// Build the Multer Storage:
const multerStorage = multer.memoryStorage();

// Build the Multer Filter:
const multerFilter = (req, file, cb) => {
  // Test if the file type is an image:
  if (file.mimetype.startsWith('image')) {
    cb(null, true);
  } else {
    cb(new AppError('Not an image! Please upload only images', 400), false);
  }
};

// Build the Multer Upload:
const upload = multer({
  storage: multerStorage,
  fileFilter: multerFilter,
});

// Middleware for uploading tour photos:
exports.uploadTourImages = upload.fields([
  { name: 'imageCover', maxCount: 1 },
  { name: 'images', maxCount: 3 },
]);
```

In case of having only one field accepting multiple images of files, we could have done it using the `array()` method, passing in the name of the field and the maximum number of files:

```javascript
exports.uploadTourImages = upload.array('images', 3);
```

So we have three different methods for the following use cases:

- When there is one single field allowing one single file, we use `upload.single()`, passing in the field name.
- When there is one single file which allow us to upload multiple files we use `upload.array()`, passing in the filed name and the maximum number of files allowed.
- When there are more than one field allowing one or multiple files each, we sue `upload.fields()`, passing in an array of objects, each of them including the field name and the maximum number of files permitted.

We can replicate this kind of query in Postman. For that we need to create a new tour first. We can do that directly in Compass, duplicating one of the ones we already have. We will create "The Mountain Biker" tour, duplicating "The Sea Explorer", and getting rid of the `imageCover` and also the `images` array. WE will also delete the `updatedAt` and change the `slug` property.

> [!NOTE]  
> We need to create the tour this way so that we keep the locations, summary and description and it is correctly rendered in the tour details page.

Once the tour is created, we can grab its ID and update it in Postman. We need to log in as an admin first, and then we can use the `PATCH` `api/v1/tours` route, adding the tour ID.

We need to change from "raw" to "form-data" in the "body" section, and add all the form data manually, selecting the images from their source location. We need to set one field for "imageCover" and three for "images", containing one image each. We can also change another field,forexample the "price".

We cannot send the request yet, because we have not implemented any logic to handle it at this point (we are just loading the images to memory).

We can create our next middleware in the Tours controller ("tourController.js"), which will be in charge of processing the images, `resizeTourImages()`. For the moment, we will just log the images we want to upload. In the case of multiple images, they will be in `req.files` instead of `req.file`. We will also need to call the next middleware so that we can close the request-response cycle:

```javascript
// Middleware for processing the Tour images:
exports.resizeTourImages = (req, res, next) => {
  // Log the images to upload to the console:
  console.log(req.files);

  // Call the next middleware:
  next();
};
```

> [!NOTE]  
> `upload.single()` will produce `req.file`, while `upload.array() and `upload.fields()`will produce`req.files`.

Now, all we need to do in order to test the request is to add this two middlewares to the Tour routes handler (we will only allow users to upload images on the tour update, in order to keep it simple):

```javascript
router
  .route('/:id')
  .get(tourController.getTour)
  .patch(
    authController.protect,
    authController.restrictTo('admin', 'lead-guide'),
    tourController.uploadTourImages,
    tourController.resizeTourImages,
    tourController.updateTour
  )
  .delete(
    authController.protect,
    authController.restrictTo('admin', 'lead-guide'),
    tourController.deleteTour
  );
```

If we now send the request in Postman, it will not actually update anything (but the price), but we will be able to see the `req.files` object logged to the console:

```shell
[Object: null prototype] {
  imageCover: [
    {
      fieldname: 'imageCover',
      originalname: 'new-tour-1.jpg',
      encoding: '7bit',
      mimetype: 'image/jpeg',
      buffer: <Buffer ff d8 ff e0 00 10 4a 46 49 46 00 01 01 00 00 48 00 48 00 00 ff e1 00 8c 45 78 69 66 00 00 4d 4d 00 2a 00 00 00 08 00 05 01 12 00 03 00 00 00 01 00 01 ... 1857218 more bytes>,
      size: 1857268
    }
  ],
  images: [
    {
      fieldname: 'images',
      originalname: 'new-tour-2.jpg',
      encoding: '7bit',
      mimetype: 'image/jpeg',
      buffer: <Buffer ff d8 ff e0 00 10 4a 46 49 46 00 01 01 00 00 48 00 48 00 00 ff e1 00 8c 45 78 69 66 00 00 4d 4d 00 2a 00 00 00 08 00 05 01 12 00 03 00 00 00 01 00 01 ... 2321585 more bytes>,
      size: 2321635
    },
    {
      fieldname: 'images',
      originalname: 'new-tour-3.jpg',
      encoding: '7bit',
      mimetype: 'image/jpeg',
      buffer: <Buffer ff d8 ff e0 00 10 4a 46 49 46 00 01 01 00 00 48 00 48 00 00 ff e1 00 8c 45 78 69 66 00 00 4d 4d 00 2a 00 00 00 08 00 05 01 12 00 03 00 00 00 01 00 01 ... 884177 more bytes>,
      size: 884227
    },
    {
      fieldname: 'images',
      originalname: 'new-tour-4.jpg',
      encoding: '7bit',
      mimetype: 'image/jpeg',
      buffer: <Buffer ff d8 ff e0 00 10 4a 46 49 46 00 01 01 00 00 48 00 48 00 00 ff e1 00 8c 45 78 69 66 00 00 4d 4d 00 2a 00 00 00 08 00 05 01 12 00 03 00 00 00 01 00 01 ... 2927337 more bytes>,
      size: 2927387
    }
  ]
}
Query took 104 miliseconds
PATCH /api/v1/tours/68bc8097ccdff09f6a60a2ec 200 5249.062 ms - 2085
```

We get an array of objects for every field ("imageCover", "images"), each one of them including the following properties: "fieldname", "originalname", "encoding", "mimetype", "buffer" (which is a representation of the image in memory) and "size".

Even the "imageCover", which is a single file, is an array. We need to take this into account in order to get the image and data from it.

As a result, we now have everything connected and we just need to implement the logic in `resizeTourImages()`, where the images will be processed and saved to disk.

# Lesson 205: Processing Multiple Images

We will use `sharp()` the same way we did for users in our `resizeTourImages()` function:

```javascript
// Middleware for processing the Tour images:
exports.resizeTourImages = catchAsync(async (req, res, next) => {
  // Log the images to upload to the console:
  console.log(req.files);

  // Resize the uploaded image (in memory):
  await sharp(req.file.buffer)
    .resize(500, 500)
    .toFormat('jpeg')
    .jpeg({ quality: 90 })
    .toFile(`public/img/users/${req.file.filename}`);

  // Call the next middleware:
  next();
});
```

Just as before, in case there are no images, then we want to move to the `next()` middleware. In this case we want to go one step further, requiring there are both the image cover and the tour images:

```javascript
// Middleware for processing the Tour images:
exports.resizeTourImages = catchAsync(async (req, res, next) => {
  // Log the images to upload to the console:
  console.log(req.files);

  // Go to next middleware if there is no upload:
  if (!req.files.imageCover || !req.files.images) return next();

  // Resize the uploaded image (in memory):
  await sharp(req.file.buffer)
    .resize(500, 500)
    .toFormat('jpeg')
    .jpeg({ quality: 90 })
    .toFile(`public/img/users/${req.file.filename}`);

  // Call the next middleware:
  next();
});
```

Then, our first step will be to process the **cover image** and then we will process the tour images.

The cover image comes inside an array (contaning just one element), so we will have to select the first element on `req.files.imageCover`, and then add `.buffer` in order to keep it in memory.

The first step will be to resize it to 2/3 ratio: (2000, 1333). Then we will format it as "JPEG" at 90% quality and then save it to disk (to the "public/img/tours" folder).

Before saving it to disk, we will need to define the file name separately, defining a unique file name made of the prefix "tour", followed by the tour ID (available on `req.params.id`), then the timestamp and last the suffix "cover":

```javascript
// Middleware for processing the Tour images:
exports.resizeTourImages = catchAsync(async (req, res, next) => {
  // Log the images to upload to the console:
  console.log(req.files);

  // Go to next middleware if there is no upload:
  if (!req.files.imageCover || !req.files.images) return next();

  // Process the cover image (in memory + save to disk):
  const imageCoverFilename = `tour-${req.params.id}-${Date.now()}-cover.jpeg`;

  await sharp(req.files.imageCover[0].buffer)
    .resize(2000, 1333)
    .toFormat('jpeg')
    .jpeg({ quality: 90 })
    .toFile(`public/img/tours/${imageCoverFilename}`);

  // Process the tour images (in memory + save to disk):

  // Call the next middleware:
  next();
});
```

As one last step, we need to make it possible that our `updateTour()` handler picks up this `coverImageFilename` to update it in the current tour document.

For that we are using the `factory.updateOne(Tour)` function that will take everything that is in the body into the new document. So we need to put our `coverImageFilename` into the body:

```javascript
// Middleware for processing the Tour images:
exports.resizeTourImages = catchAsync(async (req, res, next) => {
  // Log the images to upload to the console:
  console.log(req.files);

  // Go to next middleware if there is no upload:
  if (!req.files.imageCover || !req.files.images) return next();

  // 1. Cover image
  // Define the filename for the uploaded image cover:
  const imageCoverFilename = `tour-${req.params.id}-${Date.now()}-cover.jpeg`;

  // Process the cover image (in memory + save to disk):
  await sharp(req.files.imageCover[0].buffer)
    .resize(2000, 1333)
    .toFormat('jpeg')
    .jpeg({ quality: 90 })
    .toFile(`public/img/tours/${imageCoverFilename}`);

  // Add the cover image file name to 'req.body'. so that the tour document is updated:
  req.body.imageCover = imageCoverFilename;

  // 2. Tour images
  // Process the tour images (in memory + save to disk):

  // Call the next middleware:
  next();
});
```

This way, the cover image will be updated when we use `updateTour()` after uploading and processing the images.

We can refactor this code a bit, avoiding the need for the `imageCoverFilename` variable. We can simply add the file name definition directly to `req.body.imageCover` and use it as the argument for the `toFile()` method:

```javascript
// Middleware for processing the Tour images:
exports.resizeTourImages = catchAsync(async (req, res, next) => {
  // Log the images to upload to the console:
  console.log(req.files);

  // Go to next middleware if there is no upload:
  if (!req.files.imageCover || !req.files.images) return next();

  // 1. Cover Image
  // Define the file name for the uploaded image cover and assign it to 'req.body.imageCover' so that the tour document is updated later on:
  req.body.imageCover = `tour-${req.params.id}-${Date.now()}-cover.jpeg`;

  // Process the cover image (in memory + save to disk):
  await sharp(req.files.imageCover[0].buffer)
    .resize(2000, 1333)
    .toFormat('jpeg')
    .jpeg({ quality: 90 })
    .toFile(`public/img/tours/${req.body.imageCover}`);

  // 2. Tour images
  // Process the tour images (in memory + save to disk):

  // Call the next middleware:
  next();
});
```

We can test this with what we have up until this point: if we now make the request in Postman, the cover image should be saved into the folder and added to the tour document. In fact, the new image is added to the "public/img/tours" folder, with the expected name, and it has also been added to the tour document. The cover image is also visible in the tour card and the tour details page.

Now we need to process the other tour images. They are also in an array ("images"). So we will need to use a `forEach()` loop in order to process all of them in one iteration, and then a callback function which has access to the current file.

In there, we do need to create a file name first. The file name will be built in a very similar way than the cover image, but replacing the "cover" suffix by "1", "2" and "3". So in the callback function we will need access to the current index:

```javascript
// Middleware for processing the Tour images:
exports.resizeTourImages = catchAsync(async (req, res, next) => {
  // Log the images to upload to the console:
  // console.log(req.files);

  // 0. Go to next middleware if there is no upload:
  if (!req.files.imageCover || !req.files.images) return next();

  // 1. Cover Image
  // Define the file name for the uploaded image cover and assign it to 'req.body.imageCover' so that the tour document is updated later on:
  req.body.imageCover = `tour-${req.params.id}-${Date.now()}-cover.jpeg`;

  // Process the cover image (in memory + save to disk):
  await sharp(req.files.imageCover[0].buffer)
    .resize(2000, 1333)
    .toFormat('jpeg')
    .jpeg({ quality: 90 })
    .toFile(`public/img/tours/${req.body.imageCover}`);

  // 2. Tour images
  // Process the tour images (in memory + save to disk):
  req.files.images.forEach((file, i) => {
    // Build the file name:
    const filename = `tour-${req.params.id}-${Date.now()}-${i + 1}.jpeg`;
  });

  // Call the next middleware:
  next();
});
```

Next up comes the processing step itself, which will be very similar to the previous one (we will first need to mark the callback function as asynchronous), just adding the `filename`:

```javascript
// Middleware for processing the Tour images:
exports.resizeTourImages = catchAsync(async (req, res, next) => {
  // Log the images to upload to the console:
  // console.log(req.files);

  // 0. Go to next middleware if there is no upload:
  if (!req.files.imageCover || !req.files.images) return next();

  // 1. Cover Image
  // Define the file name for the uploaded image cover and assign it to 'req.body.imageCover' so that the tour document is updated later on:
  req.body.imageCover = `tour-${req.params.id}-${Date.now()}-cover.jpeg`;

  // Process the cover image (in memory + save to disk):
  await sharp(req.files.imageCover[0].buffer)
    .resize(2000, 1333)
    .toFormat('jpeg')
    .jpeg({ quality: 90 })
    .toFile(`public/img/tours/${req.body.imageCover}`);

  // 2. Tour images
  // Process the tour images (in memory + save to disk):
  req.files.images.forEach(async (file, i) => {
    // Build the file name:
    const filename = `tour-${req.params.id}-${Date.now()}-${i + 1}.jpeg`;

    // Process the file:
    await sharp(file.buffer)
      .resize(2000, 1333)
      .toFormat('jpeg')
      .jpeg({ quality: 90 })
      .toFile(`public/img/tours/${filename}`);
  });

  // Call the next middleware:
  next();
});
```

We need the `filename` because we now need to push it into the "images" array (following the same logic as for the image cover, but applied to an array instead a single file).

First we need to create that array as an empty array, and push the current file name it in every iteration of the loop:

```javascript
// Middleware for processing the Tour images:
exports.resizeTourImages = catchAsync(async (req, res, next) => {
  // Log the images to upload to the console:
  // console.log(req.files);

  // 0. Go to next middleware if there is no upload:
  if (!req.files.imageCover || !req.files.images) return next();

  // 1. Cover Image
  // Define the file name for the uploaded image cover and assign it to 'req.body.imageCover' so that the tour document is updated later on:
  req.body.imageCover = `tour-${req.params.id}-${Date.now()}-cover.jpeg`;

  // Process the cover image (in memory + save to disk):
  await sharp(req.files.imageCover[0].buffer)
    .resize(2000, 1333)
    .toFormat('jpeg')
    .jpeg({ quality: 90 })
    .toFile(`public/img/tours/${req.body.imageCover}`);

  // 2. Tour images
  // Process the tour images (in memory + save to disk):
  // Create the "images" array:
  req.body.images = [];

  // Loop over the images in "req.files.images":
  req.files.images.forEach(async (file, i) => {
    // Build the file name:
    const filename = `tour-${req.params.id}-${Date.now()}-${i + 1}.jpeg`;

    // Process the file:
    await sharp(file.buffer)
      .resize(2000, 1333)
      .toFormat('jpeg')
      .jpeg({ quality: 90 })
      .toFile(`public/img/tours/${filename}`);

    // Push the file name to the "images" array in the document:
    req.body.images.push(filename);
  });

  // Call the next middleware:
  next();
});
```

There is still one small problem: we are not using "async/await" correctly. This is because the "async" is just inside the callback function for each iteration in the `forEach()` loop, and that does not effectively stop the code for moving to `next()` and thus calling the next middleware.

The solution to this is to use `map()` instead of `forEach()`. This will allow us to save an array of all the promises produced by the async code in each iteration. If we have an array, we can use `Promise.all()` to await all of them. With that, we will wait until all the image processing is done and only then move on to `next()`:

```javascript
// Middleware for processing the Tour images:
exports.resizeTourImages = catchAsync(async (req, res, next) => {
  // Log the images to upload to the console:
  // console.log(req.files);

  // 0. Go to next middleware if there is no upload:
  if (!req.files.imageCover || !req.files.images) return next();

  // 1. Cover Image
  // Define the file name for the uploaded image cover and assign it to 'req.body.imageCover' so that the tour document is updated later on:
  req.body.imageCover = `tour-${req.params.id}-${Date.now()}-cover.jpeg`;

  // Process the cover image (in memory + save to disk):
  await sharp(file.buffer)
    .resize(2000, 1333)
    .toFormat('jpeg')
    .jpeg({ quality: 90 })
    .toFile(`public/img/tours/${req.body.imageCover}`);

  // 2. Tour images
  // Process the tour images (in memory + save to disk):
  // Create the "images" array:
  req.body.images = [];

  // Loop over the images in "req.files.images":
  await Promise.all(
    req.files.images.map(async (file, i) => {
      // Build the file name:
      const filename = `tour-${req.params.id}-${Date.now()}-${i + 1}.jpeg`;

      // Process the file:
      await sharp(file.buffer)
        .resize(2000, 1333)
        .toFormat('jpeg')
        .jpeg({ quality: 90 })
        .toFile(`public/img/tours/${filename}`);

      // Push the file name to the "images" array in the document:
      req.body.images.push(filename);
    })
  );

  // Call the next middleware:
  next();
});
```

With this we can finally make the request in Postman. After sending the request, All files are available in the "images" array in the tour collection, in the "public/img/tours" folder, and visible in the tour details page.

In summary:

- We created a **Multer upload** using `memoryStorage()`.
- We added a **filter** only for images.
- We created the `uploadTourImages()` middleware by using `upload.fields()` which takes in one image cover and three images. Then it will put the image names in the request as:
  - `req.files.imageCover`
  - `req.files.images`
- We created the `resizeTourImages()` middleware to process first the cover image and then the three tour images. It is important to note here who we put the file names in `req.body`. We do that so that in the next middeware, which is the route handler, the document gets the new data when it is updated. For the tour images, we need to loop over the `req.files.images` array. We do so using `map()` because we need to store the promises we get after applying the asyncronous image processing logic, so that we can await all of them using `Promise.all()`. Just after that we will move to the `updateTour()` middleware.

# Lesson 206: Building a Complex Email Handler

We have already sent emails in this project, for the passwrod reset. But now we are going to improve email sending, by creating email templates with Pug and send real emails using the "Sendgrid" service.

The first step is to build a more robust email handler than the one we already have, which is in the "utils/email.js" file:

```javascript
const nodemailer = require('nodemailer');

const sendEmail = async (options) => {
  // 1. Create a transporter
  const transporter = nodemailer.createTransport({
    host: process.env.EMAIL_HOST,
    port: process.env.EMAIL_PORT,
    auth: {
      user: process.env.EMAIL_USERNAME,
      pass: process.env.EMAIL_PASSWORD,
    },
  });

  // 2. Define email options
  const mailOptions = {
    from: 'Curro Padilla <hola@sevilla.hockey>',
    to: options.email,
    subject: options.subject,
    text: options.message,
  };

  // 3. Send the email
  await transporter.sendMail(mailOptions);
};

module.exports = sendEmail;
```
