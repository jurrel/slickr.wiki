# Data Schema 

## Users
| column        | data type     | details              |
| ------------- | ------------- |----------------------|
| id            | integer       | not null, primary key|        
|firstName      | string        | not null             |
|lastName       | string        | not null             |
| userName      | varchar       | not null, unique     |
| email         | varchar       | not null, unique     |
|hashedPassword | varchar       | not null             |
|createdAt      | datetime      | not null             |
|updatedAt      | datetime      | not null             |

## Photos
| column        | data type     | details              |
| ------------- | ------------- |----------------------|
|id             | integer       | not null, primary key|
|userId         | integer       | not null             |
|caption        | text          | varchar              |
|albumid        | integer       | not null             |
|imageUrl       | varchar       | not null             |
|createdAt      | datetime      | not null             |
|updatedAt      | datetime      | not null             |

## Albums
| column        | data type     | details              |
| ------------- | ------------- |----------------------|
|id             | integer       | not null, primary key|
|userId         | integer       | not null             |
|title          | text          | varchar              |
|description    | text          |                      |
|createdAt      | datetime      | not null             |
|updatedAt      | datetime      | not null             |

## comments 

 Column Name  |   Data Type   |    Details 
------------- | ------------- | -------------
id            | int           | not null, primary key
description   | varchar       | not null
userId        | int           | not null
commentLikes  | int           | not null
postId        | int           | not null


## tags

 Column Name  |   Data Type   |    Details 
------------- | ------------- | -------------
id            | int           | not null, primary key
name          | varchar       | not null, unique 


## manyTags

 Column Name  |   Data Type   |    Details 
------------- | ------------- | -------------
id            | int           | not null, primary key
tagId         | int           | not null 
postId        | int           | not null

