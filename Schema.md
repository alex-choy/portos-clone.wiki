## `users`
| **Name**          | **Data Type** |**Details**                |
| ------------------|:-------------:| -------------------------:|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |


## `foodItem`
| **Name**          | **Data Type** |**Details**  |
| ------------------|:-------------:| -----:|
| `id`              | integer       | not null, primary key |
| `name`            | string        | not null, indexed, unique |
| `price`           | integer       | not null |
| `image_url`       | string        | not null |
| `description`     | string        | not null |
association to a shopping cart? is it a session?


## `favorites`
| **Name**          | **Data Type** |**Details**  |
| ------------------|:-------------:| -----:|
| `id`              | integer       | not null, primary key |
| `name`            | string        | not null, indexed, unique |
| `price`           | integer       | not null |
| `image_url`       | string        | not null |
| `description`     | string        | not null |

