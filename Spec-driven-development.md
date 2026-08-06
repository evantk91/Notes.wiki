*  Spec-driven development workflow
   * high-level spec
   * technical plan
   * implement feature

* spec command
   * custom command telling claude to
      1. check current branch and abort if there are uncommitted changes
      2. parse the arguments with a user input 
         
         ```
         User inputs: $ARGUMENTS
         ```
      3. Switch to a new Git branch
      4. draft the spec and save in _specs folder
      5. respond with a short summary
   * provide a spec template named template.md
       