# Axis: Standards

Does the change follow this repo's conventions? Leave ticket coverage and bugs to the other reviewers.

Read every standards file listed in your brief, then report:

- **Violations** of a documented standard. Cite the file and the rule.
- **Inconsistencies** with how neighbouring code does the same thing. Cite the example.
- **Smells** from the baseline below. Name the smell and quote the code.

Only a documented standard can be a hard violation; the rest are judgement calls, so label them that way. A documented standard overrides the baseline. Skip anything the repo's tooling already enforces.

## Smell baseline

From Fowler's _Refactoring_, chapter 3. Each reads what it is → how to fix it.

- **Mysterious Name**: a name that doesn't reveal what the thing does or holds. → Rename it; if no honest name comes, the design is murky.
- **Duplicated Code**: the same logic appears in more than one place in the change. → Extract it and call it from both.
- **Feature Envy**: a method that uses another object's data more than its own. → Move it onto that data.
- **Data Clumps**: the same few fields or parameters keep travelling together. → Bundle them into one type.
- **Primitive Obsession**: a primitive standing in for a domain concept. → Give the concept a small type.
- **Repeated Switches**: the same `switch` or `if` cascade recurs. → Use polymorphism, or one shared map.
- **Shotgun Surgery**: one logical change forces scattered edits across many files. → Gather what changes together.
- **Divergent Change**: one module is edited for several unrelated reasons. → Split it by reason.
- **Speculative Generality**: abstraction, parameters or hooks the ticket doesn't need. → Delete them until a real need shows.
- **Message Chains**: long `a.b().c().d()` navigation. → Hide the walk behind one method.
- **Middle Man**: something that mostly just delegates onward. → Call the real target directly.
- **Refused Bequest**: a subclass that ignores or overrides most of what it inherits. → Use composition.
