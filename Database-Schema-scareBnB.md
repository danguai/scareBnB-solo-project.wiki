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

## `Spots`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | userId | integer | not null, references `Users` |
 | address | string | not null, unique |
 | city | string | not null |
 | state | string | not null |
 | country | string | not null |  
 | price | decimal |  |  

## `Images`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | spotId | integer | not null, references `Spots` | 
 | url1 | string |  | 
 | url2 | string |  |
 | url3 | string |  | 
 | url4 | string |  | 
 | url5 | string |  |
 | url6 | string |  | 

## `Bookings`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | userId | integer | not null, references `Users` | 
 | spotId | integer | not null, references `Spots` |
 | startDate | dateTime | not null, references `Spots` |
 | endDate | dateTime | not null, references `Spots` |

## `favorites`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | userId | integer | not null, references `Users` | 
 | spotId | integer | not null, references `Spots` |
