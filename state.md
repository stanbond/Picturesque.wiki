{  
  entities: {  
    post: {  
      1: {  
        id: 1,  
        caption: "Hello World",  
        authorId: 1,  
      },  
      2: {  
        id: 2,  
        caption: "Sup World",  
        authorId: 2,  
      },  
      3: {  
        id: 3,  
        caption: "Bonjour World",  
        authorId: 1,  
      },
      4: {  
        id: 4,  
        caption: "Aye",  
        authorId: 3,  
      }  
    },  
    users: {  
      1: {
        id: 1,
        username: "Steve",
        authoredPostIds: [1, 3],        
      },
      2: {
        id: 2,
        username: "Bill",
        authoredChirpIds: [2]
      },
      3: {
        id: 3,
        username: "Elon",
        authoredChirpIds: [4]
      }
    },
    postLikes: {
      10: {
        likerId: 11,
        postId: 1,
      },
      11: {
        likerId: 25,
        postId: 1,
      },
      12: {
        likerId: 25,
        postId: 3,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    postForm: ["Cannot be blank"],
  },
  session: { currentUserId: 25 }
}