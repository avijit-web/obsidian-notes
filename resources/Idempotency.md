
#backend #design-patterns #programming 


# API Idempotency — Easy Notes

  

## 1. What is idempotency?

  

An operation is **idempotent** when repeating the same request produces the same final result as doing it once.

  

For an API that creates a ticket, the problem looks like this:

  

1. The user clicks **Create Ticket**.

2. The server creates the ticket.

3. The response gets lost because the network disconnects.

4. The user does not know whether the ticket was created.

5. The user clicks **Create Ticket** again.

  

Without protection, the server may create two tickets.

  

With **idempotency**, the client sends a unique key with the request. The server recognises a retry and returns the original result instead of creating another ticket.

  

> The goal is not to stop clients from retrying. The goal is to make retries safe.

  

## 2. The Idempotency-Key header

  

The client sends a key in the request header:

  

```http

POST /api/tickets

Idempotency-Key: 7f2b9d2e-unique-request-id

Content-Type: application/json

```

  

The request body might be:

  

```json

{

  "title": "Cannot log in",

  "description": "Password reset is not working"

}

```

  

The key identifies **one logical operation**.

  

- First attempt: use the key.

- Retry of that same operation: reuse the same key.

- A genuinely new ticket: generate a new key.

  

A UUID is commonly used for the key. The server should scope the key to the authenticated user (or account/tenant), so two different users can safely use the same key.

  

## 3. The important rule: same key, same request

  

An idempotency key must not be reused for different data.

  

Example:

  

| Request | Key | Body | Expected result |

|---|---|---|---|

| First request | `abc-123` | Create ticket A | Create ticket A |

| Retry | `abc-123` | Create ticket A | Return original result |

| Different request | `abc-123` | Create ticket B | Reject with conflict |

  

Why? If the server only checks the key, it might accidentally return the result of ticket A when the client intended to create ticket B.

  

To detect this, the server creates a **request fingerprint** (a hash of the relevant request data).

  

## 4. What is a request fingerprint?

  

A fingerprint is a fixed-size value calculated from the important parts of the request.

  

In the example code:

  

```js

const requestHash = crypto

  .createHash("sha256")

  .update(JSON.stringify({ title, description }))

  .digest("hex");

```

  

This calculates a SHA-256 hash from the ticket title and description.

  

The server stores the hash with the created ticket.

  

When another request arrives with the same idempotency key:

  

- Same hash → it is treated as a retry.

- Different hash → return `409 Conflict`.

  

**Important:** Hash the fields that define the operation. Do not include random values or changing metadata. For complex JSON, use a stable/canonical serialization so equivalent objects with different property ordering do not accidentally produce different fingerprints. Validate and normalise input before hashing.

  

## 5. How the supplied implementation works

  

The example uses:

  

- **Node.js / Express** — handles the HTTP request.

- **MongoDB / Mongoose** — stores the ticket and provides durable duplicate protection.

- **Redis** — stores a temporary copy of the completed API response.

- **SHA-256** — creates the request fingerprint.

  

### Step 1 — Read the idempotency key

  

```js

const idempotencyKey = req.headers["idempotency-key"];

  

if (!idempotencyKey) {

  return res.status(400).json({

    message: "Idempotency-Key header is required"

  });

}

```

  

The API requires the client to send a key. If it is missing, the request is rejected with `400 Bad Request`.

  

### Step 2 — Identify the user and fingerprint the request

  

```js

const userId = req.user.id;

const { title, description } = req.body;

  

const requestHash = crypto

  .createHash("sha256")

  .update(JSON.stringify({ title, description }))

  .digest("hex");

```

  

The authenticated user's ID is used to scope the operation. The hash represents the submitted ticket data.

  

### Step 3 — Build the Redis key and check the cache

  

```js

const redisKey = `idempotency:${userId}:${idempotencyKey}`;

  

const value = await redis.get(redisKey);

const cached = value ? JSON.parse(value) : null;

```

  

Redis is checked first because it can return a previously saved response quickly.

  

If a cached record exists:

  

```js

if (cached.requestHash !== requestHash) {

  return res.status(409).json({

    message: "Idempotency key reused with different data"

  });

}

  

return res

  .status(cached.statusCode)

  .json(cached.response);

```

  

The server compares the fingerprint. If it matches, the server sends the saved status code and response. It does not create another ticket.

  

If Redis is unavailable, this example logs the error and continues to MongoDB. Redis is an optimisation here, not the only protection against duplicates.

  

### Step 4 — Check MongoDB

  

```js

let ticket = await Ticket.findOne({

  userId,

  idempotencyKey

});

```

  

Why check MongoDB if Redis was already checked?

  

Because Redis is temporary. Its data can expire, be evicted, or become unavailable. MongoDB is the durable record in this design.

  

If the ticket already exists, the server can use it instead of creating another one.

  

### Step 5 — Create the ticket only if it does not exist

  

```js

if (!ticket) {

  ticket = await Ticket.create({

    userId,

    title,

    description,

    idempotencyKey,

    requestHash

  });

}

```

  

If no record exists, the server creates one.

  

But there is a race condition to consider.

  

### Step 6 — Handle simultaneous requests

  

Imagine two identical requests arrive at almost exactly the same time:

  

```text

Request A                    Request B

---------                    ---------

Find ticket → none           Find ticket → none

Create ticket                Create ticket

```

  

Both requests may pass the initial database lookup before either one has inserted the record.

  

A normal `findOne()` check alone cannot prevent this.

  

The database must enforce uniqueness. For example, create a **compound unique index**:

  

```js

ticketSchema.index(

  { userId: 1, idempotencyKey: 1 },

  { unique: true }

);

```

  

Now MongoDB will allow only one record for that user and key.

  

One request wins. The other receives a duplicate-key error (`11000`). The losing request should fetch the record that the winning request created:

  

```js

catch (error) {

  if (error.code !== 11000) {

    throw error;

  }

  

  ticket = await Ticket.findOne({

    userId,

    idempotencyKey

  });

}

```

  

This is why the unique index is essential. **The database constraint, not the earlier lookup, is the final protection against concurrent duplicates.**

  

After retrieving the record, compare its stored fingerprint with the new request's fingerprint. Return `409 Conflict` if they differ.

  

### Step 7 — Prepare and cache the response

  

```js

const response = {

  success: true,

  ticket

};

  

await redis.set(

  redisKey,

  JSON.stringify({

    requestHash,

    statusCode: 201,

    response

  }),

  { EX: 86400 }

);

```

  

The response is saved in Redis for `86400` seconds (24 hours).

  

A later retry can return the saved response without querying MongoDB.

  

The Redis record contains:

  

- `requestHash` — verifies that the retry has the same request data.

- `statusCode` — remembers the original HTTP status.

- `response` — remembers the original response body.

  

The API then returns `201 Created`.

  

## 6. Full flow at a glance

  

```text

Client sends request with Idempotency-Key

                  |

                  v

          Is the key present?

             /         \

           No           Yes

           |             |

       Return 400        v

                  Calculate request hash

                          |

                          v

                    Check Redis

                    /         \

                Cache hit    Cache miss

                   |             |

             Compare hash        v

              /      \      Check MongoDB

          Different  Same       |

             |        |         v

           409    Replay     Ticket exists?

                  response    /       \

                            Yes        No

                             |          |

                             |      Create ticket

                             |          |

                             |    Unique index protects

                             |    simultaneous requests

                             |          |

                             +----------+

                                    |

                                    v

                         Compare stored request hash

                              /           \

                         Different       Same

                            |              |

                           409       Save response in Redis

                                           |

                                           v

                                      Return result

```

  

## 7. Why use both Redis and MongoDB?

  

| Redis | MongoDB |

|---|---|

| Fast response lookup | Durable record |

| Stores a temporary response copy | Stores the actual ticket and key |

| Can expire after a TTL | Survives Redis cache expiry |

| Useful for reducing repeated database work | Unique index prevents duplicate records |

  

A useful way to remember it:

  

- **MongoDB is the durable source of truth.**

- **Redis is a fast response cache.**

- **The unique database index protects against concurrent inserts.**

  

Redis alone is not enough for durable idempotency if its key can disappear while the operation still needs protection.

  

## 8. What happens when something fails?

  

### Case A — The response is lost after the ticket is created

  

The client retries with the same key.

  

- Redis may contain the saved response: replay it.

- If Redis does not contain it, MongoDB finds the existing ticket.

- The server returns the existing result instead of creating another ticket.

  

### Case B — Redis is unavailable

  

In this example, Redis read/write failures are logged and the request continues.

  

MongoDB still provides duplicate protection through the unique index.

  

The trade-off is that retries may require database work instead of a fast cache response.

  

### Case C — Two requests arrive simultaneously

  

Both may initially find no ticket.

  

The compound unique index allows only one insert. The other request handles duplicate-key error `11000` and fetches the winner's record.

  

### Case D — The same key is reused with different data

  

The stored fingerprint and new fingerprint differ.

  

The API returns `409 Conflict`. The client must use a new key for a genuinely new operation.

  

## 9. Important production considerations

  

The supplied example demonstrates the core pattern, but a production implementation should consider these details:

  

1. **Create the unique index:** Ensure the compound unique index exists in MongoDB. A schema declaration alone is not proof that the index has actually been created in the database.

2. **Handle the duplicate-key race carefully:** After error `11000`, fetch the winning record. Handle the unlikely case where it cannot be found (for example, return a retryable server error rather than dereferencing `null`).

3. **Handle in-progress requests:** The example does not have an explicit `processing` state. For a longer operation, store an idempotency record with states such as `processing` and `completed`. A concurrent retry can then wait, receive a clear in-progress response, or retry later.

4. **Think about the crash window:** The ticket can be committed to MongoDB and the server can crash before writing the Redis cache. A retry can recover by finding the ticket in MongoDB. This is one reason the database record is essential.

5. **Keep the operation and idempotency record consistent:** If an operation writes multiple database records, use a MongoDB transaction where appropriate, or design a recoverable workflow. Do not assume that a Redis write and a MongoDB write are one atomic transaction.

6. **Define key retention:** Redis uses a 24-hour TTL in this example. Decide how long MongoDB should retain the idempotency key too. If the database record is deleted earlier, a later retry could create the operation again.

7. **Validate input:** Validate the body and enforce key length/format limits. Hash normalised, validated business fields.

8. **Scope keys correctly:** Use the authenticated user, account, or tenant as part of the uniqueness scope. Include the operation/endpoint in the scope if the same key could otherwise be used for different kinds of operations.

9. **Replay the correct result:** Save the original status code and response body. Decide deliberately which errors should be stored and replayed; do not blindly cache transient failures.

10. **Protect sensitive data:** Avoid storing secrets or unnecessary personal data in cached responses. Apply suitable Redis access controls and TLS.

11. **Do not confuse idempotency with authentication:** Every retry must still be authenticated and authorised.

12. **Monitor failures:** Log duplicate-key races, Redis failures, unexpected hash mismatches, and stuck in-progress operations without logging sensitive request contents.

  

## 10. Idempotency and payment APIs

  

Idempotency is especially important for payment operations.

  

Example:

  

1. A customer clicks **Pay**.

2. The backend sends a payment request to a payment provider.

3. The provider processes the payment.

4. The response gets lost.

5. The backend retries.

  

Without idempotency, the retry could charge the customer again.

  

A common approach is to send an idempotency key to the payment provider when creating or capturing a payment, where that provider supports it. The backend should also persist its own payment-operation state and provider identifiers.

  

**Important:** A local database key does not automatically make an external payment provider call idempotent. The external call needs its own safe retry strategy.

  

## 11. Idempotency and webhooks

  

Webhook providers may deliver the same event more than once. Your webhook handler should therefore be idempotent too.

  

A typical design:

  

```text

Payment provider sends webhook

              |

              v

Verify webhook signature

              |

              v

Check event ID in database

              |

        Already processed?

          /          \

        Yes           No

         |             |

   Return success   Record event safely

                       |

                       v

                 Apply business update

                       |

                       v

                Mark event processed

                       |

                       v

                 Return success

```

  

Use a unique database constraint on the provider's event ID (often scoped by provider/account). This protects against two copies arriving at the same time.

  

If webhook work is sent to BullMQ:

  

- The webhook handler should safely record/deduplicate the event before or as part of enqueueing it.

- The worker should also be safe to retry.

- Use a stable job ID where appropriate, but do not rely on BullMQ job IDs as the only permanent deduplication record.

- Make the business update idempotent in the database.

- Acknowledge the webhook only after it has been durably accepted according to your design.

  

A queue helps with background processing and retries. It does **not** automatically make the business operation idempotent.

  

## 12. Idempotency vs. related concepts

  

| Concept | Main purpose |

|---|---|

| Idempotency key | Recognise retries of the same logical request |

| Request fingerprint | Detect reuse of a key with different request data |

| Unique database index | Prevent duplicate records, including concurrent inserts |

| Redis cache | Return a previously saved response quickly |

| BullMQ | Process background jobs with queueing and retry capabilities |

| Webhook event deduplication | Avoid processing the same provider event more than once |

| Database transaction | Keep related database changes consistent |

  

These concepts solve different problems. They are often used together.

  

## 13. What to remember

  

- Networks fail, and clients retry.

- A retry should not accidentally repeat a business operation.

- The client reuses the same idempotency key for the same logical operation.

- The server compares a request fingerprint to detect different payloads.

- Redis can speed up replaying a completed response.

- A durable database record and unique index provide the core duplicate protection.

- Concurrent requests must be handled; a `findOne()` check by itself is not enough.

- Payment calls, webhook handlers, and background workers need their own retry-safe design.

  

**One-line summary:** Idempotency makes repeated delivery of the same request safe by ensuring that one logical operation produces one business result.