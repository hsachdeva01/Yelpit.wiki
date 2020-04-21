Welcome to the Yelp- wiki!

## Users
| Column Name      | DataType      |Info   |
| -------------    |:-------------:| -----:|
| id               | Integer       | Not null, Primary Key |
| first_name       | String        | Not null |
| last_name        | String        | Not null |
| email            | String        | Not null, unique |
| password_digest  | String        | Not null |
| zip_code         | String        | Not null |
| session_token    | String        | Not null, index, unique |
| created_at       | String        | Not null |
| updated_at       | String        | Not null |

1. Users will have many reviews

## Reviews
| Column Name      | DataType      |Info   |
| -------------    |:-------------:| -----:|
| id               | Integer       | Not null, Primary Key |
| body             | Text          | Not null |
| rating           | Integer          | Not null |
| user_id          | Integer     | Not null, Foreign_key, Indexed |
| business_id      | Integer       | Not null, Foreign_key, Indexed |
| created_at       | String        | Not null |
| updated_at       | String        | Not null |

1. Belongs_to a User
2. Belongs_to a Business

## Businesses

| Column Name      | DataType      |Info      |
| -------------    |:-------------:| -----:   |
| id               | Integer       | Not null, Primary Key |
| business_name    | String        | Not null, unique |
| address          | String        | Not null |
| state            | String        | Not null |
| city             | String        | Not null |
| zip_code         | Integer       | Not null |
| phone_number     | Integer       | Not null |
| website          | String        | Not null |
| price_range      | String        | Not null |

1. Businesses will have many reviews

## Categories

| Column Name      | DataType      |Info      |
| -------------    |:-------------:| -----:   |
| id               | Integer       | Not null, Primary Key |
| category_name    | String        | Not null, unique |

