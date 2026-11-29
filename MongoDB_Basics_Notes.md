# MongoDB Basics --- Learning Notes

> Beginner-friendly notes based on my MongoDB basics practice.\
> These notes cover databases, collections, documents, and basic CRUD
> commands.

## 1. What is MongoDB?

MongoDB is a **NoSQL, document-oriented database** used to store and
manage data.

-   It stores data as **documents**.
-   Documents are grouped into **collections**.
-   Collections are stored inside **databases**.
-   MongoDB stores documents internally in **BSON** (Binary JSON)
    format.

## 2. MongoDB structure

The hierarchy is:

**Database → Collection → Document → Field**

  Term         Meaning                        MySQL comparison
  ------------ ------------------------------ ------------------
  Database     Organizes related data         Database
  Collection   Group of documents             Table
  Document     One record containing fields   Row
  Field        A named value in a document    Column

Example document:

``` javascript
{
  name: "Kiran",
  age: 22,
  department: "CSE"
}
```

Here, `name`, `age`, and `department` are fields.



## 3A. JSON and BSON

### What is JSON?

**JSON (JavaScript Object Notation)** is a text-based format used to represent and exchange data using key-value pairs.

Example:

```json
{
  "name": "Kiran",
  "age": 22,
  "department": "CSE"
}
```

JSON is easy for humans to read and is commonly used when applications exchange data, such as through APIs.

### What is BSON?

**BSON (Binary JSON)** is a binary-encoded format for representing documents. MongoDB uses BSON to store documents internally.

BSON looks similar to JSON when written in MongoDB shell examples, but it is stored in a binary representation.

### JSON vs BSON

| JSON | BSON |
|---|---|
| Text-based format | Binary-encoded format |
| Easy for humans to read | Designed for efficient storage and processing |
| Supports common JSON data types | Supports additional data types, such as Date and ObjectId |
| Commonly used for data exchange | Used by MongoDB to store documents |

### Why does MongoDB use BSON?

MongoDB uses BSON because it:
- Supports more data types than standard JSON, including dates and ObjectIds.
- Stores documents in a structured binary representation.
- Supports efficient traversal and processing by MongoDB.

**Important:** BSON is not simply "faster JSON" in every situation. Its benefits include its richer data types and its suitability for MongoDB's document storage and processing.

### Does MySQL use JSON?

MySQL is a relational database. It mainly stores data in tables, rows, and columns. It also supports a native `JSON` data type for columns that need to hold JSON documents.

Example:

```sql
CREATE TABLE Student (
    id INT PRIMARY KEY,
    details JSON
);

INSERT INTO Student (id, details)
VALUES (1, '{"name":"Kiran","age":22,"department":"CSE"}');
```

So, do not remember it as "MongoDB uses BSON and MySQL uses JSON for all data."

The accurate comparison is:

- **MongoDB:** Stores documents internally in BSON format.
- **MySQL:** Stores relational data in tables and also supports JSON columns when needed.

### Quick memory tip

- JSON = readable text format for representing and exchanging data.
- BSON = binary format used internally by MongoDB for document storage.
- MySQL JSON = an optional MySQL column type, not the format used for every MySQL table.


## 3. MongoDB vs MySQL

  MySQL                            MongoDB
  -------------------------------- ------------------------------------
  Relational database              NoSQL document database
  Stores data in tables            Stores data in collections
  Records are rows                 Records are documents
  Columns define table structure   Documents can have flexible fields
  Common query language: SQL       Uses MongoDB query methods

**Remember:** A collection is similar to a table, and a document is
similar to a row. They are comparisons, not exactly the same thing.

## 4. Select or create a database

``` javascript
use College
```

This switches to the `College` database. MongoDB creates the database
when data is first stored in it.

Show databases:

``` javascript
show dbs
```

Show the currently selected database:

``` javascript
db
```

## 5. Create a collection

Syntax:

``` javascript
db.createCollection("collectionName")
```

Example:

``` javascript
db.createCollection("Students")
```

Show collections in the current database:

``` javascript
show collections
```

**Important:** MongoDB can create a collection automatically when you
first insert a document into it. So, calling `createCollection()` is
optional for many basic use cases.

## 6. CRUD operations

CRUD stands for:

  Letter   Operation   Purpose
  -------- ----------- ---------------
  C        Create      Insert data
  R        Read        Retrieve data
  U        Update      Modify data
  D        Delete      Remove data

The examples below use a collection named `Students`.

### A. Create --- Insert documents

Insert one document:

``` javascript
db.Students.insertOne({
  name: "Kiran",
  age: 22,
  department: "CSE"
})
```

Insert multiple documents:

``` javascript
db.Students.insertMany([
  { name: "Rahul", age: 21, department: "ECE" },
  { name: "Priya", age: 23, department: "CSE" }
])
```

-   `insertOne()` inserts one document.
-   `insertMany()` inserts multiple documents.

### B. Read --- Retrieve documents

Display all documents:

``` javascript
db.Students.find()
```

Display one matching document:

``` javascript
db.Students.findOne({ name: "Kiran" })
```

Display all documents matching a condition:

``` javascript
db.Students.find({ age: 22 })
```

**Difference:** - `find()` returns all matching documents. - `findOne()`
returns only one matching document.

### C. Update --- Modify documents

The `$set` operator changes the specified field value.

Update one matching document:

``` javascript
db.Students.updateOne(
  { name: "Kiran" },
  { $set: { age: 25 } }
)
```

Update all matching documents:

``` javascript
db.Students.updateMany(
  { department: "ECE" },
  { $set: { department: "CSE" } }
)
```

-   First argument: filter (which document or documents to find).
-   Second argument: update operation (what to change).
-   `updateOne()` updates one matching document.
-   `updateMany()` updates all matching documents.

Example result fields:

-   `acknowledged`: whether the operation was acknowledged.
-   `matchedCount`: number of documents matching the filter.
-   `modifiedCount`: number of documents actually modified.

### D. Delete --- Remove documents

Delete one matching document:

``` javascript
db.Students.deleteOne({ name: "Kiran" })
```

Delete all matching documents:

``` javascript
db.Students.deleteMany({ department: "ECE" })
```

-   `deleteOne()` deletes one matching document.
-   `deleteMany()` deletes all matching documents.

**Be careful:** Check the filter before running an update or delete
command.

## 7. Drop a collection or database

Delete a collection:

``` javascript
db.Students.drop()
```

Delete the currently selected database:

``` javascript
db.dropDatabase()
```

**Remember:** - `db.Students.drop()` removes the `Students`
collection. - `db.dropDatabase()` removes the currently selected
database and its data.

These commands are destructive. Use them carefully.

## 8. Important syntax patterns to remember

You do not need to memorize every example word for word. Learn these
patterns and replace the collection name, field, condition, and value.

  --------------------------------------------------------------------------------------------------------
  Task                                Pattern
  ----------------------------------- --------------------------------------------------------------------
  Insert one                          `db.collection.insertOne({ field: value })`

  Insert many                         `db.collection.insertMany([{...}, {...}])`

  Read all                            `db.collection.find()`

  Read by condition                   `db.collection.find({ field: value })`

  Read one match                      `db.collection.findOne({ field: value })`

  Update one                          `db.collection.updateOne({ filter }, { $set: { field: value } })`

  Update many                         `db.collection.updateMany({ filter }, { $set: { field: value } })`

  Delete one                          `db.collection.deleteOne({ filter })`

  Delete many                         `db.collection.deleteMany({ filter })`

  Drop collection                     `db.collection.drop()`

  Drop database                       `db.dropDatabase()`
  --------------------------------------------------------------------------------------------------------

## 9. Common mistakes to avoid

1.  **Missing comma in update methods**

    Incorrect:

    ``` javascript
    db.Students.updateMany(
      { department: "ECE" }
      { $set: { department: "CSE" } }
    )
    ```

    Correct:

    ``` javascript
    db.Students.updateMany(
      { department: "ECE" },
      { $set: { department: "CSE" } }
    )
    ```

2.  **Missing closing braces**

    Check that every `{` has a matching `}` and every `(` has a matching
    `)`.

3.  **Confusing `find()` and `findOne()`**

    `find()` returns all matching documents; `findOne()` returns one
    matching document.

4.  **Confusing `updateMany()` with updating a database**

    `updateMany()` updates all documents matching a condition in one
    collection. It does not update the entire database.

5.  **Using the wrong collection name**

    Use the collection name you actually created. MongoDB collection
    names are case-sensitive in normal use.

6.  **Forgetting the comma between update arguments**

    `updateOne()` and `updateMany()` take a filter and an update
    document, separated by a comma.

## 10. Practice questions

Try these without looking at the examples:

1.  Switch to a database named `College`.
2.  Create a collection named `Students`.
3.  Insert one student: name `Anu`, age `20`, department `CSE`.
4.  Insert two documents using `insertMany()`.
5.  Display all documents.
6.  Find students whose department is `CSE`.
7.  Find one student whose name is `Anu`.
8.  Update Anu's age to `21` using `updateOne()`.
9.  Change all `ECE` students to `CSE` using `updateMany()`.
10. Delete one document where the name is `Anu`.
11. Display all collections.
12. Write the commands to drop a collection and to drop a database.

## 11. Quick revision

-   MongoDB is a NoSQL, document-oriented database.
-   Data is stored as documents in BSON format.
-   Documents are grouped into collections.
-   Collections belong to databases.
-   `insertOne()` inserts one document.
-   `insertMany()` inserts multiple documents.
-   `find()` retrieves matching documents.
-   `findOne()` retrieves one matching document.
-   `updateOne()` updates one matching document.
-   `updateMany()` updates all matching documents.
-   `$set` changes a field value.
-   `deleteOne()` deletes one matching document.
-   `deleteMany()` deletes all matching documents.
-   `drop()` deletes a collection.
-   `dropDatabase()` deletes the current database.

## My learning approach

I am learning MongoDB by understanding what each command does and
practising its syntax. Instead of memorizing every query, I focus on the
basic patterns and write queries repeatedly.

**Learn the pattern → Understand the condition → Practise writing the
query.**
