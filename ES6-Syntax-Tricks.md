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