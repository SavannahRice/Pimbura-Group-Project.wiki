[Database Diagram](https://app.quickdatabasediagrams.com/#/d/Mcr0il)


# `Users`
| Column name | Data type | Details |
| ----------- | --------- | ------- |
| id          | Integer   | not null, primary key |
| username    | String    | not null |
| email       | String    | not null,  unique |
| avatarUrl.  | String   |          |
| created_at  | Datetime  | not null |
| updated_at  | Datetime  | not null |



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
  * `userId` references `Users` table



# `PostLikes`
| Column name | Data type | Details |
| ----------- | --------- | ------- |
| id          | Integer   | not null, primary key |
| userId      | Integer   | not null, foreign key |
| postId      | Integer   | not null,  foreign key |
  * `userId` references `Users` table
  * `postId` references `Posts` table


# `CommentLikes`
| Column name | Data type | Details |
| ----------- | --------- | ------- |
| id          | Integer   | not null, primary key |
| userId      | Integer   | not null, foreign key |
| commentId   | Integer   | not null,  foreign key |
  * `userId` references `Users` table
  * `commentId` references `Comments` table
 



# `Comments`
| Column name | Data type | Details |
| ----------- | --------- | ------- |
| id          | Integer   | not null, primary key |
| postId      | Integer   | not null , foreign key |
| userId      | Integer   | not null, foreign key |
| comment     | String    | not null |
| created_at  | Datetime  | not null |
| updated_at  | Datetime  | not null |
  * `userId` references `Users` table
  * `postId` references `Posts` table



# `Followers`
| Column name | Data type | Details |
| ----------- | --------- | ------- |
| id          | Integer   | not null, primary key |
| followingId | Integer   | not null , foreign key |
| userId      | Integer   | not null, foreign key |
| created_at  | Datetime  | not null |
| updated_at  | Datetime  | not null |
  * `userId` references `Users` table
  * `followingId` references `Users` table

