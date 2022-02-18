Now, that we have a book class as well as all the backend code to create and retrieve books, let's add a page to create new books.

## The Controller
First, let's create a controller that backs the page we are about to create. Typically, there should be one controller per page. Our page will just be a form to enter a title and author. In the web package, add the following class:
```java
package edu.asu.diging.springaction.web;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.RequestMapping;

import edu.asu.diging.springaction.core.model.impl.BookImpl;
import edu.asu.diging.springaction.core.service.BookManager;

@Controller
public class AddBookController {

    @Autowired
    private BookManager bookManager;
    
    @RequestMapping("admin/book/add")
    public String show(Model model) {
        model.addAttribute("book", new BookImpl());
        return "admin/books/add";
    }
}
```

There are three annotations here:
- `@Controller`: We've seen this one before. It tells Spring that this is a controller class. It will be scanned for `@RequestMapping` annotations.
- `@RequestMapping`: This annotation tells Spring that when a request to `admin/book/add` comes in (e.g. when you go to http://localhost:8080/springtoaction/admin/book/add), then the method `show` should be called.
- `@Autowired`: This one shouldn't be new either. It tells Spring that we want an instance of a class that implements the interface `BookManager`.

As you can see, the `show` method returns a string `"admin/books/add"`. Like in the `HomeController`, this is the path to the template that should be rendered.

## The Thymeleaf Template
First create a folder `books` in `src/main/webapp/WEB-INF/views/admin`. Then create a file called `add.html` inside the `books` folder. Add the following to the file:
```html
<html layout:decorate="~{layouts/main}">
  <head>
    <title>Library App</title>
  </head>
  <body>
   <div layout:fragment="content">

    <form action="#" th:action="@{/admin/book/add}" method="POST" th:object="${book}">
        <input type="hidden" name="${_csrf.parameterName}" value="${_csrf.token}" />
        
        <label>Title: </label>
        <input th:field="*{title}" class="form-control input-sm"></input>
        <p class="text-danger"><th:errors path="title"/></p>
        
        <label>Authors: </label>
        <input th:field="*{authors}" class="form-control input-sm"></input>
        <p class="text-danger"><th:errors path="authors"/></p>
    
        <div style="padding-top: 20px;">
        <button class="btn btn-sm btn-primary pull-right">Add Book</button>
        </div>
    </form>
   </div>
  </body>
</html>
```
