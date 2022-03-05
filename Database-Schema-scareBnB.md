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
 | city | string | not null |
 | state | string | not null |
 | country | string | not null |  
 | price | decimal |  |  
 | rating | small integer |  |  

## `Images`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | spotId | integer | not null, references `Spots` | 
 | images | images |  | 

## `Bookings`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | userId | integer | not null, references `Users` | 
 | spotId | integer | not null, references `Spots` |
 | startDate | dateTime | not null, references `Spots` |
 | endDate | dateTime | not null, references `Spots` |

## `Favorites`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | userId | integer | not null, references `Users` | 
 | spotId | integer | not null, references `Spots` |

## `Reviews`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | userId | integer | not null, references `Users` | 
 | spotId | integer | not null, references `Spots` |
 | review | text | not null |

![scareBnB - dbdiagram](https://user-images.githubusercontent.com/87240318/156897478-62e2430d-ef60-4b98-b86e-da0096832810.png)

