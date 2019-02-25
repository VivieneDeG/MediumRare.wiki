## Frontend Routes

### Component Organization
+ `Root`
  + `App`
    + `NavBar`
    + `MainComponent`
    + `Footer`

### Main Component
+ `/` - Home page/Feed
  + `PostIndex`
    + `PostIndexItem`
+ `/login` - Log in form
  + `SessionForm`
+ `/signup` - Sign up form
  + `SessionForm`
+ `/users/:userId` - User profile page
  + `ProfileComponent`
+ `/posts/new` - Create post page
  + `PostForm`
+ `/posts/:postId` - Post show page with comments and comment form
  + `PostShow`
  + `CommentForm`
+ `/posts/:postId/edit` - Edit post page
  + `PostForm`