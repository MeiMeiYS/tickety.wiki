# User Stories

## Users

* C: As a new user, I'd like to be able to sign up for an account so that I can start managing my project kanban board.
* R: As a current user, I want to be able to see my user info at navbar after I clicked on my user avatar and also at user settings page.
* U: As a current user, I want to be able to update my account information at user settings page.

#### Acceptance Criteria
- [ ] Login and sign up buttons appears at top navbar at splash page when user is not logged in.
- [ ] If the registration information is invalid during sign up stage, the unregistered user is alerted of the errors in their input(s).
- [ ] If the registration information is valid, a new user is created and the user is logged in.
- [ ] Once successfully registered and logged in, the user is redirected to their dashboard page width a side navbar showing links to user account settings, create new project, or view current projects.

## Projects
As a current user, logged-in user...

C: I want to be able to create a project so that I can create kanban board for that project.
R: I want for myself to be able to see relevant projects.
U: I want to be able to update the details of a project.
D: I want to be able to delete a project if we're done with it or it's no longer needed.

#### Acceptance Criteria
- [ ] Logged in user at side navbar can view all their current projects.
- [ ] Logged in user at side navbar can see a button for creating a new project.
- [ ] Logged in user can click on project name on their navbar, they will be navigate to project page to view more detail about this project.
- [ ] On project page, logged in user/project owner will see an edit button that will show edit form for editing this current project.
- [ ] Logged in user/project owner will see a delete project button inside project edit form.

## Kanban boards
As a current user, logged-in user...

C: I want to be able to create a kanban board within a project that I own, so that I can start managing tasks.
R: I want for myself to be able to see all kanban boards within a project at project page.
U: I want to be able to update the details of a kanban board.
D: I want to be able to delete a kanban board if we're done with it or it's no longer needed.

#### Acceptance Criteria
- [ ] Project owner can see all listed kanban board (if there are any) in project page.
- [ ] Project owner can see a create kanban board button at project page. Once clicked, it will generate a form to create new kanban board.
- [ ] Project owner can see an edit button at project page next to each listed kanban board. once clicked, it will generate a form to edit that kanban board.
- [ ] Project owner can see a delete button at project page next to each listed kanban board. once clicked, it will confirm if you would like to delete this kanban board.

## Columns and tasks
As a current user, logged-in user...

C: I want to be able to create columns and tasks in my kanban board.
R: I want for myself to be able to see all columns and tasks in the kanban board.
U: I want to be able to update column names and task content.
D: I want to be able to delete any single task, or delete the whole column along with all the tasks in it.

#### Acceptance Criteria
- [ ] Project owner can click on kanban board link in project page and be direct to kanban board page.
- [ ] In kanban board page, by default there will be 3 columns. The very left column will have an example task card with greeting text.
- [ ] In kanban board page, project owner can create columns by clicking the empty column at the very right.
- [ ] In kanban board page, project owner can edit or delete columns by clicking the 3 dot button on the very top of the column.
- [ ] In kanban board page, project owner can create task by clicking the add new task button on the very top each column.
- [ ] In kanban board page, project owner can edit or delete task by clicking the 3 dot button on the top right of each task card.