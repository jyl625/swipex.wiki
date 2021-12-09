# Backend Routes

## API Endpoints

### `users`
* `GET` `/api/users/:id` -returns the information of the user found by id
* `POST` `/api/users/register` -sign up
* `POST` `/api/users/login` -sign in

### `cafeterias`
* `GET` `/api/cafeterias` -return a list of cafeterias
* `GET` `/api/cafeterias/:id` -returns cafeteria by id
* `POST` `/api/restaurants` -create a cafeteria, temporary route for testing

### `sellposts`
* `GET` `/api/sellposts` -return a list of sellposts
* `GET` `/api/sellposts/:id` -returns a sellpost by sellpost id
* `GET` `/api/sellposts/user/:user_id` -returns all sell posts created by the user
* `POST` `/api/sellposts` -creates a sellpost
* `PATCH` `/api/sellposts/:id` -edits a sellpost
* `DELETE` `/api/sellposts/:id` -removes a sellpost

### `exchanges`
* `GET` `/api/exchanges` -returns a list of exchanges
* `GET` `/api/exchanges/:id` -returns a exchange by exchange id
* `GET` `/api/exchanges/cafe/:cafe_id` -returns exchanges of sellpost in a specific cafe
* `POST` `/api/exchanges` -creates a exchange, upon successful save, change the corresponding sellpost open to false

### `conversations`
* `GET` `/api/conversations` -returns a list of conversations, temp route for testing
* `GET` `/api/conversations/:id` -returns a conversation by conversation id
* `GET` `/api/conversations/user/:user_id` -returns a list of conversations of specific user by user_id
* `GET` `/api/conversations/:id` -returns a conversation by conversation id
* `GET` `/api/conversations/user/:user_id` -returns a list of conversations of specific user by user_id
* `GET` `/api/conversations/user/:user_id/deal` -returns a list of conversations of specific user by user_id that a deal was made
* `GET` `/api/conversations/user/:user_id/nodeal` -returns a list of conversations of specific user by user_id that no deal was made
* `POST` `/api/conversations` -create a new conversation 
* `DELETE` `/api/conversations/:id` -removes a conversation


### `comments`
* `GET` `/api/comments` -returns a list of comments, temp route for testing
* `GET` `/api/comments/:id` -returns a comment by comment id
* `POST` `/api/comments` -create a new conversation, upon successful save, added to conversation subobject of comments
