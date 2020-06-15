## Inline Styles
* style can be written as an attribute
* inline styles are written using double curly braces
   * outer curly braces inject JavaScript into JSX
   * inner curly braces creates a JavaScript object literal

```
<h1 style={{ color: 'red' }}>Hello world</h1>
``` 
* the style object can be stored in a variable
* variable then can be injected into the JSX

```
const style = {
   color: 'darkcyan',
   background: 'mintcream'
}

<h1 style={style}>Hello World</h1>
```
* every files scope is not visible from other files unless exported and imported
## Style Syntax
* style names are written in camelCase
* style values in px can be written as a number where px is assumed
* for units other than px, values need to be a string
## Sharing Styling Across Multiple Components
* styles can be made reuseable by keeping them in a separate JavaScript file
* styles can be exported and imported across multiple files