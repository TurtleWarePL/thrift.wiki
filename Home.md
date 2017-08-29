### Quick tips ###

To generate lisp files from thrift definitions recursively (walking the includes within them), try something like:
```
thrift -r --gen cl tutorial.thrift
```