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

Inside the `home` method, you can add new attributes to the `model` variable, which will then be available in the Thymeleaf template. Try adding a new attribute "currentDate" that holds the current date.

```
@RequestMapping(value = "/")
public String home(Model model) {
    model.addAttribute("currentDate", new Date());
    return "home";
}
```

## Tips & Tricks

### Hot Deploy
By default Tomcat hot deploys an application in Eclipse. This means that if you change a Java file and then save it, you do not need to restart Tomcat. Tomcat will notice that the file has changed and automatically redeploy the application. You can change this behavior by double-clicking on your Tomcat server in the "Servers" tab. A new editor with Tomcat's settings will open. You can change hot deploy in the "Publishing" section. You can also change the timeout time for startup and shutdown. Make sure to save the editor if you make changes and then restart Tomcat. 
