# **Database Schema**


## `users`
| column name      | data type   | details                   |
|------------------|-------------|---------------------------|
| id               | integer     | not null, primary key     |
| username         | string(30)  | not null, unique          |
| name             | string(100) | not null                  |
| email            | string(320) | not null, unique          |
| title            | string(100) |                           |
| avatar_url       | string(600) |                           |
| hashed_password  | string(255) | not null                  |


## `projects`
| column name      | data type   | details                   |
|------------------|-------------|---------------------------|
| id               | integer     | not null, primary key     |
| owner_id         | integer     | not null, fk              |
| name             | string(100) | not null                  |
| description      | string(2200)|                           |
| archive          | boolean     | default(false)            |

* user_id references `users` table


## `kanbans`
| column name      | data type   | details                   |
|------------------|-------------|---------------------------|
| id               | integer     | not null, primary key     |
| project_id       | integer     | not null, fk              |
| name             | string(100) | not null                  |
| description      | string(2200)|                           |
| archive          | boolean     | default(false)            |

* project_id references `projects` table


## `columns`
| column name      | data type   | details                   |
|------------------|-------------|---------------------------|
| id               | integer     | not null, primary key     |
| kanban_id        | integer     | not null, fk              |
| name             | string(100) | not null                  |
| column_index     | integer     | not null                  |

* kanban_id references `kanbans` table


## `tasks`
| column name      | data type   | details                   |
|------------------|-------------|---------------------------|
| id               | integer     | not null, primary key     |
| column_id        | integer     | not null, fk              |
| content          | string(2200)| not null                  |
| task_index       | integer     | not null                  |
| color_code       | string(6)   |                           |
| creator_id       | integer     | not null, fk              |
| edit_by_id       | integer     | fk                        |
| assign_to_id     | integer     | fk                        |

* column_id references `columns` table
* creator_id, edit_by_id, and assign_to_id references `users` table


## `members`
| column name      | data type   | details                   |
|------------------|-------------|---------------------------|
| project_id       | integer     | not null, fk              |
| user_id          | integer     | not null, fk              |

* project_id references `projects` table
* user_id references `users` table


## `invites`
| column name      | data type   | details                   |
|------------------|-------------|---------------------------|
| project_id       | integer     | not null, fk              |
| recipient_id     | integer     | not null, fk              |

* project_id references `projects` table
* recipient_id references `users` table


## `notifications`
| column name      | data type   | details                   |
|------------------|-------------|---------------------------|
| id               | integer     | not null, primary key     |
| recipient_id     | integer     | not null, fk              |
| content          | string(100) | not null                  |
| read             | boolean     | default(false)            |

* recipient_id references `users` table