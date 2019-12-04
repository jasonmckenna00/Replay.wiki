### entities
    users: {
        6: {
            id: 6,
            username: houtiout,
            postedVideos: [1,2],
            authoredComments: [1,4]
        },
        
        12: {
            id: 12,
            username: nimistla,
            postedVideos: [3],
            authoredComments: [5]
        },
        
        13: {
            id: 13,
            username: scrousit,
            postedVideos: [4],
            authoredComments: [2,3]
        }
    },
    

    videos:{  
      1: {
        id: 1,
        posterId: 6,
        title: 'ultimate showdown',
        description: 'Good guys, bad guys, and explosions',
        url: 'ultimate_showdown.mp4',
        commentIds: [2]
      },

      2: {
        id: 2,
        posterId: 6,
        title: 'end of the world',
        description: 'what will happen when the world ends',
        url: 'end_of_the_world.mp4'
        commentIds: [3,4]
      },

      3: {
        id: 3,
        posterId: 12,
        title: 'charlie the unicorn',
        description: 'lets go on an adventure charlie',
        url: 'charlie_the_unicorn.mp4'
        commentIds: [1]
      },

      4: {
        id: 4,
        posterId: 13,
        title: 'david after dentist',
        description: 'david had a little too much anesthesia',
        url: 'david_after_dentist'
        commentIds: [4]
      }
    },

    comments: {
      1: {
        id: 1
        body: 'hahaha charlie hates these guys',
        posterId: 6
        videoId: 3
        parent_commentId: null,
        child_commentIds:  []
      },

      2: {
        id: 2
        body: 'chuck norris is the best',
        posterId:  13
        videoId: 1
        parent_commentId: null,
        child_commentIds: []
      },

      3: {
        id: 3 
        body: 'le its the end of the world!!',
        posterId: 13
        videoId: 2
        parent_commentId: null,
        child_commentIds: [4]
      },

      4: {
        id: 4
        body: 'this made me lol',
        posterId: 6
        videoId: 2
        parent_commentId: 3,
        child_commentIds: []
      },

      5: {
        id: 5
        body: 'i remember when this released',
        posterId: 12
        videoId: 4
        parent_commentId: null
        child_commentIds: []
      }
    },

    likes: {
      1: {
        id: 1
        userId: 12
        videoId: 1
        commentId: null
      },

      2: {
        id: 2
        userId: 6
        videoId: 2
        commentId: 3
      },

      3: {
        id: 3
        userId: 12
        videoId: 3
        commentId: 4
      },
    }
 
### UI

    ui: {
    loading: true/false
    videoPreview: true/false
    }
### Errors
    errors: {
      login: ['invalid login']
      videoForm: ['cannot leave url blank','cannot leave description blank', 'cannot leave title blank',  ]
      commentForm: ['cannot leave body blank']
      badRoute: ['this route you are looking for doesn't exist]
    }

### Session
  session: { currentUser: 13}



