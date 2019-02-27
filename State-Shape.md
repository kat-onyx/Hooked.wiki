# Flat State Shape
* Updates to each item only happen in one place.
* Reducer logic does not have to deal with deep levels of nesting.
* Looking up items is much simpler since we only have to look up most items by ID.
* Fewer portions of UI need updating if objects are separated
```
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "user1",
                email: "someUser1@gmail.com"
            }
            2: {
                id: 2,
                username: "user2",
                email: "someUser2@gmail.com"
            }

        },
        projects: {
            1: {
                id: 1,
                name: "project1",
                authorId: 2,
                description: "Here are the instructions for project1!",
                likeId: [1]
            }
            2: {
                id: 1,
                name: "project2",
                authorId: 1,
                description: "Here are the instructions for project2!",
                likeId: [2, 3]
            }
        },
        comments: {
            1: {
                id: 1,
                projectId: 1,
                commentId: null,
                body: "Some initial comment on the project."
            },
            2: {
                id: 2,
                projectId: 1,
                commentId: 1,
                body: "Some response to the initial comment on the project."
            }
            3: {
                id: 3,
                projectId: 2,
                commentId: null,
                type: "Some initial comment on project2"
            }
        },
        likes: {
            1: {
                id: 1,
                userId: 1,
                projectId: 1
            },
            2: {
                id: 2,
                userId: 1,
                projectId: 2
            }
            3: {
                id: 3,
                userId: 2,
                projectId: 2
            }
        },
    },
    ui: {
        loading: true/false
    },
    errors: {
        login: ["Incorrect login credentials"],
        projectName: ["Project name cannot be blank"],
        commentBody: ["Comment body cannot be blank"],
        emailError: ["Email is already taken"],
        usernameError: ["Username is already taken."]
    },
    session: {
        {currentUserId: 1}
    }
}
```