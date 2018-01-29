# Schema

## `users`
 ```
 id:integer
 username:string
 email:string
 img_url:string
 session_token:string
 password_digest:string

 ```
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |
| `img_url`         | string    | not null                  |             
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+| column name          | data type | details                        |
+|:---------------------|:---------:|:-------------------------------|
+| `id`                 | integer   | not null, primary key          |
+| `title`              | string    | not null                       |
+| `user_id`            | integer   | not null, indexed, foreign key |
+| `created_at`         | datetime  | not null                       |
+| `updated_at`         | datetime  | not null                       |


## `decks`
 ```
 id:integer
 title:string
 user_id:integer
 ```


| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `deck_id`            | integer   | not null, indexed, foreign key |
| `front`              | textarea  | not null                       |
| `back`               | textarea  | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

 ## `cards`
 ```
 id:integer
 deck_id:integer
 ```
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `user_id`            | integer   | not null, indexed, foreign key |
| `card_id`            | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |


 ## `confs`
 ```
 id:integer
 user_id:integer
 card_id:integer
 ```
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `deck_id`            | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |


 ## `tags`
 ```
 id:integer
 tag_name:string
 deck_id:integer
 ```