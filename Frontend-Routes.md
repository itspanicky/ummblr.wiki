## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + `App`
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Homepage`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/dashboard`
  + `PostIndexContainer`
    + `PostIndex`
      + `PostIndexItem`
+ `/posts/:post:Id`
  + `PostShow`
+ `/posts/:postId/edit`
  + `EditPostFormContainer`
    + `PostForm`
+ `/reblog/:postId`
  + `ReblogPostFormContainer`
    + `PostForm`
+ `/users/:userId`
  + `Profile`
    + `PostIndex`
      + `PostIndexItem`