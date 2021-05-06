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
## rest parameter
* allows you to collect the rest of your remaining arguments that you are passing into your function into an array
* we might not know exactly how many arguments we want to pass into a function
   
   ```
   function muppetLab(a, b, ...muppets) {
      console.log(muppets);
   }

   muppetLab("Dr. Bunson", "Beaker", "Miss Piggy", "Kermit", "Animal"); => 
   prints ["Miss Piggy", "Kermit", "Animal"]
   ```