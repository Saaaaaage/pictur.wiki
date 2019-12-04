```
{
  entities: {
    posts: {
      1: {
        id: 1,
        title: "My rad cat",
        user_id: 100,
	upvotes: 92843,
	downvotes: 87,
	uploads: [50, 51],
	tags: [1, 2, 3],
	views: 8273459028,
	current_users_vote: 1, <------?????
	comments: [30, 31]
	created_at: 1092387410239
      },
      2: {
        id: 2,
        title: "My other rad cat",
        user_id: 100,
	upvotes: 5,
	downvotes: 245,
	uploads: [51], <----- images can be uploaded to multiple posts
	tags: [3],
	views: 34568,
	current_users_vote: -1, <--------??????
	comments: []
	created_at: 23467324783
      }
    },
    comments: {
	  30: {
		id: 30,
		body: "This is a top level comment",
		user_id: 101,
		parent_id: null,
		child_ids: [31],
		upvotes: 2345,
		downvotes: 23,
		current_users_vote: null,
		created_at: 12934857029
	  },
	  31: {
		id: 31,
		body: "This is a child comment",
		user_id: 100,
		parent_id: 30,
		child_ids: null,
		upvotes: 76,
		downvotes: 5,
		current_users_vote: 1,
		created_at: 25625724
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