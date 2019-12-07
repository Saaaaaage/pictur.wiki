```
{
  entities: {
    posts: {
      1: {
        id: 1,
        title: "My rad cat",
        userId: 100,
	upvotes: 92843,
	downvotes: 87,
	uploads: [50, 51],
	tags: [1, 2, 3],
	views: 8273459028,
	currentUsersVote: 1, <------?????
	comments: [30, 31]
	createdAt: 1092387410239
      },
      2: {
        id: 2,
        title: "My other rad cat",
        userId: 100,
        upvotes: 5,
        downvotes: 245,
        uploads: [51], <----- images can be uploaded to multiple posts
        tags: [3],
        views: 34568,
        currentUsersVote: -1, <--------??????
        comments: []
        createdAt: 23467324783
      }
    },
    comments: {
	  30: {
		id: 30,
		body: "This is a top level comment",
		userId: 101,
		parentId: null,
		childIds: [31],
		upvotes: 2345,
		downvotes: 23,
		currentUsersVote: null,
		createdAt: 12934857029
	  },
	  31: {
		id: 31,
		body: "This is a child comment",
		userId: 100,
		parentId: 30,
		childIds: null,
		upvotes: 76,
		downvotes: 5,
		currentUsersVote: 1,
		createdAt: 25625724
	  }
	},
    users: {
      100: {
        id: 100,
        username: "jimmothy",
        posts: [1,2],
	comments: [31],
	uploads: [50, 51]
      },
      101: {
        id: 25,
        username: "susanathan",
        posts: [],
	comments: [30],
	uploads: [52] <----- images can be uploaded without posting, and posted later
      }
    },
    uploads: {
      50: {
        id: 50,
	path: "some/kinda/asset/path",
	description: "Sleeping in the sun"
      },
      51: {
        id: 51,
	path: "some/kinda/asset/path2",
	description: "This is a repost"
      },
      52: {
        id: 52,
	path: "some/kinda/asset/path3",
	description: "A hidden post!"
      },
    },
    tags: {
	  1: {
	    id: 1,
	    name: "aww",
	    posts: [1]
	  },
	  2: {
	    id: 2,
	    name: "cat",
	    posts: [1]
	  },
	  3: {
	    id: 3,
            name: "adopted",
            posts: [1, 2]
	  }
	}
  },
  ui: {
    loading: false
  },
  errors: {
    postForm: ["Title cannot be blank"],
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 100 }
}
```