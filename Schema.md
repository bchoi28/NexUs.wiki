# Postgres Database Schema

### `users`

Column Name | Data Type | Details
-- | -- | --
`id` | integer | not null, unique, primary key
`email` | string | not null, unique, indexed
`handle` | string | not null, indexed, unique
`first_name` | string | not null, indexed
`last_name` | string | not null, indexed
`session_token` | string | not null, indexed
`password_digest` | string | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

* index on `email, unique:true`
* index on `handle, unique:true`
* index on `session_token, unique:true`
* index on `first_name`
* index on `last_name`

### `profile`

Column Name | Data Type | Details
-- | -- | --
`id` | integer | not null, primary key
`email` | string | not null, unique, indexed
`profile_url` | string | not null, indexed, unique
`fname` | string | not null
`lname` | string | not null
`location` | string | not null
`headline` | string | not null
`industry` | string | not null
`bio` | text |
`session_token` | string | not null, indexed
`password_digest` | string | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

* index on `email, unique:true`
* index on `profile_url, unique:true`
* index on `session_token, unique:true`
* index on `first_name`
* index on `last_name`

### `posts`

Column Name | Data Type | Details
-- | -- | --
id | integer | not null, primary key
body | string | not null
author_id | integer | not null, indexed, foreign key
created_at | datetime | not null
updated_at | datetime | not null

* `author_id` references users
* index on `author_id`
* belongs_to user
* has_many comments
* has_many likes

### `comments`

Column Name | Data Type | Details
-- | -- | --
id | integer | not null, primary key
body | string | not null
post_id | integer | not null, indexed, foreign key
commenter_id | integer | not null, indexed, foreign key
parent_comment_id | integer | self-reference foreign key
created_at | datetime | not null
updated_at | datetime | not null

* `post_id` references posts
* `commenter_id` references users
* `parent_comment_id` references comments
* index on `post_id`
* index on `commenter_id`
* index on `parent_comment_id`
* belongs_to commenter
* belongs_to post
* belongs_to parent_comment
* has many replies
* has_many likes
* has_one parent commenter

### `Likes`

Column Name | Data Type | Details
-- | -- | --
id | integer | not null, primary key
user_id | integer | not null, indexed, foreign key
likable_type | string | not null, polymorphic: true
likable_id | integer | not null, indexed, foreign key, polymorphic: true
created_at | datetime | not null
updated_at | datetime | not null

* `user_id` references users
* `likable_id` references posts or comments
* index on `user_id`
* index on `likable_id`
* belong_to user
* belong_to posts and comments 
