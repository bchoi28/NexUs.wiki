```js

{
    entities: {
        user: {
            profileUser: {
                id: 1,
                email: "demo@user.io",
                fName: "Chrandon",
                lName: "Boi",
                pronouns: "he/him",
                headline: "Founder @ Nexus | Software Engineer"
            },
            otherUsers: [
                { id: 2, fname: "Brandina" },
                { id: 3, fname: "Brandino"}
            ]
        },
        posts: {
            1: {
                id: 1,
                authorId: 1,
                body: "hello",
                commments: {
                    1: { id: 1, commenterId: 2, content: "Cool!" }
                },
                likes : {
                    1: { id: 1, likerId: 2}
                }
            },
            2: {
                id: 2,
                authorId: 2,
                body: "hi",
                comments: {
                    2: { id: 2, commenterId: 1, content: "Awesome!" }
                }
            }
        },
        connections: {
            1: { id: 1, connectorId: 1, connecteeId: 2, status: 'connected' },
            2: { id: 2, connectorId: 2, connecteeId: 3, status: 'pending' }
        }
    },
    ui: {
        loading: true/false
    },
    errors: {
        login: ["Incorrect password."]
    },
    session: {
        user: {
            id: 1,
            email: "demo@user.io",
            fName: "Chrandon"
        }
    }
}

```