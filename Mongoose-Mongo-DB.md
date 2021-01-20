## Introduction
* Mongoose - Node package that interacts with a running MongoDB database
* Data - digital information
* Database
   * structured set of data held in a computer
   * supports storage and manipulation of data
   * developer can write methods to create, read, update and delete information in the database
## Mongoose Collections and Documents
* stores data in 'binary' JSON documents
   * similar in structure to JavaScript objects
* **MongoDB** stores documents in a collection
   * Mongo **collection** is like a table in a relational database
   * each document is like a row in a spreadsheet
## Schemas
* **Mongoose** is a JavaScript library that provides methods to interact with a MongoDB database
* Mongoose translates JSON into BSON data in a MongoDB database
* Mongoose interactions are based on **Schema** and **Model** declarations
   * **schema** defines the shape of the documents
   * **model** maps to a mongoDB collection and its documents
* Mongoose's schema sets the structure of the document dynamically
   * each key in the schema will define a property in our documents which will be cast to an associated SchemaType

      ```
      const poemSchema = new mongoose.Schema({
         title: String
      });
      ```

* **path**
   * key-value pair in a schema
   * defines the name and the type of field in a MongoDB document
   * [] around a data type indicates an array

      ```
      const poemSchema = new mongoose.Schema({
         title: String,
         body: [String],
         published: Boolean
      })
      ```
* Validators
   * data validation is intended to provide guarantees about user input
   * Mongoose has several built-in validators

      ```
      const poemSchema = new mongoose.Schema({
         title: {
            type: String,
            required: true
         },
         body: {
            type: [String],
            required: true
         },
         published: {
            type: Boolean,
            required: true
         }
      })
      ```

## Models
   * a model maps to a collection in the MongoDB database
   * Schema provide the definition for a model
   * models are defined by passing a Schema instance into mongoose.model
   
      ```
      mongoose.model(modelName, schema);
      ```
   * models represent documents which can be saved and retrieved from our database
   * document creation and retrieval are handled by these models
## Creating Documents
   * models are classes with properties that we define in our schema
   * we can create instances of the model and save them to the database using .create()

      ```
      const Poem = mongoose.model('Poem', poemSchema);

      const poemProperties = {
         title: "Rewrite Reality",
         body: ["Re-imagine the consumption of the stagnant status quo",
                "No matter how nice you dress",
                "The emperor is still wearing no clothes"],
         published: false
      }
      
      runWithDatabase(async () => {
         await Poem.create(poemProperties);
      });
      ```
## Queries
* We can query the database for documents that were saved
* **.findOne()** returns a document matching the information passed

   ```
   runWithDatabase(async () => {
      Poem.create(poemProperties)
      
      const poemMatch = await Poem.findOne({ title: 'Rewrite Reality' });

      console.log(`Found poem: ${poemMatch.body}`);
   });
   ```

* .find() returns all documents that match a specified criteria

   ```
   runWithDatabase(async () => {
      Poem.create(manyPoems);
      let publishedPoems = await Poem.find({ published: true });
   });
   ```
## Methods
* Mongoose supports the creation of methods both on instances of documents and the model
* .statics() adds static "class" methods to the model

   ```
   poemSchema.statics.firstAlphabetically = function(callback) {
      return this.findOne({}).sort('title').exec(callback);
   }
   ```
* the example above returns the document of the model that is alphabetically first
* .methods() adds an instance method to documents

   ```
   poemSchema.methods.publish = function(callback) {
      this.published = true;
      return this.save()
   }
   ```
* the example above acts on one documents and sets the published flag to true
* .save() writes the JS object as a mongoDB document