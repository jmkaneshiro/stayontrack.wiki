# Database Schema

## `users`
|column name       |data type   |details                    |
|:-----------------|:----------:|:--------------------------|
|`id`              | integer    | not null, primary key     |
|`username`        | string     | not null, indexed, unique |
|`email`           | string     | not null, indexed, unique |
|`firstname`       | string     | not null                  |
|`lastname`        | string     | not null                  |
|`password_digest` | string     | not null                  |
|`session_token`   | string     | not null, indexed, unique |
|`created_at`      | datetime   | not null, primary key     |
|`updated_at`      | datetime   | not null, primary key     |

### validations
+ `username, uniqueness: true`
+ `email, uniqueness: true`
+ `session_token, uniqueness: true`

### associations
+ `has_many :projects`
+ `has_many :stories_requested`
+ `has_many :stories_followed`
+ `has_many :stories_owned`


## `projects`
|column name        |data type   |details                    |
|:------------------|:----------:|:--------------------------|
|`id`               | integer    | not null, primary key     |
|`title`            | string     | not null                  |
|`description`      | string     |                           |
|`project_owner_id` | integer    | not null                  |
|`initial_velocity` | integer    | not null                  |
|`velocity_strategy`| integer    | not null                  |
|`created_at`       | datetime   | not null                  |
|`updated_at`       | datetime   | not null                  |


## `stories`
|column name         |data type   |details                    |
|:-------------------|:----------:|:--------------------------|
|`id`                | integer    | not null, primary key     |
|`name`              | string     | not null                  |
|`type`              | integer    | not null                  |
|`points`            | integer    |                           |
|`story_requester_id`| integer    | not null, indexed, unique |
|`story_owner_id`    | integer    |                           |
|`project_id`        | integer    | not null                  |
|`story_state`       | integer    |                           |
|`description`       | string     |                           |
|`created_at`        | datetime   | not null                  |
|`updated_at`        | datetime   | not null                  |

### associations
+ `belongs_to :project`
+ `belongs_to :story_owner`
+ `belongs_to :story_requester`

+ `has_many :story_labels`
+ `has_many :labels` through `:story_labels`

## `labels`
|column name         |data type   |details                    |
|:-------------------|:----------:|:--------------------------|
|`id`                | integer    | not null, primary key     |
|`name`              | string     | not null, unique          |

### associations
+ `has_many :labeled_stories`
+ `has_many :stories` through `:labeled_stories`


## `users_projects`
|column name       |data type   |details                    |
|:-----------------|:----------:|:--------------------------|
|`id`              | integer    | not null, primary key     |
|`member_id`       | integer    | not null                  |
|`project_id`      | integer    | not null                  |

## `stories_users`
|column name         |data type   |details                    |
|:-------------------|:----------:|:--------------------------|
|`id`                | integer    | not null, primary key     |
|`follower_id`       | integer    | not null                  |
|`story_id`          | integer    | not null                  |

+ `belongs_to :story`
+ `belongs_to :follower`

## `stories_labels`
|column name         |data type   |details                    |
|:-------------------|:----------:|:--------------------------|
|`id`                | integer    | not null, primary key     |
|`label_id`          | integer    | not null                  |
|`story_id`          | integer    | not null                  |

+ `belongs_to :story`
+ `belongs_to :label`