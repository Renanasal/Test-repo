# What is Claude Code (and why bother)?

Okay, so you're already chatting with Claude in a browser tab and it works fine. Why install another thing?

Here's the short version: **Claude Code is Claude with hands.** The browser version can talk about your code. Claude Code can actually open your files, run your tests, grep your repo, edit twelve files at once, run the build, see the error, fix it, and run the build again — all without you copy-pasting anything.

## The real difference

When you paste code into a browser chat, you're playing telephone. You copy a file, Claude suggests a change, you paste it back, something breaks, you copy the error, paste it in, get a fix, paste it back. Every round trip is friction, and Claude is guessing about everything it can't see — your folder structure, your other files, your actual dependencies, what your tests do.

Claude Code skips the telephone game. It runs in your terminal (or VS Code, or on the web against a real container), it has tools for reading files, running commands, searching the codebase, and editing in place. You say "the login flow is broken when the email has a plus sign in it" and it goes and finds the relevant files itself.

## When it's actually worth it

- **Anything multi-file.** Renames, refactors, "add this field everywhere it's needed" — the browser version can't do this without you babysitting every step.
- **Debugging.** It can run the failing test, read the output, form a hypothesis, and try a fix. That loop is the whole job.
- **Codebases you don't fully remember.** It'll grep around and figure out how things connect faster than you will.
- **Boring mechanical work.** Migrations, dependency bumps, writing tests for existing code.

## When it's overkill

If you just want to think through an algorithm or get a code snippet for something self-contained, the browser is fine. Claude Code shines when the task touches your *actual project* — its files, its conventions, its weird historical decisions.

## The skeptic's fair objection

"So it's an agent that runs commands on my machine. That sounds like a great way to nuke my repo." Fair. It asks before doing destructive things, and you can run it in a sandboxed container (which is what the web version does by default). You stay in the loop on anything risky.

The honest pitch: if you spend most of your day in a codebase, the copy-paste tax on browser-chat adds up fast. Claude Code removes that tax. That's the whole thing.
