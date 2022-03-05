## `Users`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | firstName | string | not null, min: 3, max: 50 | 
 | lastName | string | not null, min: 3, max: 50 | 
 | userName | string | not null, unique, min: 3, max: 30 | 
 | email | string | not null, unique, min: 3, max: 255 | 
 | profileUrl | string |  | 
 | hashed_password | string | not null | 



## `Questions`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | message | text | not null | 
 | userId | integer | not null, references `Users` |
 | title | string | not null |  
 | questionImg1 | string |  | 
 | questionImg2 | string |  |
 | questionImg3 | string |  |  

## `Answers`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | message | text | not null | 
 | userId | integer | not null, references `Users` | 
 | questionId | integer | not null, references `Questions` | 
 | answerImg1 | string |  | 
 | answerImg2 | string |  |
 | answerImg3 | string |  | 

## `Upvotes`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | userId | integer | not null, references `Users` | 
 | answerId | integer | not null, references `Answers` | 

## `Downvotes`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | userId | integer | not null, references `Users` | 
 | answerId | integer | not null, references `Answers` | 

