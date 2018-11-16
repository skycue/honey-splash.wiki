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
deadline | string | 
location | string |
complete | boolean | not null
list_id | integer | indexed, foreign key
created_at | datetime | not null
updated_at | datetime | not null

* index on list_id

## lists
column name | data type | details
------------ | ------------- | -------------
id | integer | not null, primary key
tittle | string | not null
user_id | integer | not null, indexed, foreign key

* index on user_id


