# Schema: 

  Users:           |type   |
|---------------------|:-------:|
  id                |integer|
  saved projects    |integer|
  uploaded projects |integer|
  username          |string|
session_token      |string |
  password_digest   |string |

### Add Index: username, session_token unique: true

  Projects:          |type   |
|---------------------|:-------:|
  id                |integer|
  uploaded_user_id   |integer|
 downloaded_user_ids |integer|
title               |string |
 body                 |string |
category             | string|
category_id          | integer|


  Categories:      |type   |                                            
|------------------|:-----:|
  title            |string|
  description      |string|
  user_id          |integer|



  Classes:         |type   |
|-------------------|:-------:|
  title             |string|
  description       |string|
  category_id       |integer|
  instructor_id     | integer|
  student_id        | integer|
  


     



