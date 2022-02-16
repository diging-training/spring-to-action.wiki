## Spring Controllers
In a Spring MVC project, controllers are responsible for handling incoming requests and calling service classes. They use `Model` objects to pass data to the view, which in this tutorial is implemented using Thymeleaf. This means that for every page of the web application you should find a controller providing the information needed for a page. In the base project, there is one controller in the package `edu.asu.diging.springaction.web` called `HomeController`:

```
@Controller
public class HomeController {

    @RequestMapping(value = "/")
    public String home(Model model) {
        return "home";
    }
}
```

Note the two annotations `@Controller` and `@RequestMapping`. The `Controller` annotation tells Spring that this class is a controller. The `RequestMapping` annotation tells Spring that the method `home` should be called when the root path of the application is requested (in our cases when you go to http://localhost:8080/spring-to-action/).

Inside the `home` method, you can add new attributes to the `model` variable, which will then be available in the Thymeleaf template.
