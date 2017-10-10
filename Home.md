The development is currently done in the `develop` branch.

### Thrift docs ###

* [Apache docs](https://thrift.apache.org/docs/)
* [Thrift - missing specification (RPC, binary and compact protocols)](https://erikvanoosten.github.io/thrift-missing-specification/)
* [Apache - integration test suite](https://thrift.apache.org/test/)
* [Official whitepaper by Facebook - dated](https://thrift.apache.org/static/files/thrift-20070401.pdf)
  * Note: `byte` is actually considered an obsolete name now; `i8` is preferred to emphasize it's a signed type.
* [A potentially outdated wiki](https://wiki.apache.org/thrift/)

### Generator parameters ###

Parameter|Explanation
---------|-----------
no_asd|Do not define ASDF systems for each generated Thrift program.
sys_pref=|The prefix to give ASDF system names. Default: thrift-gen-

These can also be checked with:
```
thrift --help
```

### Quick tips ###

To generate lisp files from Thrift IDL ones recursively (walking the includes within them), try something like:
```
thrift -r --gen cl tutorial.thrift
```

### Known issues ###
* Currently the CL cross-test server fails against the Rust and C_GLIB (at least). This is due to some sort of incompatibility in the exception systems, or maybe their implementation in cross-tests. The test that fails doesn't specify very well what it wants to happen. The exception it expects to be thrown is not defined in the IDL file. Documentation on it is lacking. It sort of seems like an implementation detail of Thrift libraries for specific languages, not a part of the protocol or IDL system. And yet it's there, in the tests.
  * For now, those failures have been added to known_failures_Linux.json so they don't come up as unexpected when running the full cross-test.