[Database Diagram](https://app.quickdatabasediagrams.com/#/d/Mcr0il)


# `Users`
| Column name | Data type | Details |
| ----------- | --------- | ------- |
| id          | Integer   | not null, primary key |
| username    | String    | not null |
| email       | String    | not null, index, unique |
| avatarUrl.  | String.   |          |
| created_at  | Datetime  | not null |
| updated_at  | Datetime  | not null |
  * index on `email, unique: true`


# `Posts`
| Column name | Data type | Details |
| ----------- | --------- | ------- |
| id          | Integer   | not null, primary key |
| photoUrl    | String    | not null |
| userId      | Integer   | not null, foreign key |
| caption     | String    | not null |
| hashtagText | String    | not null |
| created_at  | Datetime  | not null |
| updated_at  | Datetime  | not null |
  * `userId` references `users` table



# `Likes_Posts`
| Column name | Data type | Details |
| ----------- | --------- | ------- |
| id          | Integer   | not null, primary key |
| userId      | Integer   | not null, foreign key |
| postId      | Integer   | not null, index , foreign key |
  * `userId` references `users` table
  * `postId` references `posts` table
  * Unique index on `[userId, postId]`

# `Likes_Comments`
| Column name | Data type | Details |
| ----------- | --------- | ------- |
| id          | Integer   | not null, primary key |
| userId      | Integer   | not null, foreign key |
| commentId   | Integer   | not null, index, foreign key |
  * `userId` references `users` table
  * `commentId` references `comments` table
  * Unique index on `[userId, commentId]`



# `Comments`
| Column name | Data type | Details |
| ----------- | --------- | ------- |
| id          | Integer   | not null, primary key |
| postId      | Integer   | not null , foreign key |
| userId      | Integer   | not null, foreign key |
| comment     | String    | not null |
| created_at  | Datetime  | not null |
| updated_at  | Datetime  | not null |
  * `userId` references `users` table
  * `postId` references `posts` table



# `Followers`
| Column name | Data type | Details |
| ----------- | --------- | ------- |
| id          | Integer   | not null, primary key |
| followingId | Integer   | not null , foreign key |
| userId      | Integer   | not null, foreign key |
| created_at  | Datetime  | not null |
| updated_at  | Datetime  | not null |
  * `userId` references `users` table
  * `followingId` references `users` table

