---
tags:
  - database
  - mongodb
---
normally mongodb searches using collscan (linear search)
but if you add indexing it will use indexscan (binary search)

index are stored in a b tree data structure

it stores 
1.index keys
2.pointers to the documents in the collection


it should used carefully for read operations as it takes storage space and write performance slows down 


## create index

```
db.users.createInex({"age":1})
```

get indexes

```
db.users.getIndexes()
```

drop index

```
db.users.dropIndex("age_1")
```


## when not to use indexing

- when the collection is small
- when the collection is frequently updated
- when the queries are complex (multiple fields)
- when the collection is large (make less indices)

# compound indexes

```
db.users.createIndex({"age":1,"gender":1})
age_1_gender_1
```

it wil first sort based on age then gender

if you search based on gender it will do collspan


### indexing helps with sorting


```
db.users.createIndex({age:1},{partialFilterExpression:{age:{$gt:22}}})
```

only age greater than 22 will be indexed

```
db.users.createIndex({age:1},{partialFilterExpression:{gender:{$exists:true}}})
```

# Covered query

a covered query is a query in which
- all the fields in the query are part of an index
- all the fields returned in the query are in the same index

```
db.students.find({name:"Mike"},{name:1,_id:0}).explain("executionStats")
```


**In case of multiple indexes**

MongoDB checks the performance of index on a sample of documents once the queries are run and set it as **Winning plan**.

Then for second query of similar type it doesn't race them again.

It store that winning plan in cache.


**Cache is reset after**
 
1. After 1000 writes
2. Index is reset
3. Mongo server is restarted
4. Other indexes are manipulated



## Multi key index

a multi key index index that can be created in an array


# Text index


```
db.users.createIndex({name:"text",occupation:"text"})

db.users.find({$text:{$search:"manager"}})

db.users.find({$text:{$search:"manager"}},{hamaraScore:{$meta:"textScore"}})
```


