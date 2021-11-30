Database Schema for the Pensieve project.

## Schema snapshot

![](https://res.cloudinary.com/lpriya/image/upload/v1638274984/Pensieve/Pensieve-db1_f6js9r.png)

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
| entry_title      | varchar   | not null              |
| content          | text      |                       |
| user_id          | int       | not null              |
| journal_id       | int       | not null              |
| created_at       | timestamp | not null              |
| updated_at       | timestamp | not null              |

* `user_id` references `users` table
* `journal_id` references `journals` table


## journals
| column name      | data type | details               |
|------------------|-----------|-----------------------|
| id               | int       | not null, primary key |
| journal_name     | varchar   | not null              |
| user_id          | int       | not null              |
| created_at       | timestamp | not null              |
| updated_at       | timestamp | not null              |

* `user_id` references `users` table
