*  Spec-driven development workflow
   * high-level spec
   * technical plan
   * implement feature

* spec command
   * custom command telling claude to
      1. check current branch and abort if there are uncommitted changes
      1. parse the arguments with a user input 
         
         ```
         User inputs: $ARGUMENTS
         ```
      3. Switch to a new Git branch
      4. draft the spec and save in _specs folder
      5. respond with a short summary
   * provide a spec template named template.md

* plan mode
   * toggle to plan mode
   * claude spins up subagent whose speciality is to gather research about codebase
   * main agent generates a detailed plan markdown file
   * allows model to refer back to it when it needs to

* implementation
   * select model using `model` command
   * extended thinking - when model spends more time reasoning, correct itself
   * extended thinking is enabled by default - toggle using `config` command

* update Claude.md when a major feature is implemented so claude has memory of the current status of the codebase
* you can version it such as Claude.1.md 
       