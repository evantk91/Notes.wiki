* [text](url)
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
   * bash mode - use ! to enter bash mode
      * bash mode can be used in the custom command to make the command more efficient
* Hooks
   * hooking into lifecycle events
   * use `/hooks` command
   * example hook: calls prettier on file when the Write or Edit tool is triggered

      ```
      "hooks": {
         "PostToolUse": [
            {
               "matcher": "Write|Edit",
               "hooks": [
                  {
                     "type": "command",
                     "command": "jq -r '.tool_input.file_path' | { read fp; [[ \"$fp\" =~ \\.tsx?$ ]] && npx prettier --write \"$fp\"; } 2>/dev/null || true"
                  }
               ]
            }
         ]
      }
      ```
      