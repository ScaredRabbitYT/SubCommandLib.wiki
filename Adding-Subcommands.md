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
- If you have no arguments for the subcommand, then put ``return null;`` instead of ``return List.of();`` in the ``getSubCommandArguments()`` method.

## Command Manager

This is personal preference so its all up to you which class you extend from.

***
Now we need a new (and separate) class that extends either ``CommandManager`` or ``TabCompletionCommandManager``.
- ``CommandManager`` won't show subcommands when entering a command, only the main command.
- ``TabCompletionCommandManager`` will show subcommands when entering a command.

Once you extend from one of those classes, the only thing you will need to do is create a constructor matching super.

```java
public class Manager extends TabCompletionCommandManager {

    public Manager() {
        getSubCommands().add(new TestCommand());
    }
}
```

## Registering the main command

Now go to your main class, the one that extends ``JavaPlugin``.

Your ``onEnable();`` method should look something like this:

```java
@Override
public void onEnable() {
// Plugin startup logic
   getCommand("scltest").setExecutor(new Manager());
}
```

"scltest" will be the first thing that you enter in the chat (ex. /tab).
The executor will be the class that either extends ``CommandManager`` or ``TabCompletionCommandManager``

## Adding the main command to plugin.yml

Open ``plugin.yml`` where you always enter commands

```yml
commands:
  scltest:
    description: Test command
```

Where "scltest" should be the name of the main command.
The description is self-explanatory.
Now you can add for example aliases to your main command.

### Repeat those 4 steps for more subcommands.

