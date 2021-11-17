`````
{
  entities: {
    brands: {
      1: {
        id: 1,
        body: "Disney"
      },
      2: {
        id: 2,
        body: "Pixar"
      },
      3: {
        id: 3,
        body: "Marvel"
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
           title: "The Little Mermaid",
           brandId: 1
        }, 
        2: {
           id: 2, 
           title: "Monsters Inc",
           brandId: 2
        },
        3: {
           id: 3, 
           title: "Avengers: Infinity War",
           themeId: 3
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