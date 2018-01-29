# Schema

## `users`
 ```
 id:integer
 username:string
 email:string
 img_url:string
 ```
## `decks`
 ```
 id:integer
 title:string
 user_id:integer
 ```

 ## `cards`
 ```
 id:integer
 deck_id:integer
 ```

 ## `confs`
 ```
 id:integer
 user_id:integer
 card_id:integer
 ```

 ## `tags`
 ```
 id:integer
 tag_name:string
 deck_id:integer
 ```