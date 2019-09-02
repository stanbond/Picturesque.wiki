{  
  entities: {  
    post: {  
      1: {  
        id: 1,  
        photoURL: "/url",
        dateCreated: (date),
        caption: "Hello World",  
        authorId: 1,
        commentIds: [11],
        likerIds: [2]  
      },  
      2: {  
        id: 2,  
        photoURL: "/url",
        dateCreated: (date),
        caption: "Sup World",  
        authorId: 2, 
        commentIds: [3],
        likerIds: [31] 
      },  
      3: {  
        id: 3,  
        caption: "Bonjour World",  
        photoURL: "/url",
        dateCreated: (date),
        authorId: 1,
        commentIds: [23],
        likerIds: [12]  
      },
      4: {  
        id: 4,  
        caption: "Aye", 
        photoURL: "/url",
        dateCreated: (date), 
        authorId: 3,
        commentIds: [2],
        likerIds: [22]  
      }  
    },  
    users: {  
      1: {
        id: 1,
        username: "Steve",
        authoredPostIds: [1, 3],
        followerIds: [],
        followingIds: []         
      },
      2: {
        id: 2,
        username: "Bill",
        authoredChirpIds: [2],
        followerIds: [],
        followingIds: [] 
      },
      3: {
        id: 3,
        username: "Elon",
        authoredChirpIds: [4],
        followerIds: [],
        followingIds: [] 
      }
    },
    postLikes: {
      10: {
        likerId: 11,
        postId: 1,
      },
      11: {
        likerId: 25,
        postId: 2,
      },
      12: {
        likerId: 25,
        postId: 3,
      },
    },
    photoComments: {
      10: {
         body: "here is a comment",
         commenterId: 11,
         photoId: 1,
         likerId: []
      },
      11: {
        body: "here is another comment",
        commenterId: 25,
        photoId: 1,
        likerId: []
      },
      12: {
        body: "i love comments",
        commenterId: 25,
        photoId: 3,
        likerId: [] 
      },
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