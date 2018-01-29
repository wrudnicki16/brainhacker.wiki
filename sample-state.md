Issues: 
1. Should a user have an association with his own created decks as well as decks created by other people?
2. Should decks belong to users? Then decks get duplicated for different people.
3. Should confidence ratings belong to a card and user? This seems right.
```
{
  entities: {
    decks: {
      1: {
        id: 1,
        cards: {
          1: {
            id: 1,
            front: "question",
            back: "answer",
            confidence: 5
          },
          2: {
            ...
          }
        }
        user_id: 3
      }
    }
    users: {
      1: {
        id: 1,
        username: "guest",
        img_url: "_______"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    deckForm: ["Deck title cannot be blank"]
  },
  session: {
    id: 22,
    username: "guest",
    img_url: "_______"
  }
  
}
```