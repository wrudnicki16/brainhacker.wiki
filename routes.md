# Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `decks`
* `GET /api/decks` - returns relevant decks (filtered by data/params)
* `GET /api/decks/:id` - returns a deck
* `POST /api/decks` - creates a deck
* `DELETE /api/decks/:id` - remove a deck
* `PATCH /api/decks/:id` - edit a deck **** (To be implemented after card animation) ****
### `cards`
* `GET /api/decks/:deckId/cards` - returns relevant cards (filtered by data/params)
* `GET /api/cards/:id` - returns a card
* `POST /api/cards` - creates a card
* `PATCH /api/cards/:id` - edit a card
* `DELETE /api/cards/:id` - remove a card 
### `conf`
* `POST /api/cards/:cardId/conf` - rate confidence of a card (keeps history with more posts)
## Frontend Routes
* `/login`
* `/signup`
* `/decks` - deck index, homepage (show first deck too?)
* `/decks/new` - create a new deck
* `/decks/:deckId` - deck show
* `/study/:deckId` - study deck
* `/search`
* `/decks/:deckId/edit` - edit deck (implement after card animation)