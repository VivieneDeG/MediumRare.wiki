# Database Schema

## `users`  
column name     | data type | details  
----------------|-----------|------------------------  
`id`              | integer   | not null, primary key  
`name`            | string    | not null, indexed  
`email`           | string    | not null, indexed, unique  
`password_digest` | string    | not null  
`session_token`   | string    | not null, indexed, unique  
`created_at`      | datetime  | not null  
`updated_at`      | datetime  | not null  

+ index on `name`
+ index on `email, unique: true`
+ index on `session_token, unique: true`

## `posts`  
column name | data type | details  
------------|-----------|-----------------------------  
`id`          | integer   | not null, primary key  
`title`       | string    | not null  
`body`        | text      | not null  
`image`       | string    |  
`author_id`   | integer   | not null, indexed, foreign key  
`created_at`  | datetime  | not null  
`updated_at`  | datetime  | not null  

+ `author_id` references `users`
+ index on `author_id`

## `comments`  
column name | data type | details  
------------|-----------|-----------------------------  
`id`          | integer   | not null, primary key  
`body`        | text      | not null  
`author_id`   | integer   | not null, indexed, foreign key  
`post_id`     | integer   | not null, indexed, foreign key  
`created_at`  | datetime  | not null  
`updated_at`  | datetime  | not null  

+ `author_id` references `users`
+ `post_id` references `posts`
+ index on `author_id`
+ index on `post_id`

## `claps`  
column name | data type | details  
------------|-----------|-----------------------------  
`id`          | integer   | not null, primary key  
`user_id`     | integer   | not null, indexed, foreign key  
`post_id`     | integer   | not null, indexed, foreign key  
`created_at`  | datetime  | not null  
`updated_at`  | datetime  | not null  

+ `user_id` references `users`
+ `post_id` references `posts`
+ index on `author_id`
+ index on `post_id`

## `follows`  
column name | data type | details  
------------|-----------|-----------------------------  
`id`          | integer   | not null, primary key  
`user_id`     | integer   | not null, indexed, foreign key  
`follower_id` | integer   | not null, indexed, foreign key  
`created_at`  | datetime  | not null  
`updated_at`  | datetime  | not null  

+ `user_id` and `follower_id` reference `users`
+ index on `user_id`
+ index on `follower_id`