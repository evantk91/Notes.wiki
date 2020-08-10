## Introduction
* it is common in React for data to flow from top to bottom through props (parent component to children components)
* if a prop needs to be passed down several levels, but is only used by the one components
* React Context is an alternative solution to sharing data across components without having to pass props down manually at every level
## React.createContext
* returns a **Context** object
* **Context** object contains two components: **Provider** and **Consumer**  
