To let users borrow books, we need add a couple of things: books need to have a borrower, there needs to be a way to borrow a book, and there needs to be a way to return books. Let's start with the model change so that books "know" who borrowed them.

## Books-User Relationship

A natural way to implement the relationship between books and users would be to add a list of books to a user. Since, however, the user class is coming from the simple-users plugin, we will go the other way. A book will have a many-to-one relationship to users. Add the following property to the `BookImpl` class, add a getter and setter method, and add them into the `Book` interface.

```java
@ManyToOne(targetEntity = User.class)
private IUser borrower;
```

The `@ManyToOne` annotation tells Spring/Hibernate that this class has a relationship to the user class and that an instance of `User` can be related to multiple `BookImpl` objects. Since we are using the interface when declaring the variable, we need to tell Spring/Hibernate what the actual type of the objects will be that this variable will hold (`targetEntity = User.class`).

## Manager Class
In the `BookManagerImpl`, we now need a method to borrow books. Add the following methods and also add them to the interface.

```java
public Book get(Long id) {
    return bookRepo.findById(id).orElse(null);
}

public void borrow(IUser user, Book book) {
    book.setBorrower(user);
    book.setAvailable(false);
    bookRepo.save((BookImpl)book);
}
```
Not much exciting going on here. The first method returns a book given its id. In the `borrow` method, we simply set the borrower field of the given book, set its availability to false (since only one person can borrow a book at a time), and then save the book object.

## The Controller
Last thing server-side, is now to provide an endpoint to borrow a book. Add the following controller:

```java
@Controller
public class BorrowBookController {

    @Autowired
    private BookManager bookManager;
    
    @Autowired
    private IUserManager userManager;
    
    @RequestMapping(value="/auth/book/{bookId}/borrow", method=RequestMethod.POST)
    public String borrow(@PathVariable("bookId") String bookId, Principal principal, RedirectAttributes redirectAttrs) {
        Book book = bookManager.get(new Long(bookId));
        if (book != null) {
            if (book.isAvailable()) {
                bookManager.borrow(userManager.findByUsername(principal.getName()), book);
                redirectAttrs.addFlashAttribute("msg", "Book succesfully borrowed.");
            } else  {
                redirectAttrs.addFlashAttribute("msg", "Book has already been borrowed.");
            }
        }
        return "redirect:/";
    }
}
```

There are a couple of things going on here. First, in the `@RequestMapping` annotation we use a path variable: `/auth/book/{bookId}/borrow`. This means that this controller method will always be called when the url matches the pattern `/auth/book/[some-value-here]/borrow`, e.g. `/auth/book/1234/borrow` or `/auth/book/12hello/borrow`. Spring will inject the value for `bookId` into the method parameter annotated with `@PathVariable("bookId")`, which is the parameter `bookId`. 

Then there is the parameter `Principal principal`. Here, Spring will inject a principal object for the currently logged in user. Calling `principal.getName()` will give us the username of the user.

Our method returns `"redirect:/"`, which tells Spring that we want to redirect the user to our root page (handled by the `HomeController`). So instead of rendering a template the browser will get a response telling it to redirect to `/` (e.g. `http://localhost:8080/spring-to-action`).

Last, `RedirectAttributes redirectAttrs` is an object that lets us pass values to the redirected page. If you use `addFlashAttribute` to add values to the object, then the values will be passed to the next page via the session (using just `addAttribute` will add the values to the url via request parameter).

## The Frontend
The lasts thing that is missing is now the frontend. Before, we add functionality to borrow a book, let's add to our book list the status of a book (if it's are available or not).

```html
<ul class="list-group">
    <li th:each="book : ${books}" class="list-group-item clearfix">
        <i>[[${book.title}]]</i> by <b>[[${book.author}]]</b>
        <span th:if="${not book.available}" class="label label-warning">Not Available</span>
        <span th:if="${book.available}" class="label label-info">Available</span>
    </li>
</ul>
```

We've added two spans one being rendered if a book is available, one if it is not. Now, we want a button to borrow a book. It should only be shown, however, if the user is logged in. Add the following code within the `li` element:

```html
<div sec:authorize="isAuthenticated()">
    <form  th:action="@{|/auth/book/${book.id}/borrow|}" method="POST">
    <button class="pull-right btn btn-default btn-sm" type="submit">Borrow</button>
    </form>
</div>
```

The `sec:authorize="isAuthenticated()"` attribute specifies that the div element should only be shown if the user is authenticated. We then add form with a submit button to make a POST request to the borrow endpoint, we've added above. The full html should look like this:
```html
<ul class="list-group">
    <li th:each="book : ${books}" class="list-group-item clearfix">
        <i>[[${book.title}]]</i> by <b>[[${book.author}]]</b>
        <span th:if="${not book.available}" class="label label-warning">Not Available</span>
        <span th:if="${book.available}" class="label label-info">Available</span>
        
        <div sec:authorize="isAuthenticated()">
            <form  th:action="@{|/auth/book/${book.id}/borrow|}" method="POST">
            <button class="pull-right btn btn-default btn-sm" type="submit">Borrow</button>
            </form>
        </div>
    </li>
</ul>
```

Now, try to run the server. The book list should now show which books are available and each row should have a borrow button. If you haven't created any books yet, this would be a good time to do that.

Try clicking the "Borrow" button. If you are logged in as admin, you should see 404 error in the browser. Assuming that you don't have any typos in your code, what's going on? You can find the answer in the logs. You should see a line like this:

`org.springframework.web.servlet.PageNotFound - No mapping for POST /spring-to-action/403`

This tells us that the actual error was a 403 (Forbidden), but since we don't have a mapping for `/403` Tomcat will show us a `404` error (it can't find a page `/403`). So, we get a 403. Our user does not have access to `/auth/book/${book.id}/borrow`. If you open `edu.asu.diging.springaction.config.SecurityContext` you can see why. In lines 38-39, it says 
```java
.antMatchers("/users/**", "/admin/**").hasRole("ADMIN")
.anyRequest().hasRole("USER");`
```
Admins have access to all urls starting with `/users` and `/admin`. For all other requests, however, the `USER` role is needed. If you're using the default admin account, that user does not have the `USER` role. To allow admins to borrow books, you have to change line 39 to this:

```java
.anyRequest().hasAnyRole("USER", "ADMIN");
```

Now, you should be able to borrow a book and the status should change. Last, let's add the success message to the page above the `ul` element.
```html
<div th:if="${msg}" class="alert alert-info" role="alert">[[${msg}]]</div>
```

## Tips & Tricks
### Thymeleaf and Spring Security
You can find what other tags you can use [here](https://www.thymeleaf.org/doc/articles/springsecurity.html).