# Database Schema

## `User`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              |  integer  | required, primary key     |
| `username`        |  string   | required, indexed, unique |
| `email`           |  string   | required, indexed, unqiue |
| `password_digest` |  string   | required                  |
| `session_token`   |  string   | required, indexed, unique |

## `Topic`
| column name   | data type | details               |
|:--------------|:---------:|:----------------------|
| `id`          |  integer  | required, primary key |
| `name`        |  string   | required, indexed     |
| `description` |  string   | required              |

## `Post`
user -|-< posts
post -|-< solutions (through problem_id)
| column name  | data type | details                                          |
|:-------------|:---------:|:-------------------------------------------------|
| `id`         |  integer  | required, primary key                            |
| `author_id`  |  integer  | required, foreign key, indexed                   |
| `problem_id` |  integer  | not required, default null, foreign key, indexed |
| `title`      |  string   | required                                         |
| `body`       |  string   | required                                         |
| `post_type`  |  string   | inclusion (problem, solution)                    |
```rb
# Solution to a Topic
Topic.posts (through TopicPost)
  .where(post_type = solution and problem_id = null)
# Solution to a Problem
Posts.solutions (through Post)
  .where(post_type = solution and problem_id = id)
# Problem to a Topic
Topic.posts (through TopicPost)
  .where(post_type = problem)
# for reference
# https://api.stackexchange.com/docs/types/post
```

## `PostTopics`
topic -|< posts
post -|< topics
| column name | data type | details                        |
|:------------|:---------:|:-------------------------------|
| `id`        |  integer  | required, primary key          |
| `post_id`   |  integer  | required, foreign key, indexed |
| `topic_id`  |  integer  | required, foreign key, indexed |

## `Comment`
post -|< comments
user -|-< comments
| column name         | data type | details                                          |
|:--------------------|:---------:|:-------------------------------------------------|
| `id`                |  integer  | required, primary key                            |
| `author_id`         |  integer  | required, foreign key                            |
| `post_id`           |  integer  | required, foreign key, indexed                   |
| `parent_comment_id` |  integer  | not required, default null, foreign key, indexed |
| `body`              |  string   | required                                         |

## `Bookmark`
topic --|-< bookmarks
post --|< bookmarks
| column name         | data type | details               |
|:--------------------|:---------:|:----------------------|
| `id`                |  integer  | required, primary key |
| `user_id`           |  integer  | required, foreign key |
| `bookmarkable_id`   |  integer  | required, indexed     |
| `bookmarkable_type` |  string   | required, indexed     |

## `Rating`
post --|-< ratings
comment --|< ratings
| column name    | data type | details               |
|:---------------|:---------:|:----------------------|
| `id`           |  integer  | required, primary key |
| `user_id`      |  integer  | required, foreign key |
| `ratable_id`   |  integer  | required, indexed     |
| `ratable_type` |  string   | required, indexed     |