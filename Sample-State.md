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
        body: "I'm stuck in a tuba. What is the best way to extricate myself from this situation?",
        author_id: 1,
      },
      25: {
        id: 25,
        title: "Best programming language???"
        body: " Whats best programming language??? I want best thx ",
        author_id: 2
      }
    },
    answers: {
        17: {
          id: 17,
          author_id: 1,
          question_id: 25,
          body: "Best programming language is Rust obviously",
        },
    },
    comments: {
       32: {
         id: 32,
         author_id: 2,
         question_id: null,
         answer_id: 17,
         body: "He doesn't know what he is talking about, there isn't a best language because they are made for different applications."
        },
    },
    votes: {
        1: {
           id: 1, 
           userId: 2,
           question_id: null,
           answer_id: 17,
           comment_id: null,
           value: true,
        },
        5: {
           id: 5, 
           userId: 2,
           question_id: 25,
           answer_id: null,
           comment_id: null,
           value: false,
        },
     tags: {
        1: {
           id: 1,
           name: "javascript"
           },
     },
     question_tags: {
        1: {
           id: 1,
           question_id: 1,
           tag_id: 1,
        },
     },
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  },
  errors: {
    login: ["Incorrect username/password combination"],
    questionForm: ["Question body cannot be blank"],
  },
  session: { currentUserId: 1 }
}
```