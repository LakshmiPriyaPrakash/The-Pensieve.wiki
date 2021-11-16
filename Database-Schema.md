Database Schema for the Pensieve project.

## Schema snapshot

![](https://res.cloudinary.com/lpriya/image/upload/v1637053074/Pensieve/Pensieve-db_zee3nc.png)

## users
| column name      | data type | details               |
|------------------|-----------|-----------------------|
| id               | int       | not null, primary key |
| first_name       | varchar   | not null              |
| last_name        | varchar   |                       |
| username         | varchar   | not null, unique      |
| email            | varchar   | not null, unique      |
| hashed_password  | varchar   | not null              |
| created_at       | timestamp | not null              |
| updated_at       | timestamp | not null              |


## entries
| column name      | data type | details               |
|------------------|-----------|-----------------------|
| id               | int       | not null, primary key |
| entry_title      | varchar   |                       |
| content          | text      |                       |
| user_id          | int       | not null              |
| journal_id       | int       | not null              |
| tag_id           | int       |                       |
| created_at       | timestamp | not null              |
| updated_at       | timestamp | not null              |

* `user_id` references `users` table
* `journal_id` references `journals` table
* `tag_id` references `tags` table


## journals
| column name      | data type | details               |
|------------------|-----------|-----------------------|
| id               | int       | not null, primary key |
| journal_name     | varchar   | not null              |
| user_id          | int       | not null              |
| created_at       | timestamp | not null              |
| updated_at       | timestamp | not null              |

* `user_id` references `users` table


## tags
| column name      | data type | details               |
|------------------|-----------|-----------------------|
| id               | int       | not null, primary key |
| tag_name         | varchar   | not null              |
| user_id          | int       | not null              |
| created_at       | timestamp | not null              |
| updated_at       | timestamp | not null              |

* `user_id` references `users` table
