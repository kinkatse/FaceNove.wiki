* `Root`
  * `App`
    * `NavBar`
    * `Main Component`
    * `Modal`
The following routes which are defined in App will render components in the NavBar.
* `/` - home page
  * `Splash`
  * `LoginForm` - Email / Password
  * `SignupForm` - Create Account

* `/feed` - After log in, user will see this page which displays newsfeed of posts, comments and any other information
  * `PostForm`
  * `PostIndex`
    * `PostItem`
      * `CommentIndex`
        * `CommentItem`

* `/users/:userId` - This will display the information of users's posts, comments, friends, photos, and all relevant information
  * `ProfileHeader`
    * `CoverPicture`
    * `ProfilePicture`
  * `ProfileBio`
    * `ProfileInfo`
    * `Photos` (Bonus)
    * `Friends`
  * `PostForm`
  * `PostIndex`
    * `PostItem`
      * `CommentIndex`
        * `CommentItem`