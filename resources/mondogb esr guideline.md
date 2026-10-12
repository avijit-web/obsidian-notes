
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