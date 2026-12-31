# skeleton driven development

Add limits to what your agent can do and require yourself in the process so you can understand your code again. 

A simple application of programming by wishful thinking (Abelson & Sussman, 1985) and outside-in development (Freeman & Pryce, 2009), in the age of AI. The human defines the abstractions they wish existed; the agent implements them.

Only you can create files, classes, method signatures. 

The agent implements the rest.

Add to your CLAUDE.md or AGENTS.md:

```
## 'skeleton coding' mode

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

If the shape doesn't fit the task, stop. Don't work around it. Say what is blocking you, propose the exact signature, and wait for the human to type it. These rules also apply to changes made through shell commands.

Before finishing, check your git diff against these rules and report any breach.
```
