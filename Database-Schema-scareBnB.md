## `Users`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | firstName | string | not null, min: 3, max: 50 | 
 | lastName | string | not null, min: 3, max: 50 | 
 | userName | string | not null, unique, min: 3, max: 30 | 
 | email | string | not null, unique, min: 3, max: 255 | 
 | profileImageUrl | string |  | 
 | hashed_password | string | not null | 

## `Places`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | userId | integer | not null, references `Users` |
 | address | string | not null, unique |
 | zipcode | integer | not null |
 | city | string | not null, min: 3, max: 85 |
 | state | string | not null, min: 3, max: 60 |
 | country | string | not null, min: 3, max: 60 |  
 | price | decimal | not null |  
 | rating | small integer |  |  

## `Images`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | placeId | integer | not null, references `Places` | 
 | images | images |  | 

## `Bookings`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | userId | integer | not null, references `Users` | 
 | placeId | integer | not null, references `Places` |
 | startDate | dateTime | not null |
 | endDate | dateTime | not null |

## `Favorites`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | userId | integer | not null, references `Users` | 
 | placeId | integer | not null, references `Places` |

## `Reviews`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | userId | integer | not null, references `Users` | 
 | placeId | integer | not null, references `Places` |
 | review | text | not null |

![scareBnB - dbdiagram](https://user-images.githubusercontent.com/87240318/156897725-2b7941fe-09b5-4b33-a46e-d118dcd327c8.png)


