### Quick tips ###

To generate lisp files from thrift definitions recursively (walking the includes within them), try something like:
```
thrift -r --gen cl tutorial.thrift
```

### Specification ###

* [Official whitepaper](https://thrift.apache.org/static/files/thrift-20070401.pdf)
* [Thrift - missing specification (RPC)](https://erikvanoosten.github.io/thrift-missing-specification/)