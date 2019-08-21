Build-your-own shell with Rust.

- Configuration is done like xmonad, call shellkit like a library, recompile on configuration changes into new binary.
- Shell uses curses for display, so can do all sorts of crazy shit.
- Goal is to support two kinds of uses: Users who want to use shell kit directly, and other users who want to build their own shells.
- Architecture is: Pass current state and new events to handler, receive back changes to apply to state and side effects to run.
- Extensions:
    - Add new functions written in rust: Write in rust and register.
    - Export environment variables: Environment variables can be rust functions that compute those variables, or just values that are set.
    - Auto-complete handlers: Register a handler that auto-completes current command.
    - Modify parsing: This is tricky. I think the right approach is to provide a bunch of useful parser combinators and give users the ability to combine them. Or provide a useful AST, and let users write passes that transform the AST.
    - Modify keybindings: Register a handler that takes keyboard input and current state and returns new state.
    - Incremental validation of commands: Can check if commands are correctly typed.
    - Modify prompt: Rust function that returns prompt.
    - RC files: Files containing shell commands to run.