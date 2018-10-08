# Frontend Routes

Components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
    * `Topbar`
    * Main Component

The following routes, defined in `App`, will render components below `Topbar` and to the right of `NavBar`

* `/`
  * `Splash`


* `/signup`
  * `SessionForm`


* `/login`
  * `SessionForm`


* `/home/:teamId`
  * `ProjectIndex`
    * `ProjectIndexItem`
  * `ProjectForm`


* `/:projectId/:layout`
  * `TaskIndex`
    * `TaskIndexItem`
  * `TaskForm`


* `/:projectId/:taskId`
  * `TaskShow`
  * `TaskForm`


* `/dashboard/:teamId`
  * `ProfileComponent`
  * `ProjectIndex`
    * `ProjectIndexItem`
  * `TaskIndex`
    * `TaskIndexItem`