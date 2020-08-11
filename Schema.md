## `Users`
| **Name**          | **Data Type** |**Details**                |
| ------------------|:-------------:| -------------------------:|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |


## `FoodItem`
| **Name**          | **Data Type** |**Details**  |
| ------------------|:-------------:| -----:|
| `id`              | integer       | not null, primary key |
| `name`            | string        | not null, indexed, unique |
| `price`           | integer       | not null |
| `image_url`       | string        | not null |
| `description`     | string        | not null |