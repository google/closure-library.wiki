# How to migrate from goog.base

<code>goog.base</code> is not compatible with [ES6/ES5 Strict mode](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions_and_function_scope/Strict_mode).  While the Closure Compiler rewrites <code>goog.base</code> in a way that is strict mode compatible, <code>goog.base</code> can not be used uncompiled in strict code.

## The goog.base Alternative

To provide an alternative to <code>goog.base</code>, a static <code>base</code> method is added to a class constructor by <code>goog.inherits</code>. This method, while similar to <code>goog.base</code>, is used differently from a constructor.  Here is an example, with <code>goog.base</code>:

```js
/** @constructor @extends {MySuperClass} */
function MyClass(a, b) {
  goog.base(this, a, b);
}
goog.inherits(MyClass, MySuperClass);
MyClass.prototype.method = function() {
  goog.base(this, 'method');
};
```

with the class specific <code>base</code> method

```js
/** @constructor @extends {MySuperClass} */
function MyClass(a, b) {
  MyClass.base(this, 'constructor', a, b);
}
goog.inherits(MyClass, MySuperClass);
MyClass.prototype.method = function() {
  MyClass.base(this, 'method');
};
```

## Prevent regressions

You can also enable the <code>useOfGoogBase</code> (<code>USE\_OF\_GOOG\_BASE</code> from the Java API) diagnostic group in your Closure Compiler options to avoid regressions. To emit an error when <code>goog.base</code> is used add <code>--jscomp\_error=useOfGoogBase</code> to the compiler flags or equivalent.

## Known Issues

### Mocking classes

There is one major difference between <strong>goog.base</strong> and the <strong>base</strong> method added to the constructor.  <strong>goog.base</strong>  performed a dynamic lookup of the associated prototype chain while the <strong>base</strong> method uses a static reference to a known name (the class name).   Certain mocking
patterns rely on overwriting the class with a subtype of the class create with <strong>goog.inherits</strong>:

```js
var MyMock = function() {};
goog.inherits(MyMock, MockedClass);
MockedClass = MyMock;
```

This will create an infinite loop when a method using the <strong>base</strong> method in the original class calls the <strong>MyMock.base</strong> (renamed <strong>MockedClass.base</strong>) which result in a call to itself.   The work-around is to (1) avoid using the <strong>base</strong> method in mocks and (2) to preserve the original <strong>base</strong> method.

```js
var mockedClassBase = MockedClass.base;
var MyMock = function() {};
goog.inherits(MyMock, MockedClass);
MockedClass = MyMock;
MockedClass.base = mockedClassBase;
```
