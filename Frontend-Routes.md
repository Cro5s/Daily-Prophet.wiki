## Frontend Routes and Components

Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * `Main Component`
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.
* `/` (Signed Out)
  * `Splash`
* `/feed` (Logged In)
  * `StoryIndex`
    * `StoryIndexItem`
* `/login` (Login Form)
  * `SessionForm`
* `signup` (Sign Up Form)

