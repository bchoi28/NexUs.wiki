# Postgres Database Schema

### `users`

Column Name | Data Type | Details
-- | -- | --
`id` | integer | not null, primary key
`email` | string | not null, indexed, unique
`profile_url` | string | indexed, unique
`fname` | string | not null
`lname` | string | not null
`headline` | string |
`pronouns` | string |
`about` | text |
`location_country_region` | string | not null
`location_postal_code` | string |
`location_city` | string | not null
`session_token` | string | not null, indexed, unique
`password_digest` | string | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

* index on `email`, `unique: true`
* index on `profile_url`, `unique: true`
* index on `session_token`, `unique: true`

* `has_many` `posts`
* `has_many` `comments`
* `has_many` `likes`
* `has_many` `connections`
* `has_many` `connection_requests`

### `posts`

Column Name | Data Type | Details
-- | -- | --
id | integer | not null, primary key
body | text | not null
author_id | integer | not null, indexed, foreign key
created_at | datetime | not null
updated_at | datetime | not null

* `author_id` references `users`
* index on `author_id`
* `belongs_to` `author`
* `has_many` `comments` as `commentable`
* `has_many` `likes` as `likable`
* `has_many` `commenters` through `comments`
* `has_many` `likers` through `likes`

### `comments`

Column Name | Data Type | Details
-- | -- | --
id | integer | not null, primary key
body | text | not null
commenter_id | integer | not null, indexed, foreign key
commentable_type | string | not null, polymorphic: true
commentable_id | integer | not null, indexed, foreign key, polymorphic: true
created_at | datetime | not null
updated_at | datetime | not null

* `commenter_id` references `users`
* `commentable_id` references `posts` or `comments`
* index on `commenter_id`
* index on `commentable_id`
* `belongs_to` `post` or `parent_comment`
* `has_many` `replies` as `commentable`
* `has_many` `likes` as `likeable`

### `Likes`

Column Name | Data Type | Details
-- | -- | --
id | integer | not null, primary key
liker_id | integer | not null, indexed, foreign key
likable_type | string | not null, polymorphic: true
likable_id | integer | not null, indexed, foreign key, polymorphic: true
created_at | datetime | not null
updated_at | datetime | not null

* `liker_id` references `users`
* `likable_id` references `posts` or `comments`
* index on `liker_id`
* index on `likable_id`
* `belongs_to` `liker`
* `belongs_to` `post` or `comment`
