[Database Diagram](https://app.quickdatabasediagrams.com/#/d/Mcr0il)


# `Users`
| Column name | Data type | Details |
| ----------- | --------- | ------- |
| id          | Integer   | not null, primary key |
| username    | String    | not null |
| email       | String    | not null,  unique |
| avatar_url  | String   |          |
| hashed_password | String | not null|
| created_at  | Datetime  | not null |
| updated_at  | Datetime  | not null |



# `Posts`
| Column name | Data type | Details |
| ----------- | --------- | ------- |
| id          | Integer   | not null, primary key |
| photo_url    | String    | not null |
| user_id      | Integer   | not null, foreign key |
| caption     | String    | not null |
| created_at  | Datetime  | not null |
| updated_at  | Datetime  | not null |
  * `user_id` references `Users` table



# `PostLikes`
| Column name | Data type | Details |
| ----------- | --------- | ------- |
| id          | Integer   | not null, primary key |
| user_id      | Integer   | not null, foreign key |
| post_id      | Integer   | not null,  foreign key |
  * `user_id` references `Users` table
  * `post_id` references `Posts` table


# `CommentLikes`
| Column name | Data type | Details |
| ----------- | --------- | ------- |
| id          | Integer   | not null, primary key |
| user_id      | Integer   | not null, foreign key |
| comment_id   | Integer   | not null,  foreign key |
  * `user_id` references `Users` table
  * `comment_id` references `Comments` table
 



# `Comments`
| Column name | Data type | Details |
| ----------- | --------- | ------- |
| id          | Integer   | not null, primary key |
| post_id      | Integer   | not null , foreign key |
| user_id      | Integer   | not null, foreign key |
| comment     | String    | not null |
| created_at  | Datetime  | not null |
| updated_at  | Datetime  | not null |
  * `user_id` references `Users` table
  * `post_id` references `Posts` table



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

