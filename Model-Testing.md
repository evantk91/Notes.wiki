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
## Hooks
* Recall some good TDD practices:
   * make your tests expressive by writing them in four phases (setup, exercise, verify, cleanup)
   * make your tests isolated with setup and teardown phases
   * follow red, green, refactor
* the setup can be written in a **beforeEach** hook provided by Mocha
* before each test, we connect the database and drop any old data:

   ```
   beforeEach(async () => {
      await mongoose.connect(databaseUrl, options);
      await mongoose.connection.db.dropDatabase();
   })
   ```

* dropping the database before each test ensures that the test is isolated
* the teardown can be written in a **afterEach** hook provided by Mocha
* after each test, we disconnect from the database:

   ```
   afterEach(async () => {
      await mongoose.disconnect();
   })
   ```
* we can refactor these functions as follows:

   ```
   beforeEach(connectAndDrop);
   afterEach(disconnect);
   ```
## Validation
* models values can be validated
* Mongoose has a custom validator function that receives the value to validate
* we can test validation by
   * creating an instance of the model with validators and executing the validations with validateSync
   * any validation errors will be stored in [instance].errors.[path]

   ```
   describe('#count', () => {
      it('is invalid with 11', () => {
         const dino = new Dinosaur({
            name: 'T-rex',
            count: 11,
            risk: 'High'
         })
         dino.validateSync();
         assert.ok(dino.errors, 'model should have validation errors');
      });
   });
   ```
* in the model file, we define the validator function and call it in the schema,

   ```
   const validator = function(args) {
      return false;
   }

   const DinosaurSchema = new Schema(
      {
         name: {type: String, required: true},
         count: {
            type: Number,
            validate: validator
         },
         risk: {type: String}
      }
   );
   ```
* The current code passes, but
   * the validation error message is not useful
   * the validation function will invalidate any count
* Error messages can be defined in schema

   ```
   describe('#count', () => {
      it('is invalid with 11', () => {
         const dino = new Dinosaur({
            name: 'T-rex',
            count: 11,
            risk: 'High'
         })
         dino.validateSync();
         assert.strictEqual(dino.errors.count.message, 'Cannot hold more than 10 dinosaurs');
      });
   });
   ```

   ```
   const validator = function(args) {
      return false;
   }

   const DinosaurSchema = new Schema(
      {
         name: {type: String, required: true},
         count: {
            type: Number,
            validate: [validator, 'Cannot hold more than 10 dinosaurs.']
         },
         risk: {type: String}
      }
   );
   ```
* We write an additional test to drive the implementation of the proper validation function

   ```
   it('is valid with 10', () => {
      const dino = new Dinosaur({
         name: 'Triceratops',
         count: 10,
         risk: 'Low'
      });
      dino.validateSync();
      assert.isUndefined(dino.errors, 'model should be valid');
   });
   ```
* we can rewrite the validator function as

   ```
   const validator = function(args) {
      return value <= 10;
   }
   ```
## Methods
* Two types of methods
   * static methods - operate on the collection of documents
   * instance methods - called by an instance of a model
* a server level error may direct you to drop down to the model level and write more tests
* For example, find dinosaur by name can be tested at the model level as follows
   
   ```
   describe('.findByName', () => {
      it('returns the first match on name', async () => {
         const fields = {
            name: 'Pterodactyl',
            count: 5,
            risk: 'Low'
         };
         const dino = new Dinosaur(fields);
         await dino.save();

         const stored = await Dinosaur.findByName('Pterodactyl');

         assert.include(stored, fields);
      });
   });
   ```

* the method can then be implemented as follows as a static method

   ```
   DinosaurSchema.statics.findByName = function(name, callback) {
      return this.findOne({ name: name }, callback);
   }
   ```
* instance methods act on one instance of the model
* For example, a method that increases the count of a dinosaur. We write a test for breed as follows

   ```
   describe('#breed', () => {
      it('increases count by 1', () => {
         const start = 3;
         const end = 4;
         const dino = new Dinosaur({
            name: 'Stegosaurus',
            count: start,
            risk: 'Low'
         })
         dino.breed();
         assert.strictEqual(dino.count, end);
      });
   });
   ```    
* the breed method is then implemented as an instance method as follows

   ```
   DinosaurSchema.methods.breed = function() {
      this.count = this.count + 1;
   };
   ```