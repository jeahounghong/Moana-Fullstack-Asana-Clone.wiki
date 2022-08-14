# Database Schema

## `users`
| **column name**     | data type | details                   |
| --------------- |:---------:|:-------------------------:|
| `id `           | integer   | not null, primary key     |
| `email`         | string    | not null, indexed, unique |
| `username`         | string    | not null, indexed, unique |
| `first_name`         | string    | not null |
| `last_name`         | string    | not null |
|`password_digest`| string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |


   * index on: `email`, unique: true
   * index on: `session_token`, unique: true
   * `has_many owned_tasks`
   * `has_many tasks`, through task-user
   * `has_many teams`, through: team-user
   * `has_many comments`

## `tasks`
| column name     | data type | details                        |
| --------------- |:---------:|:------------------------------:|
| `id`              | integer   | not null, indexed, primary key |
| `owner_id`        | integer   | not null, indexed, foreign key | <!-- This should be OPTIONAL -->
| `owner_type`      | string    | not null                       |
| `title`           | string    | not null                       |
| `description`     | string    |                                |
| `due_date`        | datetime  |                                |
| `complete`        | boolean   | not null                       |
| `attached_files`  | string    |                                |  <!-- This will likely be a polymorphic association in a joins table -->
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

   * index on: `owner_id`
   * index on: `owner_type`
   * `belongs_to owner` (project, section, task)
   * `has_many comments`
   * `has_many collaborators` , through: task-user pairs
   * `has_many owners` , through: task-owner pairs

## `comments`
| column name     | data type | details                        |
| --------------- |:---------:|:------------------------------:|
| `id`              | integer   | not null, primary key          |
| `author_id`       | integer   | not null, indexed, foreign key |
| `task_id`         | integer   | not null, indexed, foreign key |
| `body`            | string    | not null                       |
| `attached_files`  | string    |                                |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

   * index on: `author_id`
   * index on: `task_id`
   * `belongs_to author`
   * `belongs_to task`
   * `has_many likes`


## `likes`
| column name     | data type | details                        |
| --------------- |:---------:|:------------------------------:|
| `id`              | integer   | not null, primary key          |
| `comment_id`         | integer   | not null, indexed, foreign key |
| `liker_id`         | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
   * `belongs_to task`
   * `belongs_to liker`
   * validates_uniqueness_of :comment_id, :scope => [:liker_id]


## `teams`
| column name     | data type | details                        |
| --------------- |:---------:|:------------------------------:|
| `id`              | integer   | not null, primary key          |
| `name`            | string    | not null                       |
| `description`     | text      |                           |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

   * `has_many teamMembers`, through: `team-users`
   * `has_many teamOwners`, through `team_owners`
   * `has_many projects`

## `projects`
| column name     | data type | details                        |
| --------------- |:---------:|:------------------------------:|
| `id`              | integer   | not null, primary key        |
| `team_id`         | integer   | not null, foreign key        |
| `title`           | string    | not null                     |
| `description`     | text      |                              |
| `public`          | boolean   | not null, default: true      |
| `created_at`      | datetime  | not null                     |
| `updated_at`      | datetime  | not null                     |

   * `belongs_to team`
   * `has_many sections`
   * `has_many tasks`
   * validates uniqueness: { scope: :team, message: "Should be unique projects within teams" }

## `sections`
| column name     | data type | details                        |
| --------------- |:---------:|:------------------------------:|
| `id`              | integer   | not null, primary key          |
| `project_id`         | integer   | not null, foreign key          |
| `title`           | string    | not null                       |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

   * `belongs_to project`
   * `has_many tasks`
   * validates uniqueness: { scope: :project, message: "Should be unique sections within projects" }
    
## `task_users`
| column name     | data type | details                        |
| --------------- |:---------:|:------------------------------:|
| `id`              | integer   | not null, primary key          |
| `task_id`         | integer   | not null, foreign key          |
| `user_id`         | integer   | not null, foreign key          |
| `owner`         | boolean   | not null.                   |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

   * index on: `task_id`
   * index on: `user_id`
   * `belongs_to task`
   * `belongs_to user`

## `team_user`
| column name     | data type | details                        |
| --------------- |:---------:|:------------------------------:|
| `id`              | integer   | not null, primary key        |
| `team_id`         | integer   | not null, foreign key        |
| `user_id`         | integer   | not null, foreign key        |
| `owner`           | boolean   | not null, default: false     |
| `created_at`      | datetime  | not null                     |
| `updated_at`      | datetime  | not null                     |

   * index on: `team_id`
   * index on: `user_id`
   * `belongs_to team`
   * `belongs_to user`