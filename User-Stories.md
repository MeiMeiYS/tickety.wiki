# User Stories

## Users

* C: As a new user, I'd like to be able to sign up for an account so that I can start managing my project kanban board.
* R: As a current user, I want to be able to see all my projects and other members that are invited to each project boards.
* U: As a current user, I want to be able to update my account information.
* D: As a current user and project owner, I want to be able to remove member from my project board.

#### Acceptance Criteria
- [ ] A login form appears at splash page when user is not logged in.
- [ ] A sign up link display below the login form direct user to sign up page. 
- [ ] A login link display below the sign up form direct user to login page. 
- [ ] If the registration information is invalid, the unregistered user is alerted of the errors in their input(s).
- [ ] If the registration information is valid, a new user is created and the user is logged in.
- [ ] Once successfully registered and logged in, the user is redirected to their splash page (dashboard page) and links to manage user profile, create new project, or view current projects.

## Projects
As a current user, logged-in user...

C: I want to be able to create a project so that I can invite members and create kanban board for that project.
R: I want for myself and other members to be able to see relevant projects.
U: I want to be able to update the details of a project.
D: I want to be able to delete a project if we're done with it or it's no longer needed.

#### Acceptance Criteria
- [ ] Logged in user at splash page (dashboard page) can view all their current projects.
- [ ] Logged in user at splash page (dashboard page) can see a button for creating a new project.
- [ ] Logged in user can click on project on their dashboard, they will be navigate to project page to view more detail about this project.
- [ ] On project page, logged in user/project owner will see an edit button that will take user to project edit form.
- [ ] Logged in user/project owner will see a delete project button inside project edit form.

## Kanban boards
As a current user, logged-in user...

C: I want to be able to create a kanban board within a project that I belongs to, so that I can start managing tasks.
R: I want for myself and other members to be able to see all kanban boards within a project.
U: I want to be able to update the details of a kanban board.
D: I want to be able to delete a kanban board if we're done with it or it's no longer needed.

#### Acceptance Criteria
- [ ] Project owner and members can see all listed kanban board (if there are any) in project page.
- [ ] Project owner and members can see a create kanban board button at project page. Once clicked, it will generate a form to create new kanban board.
- [ ] Project owner and members can see an edit button at project page next to each listed kanban board. once clicked, it will generate a form to edit that kanban board.
- [ ] In edit kanban board form, project owner and members can see a button kanban board button.

## Columns and tasks
As a current user, logged-in user...

C: I want to be able to create columns and tasks in my kanban board.
R: I want for myself and other members to be able to see all columns and tasks in the kanban board.
U: I want to be able to update column names and task content.
D: I want to be able to delete any single task, or delete the whole column along with all the tasks in it.

#### Acceptance Criteria
- [ ] Project owner and members can click on kanban board link in project page and be direct to kanban board page.
- [ ] In kanban board page, by default there will be 3 columns. The very left column will have an example task card with greeting text.
- [ ] In kanban board page, project owner and members can create columns by clicking the empty column at the very right.
- [ ] In kanban board page, project owner and members can edit or delete columns by clicking the 3 dot button on the very top of the column.
- [ ] In kanban board page, project owner and members can create task by clicking the + button on the very top of the column.
- [ ] In kanban board page, project owner and members can edit or delete task by clicking the 3 dot button on the top right of each task card.