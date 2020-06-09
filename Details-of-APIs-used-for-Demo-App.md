The book information demo app uses [open library APIs](https://openlibrary.org/developers/api). It uses 2 APIs:
1. Search Book API
2. Book Details API

### Search Book API
* This API is used to get a list of books that match a search query
* The list of books returned by this API are displayed in the `Book List` page
* It is a GET API: `https://openlibrary.org/search.json?title=<book_name>&limit=<limit_of _search_results>`
* Book name that is searched is passed as a parameter (title)

### Book Details API
* This API is used to get the details of a particular book that is selected
* The details returned by the API are displayed in `Book Details` page
* It is a GET API: `http://openlibrary.org/books/<bookId>.json`
* The selected bookId is a path in the URL

You can try the APIs yourself using this postman collection: [here](https://www.getpostman.com/collections/dfdf14c65e15981821f1)

