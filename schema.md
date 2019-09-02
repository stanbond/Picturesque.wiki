# users

|  Col. Name | Data Type  |  Dets. |
|-----------|------------|-------|
|id       | integer | not null, primary key|
|username | string  | not null, indexed, unique|
|email	 | string  | not null, indexed, unique|
|password_digest	| string  | not null|
|session_token   | string  |not null, indexed, unique|
|created_at | datetime	  |not null|
|updated_at | datetime	  |not null|

|   |
|---|
|index on username, unique: true   |   
|index on email, unique: true      |
|index on session_token, unique: true|
_____________________________________________________________

# posts

|  Col. Name | Data Type  |  Dets. |
|-----------|------------|-------|
|id       | integer | not null, primary key|
caption	|text	|can be null
author_id	|integer	|not null, indexed, foreign key
created_at	|datetime	|not null
updated_at	|datetime	|not null

|   |
|---|
author_id references users
index on author_id
post belongs to an author
___________________________________________________________________

# likes

|  Col. Name | Data Type  |  Dets. |
|-----------|------------|-------|
|id       | integer | not null, primary key|
user_id	|integer	|not null, indexed, foreign key
likeable_type	|text	|not null
likeable_id	|integer	|not null, indexed, foreign key
created_at	|datetime	|not null
updated_at	|datetime	|not null

|   |
|---|
user_id references users
photo_id references photo
index on user_id
__________________________________________________________________________

# comments

|  Col. Name | Data Type  |  Dets. |
|-----------|------------|-------|
|id       | integer | not null, primary key|
body	|text	|not null
user_id	|integer	|not null, indexed, foreign key
post_id	|integer	|not null, indexed, foreign key
created_at	|datetime	|not null
updated_at	|datetime	|not null

|   |
|---|
comment belongs to a user
comment belongs to a post
comment has many likes
______________________________________________________________________________

# follows

|  Col. Name | Data Type  |  Dets. |
|-----------|------------|-------|
|id       | integer | not null, primary key|
follower_id	|integer	|not null, indexed
following_id	|integer	|not null, indexed
created_at	|datetime	|not null
updated_at	|datetime	|not null
________________________________________________________________________________
## If time permits BONUS:
stories, DM's, hashtags