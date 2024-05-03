As mentioned earlier in the Wiki, you can register a component as a listener for Bukkit events.
```java
import dev.ckateptb.minecraft.jyraf.container.annotation.Component;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;
import org.bukkit.event.player.PlayerJoinEvent;

@Component
public class ExampleListener implements Listener {
    @EventHandler
    public void onPlayerJoin(PlayerJoinEvent event) {
        event.getPlayer().sendMessage("Hello World!");
    }
}
```