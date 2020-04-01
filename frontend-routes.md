# Frontend Routes

Components organized as follows:
+ `Root`
    + `App`
        + `TopNavBar`
            + `ProfileDropdown`
            + `Stories`
            + `Analytics`
            + `Members`
            + `Integrations`

The following routes, defined in `App`, will render main components inside the `Stories` component.

+ `/`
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
