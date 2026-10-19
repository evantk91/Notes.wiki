* Google's Jetpack Architecture
   * lifecycle aware components - automatically handle device state changes
   * view model - component designed to securely store UI-related data
   * navigation component - replaces tangled routing logic with single graph
   * room - protective local database layer that catches SQL errors at compile time
* continuous quality loop
   * version control
   * code review
   * CI/CD automation
* key metrics and code structure
   * test coverage - percentage of the codebase verified by automated tests
   * cyclomatic complexity - measure of the distinct logical paths inside a function
   * code duplication - ensuring logic exists in only one place to prevent bug duplication
* Production checklist
   * full test coverage
   * consistent API contracts
   * thread safety
   * resource optimization
   * strategic logging
   * dependency conflicts