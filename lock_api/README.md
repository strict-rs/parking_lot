# `lock_api`

Build safe synchronization types on top of a raw lock implementation. The raw lock owns the synchronization state. Generic wrappers such as `Mutex` and `RwLock` associate it with the data it protects.

For a custom mutex, implement `RawMutex` and define type aliases for `lock_api::Mutex` and its guard using that raw type. Users then access the protected data through a guard whose lifetime tracks the lock.
