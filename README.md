# MongoDB Handbook

A beginner-friendly MongoDB guide using an E-Commerce application example.

## Table of Contents

1. Introduction
2. MongoDB Basics
3. Installing MongoDB
4. Basic Mongo Shell Commands
5. Creating Collections and Inserting Data
6. Reading Data (Find Queries)
7. Updating Documents
8. Deleting Documents
9. Indexing and Performance
10. Aggregation Framework
11. MongoDB Atlas (Cloud)
12. Aggregation Pipeline
13. MongoDB Indexes
14. Useful Admin Commands

---

# 1. Introduction

This handbook covers everything you need to start using MongoDB confidently.

We'll use an E-Commerce website example with three main collections:

- `products` → Product information
- `orders` → Customer orders
- `contacts` → Contact form messages

MongoDB stores data as documents in BSON (Binary JSON) format.

---

# 2. MongoDB Basics

## What is MongoDB?

MongoDB is a NoSQL document-oriented database.

Unlike traditional relational databases, MongoDB stores data in flexible JSON-like documents.

## Key Components

### mongod

The MongoDB server daemon.

Responsibilities:

- Handles client connections
- Stores data
- Processes queries

### mongosh

MongoDB Shell (CLI).

Used for:

- Running commands
- Executing queries
- Database administration

### MongoDB Compass

Official GUI tool for MongoDB.

Features:

- Browse collections
- Visualize documents
- Run queries
- Monitor performance

---

# 3. Installing MongoDB

Download MongoDB Community Edition:

https://www.mongodb.com/try/download/community

Recommended Tools:

- MongoDB Community Server
- MongoDB Compass
- MongoDB Shell (mongosh)

---

# 4. Basic Mongo Shell Commands

```javascript
show dbs
```

List all databases.

```javascript
use ecommerce
```

Create or switch to a database.

```javascript
show collections
```

List all collections.

```javascript
db.dropDatabase()
```

Delete the current database.

---

# 5. Creating Collections and Inserting Data

Switch to the database:

```javascript
use ecommerce
```

## Insert Products

```javascript
db.products.insertMany([
  {
    name: "Wireless Mouse",
    price: 799,
    category: "Electronics",
    stock: 120,
    ratings: 4.5,
    tags: ["computer", "accessory", "wireless"],
    createdAt: new Date()
  },
  {
    name: "Mechanical Keyboard",
    price: 2499,
    category: "Electronics",
    stock: 80,
    ratings: 4.8,
    tags: ["keyboard", "mechanical"],
    createdAt: new Date()
  },
  {
    name: "Gaming Laptop",
    price: 85999,
    category: "Computers",
    stock: 30,
    ratings: 4.6,
    tags: ["gaming", "laptop"],
    createdAt: new Date()
  }
]);
```

## Insert Orders

```javascript
db.orders.insertMany([
  {
    orderId: "ORD001",
    user: "John Doe",
    products: [
      {
        name: "Wireless Mouse",
        quantity: 1,
        price: 799
      },
      {
        name: "Mechanical Keyboard",
        quantity: 1,
        price: 2499
      }
    ],
    total: 3298,
    status: "Delivered",
    createdAt: new Date()
  },
  {
    orderId: "ORD002",
    user: "Jane Smith",
    products: [
      {
        name: "Gaming Laptop",
        quantity: 1,
        price: 85999
      }
    ],
    total: 85999,
    status: "Pending",
    createdAt: new Date()
  }
]);
```

## Insert Contact Messages

```javascript
db.contacts.insertMany([
  {
    name: "Alice",
    message: "Loved your website!",
    phone: "9876543210",
    createdAt: new Date()
  },
  {
    name: "Bob",
    message: "Do you have discounts on laptops?",
    phone: "9123456789",
    createdAt: new Date()
  },
  {
    name: "Carol",
    message: "I want to cancel my order.",
    phone: "9988776655",
    createdAt: new Date()
  }
]);
```

---

# 6. Reading Data (Find Queries)

## Find All Documents

```javascript
db.products.find()
```

## Pretty Print

```javascript
db.products.find().pretty()
```

## Filter by Field

```javascript
db.products.find({
  category: "Electronics"
})
```

## Comparison Operators

```javascript
db.products.find({
  price: { $gt: 1000 }
})
```

```javascript
db.products.find({
  price: {
    $gte: 1000,
    $lte: 50000
  }
})
```

## Logical Operators

```javascript
db.products.find({
  $or: [
    { category: "Electronics" },
    { stock: { $lt: 50 } }
  ]
})
```

## Projection

```javascript
db.products.find(
  {},
  {
    name: 1,
    price: 1,
    _id: 0
  }
)
```

## Sort and Limit

```javascript
db.products.find()
  .sort({ price: -1 })
  .limit(2)
```

---

# 7. Updating Documents

## Update One

```javascript
db.products.updateOne(
  { name: "Wireless Mouse" },
  {
    $set: {
      price: 899
    }
  }
)
```

## Update Many

```javascript
db.products.updateMany(
  {
    category: "Electronics"
  },
  {
    $inc: {
      stock: 10
    }
  }
)
```

## Add to Array

```javascript
db.products.updateOne(
  {
    name: "Wireless Mouse"
  },
  {
    $push: {
      tags: "new"
    }
  }
)
```

---

# 8. Deleting Documents

## Delete One

```javascript
db.contacts.deleteOne({
  name: "Alice"
})
```

## Delete Many

```javascript
db.orders.deleteMany({
  status: "Delivered"
})
```

---

# 9. Indexing and Performance

## Create Index

```javascript
db.products.createIndex({
  name: 1
})
```

## View Indexes

```javascript
db.products.getIndexes()
```

## Analyze Query Performance

```javascript
db.products.find({
  price: {
    $gt: 5000
  }
}).explain("executionStats")
```

---

# 10. Aggregation Framework

## Total Revenue

```javascript
db.orders.aggregate([
  {
    $group: {
      _id: null,
      totalRevenue: {
        $sum: "$total"
      }
    }
  }
])
```

## Group Orders by Status

```javascript
db.orders.aggregate([
  {
    $group: {
      _id: "$status",
      totalOrders: {
        $sum: 1
      }
    }
  }
])
```

## Lookup Example

```javascript
db.orders.aggregate([
  {
    $lookup: {
      from: "products",
      localField: "products.name",
      foreignField: "name",
      as: "productDetails"
    }
  }
])
```

---

# 11. MongoDB Atlas (Cloud)

## Setup Steps

1. Create an account.
2. Create a free cluster.
3. Whitelist your IP.
4. Create a database user.
5. Connect using the provided connection string.

Atlas URL:

https://cloud.mongodb.com

---

# 12. Aggregation Pipeline

## Create Sample Collection

```javascript
db.sales.insertMany([
  {
    _id: 1,
    item: "Apple",
    price: 10,
    quantity: 5,
    category: "Fruit"
  },
  {
    _id: 2,
    item: "Banana",
    price: 5,
    quantity: 10,
    category: "Fruit"
  },
  {
    _id: 3,
    item: "Carrot",
    price: 8,
    quantity: 6,
    category: "Vegetable"
  },
  {
    _id: 4,
    item: "Tomato",
    price: 6,
    quantity: 8,
    category: "Vegetable"
  },
  {
    _id: 5,
    item: "Mango",
    price: 15,
    quantity: 3,
    category: "Fruit"
  }
]);
```

## $match

```javascript
db.sales.aggregate([
  {
    $match: {
      category: "Fruit"
    }
  }
]);
```

## $project

```javascript
db.sales.aggregate([
  {
    $project: {
      _id: 0,
      item: 1,
      price: 1
    }
  }
]);
```

## $group

```javascript
db.sales.aggregate([
  {
    $group: {
      _id: "$category",
      totalSales: {
        $sum: {
          $multiply: [
            "$price",
            "$quantity"
          ]
        }
      }
    }
  }
]);
```

## $sort

```javascript
db.sales.aggregate([
  {
    $group: {
      _id: "$category",
      totalSales: {
        $sum: {
          $multiply: [
            "$price",
            "$quantity"
          ]
        }
      }
    }
  },
  {
    $sort: {
      totalSales: -1
    }
  }
]);
```

## $match + $group

```javascript
db.sales.aggregate([
  {
    $match: {
      category: "Fruit"
    }
  },
  {
    $group: {
      _id: null,
      totalFruitSales: {
        $sum: {
          $multiply: [
            "$price",
            "$quantity"
          ]
        }
      }
    }
  }
]);
```

---

# Aggregation Pipeline Summary

| Stage | Purpose |
|---------|---------|
| `$match` | Filter documents |
| `$project` | Select fields |
| `$group` | Group data |
| `$sort` | Sort results |
| `$limit` | Limit records |

---

# 13. MongoDB Indexes

Indexes improve query performance by allowing MongoDB to locate data faster.

## Create Index

```javascript
db.products.createIndex({
  name: 1
})
```

## View Indexes

```javascript
db.products.getIndexes()
```

### Important

Indexes:

✅ Speed up reads

❌ Slow down writes slightly

Create indexes based on real query patterns.

---

# 14. Useful Admin Commands

## Database Statistics

```javascript
db.stats()
```

## Server Status

```javascript
db.serverStatus()
```

## Count Documents

```javascript
db.products.countDocuments()
```

## Rename Collection

```javascript
db.products.renameCollection("items")
```

## Drop Collection

```javascript
db.products.drop()
```

---

# Conclusion

You now know:

- CRUD Operations
- Query Filters
- Sorting & Projection
- Updates & Deletes
- Indexing
- Aggregation Framework
- Aggregation Pipelines
- MongoDB Atlas
- Administration Commands

This covers the MongoDB fundamentals needed to build real-world applications.
