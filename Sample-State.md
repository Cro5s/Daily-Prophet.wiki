# Sample State
```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        name: "Harry Potter",
        username: "TheHP",
        storyIds: [30],
        responseIds: [7]
      },
      2: {
        id: 2,
        name: "Hermione Granger",
        username: "HGranger"
        storyIds: [],
        responseIds: [9]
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
        username: "ImmortalNic",
        storyIds: [21],
        responseIds: []
      }
    },
    stories: {
      18: {
        id: 18,
        title: "Master the art of potions",
        body: "They didn't make me the potions professor for nothing.",
        image: "url goes here if there was a image",
        authorId: 8
      },
      21: {
        id: 21,
        title: "Immortality isn't all you might have wished for",
        body: "You would think that living forever would be a gift, but maybe we were wrong.",
        image: "url goes here if there was a image",
        authorId: 5
      },
      30: {
        id: 30,
        title: "What's a hero without a villain?",
        body: "So after defeating Lord Voldemort what exactly do I do now.",
        image: "url goes here if there was a image",
        authorId: 1
      }
    },
    responses: {
      9: {
        id: 9,
        body: "Don't worry Harry there's way more to life than saving the world!",
        authorId: 2,
        storyId: 30
      },
      7: {
        id: 7,
        body: "I'm sure Lord Voldemort would have no complaints.",
        authorId: 1,
        storyId: 21
      }
    },
    claps: {
      58: {
        id: 58,
        userId: 2,
        storyId: 18
      },
      100: {
        id: 100,
        userId: 5,
        storyId: 18
      },
      60: {
        id: 60,
        userId: 8,
        storyId: 30
      }
    },
    follows: {
      44: {
        id: 44,
        userId: 1,
        followerId: 2
      },
      37: {
        id: 37,
        userId: 2,
        followerId: 1
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    storyForm: ["Story body cannot be blank", "Title cannot be blank"],
  },
  session: { currentUserId: 1 }
}
```