# Table of Contents

1. [Lesson 69: Section Intro](#lesson-69-section-intro)
2. [Lesson 70: What is Mongo DB?](#lesson-70-what-is-mongodb)
3. [Lesson 74: Creating a Local Database](#lesson-74-creating-a-local-database)
4. [Lesson 75: CRUD: Creating Documents](#lesson-75-crud-creating-documents)
5. [Lesson 76: CRUD: Querying (Reading) Documents](#lesson-76-crud-querying-reading-documents)
6. [Lesson 77: CRUD: Updating Documents](#lesson-77-crud-updating-documents)
7. [Lesson 78: CRUD: Deleting Documents](#lesson-78-crud-deleting-documents)
8. [Lesson 79: Using the Compass App for CRUD Operations](#lesson-79-using-the-compass-app-for-crud-operations)
9. [Lesson 80: Creating a Hosted Database with Atlas](#lesson-80-creating-a-hosted-database-with-atlas)
10. [Lesson 81: Connecting to Our Hosted Database](#lesson-81-connecting-to-our-hosted-database)

# Lesson 69: Section Intro

In this section we will learn how to install MongoDB, how to create databases, how to insert data into a database, query data in multiple ways and much more.

# Lesson 70: What is MongoDB?

MongoDB is a NoSQL database (opposite from more traditional, relational databases). In MongoDB, each database can contain one or more "collections". we can think of collections as the tables in a relational database. Each collection can contain one or more data structures called "documents", which can be seen as the "rows" in relational databases. One document contains the data about one single entity, for example one blog post, one user, a review, etc.

The cocclection is like the parent structure that contains all these entities. For example, a "blog" collection will contain all the "posts", and we can also think about the "users" or "reviews" collections.

Documents have a data format that looks a lot like JSON. This will make our work easier when we start dealing with these documents.

According to MongoDB website: "**MongoDB is a document database with the scalability and flexibility that you want with the querying and indexing that you need**".

The key MongoDB features are:

- **Document based**: MongoDB stores data in documents (field.value pair data structures, NoSQL).
- **Scalable**: It is very easy to distribute data accross multiple machines as our users and amount of data grows.
- **Flexible**: There is no need to define a document data schema before filling it with data, so each document can have different number and type of fields. and we can change those fields all the time.
- **Performant**: Thanks to features like embebded data models, indexing, sharding, flexible documents, native duplication, etc,
- MongoDB is a free and open-source database, published under the SSPL license.

> [!NOTE] MongoDB is probably the most used database with Node.js.

We are now going to dive deeper on **documents**. Going back to the blog post example, the following could be the structure of a blog post document:

```json
{
    "_id": ObjectID('93752093722634926'),
    "title": "Rockets, Cars and MongoDB",
    "author": "Elon Musk",
    "length": 3280,
    "published": true,
    "tags": ["MongoDB", "space", "ev"],
    "comments": [
        { "author": "Jonas", "text": "Interesting stuff!" },
        { "author": "Bill", "text": "How did you do it?" },
        { "author": "Jeff", "text": "My rockets are better" }
    ]
}
```

MongoDB uses a data format similar to JSON, called **BSON**. It is the same as JSON, but it is typed, meaning that all values will have a data type such as "string", "boolean", "date", "integer", "double", "object", ... This means all MongoDB documents are typed, in opposition to JSON.

Like JSON, BSON documents will also have fields and data stored in key-value pairs. On the other hand, in relational databases each field is called a "column".

BSON is a more flexible structure than a table. In the example above, we can see how we can store arrays of data, allowing multiple values for the same field. This is not allowed in relational databases.

Another important feature in MongoDB is the concept of "embedded documents": we can see that in the "comments" aray we have three objects, and each of them could be a single document itself. This process of embedding or **denormalising** is basically to include some related data all into one single document. This could be a good practice sometimes, but not always, though.

The opposite of denormalising is normalising, and it is what we always do in relational databases: since we cannot embed data, the solution is to create a whole new table for the comments and then "join" the table by referencing some id.

The maximun size for a BSON file is 16Mb. each document contains a unique **id** which is used as its primary key. It is automatically created with the "ObjectID" data type each time there is a new document, so we do not have to worry about it.

# Lesson 74: Creating a Local Database

We are going to create our first database in MongoDB using the Mongo Shell. we do so by using the `use` command, and then the name of the database we want to create.

```shell
test> use natours-test
```

The `use` command is used to switch to an existing database. But if we specify the name of a database that does not exist, it will automatically create it as a new one.

The shell will respond with the message `test> use natours-test`: it created the database, and also switched to it.

Now, this database is ready to receive some data. Inside a database we have collections, which have documents in them. In the Mongo Shell we always create documents. Of course, we have to create those documents inside collections. We specify the collection before we create the document. For that, we use the following command: `db.tours.insertMany()`, where "db" is the current database, "tours" is the collection and `insertMany()` is the function we use to add new documents. If the collection we specify is not yet created, it will be created automatically as soon as we run the command.

When we want to create just one document, we should use the `insertOne()` function instead of `inserrtMany()`.

In order to add a document, we can pass a JS object as an argument for the `insertMany()` or `insertOne()` function. MongoDB will convert it to JSON and BSON:

```shell
natours-test> db.tours.insertOne({ name: "The Forest Hiker", price: 297, rating: 4.7 })
```

Once executed the command, we have created our first document in the database. The shell will respond with the ObjectId of the new created document:

```shell
{
  acknowledged: true,
  insertedId: ObjectId('6660d052ee637a9e0c04a831')
}
```

We can use `db.tours.find()` to query the "tours" collection, and we will see our newly created document:

```shell
natours-test> db.tours.find()
[
  {
    _id: ObjectId('6660d052ee637a9e0c04a831'),
    name: 'The Forest Hiker',
    price: 297,
    rating: 4.7
  }
]
```

Another useful command is `show dbs`, which will show us all the databases that we have in MongoDB:

```shell
natours-test> show dbs
admin         40.00 KiB
config        92.00 KiB
local         72.00 KiB
natours-test  40.00 KiB
```

There we can see our newly created "natours-test" database, along with other databases that mongoDB creates automatically. we can then use the `use` command to switch to one of these databases.

We can use `show collections` on one of our databases to see the collections in it:

```shell
natours-test> show collections
tours
```

If we want quit the mongo Shell we just have to use the `quit()` command:

```shell
natours-test> quit()

Saving session...
...copying shared history...
...saving history...truncating history files...
...completed.

[Process completed]
```

# Lesson 75: CRUD: Creating Documents

We have already created the "natours-test" database, a new collection called "tours" and our first document in there. In order to do that, we used the `insertOne()` function.

We can as well create several documents at the same time, using the `insertMany()` function. `insertMany()` accepts an array of multiple objects (`db.tours.insertMany([{}, {}])`). We can even have different fields for each document (thanks to MongoDB's flexibility, documents within the same collection do not need to have the same structure):

```shell
natours-test> db.tours.insertMany([{ name: "The Sea Explorer", price: 497, rating: 4.8 }, { name: "The Snow Adventurer", price: 997, rating: 4.9, difficulty: "easy" }])
```

After executing the commnad, we get the response, including the ids for the 2 new documents that were created:

```shell
{
  acknowledged: true,
  insertedIds: {
    '0': ObjectId('66615f80271fdcfb6e04a831'),
    '1': ObjectId('66615f80271fdcfb6e04a832')
  }
}
```

We can execute the `find()` function in order to check these documents:

```shell
natours-test> db.tours.find()
[
  {
    _id: ObjectId('6660d052ee637a9e0c04a831'),
    name: 'The Forest Hiker',
    price: 297,
    rating: 4.7
  },
  {
    _id: ObjectId('66615f80271fdcfb6e04a831'),
    name: 'The Sea Explorer',
    price: 497,
    rating: 4.8
  },
  {
    _id: ObjectId('66615f80271fdcfb6e04a832'),
    name: 'The Snow Adventurer',
    price: 997,
    rating: 4.9,
    difficulty: 'easy'
  }
]
```

# Lesson 76: CRUD: Querying (Reading) Documents

We already know that we can query all the documents in a collection by using the `find()` function, without passing in anything.

If we want to get one specific tour, and we already know its name, we can use the `filter()` function passing in a **filter object**:

```shell
natours-test> db.tours.find({ name: "The Forest Hiker" })
[
  {
    _id: ObjectId('6660d052ee637a9e0c04a831'),
    name: 'The Forest Hiker',
    price: 297,
    rating: 4.7
  }
]
```

We can do the same with different properties, like the difficulty:

```shell
natours-test> db.tours.find({ difficulty: "easy" })
[
  {
    _id: ObjectId('66615f80271fdcfb6e04a832'),
    name: 'The Snow Adventurer',
    price: 997,
    rating: 4.9,
    difficulty: 'easy'
  }
]
```

Of course, if there were more tours with the dificulty set to "easy", they would have been included in the results.

We can take this to the next level by using a special query operator. For instance, we want to look for tours which have a price below 500. For that, we also use the `find()` function, passing in a filter object, which will include yet another filter object, where we set the `$lte` operator to 500:

```shell
natours-test> db.tours.find({ price: {$lte: 500} })
[
  {
    _id: ObjectId('6660d052ee637a9e0c04a831'),
    name: 'The Forest Hiker',
    price: 297,
    rating: 4.7
  },
  {
    _id: ObjectId('66615f80271fdcfb6e04a831'),
    name: 'The Sea Explorer',
    price: 497,
    rating: 4.8
  }
]
```

> [!NOTE] `lte` stands for "Less than or equal". The `$` character is reserved in MongoDB for these type of operators. The query operators available are described in the following webpage: https://www.mongodb.com/docs/manual/reference/operator/query/.

It is kind of weird that we have to use objects in order to specify this type of conditions. But thinking it in more depth, it is the only way er can specify more than one value.

We can also look for two search criteria at the same time. For instance, we could want to look for tours with price less than 500, and also the rating greater or equal to 4.8. We can do so adding the "rating" field to the filter object:

```shell
natours-test> db.tours.find({ price: {$lt: 500}, rating: {$gte: 4.8} })
[
  {
    _id: ObjectId('66615f80271fdcfb6e04a831'),
    name: 'The Sea Explorer',
    price: 497,
    rating: 4.8
  }
]
```

In this case we are using an "AND" query (we want both conditions to be true). We could also want to use an "OR" query, so that it returns the results that match at least one of the conditions set. For that, we use the `$or` operator, and then we specify an array, which includes the two conditions that we want to be true. Each condition should be a filter object:

```shell
natours-test> db.tours.find( {$or: [ {price: {$lt: 500}}, {rating: {$gte: 4.8}}]} )
[
  {
    _id: ObjectId('6660d052ee637a9e0c04a831'),
    name: 'The Forest Hiker',
    price: 297,
    rating: 4.7
  },
  {
    _id: ObjectId('66615f80271fdcfb6e04a831'),
    name: 'The Sea Explorer',
    price: 497,
    rating: 4.8
  },
  {
    _id: ObjectId('66615f80271fdcfb6e04a832'),
    name: 'The Snow Adventurer',
    price: 997,
    rating: 4.9,
    difficulty: 'easy'
  }
]
```

BEsides our filter object, we can pass in an object for **projection**. What projection means is that we only want to select some of the fields in the output:

```shell
natours-test> db.tours.find( {$or: [ { price: {$gt: 500} }, { rating: {$gte: 4.8} }]}, {name: 1})
[
  {
    _id: ObjectId('66615f80271fdcfb6e04a831'),
    name: 'The Sea Explorer'
  },
  {
    _id: ObjectId('66615f80271fdcfb6e04a832'),
    name: 'The Snow Adventurer'
  }
]
```

When we saying `{name: 1}`, we are specifying that we only want the name selected. The other fields will not appear in this case.

This is of course only the surface, but througout the coirse we will see some more operators.

# Lesson 77: CRUD: Updating Documents

In order to update one document we can use the function `updateOne()`. Similar to `insertOne()`, we also have available `updateMany()` in order to update several documents at the same time.

For `insertOne()` to work, first we have to pass in the document we want to update and second, the data to be updated:

- So the first argument should be a filter object (it will have to query for the document we want to update).
- The second should be an object that makes use of the `$set` operator. Then we have to create yet another object, in which we can specify the property we want to change and the value we want to set it to.

```shell
natours-test> db.tours.updateOne({name: "The Snow Adventurer"}, {$set: {price: 597}})
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 1,
  modifiedCount: 1,
  upsertedCount: 0
}
```

If the query defined by the filter object had matched several documents, only the first one would have been updated. If we know in advance that our query will match multiple documents, then we should use `updateMany()`.

We can now query all the documents, to see if the changes were effectively applied:

```shell
natours-test> db.tours.find()
[
  {
    _id: ObjectId('6660d052ee637a9e0c04a831'),
    name: 'The Forest Hiker',
    price: 297,
    rating: 4.7
  },
  {
    _id: ObjectId('66615f80271fdcfb6e04a831'),
    name: 'The Sea Explorer',
    price: 497,
    rating: 4.8
  },
  {
    _id: ObjectId('66615f80271fdcfb6e04a832'),
    name: 'The Snow Adventurer',
    price: 597,
    rating: 4.9,
    difficulty: 'easy'
  }
]
```

We can also create properties that do not exist, and assign them values. This works in the same way, but specifying a non-existing propoerty in the second argument.

To illustrate this, we can imagine we want to make some tours a "premium" feature, adding the "premium" property with a value of "true". Premium tours are those with a price greater than 500 and a rating greater or equal to 4.8:

```shell
natours-test> db.tours.updateMany({price: {$gt: 500},rating: {$gte:4.8}}, {$set: {premium: true}})
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 1,
  modifiedCount: 1,
  upsertedCount: 0
}
```

We can check the results again, to see if the changes were applied:

```shell
natours-test> db.tours.find()
[
  {
    _id: ObjectId('6660d052ee637a9e0c04a831'),
    name: 'The Forest Hiker',
    price: 297,
    rating: 4.7
  },
  {
    _id: ObjectId('66615f80271fdcfb6e04a831'),
    name: 'The Sea Explorer',
    price: 497,
    rating: 4.8
  },
  {
    _id: ObjectId('66615f80271fdcfb6e04a832'),
    name: 'The Snow Adventurer',
    price: 597,
    rating: 4.9,
    difficulty: 'easy',
    premium: true
  }
]
```

With `updateOne()` and `updateMany()` we can replace part of one or several documents. But we can also replace a document completely. For that, we use the `replaceOne()` or `replaceMany()` functions, passing in similar properties.

# Lesson 78: CRUD: Deleting Documents

In order to delete documents in MongoDB we have the `deleteOne()` and `deleteMany()` functions available, to delete single documents or many documents at the same time. We will then have to pass in a filter object with the query we want to match. The documents matching that query will then be deleted.

Just like before, `deleteOne()` will only work for the first document matching our query, and `deleteMany()` will work or all the documents matching the query.

As an example, we will delete all the tours with a rating less than 4.8:

```shell
natours-test> db.tours.deleteMany({ rating: {$lt: 4.8} })
{ acknowledged: true, deletedCount: 1 }
```

We can now check the results:

```shell
natours-test> db.tours.find()
[
  {
    _id: ObjectId('66615f80271fdcfb6e04a831'),
    name: 'The Sea Explorer',
    price: 497,
    rating: 4.8
  },
  {
    _id: ObjectId('66615f80271fdcfb6e04a832'),
    name: 'The Snow Adventurer',
    price: 597,
    rating: 4.9,
    difficulty: 'easy',
    premium: true
  }
]
```

If we want to delete all the documents in the collection, we will just have to pass in the empty object to the `deleteMany()` function:

```shell
natours-test> db.tours.deleteMany({})
```

> [!NOTE] It works like this because the empty object `{}` is a condition that all the documents match.

# Lesson 79: Using the Compass App for CRUD Operations

Instead of using the terminal to work with MOngoDB we can also use an App with a Graphical User Interface (GUI) which MongoDB provides us, called **Compass**. We can download and install it from the [MongoDB webpage](https://www.mongodb.com/try/download/compass).

Once in Compass, we can create a new **connection**. In order to create a new connection, we have to make sure that our MongoDB server is running in the background. For a local database we already have the data pre-filled (Hostname: localhost, Port: 27017), so we do not have to add anything else, just hit "CONNECT".

Once connected, we will see all the databases that we locally have in our computer, including the "natours-test" database. We can check that is OK by executing the command `show dbs` in the Terminal.

Using the GUI we can do things like creating, updating or deleting documents. We can see the changes in the Terminal, by executing the command `db.tours.find()`. We can also query for documents, by using filter objects like the ones we use in the Terminal. We can even use projections.

# Lesson 80: Creating a Hosted Database with Atlas

for developing our project we will not use a local database on our computer Instead, we will use a remote database hosted on a service called **Atlas**, which is owned by the same company that develops MongoDB. We can access this service on the [MongoDB webpage](https://www.mongodb.com/atlas).

Atlas is a so called "Database as a Service" provider, which takes all the pain of managing and scaling databases from us. It is also a great advantage to have our data in the cloud, because this way we can develop our application from everywhere and, most important, we do not have to export data from our local database and then upload it to a hosted database once we are ready to deploy our application.

We can start by creating a free account. Then, we can create our first remote database. For that, we have to click on the "NEW PROJECT" option. Then we will have to give it a name, for instance "natours-app". Before finishing the process, we should give ourselves the "Project Owner" permission (which should be already set by default).

Once the project is created, we have to create a **cluster**. A cluster is basically an instance of our database. We can opt for a free cluster. After creating the user, we will have a blank remote database we can connect to our development environment.

# Lesson 81: Connecting to Our Hosted Database

As our last step, we are going to connect our remote database to the Compass app and also to the Mongo Shell.

Before we can actully connect we have to a couple of things:

- We have to add our current IP Address so that the computer is able to connect to this cluster.
- We have to create a user.

Once we have done this, we can go to our project and edit our "config.env" file, to include the database password:

```env
NODE_ENV=development
PORT=3000
DATABASE_PASSWORD=kXJr24hVuU8SH8UJ
```

Later on, we will use this environment variable when we connect our application to the database.

The next step in Atlas is to select the option "CONNECT" from the "cluster" section, and choose a connction method, which will be: "Compass". Then, we can copy the connection string provided.

Then we can open up Compass and select the option "CONNECT", and the option "New window" there. We can then paste our connection string, and save the connection. When we click on the "CONNECT" button, we will have connected to our remote database. We will see the three databases that come pre-configured, and we can create a new database, called "natours". We will have to create our first collection ("tours") in order to complete the process. We can then create our first document in there.

We can test the changes in Atlas, in the "clusters" section, selecting the "cluste0" cluster and the tab "collections". There we will see the "tours" collection, containing the document we have just created.

Another thing we should do is to allow access to the cluster from everywhere. We can do this in the "Network Access" section. then, we have to click on "ADD IP ADDRESS"/"ALLOW ACCESS FROM EVERYWHERE".

> [!NOTE] This is not the best practice in terms of security, but will allow us to keep working if we switch computers during development, or change our network connection. Since we are not working with sensitive data, it is not really a big deal.

Now, as the last step, we will connect our Mongo Shell to this cluster. For that, we will have to select the cluster again, and select the "CONNECT" option. In there, we will have to select the Mongo Shell option, copy the connection string, open a Mongo Shell and paste the connection string:

```shell
franciscopadillalillo@Franciscos-Air ~ % mongosh "mongodb+srv://cluster0.y46cjve.mongodb.net/" --apiVersion 1 --username fcopadilla
```

In order to complete the connection, we will have to enter our password.
