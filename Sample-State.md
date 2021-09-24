```js
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "goodatreading",
                email: "goodatreading@goodmail.com",
                proImg: "goodatreadingimg.jpg",
            }
            2: {
                id: 2,
                username: "not_so_good_at_reading",
                email: "butthatsokay@goodmail.com"
            }
        },
        books: {
            1: {
                id: 1,
                title: "Book One",
                author: "John Doe",
                coverImg: "book1.png",
                publishedDate: "10/14/2020"
                description: "The start of the numbers trilogy, Book One is riveting 
                as protagonist Won One goes on a journey to collect three rings.",
            }
            2: {
                id: 2,
                title: "Book I'm Good at Writing Two",
                author: "John Doe"
            }
        },
        reviews: {
            1: {
                id: 1,
                rating: 5,
                bookId: 1,
                reviewerId: 1,
                review: "I wrote this book and it is amazing.",
                status: "read",
            }
            2: {
                id: 2,
                rating: 1,
                bookId: 2,
                reviewId: 2,
                review: "This book just wasn't for me...",
            }
            3: {
                id: 3,
                rating: 5,
                bookId: 2,
                reviewerId: 1
                status: "read",
            }
        },
        bookshelves: {
            1: {
                id: 1,
                name: 'read',
                userId: 1,
                bookIds: [1, 2]
            }
        }
    },
    ui: {
        loading: true/false,
        modal: true/false
    },
    errors: {
        login: ["Incorrect username or password."]
    },
    session: { currentUserId: 1 }
}
```