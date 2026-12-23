# `parking_lot_core`

Implement synchronization primitives that suspend and wake waiting threads. The parking lot stores queues separately from lock state and identifies each queue by a key, typically the address of the lock.

Use the parking and unparking operations only when implementing a primitive that can uphold their synchronization requirements. Applications that need a ready-to-use mutex or reader-writer lock can use `parking_lot`.
