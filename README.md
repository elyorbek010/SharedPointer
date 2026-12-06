# SharedPointer

A `shared_ptr` / `weak_ptr` pair in C++, in the style of Boost's 2003 smart pointers (`make_shared` overloads for zero to four constructor arguments, no variadic templates).

- One control block per object holds the strong and the weak count. The object is destroyed when the strong count reaches zero, the control block when both do.
- The counts are updated with atomic builtins (`my_atomic.hpp`, `__atomic_fetch_add`, `__atomic_compare_exchange_n`), so copies can be made and dropped from several threads.
- `weak_ptr::lock()` takes a strong reference with a compare-and-swap loop that refuses to go up from zero, so it can't revive an object that another thread is destroying.

## Build and test

```sh
cmake -S . -B build
cmake --build build
./build/SharedPointer/shared_pointer_tests
```

CMake fetches Catch2. The tests cover use counts, `unique()`, `make_shared`, `weak_ptr::lock()` and use counts under several threads.
