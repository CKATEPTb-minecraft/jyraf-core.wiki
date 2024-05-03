As mentioned earlier, dependency injection is the foundation of Jyraf. This wiki assumes that you are already familiar with IoC from Spring. However, since we have our own implementation, I need to describe it briefly.

The main goal is to recursively scan classes in the plugin package and find those annotated with `@Component` to create their instances. You don't need to worry about creating instances manually by passing constructor parameters; instead, the container with its lifecycle handles this for you.

In Jyraf, only one container is implemented, `dev.ckateptb.minecraft.jyraf.container.reactive.ReactiveContainer`, so we will be considering it. However, you can implement your own by referencing `dev.ckateptb.minecraft.jyraf.container.api.Container`.

It is recommended to use the global container `dev.ckateptb.minecraft.jyraf.container.IoC`. However, if you need an isolated one, you can create your own instance.

Let's consider a small example. We register our plugin in the global container.
```java
import dev.ckateptb.minecraft.jyraf.container.IoC;
import org.bukkit.plugin.java.JavaPlugin;

public class MyPlugin extends JavaPlugin {
    public MyPlugin() {
        IoC.scan(this);
    }
}
```
If you look at the arguments of the scan method, you may notice that you have the option to pass packages to scan or set a filter, for example, to ignore unwanted packages, which can be useful if your plugin includes some library, for instance.

Now let's consider an example where we have 2 services to ensure that our container is working.
```java
import dev.ckateptb.minecraft.jyraf.container.annotation.Component;

@Component
public class ServiceA {
    public String getName() {
        return "A";
    }
}
```
```java
import dev.ckateptb.minecraft.jyraf.container.annotation.Component;

@Component
public class ServiceB {
    public ServiceB(ServiceA serviceA) {
        System.out.println(serviceA.getName());
    }
}
```
On the console output, we will receive a message with the result of getName from ServiceA.

Our container understands that first we need to create ServiceA, and then we need to create ServiceB, passing ServiceA to it as an argument.

This way, we can create more complex chains and eliminate the need to create instances manually.

There are moments when we want to register a component in the container outside the container's own lifecycle loop. We can do this manually using `IoC.registerBean(plugin, component);`.

Let's talk about the container's lifecycle. Each time the container registers a component, it applies handlers to the component according to its lifecycle. You can add a handler using `IoC#addComponentRegisterHandler`. Let's look at an example of how a component handler for `Listener` is implemented in Jyraf.
```java
import dev.ckateptb.minecraft.jyraf.container.handler.ComponentRegisterHandler;
import org.bukkit.Bukkit;
import org.bukkit.event.Listener;
import org.bukkit.plugin.Plugin;
import org.bukkit.plugin.PluginManager;

public class ListenerInjection implements ComponentRegisterHandler {
    private final PluginManager manager = Bukkit.getPluginManager();

    @Override
    public void handle(Object component, String qualifier, Plugin owner) {
        if (component instanceof Listener listener) {
            this.manager.registerEvents(listener, owner);
        }
    }
}
```
This handler, after registering the component, checks if it implements the `Listener` interface. If it does, it notifies `Bukkit` that this component handles `Bukkit events`.

In addition to that, you can add a handler to the container for when the container is fully initialized. To do this, use IoC#addContainerInitializedHandler.

If you've read carefully, you may have noticed the `qualifier` parameter in `ListenerInjection`, which was not mentioned earlier. Well, there are moments when you need to pass two instances of the same class to the container. For such cases, we have the qualifier parameter, which can be set as a parameter for the `@Component` annotation or when calling `IoC#registerBean`. To use this qualifier in the constructor, there is a special annotation `@Qualifier` that you can apply to the constructor parameter to specify which instance you want to obtain. If such an instance is not found, the container will create a new one. It's also worth mentioning that there are times when your component has multiple constructors. For such cases, there is an `@Autowired` annotation, which you can annotate the constructor that should be used for automatic registration of the component in the container.

With the provided container handlers, you can implement many things, such as Listeners, as shown in the example, or commands and configurations. However, all of this is already implemented in Jyraf, so you don't need to repeat it. Nevertheless, now you know how to do it yourself.

It's also worth adding that you can annotate a method that doesn't accept any parameters as `@PostConstruct`. In this case, the method will be called immediately after the instance is created. You can also annotate such a method as `@Schedule` to make the method called periodically.

There are 2 important points left that I must mention. Handlers must be registered before calling `scan`. The implementation of `ReactiveContainer` is fully thread-safe. With such a container, many things are implemented inside Jyraf, and most importantly, you will significantly reduce the development time of your plugins.