# Schema: 

  Users:           |type   |
|---------------------|:-------:|
  id                |integer|
  saved projects    |integer|
  uploaded projects |integer|
session_token      |string |
  password_digest   |string |

## * Projects: 
### 1. uploaded_user_id
### 2. downloaded_user_ids
### 3. title
### 4. body 
### 5. category
### 6. category_id

  Projects:          |type   |
|---------------------|:-------:|
  id                |integer|
  uploaded_user_id   |integer|
 downloaded_user_ids |integer|
title               |string |
 body                 |string |
category             | string|
category_id          | integer|

## * Categories: 
### 1. title
### 2. description  
### 3. user_id

## * Classes: 
### 1. title
### 2. description  
### 3. category_id
### 4. instructor_id
### 5. student_id

  


     


***

***
