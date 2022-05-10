
![nomzaa_schema](https://user-images.githubusercontent.com/93230276/167665101-5bb743b3-b1ac-4739-a86c-6c3939ce25ad.png)


# **Database Schema**

## `Users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| first_name      | string    | not null                  |
| last_name       | string    | not null                  |
| email           | string    | not null, indexed, unique |
| password        | string    | not null                  |
| merchant_name   | string    | not null                  |
| created_at      | timestamp |                           |
| updated_at      | timestamp |                           |

## `Products`

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| user_id      | integer   | not null, foreign key |
| title        | string    | not null              |
| price        | decimal   | not null              |
| description  | text      | not null              |
| faqs         | text      |                       |
| stock        | int       | not null              |
| img          | text      | not null              |
| developer    | string    | not null              |
| created_at   | timestamp |                       |
| updated_at   | timestamp |                       |

## `Cart`
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| product_id     | int       | not null, foreign key |
| user_id        | integer   | not null, foreign key |
| stock          | int       | not null              |
| purchased      | boolean   | not null              |
| created_at     | timestamp |                       |
| updated_at     | timestamp |                       |

## `Reviews`

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| title          | text      | not null              |
| content        | text      | not null              |
| rating         | int       | not null              |
| product_id     | int       | not null, foreign key |
| user_id        | integer   | not null, foreign key |
| created_at     | timestamp |                       |
| updated_at     | timestamp |                       |

* `product_id` references `Products` table
* `user_id` references `Users` table


## `Order List`

| column name   | data type | details                                     |
|---------------|-----------|---------------------------------------------|
| status        | string    | not null                                            |
| user_id       | integer   | not null, indexed, primary key, foreign key |
| product_id    | integer   | not null, indexed, primary key, foreign key |

* `product_id` references `Products` table
* `user_id` references `Users` table

## `Images`

| column name   | data type | details                                     |
|---------------|-----------|---------------------------------------------|
| id            | integer   |                                             |
| image         | string    | not null                                    |
| user_id       | integer   | not null, indexed, primary key, foreign key |
| product_id    | integer   | not null, indexed, primary key, foreign key |

* `product_id` references `Products` table
* `user_id` references `Users` table
