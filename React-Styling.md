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