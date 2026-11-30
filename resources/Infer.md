#typescript #programming 


# TypeScript – `infer` Keyword

## 1. What is `infer`?

`infer` is a TypeScript keyword used inside **conditional types** to extract a type from another type.

In simple words:

- `extends` checks whether a type matches a particular structure.
    
- `infer` extracts a type from that structure.
    
- We can then use the extracted type in further type operations.
    

Think of `infer` as extracting information from a type.

## 2. Basic Example

```
type GetPromiseValue<T> =
  T extends Promise<infer P> ? P : T;
```

Let's understand this step by step.

### Step 1: `T extends Promise<infer P>`

```
T extends Promise<infer P>
```

TypeScript checks whether `T` matches the structure of a Promise.

If it does, `infer P` extracts the type inside the Promise.

For example:

```
Promise<string>
```

Here, TypeScript extracts:

```
P = string
```

### Step 2: `? P : T`

This is a conditional (if-else) expression.

- If T is a Promise, return the extracted type `P`.
    
- Otherwise, return the original type `T`.
    

## 3. Examples

### Example 1: Promise with string

```
type A = GetPromiseValue<Promise<string>>;

// Result: string
```

Why?

- T is `Promise<string>`.
    
- TypeScript extracts `string` into P.
    
- Returns P.
    

### Example 2: Promise with number

```
type B = GetPromiseValue<Promise<number>>;

// Result: number
```

Why?

- T is `Promise<number>`.
    
- TypeScript extracts `number` into P.
    
- Returns P.
    

### Example 3: Normal type (not a Promise)

```
type C = GetPromiseValue<number>;

// Result: number
```

Why?

- T is `number`.
    
- It does not match `Promise<something>`.
    
- So the else condition returns T itself.
    

## 4. Using `infer` to Extract a Function's Return Type

```
type MyReturnType<T> =
  T extends (...args: any[]) => infer R
    ? R
    : never;
```

Here:

- `T` must be a function.
    
- `infer R` extracts the function's return type.
    
- If T is a function, return R.
    
- Otherwise, return `never`.
    

Example:

```
function getName(): string {
  return "Rahul";
}

type Result = MyReturnType<typeof getName>;

// Result: string
```

## 5. Understanding `infer` with Another Conditional Check

We can also check the extracted type.

```
type Check<T> =
  T extends Promise<infer P>
    ? P extends string
      ? "It's a string"
      : "It's not a string"
    : "Not a Promise";
```

Examples:

```
type A = Check<Promise<string>>;
// "It's a string"

type B = Check<Promise<number>>;
// "It's not a string"

type C = Check<number>;
// "Not a Promise"
```

Here is what happens:

1. `extends Promise<infer P>` checks for a Promise and extracts its inner type.
    
2. `P extends string` checks the extracted type.
    
3. TypeScript returns the appropriate result.
    

## 6. Important Things to Remember

|Keyword|Purpose|
|---|---|
|`extends`|Checks whether a type matches another type or satisfies a constraint|
|`infer`|Extracts a type and gives it a temporary name|
|`? :`|Conditional type (if-else)|
|`never`|Represents a type that should never occur|

### Simple Analogy

Imagine a box containing something.

- `extends` checks whether the box has the expected structure.
    
- `infer` extracts what's inside the box.
    
- We can then check or use the extracted value.
    

## 7. Do I Need `infer` in Daily Development?

You probably won't write `infer` frequently in everyday React, Node.js, and TypeScript development.

You will mostly encounter it when:

- Working with advanced utility types.
    
- Reading TypeScript library source code.
    
- Creating reusable generic types.
    
- Working with complex type definitions.
    

**What you should know:**

- Understand what `infer` does.
    
- Recognize its syntax.
    
- Know how to read conditional types that use it.
    
- Understand how it extracts types.
    

You don't need to memorize complex implementations.

## 8. Built-in TypeScript Utilities

TypeScript already provides built-in utility types that use similar concepts.

```
type A = ReturnType<typeof getName>;
// string

type B = Awaited<Promise<number>>;
// number
```

- `ReturnType` extracts a function's return type.
    
- `Awaited` extracts the resolved value of a Promise.
    

You don't need to write custom versions of these utilities in normal development.

---

**Final takeaway:**

`infer` extracts a type from a structure. We can then use that extracted type in further conditional checks or type operations.