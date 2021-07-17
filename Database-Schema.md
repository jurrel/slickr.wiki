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

### Sequelize Associations
* hasMany `Albums`
* hasMany  `Comments`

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
### Sequelize Associations
* belongsTo `Albums`
* hasMany `Comments`
* belongsTo `User`
*


## Albums
| column        | data type     | details              |
| ------------- | ------------- |----------------------|
|id             | integer       | not null, primary key|
|userId         | integer       | not null             |
|title          | varchar       | not null             |
|description    | text          |                      |
|createdAt      | datetime      | not null             |
|updatedAt      | datetime      | not null             |

### Sequelize Associations
* belongsToMany `Photo`
* belongsTo `User`


## comments 

 Column Name  |   Data Type   |    Details 
------------- | ------------- | -------------
id            | int           | not null, primary key
description   | varchar       | not null
userId        | int           | not null
photoId       | int           | not null

### Sequelize Associations
* belongsTo `User`
* belongsTo `Photo`


## tags

 Column Name  |   Data Type   |    Details 
------------- | ------------- | -------------
id            | int           | not null, primary key
name          | varchar       | not null, unique 

### Sequelize Associations
* belongsToMany `Photos`

## manyTags

 Column Name  |   Data Type   |    Details 
------------- | ------------- | -------------
id            | int           | not null, primary key
tagId         | int           | not null 
photoId       | int           | not null

## Location

 Column Name  |   Data Type   |    Details 
------------- | ------------- | -------------
id            | int           | not null, primary key
city          | latitude      | not null 
country       | longitude     | not null
### Sequelize Associations
* hasMany `Photos`
