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
        watchlist_movies: [1, 2, 3, 5]
      },
      25: {
        id: 25,
        username: "Scarlet_Witch",
        watchlist_movies: [3, 7, 10, 12],
        imgUrl: "https://64.media.tumblr.com/80811acd605f8602ee7e08496b6e3909/bf85c3e978676939-cb/s1280x1920/82036717f76fe214b77350898d17ce5ce38cf3b4.jpg"
      }
    },
    movies: {
        1: {
           id: 1, 
           title: "The Little Mermaid",
           description: "A mermaid princess longs for a life beyond the ocean.",
           brandId: 1,
           runtime: "80 minutes",
           year: 1989,
           rating: "PG"
        }, 
        2: {
           id: 2, 
           title: "Monsters, Inc",
           description: "A pair of professional scarers have a change of heart when they meet a little girl.",
           brandId: 2,
           runtime: "100 minutes",
           year: 2001,
           rating: "PG"
        },
        3: {
           id: 3, 
           title: "Avengers: Infinity War",
           brandId: 3,
           description: "The fate of the universe is at stake when Thanos searches for the Infinity Stones."
           runtime: "160 minutes",
           year: 2018,
           rating: "PG-13"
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