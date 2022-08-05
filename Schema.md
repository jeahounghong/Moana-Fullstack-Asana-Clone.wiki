**Users**

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |

    | column name     | data type | details                   |
    |-----------------|-----------|---------------------------|
    | id              | integer   | not null, primary key     |
    | email           | string    | not null, indexed, unique |
    | password_digest | string    | not null                  |
    |-----------------|-----------|---------------------------|
    | session_token   | string    | not null, indexed, unique |
    |-----------------|-----------|---------------------------|
    | created_at      | datetime  | not null                  |
    |-----------------|-----------|---------------------------|
    | updated_at      | datetime  | not null                  |
    |-----------------|-----------|---------------------------|

    - index on: email, unique: true
    - index on: session_token, unique: true
    - has_many: owned_tasks
    - has_many: tasks, through: task-user pairs
    - has_many: teams, throug: team-user pairs
    - has_many: comments

** Tasks **
    |-----------------|-----------|--------------------------------|
    | column name     | data type | details                        |
    |-----------------|-----------|--------------------------------|
    | id              | integer   | not null, indexed, primary key |
    |-----------------|-----------|--------------------------------|
    | owner_id        | integer   | indexed, foreign key           | <!-- This should be OPTIONAL -->
    |-----------------|-----------|--------------------------------|
    | title           | string    | not null                       |
    |-----------------|-----------|--------------------------------|
    | description     | string    |                                |
    |-----------------|-----------|--------------------------------|
    | due_date        | datetime  | not null                       |
    |-----------------|-----------|--------------------------------|
    | complete        | boolean   | not null                       |
    |-----------------|-----------|--------------------------------|
    | attached_files  | string    |                                |  <!-- This will likely be a polymorphic association in a joins table -->
    |-----------------|-----------|--------------------------------|

    - index on: id
    - has_many: comments
    - has_many: collaborators, through: task-user pairs

** Comments **
    |-----------------|-----------|--------------------------------|
    | column name     | data type | details                        |
    |-----------------|-----------|--------------------------------|
    | id              | integer   | not null, primary key          |
    |-----------------|-----------|--------------------------------|
    | author_id       | integer   | not null, indexed, foreign key |
    |-----------------|-----------|--------------------------------|
    | task_id         | integer   | not null, indexed, foreign key |
    |-----------------|-----------|--------------------------------|
    | body            | string    | not null                       |
    |-----------------|-----------|--------------------------------|
    | attached_files  | string    |                                |
    |-----------------|-----------|--------------------------------|

    - index on: author_id
    - index on: task_id
    - belongs_to: author
    - belongs_to: task


** Teams **
    |-----------------|-----------|--------------------------------|
    | column name     | data type | details                        |
    |-----------------|-----------|--------------------------------|
    | id              | integer   | not null, primary key          |
    |-----------------|-----------|--------------------------------|
    | name            | string    | not null                       |
    |-----------------|-----------|--------------------------------|

    - has_many: teamMembers, through: TeamUsers
    


** TaskUsers **
    |-----------------|-----------|--------------------------------|
    | column name     | data type | details                        |
    |-----------------|-----------|--------------------------------|
    | id              | integer   | not null, primary key          |
    |-----------------|-----------|--------------------------------|
    | task_id         | integer   | not null, foreign key          |
    |-----------------|-----------|--------------------------------|
    | user_id         | integer   | not null, foreign key          |
    |-----------------|-----------|--------------------------------|

    - index on: task_id
    - index on: user_id
    - belongs_to: task
    - belongs_to: user

** TeamUser **