
# Users: 
 Column Name         |type   |    detail   |
|---------------------|:-------:|:-----:|
 `username`          |string| null_false |
`session_token`      |string | null_false |
  `password_digest`   |string | null_false |

### Add Index: username, session_token unique: true

# Projects
  Column Name           |type   | details  |
|---------------------|:-------:|:-----:|
  `uploaded_user_id`   |integer| null_false |
 `downloaded_user_ids` |integer| null_false |
`title`               |string | null_false |
 `body`                 |string | null_false |
`category`             | string| null_false |
`category_id`          | integer| null_false |

# Categories
  Column Name       |type   | details |                                           
|------------------|:-----:|:---------:|
  `title`            |string| null_false |
  `description`      |string| null_false |
  `user_id`          |integer| null_false |


# Classes
  Column Name        |type   |   details  |
|-------------------|:-------:|:--------:|
  `title`             |string| null_false |
  `description`       |string| null_false |
  `category_id`       |integer| null_false |
  `instructor_id`     | integer| null_false |
  `student_id`        | integer|           |
  






