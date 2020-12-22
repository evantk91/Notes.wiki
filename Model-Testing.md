## Introduction
* models represent the entities and interactions in a web application's problem domain: the area of knowledge surrounding a problem
* a model can define each entity, describe the shape of data stored for each entity, validate the data, store it in a database and interact with it
* TDD techniques can be used to develop the model layer with the Mongoose package and a MongoDB database
* model tests are typically faster than feature-level or server-level tests
## Path Definition
* model tests should check if
   * model is defined
   * model has an associated path
* The first test will cover this by creating an instance of the model with a name, then asserting that the name path can also be retrieved
 
   ```
   describe('Dinosaur', () => {
      describe('#name', () => {
         it('is a String', () => {
            const dino = new Dinosaur();
         });
      });
   });   
   ```
* Error code directs you to define a schema. In dinosaur.js, we define

   ```
   const DinosaurSchema = new Schema();
   ``` 
* let's modify the test to check the path.

   ```
   describe('Dinosaur', () => {
      describe('#name', () => {
         it('is a String', () => {
            const dino = new Dinosaur({ name: 'T-rex' });
            assert.strictEqual(dino.name, 'T-rex');
         });
      });
   });   
   ```
* we get an error that directs us to define a name path in dinosaur.js

   ```
   const DinosaurSchema = new Schema({ name: String });
   ```

   