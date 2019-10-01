```
{
  entities: {
    users: {
      5: {
        id: 5,
        first_last_name: "christopher_nolan",
        email: "supermansucks@aol.com",
        created_video_Ids: [1, 3],        
      },
      7: {
        id: 7,
        first_last_name: "francis_ford_coppola",
        email: "thegodfather@aol.com",
        created_video_Ids: [2],
          }
    },

    videos: {
      1: {
        id: 1,
        title: "watery waterfalls",
        description: "this video shows how waterfalls can be extremely watery",
        videoUrl: "http://s3-myregion.amazonaws.com/example-myawsbucket/video_1",
        creatorId: 5,
      },
      2: {
        id: 2,
        title: "crossing oceans of time",
        description: "Video of me trying to cross the ocean. It took a long time",
        videoUrl: "http://s3-myregion.amazonaws.com/example-myawsbucket/video_2",
        creatorId: 7,
      },
      3: {
        id: 3,
        title: "Swimming in Gowanus",
        description: "Don’t let people tell you these canals are not clean!",
        videoUrl: "http://s3-myregion.amazonaws.com/example-myawsbucket/video_3",
        creatorId: 5,
      }
    },

    videoLikes: {
      14: {
        likerId: 7,
        videoId: 1,
      },
      15: {
        likerId: 7,
        videoId: 1,
      },
      16: {
        likerId: 5,
        videoId: 3,
      },
	17: {
        likerId: 5,
        videoId: 2,
      }
   },

    videoComments: {
      21: {
        userId: 7,
        videoId: 1,
	body: “This could be the best waterfall video ever.”,
      },
      22: {
        userId: 7,
        videoId: 1,
        body: “I THOUGHT I know what a great water video was, but then I saw this one....”,
      },
      23: {
        userId: 5,
        videoId: 3,
        body: “So much water!”,
      }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect email/password combination"],
    videoForm: ["Video title and description cannot be blank. You have failed to please Swimeo."],
  },
  session: { currentUserId: 7 }
}
```