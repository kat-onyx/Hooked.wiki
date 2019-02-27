# Hooked Schema
* Setting up a Schema that can support a flat state-shape.

## `Users`

column name |  data type | details  
------------|-------------|---------
`id`             | integer | not null, primary key
`username`       | string  | not null, indexed, unique
`email`          | string  | not null, indexed, unique
`password_digest`| string  | not null
`session_token`  | string  | not null, indexed, unique



## `Projects`

column name |  data type | details  
------------|-------------|---------
`id`             | integer | not null, primary key
`name`             | string | not null, indexed
`author_id`      | integer  | not null, indexed, unique
`description`| text  | not null

## `Comments`

column name |  data type | details  
------------|-------------|---------
`id`             | integer | not null, primary key
`user_id`      | integer  | not null, indexed, unique
`project_id`| integer  | not null
`comment_id`| integer  | can be null
`body`| text  | not null


## `Likes`

column name |  data type | details  
------------|-------------|---------
`id`             | integer | not null, primary key
`user_id`      | integer  | not null, indexed, unique
`project_id`| integer  | not null
