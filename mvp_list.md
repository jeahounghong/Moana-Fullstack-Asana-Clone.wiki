# MVP List

Moana, an Asana clone, is a work management platform designed to help teams organize, track, and manage their work.

## 1. **Hosting on Heroku (0.5 days)**

## 2. **New Account creation, login, and guest/demo login (2 days)**
   * Users can sign up, sign in, sign out 
   * Users can use a demo login to try out the site
   * Users cannot use the app at all without logging in 

## 3. **Team & Project creation (2.5 days)**
   * Users can create or join teams. 
   * Teams will have team owner(s). 
   * Projects will be created within teams
   * Projects will also be able to be set to public or private within teams
   * Projects will also have project owner(s) and member(s)
   * Teams will have a show page; Projects will have a show page

## 4. **Task creation (2 days)**
   * Users can create tasks with a title, body, due date, attachments, priority, status (done/not done)
   * Tasks can have collaborators (separate from task owner(s)) for people to follow the task
   * Anyone who can see a task is able to change the parameters of the task
   * Tasks will belong to a project, which belongs to a team
      * Tasks can belong to tasks instead of projects (subtasks), using polymorphic associations
   * Tasks can have multiple owners as well as collaborators
   * Each user will have a "My Tasks" sidebar page which shows the tasks they have to do
   * Users will be able to create sub-tasks, which will be owned by a task as opposed to a project
  

## 5. **Comments (.5 days)**
   * Users can comment on all tasks that are viewable to them
   * Comments can be liked
   * Comments can have attachments

## 6. **File attachments (1 days)**
   * Attachments can be of any file type
   * PDFs should have an option to view as a modal
   * File size restrictions of 20mb should be enforced

## 7. **Notifications page (1 days)**
   * Users will have a tab to view recent activity on their projects/tasks/tags

## 8. **Likes (only for comments) (0.5 days)**
   * Users can like comments
   * Liking a comment will show up in the comment author's notifications page

## 9. **Production README.md (0.5 days)**

## 10. **(BONUS) Tags (1 days)**
   * For the purposes of populating notifications, users will be able to tag one another in tasks or comments