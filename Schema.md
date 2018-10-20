# Crushd Schema
---
## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`username  `      | string    | not null, indexed, unique
`email `          | string    | not null, indexed, unique
`phone number`    | integer   | unique
`birthdate`       | datetime  | not null, indexed
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
* index on ```username unique: true```
* index on ```session_token unique: true```
* index on ```email unique: true```
* index on ```birthdate```

--- 
## `Likes `
column name     | data type | details
----------------|-----------|-----------------------
`id `           | integer   | not null, primary key
`liker_id  `    | integer   | not null, indexed
` liked_id `    | integer   | not null, indexed
* index on ```[liker_id, liked_id]```<br>
* index on ```liked_id```
* Both ```liker_id``` and ```liked_id``` references ```users```
--- 

## `videos`
column name     | data type | details
----------------|-----------|-----------------------
`id `           | integer   | not null, primary key
`title  `       | string    | not null, indexed
`user_id `      | integer   | not null, indexed, foreign key
* index on ```user_id``` <br>
* ```user_id``` references ```users``` <br>
* has one attached mp4 file
--- 