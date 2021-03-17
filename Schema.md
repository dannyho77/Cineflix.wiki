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
|title|string|not null|
|year|integer|not null|
|description|text|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|


## my_lists

|column name|data type|details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed|
|movie_id|integer|not null, indexed|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* index on user_id AND movie_id unique: true


## genres

|column name|data type|details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|genre|string|not null, indexed|
|created_at|datetime|not null|
|updated_at|datetime|not null|


## movie_genres

|column name|data type|details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|movie_id|integer|not null, indexed|
|genre_id|integer|not null, indexed|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* index on movie_id
* index on genre_id