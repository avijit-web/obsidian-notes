#typescript  #programming 

# TypeScript – Indexed Access Types (`T[P]`)

## 1. What is it?

Indexed Access Types allow us to **extract the type of a specific property from an existing TypeScript type**.

### Example

```
type User = {
  name: string;
  age: number;
  isActive: boolean;
};

type NameType = User["name"];       // string
type AgeType = User["age"];         // number
type ActiveType = User["isActive"]; // boolean
```

Think of it this way:

- `user["name"]` → Gets the actual value at runtime.
    
- `User["name"]` → Gets the property's type at compile time.
    

---

## 2. Real-world use case

Imagine creating a function that updates a particular property of a user.

```
type User = {
  name: string;
  age: number;
  isActive: boolean;
};

function updateUser<K extends keyof User>(
  key: K,
  value: User[K]
) {
  // Update user
}
```

### Usage

```
updateUser("name", "Rahul"); // Valid
updateUser("age", 25);       // Valid

updateUser("age", "Rahul");  // Error
updateUser("name", 25);      // Error
```

### How does it work?

`K extends keyof User` restricts K to valid User property names.

`User[K]` extracts the type associated with the selected property.

|K|User[K]|
|---|---|
|`"name"`|`string`|
|`"age"`|`number`|
|`"isActive"`|`boolean`|

This ensures that the value always matches the selected property.

---

## 3. Why is this useful?

Without indexed access types, we might manually define different types for different properties.

With `User[K]`, TypeScript automatically extracts the correct type.

Benefits:

- Avoids repeating existing types.
    
- Keeps types synchronized when the original type changes.
    
- Makes reusable generic functions possible.
    
- Prevents incorrect values from being assigned to properties.
    

---

## 4. Important related concepts

|Syntax|Meaning|
|---|---|
|`keyof T`|Gets all keys of T|
|`T[P]`|Gets the type of property P|
|`K extends keyof T`|Restricts K to valid keys of T|
|`T[K]`|Gets the type associated with key K|

**Remember:** Indexed Access Types extract property types, not actual runtime values.

They are especially useful when building generic, reusable, type-safe utilities.



# TypeScript – Mapped Types, Key Remapping & Template Literal Types

## 1. What does this do?

This TypeScript pattern automatically generates getter method types from an existing object type.

Instead of manually writing getter types for every property, we generate them using mapped types.

### Original type

```
type O = {
  name: string;
  age: number;
};
```

## 2. Understanding the implementation

```
type New<T extends Record<string, any>> = {
  [P in keyof T as `get${Capitalize<P & string>}`]: () => T[P]
};
```

Let's break it down.

### A. `T extends Record<string, any>`

Restricts T to an object type with string keys and corresponding values.

### B. `keyof T`

Extracts all property names from T.

```
keyof O
// "name" | "age"
```

### C. `P in keyof T`

Iterates over every property key.

Conceptually:

```
P = "name"
P = "age"
```

### D. `as`

This is called **Key Remapping**.

It allows us to change the property names while generating a new type.

### E. `Capitalize<P & string>`

`Capitalize` is a built-in TypeScript utility type.

It converts the first character of a string literal type to uppercase.

```
Capitalize<"name"> // "Name"
Capitalize<"age">  // "Age"
```

`P & string` ensures P is treated as a string type.

### F. `` `get${Capitalize<P & string>}` ``

This is a Template Literal Type.

It dynamically constructs property names.

```
"get" + "Name" // "getName"
"get" + "Age"  // "getAge"
```

### G. `() => T[P]`

Defines each generated property as a function.

- For `name`, `T[P]` becomes `string`.
    
- For `age`, `T[P]` becomes `number`.
    

Therefore, each getter returns the original property's type.

---

## 3. What does the final type become?

```
type NewO = New<O>;
```

TypeScript effectively generates:

```
type NewO = {
  getName: () => string;
  getAge: () => number;
};
```

We have automatically transformed the original type!

---

## 4. Using the generated type

```
const a: New<O> = {
  getAge: () => 234,
  getName: () => "Rahul"
};
```

This is valid because:

- `getAge()` returns a number.
    
- `getName()` returns a string.
    

Incorrect example:

```
const a: New<O> = {
  getAge: () => "Hello", // Error: expected number
  getName: () => 123     // Error: expected string
};
```

---

## 5. Does TypeScript actually generate these functions?

**No!**

This is purely a compile-time type transformation.

TypeScript only generates the required type structure. You still have to implement the actual getter functions yourself.

---

## 6. Important concepts to remember

|Syntax|Purpose|
|---|---|
|`keyof T`|Gets all keys of T|
|`P in keyof T`|Iterates over the keys|
|`as`|Renames generated keys|
|`Capitalize<>`|Capitalizes the first character|
|Template Literal Types|Dynamically constructs string types|
|`T[P]`|Extracts the type of a property|
|`() => T[P]`|Defines a function returning that property type|

## 7. When is this useful?

Imagine building a library where you want to automatically generate getter methods for every property of an object.

Instead of manually defining:

```
type UserGetters = {
  getName: () => string;
  getAge: () => number;
  getEmail: () => string;
};
```

You can generate the entire structure from the original `User` type.

This becomes especially useful when building:

- Reusable TypeScript libraries.
    
- Type-safe API utilities.
    
- Complex generic types.
    
- Automatically derived types.
    

**Key takeaway:** Mapped Types let you iterate over existing properties and generate new properties. Key Remapping lets you rename those properties during the transformation.