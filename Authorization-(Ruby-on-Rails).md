## Introduction
* given specific users permissions to access certain parts of the site
* permissions are defined with an authorization system
* response cycle:
   * browser makes a request for a URL
   * the request hits the Rails router
   * Before the router sends the request on to the controller action, the app determines whether the user has access permission by looking at the user's role
## Roles
* we can add a role column to the users table
* we can determine if a user is a certain role by adding a method to the user model

   ```
   def editor?
      self.role == 'editor'
   end
   ```
* the method above uses self to refer to the current instance of the User object
* this method can be used in the application controller to redirect to the home if user is not an editor

   ```
   def require_editor
      redirect_to '/' unless current_user.editor?
   end
   ```
* we can use a before_action to protect controller actions as follows

   ```
   before_action :require_editor, only: [:show, :edit]
   ```
