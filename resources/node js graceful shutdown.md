#backend 


# Safe Deployments in Node.js: Graceful Shutdown, Connection Draining, and Database Migrations

  

These notes explain the two topics from the screenshots:

  

1.  **Graceful shutdown with a load balancer (AWS ALB / Nginx)**

2.  **Handling in-flight requests safely during a database schema

    migration**

  

The central idea is simple:

  

> When deploying a new version, don't abruptly kill the old application

> while it is still handling users' requests or while it still depends

> on the old database structure.

  

------------------------------------------------------------------------

  

# Part 1: Graceful Shutdown with a Load Balancer

  

## 1. The situation

  

Imagine your application is running on two EC2 instances:

  

-   Instance A runs application version **v1**.

-   Instance B runs application version **v1**.

  

An AWS Application Load Balancer (ALB) sits in front of them. Users send

requests to the ALB, and it distributes those requests across healthy

instances.

  

Now you want to deploy version **v2**.

  

A common deployment approach is to start a new instance with v2, move

traffic to it, and then retire the old instances. This is often called a

**rolling deployment** or part of a **blue-green deployment**, depending

on the exact strategy.

  

## 2. What is a Target Group?

  

In AWS ALB, a **Target Group** is the group of destinations to which the

load balancer can route requests.

  

For example:

  

  Target       Application version   State

  ------------ --------------------- ---------

  Instance A   v1                    Healthy

  Instance B   v1                    Healthy

  Instance C   v2                    Healthy

  

Before sending traffic to Instance C, the load balancer should consider

it healthy. This is normally determined using a configured health-check

endpoint.

  

## 3. Step 1 --- Start the new instance

  

Create or start a new instance with the updated application.

  

For example:

  

-   Instance A: v1

-   Instance B: v1

-   Instance C: v2

  

The new instance should finish starting up and pass its health checks

before it receives production traffic.

  

**Why?** If the load balancer sends users to an application that has not

finished starting, users may receive errors.

  

## 4. Step 2 --- Register the new instance in the Target Group

  

Register Instance C with the ALB Target Group.

  

Once it becomes healthy, the ALB can send new requests to it.

  

At this point, the old instances may still be serving requests. The new

instance is added before the old ones are removed, so capacity is not

intentionally taken away first.

  

## 5. Step 3 --- Deregister the old instance and let it drain

  

When you are ready to retire Instance A, deregister it from the Target

Group.

  

The ALB places the target into a **draining** state (often described as

connection draining).

  

During draining:

  

-   The ALB stops choosing that target for new requests.

-   Requests already being handled by the target are given time to

    complete.

-   New requests are routed to other healthy targets, such as Instances

    B and C.

  

Think of it like a restaurant:

  

-   Stop seating new customers at one table.

-   Let the customers already sitting there finish.

-   Then clear the table.

  

**Important:** Draining does not mean the ALB can guarantee that every

request will finish. It gives existing work a limited opportunity to

complete.

  

## 6. Step 4 --- Choose the deregistration delay (for example, 300 seconds)

  

The **deregistration delay** is the maximum period the ALB waits before

completing target deregistration.

  

For example, if the delay is configured as 300 seconds:

  

-   At 0 seconds: the target begins draining.

-   At 10 seconds: one existing request finishes.

-   At 60 seconds: another request finishes.

-   At 180 seconds: another request finishes.

-   At 300 seconds: the configured waiting period expires.

  

If all requests finish before 300 seconds, the target can finish

draining earlier.

  

If a request is still running when the delay expires, it may be

interrupted. The delay is a maximum waiting period, not a promise that

every request will complete.

  

### How do you choose the delay?

  

Don't automatically choose 300 seconds. Choose a value based on the real

work your application handles.

  

Consider:

  

1.  How long do normal HTTP requests take?

2.  Are there long-running requests, such as file uploads or report

    generation?

3.  What do the slow requests look like in production (for example, P95

    and P99 latency)?

4.  How much extra time should be allowed for unusually slow requests?

5.  What are the application's and platform's own timeout limits?

  

Example:

  

  Operation           Expected duration

  ----------------- -------------------

  Login                          200 ms

  Dashboard API                  500 ms

  Create order                2 seconds

  Generate report            30 seconds

  Large upload               90 seconds

  

If a normal upload can take around 90 seconds, a 30-second draining

delay may be too short. You might choose a longer delay, with a safety

margin, after considering the ALB, client, application, and deployment

timeouts.

  

These numbers are examples. Measure your own application instead of

copying them.

  

### A useful distinction

  

A long-running operation does not always need to keep an HTTP request

open.

  

For example, an API can accept a video-processing request, enqueue a

BullMQ job, and immediately return a job ID. The worker then processes

the video in the background.

  

``` js

app.post("/process-video", async (req, res) => {

  const job = await videoQueue.add("process", req.body);

  

  res.status(202).json({

    message: "Video processing queued",

    jobId: job.id

  });

});

```

  

The HTTP request is now short, even though the video processing may take

several minutes.

  

The BullMQ worker still needs its own graceful-shutdown handling. HTTP

connection draining does not automatically finish background jobs.

  

## 7. Step 5 --- The old process receives SIGTERM

  

After the target has been drained and the deployment system is ready to

stop the old instance, the process may receive **SIGTERM**.

  

SIGTERM is an operating-system signal that means:

  

> Please terminate gracefully.

  

It gives the application a chance to stop accepting work and clean up

resources before exiting.

  

The exact order and timing depend on the deployment platform and

configuration. ALB draining and sending SIGTERM are related parts of a

deployment, but they are not the same operation.

  

## 8. Step 6 --- Node.js performs graceful shutdown

  

In Node.js, you can listen for SIGTERM and close the HTTP server.

  

``` js

const server = app.listen(3000, () => {

  console.log("Server running on port 3000");

});

  

process.on("SIGTERM", () => {

  console.log("SIGTERM received. Starting graceful shutdown...");

  

  server.close(async () => {

    console.log("HTTP server closed.");

  

    try {

      await mongoose.disconnect();

      console.log("MongoDB disconnected.");

  

      process.exit(0);

    } catch (error) {

      console.error("Error during shutdown:", error);

      process.exit(1);

    }

  });

});

```

  

### What does `server.close()` do?

  

At a high level, it:

  

1.  Stops the HTTP server from accepting new connections.

2.  Allows existing connections to finish their ongoing requests.

3.  Calls its callback once the server has closed.

  

The callback is where you can close resources such as database

connections.

  

**Important:** `server.close()` is not a complete production shutdown

strategy on its own. You should also consider:

  

-   A maximum shutdown deadline, so the process cannot wait forever.

-   Database operations and transactions still in progress.

-   Keep-alive connections and long-lived connections.

-   WebSockets or Server-Sent Events.

-   BullMQ workers and other background jobs.

-   Whether the deployment platform might forcibly terminate the process

    after its own grace period.

  

Also, the ALB deregistration delay and the process's shutdown grace

period must be configured to work together. Otherwise, the platform

might terminate the process before it has finished its cleanup.

  

## 9. Draining vs. graceful shutdown

  

These concepts are related, but they are not interchangeable.

  

  -----------------------------------------------------------------------

  Mechanism                           Responsibility

  ----------------------------------- -----------------------------------

  ALB connection draining             Stops routing new requests to a

                                      deregistering target and gives

                                      existing requests time to finish

  

  `SIGTERM`                           Signals the application that it

                                      should shut down

  

  Node.js `server.close()`            Stops accepting new connections and

                                      waits for existing server

                                      connections to close

  

  Application cleanup                 Closes database connections,

                                      workers, queues, and other

                                      resources

  -----------------------------------------------------------------------

  

### Easy way to remember

  

-   **Draining:** Stop giving the old instance new work.

-   **Graceful shutdown:** Finish or safely stop remaining work and

    clean up before exiting.

  

------------------------------------------------------------------------

  

# Part 2: Database Migration During Deployment

  

## 1. What is a database schema migration?

  

A **schema migration** changes the structure of a database.

  

Examples:

  

-   Adding a column or field.

-   Renaming a column or field.

-   Removing a column or field.

-   Changing a data type.

-   Adding an index or constraint.

-   Splitting one field into multiple fields.

  

The danger is that the old application version may expect the old schema

while the new application version expects the new schema.

  

## 2. Example: changing a user field

  

Suppose the old application (v1) stores users like this:

  

``` js

{

  name: "Avijit",

  email: "avijit@example.com"

}

```

  

The new application (v2) expects:

  

``` js

{

  fullName: "Avijit",

  email: "avijit@example.com",

  phone: "1234567890"

}

```

  

The new code expects `fullName`, but existing records still have `name`.

  

If you immediately remove or rename `name`, an old application instance

that is still running may fail when it tries to read or write that

field.

  

This is a **backward-compatibility problem** between application

versions and the database schema.

  

## 3. What are in-flight requests?

  

An **in-flight request** is a request that has already reached the

server and is still being processed.

  

For example:

  

1.  A user sends a request to update their profile.

2.  The old application (v1) begins processing it.

3.  Deployment starts.

4.  The request is still executing code that expects the old schema.

  

If the database schema is changed incompatibly while that request is

running, the request may fail.

  

So you need to account for requests that are already in progress before

making an incompatible schema change.

  

## 4. How do you let in-flight requests finish?

  

In a load-balanced deployment, the process generally looks like this:

  

1.  **Stop sending new traffic to the old instance.**\

    Deregister it from the ALB Target Group so it enters draining.

  

2.  **Give existing requests time to finish.**\

    The ALB's deregistration delay gives the target a limited period to

    drain.

  

3.  **Shut down the old application safely.**\

    The deployment system sends SIGTERM, and the Node.js process uses

    `server.close()` and application cleanup.

  

4.  **Confirm that old application instances are no longer using the old

    schema.**\

    This matters if the migration is incompatible with the old code.

  

This explains how draining and graceful shutdown help protect in-flight

HTTP requests.

  

### A crucial limitation

  

Finishing in-flight requests does **not** automatically make every

database migration safe.

  

For example, if old and new application instances run at the same time

during a rolling deployment, both versions may access the database

concurrently. A migration that immediately removes a field used by v1

can break v1 even if no individual request was in flight at the exact

moment of the migration.

  

That is why production systems commonly use backward-compatible

migrations.

  

------------------------------------------------------------------------

  

# Part 3: Expand and Contract Migration

  

A safer approach for many zero-downtime deployments is called **Expand

and Contract**.

  

Instead of changing the schema incompatibly in one step, make the change

gradually so old and new application versions can coexist.

  

Let's use the `name` to `fullName` example.

  

## Phase 1 --- Expand the schema

  

Add the new `fullName` field, but keep the old `name` field.

  

The database can now contain both fields:

  

``` js

{

  name: "Avijit",

  fullName: "Avijit",

  email: "avijit@example.com"

}

```

  

At this stage, don't remove `name`, because the old application still

needs it.

  

## Phase 2 --- Migrate existing data

  

Copy the existing values from `name` into `fullName`.

  

Conceptually:

  

``` text

For each user:

    if fullName is missing:

        fullName = name

```

  

For a large database, perform this backfill in manageable batches rather

than trying to update everything in one enormous operation.

  

Make the migration safe to retry where possible.

  

## Phase 3 --- Deploy compatible application code

  

Deploy code that understands the transition.

  

Depending on the application, it might:

  

-   Read `fullName`, with a fallback to `name` during the transition.

-   Write both `name` and `fullName` temporarily.

-   Or use another compatibility strategy appropriate to the data and

    deployment order.

  

The important requirement is that old and new application versions can

safely coexist while the rollout is happening.

  

## Phase 4 --- Confirm old code is gone

  

Before removing `name`, make sure:

  

-   All old application instances have been retired.

-   No old background workers are still using `name`.

-   No other service or script depends on `name`.

-   The new application is successfully using `fullName`.

  

## Phase 5 --- Contract the schema

  

Only now remove the old `name` field and remove compatibility code that

is no longer needed.

  

The final record becomes:

  

``` js

{

  fullName: "Avijit",

  email: "avijit@example.com"

}

```

  

The old field has been safely retired.

  

## Expand and Contract at a glance

  

  -----------------------------------------------------------------------

  Phase                   Database                Application

  ----------------------- ----------------------- -----------------------

  Expand                  Add `fullName`; keep    Old code still works

                          `name`                  

  

  Backfill                Copy values into        Existing data is

                          `fullName`              updated

  

  Compatibility rollout   Keep both fields        New code supports

                                                  transition

  

  Verify                  Both fields still exist Confirm old code is

                                                  gone

  

  Contract                Remove `name`           New code uses

                                                  `fullName`

  -----------------------------------------------------------------------

  

This is a general pattern. The exact implementation depends on the

database, the size of the data, and how the old and new code interact.

  

------------------------------------------------------------------------

  

# Part 4: How the Two Topics Fit Together

  

There are two different problems to solve during deployment.

  

## Problem A: What happens to requests already running on the old server?

  

Use:

  

-   ALB draining.

-   A suitable deregistration delay.

-   SIGTERM.

-   Node.js graceful shutdown.

-   Cleanup of database connections and background workers.

  

## Problem B: What happens when old and new code expect different database structures?

  

Use:

  

-   Backward-compatible schema changes.

-   Expand and Contract migrations.

-   Data backfills.

-   Compatibility between old and new application versions.

  

These solve related but different problems.

  

**Draining protects requests and helps retire old instances safely.

Expand and Contract protects database compatibility across application

versions.**

  

## Final mental model

  

Imagine you're renovating a restaurant while it remains open.

  

-   **ALB draining:** Stop seating new customers in the section being

    renovated.

-   **In-flight requests:** Let customers who are already there finish.

-   **Graceful shutdown:** Clean up the section before closing it.

-   **Expand and Contract:** Make structural changes in stages so the

    restaurant can keep operating while the renovation happens.

  

------------------------------------------------------------------------

  

# What to Practise

  

A sensible learning sequence for a Node.js developer:

  

1.  Build a small Express API.

2.  Add a long-running endpoint (for example, one that waits several

    seconds).

3.  Implement SIGTERM handling and `server.close()`.

4.  Send a request, then trigger SIGTERM while the request is running.

5.  Observe whether the request finishes before the server exits.

6.  Practise a backward-compatible database change.

7.  Practise an Expand and Contract migration.

8.  Later, test the deployment flow with Docker and AWS ALB or another

    load balancer.

  

You do not need to learn every orchestration detail immediately. First

understand what each mechanism protects and practise graceful shutdown

in a small application.