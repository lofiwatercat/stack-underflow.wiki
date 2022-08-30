# State
---
```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "unjammylammy",
        email: "musicjimjim@hotmail.com
      },
      2: {
        id: 2,
        username: "septemberRain",
        email: "fallSounds@yahoo.com
      },
    questions: {
      11: {
        id: 11,
        title: "How to get my head out of a tuba",
        body: "I'm stuck in a tuba. What is the best way to extricate myself from this situation?"
        author_id: 1
      },
      25: {
        id: 25,
        title: "Best programming language???"
        body: " Whats best programming language??? I want best thx "
        author_id: 2
      }
    },
    comments: {
        17: {
          id: 17,
          body: "Best programming language is Rust obviously",
          author_id: 1,
          question_id: 25,
          parent_comment_id: null
        },
        19: {
          id: 19,
          body: "He doesn't know what he is talking about, there isn't a best language because they are made for different applications."
          author_id: 2,
          question_id: 25,
          parent_comment-id: 17
    votes: {
        1: {
           id: 1, 
           userId: 2,
           post_id: 1
        },
        2: {
           id: 2,
           userId: 2,
           comment_id: 19
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    questionForm: ["Question body cannot be blank"],
  },
  session: { currentUserId: 1 }
}
```