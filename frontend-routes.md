## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/dashboard`
  + `PostIndex`
    + `PostIndexItem`
+ `/users/:userId`
  + `Profile`
    + `PostIndex`
      + `PostIndexItem`
+ `/posts/:post:Id`
  + `PostShow`
+ `/posts/:postId/edit`
  + `PostForm`