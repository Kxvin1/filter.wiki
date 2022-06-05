Schema of the PostgreSQL database

![DB Schema 2](https://i.imgur.com/2uGPGT5.png)

***

## Database Relationships

``` diff
+ Users Table
  - One to Many: User hasMany Businesses (fk: userId)
  - One to Many: User hasMany Images (fk: userId)
  - One to Many: User hasMany Reviews (fk: userId)

+ Businesses Table
  - Many to One: Businesses belongsTo User (fk: user_id)
  - One to Many: Business hasMany Images (fk: business_id)
  - One to Many: Business hasMany Categories (fk: business_id)
  - One to Many: Business hasMany Reviews (fk: business_id)

- Business_Categories Table
  - Join Table
  - Many to Many: Business_Categories belongsTo Businesses (fk: business_id)
  - Many to Many: Business_Categories belongsTo Categories (fk: category_id)

+ Categories Table
  - n/a

+ Reviews Table
  - Many to One: Reviews belongsTo User (fk: user_id)
  - Many to One: Reviews belongsTo Businesses (fk: business_id)

+ Images Table
  - Many to One: Images belongsTo Business (fk: business_id)
  - Many to One: Images belongsTo User (fk: user_id)

```

***

## `Users table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| first_name    | string(80)    |     not null |
| last_name    | string(80)    |     not null |
| address      | string(80)    |     nullable |
| lat          | decimal       |     nullable |
| lng          | decimal       |     nullable |
| email         | string(3, 30)    | unique, not null |
| hashedPassword| string.binary | unique, not null |

* username, `unique: true`
* email, `unique: true`

***

## `Spots table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| userId        | integer       | foreign key |
| name          | string        |   not null |
| description   | string        |   not null |
| address       | string        |   not null |
| city          | string        |   not null |
| state         | string        |   not null |
| country       | string        |   not null |
| lat           | decimal       |   not null |
| lng           | decimal       |   not null |
| price         | decimal       |   not null |

* `userId` references `Users` table

***

## `Bookings table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| userId        | integer       | foreign key  |
| spotId        | integer       | foreign key  |
| check_in      | datetime      | not null  |
| check_out     | datetime      | not null  |

* `userId` references `Users` table
* `spotId` references `Spots` table

***

## `Reviews table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| userId        | integer       | foreign key |
| spotId        | integer       | foreign key |
| comment       | string        |   not null |
| cleanliness   | integer       |   not null |
| location      | integer       |   not null |
| value         | integer       |   not null |
| date          | integer       |   not null |
* `userId` references `Users` table
* `spotId` references `Spots` table

***

## `Images table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| spotId        | integer       | foreign key  |
| url           | string       | not null  |

* `spotId` references `Spots` table

***

## `Wishlists table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| userId        | integer       | foreign key  |
| spotId       | integer       | foreign key  |
* `userId` references `Users` table
* `spotId` references `Spots` table