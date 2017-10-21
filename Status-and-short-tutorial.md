# Thrift for Common Lisp

## What works

* A working server and client implementation
* A working IDL generator
* Binary protocol, buffered TCP/IP transport (based on USocket)
* Cross-tests
  * All relevant tests pass
  * They are built together with the rest of the cross-test suite using Clon
  * We are using Fiasco for the client side, which is the one that does all the assertions
* Thrift [minimal requirements](https://thrift.apache.org/docs/HowToNewLanguage)
  * [Framed transport](http://thrift-tutorial.readthedocs.io/en/latest/thrift-stack.html)
  * [Multiplex protocol](https://issues.apache.org/jira/browse/THRIFT-563).

## Cleanups

* Implementation-specific gray stream code has been replaced with
  `trivial-gray-streams` where possible
* Unnecessary abstraction over request/response has been removed (they
  had custom generic-function metaclass for no apparent reason)
* Macros used by generated code has been refactored to be more readable.

## How is it built?

* Unlike with other languages, we do not build the CL library together
  with Thrift, even if a compiler is available
* Ideally, the library would be available separately from a service
  like GitHub and from Quicklisp, apart from the sources being
  included with Thrift
* We do, however, build the TestClient and TestServer binaries for
  cross-tests from the bundled source code when 'make precross' or
  'make cross' is used

## What needs to be done?

* CL library self-tests
  * Migrate self-tests to fiasco (minor, cross tests are more important)

# Tutorial

## Building

Thrift and its libraries require some preinstalled software for build
purposes. This list may be not exhaustive because some Thrift
dependencies are not verified at time of the configure script and lead
to fail of `make` (unrelated to CL port), others are important for
`make check` target etc. Package names are taken from Ubuntu
repository.

    sudo apt install build-essential libtool automake bison flex \
	         libssl-dev libboost-all-dev \
			 python2.7-dev python3-dev python-pip

	# for python test suite
	pip install six

### Clone the repository

Repository has a working prototype of code covering all
functionality. Commits are not cleaned yet.

    mkdir ~/Workspace && cd ~/Workspace
    git clone git@github.com:TurtleWarePL/thrift.git
    cd thrift
    git checkout de.setf

### Build

    ./bootstrap.sh
    ./configure

The `configure` script accepts parameters like `--with-qt5` or `--without-qt5`
to build (or not) specific libraries.

Now you're ready to build. This will build the code generator for *all* languages,
plus any libraries that had a `yes` - meaning you have the required compiler and dependencies.

If you have SBCL, you should see something like this:

    Building Common Lisp tests... : yes
    (...)
    Common Lisp Library:
       Using Common Lisp ......... : /usr/bin/sbcl
       Using Common Lisp version . : SBCL 1.3.20

Let's go:

    make
    make check
    sudo make install

If build fails, issue `git clean -ifxd` (make clean target doesn't
clean everything), add missing dependencies and repeat whole build
procedure with:

    ./bootstrap.sh && ./configure && make && make check && make install

Note, that make check may have some failures in cpp library or in
other Thrift component. This may be a symptom of missing dependencies,
but is not fatal. "Real" tests are the cross tests, which are meant to
check if all languages can work fine together as expected. For more
information see
[https://thrift.apache.org/test/](https://thrift.apache.org/test/).

    make cross

Output in the console will show what exactly was tested and where to
look for cross tests details.

### Installing the CL library

Link `thrift/lib/cl/thrift.asd` in place accessible by ASDF (it is
needed for CL, maybe we should put it in Quicklisp?):

    ln -s ~/Workspace/thrift/lib/cl/ ~/common-lisp/thrift-library

External dependencies[^1] are bundled in `lib/cl/externals` directory. To
load CL library without modifying central registry type in the REPL:

    (load "~/Workspace/thrift/lib/cl/load-locally.lisp")

[^1] Exernal dependencies are `closer-mop`, `puri`, `trivial-utf-8`,
`ieee-floats`, `split-sequence`, `usocket`, `alexandria` and
`trivial-gray-streams`.

## Common Lisp integartion

### Generating CL code from an IDL file

Thrift software comes with a tutorial part of which are IDL files
`tutorial.thrift` and `shared.thrift` (where the former includes the
latter to illustrate definition inheritance capabilities).

    mkdir ~/Workspace/sandbox && cd ~/Workspace/sandbox
    thrift -r --gen cl ~/Workspace/repo/thrift/tutorial/tutorial.thrift

The `-r` option stands for `recurse`. It generates the included
`*.thrift` files as well (in this case `shared.thrift`).

The output should now be in the `gen-cl` folder. Directory contains
two sub-directories having definitions of both `shared` and `tutorial`
services in Common Lisp. These definitions are sufficient to use
Common Lisp as a client of another Thrift-enabled library as-is.

### Using CL as a client

First, launch the tutorial server in, for example, python,

    python ~/Workspace/thrift/tutorial/py/PythonServer.py

or c++.

    ~/Workspace/thrift/tutorial/cpp/TutorialServer

Next, in the REPL:

```
CL-USER> (ql:quickload 'thrift)
To load "thrift":
  Load 1 ASDF system:
    thrift
; Loading "thrift"

(THRIFT)
CL-USER> (asdf:load-asd "~/Workspace/sandbox/gen-cl/tutorial/thrift-gen-tutorial.asd")
T
CL-USER> (asdf:load-asd "~/Workspace/sandbox/gen-cl/shared/thrift-gen-shared.asd")
T
CL-USER> (ql:quickload 'thrift-gen-tutorial)
To load "thrift-gen-tutorial":
  Load 1 ASDF system:
    thrift-gen-tutorial
; Loading "thrift-gen-tutorial"
[package shared]..................................
[package shared]..................................
[package shared]..................................
[package shared-implementation]...................
[package shared-implementation]...................
[package shared-implementation]...................
[package shared-response].........................
[package shared-response].........................
[package shared-response].........................
[package tutorial]................................
[package tutorial]................................
[package tutorial]................................
[package tutorial-implementation].................
[package tutorial-implementation].................
[package tutorial-implementation].................
[package tutorial-response].......................
[package tutorial-response].......................
[package tutorial-response].............
(THRIFT-GEN-TUTORIAL)
```

Now you're ready to try connecting to the Python server and using
one of the provided functions.

```
CL-USER> (thrift:with-client (prot #u"thrift://127.0.0.1:9090")
           (tutorial.calculator:add prot 2 3))
5
CL-USER> (thrift:with-client (prot #u"thrift://127.0.0.1:9090")
           (tutorial.calculator:ping prot))
NIL
CL-USER> (thrift:with-client (prot #u"thrift://127.0.0.1:9090")
           (tutorial.calculator:calculate prot 42
                                          (tutorial:make-work
                                           :op tutorial:operation.divide
                                           :num1 4 :num2 2
                                           :comment "hi")))
2
```

Watch the server's output as well.

### Using CL as a server

For making Common Lisp a server, we need to implement appropriate
functions in `shared-implementation` and `tutorial-implementation`
packages. Functions which are needed to be implemented may be found
either in IDL files or in generated lisp source code declared with
macro `def-service`.

Without further ado here is a server implementation. Put it in
"~/Workspace/sandbox/server.lisp".

```common-lisp
(cl:eval-when (:compile-toplevel :load-toplevel :execute)
  (asdf:load-asd "~/Workspace/sandbox/gen-cl/tutorial/thrift-gen-tutorial.asd")
  (asdf:load-asd "~/Workspace/sandbox/gen-cl/shared/thrift-gen-shared.asd")
  (asdf:load-system 'thrift-gen-shared)
  (asdf:load-system 'thrift-gen-tutorial))

(cl:in-package #:tutorial-implementation)

;; (in-package #:shared.shared-service-implementation)

(defun shared.shared-service-implementation:get-struct (key)
  (shared:make-sharedstruct :key key :value "dummy answer"))

;; (in-package #:tutorial.calculator-implementation)

(defun tutorial.calculator-implementation:add (a b)
  (+ a b))

(defun tutorial.calculator-implementation:calculate (log-id workload)
  (declare (ignore log-id))
  (let ((operation (tutorial:work-op workload))
	(num1 (tutorial:work-num1 workload))
	(num2 (tutorial:work-num2 workload)))
    (handler-case (cond ((eql operation tutorial:operation.add)
			 (+ num1 num2))
			((eql operation tutorial:operation.subtract)
			 (- num1 num2))
			((eql operation tutorial:operation.multiply)
			 (* num1 num2))
			((eql operation tutorial:operation.divide)
			 (/ num1 num2)))
      (error ()
	(error 'tutorial:invalidoperation
	       :what-op operation
	       :why "Lisp signals Thrift condition!")))))

(defun tutorial.calculator-implementation:ping ()
  (format t "Ping was called~%"))

(defun tutorial.calculator-implementation:zip ()
  (format t "ZIP was called~%"))
```

Note, that we implement in `tutorial-implementation` package, but
function name symbols are taken from
`tutorial.calculator-implementation` package. This is necessary for
scenarios, when we have multiple services defined in one IDL file
which have similar name.

To run server we load the file and call `thrift:serve` function.

```
CL-USER> (load "~/Workspace/sandbox/server.lisp")
WARNING: redefining ORG.APACHE.THRIFT:CLASS-IDENTIFIER in DEFGENERIC
WARNING: redefining ORG.APACHE.THRIFT:FIELD-DEFINITION-IDENTIFIER in DEFGENERIC
WARNING:
   redefining ORG.APACHE.THRIFT:FIELD-DEFINITION-IDENTIFIER-NUMBER in DEFGENERIC
WARNING: redefining ORG.APACHE.THRIFT:FIELD-DEFINITION-OPTIONAL in DEFGENERIC
WARNING: redefining ORG.APACHE.THRIFT:FIELD-DEFINITION-READER in DEFGENERIC
WARNING: redefining ORG.APACHE.THRIFT:UNKNOWN-FIELD in DEFGENERIC
T
CL-USER> (thrift:serve #u"thrift://127.0.0.1:9090" tutorial:calculator)
```

We will test if our server works with C++ client.

```
$ ~/Workspace/thrift/tutorial/cpp/TutorialClient
ping()
1 + 1 = 2
InvalidOperation: Lisp signals Thrift condition!
15 - 10 = 5
Received log: SharedStruct(key=1, value=dummy answer)
```

### Multiplexed protocol and Framed transport

To make use of framed transport and multiplexing protocol programmer
should invoke the client and server with appropriate keywords
`:framed` and `:multiplexing`. Options may be used separate or
together. For instance to start multiplexing protocol:

```
CL-USER> (thrift:serve #u"thrift://127.0.0.1:9090"
                       tutorial:calculator
                       :multiplexed t)

;;; in another REPL
CL-USER> (thrift:with-client
          (prot #u"thrift://127.0.0.1:9090" :multiplexed t)
          (tutorial.calculator:add prot 2 3))
5
```

Second argument to `serve` may be either an atom or a list of services
served by the server. In the latter case (if the second argument is a
list) multiplexing is automatically set unless programmer explicitly
forces it being off with `:multiplexed nil`. It is worth noting, that
server will do its best to find the method even if incompatible
request is passed (for instance non-multiplexed request for method
"add" send to a multiplexing server).

On the other framed transport must be specialized by both server and
client, otherwise communication will most likely fail. Example:

```
CL-USER> (thrift:serve #u"thrift://127.0.0.1:9090"
                       tutorial:calculator
                       :framed t)

;;; in another REPL
CL-USER> (thrift:with-client
          (prot #u"thrift://127.0.0.1:9090" :framed t)
          (tutorial.calculator:add prot 2 3))
5
```
