# Adding Sub Commands

## Class extending SubCommand

First, we need a class that extends ``SubCommand`` from ``io.github.scaredsplugins.subcommandlib.api.command.SubCommand``

```java
import io.github.scaredsplugins.subcommandlib.api.command.SubCommand;
import org.bukkit.entity.Player;

import java.util.List;

public class TestCommand extends SubCommand {
    @Override
    public String getName() {
        return "test";
    }

    @Override
    public String getDescription() {
        return "test";
    }

    @Override
    public String getSyntax() {
        return "/scltest test";
    }

    @Override
    public void perform(Player player, String[] strings) {

        player.sendMessage("This is a test");
    }

    @Override
    public List<String> getSubcommandArguments(Player player, String[] strings) {
        return List.of();
    }
}
```

## Command Manager

Now we need a new (and separate) class that extends either ``CommandManager`` or ``TabCompletionCommandManager``