endpoint: GET /polls
takes in a JWT token and returns all polls associated with that token (get all polls that you're subscribed to) 

endpoint: GET /polls/<id>
get poll details  + responsed

endpoint: PATCH /polls/<id>
lets you close a poll by changing the is_closed field. 

endpoint: POST /polls
add a new poll to the db

endpoint: GET /polls/me
get all the polls that you've created.

endpoint: GET /me
return my user detail for the db. 

endpoint: POST /user
create a new user, add a JWT, return it. 

endpoint: GET /users
returns all of the users in the db as well as the current user relationship to them (blank, pending approval, friends)

endpoint: POST /users/follow <id of person you wanna follow>
requests a follow, creates a follow request in db

endpoint: POST  /users/confirm <id of person who requested you>
confirms request if present, updated db

endpoint: GET /users/me/pollees
returns all users subscribed to you 

endpoint: GET /users/me/pollers
returns all users you are subscribed to