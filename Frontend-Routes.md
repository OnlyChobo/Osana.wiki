## Frontend Routes

* `Root`
  * `App`
    * `SideNavBar`
    * `TopNavBar`
    * (main component goes here)

* `/`
  * main
* `/login`
  * signInForm
* `/signup`
  * signUpForm
* `/team/:teamId`
  * home
* `/team/:teamId/project/:projectId`
  * SectionIndex
    * SectionIndexItem
    * TaskIndex
      * TaskIndexItem
* `/team/:teamId/tasksCreated`
  * SectionIndex
    * SectionIndexItem
    * TaskIndex
      * TaskIndexItem
* `/team/:teamId/myTasks`
  * SectionIndex
    * SectionIndexItem
    * TaskIndex
      * TaskIndexItem
* `/team/:teamId/tasksAssigned`
  * SectionIndex
    * SectionIndexItem
    * TaskIndex
      * TaskIndexItem
* `/team/:teamId/tasksCompleted`
  * SectionIndex
    * SectionIndexItem
    * TaskIndex
      * TaskIndexItem