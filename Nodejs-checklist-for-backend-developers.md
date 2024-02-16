# Node.js Core Modules Overview

## Crypto
The `Crypto` module provides cryptographic functionality, including wrappers for OpenSSL's hash, HMAC, cipher, decipher, sign, and verify functions.

## Debugger
The Node.js debugger client offers simple stepping and inspection capabilities. To use it, start Node.js with the inspect argument followed by the path to the script to debug.

## Events
Much of the Node.js core API is built around an idiomatic asynchronous event-driven architecture. Objects (emitters) emit named events that cause function objects (listeners) to be called. For instance, a `net.Server` object emits an event each time a peer connects to it; a `fs.ReadStream` emits an event when the file is opened; a stream emits an event whenever data is available to be read. All objects that emit events are instances of the `EventEmitter` class.

When the `EventEmitter` object emits an event, all attached functions to that specific event are called synchronously. Any values returned by the called listeners are ignored and discarded.

## File System
The `File system` module enables interaction with the file system in a way modeled on standard POSIX functions.

## Errors
Applications running in Node.js will generally experience four categories of errors:
- Standard JavaScript errors such as `<EvalError>`, `<SyntaxError>`, `<RangeError>`, `<ReferenceError>`, `<TypeError>`, and `<URIError>`.
- System errors triggered by underlying operating system constraints.
- User-specified errors triggered by application code.
- `AssertionErrors` are a special class of error that can be triggered when Node.js detects an exceptional logic violation. These are typically raised by the `node:assert` module.

## HTTP/HTTPS
The `HTTPS` module implements the HTTP protocol over TLS/SSL. According to [RFC7540](https://tools.ietf.org/html/rfc7540), HTTP/2 enables a more efficient use of network resources and a reduced perception of latency.

### HTTP/2
The `http2` module provides an implementation of the HTTP/2 protocol.

## Internationalization
Node.js has features that make it easier to write internationalized programs.

## OS
The `Os` module provides operating system-related utility methods and properties.

## Path
The `Path` module offers utilities for working with file and directory paths.

## Cluster
Clusters of Node.js processes can be used to run multiple instances that distribute workloads among application threads. When process isolation is not needed, use the `worker_threads` module instead, which allows running multiple application threads within a single Node.js instance. The `cluster` module allows easy creation of child processes that all share server ports.

## Stream
A stream is an abstract interface for working with streaming data in Node.js. There are many stream objects provided by Node.js. For instance, a request to an HTTP server and `process.stdout` are both stream instances. Streams can be readable, writable, or both. All streams are instances of `EventEmitter`.

## Timers
The `timer` module exposes a global API for scheduling functions to be called at some future period of time. Because the timer functions are globals, there is no need to call `require('node:timers')` to use the API. The timer functions within Node.js implement a similar API as the timers API provided by web browsers but use a different internal implementation that is built around the Node.js Event Loop.

## URL
The `url` module provides utilities for URL resolution and parsing.

## Querystring
The `Querystring` module provides utilities for parsing and formatting URL query strings.

## Test Runner
The `test` module facilitates the creation of JavaScript tests. This module is only available under the `node:` scheme. To access it, use:
```javascript
const test = require('node:test');
```
# Readline

The `readline` module provides an interface for reading data from a Readable stream (such as `process.stdin`) one line at a time.

# Utilities

The `util` module supports the needs of Node.js internal APIs. Many of the utilities are useful for application and module developers as well. For example:
```javascript
const jwtVerify = promisify(jwt.verify);
```
# Worker Threads

The `worker_threads` module enables the use of threads that execute JavaScript in parallel. To access it:

# Zlib

The `node:zlib` module provides compression functionality implemented using Gzip, Deflate/Inflate, and Brotli.

# Process

The `process` object provides information about, and control over, the current Node.js process.

# CommonJS Module

CommonJS modules are the original way to package JavaScript code for Node.js. Node.js also supports the ECMAScript modules standard used by browsers and other JavaScript runtimes.

# Modules: ECMAScript Modules

ECMAScript modules are the official standard format to package JavaScript code for reuse. Modules are defined using a variety of import and export statements.
