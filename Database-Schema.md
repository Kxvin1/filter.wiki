## Schema of the PostgreSQL database

![DB Schema 2](https://i.imgur.com/PIShtYt.png)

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
| username      | string(80)    |     not null |
| email         | string(3, 30) | unique, not null |
| hashedPassword| string.binary | unique, not null |
| role          | string(20)     | default = "member", not null|
| address      | string(80)     |     nullable |
| lat          | decimal        |     nullable |
| lng          | decimal        |     nullable |

* username, `unique: true`
* email, `unique: true`

***

## `Businesses table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| user_id       | integer       | foreign key |
| name          | string        |   not null |
| address       | string        |   not null |
| zip           | string        |   not null |
| city          | string        |   not null |
| state         | string        |   not null |
| country       | string        |   not null |
| description   | string        |   not null |
| phone_number  | string        |   not null |
| lat           | decimal       |   not null |
| lng           | decimal       |   not null |
| price         | decimal       |   not null |

* `user_id` references `Users` table

***

## `Business_Categories Join table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| business_id   | integer       | foreign key  |
| category_id   | integer       | foreign key  |

* `category_id` references `Categories` table
* `business_id` references `Businesses` table

***

## `Categories table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| category_name | string        | not null  |


***

## `Reviews table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| user_id       | integer       | foreign key |
| business_id   | integer       | foreign key |
| review        | string        |   not null |
| rating        | integer       |   not null |
| date          | integer       |   not null |

* `user_id` references `Users` table
* `business_id` references `Businesses` table

***

## `Images table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| user_id       | integer       | foreign key  |
| business_id   | integer       | foreign key  |
| url           | string       | not null  |

* `user_id` references `Users` table
* `business_id` references `Businesses` table