Welcome to the Yelpit- wiki!

## users
| Column Name      | DataType      |Info   |
| -------------    |:-------------:| -----:|
| id               | Integer       | Not null, Primary Key |
| first_name       | String        | Not null |
| last_name        | String        | Not null |
| email            | String        | Not null, index, unique |
| password_digest  | String        | Not null |
| zip_code         | Integer       | Not null |
| birthday         | Date          |          |
| session_token    | String        | Not null, index, unique |
| created_at       | String        | Not null |
| updated_at       | String        | Not null |

* users will have many reviews

## reviews
| Column Name      | DataType      |Info   |
| -------------    |:-------------:| -----:|
| id               | Integer       | Not null, Primary Key |
| body             | Text          | Not null |
| rating           | Integer          | Not null |
| user_id          | Integer     | Not null, Foreign_key, Indexed |
| business_id      | Integer       | Not null, Foreign_key, Indexed |
| created_at       | String        | Not null |
| updated_at       | String        | Not null |

* belongs_to a user
* belongs_to a business

## businesses

| Column Name      | DataType      |Info      |
| -------------    |:-------------:| -----:   |
| id               | Integer       | Not null, Primary Key |
| name             | String        | Not null, unique |
| address          | String        | Not null |
| state            | String        | Not null |
| city             | String        | Not null |
| zip_code         | Integer       | Not null |
| phone_number     | Integer       | Not null |
| website          | String        | Not null |
| price_range      | String        | Not null |
| business_hours   | String        | Not null |
| latitude         | Float         | Not null |
| longitude        | Float         | Not null |

* businesses will have many reviews
* has_many categories

## categories

| Column Name      | DataType      |Info      |
| -------------    |:-------------:| -----:   |
| id               | Integer       | Not null, Primary Key |
| category_name    | String        | Not null, unique |

* has_many businesses

## business_categories 

| Column Name      | DataType      |Info      |
| -------------    |:-------------:| -----:   |
| id               | Integer       | Not null, Primary Key |
| category_id      | Integer       | Not null |
| business_id      | Integer       | Not null |

* belongs_to business
* belongs_to category


