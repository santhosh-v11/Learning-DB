# Database CRUD Operations (SQL & MongoDB)

This repository demonstrates basic **CRUD (Create, Read, Update,
Delete)** operations using both **SQL** and **MongoDB**.\
The purpose of this project is to understand how relational and NoSQL
databases handle data storage and manipulation.

------------------------------------------------------------------------

## Overview

In this project, I practiced performing CRUD operations using:

-   **SQL (Relational Database)**
-   **MongoDB (NoSQL Document Database)**

Both implementations perform the same operations but use different query
syntax.

------------------------------------------------------------------------


# SQL CRUD Operations

Example CRUD queries using a relational database table.

### Create

``` sql
INSERT INTO users (name, email)
VALUES ('Santhosh', 'santhosh@email.com');
```

### Read

``` sql
SELECT * FROM users;
```

### Update

``` sql
UPDATE users
SET name = 'Santhosh V'
WHERE id = 1;
```

### Delete

``` sql
DELETE FROM users
WHERE id = 1;
```

------------------------------------------------------------------------

# MongoDB CRUD Operations

Example CRUD queries using a MongoDB collection.

### Create

``` javascript
db.users.insertOne({
  name: "Santhosh",
  email: "santhosh@email.com"
});
```

### Read

``` javascript
db.users.find();
```

### Update

``` javascript
db.users.updateOne(
  { name: "Santhosh" },
  { $set: { name: "Santhosh V" } }
);
```

### Delete

``` javascript
db.users.deleteOne({ name: "Santhosh V" });
```

------------------------------------------------------------------------

## What I Learned

-   Basic CRUD operations in SQL and MongoDB
-   Difference between relational and NoSQL databases
-   Writing queries to manage and retrieve data
-   Understanding tables vs document collections

------------------------------------------------------------------------

## Tools Used

-   SQL (MySQL)
-   MongoDB
-   MongoDB Compass
-   Git & GitHub

------------------------------------------------------------------------

## Purpose

This project was created as a **learning exercise** to understand how
different databases perform CRUD operations and how data models differ
between relational and NoSQL systems.
