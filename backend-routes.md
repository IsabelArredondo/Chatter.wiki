# User
___________________

## Authenticate 
/api/auth/

## POST login 
/api/auth/login

## Log Out
/api/auth/logout

## Post Sign Up
/api/auth/signup






# Thoughts
___________________

## GET all Toughts    
/api/Toughts


## GET all Toughts of current user
/api/Toughts/user


## GET all Toughts by user id    
/api/Toughts/:userId


## POST, create a post   
/api/Toughts/post


## PUT edit a post
/api/Toughts/edit/post/:post_id


## DELETE a post
/api/Toughts/delete/post/:post_id








# Comments 
___________________

## GET all Comments
/api/Comments/all


## GET all Comments by post id
/api/posts/:post_id/Comments


## POST, create a Comments by post id
/api/post/:post_id1/Comments


## PUT, update a Comment
/api/Comments/:id


## DELETE a Comment
/api/Comments/:id