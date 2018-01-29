# React Component Hierarchy
## Functional Component Hierarchy
* `Root`
  * `App`
    * `Nav Bar`
    * `Main Page`
## Nav Bar
* `NavBar`
  * Components
    * `SessionButtonsContainer` + `SessionButtons`
      * State: `session`
    * `NavButtonsContainer` + `NavButtons`
      * state needed??
      
## Deck
* DeckIndexContainer + DeckIndex
  * Route: `/#/dashboard`
  * State: decks
  * Components:
    * `DeckIndexItem`
      * State: `decks[:id]`, `users[:id]`, `ui`
* `DeckShowContainer` + `DeckShow`
  * Route: `/#/decks/:deckId`
  * State: `decks[:id]`, `users[:id]`, `ui`
  * Components:
    * `DeckHeader`
      * `DeckSubject`
        * (Do buttons need state?)
      * `DeckProgress`
      * `DeckTags`
        * State: (new tags being made ??? probably need a tag item or something here) 
        * Components:
          * DeckTagItem (?)
    * `DeckCards`
      * `CardsHeader`
      * `CardsTable`
        * `CardsRow`

* `DeckFormContainer` + `DeckForm`
  * Route: `/#/decks/new`
  * State: `errors.deckForm`

## Study
* `StudyShowContainer` + StudyShow`
  * Route: `/#/study/:deckId`
  * State: `decks[:id]`, `users[:id]`, `ui`
* `StudyButtonsContainer` + `StudyButtons`
  * State:
......



## Session
* `SessionFormContainer` + `SessionForm`
  * Route: `/#/login` and `/#/signup
  * State: `errors.login`

## DeckSearch
* `DeckSearchIndexContainer` + `DeckSearchIndex`
  * Route `/#/`
  * State `ui`
  * Components:
    * DeckSearchIndexItem
    * State: none (will be made with separate ajax)