Configuration files are an integral part of plugin development because every server administrator wants their own customization. However, creating configuration files the way Bukkit suggests burdens developers with a lot of boring and routine code. Coming to our rescue is [SpongePowered/Configurate](https://github.com/SpongePowered/Configurate), so refer to their documentation, and I'll just provide you with an example of usage together with Jyraf.
```java
import dev.ckateptb.minecraft.jyraf.config.yaml.YamlConfig;
import dev.ckateptb.minecraft.jyraf.container.annotation.Component;
import org.spongepowered.configurate.objectmapping.meta.Comment;
import org.spongepowered.configurate.objectmapping.meta.Setting;

import java.io.File;

@Component
public class ExampleConfiguration extends YamlConfig /*or we can extend from HoconConfig or GsonConfig*/ {
    private String someField = "someField"; // We can simply declare a variable, and its name will be the key in the configuration file.
    @Setting("another_field") // We can declare a variable and assign it a key in the configuration file.
    private String anotherField = "anotherField";
    @Comment("Comment") // We can declare a variable and assign it a comment, which will be displayed in the configuration file.
    private String commentedField = "commentedField";

    @Override
    public File getFile() {
        return MyPlugin.getPlugin().getDataFolder().toPath().resolve("config.yml").toFile();
    }
}
```

To read the configuration file and fill the fields of our class with information from the file, we can use `config#load`. Similarly, to save all fields to the class, we can use `config#save`. If you want this to happen automatically, you can use the `@PostConstruct` annotation mentioned earlier or implement the `Config.Autoloader` interface (recommended).

[SpongePowered/Configurate](https://github.com/SpongePowered/Configurate) has a good and, most importantly, flexible serializer, so you don't need to worry about what object you wrote to the config. However, you will learn more about this later.