**Users**
| Column Name     | Data Type | Details               |
|-----------------|-----------|-----------------------|
| ID (pk)         | integer   | not null, primary key |
| username        | string(15)| not null, unique      |
| email           | string    | not null, unique      |
| avatar          | string    |                       |
| hashed password | string    | not null              |
| created at      | datetime  | not null              |
| updated at      | datetime  | not null              |

* unique username
* unique email
* avatar is a url (that will hopefully be converted by AWS)

**Posts**
| Column Name | Data Type | Details                    |
|-------------|-----------|----------------------------|
| id          | integer   | not null, primary_key      |
| userId      | integer   | foreign_key                |
| title       | text      |                            |
| body        | text      |                            |
| tags        | string    |                            |
| urlContent  | string    |                            |
| type        | ENUM      | values:'text','image,'audio|
| created_at  | date_time | not null                   |
| updated_at  | date_time | not null                   |
* user_id references users

**Likes (join table)**
| Column Name| Data Type | Details               |
|------------|-----------|-----------------------|
| id         | integer   | not null, primary_key |
| user_id    | integer   | not null, foreign_key |
| post_id    | integer   | not null, foreign_key |
| created_at | date_time | not null              |
| updated_at | date_time | not null              |
* user_id references users
* post_id references posts

**Follows (join table)** 
| Column Name  | Data Type | Details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary_key |
| user_id      | integer   | not null, foreign_key |
| followed_id  | integer   | not null, foreign_key |
| created_at   | date_time | not null              |
| updated_at   | date_time | not null              |
* user_id references users
* followers_id references users

**Replies (join table)**
| Column Name| Data Type | Details               |
|------------|-----------|-----------------------|
| id         | integer   | not null, primary_key |
| userId     | integer   | not null, foreign_key |
| postId     | integer   | not null, foreign_key |
| body       | text      | not null              |
| created_at | date_time | not null              |
| updated_at | date_time | not null              |
* user_id references users 
* post_id references posts 

**tags (join table)**
| Column Name  | Data Type | Details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary_key |
| postId       | integer   | not null, foreign_key |
| tagName      | string    |                       |
| created_at   | date_time | not null              |
| updated_at   | date_time | not null              |

**Reblog bonus (join table)**
| Column Name  | Data Type | Details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary_key |
| postId       | integer   | not null, foreign_key |
| created_at   | date_time | not null              |
| updated_at   | date_time | not null              |