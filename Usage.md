# Tasket [![Build Status](http://travis-ci.org/kacperduras/Tasket.svg?branch=master)](http://travis-ci.org/kacperduras/Tasket) [![Codacy Badge](https://api.codacy.com/project/badge/Grade/e5a8584f4c3e42278743b26d2764de21)](https://www.codacy.com/app/kacperduras/Tasket?utm_source=github.com&amp;utm_medium=referral&amp;utm_content=kacperduras/Tasket&amp;utm_campaign=Badge_Grade)

When you add a library to your project and configure it properly, create a [Tasket](https://github.com/kacperduras/Tasket/blob/master/tasket-core/src/main/java/pl/kacperduras/tasket/Tasket.java) instance in main class (or where you're comfortable).  
For example:
```java
import org.bukkit.plugin.java.JavaPlugin;
import pl.kacperduras.tasket.Tasket;
import pl.kacperduras.tasket.bukkit.BukkitTasket;

public final class ExamplePlugin extends JavaPlugin {
    
    private Tasket tasket;

    @Override
    public void onEnable() {
        tasket = new BukkitTasket(this);
    }

    public Tasket getTasket() {
        return tasket;
    }
    
}
```
*Creating a Tasket instance is analogous to the other implementations.*

#### How to create tasks?
This is simple, you have to create a separate class, and in it methods, with the [@Task](https://github.com/kacperduras/Tasket/blob/master/tasket-core/src/main/java/pl/kacperduras/tasket/annotation/Task.java) annotation.  
For example:
```java
import org.apache.commons.lang3.Validate;
import pl.kacperduras.tasket.annotation.Task;
import pl.kacperduras.tasket.annotation.Timer;

public class Tasks {

    private final ExamplePlugin plugin;
    
    public Tasks(ExamplePlugin plugin) {
        Validate.notNull(plugin);
        
        this.plugin = plugin;
    }
    
    @Task(id = "firstTask", timer = @Timer(period = 20, later = true), async = true)
    public void firstTask() {
        plugin.getServer().broadcastMessage("First message!");
    }

}
```
As you can see, the whole is legible and intuitive, allowing you to easily understand schema and handle the operation of such annotations.  
Now just run our tasks:
```java
import org.bukkit.plugin.java.JavaPlugin;
import pl.kacperduras.tasket.Tasket;
import pl.kacperduras.tasket.bukkit.BukkitTasket;

public final class ExamplePlugin extends JavaPlugin {

    private Tasket tasket;

    @Override
    public void onEnable() {
        tasket = new BukkitTasket(this);
        tasket.loadTasks(new Tasks(this));
    }

    public Tasket getTasket() {
        return tasket;
    }

}
```

**Warning!** Once all methods have been loaded into memory, the default is to run a patch that has a `period` value greater than 0, and` later` is set to `false`.

#### What about the other tasks?
Run them manually. Each task created with @Task annotation has an internal identifier that allows it to be quickly found.
```java
import org.apache.commons.lang3.Validate;
import pl.kacperduras.tasket.annotation.Task;
import pl.kacperduras.tasket.annotation.Timer;

public class Tasks {

    private final ExamplePlugin plugin;

    public Tasks(ExamplePlugin plugin) {
        Validate.notNull(plugin);

        this.plugin = plugin;
    }

    @Task(id = "firstTask", timer = @Timer(period = 20, later = true), async = true)
    public void firstTask() {
        plugin.getServer().broadcastMessage("First message!");
    }
    
    @Task(id = "secondTask")
    public void secondTask() {
        plugin.getServer().broadcastMessage("Second message!");
    }

}
```
After creating a new method with a strip, let's find it and start:
```java
import org.bukkit.plugin.java.JavaPlugin;
import pl.kacperduras.tasket.TaskContainer;
import pl.kacperduras.tasket.Tasket;
import pl.kacperduras.tasket.bukkit.BukkitTasket;

import java.util.Optional;

public final class ExamplePlugin extends JavaPlugin {

    private Tasket tasket;

    @Override
    public void onEnable() {
        tasket = new BukkitTasket(this);
        tasket.loadTasks(new Tasks(this));

        Optional<TaskContainer> optionalTask = tasket.getTask(ExamplePlugin.class, "secondTask"); // You can search for the task identifier itself, but this approach is recommended.
        if (optionalTask.isPresent()) {
            TaskContainer task = optionalTask.get();
            task.start();
        }
    }

    public Tasket getTasket() {
        return tasket;
    }

}
```
However, this is not all that if the task with such id is already running? By default, nothing, but you can stop his actions and resume again:
```java
import org.bukkit.plugin.java.JavaPlugin;
import pl.kacperduras.tasket.TaskContainer;
import pl.kacperduras.tasket.Tasket;
import pl.kacperduras.tasket.bukkit.BukkitTasket;

import java.util.Optional;

public final class ExamplePlugin extends JavaPlugin {

    private Tasket tasket;

    @Override
    public void onEnable() {
        tasket = new BukkitTasket(this);
        tasket.loadTasks(new Tasks(this));

        Optional<TaskContainer> optionalTask = tasket.getTask(ExamplePlugin.class, "secondTask"); // You can search for the task identifier itself, but this approach is recommended.
        if (optionalTask.isPresent()) {
            TaskContainer task = optionalTask.get();
            task.start(true);
        }
    }

    public Tasket getTasket() {
        return tasket;
    }

}
```
At the start, however, you can also pass the appropriate objects, which will be passed to the method parameters, marked with the annotation:
```java
import org.apache.commons.lang3.Validate;
import pl.kacperduras.tasket.annotation.Task;
import pl.kacperduras.tasket.annotation.Timer;

public class Tasks {

    [...]

    @Task(id = "secondTask")
    public void secondTask(String message) {
        plugin.getServer().broadcastMessage("Second message: " + message + "!");
    }

}

```
```java
import org.bukkit.plugin.java.JavaPlugin;
import pl.kacperduras.tasket.TaskContainer;
import pl.kacperduras.tasket.Tasket;
import pl.kacperduras.tasket.bukkit.BukkitTasket;

import java.util.Optional;

public final class ExamplePlugin extends JavaPlugin {

    private Tasket tasket;

    @Override
    public void onEnable() {
        tasket = new BukkitTasket(this);
        tasket.loadTasks(new Tasks(this));

        Optional<TaskContainer> optionalTask = tasket.getTask(ExamplePlugin.class, "secondTask"); // You can search for the task identifier itself, but this approach is recommended.
        if (optionalTask.isPresent()) {
            TaskContainer task = optionalTask.get();
            task.start(true, "Tasket");
        }
    }

    public Tasket getTasket() {
        return tasket;
    }

}
```

That's all.