#design-patterns #programming 

# Dependency Injection (DI) with InversifyJS

## 1. What is Dependency Injection?

Dependency Injection (DI) is a programming technique where a class receives the objects it needs from outside instead of creating those objects itself.

Let's understand with an example.

Imagine we have two classes:

- `GameReader` – responsible for reading games.
    
- `NSSConsole` – responsible for playing games.
    

The `NSSConsole` class needs `GameReader` to work.

Therefore, `GameReader` is a **dependency** of `NSSConsole`.

### Without Dependency Injection

```
class GameReader {
  read() {
    console.log("Reading game...");
  }
}

class NSSConsole {
  constructor() {
    // Creating the dependency inside the class
    this.gameReader = new GameReader();
  }

  play() {
    this.gameReader.read();
    console.log("Playing game...");
  }
}

const myConsole = new NSSConsole();

myConsole.play();
```

Here, `NSSConsole` creates its own `GameReader` object.

The problem is that `NSSConsole` is tightly coupled to the `GameReader` class.

If we want to replace `GameReader` with another implementation, we need to modify `NSSConsole`.

### With Dependency Injection

```
class GameReader {
  read() {
    console.log("Reading game...");
  }
}

class NSSConsole {
  constructor(gameReader) {
    // Dependency received from outside
    this.gameReader = gameReader;
  }

  play() {
    this.gameReader.read();
    console.log("Playing game...");
  }
}

// Create dependency outside
const gameReader = new GameReader();

// Inject dependency into NSSConsole
const myConsole = new NSSConsole(gameReader);

myConsole.play();
```

Now `NSSConsole` doesn't create `GameReader`.

Instead, someone else creates the object and passes it to `NSSConsole`.

This is called **Dependency Injection**.

Important: The class doesn't need to know how its dependency was created. It only needs to receive an object that provides the required functionality.

---

## 2. What is InversifyJS?

InversifyJS is a Dependency Injection (DI) library for JavaScript and TypeScript.

It helps us:

- Register classes inside a central container.
    
- Declare dependencies between classes.
    
- Automatically create objects.
    
- Automatically inject required dependencies.
    

Without a DI container, we manually create objects and pass dependencies.

With InversifyJS, the container handles object creation and dependency resolution.

Think of the container as a central object factory.

---

## 3. Project Structure

Our example contains three files:

```
project/
│
├── game-reader.mjs
├── nssconsole.mjs
├── config.mjs
└── index.mjs
```

- `game-reader.mjs` contains the GameReader class.
    
- `nssconsole.mjs` contains the NSSConsole class.
    
- `config.mjs` configures InversifyJS.
    
- `index.mjs` uses the container to create objects.
    

---

## 4. Understanding the Complete Code

### File 1: game-reader.mjs

```
class GameReader {
  read() {
    console.log("Reading game...");
  }
}

export default GameReader;
```

This is a simple class.

It has one method called `read()`.

### File 2: nssconsole.mjs

```
class NSSConsole {
  constructor(gameReader) {
    this.gameReader = gameReader;
  }

  play() {
    this.gameReader.read();
    console.log("Playing game...");
  }

  playAnotherTitle(title) {
    console.log(`Playing ${title}`);
  }
}

export default NSSConsole;
```

Let's understand the important part:

```
constructor(gameReader) {
  this.gameReader = gameReader;
}
```

The constructor expects a `gameReader` object.

We are not creating a new GameReader here.

We are expecting someone else to provide it.

The `play()` method uses that injected object:

```
this.gameReader.read();
```

It calls the `read()` method of the injected GameReader instance.

---

## 5. Understanding config.mjs

This file configures the InversifyJS container.

### Step 1: Import required modules

```
import {
  decorate,
  injectable,
  inject,
  Container
} from "inversify";

import GameReader from "./game-reader.mjs";
import NSSConsole from "./nssconsole.mjs";
```

What are these imports?

|Import|Purpose|
|---|---|
|`decorate`|Applies decorators manually to classes or constructor parameters.|
|`injectable`|Marks a class as available for dependency injection.|
|`inject`|Identifies which dependency should be injected.|
|`Container`|Creates the dependency injection container.|

We also import our two classes because we need to register them inside the container.

### Step 2: Define dependency identifiers

```
export const TYPES = {
  GameReader: "GameReader",
  NSSConsole: "NSSConsole",
};
```

Why do we need these identifiers?

Inversify needs to identify which dependency we want.

For example:

```
TYPES.GameReader
```

Returns:

```
"GameReader"
```

And:

```
TYPES.NSSConsole
```

Returns:

```
"NSSConsole"
```

These are simply identifiers or labels used when registering and requesting dependencies.

Think of them as names in a registry.

### Step 3: Mark classes as injectable

```
decorate(injectable(), GameReader);
decorate(injectable(), NSSConsole);
```

What does `injectable()` do?

It marks a class as available for dependency injection.

For example, decorator syntax in a compatible TypeScript setup looks like:

```
@injectable()
class GameReader {
}
```

But our example uses JavaScript `.mjs` files and applies decorators manually using `decorate()`.

Both classes are now marked as injectable.

### Step 4: Tell Inversify which dependency NSSConsole needs

```
decorate(inject(TYPES.GameReader), NSSConsole, 0);
```

This is one of the most important lines.

Let's break it down:

- `inject(TYPES.GameReader)` identifies the dependency we want.
    
- `NSSConsole` is the class receiving the dependency.
    
- `0` represents the constructor parameter position.
    

Remember the NSSConsole constructor:

```
constructor(gameReader) {
  this.gameReader = gameReader;
}
```

It has only one parameter.

JavaScript uses zero-based indexing:

|Parameter|Index|
|---|---|
|First parameter|0|
|Second parameter|1|
|Third parameter|2|

Therefore:

```
decorate(inject(TYPES.GameReader), NSSConsole, 0);
```

Means:

**When Inversify creates an NSSConsole object, inject the dependency registered as GameReader into its first constructor parameter.**

### Step 5: Create the container

```
const container = new Container();
```

This creates an Inversify container.

Think of it as a central registry that manages object creation.

It knows which classes are registered and how to resolve their dependencies.

### Step 6: Register the classes inside the container

```
container.bind(TYPES.NSSConsole).to(NSSConsole);

container.bind(TYPES.GameReader).to(GameReader);
```

Let's understand both lines.

First:

```
container.bind(TYPES.NSSConsole).to(NSSConsole);
```

This tells Inversify:

"When someone requests `NSSConsole`, use the `NSSConsole` class to create the object."

Second:

```
container.bind(TYPES.GameReader).to(GameReader);
```

This tells Inversify:

"When someone requests `GameReader`, use the `GameReader` class to create the object."

Notice that we are registering classes, not manually creating instances.

### Step 7: Export the container

```
export { container };
```

We export the configured container so other files can use it.

---

## 6. Understanding index.mjs

This is where we actually use the configured container.

```
// Import reflect-metadata as a polyfill
import "reflect-metadata";

import { container, TYPES } from "./config.mjs";

// Resolve dependencies
const myConsole = container.get(TYPES.NSSConsole);

myConsole.play();

myConsole.playAnotherTitle("Some other game");
```

### Step 1: Import reflect-metadata

```
import "reflect-metadata";
```

This library provides metadata functionality used by InversifyJS to inspect dependency information.

It must be loaded before the container resolves dependencies.

### Step 2: Import the container and TYPES

```
import { container, TYPES } from "./config.mjs";
```

We import:

- `container` – the configured dependency injection container.
    
- `TYPES` – the identifiers used to request dependencies.
    

### Step 3: Request NSSConsole

```
const myConsole = container.get(TYPES.NSSConsole);
```

This is where the magic happens.

We are asking the container:

"Give me an NSSConsole object."

But remember, NSSConsole needs GameReader.

Inversify automatically resolves that dependency.

### What happens internally?

1. The container receives the request for `NSSConsole`.
    
2. It checks the registration for `TYPES.NSSConsole`.
    
3. It finds the `NSSConsole` class.
    
4. It checks the constructor dependency metadata.
    
5. It discovers that `NSSConsole` needs `GameReader`.
    
6. It looks for the `GameReader` registration.
    
7. It creates a `GameReader` object.
    
8. It passes that object into the `NSSConsole` constructor.
    
9. It returns the completed `NSSConsole` object.
    

Conceptually, it performs something similar to:

```
const gameReader = new GameReader();

const myConsole = new NSSConsole(gameReader);
```

But Inversify does this automatically.

### Step 4: Call methods

```
myConsole.play();
```

Calls:

```
this.gameReader.read();
```

And then prints:

```
Reading game...
Playing game...
```

Next:

```
myConsole.playAnotherTitle("Some other game");
```

Prints:

```
Playing Some other game
```

---

## 7. Complete Dependency Resolution Flow

Here is the entire process visually:

```
index.mjs
    |
    |
    v
container.get(TYPES.NSSConsole)
    |
    |
    v
Inversify searches its registrations
    |
    |
    v
Finds NSSConsole class
    |
    |
    v
Checks constructor dependencies
    |
    |
    v
Discovers GameReader dependency
    |
    |
    v
Finds GameReader registration
    |
    |
    v
Creates GameReader instance
    |
    |
    v
Passes GameReader into NSSConsole constructor
    |
    |
    v
Returns NSSConsole instance
    |
    |
    v
myConsole.play()
```

---

## 8. Manual Dependency Injection vs InversifyJS

Both approaches achieve the same goal.

### Without InversifyJS

```
const gameReader = new GameReader();

const myConsole = new NSSConsole(gameReader);

myConsole.play();
```

We manually:

1. Create GameReader.
    
2. Create NSSConsole.
    
3. Pass GameReader into NSSConsole.
    

### With InversifyJS

```
const myConsole = container.get(TYPES.NSSConsole);

myConsole.play();
```

The container automatically:

1. Finds NSSConsole.
    
2. Finds its dependencies.
    
3. Creates the required objects.
    
4. Injects the dependencies.
    
5. Returns the completed object.
    

The main difference is who manages object creation.

---

## 9. Why is Dependency Injection useful in real applications?

Imagine a backend application with these dependencies:

```
TicketController
       |
       v
TicketService
       |
       v
TicketRepository
       |
       v
Database
```

Each class depends on another class.

Without DI, you may manually create the entire dependency chain.

With DI, a container can manage the creation and injection of these objects.

### Another advantage: Easy replacement

Imagine your application has:

```
class PaypalService {
  pay() {
    console.log("Paying with PayPal");
  }
}
```

Your OrderService receives the payment service:

```
class OrderService {
  constructor(paymentService) {
    this.paymentService = paymentService;
  }

  checkout() {
    this.paymentService.pay();
  }
}
```

You can inject a different payment implementation:

```
const orderService = new OrderService(new PaypalService());
```

Or:

```
const orderService = new OrderService(new StripeService());
```

OrderService doesn't need to know whether it is using PayPal or Stripe, as long as the provided object implements the required `pay()` method.

This makes code more flexible and easier to test.

---

## 10. Important Terms to Remember

|Term|Easy explanation|
|---|---|
|Dependency|An object or service another class needs.|
|Dependency Injection|Providing dependencies from outside a class.|
|Constructor Injection|Passing dependencies through a constructor.|
|DI Container|An object that manages dependency registration and creation.|
|`injectable()`|Marks a class as injectable in Inversify.|
|`inject()`|Identifies the dependency to inject.|
|`bind()`|Registers a dependency in the container.|
|`container.get()`|Requests an object from the container and resolves its dependencies.|
|Loose Coupling|Classes depend less on specific implementations.|

---

## 11. Do I need to learn InversifyJS?

You don't need to memorize every InversifyJS function.

Focus on understanding:

1. What a dependency is.
    
2. Why one class needs another class.
    
3. How constructor injection works.
    
4. Why we inject dependencies instead of creating them inside classes.
    
5. How a DI container automates dependency creation.
    

InversifyJS is just one library that implements Dependency Injection.

Other frameworks, such as NestJS, use Dependency Injection extensively.

Understanding DI will make NestJS easier to learn.

### Final takeaway

**Dependency Injection is a design concept. InversifyJS is a library that automates it.**

The most important idea:

Instead of a class creating everything it needs, we provide those dependencies from outside.

The DI container simply automates the process of creating and connecting those objects.