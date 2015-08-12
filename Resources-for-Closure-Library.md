#Resources for Closure Library

##Documentation

Documentation of the library exists on this wiki, on the [http://code.google.com/closure/library code.google.com site], in the [http://docs.closure-library.googlecode.com/git/index.html generated documentation].

But the most important documentation is *in the source*.  The code is documented with [http://code.google.com/closure/compiler/docs/js-for-compiler.html JSDoc comments] -- each method, function, and class has its parameters documented _with types_, and the compiler enforces these types.

The book, [http://my.safaribooksonline.com/9781449381882 Closure: The Definitive Guide], is now available.

Larry Hosken wrote a [http://lahosken.san-francisco.ca.us/frivolity/prog/closure_ffdemo/ Closure Library tutorial].

Closure Cheet Sheet: http://www.closurecheatsheet.com/

Closure Please http://closureplease.com/

##Tools

Closure Library is closely tied to [http://code.google.com/closure/compiler Closure Compiler], which, in addition to "minifying javascript", provides type checking, dead code removal, and more.

[http://plovr.com/ plovr] is a Java build tool that dynamically recompiles !JavaScript and Closure Template code.

[https://github.com/dturnbull/closure-script github.com/dturnbull/closure-script] is a Ruby build tool that dynamically recompiles !JavaScript and Closure Template code.  Also available as a JRuby jar.

[http://code.google.com/p/protobuf-plugin-closure/ protobuf-plugin-closure] is a set of protoc compiler plugins adding support for closure-library goog.proto2.

[http://code.google.com/p/closure-library-css-util/ closure-library-css-util] is a CSS minification tool compatible with goog.setCssNameMapping(..., 'BY_WHOLE').

##BrowserChannel Servers

[https://github.com/dturnbull/browserchannel github.com/dturnbull/browserchannel] is a complete Ruby implementation.

[http://code.google.com/p/libevent-browserchannel-server/ libevent-browserchannel-server] is a C++ server implementation.

##Non-!BrowserChannel Comet

[http://ludios.org/minerva/ Minerva] is a work in progress Comet server and client; the server uses Python+Twisted.  It features the same robustness as !BrowserChannel.

##Discussion Group

There is a [discussion list](https://groups.google.com/group/closure-library-discuss) where library authors and users can help answer questions.