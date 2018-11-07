# Database Schema

***
## users
column name | data type | details
------------ | ------------- | -------------
id | integer | not null, primary key
username | string | not null, indexed
email | string | not null, indexed, unique
password_digest	| string | not null
session_token | string | not null, indexed, unique
created_at | datetime | not null
updated_at | datetime | not null
* index on username, unique: true
* index on session_token, unique: true

## tasks
column name | data type | details
------------ | ------------- | -------------
id | integer | not null, primary key
title | string | not null
notes | text | 
priority | integer |
deadline | string | 
location | string |
complete | boolean | not null
subtask_id | integer | indexed, foreign key
author_id | integer | not null, indexed, foreign key
created_at | datetime | not null
updated_at | datetime | not null

* index on author_id
* index on subtask_id
