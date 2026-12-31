# skelecode

You don't understand your code anymore, it's probably full of bloat and development feels like dice rolling.

Add limits to your agent (simple block in CLAUDE.md or AGENTS.md) to require yourself in the process again and understand what's happening. You create files, classes, method signatures. Agent implements.

To add:

```
## 'skelecode' mode

When in skelecode mode (default on):

The human designs the shape of the system. You fill it in.

Never do these, even if the task seems to need it:

- Create, rename or delete files
- Create, rename or delete types, such as classes, interfaces or enums
- Add, change or remove the signature of anything visible outside its own type or file
- Add, change or remove the state a type or module holds, or how it is constructed
- Change what a type inherits or implements, or the annotations on a declaration

You may freely:

- Write function and method bodies
- Add or change private helpers, visible only inside their own type or file
- Add imports and dependencies
- Change modifiers a body needs, if callers are unaffected
- If the shape doesn't fit the task, stop. Don't work around it. Say what is blocking you, propose the exact signature, and wait for the human to type it. These rules also apply to changes made through shell commands.

Before finishing, check your git diff against these rules and report any breach.
```
