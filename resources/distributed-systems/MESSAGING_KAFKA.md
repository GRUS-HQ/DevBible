# Apache Kafka (Real Problems)

The 10 most common challenges in event-driven systems with Kafka and how to solve them.

### 1. Duplicate Message Processing
**Problem:** The consumer receives the same event twice.
**Solution:** Make processing **idempotent**. Use a unique ID in the event and check in a database (or Redis) whether that ID has already been processed before executing the action.

### 2. Message Ordering
**Problem:** Order events arrive out of order.
**Solution:** Kafka only guarantees order **within the same partition**. Set a *Partition Key* (e.g., the OrderId) to ensure all messages for that order go to the same partition.

### 3. Consumer Lag
**Problem:** Producers publish faster than consumers can process.
**Solution:** Increase the number of partitions on the topic and scale consumers horizontally. Optimize processing (avoid slow network calls in the loop).

### 4. Consumer Crash
**Problem:** The consumer fails after processing the message but before committing the *offset*.
**Solution:** Kafka will resend the message to another consumer in the group. That is why processing must be idempotent (see point 1).

### 5. Poison Messages
**Problem:** A message is corrupted or has an invalid format and always fails, blocking the rest of the queue.
**Solution:** Use a **Dead Letter Queue (DLQ)**. After X failed attempts, move the message to a separate topic (DLQ) and continue with the main queue.

### 6. Retry Strategy
**Problem:** The external API is temporarily down.
**Solution:** Retry with **Exponential Backoff** (wait 1s, 2s, 4s...). If it fails persistently, send it to the DLQ.

### 7. Partition Rebalancing
**Problem:** A new consumer joins the group and partitions are redistributed, causing pauses.
**Solution:** Use the CooperativeStickyAssignor (avoids "stop-the-world"). Ensure your consumer has a *Graceful Shutdown* to commit offsets before leaving.

### 8. Delivery Guarantees
**Problem:** What is the difference between delivery modes?
**Solution:**
- **At-most-once:** May lose messages (fast, no retries).
- **At-least-once:** May duplicate messages (the default in most cases).
- **Exactly-once:** Guaranteed via transactions in Kafka, but it **does not** apply to external systems (e.g., calling a payment API).

### 9. Kafka vs RabbitMQ
**Problem:** Which one should you choose?
**Solution:**
- **Kafka:** Very high throughput, message retention (you can read from the past), ideal for *Event Sourcing* and logs.
- **RabbitMQ:** Complex routing, low latency, deletes the message after consumption. Ideal for *Task Queues*.

### 10. Schema Evolution
**Problem:** The producer changes the event structure, but old consumers are still running.
**Solution:** Use a **Schema Registry** (with Avro or Protobuf). Define compatibility rules (Backward/Forward) to ensure the change does not break old consumers.

---

## See also

- [EVENT_DRIVEN_ARCHITECTURE.md](./EVENT_DRIVEN_ARCHITECTURE.md) — messaging models, delivery guarantees, patterns, and operational controls
- [PATTERNS.md](./PATTERNS.md) — distributed systems patterns
