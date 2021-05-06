## Destructuring Assignment
* Destructuring lets us be more concise and clear about what we want to pull out of a JS object

   ```
   const doggie = {
      name: 'Buzz',
      breed: 'Great Pyrenees',
      furColor: 'black and white',
      activityLevel: 'sloth-like'
   }

   const { name, breed } = doggie;
   ```
* JS engine looks inside the objects for attributes name and breed and assigns the values associated with those keys to the corresponding variable names
* We can use destructuring assignments with arrays

   ```
   const dogs = ['Great Pyrenees', 'Pug', 'Bull Mastiff'];
   const [medium, small, giant] = dogs;
   ```
* We can destructure strings using String.prototype.split()

   ```
   const dogsName = 'Sir Woody BarksALot';
   const [title, lastName] = dogsName.split(' ');
   ```
## Default value
* function arguments can be given a default value that is used unless an argument is passed in at the function call
* the parameter with a default value is typically listed last

   ```
   function discountedPrice(itemPrice, discount = 0.25) {
      return itemPrice - (itemPrice * 0.25);
   }
   ```
## Rest parameter
* allows you to collect the rest of your remaining arguments that you are passing into your function into an array
* we might not know exactly how many arguments we want to pass into a function
   
   ```
   function muppetLab(a, b, ...muppets) {
      console.log(muppets);
   }

   muppetLab("Dr. Bunson", "Beaker", "Miss Piggy", "Kermit", "Animal"); => 
   prints ["Miss Piggy", "Kermit", "Animal"]
   ```
## Spread Operator
* allows us to pass elements of an array into a function as an argument
  
   ```
   function add(a, b, c) {
      return a + b + c;
   }
   const arr = [1, 2, 3];

   add(...arr);
   ```
* Whether rest or spread is used, depends on the context
   * rest is used upon defining a function and its arguments
   * spread is used when a function is called
## Object Assign
* allows us to combine properties from multiple objects into a single object
* the first argument is the object into which all of the properties are merged
* every additional object is an object whose properties we merge into the first argument
* if multiple objects have the same key, the last key defined overwrites the key-value pair

   ```
   Object.assign({ eggs: 3 }, { chocolateChips: '1 cup', flour: '2 cups' }, { flour: '1/2 cup' });

   //Object = {eggs: 3, chocolateChips: '1 cup', flour: '1/2 cup'}
   ```
* Object.assign() can be used to create a new object instead of modifying or overwriting an existing object
* this is done by passing in an empty object

   ```
   function nondestructivelyUpdateObject(obj, key, value) {
      return Object.assign({}, obj, { [key]: value });
   }
   ```
* non-destructive updates are actually more _performant_

