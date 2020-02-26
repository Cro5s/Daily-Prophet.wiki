# Sample State
```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        name: "Harry Potter",
        username: "TheHP",
        storyIds: [],
        responseIds: [7]
      },
      2: {
        id: 2,
        name: "Hermione Granger",
        username: "HGranger"
      },
      8: {
        id: 8,
        name: "Serverus Snape",
        username: "HalfBloodPrince",
        storyIds: [18],
        responseIds: []
      },
      5: {
        id: 5,
        name: "Nicolas Flamel",
        username: "ImmortalNic"
      }
    },
    stories: {
      18: {
        id: 18,
        title: "Master the art of potions",
        body: "They didn't make me the potions proffesor for nothing.",
        image: "url goes here if there was a image",
        author_id: 8
      },
      21: {
        id: 21,
        title: "Immortality isn't all you might have wished for",
        body: "You would think that living forever would be a gift, but maybe we were wrong.",
        image: "url goes here if there was a image",
        author_id: 5
      },
      30: {
        id: 30,
        title: "What's a hero without a villian?",
        body: "So after defeating Lord Voldemort what exactly do I do now.",
        image: "url goes here if there was a image",
        author_id: 1
      }
    },
    responses: {
      9: {
        id: 9,
        body: "Don't worry Harry there's way more to life than saving the world!",
        author_id: 2,
        story_id: 30
      },
      7: {
        id: 7,
        body: "I'm sure Lord Voldemort would have no complaints.",
        author_id: 1,
        story_id: 21
      }
    },
    claps: {
      58: {
        id: 58,
        user_id: 2,
        story_id: 18
      },
      100: {
        id: 100,
        user_id: 5,
        story_id: 18
      },
      60: {
        id: 60,
        user_id: 8,
        story_id: 30
      }
    },
    follows: {
      44: {
        id: 44,
        user_id: 1,
        follower_id: 2
      },
      37: {
        id: 37,
        user_id: 2,
        follower_id: 1
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    storyForm: ["Story body cannot be blank", "Title cannot be blank"],
    responseForm: ["Response cannot be blank"]
  },
  session: { currentUserId: 1 }
}
```