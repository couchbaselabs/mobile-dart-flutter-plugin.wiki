Configuration of the [ConsoleLogger], [FileLogger] and a custom [Logger].

You should use console logs as your first source of diagnostic information. If the information in the default logging level is insufficient you can focus it on database errors and generate more verbose messages:  

1. debug → Extremely detailed messages, only written by debug builds of CBL.
2. verbose → Detailed messages about normally-unimportant stuff.
3. info → Messages about ordinary behavior.
4. warning → Messages warning about unlikely and possibly bad stuff.
5. error → Messages about errors
6. none → Disables logging entirely.

## Example of Increase level of Database Log Messages

```
Database.log.console.level = LogLevel.verbose;
```