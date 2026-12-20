# Idempotent Payment / Ledger Service (Java 24 + Spring Boot 4.2)

- Strict `BigDecimal` `Money` value object with `RoundingMode.UNNECESSARY`
- Append-only double-entry `JournalEntry` enforcing debit + credit == 0.00
- `IdempotencyStore` with SHA-256 payload hash check, replay, and recoverable error release
- Deterministic ordered account locking (`ReentrantLock`) to avoid AB-BA deadlocks
- Atomic in-memory `OutboxEvent` recording

Run tests: `mvn clean test`
Run app: `mvn spring-boot:run`