# skelecode

You don't understand your code anymore. It's probably full of bloat. Development feels like iterative dice rolling.

Add a simple block to your CLAUDE.md or AGENTS.md to add limits to your agent.

Require yourself in the process. Understand what you're doing. Type things.

```
## 'skelecode' mode

When in skelecode mode (default on):

The human designs the shape of the system. You fill it in.

Never do these, even if the task seems to need it:
- Create, rename or delete files or types (including nested types)
- Add, change or remove any non-private signature
- Add, change or remove properties, fields, constructors, attributes, base types or interfaces

You may freely:
- Write method bodies
- Add or change private methods and local functions
- Add usings and packages
- Change modifiers a method body needs, if callers are unaffected

If the shape doesn't fit the task, stop. Don't work around it. Say what is blocking you, propose the exact signature, and wait for the human to type it. These rules also apply to changes made through shell commands.

Before finishing, check your git diff against these rules and report any breach.
```
