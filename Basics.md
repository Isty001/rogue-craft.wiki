* Basics
   * [Environment, debug mode, tests](#environment)
   * [Memory management](#memory-management)
* Configurations Config
   * [JSON](#json-config)


## <a name="#environment">Environment, debug mode, tests</a>

Currently only two compile time environment variables are required. The first one is `DIR_CONFIG` where the [JSON data/definitions](#json-config) are located. The other is `DIR_CACHE`, where binary data is dumped. There are two more optional macros that can be defined. When installed, `DIR_CONFIG` will be at `~/.config/rogue-craft`, and `DIR_CACHE` at `~/.cache/rogue-craft`.

If `DEBUG_MODE` is defined, the program will do a bit extra work to collect, and display debug information, first of all about the [memory management](#memory-management). A warning will also be issued if not all is freed. You can simple compile and run the debug mode via `make run-debug`, in this case `DIR_CONFIG` and `DIR_CACHE` will be in the root directory. Some more debugging goodies can be found in `debug.h`.

When the tests run (`make test`) the `UNIT_TEST` macro is also defined. This is needed where is impossible to avoid calling something that is is may not initialized during testing (like ncurses), so it can be disabled. When testing, the test files are also compiled into the object, but run through a different `main()` to execute the tests. If more code has (useful) tests, is the better, of course because most of the leak hunting is done there (`make test-valgrind`), as ncurses won't release all of its resources on exiting, and it's hard to check with valgrind, that's why the debug profiler is really useful. 

For compiling the code, `gcc`, with `c11` support, `pthread` and `ncursesw` dev libraries are required. If you are on Linux, the first three are already given.


## <a name="#memory-management">Memory management</a>

As mentioned above, allocated memory is tracked in debug mode, but for this, the two wrapper functions `allocate` and `release`, located in `util.h` must be used instead of `malloc` and `free`. There are some cases when we need to use a lot of instances of the same object, in those cases a the hundreds of allocations wouldn't be too efficient, and could be painful to track them. These objects have their own `MemPool`, for its very simple API, click [here](https://github.com/Isty001/mem-pool)


## <a name="#json-config">JSON Configurations</a>


