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
    * `NavButtonsContainer` + `NavButtons` (static)
      
## Deck
* DeckIndexSidebarContainer + DeckIndexSidebar
  * Route: `/#/dashboard` (might not need this here)
  * State: `decks`
  * Components:
    * `DeckIndexItem`
      * State: `decks[:id]`, `users[:id]`, `ui`
* `DeckShowContainer` + `DeckShow`
  * Route: `/#/decks/:deckId`
  * State: `decks[:id]`, `users[:id]`, `ui` (ui for modals and communication between different sections on the screen)
  * Components:
    * `DeckHeader`
      * `DeckSubject` (static button)
      * `DeckProgress` (inherits progress props from deck)
    * `Cards`
      * `CardsHeader`
        * State: `decks[:id]` (changing deck, so needs this)
      * `CardsTable`
        * `CardsRow`

* `DeckFormContainer` + `DeckForm`
  * Route: `/#/decks/new`
  * State: `errors.deckForm`, `decks`

## Study
* `StudyShowContainer` + `StudyShow`
  * Route: `/#/study/:deckId`
  * State: `decks[:id]`, `users[:id]`, `cards[:id]`, `ui` (do we need ui here?)
  * Components:
    * `StudySidebarContainer` + `StudySideBar
    * `StudyCardContainer` + `StudyCard`
    * `StudyButtonsContainer` + `StudyButtons`
      * State: `decks[:id]`, `cards[:id]`, `ui` (might not need ui if the study show container wraps everything?) 

## Session
* `SessionFormContainer` + `SessionForm`
  * Route: `/#/login` and `/#/signup`
  * State: `errors.login`

## DeckSearch
* `DeckSearchIndexContainer` + `DeckSearchIndex`
  * Route `/#/search`
  * State `ui`
  * Components:
    * `DeckSearchIndexItem`
    * State: none (will be made with separate ajax)

## Bonus
* `TagIndex`
  * State: `tags`
    * Components:
      * `TagIndexItem`
        * State: `decks[:id]`, `ui` (for search right?)

* `DeckEditFormContainer` + `DeckEditForm`
  * Route: `/#/decks/:deckId/edit`
  * State: `errors.deckEditForm`, `decks[:id]` (title must still exist, so keeping errors for now)