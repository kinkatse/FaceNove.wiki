    {
    entities: {
        users: {
            kinka: {
                id: 1,
		firstName: "Kin Ka",
		lastName: "Tse",
                email: "coder123@gmail.com",
		bio: "I like tennis!",
		gender: "Male",
		hometown: "Brooklyn",
		education: "Tennis University",
		birthdate: 01/01/2000,
                profilePicUrl: "assets/profilepics/kinka1.jpg",
                coverPicUrl: "assets/coverpics/kinka2.jpg"
            },
            bob: {
                id: 2,
		firstName: "Bob",
		lastName: "Jason",
                email: "BobJason@gmail.com",
		bio: "I like skiing!",
		gender: "Male",
		hometown: "Queens",
		education: "Skiing University",
		birthdate: 11/11/2011,
                profilePicUrl: "assets/profilepics/bobjason1.jpg",
                coverPicUrl: "assets/coverpics/bobjason2.jpg"
            },
	    carly: {
                id: 3,
		firstName: "Carly",
		lastName: "Lau",
                email: "Haha@gmail.com",
		bio: "I like dancing!",
		gender: "Female",
		hometown: "Manhattan",
		education: "Dancing University",
		birthdate: 3/03/2003,
                profilePicUrl: "assets/profilepics/carly1.jpg",
                coverPicUrl: "assets/coverpics/carly2.jpg"
            },
        },
        posts: {
	    1: {
		id: 1,
		post: "I like to play tennis, does anyone want to play?",
		userId: 2,
                wallId: 1,
                created_at: 'Thur Jul 1 2021 at 12:00 PM'
	    },
	    2: {
		id: 2,
		post: "I like to dance, does anyone want to join?",
		userId: 3,
                wallId: 2,
                created_at: 'Fri Jul 2 2021 at 4:00 PM'
	    },
	    3: {
		id: 3,
		post: "I like to go skiing, does anyone want to come?",
		userId: 1,
                wallId: 3,
                created_at: 'Wed Jun 30 2021 at 11:00 AM'
	    },
	},
    	comments: {
	    4: {
		id: 4,
		comment: "I can come this Saturday!",
		userId: 2,
		postId: 1,
		parentCommentId: 1,
                created_at: 'Thur Jul 1 2021 at 6:00 PM'
	    },
	    5: {
		id: 5,
		comment: "I can come this Monday!",
		userId: 1,
		postId: 3,
		parentCommentId: 3,
                created_at: 'Fri Jul 2 2021 at 5:00 PM'
	    },
	    6: {
		id: 6,
		comment: "Sorry, I don't think I can make it",
		userId: 3,
		postId: 2,
		parentCommentId: 2,
                created_at: 'Wed Jun 30 2021 at 11:30 AM'
	    },
	},
	likes: {
	    7: {
		id: 7,
		userId: 2,
		likeableType: "post",
		likeableId: 2, 3
	    },
	    8: {
		id: 8,
		userId: 2,
		likeableType: "comment",
		likeableId: 4
	    },
	    9: {
		id: 9,
		userId: 1,
		likeableType: "post",
		likeableId: 1
	    },
	    10: {
		id: 10,
		userId: 3,
		likeableType: "comment",
		likeableId: 4
	    },
	},
	friendships: {
	    11: {
		id: 11,
		frienderId: 1,
		friendedId: 2
	    },
	    12: {
		id: 12,
		frienderId: 2,
		friendedId: 1
	    }
	},
	friend_requests: {
	    13: {
		id: 13,
		requesterId: 1,
		requestedId: 3
	    },
	    14: {
		id: 14,
		requesterId: 3,
		requestedId: 2
	    }
	}
	},
        ui: {
	    loading: true/false,
            modal: true/false
	},
	errors: {
	    login: ["Invalid username or password"],
	    postForm: ["Post cannot be empty"],
	    commentForm: ["Comment cannot be empty"],
	},
	session: {
	    currentUserId: 1
	}
    }