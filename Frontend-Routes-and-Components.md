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
* `/` (Login Modal Form)
  * `SessionForm`
* `/` (Sign Up Modal Form)
  * `SessionForm`
* `/users/:userId` (User Profile Page with authored stories, and a tab for clapped stories)
  * `ProfileComponent`
* `/stories/new` (Create Story Page)
  * `StoryForm`
* `/stories/:storyId` (Story Show Page with responses, claps, response form, and claps button)
  * `StoryShow`
  * `ResponseForm`
  * `Claps`
* `/stories/:storyId/edit` (Story Edit Page)
  * `StoryForm`
