`````
{
  entities: {
    themes: {
      1: {
        id: 1,
        body: "Disney"
      },
      2: {
        id: 2,
        body: "Marvel"
      },
      3: {
        id: 3,
        body: "Star Wars"
      }
    },
    users: {
      11: {
        id: 11,
        username: "Hercules",       
      },
      25: {
        id: 25,
        username: "Scarlet_Witch",
        imgUrl: "https://64.media.tumblr.com/80811acd605f8602ee7e08496b6e3909/bf85c3e978676939-cb/s1280x1920/82036717f76fe214b77350898d17ce5ce38cf3b4.jpg"
      }
    },
    movies: {
        1: {
           id: 1, 
           userId: "Cinderella",
           themeId: 1
        }, 
        2: {
           id: 2, 
           userId: "Avengers: Infinity War",
           themeId: 2
        },
        3: {
           id: 3, 
           userId: "Rogue One",
           themeId: 3
        }
    }
  },
  comments: {
        1: {
           id: 1, 
           commentId: "First",
           userId: 1,
           movieId: 1
        }, 
        2: {
           id: 2, 
           commentId: "I cried when they lost!",
           userId: 2,
           moviedId: 2
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    commentForm: ["Comment cannot be blank"],
  },
  session: { currentUserId: 25 }
}
`````