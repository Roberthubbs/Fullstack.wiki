

  Users:           |type   |    detail   |
|---------------------|:-------:|:-----:|
  username          |string| null_false |
session_token      |string | null_false |
  password_digest   |string | null_false |

### Add Index: username, session_token unique: true

  Projects:          |type   | details  |
|---------------------|:-------:|:-----:|
  uploaded_user_id   |integer| null_false |
 downloaded_user_ids |integer| null_false |
title               |string | null_false |
 body                 |string | null_false |
category             | string| null_false |
category_id          | integer| null_false |


  Categories:      |type   | details |                                           
|------------------|:-----:|:---------:|
  title            |string| null_false |
  description      |string| null_false |
  user_id          |integer| null_false |



  Classes:         |type   |   details  |
|-------------------|:-------:|:--------:|
  title             |string| null_false |
  description       |string| null_false |
  category_id       |integer| null_false |
  instructor_id     | integer| null_false |
  student_id        | integer|           |
  

 saved projects    |integer| null_false |
 uploaded projects |integer| null_false |
user_id            |      |
  media           |      |



