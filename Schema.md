# Database Schema

## `users`  
column name     | data type | details  
----------------|-----------|------------------------  
`id`              | integer   | not null, primary key  
`username`        | string    | not null, indexed, unique  
`email`           | string    | not null, indexed, unique  
`password_digest` | string    | not null  
`session_token`   | string    | not null, indexed, unique  
`created_at`      | datetime  | not null  
`updated_at`      | datetime  | not null  

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`

## `stories`  
column name | data type | details  
------------|-----------|-----------------------------  
`id`          | integer   | not null, primary key  
`title`       | string    | not null  
`body`        | text      | not null  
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
`story_id`    | integer   | not null, indexed, foreign key  
`created_at`  | datetime  | not null  
`updated_at`  | datetime  | not null  

+ `author_id` references `users`
+ `story_id` references `stories`
+ index on `author_id`
+ index on `story_id`

## `claps`  
column name | data type | details  
------------|-----------|-----------------------------  
`id`          | integer   | not null, primary key  
`user_id`     | integer   | not null, indexed, foreign key  
`story_id`    | integer   | not null, indexed, foreign key  
`created_at`  | datetime  | not null  
`updated_at`  | datetime  | not null  

+ `user_id` references `users`
+ `story_id` references `stories`
+ index on `author_id`
+ index on `story_id`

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