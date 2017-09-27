The development is currently done in the `de.setf` branch.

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
thrift -help
```

### Quick tips ###

To generate lisp files from thrift definitions recursively (walking the includes within them), try something like:
```
thrift -r --gen cl tutorial.thrift
```