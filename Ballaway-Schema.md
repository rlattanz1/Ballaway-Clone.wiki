# Postgres Database Schema

## `Users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many reviews` (foreign key author_id 'has many' association)
+ `has_one cart` (foreign key user_id 'has one' association)
+ `has_many products` (foreign key product_id 'has many' through 'cart items' to 'products' association)
+ `has_many reviewed_products` (foreign key product_id 'has many' through 'products' to 'reviews' association)

  
## `Reviews`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | bigint    | not null, primary key          |
| `body`               | string    | not null                       |
| `rating`             | integer   | not null                       |
| `title`              | string    | not null                       |
| `value`              | integer   | not null                       |
| `quality`            | integer   | not null                       |
| `durability`         | integer   | not null                       |
| `author_id`          | bigint    | not null, indexed, foreign key |
| `product_id`         | bigint    | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `author_id` references to_table `users` 
+ `product_id` references to_table `products` 
+  index on `author_id`
+ `belongs_to author` (foreign key user_id with a 'has one' association)
  
## `Products`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `price`           | integer   | not null                       |
| `description`     | text      | not null                       |
| `specs`           | text      | not null                       |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `review_id` references `reviews`
+ index on `[:review_id, :user_id], unique: true`
+ `belongs_to review` (foreign key review_id 'has_many' association)
+ `belongs_to user` (foreign key user_id 'has_many' association)
+ `has_many cart items` (foreign key product_id 'has many' association)


## `CartItems`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `user_id`         | bigint    | not null, indexed, foreign key |
| `product_id`      | bigint    | not null, indexed, foreign key |     
| `price`           | integer   | not null                       |     
| `quantity`        | integer   | not null                       |               
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `product_id` references `products`
+ index on `[:product_id, :user_id], unique: true`
+ `belongs_to products` (foreign key product_id 'has_many' association)
+ `belongs_to user` (foreign key user_id 'has_many' association)