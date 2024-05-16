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

- The ``getName()`` method should be self explanatory
- The ``getDescription()`` method should be self explanatory
- The ``getSyntax()`` method is what you get sent in chat when entering the command wrong or when doing /help
- The ``perform()`` method is what will be executed when the subcommand is run
- If you have no arguments for the subcommand, then put ``return null`` instead of ``return List.of();`` in the ``getSubCommandArguments()`` method.

## Command Manager

Now we need a new (and separate) class that extends either ``CommandManager`` or ``TabCompletionCommandManager``