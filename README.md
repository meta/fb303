# fb303

fb303 is a base [Thrift](https://github.com/facebook/fbthrift) service
and a common set of functionality for querying stats, options, and
other information from a service.

## Dependencies

fb303 depends on
* [folly](https://github.com/facebook/folly)
* [gflags](https://gflags.github.io/gflags/)
* [glog](https://github.com/google/glog)
* [fbthrift](https://github.com/facebook/fbthrift)

And all transitive dependencies of the above.

## Building and testing

[getdeps.py](build/fbcode_builder/getdeps.py) builds fb303 together with its
dependencies, at the revisions Meta's other open-source projects use. From the
root of a clone:

```sh
python3 build/fbcode_builder/getdeps.py build --src-dir=. fb303
```

`--src-dir=.` builds the clone; without it, getdeps fetches fb303 from GitHub.
`--allow-system-packages` uses installed system packages for the dependencies
that have them, and `getdeps.py install-system-deps --recursive fb303`
installs those packages.

getdeps also builds the tests, unless given `--no-tests`, and runs them with:

```sh
python3 build/fbcode_builder/getdeps.py test --src-dir=. fb303
```

`--filter` runs only the tests whose names match a regular expression, for
example `--filter TimeseriesTest`. Each test executable is one CTest test.
Not every test in `fb303/test` is part of the CMake build: `ctest -N` lists
those that are, in the directory that
`getdeps.py show-build-dir --src-dir=. fb303` prints.

A plain CMake build needs fb303's dependencies installed where CMake finds
them, for example through `CMAKE_PREFIX_PATH`. It builds the tests only with
`-DBUILD_TESTS=ON`, which also needs GoogleTest:

```sh
cmake -B _build -DBUILD_TESTS=ON
cmake --build _build
(cd _build && ctest --output-on-failure)
```

When another project builds fb303 with `add_subdirectory()` or
`FetchContent`, fb303 leaves its tests out, since that project's
`BUILD_TESTS` is for its own tests.

## Using fb303 for your service

You can have your own thrift service interface extend `fb303_core.BaseService` to
utilize the fb303 API. Some of the primary interfaces defined by fb303 are:
* `getStatus()` - Query the state of a running service.
* `getCounters()` - Get custom statistics about the performance and behavior of
a service.
* `getExportedValues()` - Get arbitrary string values exported by a service.
This can be used to export things such as the build metadata (version info and
the source control commit ID it was built from) and other key configuration
information.
* `getOptions()` / `setOption()` - Get and set configurable service parameters.

C++ service handler implementations can extend `facebook::fb303::BaseService` for
default implementations of the Thrift methods.

## Curious about the name?

Wikipedia: http://en.wikipedia.org/wiki/Roland_TB-303

The TB-303 makes bass lines.

Bass is what lies underneath any strong tune.

fb303 is the shared root of all Thrift services.

fb303 ⇒ FacebookBase303.

## Join the fb303 community

See the CONTRIBUTING file for how to help out.

## License

fb303 is licensed under Apache 2.0 as found in the LICENSE file.

## Note

fb303 is a dependency of many other projects at Facebook which expose
Thrift interfaces; some which have been open-sourced. Examples include
[edenfs](https://github.com/facebook/sapling),
[proxygen](https://github.com/facebook/proxygen), and
[fboss](https://github.com/meta/fboss).

This project has evolved over many years, and parts of it predate
C++11. While it provides useful functionality for service information
reporting, it is not representative of modern C++ coding standards.

An early version of fb303 was originally open-sourced in the Apache
Thrift project in 2008, and still exists in the Apache Thrift codebase
under
[contrib/fb303/](https://github.com/apache/thrift/tree/master/contrib/fb303).
The fb303 code has since continued evolving at Facebook.  This version
contained in this repository has significantly expanded functionality
with regards to statistics tracking and reporting in C++ services.
