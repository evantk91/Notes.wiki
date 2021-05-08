## Introduction
* processing of real world data often involves doing "work" on each member of a collection
* Collection processing method:
   * visit each element in a collection
   * test those elements with "work"
   * returns a new collection or resulting value
## Enumeration Versus Collection Processing Methods
* code can get confusing when we need to abstract out the "work" that we should apply to each element
* we need to understand:
   * capturing work using anonymous functions
   * passing arguments based on each visited element in the collection
   * gather a new collection or combine into an aggregate result  