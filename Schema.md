# Postgres Database Schema

## users

|column name|data type|details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|email|string|not null, indexed|
|password_digest|string|not null|
|session_token|string|not null, indexed|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* index on email, unique: true
* index on session_token, unique: true


## movies

|column name|data type|details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|title|string|not null, indexed|
|description|text|not null, indexed|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* index on title
* index on description, unique: true


## saved_movies

|column name|data type|details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed|
|movie_id|integer|not null, indexed|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* index on id, unique: true
* index on user_id, unique: true
* index on movie_id, unique: true


## genres

|column name|data type|details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|genre|string|not null, indexed|
|movie_id|integer|not null, indexed|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* index on id, unique: true
* index on genre, unique: true
* index on movie_id, unique: true