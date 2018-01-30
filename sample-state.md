Issues: 
1. Do I need to include every foreign key in the state of every entity? Which can I leave out and not have to worry about?
2. Similarly, do I need a conf entity in my state shape that just holds a bunch of foreign keys for each? Why is that helpful?
```
{
  entities: {
    decks: {
      1: {
        id: 1,
        card_ids {
          [1, 2, 5]
        }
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