#backend #database #mongodb 
# MongoDB Compound Indexes — ESR Guideline



## 1. What is a Compound Index?

A compound index is an index created on multiple fields of a MongoDB collection.

Example:

```
db.users.createIndex({
  username: 1,
  email: 1,
  age: 1
});
```

This creates one index containing three fields.

- `username: 1` → ascending order
    
- `email: 1` → ascending order
    
- `age: 1` → ascending order
    

The order of fields matters because MongoDB organizes the index according to the order in which the fields are specified.

## 2. What is the ESR Guideline?

ESR stands for:

- **E — Equality**
    
- **S — Sort**
    
- **R — Range**
    

It is a guideline for deciding the order of fields in a compound index to improve query performance.

The usual order is:

**Equality → Sort → Range**

However, sometimes we can use ERS instead:

**Equality → Range → Sort**

The best choice depends on the query and how many documents match the conditions.

---

## 3. E — Equality

Equality means searching for an exact value.

Example:

```
db.users.find({
  email: "rahul@gmail.com"
});
```

This searches for a user whose email exactly matches `rahul@gmail.com`.

Other examples:

```
{ username: "rahul123" }

{ phone: "9876543210" }

{ status: "active" }
```

### Why should Equality fields come first?

Equality conditions help MongoDB narrow down the search.

For example:

```
db.users.find({
  city: "Delhi",
  status: "active"
});
```

Both `city` and `status` are equality fields.

A suitable compound index could be:

```
db.users.createIndex({
  city: 1,
  status: 1
});
```

Equality fields can appear in either order when both are specified in the query.

```
{ city: 1, status: 1 }
```

or

```
{ status: 1, city: 1 }
```

The best order can depend on other queries that need to use the index.

### What is selectivity?

Selectivity means how much a condition narrows down the results.

For example, suppose a collection contains 100,000 users.

- Searching for `country: "India"` returns 50,000 users.
    
- Searching for one specific email returns one user.
    

The email condition is more selective because it matches fewer documents.

More selective equality conditions can help MongoDB find results efficiently.

### Remember

- Equality means an exact match.
    
- Equality fields generally come first in a compound index.
    
- Multiple equality fields can appear in either order relative to one another.
    
- Do not create an index on every field automatically. Consider your actual queries.
    

---

## 4. Leftmost Prefix Rule

This is one of the most important concepts in compound indexes.

Suppose you create this index:

```
db.users.createIndex({
  username: 1,
  email: 1,
  phone: 1
});
```

MongoDB can efficiently use this index for queries that use its leftmost fields.

|Query|Index usage|
|---|---|
|Search by `username`|Efficient|
|Search by `username` and `email`|Efficient|
|Search by `username`, `email`, and `phone`|Efficient|
|Search by `email` only|Generally inefficient|
|Search by `phone` only|Generally inefficient|
|Search by `email` and `phone` only|Generally inefficient|

### Why?

The index is organized by `username` first, then `email`, then `phone`.

Without a condition on `username`, MongoDB cannot efficiently navigate directly to a particular email or phone value using this index.

MongoDB may still scan the index, but this can be inefficient.

### Example: Frontend users table

Suppose your frontend lets users search independently by:

- Username
    
- Email
    
- Phone
    

You could create separate indexes:

```
db.users.createIndex({ username: 1 });

db.users.createIndex({ email: 1 });

db.users.createIndex({ phone: 1 });
```

Each index supports its corresponding search.

**Important:** A compound index is not automatically the best choice for every query involving its fields. The field order matters.

---

## 5. S — Sort

Sort determines the order of the returned results.

Example:

```
db.movies.find({
  directors: "David Lynch"
}).sort({
  year: 1
});
```

This query:

1. Finds movies directed by David Lynch.
    
2. Sorts them by year, from oldest to newest.
    

In MongoDB:

- `1` means ascending order.
    
- `-1` means descending order.
    

### Why does sorting matter for indexes?

Without a suitable index, MongoDB may need to sort matching documents separately in memory.

This requires additional work.

We can create a compound index:

```
db.movies.createIndex({
  directors: 1,
  year: 1
});
```

Here:

- `directors` → Equality
    
- `year` → Sort
    

MongoDB can use the index to find movies by director and read them in year order.

This can avoid an additional in-memory sort.

### Important rule

For an index to support sorting on a later field, the query generally needs equality conditions on the index fields that come before the sort field.

For example, with this index:

```
{ directors: 1, year: 1 }
```

This query can use the index to support the sort:

```
db.movies.find({
  directors: "David Lynch"
}).sort({
  year: 1
});
```

But sorting by `year` without filtering by `directors` generally cannot use this index to provide a global year order.

Why?

Because the index is organized by director first and year second. Years are ordered within each director's group, not across all directors.

---

## 6. R — Range

Range means searching for values above, below, or between certain limits.

Examples:

```
// Greater than
{ age: { $gt: 18 } }

// Greater than or equal to
{ price: { $gte: 1000 } }

// Less than
{ year: { $lt: 1900 } }

// Between two values
{ price: { $gte: 1000, $lte: 5000 } }
```

Unlike equality, a range condition can match many different values.

### Example

```
db.products.find({
  price: { $lt: 50000 }
});
```

This finds products costing less than ₹50,000.

A narrower range will often match fewer documents.

For example:

```
{ price: { $gte: 20000, $lte: 30000 } }
```

This searches for products priced between ₹20,000 and ₹30,000.

### Important point

Range queries may need to examine multiple index entries.

Equality conditions can help narrow down the search before MongoDB evaluates the range.

---

## 7. ESR vs ERS

Usually, the recommended order is:

**ESR = Equality → Sort → Range**

However, sometimes this alternative is better:

**ERS = Equality → Range → Sort**

Let's understand why.

Suppose you want laptops costing less than ₹50,000, sorted by rating from highest to lowest.

```
db.products.find({
  category: "Laptop",
  price: { $lt: 50000 }
}).sort({
  rating: -1
});
```

There are two possible index arrangements.

### Option A: ESR

```
db.products.createIndex({
  category: 1,
  rating: -1,
  price: 1
});
```

- `category` → Equality
    
- `rating` → Sort
    
- `price` → Range
    

MongoDB can use the index to read matching-category products in rating order and check their prices.

**Advantage:** It can avoid an additional sorting operation.

**Disadvantage:** It may examine many index entries to find products under ₹50,000.

### Option B: ERS

```
db.products.createIndex({
  category: 1,
  price: 1,
  rating: -1
});
```

- `category` → Equality
    
- `price` → Range
    
- `rating` → Sort
    

MongoDB can narrow the index scan to products under ₹50,000.

However, because price comes before rating, the matching products are not necessarily in global rating order. MongoDB generally needs to sort them afterward.

**Advantage:** It can examine fewer index entries when the price condition is highly selective.

**Disadvantage:** It may need an additional sorting operation.

### Which one should you choose?

Imagine you have 1,000 laptops.

- If 900 match the price condition, ESR may be a good choice because it can avoid an extra sort.
    
- If only 10 match the price condition, ERS may be better because it can narrow the scan considerably before sorting.
    

These numbers are illustrative, not performance guarantees.

### Remember

- **ESR:** Save sorting work.
    
- **ERS:** Potentially reduce the number of index entries examined before sorting.
    
- If Equality already narrows the search to very few documents, ESR is often a sensible starting point.
    
- ERS may be worth testing when the range condition eliminates most of the remaining documents.
    

The fastest choice depends on the data distribution, query, and execution plan.

---

## 8. When the Same Field Is Used for Range and Sort

A field can be used for both range filtering and sorting.

Example:

```
db.movies.find({
  directors: "David Lynch",
  year: { $gt: 1990 }
}).sort({
  year: 1
});
```

Here:

- `directors` → Equality
    
- `year` → Range and Sort
    

A suitable index is:

```
db.movies.createIndex({
  directors: 1,
  year: 1
});
```

You do not need to include `year` twice.

Because the same field is used for both operations, this index can support the range condition and the requested sort when the index ordering is compatible.

---

## 9. Additional Range Operators

Some MongoDB operators may look like equality conditions, but the ESR guideline treats them as range operators.

### `$ne`

Means not equal.

```
db.users.find({
  status: { $ne: "active" }
});
```

Finds users whose status is not active.

### `$nin`

Means not in the specified list.

```
db.products.find({
  category: { $nin: ["Laptop", "Phone"] }
});
```

Finds products whose category is neither Laptop nor Phone.

### `$regex`

Used for pattern matching.

```
db.users.find({
  username: { $regex: "^rahul" }
});
```

This searches for usernames beginning with `rahul`.

For suitable anchored prefix patterns, MongoDB can sometimes use index bounds. Other regex patterns may not use an index efficiently.

For ESR classification, `$ne`, `$nin`, and `$regex` are treated as range operators.

---

## 10. How Does `$in` Work?

The `$in` operator matches any value from a list.

Example:

```
db.users.find({
  city: { $in: ["Delhi", "Mumbai"] }
});
```

This finds users whose city is Delhi or Mumbai.

When `$in` is used alone, it behaves like a series of equality matches.

When used with `.sort()`, its behavior depends on the number of values and the MongoDB version.

According to the documented behavior:

- **Fewer than 201 values:** MongoDB can expand the equality matches and merge them in the requested sort order using a `SORT_MERGE` stage. This can work similarly to Equality in ESR.
    
- **201 or more values:** MongoDB treats `$in` more like a range for index ordering. Later index fields generally cannot provide the requested sort in the same way.
    

The 201-element threshold is not guaranteed to remain the same in every MongoDB version.

### Practical takeaway

- Small `$in` lists can work like equality matches.
    
- Large `$in` lists may behave more like range conditions when sorting is involved.
    
- Check the execution plan for your MongoDB version instead of relying blindly on the threshold.
    

---

## 11. Complete ESR Example

Consider this query:

```
db.movies.find(
  {
    directors: "David Lynch",
    runtime: { $lt: 130 }
  },
  {
    title: 1,
    year: 1,
    runtime: 1
  }
).sort({
  year: 1
});
```

The query:

1. Finds movies directed by David Lynch.
    
2. Filters out movies whose runtime is 130 minutes or longer.
    
3. Sorts the remaining movies by year, from oldest to newest.
    
4. Returns the selected fields.
    

Identify the ESR components:

|Field|Role|Reason|
|---|---|---|
|`directors`|Equality|Matches one specific director|
|`year`|Sort|Sorts results by year|
|`runtime`|Range|Keeps movies shorter than 130 minutes|

Following ESR, the index is:

```
db.movies.createIndex({
  directors: 1,
  year: 1,
  runtime: 1
});
```

### Could ERS be better?

Yes.

An alternative is:

```
db.movies.createIndex({
  directors: 1,
  runtime: 1,
  year: 1
});
```

This puts the runtime range before the sort field.

If the equality condition leaves many movies but the runtime condition eliminates most of them, ERS might perform better.

If the equality condition already leaves only 10–20 movies, ESR is often a sensible starting point because the additional sort work avoided may be more valuable than narrowing an already small scan.

These are general expectations, not guarantees. Test both when performance matters.

---

## 12. How to Test an Index

Use `explain("executionStats")` to inspect how MongoDB executes a query.

Example:

```
db.movies.find({
  directors: "David Lynch",
  runtime: { $lt: 130 }
}).sort({
  year: 1
}).explain("executionStats");
```

Useful things to inspect:

- `totalKeysExamined` → How many index entries MongoDB examined.
    
- `totalDocsExamined` → How many documents MongoDB examined.
    
- `nReturned` → How many documents the query returned.
    
- `SORT` stage → Indicates that an additional sort operation is being performed.
    

A lower number of examined keys and documents can indicate a more efficient plan, but compare the full execution plan and actual query performance.

Do not assume that an index is better just because it contains more fields.

---

## Final Revision

### ESR

**Equality → Sort → Range**

Use it as the default guideline when avoiding an additional sort is important.

### ERS

**Equality → Range → Sort**

Consider it when the range condition is highly selective and reducing the number of index entries examined is more important than avoiding an additional sort.

### Compound Index Rules

1. Field order matters.
    
2. Compound indexes work most efficiently with their leftmost prefixes.
    
3. Later fields are not automatically efficient for independent searches.
    
4. Equality fields generally come first.
    
5. Sort fields before range fields can help avoid an additional sort.
    
6. Range fields before sort fields can reduce the scan when the range is highly selective.
    
7. An index can support multiple operations on the same field.
    
8. Use `explain("executionStats")` to compare real execution plans.
    

**One-line memory trick:**

ESR saves sorting work; ERS can save scanning work. Test both when necessary.




# MongoDB: Use Indexes to Sort Query Results

## 1. Why Use Indexes for Sorting?

When we sort query results, MongoDB needs to arrange documents in a particular order.

```
db.movies.find().sort({ year: 1 });
```

- `1` means ascending order (smallest to largest).
    
- `-1` means descending order (largest to smallest).
    

Without a suitable index, MongoDB may need to sort the results separately in memory.

With a suitable index, MongoDB can read the results in the required order, which is often faster.

### Important points

- MongoDB can sometimes use multiple indexes to support sorting in an `$or` query.
    
- Starting with MongoDB 6.0, if a pipeline stage needs more than 100 MB of memory, MongoDB automatically writes temporary files to disk unless `allowDiskUse: false` is specified.
    
- Sorting with an index is often faster than sorting separately in memory.
    
- Sorting on an array field with a multikey index can still require an in-memory sort, except under specific conditions.
    

---

## 2. Sort with a Single-Field Index

Suppose we want to sort movies by `year`.

First, create an index:

```
db.movies.createIndex({ year: 1 });
```

Now we can sort in ascending order:

```
db.movies.find().sort({ year: 1 });
```

We can also sort in descending order:

```
db.movies.find().sort({ year: -1 });
```

MongoDB can scan the same index forward or backward.

**Remember:** A single-field index can support sorting in both ascending and descending directions.

---

## 3. Sort on Multiple Fields

Sometimes we want to sort using more than one field.

For example, sort movies by year first and runtime second.

```
db.movies.createIndex({
  year: 1,
  runtime: 1
});
```

Query:

```
db.movies.find().sort({
  year: 1,
  runtime: 1
});
```

MongoDB sorts by `year` first. When two movies have the same year, it sorts them by `runtime`.

### Rule 1: Field order matters

This index:

```
{ year: 1, runtime: 1 }
```

Can support:

```
.sort({ year: 1, runtime: 1 });
```

But it cannot directly provide this sort:

```
.sort({ runtime: 1, year: 1 });
```

The fields are in a different order.

### Rule 2: Sort directions matter

Consider this index:

```
db.movies.createIndex({
  year: 1,
  runtime: -1
});
```

It supports:

```
.sort({ year: 1, runtime: -1 });
```

It also supports the complete reverse:

```
.sort({ year: -1, runtime: 1 });
```

But it cannot directly provide:

```
.sort({ year: 1, runtime: 1 });
```

**Remember:**

- The sort fields must follow the index field order.
    
- Their directions must match the index or be completely reversed.
    

---

## 4. Sort and Index Prefix

A prefix means the first field or consecutive fields at the beginning of a compound index.

Consider this index:

```
db.movies.createIndex({
  year: 1,
  runtime: 1,
  rating: 1,
  genre: 1
});
```

Its prefixes are:

```
{ year: 1 }

{ year: 1, runtime: 1 }

{ year: 1, runtime: 1, rating: 1 }
```

The complete index pattern is also supported.

### Which sorts can use this index?

```
.sort({ year: 1 });
```

```
.sort({ year: 1, runtime: 1 });
```

```
.sort({ year: 1, runtime: 1, rating: 1 });
```

These sorts follow the index prefix.

But this sort cannot directly use the index to provide the requested order:

```
.sort({ rating: 1 });
```

Why?

Because `rating` is not at the beginning of the index. The fields `year` and `runtime` come before it.

### Can a query filter affect this?

Yes.

```
db.movies.find({
  year: { $gt: 2000 }
}).sort({
  year: 1,
  runtime: 1
});
```

This can use the index to return results in the requested order.

The filter condition does not have to be an equality condition for a sort that follows the index prefix.

**Remember:** A compound index can support sorting on its first field or consecutive fields starting from the beginning.

---

## 5. Sort and Non-Prefix Subset of an Index

Sometimes we want to sort by later fields in an index while skipping earlier fields.

Consider this index:

```
db.movies.createIndex({
  year: 1,
  runtime: 1,
  rating: 1,
  genre: 1
});
```

Suppose we want to sort by `runtime` and `rating`, skipping `year`.

Normally, MongoDB cannot use this index alone to provide that sort.

However, there is an important exception.

### Equality conditions on preceding fields

```
db.movies.find({
  year: 2020
}).sort({
  runtime: 1,
  rating: 1
});
```

This can use the index to provide the sort.

Why?

1. The query fixes `year` to exactly `2020`.
    
2. MongoDB only needs to order the matching documents within that year.
    
3. The index orders those documents by `runtime`, then `rating`.
    

### Another example

```
db.movies.find({
  year: 2020,
  runtime: 120
}).sort({
  rating: 1
});
```

This can also use the index to provide the sort because both preceding fields have equality conditions.

### What if we don't use equality?

```
db.movies.find().sort({
  runtime: 1,
  rating: 1
});
```

The index cannot directly provide this sort because `year` is not fixed.

**Remember:** To sort using later index fields, equality conditions must fix all index fields that come before the sort fields.

The remaining index fields can have other query conditions; they do not all need equality conditions.

---

## 6. Index Sort Order

MongoDB can store different data types in the same field.

For example:

```
{ value: null }
{ value: 10 }
{ value: "10" }
{ value: true }
```

These values have different BSON data types:

- `null` → Null
    
- `10` → Number
    
- `"10"` → String
    
- `true` → Boolean
    

When sorting a field containing different data types, MongoDB follows a predefined BSON type comparison order.

For the four types above, the relevant ascending order is:

1. Null
    
2. Number
    
3. String
    
4. Boolean
    

For example:

```
db.myCollection.find().sort({
  value: 1
});
```

MongoDB sorts according to the BSON type order, rather than treating every value as a number or string.

### What if the field contains only numbers?

Then MongoDB sorts the numbers by their numerical values.

For example:

```
{ value: 30 }
{ value: 10 }
{ value: 20 }
```

Ascending sort:

```
.sort({ value: 1 });
```

Result:

```
10, 20, 30
```

**Remember:** When a field contains mixed data types, MongoDB follows BSON comparison rules.

---

## 7. Index Use and Collation

Collation controls how MongoDB compares strings.

For example, it can determine whether uppercase and lowercase letters are treated as equivalent.

Suppose the collection contains:

```
{ name: "Rahul" }
{ name: "rahul" }
{ name: "RAHUL" }
```

Normally, MongoDB's default string comparison is case-sensitive.

### Create an index with collation

```
db.users.createIndex(
  { name: 1 },
  {
    collation: {
      locale: "en",
      strength: 2
    }
  }
);
```

Here, `strength: 2` makes the English collation ignore case differences.

### Query using the same collation

```
db.users.find({
  name: "rahul"
}).collation({
  locale: "en",
  strength: 2
});
```

MongoDB can match strings regardless of case, and the index can support the string comparison.

### Why must the collation match?

The index was created using particular string-comparison rules.

If the query uses a different collation, the index cannot support string comparisons on the indexed fields.

Collation-aware index keys can also take up more storage space than ordinary index keys.

**Remember:** Collation controls string-comparison rules. The query needs a matching collation for the index to support those string comparisons.

---

## 8. Example: Sorting Different Data Types

The MongoDB documentation creates a collection called `keyTypes`.

Each document has fields such as:

```
{
  seqNum: 1,
  seqType: null,
  type: "null"
}
```

Other documents contain values such as:

- Numbers: `Int32`, `Long`, `Decimal128`, `Double`
    
- Strings
    
- Arrays
    
- Booleans
    
- Dates
    
- Timestamps
    
- ObjectIds
    

The purpose is to demonstrate how sorting changes depending on the field we sort by.

### Step 1: Create indexes

```
db.keyTypes.createIndex({ seqNum: 1 });

db.keyTypes.createIndex({ seqType: 1 });
```

The first index is on `seqNum`. The second is on `seqType`.

### Step 2: Query without sorting

```
db.keyTypes.find(
  {},
  { _id: 0 }
);
```

The projection `{ _id: 0 }` hides the `_id` field in the output.

Without an explicit sort, the example returns documents in insertion order. Do not rely on insertion order when your application requires a particular order.

### Step 3: Sort by `seqNum`

```
db.keyTypes.find(
  {},
  { _id: 0 }
).sort({
  seqNum: 1
});
```

The `seqNum` field contains integer values.

The results are returned in numerical order:

```
1, 2, 3, 4, 5, 6, ...
```

### Step 4: Sort by `seqType`

```
db.keyTypes.find(
  {},
  { _id: 0 }
).sort({
  seqType: 1
});
```

Now MongoDB sorts by the `seqType` field.

Because this field contains different BSON data types, MongoDB follows BSON type comparison rules.

The result is different from sorting by `seqNum`.

### What about Int32, Long, Decimal128 and Double?

These are different numeric BSON types.

MongoDB treats them as equivalent for numerical comparisons. The documentation also describes their subtype order when sorting indexed keys:

1. Int32
    
2. Long
    
3. Decimal128
    
4. Double
    

You do not need to memorize these types for everyday MERN development.

**Remember:** The example shows that sorting depends on the field you choose and the data types stored in that field.

---

## Quick Revision

|Concept|Meaning|
|---|---|
|Single-field index|Can support ascending and descending sorts on one field.|
|Compound index|Contains multiple fields; field order and directions matter.|
|Index prefix|The first field or consecutive fields at the beginning of an index.|
|Non-prefix sort|Sorting on later index fields requires equality conditions on preceding fields.|
|BSON type order|Determines how different data types are ordered during sorting.|
|Collation|Controls how strings are compared and sorted.|
|In-memory sort|A separate sorting operation when an index cannot provide the requested order.|

## Main Takeaway

MongoDB indexes can make sorting faster, but the index must be suitable for the query.

Always consider:

1. Which fields you sort by.
    
2. The order of fields in the index.
    
3. The sort directions.
    
4. Whether preceding fields have equality conditions.
    
5. Whether string collation or mixed data types affect the sort.