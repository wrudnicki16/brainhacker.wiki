Issues: 
1. No foreign key for decks, have selectors instead - Object.values(cards).filter(where deck_id = 1)
```
{
  entities: {
    decks: {
      1: {
        id: 1,
        creator_id: 3
      }
    }
    users: {
      1: {
        id: 1,
        username: "guest",
        img_url: "_______"
      }
    }
    cards: {
      1: {
        id: 1,
        front: "question",
        back: "answer",
        confidence: 5,
        deck_id: 1
      },
      2: {
        ...
      },
      5: {
        ...
      }
    },
    confs: {
      1: {
        id: 1,
        user_id: 1,
        card_id: 5,
        deck_id: 1
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    deckForm: ["Deck title cannot be blank"],
    deckEditForm: ["Deck title cannot be blank"]
  },
  session: {
    id: 22,
    username: "guest",
    img_url: "_______"
  }
  
}
```