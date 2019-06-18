{
  entities: {
    contributions: {
      1: {
        id: 1,
        suggestion_id: null
        transcription_id: 24
        annotation_id: null,
      },
      2: {
        id: 2,
        suggestion_id: null
        transcription_id: null
        annotation_id: 2
      },  
      3: {
        id: 3,
        suggestion_id: 67
        transcription_id: null
        annotation_id: null
      }  
    },
    users: {
      11: {
        id: 11,
        username: "the_one",
        transcriptions: [1, 3],
        suggestions: [2, 7],
        annotations: [26, 68, 43, 12],
        followers: [37, 2, 46, 78, 46],
        following: [23, 57],
        account type: contributor,
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"               
      },
      26: {
        id: 26,
        username: "the_two",
        transcriptions: null
        suggestions: [1],
        annotations: [28, 443, 120],
        followers: [42, 7, 47],
        following: [23, 54, 20, 29, 140],
        account type: editor,
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"               
      },
      40: {
        id: 40,
        username: "the_three",
        transcriptions: [...alot]
        suggestions: [...alot],
        annotations: [...alot],
        followers: [...alot],
        following: [1, 53, 68],
        account type: verified artist,
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"               
      }  
    },
    songs: {
      1: {
        id: 1,
        title: "songy",
        body: "Very long body of song lyrics....",
        artist_id: 26,
        album_id: 40,
        questions: [3, 7, 35, ...],
        comments: [4, 77, 2, ...],
        annotations: [3, 24, 26, ...],
        cover_art: "https://...",
        featuring: "artist guy",
        produced_by: "producer guy",
        transcribers: [3, 7, ...],
        contributors: 450 (annotators),
        views: 468,
        tags: ["hiphop", "rap"]
       }
    },
    annotations {
      1: {
        id: 1, 
        highlight: "part of lyric..",
        annotation: "body of annotation"
      }
    },
    
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    annotation: ["annotation body cannot be blank"],
  },
  session: { currentUserId: 25 }
}