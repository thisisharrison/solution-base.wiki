# Database Schema

## `User`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              |  integer  | required, primary key     |
| `username`        |  string   | required, indexed, unique |
| `email`           |  string   | required, indexed, unqiue |
| `password_digest` |  string   | required                  |
| `session_token`   |  string   | required, unique          |

## `Topic`
| column name | data type | details               |
|:------------|:---------:|:----------------------|
| `id`        |  integer  | required, primary key |
| `name`      |  string   | required, indexed     |

## `Post`
user --|< posts >|-- topics
| column name      | data type | details                                          |
|:-----------------|:---------:|:-------------------------------------------------|
| `id`             |  integer  | required, primary key                            |
| `author_id`      |  integer  | required, foreign key, indexed                   |
| `topic_id`       |  integer  | required, foreign key, indexed                   |
| `parent_post_id` |  integer  | not required, default null, foreign key, indexed |
| `title`          |  string   | required                                         |
| `text`           |  string   | required                                         |

## `Comment`
post --|< comments >|-- user
| column name         | data type | details                                          |
|:--------------------|:---------:|:-------------------------------------------------|
| `id`                |  integer  | required, primary key                            |
| `author_id`         |  integer  | required, foreign key                            |
| `post_id`           |  integer  | required, foreign key, indexed                   |
| `parent_comment_id` |  integer  | not required, default null, foreign key, indexed |
| `text`              |  string   | required                                         |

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