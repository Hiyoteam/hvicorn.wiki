Commands is a feature for handling Bot commands. It can be triggered via Chat and Whisper, and the Response event will be automatically selected according to the trigger method.

# Usage
```
@bot.command("some_command")
(async) def command(ctx: (Async)CommandContext):
    ...do something here...
```

# Trigger conditions
It will match all Chat/Whisper Packages whose content starts with the Command name. You can find out which trigger method the user used to trigger this event via ctx.triggered_via.

# APIs
## ctx.respond(msg, at_sender: bool)
This method responds to the user with a message (Chat/Whisper). When at_sender is True and the trigger is chat, the message will be prefixed with `@{user_nick} `.