To be able to return book, a user first need to see all books they borrowed. To create a book list for a user, we first need to be able to retrieve all book by user from the database.

## The Repository
Open the `BookRepository` interface and add this method:
```java
List<BookImpl> findByBorrower(IUser user);
```

Spring Data will implement this method for us since we follow a specific convention. You can find more info about this [here](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/#jpa.query-methods). In our case, methods starting with `findBy` generate select queries. We then tell Spring Data which field we want to query (`borrower`) and pass the appropriate object into the method (`user`).

## The Manager
Next, let's add a method to our `BookManagerImpl` class:
```java
public List<Book> findByUser(IUser user) {
    List<BookImpl> books = bookRepo.findByBorrower(user);
    return books.stream().filter(b -> !b.isAvailable()).collect(Collectors.toList());
}
```
This method retrieves all books with the given user as borrower. It then filter them by availability (just in case there are books that are not borrowed by the user but still have the user in the borrower field).

## Your Turn
The backend should now be complete. Your turn to develop the page that lists all books a user has borrowed and lets them return books.

A few hints:
- There should be one controller per page.
- You can create links in Thymeleaf via the `th:href` attribute.
- The main menu is defined in `main.html` in the `layouts` folder.
