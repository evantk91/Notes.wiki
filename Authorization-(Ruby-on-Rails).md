## Introduction
* given specific users permissions to access certain parts of the site
* permissions are defined with an authorization system
* response cycle:
   * browser makes a request for a URL
   * the request hits the Rails router
   * Before the router sends the request on to the controller action, the app determines whether the user has access permission by looking at the user's role