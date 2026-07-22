* Claude.md file
   * used by claude for context for each claude session
   * general project wide guidance
   * created with /init
   * tip: create initial skeleton of the app before creating the md file
* Adding files as context
   * use the @ symbol to add files as context

      ```
      Can you create a btn class and styles using the theme colors in @app/global.css. Then apply that class to the link in the navbar.
      ```
   * images and other files can also be added as context
* Context window
   * session context has a limit
   * claude calls `/compact` when the 95% of the limit - ]creates a small summary and deletes chat history
   * `/context` - diagrams current context window
   * `/clear` - clears chat history
   * use compact when you finish a milestone to clear history
   * `/rewind` - return to a previous state in code or conversation
* tools and permissions
   * functions that allow Claude to do things
   * claude needs permissions to use tools which it asks user for
   * permissions are stored locally in the `settings.local.json` file
   * `/permissions` command is used to edit permissions
* custom commands
   * use for running common commands
   * place in a commands directory under `.claude`
   * example custom command:

      ```
      ---
      description: Create a commit message by analyzing git diffs
      allowed-tools: Bash(git status:*), Bash(git diff --staged), Bash(git commit:*)
      ---

      ## Your task:

      Analyze above staged git changes and create a commit message. Use present tense and explain "why" something has changed, not just "what"         has changed.

     ## Run these commands:

     ```bash
     git status
     git diff --staged
     ```

     ## Commit types with emojis:
     Only use the following emojis:

     - ✨ `feat:` - New feature
     - 🐛 `fix:` - Bug fix
     - 🔨 `refactor:` - Refactoring code
     - 📝 `docs:` - Documentation
     - 🎨 `style:` - Styling/formatting
     - ✅ `test:` - Tests
     - ⚡ `perf:` - Performance

     ## Format:

     Use the following format for making the commit message:

     ```
     <emoji> <type>: <concise_descriptiom>
     <optional_body_explaining_why>
     ```

     ## Output:

     1. Show summary of changes currently staged
     2. Propose commit messages with appropriate emoji
     3. Ask for confirmation before commiting

     DO NOT auto-commit - wait for user approval, and only commit if user says so.
     ```
      