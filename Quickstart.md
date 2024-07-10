# Installation
You can easily install Hvicorn using `pip`.
Example: 
```
$ pip3 install hvicorn
```
You may need to change the command slightly for different software environments.
e.g you may need to use `python3 -m pip` instead of `pip3`.

# Create your first bot
Use the code below to create your first bot.

```python3
from hvicorn import Bot, CommandContext

bot = Bot(nick="Hvicorn", channel="bottest")

@bot.command("ping")
def pingpong(ctx: CommandContext):
    return ctx.respond("Pong!")

bot.run()
```

After running the program, go to Hack.Chat's ?bottest channel and send a message with the content `ping`, if you see that the bot @ and replied to you `Pong!`, that proves that everything is working correctly!

Next, let's explain this program line by line.

- `from hvicorn import ...` Import Bot and CommandContext for type hints.
- `bot = Bot(...)` Initialize a bot.
- `@bot.command("ping")` A decorator that runs the following function when a message starting with `ping` is received.
- `def pingpong(ctx: CommandContext):` Command's main function.
- `return ctx.respond("Pong!")` Reply to user `Pong!` and end command execution.
- `bot.run()` Run the bot's mainloop.

Tip: In the `return ctx.respond(...) ` line, the result of the command is not actually determined by what you return; return is used here just to mark the end of the command.