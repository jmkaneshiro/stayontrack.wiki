# Frontend Routes

Before logging in, the user has access to the folowing routes:
+ `Root`
    + `App`
        + `SignUp`
        + `SignIn`

Once user is logged in, they have access to the following protected routes:
+ `Dashboard`
+ `CreateProject`
+ `MyProjects`
    + `ProjectNavBar`
        + `ProfileDropdown`
    + `Projects`

The following routes, defined in `Projects`, will render the core application features including `Stories`.
+ `/projects/:projectId`
    + `LeftNavBar`
    + `CurrentIteration`
        + `StoriesIndex`
            + `StoriesIndexItem`
        + `projects/:project_id/stories/new`
            + `StoryForm`
        + `projects/:project_id/stories/:id`
            + `StoryShow`
        + `projects/:project_id/stories/:id/edit`
            + `StoryForm`

**Note:** Backlog and Icebox components should have identical structure as CurrentIteration.
