Database Schema for the Thought Catcher project.

## Schema snapshot

![](https://res.cloudinary.com/lpriya/image/upload/v1637020498/Thought%20Catcher/Thought-Catcher-db_e4i5fd.png)

## Users
| column name      | data type | details               |
|------------------|-----------|-----------------------|
| id               | int       | not null, primary key |
| username         | varchar   | not null, unique      |
| email            | varchar   | not null, unique      |
| hashed_password  | varchar   | not null              |
| created_at       | timestamp | not null              |
| updated_at       | timestamp | not null              |


## Entries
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

* `user_id` references `Users` table
* `journal_id` references `Journals` table
* `tag_id` references `Tags` table


## Journals
| column name      | data type | details               |
|------------------|-----------|-----------------------|
| id               | int       | not null, primary key |
| journal_name     | varchar   |                       |
| user_id          | int       | not null              |
| created_at       | timestamp | not null              |
| updated_at       | timestamp | not null              |

* `user_id` references `Users` table


## Tags
| column name      | data type | details               |
|------------------|-----------|-----------------------|
| id               | int       | not null, primary key |
| tag_name         | varchar   |                       |
| user_id          | int       | not null              |
| created_at       | timestamp | not null              |
| updated_at       | timestamp | not null              |

* `user_id` references `Users` table
