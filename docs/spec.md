## 0 Preface

## 1 Introduction

Warble is a modern, expressive programming language designed to combine performance, simplicity, and elegance. Drawing inspiration from a diverse set of languages—including C++, Rust, and JavaScript—Warble prioritizes intuitive syntax, powerful type inference, and efficient, predictable performance. It seeks to offer programmers a language that is both easy to learn and capable of scaling to complex, high-performance applications.

At its core, Warble emphasizes clear semantics, strong type safety, and thoughtful defaults, enabling developers to write concise, readable, and maintainable code without compromising speed or flexibility. Built around innovative features like flexible unions, powerful structured literals, and seamless compile-time optimizations, Warble aims to streamline software development across a wide variety of domains—from systems programming to web development and beyond.

In this specification, you'll find comprehensive explanations and practical examples designed to clearly communicate the design decisions, syntax, and semantics that define Warble. Whether you're new to Warble or an experienced programmer seeking deep insight into its mechanics, this document will serve as your definitive guide.

### 1.1 Five-Minute Tour

Welcome to Warble! This quick tour provides an overview of Warble's essential features and syntax, giving you a feel for what it's like to code with the language.

**Hello World**

Every introduction begins with "Hello, World!":

```warble
print("Hello, World!");
```

Warble keeps it simple, readable, and intuitive.

---

**Declarations and Type Inference**

Warble automatically infers types based on context:

```warble
let number = 42;                       // type inferred from initializer
let mut message = "Warble is cool";        // explicitly mutable
message = "Still cool!";
```

---

**Structured Data with Literals**

Warble provides clear and concise structured literals:

```warble
let array = [1, 2, 3, 4];
let tuple = (1, "two", true);
let object = { name = "Aura", age = 2 };

print(object.name); // prints "Aura"
```

---

**Functions and Captures**

Warble's functions are intuitive and powerful:

```warble
let multiplier = ((factor)) {
  return [factor]((x)) { return x * factor; };
};

let double = multiplier(2);

print(double(10)); // prints 20
```

Functions can implicitly capture context:

```warble
let factor = 5;
let multiplyByFactor = ((x)) { return x * factor; };

print(multiplyByFactor(3)); // prints 15
```

---

**Function Calls & Pipeline**

Warble's function calls are built on the pipeline operator `->`, which invokes its right-hand side with its left-hand side:

```warble
"Hello, World!" -> print;
```

Most literals can be placed directly adjacent to a callable value as shorthand:

```warble
print("Hello, World!");                 // tuple shorthand
process{ x = 10, y = 20 };              // object shorthand
vector<i32>;                            // enum shorthand
```

Both call forms always pass one whole argument, and the function's parameter declaration decides whether to destructure it:

```warble
let func = ((a, b)) { return a + b; };
func(1, 2);        // passes the tuple (1, 2)
(1, 2) -> func;    // exactly equivalent
```

---

**Pattern Matching**

Warble supports expressive and readable conditional matching:

```warble
let value = something;

when (value)
is (a) { print("Operation successful!"); }
is (b) { print("Operation failed."); }
else { print("Unknown result."); }
```

---

**Unions and Optional Values**

Easily handle optional or uncertain data:

```warble
import {i32} from "core" in compiler;

mut optionalValue: !null | i32 = 42; // Create a union with a `null` absence state

optionalValue = null;   // now represents no value
optionalValue = i32(7); // set to i32

when (optionalValue)
from (i32) { print("Got an i32: {this}"); }
is (null) { print("No value available."); }
```

---

**Efficient Looping and Ranges**

Clean and intuitive iteration syntax:

```warble
for i in (0..5) { // exclusive range
  print(i); // prints 0, 1, 2, 3, 4
}
```

---

**Composition with Object Spreading**

Warble prefers composition over inheritance:

```warble
let position = { x = 10, y = 20 };
let velocity = { dx = 1, dy = -1 };

let entity = {
  ...position,
  ...velocity,
  name = "Player",
};

print(entity.name); // prints "Player"
print(entity.x);    // prints 10
```

---

**Next Steps**

That's just the beginning! Warble offers many more advanced features and constructs designed to make programming delightful, productive, and performant. Dive deeper into this specification to learn all the details about Warble's design and capabilities.

### 1.2 Philosophy & Goals

Warble was designed with a clear set of guiding principles and objectives, emphasizing simplicity, performance, and clarity above all. These core ideas shape every feature, syntax choice, and design decision, making Warble distinctive yet intuitive. The key principles and goals include:

#### 1. **Simplicity and Clarity**

Warble prioritizes simple, readable, and maintainable code. Language features are designed to be intuitive, familiar, and predictable. Complexity is minimized whenever possible, and thoughtful defaults reduce unnecessary boilerplate.

#### 2. **High Performance**

Warble is built to compete directly with languages renowned for their speed and efficiency, such as C, C++, and Rust. Performance-critical features—like smart compile-time optimizations, efficient memory management, and predictable runtime behavior—are fundamental.

#### 3. **Strong, Static Typing with Type Inference**

Warble ensures type safety at compile time, catching errors early. Powerful type inference capabilities help maintain code brevity and readability, without sacrificing reliability or safety.

#### 4. **Expressive, Declarative Syntax**

The language adopts an expressive syntax that clearly conveys developer intent. Complex ideas and operations can be expressed succinctly and elegantly, resulting in code that reads naturally and reduces cognitive load.

#### 5. **Composition over Inheritance**

Warble intentionally avoids classical inheritance in favor of composition, encouraging flexible, reusable, and maintainable software designs. The ability to easily compose objects using spreading and structured literals promotes clean, modular codebases.

#### 6. **Efficient and Flexible Unions**

Unions (tagged unions) are fundamental to Warble's approach to handling complex data and control flow. The language leverages unions and intuitive conditional-matching syntax to make complex logic more straightforward and safe, enhancing code readability and reducing errors.

#### 7. **Predictable and Transparent Optimizations**

Warble aims to provide transparent, understandable optimizations. Developers can easily predict and understand how their code will perform, with minimal surprises or hidden behaviors from the compiler.

#### 8. **Intuitive Compile-Time Programming**

Metaprogramming and compile-time capabilities are seamlessly integrated into the language. Warble provides robust support for generating code and performing computations during compilation, making it easy to write concise, high-performance programs without excessive boilerplate.

#### 9. **Pragmatic Safety**

Warble promotes safety through pragmatic defaults and strong type checks, but does so without imposing overly restrictive rules or hindering expressiveness. The language aims to make it easy for developers to write correct code, while still offering the flexibility required by advanced users.

#### 10. **Thoughtful and Familiar Ergonomics**

Drawing inspiration from widely-used languages like JavaScript, Rust, and C++, Warble aims to be familiar and comfortable to developers. Features and syntax are selected carefully, often borrowing the best and most intuitive elements from existing programming paradigms.

By adhering to these principles, Warble strives to be a language that is both powerful and approachable, equally suitable for new learners and seasoned professionals seeking robust and efficient tools for modern software development.

## 2 Lexical Structure

Warble's lexical structure defines how source code is broken down into meaningful sequences of characters, known as tokens. These tokens form the basic building blocks of Warble programs.

### 2.1 Character Set & Encoding

Warble source files are Unicode text files encoded in UTF-8. This enables comprehensive support for internationalization, allowing identifiers and string literals to utilize a wide range of Unicode characters. Character literals are specifically stored as 32-bit UTF-32 code points to facilitate direct and efficient manipulation.

### 2.2 Tokens

Tokens are the smallest meaningful units in Warble source code. The Warble compiler breaks input text into a sequence of tokens that it processes according to the language grammar.

Warble tokens include:

* Identifiers (names for variables, functions, and other entities)
* Keywords (reserved words with special meaning)
* Literals (explicit values written directly in the source code)
* Operators and punctuation symbols

#### 2.2.1 Identifiers

Identifiers are used to name variables, functions, properties, and other entities in Warble.

Identifier spelling follows the Unicode identifier stability rules (UAX #31):

* The first code point must have the Unicode property `XID_Start`. Additionally, `_` is permitted as a special-case starter.
* Each subsequent code point must have the Unicode property `XID_Continue` (and `_` is permitted as well).

In particular, ASCII letters (`A-Z`, `a-z`) satisfy `XID_Start`, and ASCII digits (`0-9`) satisfy `XID_Continue`.

Examples of valid identifiers:

```warble
count
_myVariable
Player1
日本語
```

Identifiers are case-sensitive: `Count`, `count`, and `COUNT` are distinct identifiers.

#### 2.2.2 Keywords

Warble reserves a small set of keywords that have special meanings within the language. These keywords cannot be used as identifiers. Examples include:

```
let, mut, const, private, protected, public, do, tick, null, undefined, maximum, minimum, readonly, true, false, return, yield, panic, assert, await, async, pass, fail, try, if, when, else, is, from, has, as, default, deferred, delegate, this, that
```

A full list of reserved keywords is available in Appendix 18.3.

#### 2.2.3 Literals (overview—full details in §4)

Literals represent fixed values directly embedded in Warble source code. They form the simplest expressions in the language, clearly communicating explicit values. Warble defines two categories of literals: **primitive literals** and **structured literals**.

* **Primitive Literals**: Represent simple data values directly.

  * Boolean literals: `true`, `false`
  * Character literals: `'a'`, `'\n'`
  * Numeric literals:
    * Integer: `42`, `0x2A`, `0b101010`
    * Float: `3.14`, `1.0e3`
  * String literals: `"Hello, Warble!"`
  * Marker symbol literals: `undefined`, `null`, `maximum`, `minimum`, `readonly`

* **Structured Literals**: Represent complex data structures.

  * Arrays: `[1, 2, 3]`
  * Enums: `<Red, Green, Blue>`
  * Tuples: `(1, "Warble", true)`
  * Objects: `{ x = 1, y = 2 }`
  * Interpolated strings (tuples): `"Value: {x}"`
  * Multiline strings: `"""..."""`
  * Functions: `[capture](parameter) { statements }` or `parameter => expression`
  * Ranges: `0..10`

Complete details on each literal type, including their syntax and semantics, can be found in **§4 Types**.

### 2.3 Comments & Whitespace

Warble treats whitespace characters (spaces, tabs, and newlines) as token separators. Aside from this role, whitespace is ignored by the compiler, allowing programmers flexibility in formatting and indenting code to enhance readability.

**Comments** allow adding explanatory notes and documentation directly in Warble source code. They are ignored by the compiler and have no effect on program execution. Warble supports two styles of comments:

* **Single-line comments** start with `//` and continue until the end of the line:

  ```warble
  // This is a single-line comment
  let x = 42; // This comment follows a statement
  ```

* **Multi-line comments** are enclosed between `/*` and `*/`. They can span multiple lines and may include other comment markers without special interpretation:

  ```warble
  /*
    This is a multi-line comment.
    It can span multiple lines.
  */
  let y = 10;
  ```

Whitespace and comments do not affect the logic or execution of the program. They are purely for developer clarity and code organization.

### 2.4 Statement Terminators (Semicolons)

Warble uses **explicit semicolons** to mark the end of most statements, but the rule is purposely simple:

| construct                                                                                                             | last syntactic token     | semicolon required?                   | rationale                                                                                                                 |
| --------------------------------------------------------------------------------------------------------------------- | ------------------------ | ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **Declaration statements** (`let`, `import`, `register`, etc.)                                                        | *initializer/expression* | **yes**                               | Needed to separate consecutive declarations and to disambiguate from an expression that might follow.                     |
| **Scope-level expression statements** (assignment, function literal, object literal, call, etc.)                      | *expression*             | **yes**                               | The parser cannot know whether another operator or statement will follow; the semicolon closes the expression.            |
| **Compound control-flow statements whose body ends with `}`**<br>(`if…`, `try…`, `for…`, `while…`, bare `repeat`, `do { } …`) | `}`                      | *optional* (allowed but not required) | The closing brace is an unambiguous terminator; adding a semicolon is accepted for stylistic consistency.                 |
| **`repeat { … } while (condition)` loop**                                                                             | `)`                      | *optional*                            | The closing parenthesis after the condition is the unambiguous terminator; a trailing semicolon is legal but unnecessary. |
| **Empty statement**                                                                                                   | **`;`**                  | —                                     | A lone semicolon is always legal and is occasionally useful as a no-op placeholder (e.g., after a label).                 |

> **Summary rule** – *A semicolon is mandatory after any statement whose final token **could** begin another statement or expression; it is optional when the grammar already supplies an unambiguous closing token (`}` or the final `)` of `repeat … while`).* This covers every case without relying on newline heuristics.

#### Examples

```warble
// 1. Declarations & expressions – semicolon required
let count = 0;
count += 1;
let fn = (()) { return count; };      // function literal is an expression ⇒ needs ;
let fn2((x)) { return x * 2; };       // callable literal shorthand form ⇒ still needs ;

import fs from "filesystem" in compiler;
register pkg from "../pkg";

// 2. Compound statements – semicolon *optional*
if (cond) {
  do {                                // 'do' block terminates on closing brace
    print("inside");
  }
}; // stylistically tolerated, but unnecessary

repeat { work(); } while (needMore()) // final parenthesis already closes the loop
```

## 3 Fundamentals

### 3.1 Declarations

Declarations introduce new bindings into a scope.

Warble supports a small set of **modifier keywords** that may appear before a declaration name:

* `mut`, `const`
* `private`, `protected`, `public`

The keyword `let` is **not** a modifier keyword. It is a statement keyword that begins a declaration statement.

Warble classifies declarations into four **declaration modes** depending on context: statement mode, parameter mode, property mode, and capture mode. These modes share a common core syntax but have slightly different rules.

**Visibility**

Warble has four visibility categories: **default visibility**, `private`, `protected`, and `public`. Default visibility is the absence of an explicit visibility modifier, not a keyword or a synonym for an explicitly private declaration.

The meaning of a visibility category depends on whether the declaration is a property of an object or a module-level binding:

| Visibility | Object property | Top-level module binding |
|---|---|---|
| Default (unmarked) | Accessible to ordinary lookups within its defining module; behaves as private to lookups from other modules. | Accessible within the module; not exported. |
| `private` | Accessible from within its defining object, not from unrelated code in the same module or from a transparently composing object. | Accessible within the module; not exported. |
| `protected` | Accessible from within its defining object and through an internal lookup across transparent composition. Not public to ordinary external object lookups. | Accessible within the package, including other modules in the same package; not exported outside the package. |
| `public` | Accessible wherever the object and property are otherwise reachable. | Accessible to authorized importers, including those in other packages. |

Object property visibility is described in detail in §4.1.9. Module export visibility is described in §10.3.2.

For a default-visibility property, the relevant module is the module in which that property is defined, not the module that happens to hold an instance of the object. Compilation of a specialization in a different module does not by itself relocate the declaration's visibility boundary.

Only the explicit visibility modifiers set their corresponding visibility flags (`Private`, `Protected`, `Public`). With none of these flags set, the compiler applies the default visibility rules.

Visibility is independent of mutability, initialization, lexical scope, and package permissions. An accessible declaration must still be in scope or reachable through an appropriate lookup, and access to its value must still satisfy initialization and lifetime rules. Local declarations do not become visible outside their lexical scope merely because they use a visibility modifier.

#### 3.1.1 Statement Declaration Mode

Statement declarations appear at scope level (modules, function bodies, and `do {}` blocks).

To disambiguate a declaration from an expression, a statement declaration must begin with either:

* the keyword `let`, or
* at least one modifier keyword.

If `let` is present, it must be **first**, before any modifiers.

Legal:

```warble
let const i = 42;
const i = 42;
mut i = 42;
let public mut i = 42;
```

Illegal:

```warble
const let i = 42;
```

Conflicting modifiers are a compile-time error (or may be diagnosed as a warning):

```warble
mut const i = 42;
private public i = 42;
```

All bindings are immutable by default. Use `mut` to explicitly declare mutability.

##### Destructuring

Statement declaration mode permits destructuring. There are four destructuring forms:

* **Array destructuring**: `[...]`
* **Tuple destructuring**: `(...)`
* **Enum destructuring**: `<...>`
* **Object destructuring**: `{...}`

Indexed destructuring (arrays/tuples/enums) is positional:

```warble
let [a, b, c] = [1, 2, 3];
let (a, b, c) = (1, true, 'c');
let <a, b> = <A, B>;
```

You may use a rest element to pack the remaining values into a new container of the same kind:

```warble
let [a, ...arr] = [1, 2, 3]; // arr is [2, 3]
```

Nested destructuring is permitted:

```warble
let (a, (b, c)) = (1, (true, 'c'));
```

Indexed destructuring does not allow skipping positions; use `_` when you don't care about a value. You are not required to destructure every value.

Object destructuring is name-based (order-independent):

```warble
let { c, a, b } = { a = 1, b = true, c = 'c' };
```

Object destructuring supports aliasing (and nested destructuring) using `as`:

```warble
let { a as x, b as y, c as z } = { a = 1, b = true, c = 'c' };
let { a, b as { x, y }, c } = { a = 1, b = { x = true, y = "Hello" }, c = 'c' };
```

**Example:**

```warble
// Scope-level declarations require `let` or at least one modifier keyword
let pi = 3.14159;            // immutable by default
let mut count = 0;           // explicitly mutable
count += 10;                 // mutation allowed

// Object literal illustrating both declaration modes
let obj = {
  value,                     // shorthand, object-mode
  "greeting" = "hi",         // literal key, object-mode
  let temp,                  // normal-mode, defaults to undefined
  let [x, y] = [X, Y],       // normal-mode destructuring
};
```

This distinction ensures clear and intuitive syntax, simplifies parsing, and maintains flexibility in declarations.

##### Callable Literal Initializer Shorthand

When a declaration has no constructor annotation and the initializer is a **callable literal**, the `=` operator may be omitted. The callable literal is placed directly after the name and any modifiers:

```warble
let double(x) => x * 2;                        // equivalent to: let double = (x) => x * 2;
let add((a, b)) { return a + b; };             // equivalent to: let add = ((a, b)) { return a + b; };
let greet[name]((msg)) { print(name, msg); };  // equivalent to: let greet = [name]((msg)) { print(name, msg); };
```

This shorthand applies to any callable literal kind—tuples `()`, arrays `[]`, enums `<>`, strings, characters, and numerics—but it is most naturally used with function literals.

The declaration still requires a trailing semicolon, just like any other declaration statement (see §2.4).

This shorthand is **not** available when a constructor annotation is present. The annotation syntax requires an explicit `=`:

```warble
let add: MyFunc = ((a, b)) { return a + b; };  // annotation requires explicit `=`
```

#### 3.1.2 Parameter Declaration Mode

A parameter declaration is the single declaration delimited by `()` in a full function literal, or written without outer delimiters before `=>` in an arrow function literal. It does not require a leading `let` or a modifier keyword.

The parameter can be a plain declaration or an explicit destructuring pattern. Parameter bindings are lexical declarations within the function's context, not properties of an object namespace. Their names are established in declaration order and earlier bindings may be used by later declarations' default initializers. A pattern may include a rest declaration that gathers the remaining elements or properties into a value of the same structured kind. A function always receives one whole argument (§4.1.11, §6.2).

#### 3.1.3 Property Declaration Mode

Property declarations appear inside object literals. Because the compiler already expects declarations there, properties do not require a leading `let` or a modifier keyword.

Property declaration mode forbids destructuring. Using `let` inside an object literal switches that declaration into statement declaration mode (and enables destructuring), but the resulting bindings are still properties of the object.

Properties introduce names into the object's namespace, not into the surrounding lexical scope. A bare identifier on the right-hand side is resolved using normal lexical lookup; a property of the object under construction is accessed explicitly through `this`. Consequently, `{ value }` is exactly shorthand for `{ value = value }`, without any exception to early name binding (§3.1.7, §4.1.9).

Property declarations support shorthand, plus shorthand-prefix operators:

* `@`, `&`, `*`, `:`, `$`, `...`

#### 3.1.4 Capture Declaration Mode

Capture lists are a comma-separated list of declarations for properties of a compiler-defined capture environment. Like object properties, their names do not enter the surrounding lexical scope. Unlike object literals, the capture environment does not introduce a `this` topic and cannot be accessed while its captures are initialized. Each capture initializer is evaluated in the surrounding context, without access to the other captures being constructed. Captured bindings become accessible through the function's invisible context reference when the function is invoked, as a fallback to the function's own lexical declarations (§4.1.11).

#### 3.1.5 Constructor Annotations

A declaration may include a **constructor annotation** using the colon syntax:

```warble
let name: Ctor = value;
```

The annotation expression (`Ctor`) is evaluated at compile time to produce a callable. At runtime the compiler initializes `name` by invoking that callable via the **pipeline operator**:

```warble
value -> Ctor
```

If a declaration has **no** annotation, this pipeline step is simply absent. The initializer value becomes the declaration's value directly:

```warble
import {any} from "traits" in compiler;

let n = 42;         // direct initialization
let i: i32 = 42;    // equivalent to: let i = 42 -> i32;
let a: any = 42;    // equivalent to: let a = 42 -> any;
```

This is the formal definition. The compiler does **not** wrap the initializer in a container to call it via the shorthand form, as that would subtly change the meaning. Concretely:

```warble
const p: Point = { x = 1, y = 2 };
// Initialized as: { x = 1, y = 2 } -> Point
// NOT as:         Point({ x = 1, y = 2 })
```

The same overload-resolution rules (§6.4) apply to both the pipeline form and the equivalent shorthand `Point{ x = 1, y = 2 }`. The spelling `Point({ x = 1, y = 2 })` is different: its argument is a tuple containing the object. The compiler does not unpack that tuple automatically. A constructor may declare an object destructuring pattern to bind `x` and `y` from the object argument.

##### The Annotation Is an Expression, Not a Type

Warble has no `class` or `struct` keywords. There are no nominal types, no compiler-recognized constructor forms, and no dedicated syntax for defining a type. The annotation is simply an **arbitrary compile-time expression** that evaluates to a callable. Any function can fill this role:

```warble
let x: i32 = 42;              // i32 is a built-in callable that produces an integer
let p: Point = { x=1, y=2 };  // Point is a user-defined factory function
let v: vector<i32> = [];      // vector<i32> is a partially-applied function call
```

This also includes conjunction/disjunction/negation expressions built from trait symbols (§4.2.3). Those expressions are compile-time callables too: when used as annotations, they are invoked via the pipeline operator and perform presence checks as part of producing their annotated result values.

This declaration-time colon syntax is distinct from the mutable-borrow operator `:` described in §5.2.3. In a declaration, `name: Ctor = value` is parsed as an annotation because the grammar is already in declaration mode. In expression position, prefix `:name` and member access `obj:name` produce mutable borrows instead.

Functions used this way are conventionally called **constructors**, but this is purely a naming convention. They are not special to the compiler in any way—they are just factory functions that accept some input and return an initialized value. See §8.5 for the constructor pattern in detail.

#### 3.1.6 Mutability Tiers

Warble declarations have three mutability tiers. The distinction matters both for direct writes and for whether mutable borrows may pass through a binding.

##### `const` — strong immutability

A `const` binding cannot be reassigned, and it forms a **transitive immutability wall**. No mutable borrow may be produced of the binding itself or of anything reached through it. In other words, once an access path passes through a `const` binding, `*` and `:` are both rejected on that path.

```warble
const obj = { mut value = 1 };
obj:value += 1;   // error — cannot form a mutable borrow through `obj`
```

##### `mut` — explicit mutability

A `mut` binding may be reassigned, and mutable borrows to it are permitted. Mutating operators such as `=`, `+=`, and `-=` are legal when they target a `mut` binding (or a `mut` property reached through a permitted mutable borrow path).

##### Default (neither `const` nor `mut`) — weak immutability

A default binding cannot itself be reassigned and cannot be the direct target of mutating operators. However, unlike `const`, it does **not** block mutable borrows from passing through it to reach mutable interior state.

```warble
let obj = { mut value = 1 };
obj:value += 1;   // legal — `obj` permits the mutable borrow to pass through
obj = other;      // error — the binding `obj` itself is not `mut`
```

##### Access-rule summary

The mutability checks are applied by operation kind:

* `:` and mutable-borrow formation (`*`) check the access path they cross. `const` rejects them; default and `mut` allow them to continue.
* Mutating operators (`=`, `+=`, etc.) check the final target. The target must be `mut`.

This is why `const` behaves as a deep wall while the default tier behaves as permeable-but-not-writable: you may traverse through it to reach deeper mutable state, but you may not directly overwrite the default binding itself.

#### 3.1.7 Early Name Binding and Shadowing

Declarations establish their names as soon as the name is parsed, before processing the declaration's annotation, initializer, or other expressions associated with the declaration. Name visibility and value initialization are separate concerns. A name is established in the namespace or lexical scope to which its declaration belongs; this does not make an object property a lexical binding.

Warble does not hoist declarations. A lexical declaration cannot normally be found by lexical lookup before its name has been introduced. Once introduced, its name is already visible within the remainder of its own declaration. Object and capture declarations instead establish names in their respective object namespaces, as described below.

This allows functions to refer to themselves by their ordinary declaration name:

```warble
let factorial = ((n)) {
  if (n == 0) {
    return 1;
  }
  return n * factorial(n - 1);
};

let result = factorial(5);
```

The function body can resolve `factorial` to the function currently being declared. Creating the function is not the same as executing its body, so the recursive call does not, by itself, require reading an uninitialized runtime value.

Early name binding also permits metadata expressions associated with a declaration to refer to the declaration's symbol before its value is initialized. For example, an expression that obtains the symbol of the declaration using `$` can identify the declaration for documentation without reading the value represented by that symbol.

The compiler must distinguish:

* **An established name**: a lookup target that exists in the symbol table.
* **An initialized value**: a value whose initialization has been validated and whose runtime use is permitted at the point of access.

The parser can refer to a declaration's name symbol even before the value it denotes is resolved. Validation resolves such references to the appropriate value symbols and rejects circular initialization or other attempts to use a value before it can be initialized. A value that has not yet been resolved is not the same as a declaration explicitly initialized to `undefined`.

##### Shadowing

A new declaration may use a name that was already declared, either in the same scope or in an enclosing scope:

```warble
let value = 42;
let value = "hello";
let value = true;
print(value); // Refers to the most recent declaration.
```

Because the new name is established immediately, the following is a circular initialization rather than an increment of the earlier value:

```warble
let i = 1;
let i = i + 1; // Error: the initializer refers to the new i.
```

Lookup must not treat the still-incomplete declaration as absent and silently continue to the earlier binding. This also means that the second declaration does not become valid merely because a preceding declaration has a compatible type.

To use the previous value, give the intermediate value or its reference a distinct name:

```warble
let i = 1;
let previous = &i;
let i = previous + 1;
```

Another option is to give the transformations different names or compose them through the pipeline operator `->`.

Overload resolution remains based on shadowing: when a callable has several compatible definitions, lookup follows the applicable reverse-order overload rules (§6.4). An unresolved initializer is not itself grounds for treating the newly declared name as an incompatible overload and bypassing initialization checks.

##### Property, Capture, and Parameter Names

Early name binding does not create ambiguity in shorthand properties or captures because those declarations introduce names into object namespaces, not into the surrounding lexical scope. The shorthand uses precisely the same name-resolution rules as its expanded form:

```warble
let value = 42;
let obj = { value };            // Equivalent to { value = value }
let explicit = { value = value };
let fn = [value](()) { return value; }; // Equivalent to [value = value](()) { ... }
```

In an object's initializer, `value` is an ordinary lexical lookup, whereas `this.value` is a lookup in the object under construction. The name of a new property can be established before its initializer without causing the ordinary lexical lookup to resolve to the new property. Reading the property's own uninitialized value through `this.value`, however, is not permitted.

Capture declarations belong to the invisible capture environment. While constructing that environment, its properties are unavailable to capture initializers. Each initializer uses the surrounding context, even when a previous capture has the same name. Inside the invoked function, the compiler makes captured names accessible through the hidden context reference.

Parameter declarations are different: their bindings enter the function's lexical scope. An earlier parameter binding can therefore be used by a later binding's default initializer (§6.2). The ordinary early-binding and initialization rules continue to apply to these lexical names.

The same distinction applies to full declarations and their shorthand forms; no delayed-name modifier or special shorthand lookup rule is required.

**Note on Lifetimes:** Shadowed bindings with non-overlapping lifetimes can reuse storage when the compiler proves that it is safe to do so. The presence of an earlier name does not imply that its storage remains usable.

### 3.2 Scopes & Name Lookup

Scopes in Warble define the visibility and lifetime of declared identifiers, helping organize code into manageable contexts. Warble scopes are created by:

* **Modules** (the top-level scope of a file)
* **Functions**
* **Loops** (`for`, `while`, `repeat-while`)
* **Conditionals** (`if`, `else`)
* Explicit **`do`** blocks

Unlike many curly-brace languages, Warble **does not** interpret standalone curly braces (`{ ... }`) as scope blocks. Instead, Warble uses the explicit `do` keyword to introduce scope blocks, eliminating ambiguity with object literals:

```warble
let x = 10;

do {
  let x = 20; // shadows outer `x` within this block
  print(x);     // prints 20
}

print(x);       // prints 10
```

**Name lookup** in Warble follows a straightforward rule: when you reference an identifier, Warble searches the declarations visible at that point in the current lexical scope, then moves outward through parent scopes. Within a scope, lookup proceeds in reverse declaration order. The newly introduced name of a lexical declaration is already included while processing its initializer (§3.1.7); later declarations are not hoisted into lexical visibility. Access to the values found by lookup is also subject to initialization and visibility rules.

Object namespaces do not participate as scopes in ordinary lexical lookup. Object properties are reached by property lookup, including `this.property` within an object. A function's capture environment is a special compiler-managed namespace whose captured names are made available through its context reference as a fallback when lookup has exhausted the function's own lexical declarations.

At a function boundary, after searching the visible local declarations (including parameter bindings), lookup either searches the explicitly declared capture environment or, when there is no explicit capture list, continues into the surrounding lexical context and implicitly captures any resulting external binding. An explicit capture list, including `[]`, prevents implicit capturing. See §4.1.11 for the detailed lookup rules.

If lookup finds a matching declaration whose value is explicitly `undefined`, the search stops there. The `undefined` declaration still counts as the winning shadowing declaration; it acts as an explicit "not defined here" barrier and prevents lookup from continuing to earlier declarations of the same name.

Shadowing also applies within the same scope:

```warble
let a = 1;
let a = 2; // shadows previous declaration of `a`
print(a);    // prints 2
```

The earlier `a` remains a distinct declaration in the symbol table but is inaccessible through ordinary identifier lookup from this point forward. Its runtime storage may be reused once its lifetime ends. Access to metadata about that declaration does not by itself grant access to its runtime value.

### 3.3 Semicolons vs. Empty Literals

In Warble, the curly brace notation `{}` always represents an **object literal**, never a scope or a block of statements. This contrasts with languages like C or JavaScript, where `{}` can represent an empty scope block.

To clearly differentiate scopes from object literals:

* **Empty object literal**:

  ```warble
  let emptyObject = {}; // empty object literal, must end with a semicolon
  ```

* **Empty scope block**:

  ```warble
  do {
    // This is an empty scope block
  }
  ```

A top-level empty object literal used as a standalone statement requires a terminating semicolon:

```warble
{}; // standalone empty object literal, semicolon required
```

The explicit requirement of the `do` keyword for scopes and semicolons for literals clarifies parsing rules and avoids ambiguity, maintaining Warble's commitment to simplicity and explicitness.

## 4 Types

### 4.1 Literal Types

Literals in Warble represent explicit, directly-written values within the source code. They form the foundational building blocks of expressions and declarations throughout the language, serving as the simplest way to express data clearly and explicitly.

Warble provides a variety of literal types, broadly categorized into primitive and structured literals. Primitive literals, such as boolean, integer, float, character, and string, represent fundamental data values. Structured literals, including arrays, enums, tuples, objects, functions, ranges, and sequences, offer powerful and flexible ways to organize and represent more complex data patterns. Interpolated and multiline string syntax can also produce tuples (§4.1.5).

Each literal type is carefully designed to be both intuitive and expressive, balancing familiarity from other programming languages with Warble's distinctive features and syntactic clarity. The sections that follow explain each literal type in detail, along with their syntax, semantics, and notable characteristics.

#### 4.1.1 Boolean

Boolean literals represent simple truth values and are stored as 8-bit values. Warble includes two keyword literals to represent boolean values: `true` and `false`. These behave exactly as you would expect, with no deviations from conventional boolean logic.

**Examples:**

```warble
let isReady = true;
let hasFailed = false;
```

#### 4.1.2 Marker Symbols (`undefined`, `null`, `maximum`, `minimum`, `readonly`)

Warble has five keyword literals that evaluate to compiler-defined **symbols** rather than normal runtime values:

* `undefined`
* `null`
* `maximum`
* `minimum`
* `readonly`

Unlike `true` and `false`, which are ordinary boolean values, these literals evaluate to symbols and are primarily used as markers.

These are **marker symbols**. Their primary job is to act as flags and state labels for other constructs (especially unions), not to provide meaningful value bits.

For the purposes of conjunction/disjunction/negation expressions (§4.2.3), the marker symbols `null` and `undefined` are also treated as valid function-like operands. This means forms such as `!null`, `null | add`, and `undefined & readable` are parsed in conjunction mode rather than value mode when the surrounding operands otherwise qualify.

This distinction matters because the same raw value bits can represent many different concepts depending on the active symbol/tag. For example, the integer `0` and the marker `null` may both be all-zero in memory, but they are different concepts and are never treated as interchangeable.

##### Union-Tag Semantics

When a marker symbol appears as an arm of a union, comparing the union to that marker is a **tag test**.

For example, testing a union against `null` asks whether the union's active tag indicates the `null` arm is active. It does not inspect (or validate) the union's value payload.

Similarly, transitioning a union into a marker state (for example assigning `null`) only updates the tag. The compiler does not waste time zeroing or rewriting the value slot, because the payload is not meaningful in a marker state.

When a union is in a marker state, the union's value slot is not meaningful and must not be accessed.

##### `null`

The keyword literal `null` evaluates to the compiler-defined marker symbol of kind `Null`.

##### Optional Values

Warble is strongly typed, and normal values are never implicitly nullable. Optionality is expressed with unions.

An "optional" in Warble is not a distinct type; it is just a common union pattern:

* Exactly one passing arm (the value).
* Exactly one failing arm (the absence case), commonly failing `null`.

In this specification, failing arms are written with a leading `!` marker in type notation. For example, an optional `T` is written as `!null | T`.

##### `undefined`

The keyword `undefined` evaluates to a dedicated marker symbol of kind `Undefined`.

This is intentionally simple and extremely useful internally: many fields can default to `undefined` via zero-initialization.

Common uses include:

* A symbol with no name may have its `name` slot set to `undefined`.
* A declaration that defaults its initializer uses `undefined` to mean "not provided / not set / not present".

##### `maximum` and `minimum`

The keyword literals `maximum` and `minimum` evaluate to compiler-defined marker symbols of kinds `Maximum` and `Minimum`, respectively.

##### `readonly`

The keyword `readonly` evaluates to a marker symbol used as an interface-policy contract.

Libraries may accept `readonly` as a flag to request that a dynamic container present an immutable interface. For example, a standard library vector constructed with a `readonly` policy must not permit slot mutation (elements may be initialized and destroyed, but not updated):

```warble
let const ints = vector<i32, readonly>();
```

#### 4.1.3 Character

Character literals represent a single Unicode code point, stored as a 32-bit UTF-32 value. Character literals must use single quotes (`'`) and may only contain one Unicode code point.

Multiple characters are allowed only if they form a valid escape sequence representing a single Unicode code point.

Warble supports the following escape sequences:

* Basic single character escape: `'\X'` (e.g., `'\n'`)
* Hexadecimal escape: `'\xHH'` (exactly 2 hex digits)
* Unicode code point escape: `'\uHHHH'` (exactly 4 hex digits)
* Unicode code point extended escape: `'\u{HHHHHH}'` (1 to 6 hex digits)

**Examples:**

```warble
let newline = '\n';
let heart = '\u2764';
let smiley = '\u{1F600}';
```

Invalid example (multiple code points):

```warble
// let invalidChar = 'ab'; // Error: Multiple code points
```

#### 4.1.4 Numeric (Integer, Float)

##### Integer Literals

Integer literals represent whole numbers. Numeric literals without a decimal point are classified as integers.

Semantically, integer literals behave as arbitrary-precision integers.

Internally, integer literals default to a BigInt-style representation: their value is stored in the module's per-module data buffer as a sequence of 32-bit limbs (`u32`). The integer literal symbol then references the corresponding limb slice.

Warble supports multiple integer forms:

* Binary literals (`0b`): `0b1101`
* Octal literals (`0o`): `0o755`
* Hexadecimal literals (`0x`): `0x1A3F`

Case is irrelevant for both form prefixes and hexadecimal digits.

##### Float Literals

Float literals represent floating-point numbers. Float literals are identified by the presence of a single decimal point (`.`).

Semantically, float literals behave as arbitrary-precision floating-point values.

Internally, float literals default to a BigFloat-style representation. Their significand (mantissa) is stored as a sequence of 32-bit limbs (`u32`) in the module data buffer, followed immediately by the exponent encoded as two additional `u32` limbs.

Floats also support exponential notation (`0.255e3`). Case is irrelevant for the exponent marker (`e`).

Float literals must begin and end with a digit (`0.0` rather than `.0` or `0.`). Similarly, exponential notation must be surrounded by digits (`1.0e2` rather than `.1e2` or `1.e2`).

##### Numeric Literal Separators

All numeric literals (integers and floats) can use underscores (`_`) as separators to improve readability. Underscores have no effect on the actual value and cannot start or end a numeric literal.

**Examples:**

```warble
let largeInteger = 1_000_000;
let binaryLiteral = 0b1010_1101;
let hexLiteral = 0xDE_AD_BE_EF;
let floatValue = 123_456.789_012;
let scientificFloat = 1.23e4;
```

##### Summary of Syntax Rules:

* Floats must begin and end with digits (no `.5` or `5.`; use `0.5` or `5.0`).
* Exponential notation (`e`) must be between digits (e.g., `1.0e2`).
* Numeric separators (`_`) must not lead or trail literals.
* Integers can end in valid hex digits, including alphabetic characters for hexadecimal literals.

#### 4.1.5 String

String literal syntax represents textual data and can embed expressions directly. Plain strings are primitive literals of kind `String`: they store their content as a slice into a per-module data buffer rather than as child symbols, and they cannot be destructured. Quoted syntax that includes interpolation or structural line breaks produces a `Tuple` instead.

##### Syntax and Representation

Single-line string literals use double quotes (`"`) as their delimiters:

```warble
let greeting = "Hello, Warble!";
let message = "Line 1\nLine 2";
```

An ordinary double-quoted string cannot contain an actual source line break in its literal text. Escaped line breaks (such as `\n`) are permitted and are ordinary characters in the resulting `String`.

Triple double quotes (`"""`) delimit multiline string literals:

```warble
let message = """
  Hello
  world
""";
```

Both forms support interpolation and the same escape sequences. Use `\{` and `\}` to include literal curly braces rather than start or end an interpolated expression. Triple quotes are not a raw-string mode.

Plain strings, including the individual text fragments produced by interpolated and multiline literals, are stored as UTF-32 code points in the per-module data side table. Each `String` symbol uses its 64-bit payload as a pair of 32-bit unsigned integers:

* Start index in the data side table.
* Length, measured in 32-bit code points.

An empty literal such as `""` is a valid `String` of length zero.

##### Interpolation

Both quotation forms can contain arbitrary expressions delimited by unescaped curly braces (`{ expression }`). Interpolation is syntactic sugar for a tuple literal. It does not construct a distinct type of template string, and it does not automatically stringify the embedded expressions.

```warble
let str = "Hello {true}, {42}";
let tup = ("Hello ", true, ", ", 42);
```

Both declarations produce tuples of the same constituent values. The text between interpolation boundaries becomes regular `String` elements, and each interpolated expression contributes its own resulting value as one tuple element. The value's type is retained; interpolation neither converts it to text nor spreads its contents.

Empty text fragments do not produce `String` elements. For example:

```warble
let a = "{1}{2}";        // (1, 2)
let b = "{42}";          // (42), a single-element Tuple
let c = "Hello {42}";   // ("Hello ", 42)
let d = "{42} world";  // (42, " world")
```

Even if the entire literal consists of one embedded expression, its result is still a tuple. A literal with no interpolation and no structural line break remains a plain `String`.

##### Multiline Strings and Indentation

Triple-quoted syntax also produces a tuple when there is an actual line break in the literal text. The compiler preserves the decoded text, including source line breaks and indentation, but separates line breaks and subsequent whitespace from ordinary text using regular `String` elements.

The segmentation rule applies to the literal text outside interpolation expressions:

1. Accumulate ordinary literal text until encountering a source line break, interpolation boundary, or closing delimiter.
2. On encountering a source line break, finish the current text fragment if nonempty and begin a new `String` fragment containing that line break.
3. Consume the maximal run of subsequent whitespace into this new fragment, including spaces, tabs, and any additional consecutive line breaks. End the fragment before the next non-whitespace character, an interpolation boundary, or the closing delimiter.
4. Continue collecting ordinary text or embedded expressions, applying the same rules until the literal ends.

The tokenizer's usual definitions of line breaks and whitespace are used. A run of blank lines and their indentation can therefore be represented by a single whitespace fragment. Escaped characters such as `\n` are decoded as part of the ordinary literal text; they do not themselves trigger a source-line-break split.

For example:

```warble
let str = """
  Hello
  world
""";
```

This produces a `Tuple` equivalent in content to:

```warble
("\n  ", "Hello", "\n  ", "world", "\n")
```

The opening and closing delimiters do not contribute characters, but the actual intervening line breaks and whitespace do. In particular, the leading newline, trailing newline, and indentation are not implicitly stripped, dedented, or normalized.

There are no separate `NewLine`, `Space`, or `Tab` symbol kinds involved in this representation. The whitespace-only fragments have the same `String` representation as other text fragments.

A triple-quoted literal with no embedded expression and no actual line break remains a single `String`; the triple delimiters permit line breaks but do not inherently require a tuple.

##### Consumption and Literal Provenance

The resulting tuple is an ordinary `Tuple` and follows the ordinary rules for tuples, including destructuring and spreading. A consumer can process the sequence as written by rendering the constituent values in order. A consumer concerned with formatting can additionally recognize whitespace fragments and choose how to handle indentation or blank lines.

Stringification is the responsibility of the consuming function or context rather than the literal syntax itself:

```warble
print("The answer is {42}");
// The print function decides how to render the Integer 42.
```

A tuple originating from quoted syntax carries provenance information identifying its interpolated or multiline origin. This can be encoded in flags distinguishing such literals from ordinary tuple literals. These flags allow the compiler to expose the distinction to consumers through attributes without requiring a separate literal kind. The specific flag and attribute names are not yet settled.

Whitespace fragments are ordinary strings. Their contents can be inspected, but an arbitrary string-valued interpolated expression or escaped whitespace may resemble a whitespace fragment; the element's kind alone does not distinguish its origin.

##### Escape Sequences

Both string forms support the same set of escape sequences as character literals:

* Basic single-character escape: `"\X"` (e.g., `"\n"`, `"\""`, `"\{"`, `"\}"`)
* Hexadecimal escape: `"\xHH"` (exactly 2 hex digits)
* Unicode code point escape: `"\uHHHH"` (exactly 4 hex digits)
* Unicode code point extended escape: `"\u{HHHHHH}"` (1 to 6 hex digits)

Escape sequences are recognized before treating their constituent characters as interpolation delimiters.

Example:

```warble
let message = "Line 1\nLine 2\tTabbed";
let unicodeExample = "I \u2764 Warble!";
let braces = "\{\}";
```

##### Interaction with Arrays and Tuples

Because a plain string is effectively a specialized sequence of characters, it can be converted into an array of characters through the spread syntax (`...`):

```warble
let charArray = [..."Warble"];
// charArray is an array of characters: ['W', 'a', 'r', 'b', 'l', 'e']
```

The ordinary element-type requirements of arrays still apply. Plain strings can also be spread into tuples. A quoted literal that produced a tuple follows tuple spread rules instead, since its elements may be text fragments and values of different types:

```warble
let tpl = "Value: {10}";
let tplAsTuple = (...tpl); // ("Value: ", 10)
```

##### Summary of String Literal Features

* Double quotes delimit single-line strings; triple double quotes permit actual source line breaks.
* Both forms support ordinary escapes and unescaped `{ expression }` interpolation.
* Plain `String` values store UTF-32 code points in a per-module data side table.
* Interpolation or actual line breaks produce ordinary tuples containing `String` fragments and any embedded expression values.
* Empty text fragments are omitted; multiline whitespace is preserved and segmented into regular strings.
* Consumers decide how to render values or normalize indentation.
* Tuple provenance can be represented in flags, without creating a distinct literal kind.

#### 4.1.6 Array

Array literals represent sequential collections of elements, where each element shares a common data type. The type of an array is always inferred from its first element. Once the type is defined by this initial element, every subsequent element must either match this type exactly or be implicitly convertible to it.

For instance, this is valid:

```warble
let nums = [0u8, 1, 2, 3];
```

Here, the first element explicitly defines the array as an array of unsigned 8-bit integers (`u8`). The following elements, although lacking explicit type suffixes, are implicitly converted to match the first element's type.

In contrast, the following is invalid because the second element (`null`) is a marker symbol, which cannot be converted to a boolean:

```warble
// Invalid example:
let flags = [true, null]; // Error: Cannot place `null` into boolean array
```

##### Runtime Data vs. Compile-time Symbol Structure

Structured symbols in Warble record their compile-time structure as a slice of child symbols (typically encoded in the symbol's payload as a start index and length into a preorder traversal). For explicitly enumerated arrays, each child directly corresponds to an individual element. However, it's crucial to distinguish between this compile-time symbol representation and the actual runtime data structure.

Consider an array explicitly enumerating its elements:

```warble
let explicitArray = [1, 2, 3];
```

This array symbol will have three children, each representing the integer values `1`, `2`, and `3`.

##### Generating Arrays from Sequences

A finite `Sequence` (§4.1.12) can be spread into an array to initialize its elements programmatically:

```warble
let zeros = [...[i => 0; 100]]; // Array of 100 zeros
let values = [...[i => i * 2; 4]]; // [0, 2, 4, 6]
```

The semicolon distinguishes a sequence literal from an array literal. The sequence describes how to produce elements; spreading it into the array invokes its callable for each index and materializes the results. The generated elements must satisfy the ordinary array element-type requirements. A sequence without a defined length cannot be spread into an array.

##### Spreading Arrays into Other Arrays

Warble also supports array expansion or "spreading" via the `...` syntax:

```warble
let firstArray = [1, 2];
let combinedArray = [0, ...firstArray, 3];
```

In this example, the array `combinedArray` contains `[0, 1, 2, 3]` at runtime. However, its compile-time child slice differs for efficiency reasons. Instead of cloning each element from `firstArray`, the symbol representing `combinedArray` will have three child entries:

* The integer literal `0`
* A single symbol referencing the array `firstArray` marked with the `Spread` flag
* The integer literal `3`

This avoids excessive duplication in the compiler's internal representation, especially important for large arrays.

##### Empty Arrays

Empty arrays are valid and simply contain no children in their compile-time representation:

```warble
let emptyArray = [];
```

Such arrays initially have no defined element type but can still be validly used in contexts where the element type is inferred later from usage.

##### Summary of Array Literal Rules:

* **Type Definition**: Determined by the first element. All subsequent elements must match or convert implicitly.
* **Runtime vs. Compile-time Structure**: The compile-time child slice describes structure but is not a direct one-to-one mapping to runtime data, especially when spreading arrays or finite sequences.
* **Special Flags**:
  * `Spread`: Indicates spreading (`...other_array` or `...sequence`).
* **Generated Initialization**: Spread a finite sequence to initialize an array using an index-based callable.
* **Empty Arrays**: Legal with zero children and initially undefined type.

#### 4.1.7 Enum

Enum literals in Warble represent sequences of symbols. Like string literals, enums are specialized subtypes of arrays designed explicitly to hold references to existing symbols. They provide a convenient, efficient way to represent collections of symbolic identifiers.

##### Syntax and Representation

Enum literals use angle brackets (`< >`) as their defining syntax:

```warble
let colors = <Red, Green, Blue>;
```

Each entry inside an enum literal must already exist as a defined symbol. If you attempt to reference an undeclared identifier within an enum literal, you will encounter a compilation error:

```warble
// Error example:
let invalidEnum = <Apple, Banana>; // Error if Apple or Banana aren't previously defined
```

This behavior emphasizes a critical difference between Warble enums and traditional enums found in languages like C++ or Java. Warble enums reference pre-existing identifiers rather than creating new symbolic names. If your goal is to define a new set of identifiers (similar to a traditional `enum class`), you should instead use object literals (covered in a later section).

##### Internal Storage and Implementation

Each symbol reference within an enum literal is internally stored as a 32-bit unsigned index into the module's symbol table. Thus, enums consist entirely of these symbol indices rather than direct runtime values.

Enum literal payloads are stored in the same per-module data buffer used for string data. For enums, the data slice is a sequence of 32-bit symbol indexes.

Enum symbols encode their data slice in their payload:

* **Payload**: A `std::pair<uint32_t, uint32_t>` of (data start index, length).

##### Interaction with Arrays

Similar to strings, enum literals can be spread directly into arrays. This is explicitly permitted due to their inherent structural similarity. Enums are essentially considered a specialized form of array, and thus they naturally support this type of conversion:

```warble
let enumValues = <One, Two, Three>;
let arrayOfSymbols = [...enumValues];
// arrayOfSymbols now contains [$One, $Two, $Three]
```

##### Distinction from Arrays of Symbols

Despite this close relationship, there is a significant difference between enums and runtime arrays of symbols:

* **Enums**: Represent statically allocated sequences referencing existing symbols. They use specialized internal buffers optimized by the compiler.
* **Arrays of Symbols**: Represent runtime-local arrays explicitly created and initialized at runtime.

Example illustrating this difference clearly:

```warble
let enumExample = <a, b, c>;     // Enum literal (static, symbolic references)
let arrayExample = [$a, $b, $c]; // Array of symbols (runtime-local memory)
```

##### Summary of Enum Literal Features:

* Defined using angle brackets (`< >`).
* Must reference previously defined symbols (no declarations within enum literals).
* Internally represented using specialized static buffers, similar to strings.
* Efficiently represents sequences of existing symbolic references.
* Convertible directly to arrays of symbols using spread syntax (`[...]`).

#### 4.1.8 Tuple

Tuples in Warble represent flexible, sequential, indexable containers capable of holding elements of varying types. Unlike arrays, enums, and strings, tuples impose no requirement for uniformity among their contained values. Each element within a tuple can independently be of any type.

##### Syntax and Representation

Tuple literals are enclosed using parentheses `( )`:

```warble
let exampleTuple = (1, true, "Warble");
```

This tuple contains three elements, each of different types: an integer, a boolean, and a string literal.

##### Parentheses and Tuples

Warble uses parentheses in a few different roles.

In many statements, parentheses are **mandatory structural delimiters** that simply wrap an expression. They do not create a tuple and have no meaning beyond delimiting the expression. This includes (but is not limited to) `if ( ... )`, `while ( ... )`, and the iterable portion of `for x in ( ... )`.

Because these statement forms require parentheses, you will often see *two* sets of parentheses when the expression itself begins with a tuple literal:

```warble
if ((true)) {
  // The outer parentheses are `if ( ... )` structural delimiters.
  // The inner parentheses form the tuple literal `(true)`.
}
```

Parentheses also appear in declarations as part of **tuple destructuring** (e.g. `let (a, b) = value;`). These are easy to recognize because they occur in declaration syntax rather than expression syntax.

In expression syntax, parentheses denote a **tuple literal**.

Unlike many languages, Warble does not require a trailing comma for single-element tuples: both `()` and `(a)` are tuples.

In a full function literal, the outer parentheses delimit one parameter declaration. A nested pair may be a tuple destructuring pattern. In an arrow function literal there are no outer parameter delimiters, so parentheses in its header constitute a tuple destructuring pattern. For example, `((a, b)) { ... }` and `(a, b) => expression` both accept a two-element tuple. The tokenizer/parser recognizes function literal headers from the body or arrow syntax; parentheses in an ordinary expression otherwise construct a tuple.

##### Spreading into Tuples

Tuples are the most permissive container type in Warble, capable of accepting elements of varying types and sources. Because of this, you can freely spread arrays, enums, and strings into tuples:

```warble
let arrayExample = [1, 2, 3];
let stringExample = "Warble";
let enumExample = <Red, Green>;

let combinedTuple = (...arrayExample, ..."Warble", ...enumExample, true, 3.14);
```

This works naturally due to tuples' inherent flexibility. They do not impose strict type requirements, making them a convenient "catch-all" container.

However, this flexibility is deliberately one-directional. While you can spread arrays, enums, and strings into tuples, you cannot spread tuples back into stricter container types such as arrays or enums—even if the tuple technically meets the type requirements:

```warble
let tupleOfInts = (1, 2, 3);

// Invalid:
let arrayOfInts = [...tupleOfInts]; // Not permitted, even though the types are valid.
```

This restriction prevents confusion by keeping automatic conversions intuitive: from stricter containers to the more flexible tuple. To perform the reverse, you must explicitly convert or destructure the tuple manually.

##### Summary of Tuple Features

* Defined using parentheses in expression syntax: `( ... )`.
* `()` and `(a)` are tuples (no trailing comma requirement).
* In statement forms like `if ( ... )`, parentheses are structural delimiters, not tuple constructors.
* In a full function header, the outer parentheses delimit exactly one parameter declaration; in an arrow header, parentheses are an explicit tuple destructuring pattern.
* Supports mixed element types with no uniformity constraints.
* Allow spreading arrays, enums, and strings into tuples.
* Do not allow spreading tuples into stricter containers like arrays or enums.

#### 4.1.9 Object

Object literals are the most versatile and complex type of literal in Warble. They represent structured, sequential containers of named declarations. While similar in concept to tuples (a sequential container of arbitrary types), objects differ fundamentally by using named lookups instead of numeric indexing.

##### Basic Syntax and Declarations

Object literals use curly braces `{ }` to enclose their declarations, with each declaration separated by a comma:

```warble
let point = { x = 10, y = 20 };
```

Declarations inside object literals are parsed in one of two declaration modes:

* **Object mode** (default)
  * Begins with an identifier, enum literal, or string literal and does **not** use the `let` keyword.
  * Allows shorthand declarations (`foo` ⇢ `foo = foo`). The destination is a property name, while the initializer is a lexical lookup (§3.1.7).
  * Allows a number of prefixes to augment shorthand declarations, such as `{ @value }`, which creates a property named `value` with `@` applied to the existing source value.
  * **Forbids destructuring**—tokens such as `<a, b>` are taken as a single literal name.

* **Normal mode**
  * Begins with the keyword `let`.
  * Uses statement declaration syntax: identifier keys only, destructuring allowed, no shorthand (omitting the RHS defaults to `undefined`). It still creates properties in the object's namespace rather than lexical bindings.

In either mode visibility and mutability are independent. An unmarked property has default visibility within its defining module; `private`, `protected`, and `public` explicitly select other visibility categories (§3.1). Mutability is controlled separately.

For example:

```warble
let name = "Sean";

let user = {
  name, // object-mode shorthand
  mut age = 32,            // mutable
  private email = "...",  // visibility modifier

  <MyTag> = (()){}, // object-mode enum key
  "label" = "OK", // object-mode string key

  let counter = 0,         // normal-mode
  let <lhs, rhs> = <A, B>, // normal-mode destructuring
};
```

##### Internal Representation and Lookup

Each declaration inside an object literal becomes a child symbol of the object, stored within its child slice. Children are listed strictly in declaration order. Their property names do not introduce bare identifiers into the surrounding lexical scope, including while subsequent properties are being initialized. The object's topic (`this`) provides explicit access to already initialized properties during construction (§3.1.7).

Lookups for object properties (`obj.a`) search backward through that child slice, beginning at the end, to find a symbol matching the requested name. This backward lookup allows for shadowing of properties, enabling properties defined later to override earlier ones with the same name:


```warble
let obj = {
  a = 1,
  a = 2, // shadows the first `a`
};

obj.a; // resolves to the second declaration (value: 2)
```

If the most recent matching property is explicitly `undefined`, lookup stops immediately and does **not** continue searching for earlier matches. This provides an explicit way to disable an inherited or previously spread property without removing the earlier source object:

```warble
let numeric = { <integral> = true };

let composite = {
  ...numeric,
  <integral> = undefined,
};
```

Here `composite` does not satisfy `integral`: lookup hits the later `<integral> = undefined` first and stops there, so the earlier spread-in definition is shadowed and never consulted.

This mechanism also supports function overloads, allowing multiple functions with identical names but differing signatures to coexist:

```warble
let mathOps = {
  add = ((a, b)){ return a + b; },
  add = ((a, b, c)){ return a + b + c; }, // overloads previous `add`
};
```

During lookup, Warble searches from the most recent definition (the last listed), subject to the visibility rules and lexical/initialization restrictions below. If the selected declaration is explicitly `undefined`, lookup terminates immediately. Otherwise, if the match is not compatible (such as due to differing function parameters), the compiler continues searching backward for a suitable overload.

##### Property Visibility and Internal Lookup

Objects support all four visibility categories defined in §3.1. The distinction between default and explicit private visibility is important because multiple functions or objects within the same module may cooperate without exposing their implementation details to other modules.

An unmarked object property behaves like a public property to ordinary lookups originating in its defining module. Outside that module it behaves like a private property. Explicit `private` is stricter: it restricts access to the defining object's internal context, even from other code in the same module.

```warble
// Within the module that defines Dog:
public Dog = () => {
  name = "Fido",             // default visibility: module-wide access
  private secret = 42,      // private to this object
  protected species = "dog",
  public label = "Dog",
  public describe = (()) {
    let internal = this.secret; // valid inside Dog
    return (this.name, this.species, this.label);
  },
};

let dog = Dog();
print(dog.name);       // valid: same module
print(dog.label);      // valid: public
// dog.secret;         // error: outside Dog's internal context
// dog.species;        // error: not an internal lookup
```

An importer of this module cannot access `dog.name` merely because the exported `Dog` function returned an instance; the property is still defined in Dog's module. The importer may access `dog.label` and call `dog.describe()` because those properties are explicitly public. The body of `describe` retains its own internal context.

Normal name visibility and initialization order still apply. In particular, `this` does not allow the initializer of an object property to read a later, uninitialized property. Capturing `this` in a function preserves the object's internal lookup context for that function, subject to the usual lifetime rules.

###### Visibility Through Transparent Composition

Object spreading (`...`) enables transparent property lookup. An internal lookup originating from the object via `this` has access to all of that object's own properties, regardless of their visibility. When the lookup follows a transparent spread into a different object, it loses access to that nested object's private properties but retains access to protected properties.

A transparent internal lookup remains protected across arbitrarily many transparent objects. It does not lose another level of access each time it descends. Thus, in an Animal–Mammal–Dog composition chain, an internal lookup from Dog can reach protected properties of both Mammal and Animal, but not their private properties.

The default visibility of each property is still evaluated relative to its defining module. When the caller's lookup originates within that module, default properties behave like public properties. When it originates outside that module, default properties behave like private properties and are not exposed through a transparent descent. Protected object properties are therefore an explicit way to provide access to external composers.

Ordinary external object lookups do not gain protected access by crossing a transparent property. They can reach public properties and, where the defining module is the same, default-visibility properties. The visibility of the spread property itself and the visibility of the selected nested property must both be respected.

For example:

```warble
// animal.wbl
public Animal = () => {
  private secret = 42,
  state = 0,                   // default visibility in animal.wbl
  protected species = "animal",
  public name = "Animal",
};
```

```warble
// dog.wbl
import {Animal} from "animal";

public Dog = () => {
  public base = ...Animal(),
  public describe = (()) {
    // this.species is valid: a transparent internal lookup.
    // this.state and this.secret are inaccessible.
    return this.species;
  },
};

let dog = Dog();
print(dog.name);        // public property reached transparently
// dog.species;         // error: ordinary lookup is not protected
// dog.state;           // error: default visibility belongs to animal.wbl
```

Unlike protected visibility at module scope, protected visibility of an object property does not itself grant access to arbitrary code in the same package. It grants access through the internal/transparent lookup relationship.

The precise internal-access implications of `that` and other potential topic paths remain to be specified. Visibility controls access to values, not secrecy of their metadata; obtaining the symbol of a declaration does not itself grant a value-access capability.

##### Topic Binding (`this` / `that`)

When the compiler begins building an object literal expression, it creates a symbol to represent the object literal and pushes that symbol index onto an internal stack known as the **topic stack**.

Within the body of the object literal (while that object literal remains the active topic), the keywords `this` and `that` provide access to this topic information:

* `this` resolves to the topic symbol at the top of the topic stack.
* `that` resolves to the topic symbol one below the top of the topic stack.

For object literals, this means:

* Within an object literal body (when no nested topic expression is active), `this` refers to the symbol for that object literal.
* Inside a nested object literal, `this` refers to the inner object literal, and `that` refers to the immediately enclosing topic (commonly the outer object literal).

Examples:

```warble
let obj = {
  a = 1,
  b = this.a,
};

let nested = {
  a = 10,
  inner = {
    a = 20,
    // `this` is the inner object literal; `that` is the outer object literal.
    outer_a = that.a,
    inner_a = this.a,
  },
};
```

The topic stack is not otherwise accessible; `this` and `that` are the only way to refer to it.

Using `this` when the topic stack is empty is a compile-time error. Using `that` when the topic stack contains fewer than two entries is a compile-time error.

##### Spreading Objects

Warble emphasizes composition over inheritance, making object spreading an essential feature. You can spread one object literal's properties into another using the spread syntax (`...`):

```warble
let position = { x = 0, y = 0 };
let velocity = { vx = 1, vy = 1 };

let movingObject = {
  ...position,
  ...velocity,
  name = "Player",
};
```

Internally, this spreading does not deeply clone each property. Instead, it adds a single symbol of kind `Object`, flagged with `Spread`, to the target's child slice. During property lookups, the compiler transparently recognizes these spread symbols, recursively searching their contained properties as needed under the property visibility and internal-lookup rules above.

Spreading can include visibility modifiers as well:

```warble
let obj = {
  private ...secretProperties,
  public ...publicProperties,
};
```

Note: Only object literals can be spread into object literals; other containers (arrays, enums, tuples) cannot, due to their lack of named properties.

When a simple identifier is used in a spread shorthand, such as `{ ...obj }`, it supplies the name of the property as well as the existing source value. The result is a named transparent property, equivalent to `{ obj = ...obj }`: the left-hand `obj` is the new property name and the right-hand `obj` is an ordinary lexical lookup. The same principle applies to `{ @value }`, equivalent to `{ value = @value }`.

##### Enum-like Properties via Range Destructuring

Warble offers a concise and flexible alternative to traditional enum-class style auto-incremented properties through destructuring of range literals. Instead of using special prefix notation, you can simply destructure a compile-time constant range:

```warble
let Colors = {
  let [Red, Green, Blue] = 0..3,
};
```

This expands equivalently to:

```warble
let Colors = {
  Red = 0,
  Green = 1,
  Blue = 2,
};
```

The range literal used for destructuring must have a compile-time known start and end. Attempting to destructure more elements than the range contains, or using a range with runtime-dependent bounds, results in a compile-time error:

```warble
// Error: Range has only one value to destructure but two are required
let [a, b] = 0..1;

// Error: Range bounds are not compile-time constants
let dynamicEnd = getDynamicEnd();
let [x, y] = 0..dynamicEnd;
```

This design intentionally does not allow skipping elements within a single destructuring, but you can easily achieve similar results by using multiple ranges:

```warble
let Indices = {
  let [First, Second] = 0..2,
  let [Fourth] = 3..4,
};
// Results in First=0, Second=1, Fourth=3
```

##### Summary of Object Literal Features:

* Defined using curly braces `{ }`.
* Consist of named declarations with two different syntax modes, depending on if the `let` keyword is used or not. Properties are immutable by default; use `mut` for mutability.
* Support four visibility categories (default, `public`, `private`, and `protected`) and independent mutability modifiers.
* Allow shadowing and overloads via backward lookup.
* Allow property names defined as strings or enums.
* Enable composition via object spreading (`...`).

#### 4.1.10 Range

Range literals provide a concise syntax for defining numeric intervals to be iterated over. They serve primarily as simple iterators for loops or similar iteration contexts.

##### Syntax

Range literals use a single form:

* `start..end` (end-exclusive)

Both `start` and `end` must resolve to numeric values at compile time, but they do not have to be literal constants. Identifiers and even more complex expressions are allowed, as long as they ultimately produce numeric values compatible with iteration.

##### Examples

A basic example of an exclusive range used in iteration:

```warble
// Iterates from 0 up to (but not including) 10
for let i in (0..10) {
  print(i);
}
```

To iterate through an endpoint value, write the end as one past the last desired value:

```warble
// Iterates 1, 2, 3, 4, 5
for value in (1..6) {
  print(value);
}
```

##### Summary of Range Literal Features:

* Defined using `start..end` (end-exclusive).
* Accept numeric literals, identifiers, or more complex numeric expressions.
* Primarily used for concise numeric iteration.

#### 4.1.11 Function

Function literals in Warble represent first-class functions defined directly as values, inspired in part by C++ lambda syntax. Every function accepts exactly one explicit parameter and produces a result. A function can accept a structured value and destructure it into bindings, but those bindings do not constitute separate arguments in the calling convention.

##### Syntax Overview

A full function literal has three parts:

* **Capture list**: An optional comma-separated list of capture declarations delimited by square brackets (`[ ]`).
* **Parameter declaration**: Exactly one parameter declaration delimited by parentheses (`( )`). The declaration can itself be a destructuring pattern.
* **Context qualifiers and body**: Optional function modifiers before the curly-braced statement body (`{ ... }`).

The capture list, when present, must precede the parameter. The parameter declaration is always present, even if its value is unused. For example:

```warble
// Explicit capture list; destructure a one-element tuple.
let x = 10;
let add = [x]((y)) { return x + y; };
let result = add(2);

// No explicit capture list; destructure a two-element tuple.
let multiply = ((a, b)) { return a * b; };
let product = multiply(3, 4);

// Accept a single value directly.
let square = (x) { return x * x; };
let squared = 5 -> square;

// Accept specifically an empty tuple.
let printX = [x](()) { print(x); };
printX();

// Accept any argument, but do not use it.
let ignore = (_) { return 42; };
```

The outer parentheses of a full function literal delimit its parameter declaration. The inner parentheses in `((a, b))` are tuple destructuring, not another parameter list. In particular, `(x) { ... }` accepts a whole argument, while `((x)) { ... }` explicitly destructures a one-element tuple. `(()) { ... }` accepts the empty tuple, and `(_) { ... }` accepts an arbitrary argument without requiring a particular structured literal kind.

There is no zero-parameter function literal: an empty parameter delimiter `() { ... }` is not a complete parameter declaration. Even `fn()` supplies an argument, namely the empty tuple.

Omitting the capture list enables automatic capturing. Writing the empty capture list `[]` opts out of automatic capturing. Neither form changes the requirement to declare a parameter.

##### Generic Functions

Warble does not have a distinct "template list" syntax for function literals.

All functions are generic by default. A parameter declaration such as `x` or a tuple destructuring pattern such as `(x, y)` is sufficient to define a function that can be specialized based on the argument it receives.

```warble
let multiply = ((x, y)) {
  return x * y;
};

let a = multiply(3i32, 4i32); // specialization for a tuple of i32 values
let b = multiply(1.5, 2.0);   // specialization for a tuple of floating-point values
```

An annotation may constrain the parameter or an individual declaration within its destructuring pattern. Unannotated declarations can specialize from the value they receive.

##### Template-like Patterns via Enum Destructuring

When you want to pass symbols (such as types) explicitly, especially when there are no runtime values from which the compiler could infer them, accept an enum literal argument and destructure it.

This enables template-like APIs using ordinary function calls.

```warble
let vector = (<T>) {
  // Return a function that implicitly captures T and accepts an empty tuple.
  return () => {
    elements = [],      // placeholder for heap-managed storage
    element_type = T,
  };
};

let ints = vector<i32>();

// Equivalent spelling that makes the two distinct calls explicit:
let temp = vector<i32>;
let ints2 = temp();
```

In this example, `vector<i32>()` is two callable literal shorthand calls (see §5.4):

1. `vector<i32>` — the enum literal `<i32>` is passed as a whole and the parameter pattern `<T>` destructures its single element.
2. `()` — the empty tuple is passed as a whole to the returned function, matching its empty tuple pattern.

The arrow form in this example requires no outer parameter delimiters; `() => expression` directly declares an empty tuple pattern.

##### Capture List

The capture list (`[ ]`) allows functions to access variables from their defining scope. Captures are optional in a full function literal. If omitted entirely, the function implicitly captures referenced external variables. To prevent implicit capturing, provide an explicit empty capture list (`[]`). Arrow function literals always use implicit capturing.

The special topic keywords `this` and `that` can also be captured. This matters because a function body is a distinct compilation context; it does not automatically inherit the surrounding topic stack.

The compiler models its capture environment as an object with a property for each capture declaration. Its namespace is not exposed through `this`, `that`, or a separate user-visible keyword. In particular, constructing a capture list does not push the environment onto the topic stack; any accessible surrounding topic remains the surrounding topic.

The syntax inside the capture list closely resembles object literal declarations:

* Comma-separated declarations.
* Bindings are immutable unless declared with `mut`.
* Shorthand declarations are allowed; writing `a` alone is exactly equivalent to `a = a`, where the first `a` is the capture property name and the second `a` is looked up in the surrounding context.
* Captures can be renamed using explicit assignment: `[x = a]` captures `a` from the outer scope and names it `x` inside the function.

Examples:

```warble
let x = 10;
let y = 20;

// Implicit captures (automatically captures x)
let implicit = (()) { return x; };

// Explicit captures (no implicit capturing)
let explicit = [x, y](()) { return x + y; };

// Renamed captures
let renamed = [total = x](()) { return total; };
```

Each capture is initialized in the context where the function literal is created. Its initializer cannot refer to a preceding capture through the new environment. Repeating a capture name is permitted, just as repeating a property name is permitted in an ordinary object:

```warble
let a = 1;
let b = 2;

let duplicate = [a, b, a](()) { return (a, b); };
let example = [a = 9, b = a](()) { return (a, b); };

example(); // (9, 1), not (9, 9)
```

The two `a` declarations in `duplicate` both initialize from the surrounding lexical `a`. Inside the body the captured names obey ordinary reverse-order lookup of the capture environment's properties. In `example`, the initializer of the captured `b` sees the outer `a` (1), not the newly captured `a` (9). A bare name that exists only as an earlier capture is not accessible during capture initialization. These rules apply whether a capture is written in shorthand or with an explicit initializer.

##### Capture Lookup and Local Shadowing

Capture lookup behaves like a transparent lookup into the compiler-defined capture environment, but is subordinate to ordinary lexical lookup within the invoked function.

For an identifier use within a function:

1. Search the visible declarations in the function's local scopes, progressing outward within that function and following ordinary reverse-declaration-order lookup. Parameter bindings participate as local declarations.
2. If the lookup is satisfied locally, no capture lookup is needed.
3. If local lookup is exhausted and the function has an explicit capture list, search the properties of its capture environment in reverse declaration order. A successful lookup accesses the captured value through the hidden context reference. If the environment contains no suitable match, the compiler must not implicitly capture a name from the enclosing lexical context.
4. If local lookup is exhausted and no explicit capture list was supplied, continue lexical lookup in the enclosing context. Where it resolves to an external binding that requires capturing, the compiler arranges an implicit capture and accesses that binding through the capture environment.

A capture list does not introduce ordinary lexical declarations competing on equal terms with the function's parameters and locals. It supplies a fallback namespace after all visible local declarations have been considered. This is why captures precede the parameter declaration in the full function literal syntax.

```warble
let a = 1;
let b = 2;
let c = 3;

let fn = [a, b, c]((a)) {
  let b = 10;
  print(a, b, c);
};

fn(9); // Prints 9, 10, 3.
```

The first reference resolves to the parameter `a`, the second to the local declaration `b`, and the third to the capture `c`. The captured `a` and `b` still exist in the environment but are not selected by these lookups.

Early name binding and lexical scope continue to apply. For example, a capture can be used before a same-named local declaration is introduced, and the local shadows it from that declaration onward:

```warble
let x = 1;
let fn = [x](()) {
  print(x);  // Capture: 1
  let x = 2;
  print(x);  // Local: 2
};
```

The same precedence applies to implicit capturing: if a locally visible declaration satisfies the lookup, there is no need to capture an external declaration of that name. A name introduced by a local declaration is visible in its own initializer, so `let x = x;` is a circular initialization rather than a way to extract a same-named capture.

Ordinary shadowing barriers, including an explicitly `undefined` declaration, remain effective; they do not permit lookup to fall through to a capture or an outer binding. An empty explicit capture list offers no fallback captured properties and opts out of automatic capturing.

##### Explicit Copy or Borrow Capturing

By default, the compiler intelligently decides whether captures should occur by copy or by borrow. To explicitly force one behavior or the other, you can prefix captures with special unary prefix operators:

* `&a`: explicitly capture by borrow.
* `@a`: explicitly capture by copy.

Examples:

```warble
let byRef = [&x](()) { /* x captured by borrow */ };
let byCopy = [@x](()) { /* x captured by copy */ };
```

Symbols generated from capturing are flagged as `Captured`.

##### Parameter

The function has one explicit parameter declaration. It can be a simple name, an annotated declaration, or one of the four structured destructuring patterns. Destructuring follows the declared pattern's kind, nesting, and binding rules (§6.2), never an implicit unpacking chosen by the call syntax.

```warble
let identity = (value) { return value; };
let add = ((a, b)) { return a + b; };
let increment = ((mut x)) { x++; return x; };
let from_array = ([a, b]) { return a + b; };
let from_object = ({ a, b }) { return a + b; };
let from_enum = (<T>) { return T; };
```

The parameter does not require a leading `let`. It may be incomplete before specialization, because the argument provides the information needed to establish the parameter's type. Parameter symbols are flagged as `Parameter`.

Destructured parameter bindings are lexical declarations established in the function's context, rather than properties of the capture environment. Their values are initialized during invocation. A later default initializer may use a previously initialized binding within the pattern (§6.2).

##### Context Reference

Every function has an invisible **context reference** that the function uses to access its captured state. The reference targets the capture environment object created when the function literal was evaluated. This is part of the implementation's calling convention, not another explicit argument to the source-language binary call operator. It is either immutable or mutable.

When lookup selects a captured identifier `value` after searching local declarations, the resulting access behaves like looking up `value` in the capture environment through this reference. The environment has no user-visible name; its hidden reference is supplied by the call and does not exist as an accessible lookup target during capture initialization.

The context always exists conceptually, even when the function captures nothing. In the captureless case the compiler may optimize away its storage entirely.

All access to captures is performed through this context reference. The function body therefore cannot derive a mutable borrow from captured state unless the context itself is mutable.

Context mutability may be spelled explicitly before a full function's body:

```warble
let fn1 = [](()) mut { /* mutable context */ };
let fn2 = [](()) const { /* immutable context */ };
let fn3 = [](()) { /* inferred by the compiler */ };
```

If no explicit qualifier is written, the compiler infers the context capability from the body:

* If the function mutates captured state, its context reference is mutable.
* If the function performs a mutable call through captured state, its context reference is mutable.
* Otherwise, its context reference is immutable.

An explicit `const` qualifier forbids mutable context use inside the body. An explicit `mut` qualifier permits it even if no mutation happens along some specialization path.

This requirement is transitive. Because the compiler never derives a mutable borrow from an immutable one, any function that performs a mutable operation through captured state must itself have mutable context. If that function is called mutably through another function's captured state, the caller must also have mutable context, and so on up the chain.

##### Function Body and Return Values

The full function literal's body (`{ }`) is a scope containing normal scope-level declarations, control-flow constructs, and expressions.

Functions do not explicitly declare return types; instead, the return type is inferred from their usage:

* Multiple `return` statements are allowed, but in a non-union function they must all return the same type.
* The return type is represented by a singular result symbol (flagged as `Returned`).
* If a function lacks a return statement or returns explicitly without a value (`return;`), its inferred return is `undefined` (equivalent to `return undefined;`).

Example:

```warble
let getValue = (()) {
  if (condition) { return 10; }
  return 20;
};

let logSomething = ((msg)) {
  print(msg);
  return;
};
```

Conceptually, the function symbol's structure includes the return symbol (`Returned`), the hidden context reference, the explicit parameter and any destructured bindings (`Parameter`, with `ParameterPack` for rest declarations), captures (`Captured`), and locals. The hidden context does not change the arity of the call operator.

##### Shorthand (Arrow) Syntax

An arrow function consists of a single parameter declaration, optional function modifiers, the `=>` token, and one result expression. Unlike a full function literal, it has **no outer delimiters around its parameter declaration**. Any delimiters around the parameter are part of a destructuring pattern.

An arrow function cannot specify an explicit capture list, including an empty one. It always uses automatic capturing.

```warble
let double = x => x * 2;                       // accepts a whole value
let square = (x) => x * x;                     // accepts a one-element tuple
let add = (a, b) => a + b;                     // accepts a two-element tuple
let from_array = [a, b] => a + b;              // accepts an array
let from_object = { a, b } => a + b;            // accepts an object
let from_enum = <T> => T;                       // accepts an enum
let no_args = () => 42;                         // accepts an empty tuple
let ignore = _ => 42;                           // accepts any argument
```

Arrow parameters support annotations, including filters:

```warble
let fn = param: is something => param;
let constructor = (x: i32, y: i32) => { x, y };
```

In the first example, `:` belongs to the parameter declaration, not to mutable property lookup. The tokenizer/parser must identify the arrow function header and interpret its declarations accordingly. A nested arrow expression used as an annotation can be explicitly grouped to avoid ambiguity. The precise disambiguation of ungrouped nested arrows in annotations is a grammar detail to be specified.

An arrow body's expression may be another function, an object literal, or a statement function (§7.2). The braces in `x => { x }` produce an object, not a statement scope. To put a scope in expression position, use `do`:

```warble
let value = x => do {
  return x + 1;
};
```

Here the `do` expression provides the result of the arrow function. For a function whose main body is a statement scope, the corresponding full form is natural:

```warble
let value = (x) {
  return x + 1;
};
```

To explicitly control captures, use a full function literal.

##### Summary of Function Features

* The full form is `[captures](parameter) { body }`, with optional captures and optional context modifiers before the body.
* The arrow form is `parameter => expression`, with optional context modifiers before the arrow, no parameter delimiters, and implicit captures.
* Both forms declare exactly one explicit parameter, and both support explicit destructuring.
* A call always supplies one whole argument; neither syntax implicitly destructures it.
* The invisible context reference belongs to the implementation's calling convention.
* Parameters are inherently specializable, and the return type is inferred.

#### 4.1.12 Sequence

A sequence is a literal of kind `Sequence` that describes how to produce values from successive zero-based indices. It is distinct from an `Array`: constructing a sequence does not invoke its callable to produce elements or allocate storage for those elements. The callable is invoked when the sequence is consumed.

##### Syntax

```warble
let finite = [i => i * 2; 4];
let empty = [i => i * 2; 0];
let unbounded = [i => i * 2;];
```

A sequence has the form `[fn; N]`, where:

* `fn` is a callable that accepts the current index as its whole argument (conceptually `index -> fn`) and produces a value.
* `N` is a compile-time-known, nonnegative `Integer`, or `undefined` (kind `Undefined`). Omitting the expression following the semicolon is equivalent to specifying `undefined`.
* The semicolon is mandatory, distinguishing a sequence literal from an array literal.
* A length of zero describes an empty sequence. An undefined length describes an unbounded sequence, not an empty sequence. A runtime-dependent length or a negative integer length is invalid.

##### Iteration

A finite sequence of length `N` produces values by invoking its callable with indices from zero up to, but not including, `N`. An unbounded sequence has no natural exhaustion point and continues until iteration is explicitly interrupted, for example by a `break` statement.

```warble
for value in [i => i * 2; 4] do {
  print(value);
}
// Prints 0, 2, 4, 6

for value in [i => i * 2;] do {
  if value >= 100 break;
  print(value);
}
```

Unlike a general generator, a sequence produces values by invoking an index-based callable and does not inherently require suspension machinery. Unlike a range, it need not produce a numeric interval.

##### Materialization

A finite sequence can be spread into an array:

```warble
let seq = [i => i * 2; 4];
let arr = [...seq]; // [0, 2, 4, 6]
```

Materialization invokes the callable for each index in order and initializes the array with the produced values. The ordinary array element-type requirements apply. The compiler knows the resulting element count from the length of the sequence, without having to execute the callable to discover how many values it produces.

There is no implicit caching of the produced values. Consuming the same sequence again invokes its callable again, so a callable that depends on runtime state or has side effects may produce different values.

```warble
let random_values = [i => math.random(0..100); 4];
let a = [...random_values];
let b = [...random_values]; // Independently generates four values
```

An unbounded sequence cannot be spread into an array, since it has no finite materialization length. A zero-length sequence can be materialized without invoking its callable.

##### Relationship to Views

A `View` refers to an existing region of memory, whereas a `Sequence` describes how to produce values. A sequence does not inherently have backing element storage, and its generated values are not inherently references into an existing collection. A view may have a runtime-determined length, but a sequence's length is always known at compile time or undefined.

> TODO: Define the use of sequences as collection type descriptions in filters, including the meaning of an unspecified length.

##### Summary of Sequence Literal Features

* Uses `[fn; N]` syntax, or `[fn;]` for an unbounded sequence.
* Produces values lazily by invoking a callable with successive zero-based indices.
* Requires a compile-time-known nonnegative length if a length is specified.
* Supports iteration and explicit materialization of finite sequences through array spreading.
* Does not itself represent an allocation of the generated elements.

### 4.2 Compiler-Generated Non-Literal Types

Warble presents all dynamic memory through a small set of compiler-defined **reference primitives**. These are fully known to and implemented by the compiler, and each corresponds to a dedicated symbol kind:

* **Non-owning:** `&T` / `*T` (borrow) and `view`.
* **Symbolic:** `$T` (symbolic borrow) — designates a symbol address, not a value address.
* **Owning:** `unique<T>`, `shared<T>`, `weak<T>`, `future<F>`, and `buffer`.

These primitives define how heap-allocated blocks are created, accessed, and freed in safe Warble. Normal TAC has no raw-pointer escape hatch; the permission-gated `"memory/unsafe"` pseudo-module (§10.3.3) is the explicit exception.

Among owning references, `unique<T>`, `shared<T>`, `weak<T>`, and `future<F>` have fixed runtime size and use compile-time-known deallocation sizes, while `buffer` carries a runtime `size_bytes`.

#### 4.2.1 Borrow

A **borrow** is a symbol of kind `Borrow` that designates an existing symbol. There are three borrow variants, distinguished by their flag:

| Syntax | Flag | Meaning |
|---|---|---|
| `&x` | `Const` | Immutable borrow — designates the **value address** of `x`. Cannot be used to mutate the target. |
| `*x`, `:x`, `lhs:name` | `Mut` | Mutable borrow — designates the **value address** of the selected binding/property. Permits mutation through the borrow. |
| `$x` | `Symbolic` | Symbolic borrow — designates the **symbol address** of `x`. Has no value address; accessing it as a runtime value is a compile-time error. |

All three variants share the same kind (`Borrow`) and the same payload encoding: a `std::pair<uint32_t, uint32_t>` of (dependency module index, symbol index).

The parser disambiguates these operators from their other roles based on position and grammar context. For example, `&` between two expressions enters conjunction mode only when both sides resolve to functions after transparently following borrows (§4.2.3); otherwise it falls through to ordinary value-level behavior. `*` between two expressions is multiplication; `&` or `*` before a single operand is a borrow. Likewise, `name: Ctor = value` in declaration grammar is a constructor annotation (§3.1.5), while prefix `:name` and member access `lhs:name` in expression grammar produce mutable borrows.

##### Immutable Borrow (`&`)

An immutable borrow (`&x`) produces a kind `Borrow` flagged `Const`. It designates the value address of an existing object without owning it.

Conceptually, immutable borrows behave like const pointers with strict, compiler-enforced lifetime rules. Warble uses them to access existing storage without copying it.

Warble does not have raw pointers. Address-like values exist only in the form of compiler-defined reference types (borrows and the owning reference primitives described below). The type system cannot express "raw address" as a value. This restriction applies equally to user code and the standard library.

##### Mutable Borrow (`*`)

A mutable borrow (`*x`) produces a kind `Borrow` flagged `Mut`. The `:` operator (§5.2.3) produces the same borrow kind in two additional spellings: prefix `:x` for standalone bindings and member form `lhs:name` for properties. All three forms designate the value address of an existing object and permit mutation through the borrow.

Mutable borrows follow the same lifetime and non-escaping rules as immutable borrows. The additional constraint is that while a mutable borrow to a value is live, no other borrow (mutable or immutable) to the same value may be live.

Mutable-borrow formation is still subject to declaration mutability (§3.1.6). Forming a mutable borrow through a `const` binding is a compile-time error, whether the spelling is `*binding`, `:binding`, or `obj:name`.

Warble does **not** implicitly convert plain values into borrow arguments at call sites. If a parameter expects `*T`, the caller must explicitly produce a mutable borrow:

```warble
import {string} from "core" in compiler;
import {borrow} from "traits" in compiler;

let fn = ((mut text: borrow & string)) { text += "!"; };

let mut message: string = "Hello";
fn(*message);   // legal
fn(message);    // error — no implicit value-to-borrow conversion
```

The same rule applies to immutable-borrow parameters: the caller must pass an actual borrow value. However, borrow **capability** is covariant in the safe direction: a mutable borrow may be passed where an immutable borrow is expected, because giving the callee less capability is always safe.

```warble
let view = ((text: borrow & string)) { print(text); };

view(&message);  // legal
view(*message);  // also legal — mutable borrow silently converts to immutable borrow
```

##### Symbolic Borrow (`$`)

A symbolic borrow (`$x`) produces a kind `Borrow` flagged `Symbolic`. It designates the **symbol address** of `x`—that is, it refers to the symbol table entry itself rather than to any runtime value storage.

A symbolic borrow has no value address. Its offset column is unused. Any operation that would require a value address is a compile-time error. Symbolic borrows are used for reflection, runtime type introspection, and metaprogramming:

```warble
let sym = $namedValue;
print(nameof(sym)); // Prints "namedValue"
print(kindof(sym)); // Prints the kind of namedValue
```

Because symbolic borrows carry no runtime data beyond a symbol index, they are always compile-time transparent and never need to be materialized as pointer-sized runtime values.

##### Borrow optimization (materialized vs. optimized away)

Immutable and mutable borrows are always *conceptually* the same kind of value. However, the compiler aggressively optimizes redundant storage.

If the compiler knows exactly what a borrow designates for the entire lifetime of that borrow, it may choose not to allocate an 8-byte slot to hold an address. Instead, it folds the address calculation directly into each use site (for example, lowering to a base register plus displacement). This is a normal optimization (constant folding / propagation and related lowering).

When the compiler cannot prove what a borrow designates (the borrow is **opaque**), it materializes it as a normal runtime value that occupies storage (pointer-sized) and is treated as an actual address by generated instructions.

The specification sometimes calls a fully transparent, fully optimizable borrow a **pure alias**. This is not a distinct type; it is an optimization outcome.

##### Non-escaping rule (stack/register only)

When a function receives a runtime borrow (for example, as a parameter), that borrow is treated as **opaque** to the compiler unless the call is inlined.

To prevent dangling borrows, Warble enforces the following rule:

* A runtime borrow value must not be copied into storage whose lifetime is not bounded by the current call frame.

In practice, this means a runtime borrow may live only in:

* registers,
* the current function's stack frame,
* temporary values that do not outlive the call.

It is therefore a compile-time error to:

* store a runtime borrow into a heap-allocated container (for example, pushing it into a vector),
* store a runtime borrow into an object/array that outlives the call,
* capture a runtime borrow into a closure that can escape the call.

Passing a runtime borrow through other function calls is permitted, but the same non-escaping rule applies transitively: callees must not store the borrow beyond their own call frames.

This non-escaping rule applies to immutable and mutable borrows. Symbolic borrows do not carry runtime addresses and are not subject to these restrictions.

##### External-borrow transparency

External borrows (borrows to imported bindings) must remain transparent to the compiler.

In particular, the compiler must always be able to determine exactly which imported binding is being borrowed, so it can preserve memory safety rules and (for the module scheduler model) insert barriers at every external read site (§13.2.4).

Therefore, it is a compile-time error to make an external borrow opaque by copying it into constructs that hide its identity, such as unions. For example, storing an external borrow into a union (such as `!null | &T`) is a compile-time error.

This transparency requirement applies specifically to borrows to imports. Borrows internal to a module are not required to remain transparent; they may be treated as opaque runtime borrows if desired (at the cost of optimization opportunities).

External borrows cannot authorize ordinary mutation of another module's state (§13.2.4). Deliberately shared atomic state may have separate rules.

#### 4.2.2 Union

A **union** in Warble is a type-safe tagged union: it can represent exactly one of several possible types at runtime.

Conceptually, a union value has two components:

* A **type tag** (an index identifying which arm is active).
* A **value slot** sized to hold the largest arm type.

Unions are used for optional values, multi-type expression results, and (most importantly) union-returning control flow such as generators and promises.

##### Creation and Syntax

Unions are created by value-level expressions and by union-returning control flow.

The infix `|` operator no longer directly creates a symbolic union. When `|` is applied to operands that resolve to functions (following borrows transparently), the compiler enters **disjunction mode** and produces a kind `Disjunction` (§4.2.3). When `|` is applied to ordinary values, it falls through to the language's normal value-level semantics.

Throughout this specification, notation such as `A | B` and `!null | T` is still used to describe the set of runtime union arms. That notation is descriptive. It does **not** imply that the surface expression `A | B` materializes a symbolic `Union` symbol.

The binary operators `||` and `&&` are **value-level union operators**. They always produce a union that holds a value (not flagged `Symbolic`).

Unlike most languages, these operators do **not** use truthiness. Instead, they branch based on whether the left-hand side is **passing** or **failing**:

* A non-union value is considered **passing**.
> TODO: The above isn't quite right. A non-union value is default to passing, but it's more complex than that.
* A union value is **passing** when its runtime tag is in the union's pass region (`tag >= fail_count`) and **failing** otherwise.

**`a || b`**

* **Result type:** all of `b`'s states (pass and fail), plus `a`'s pass states.
* **Runtime:** if `a` is passing, the result is `a`'s pass value and `b` is not evaluated; otherwise the result is `b`.

**`a && b`**

* **Result type:** all of `b`'s states (pass and fail), plus `a`'s fail states.
* **Runtime:** if `a` is failing, the result is `a`'s failing value and `b` is not evaluated; otherwise the result is `b`.

Example:

```warble
let data = 42 || ""; // type <integer, string>, value is 42
```

##### Union Functions (`return` / `yield`)

Warble functions do not explicitly declare union return types. Instead, the compiler infers a union return type automatically when the function contains union-producing control flow.

A function is a **union function** if it contains any of the following:

* A `yield` statement.
* A `return` or `yield` statement augmented with `async`, `pass`, or `fail`.

A function with only plain `return` statements is a normal function: its explicit returns must all resolve to a single type.

Any function that contains a `yield` statement is automatically a **generator function**.

Any function that contains an `async`-augmented `return` or `yield` is an **async function**.

For an async function, the compiler constructs a **promise union type** by taking the inferred union from its `return`/`yield` arms and adding `unresolved` and `detached` as additional fail arms (deduplicated if already present).

Both `return` and `yield` may be augmented with the keywords `async`, `pass`, and `fail`:

* `async` may appear at most once and must come first.
* `pass` and `fail` are mutually exclusive.
* `pass`/`fail` may appear without `async`, or alongside `async`.

Examples:

```warble
return pass i32(42);
return fail "Error message!";
return async pass value;
yield async fail errorValue;
```

If any `return` or `yield` in a function uses `pass` or `fail`, then all `return` and `yield` statements in that function must also use exactly one of `pass` or `fail`. Mixing `return expr;` with `return fail expr;` in the same function is a compile-time error.

If a function is an async function (contains any `async`-augmented `return`/`yield`), then all `return` and `yield` statements in that function must be `async`-augmented. Mixing `return async ...` with a non-async `return`/`yield` in the same function is a compile-time error.

The union returned by a union function is constructed from the set of types produced by its `return` and `yield` statements. Arms are deduplicated within their category (pass vs fail). If the same type is produced as both `pass` and `fail`, it appears twice in the union's arm list: once as a passing arm and once as a failing arm.

##### Promises and Generators (Union Patterns)

Promises and generators are not distinct types; they are common patterns of union:

* A **generator** is a union that includes the compiler-defined symbol `exhausted` as one of its fail arms. `for` loops treat `exhausted` as the iteration-termination state.
* A **promise** is a union that includes the compiler-defined symbols `unresolved` and `detached` as fail arms. `unresolved` means "not complete yet". `detached` means "the owning future has been dropped; completion results will be discarded".

`exhausted`, `unresolved`, and `detached` are classified as **fail** states. When a union is in one of these states, its value slot is not meaningful and must not be accessed.

In an async function, the promise union is produced asynchronously. The call returns a `future` handle (§4.2.4) that designates the promise union in an async frame. The `await` operator consumes a `future` and waits until its promise is complete.

##### Limits

Unions have a hard limit of $2^{16}-1$ total arms (65535). The type tag is one byte when there are 256 or fewer arms; otherwise it is two bytes.

#### 4.2.3 Conjunction, Disjunction, and Negation

Warble uses three compile-time-only expression kinds to describe presence checks over trait symbols, function-valued symbols, and the marker symbols `null` and `undefined`:

* `Conjunction` — produced by infix `&`
* `Disjunction` — produced by infix `|`
* `Negation` — produced by prefix `!`

These are not runtime wrapper values. They are compile-time relationships between symbols that are invoked through constructor annotations (§3.1.5) to check whether an argument satisfies a set of required traits.

##### Mode Selection

The operators `&`, `|`, and `!` are overloaded between two broad modes:

* **Function-resolving mode:** If the operand (for `!`) or both operands (for `&` and `|`) resolve to functions after transparently following borrows, or are the marker symbols `null` / `undefined`, the compiler produces `Negation`, `Conjunction`, or `Disjunction` respectively.
* **Value mode:** Otherwise the compiler falls through to ordinary value-level behavior, such as bitwise/logical operators or union pass/fail manipulation, and lowers the operation to TAC as usual.

A `Borrow` operand is not special on its own; it is simply followed transparently. If the borrow designates a `Function`, the operator still enters function-resolving mode. Likewise, `null` and `undefined` participate directly without requiring a borrow, so `!null` produces a `Negation` whose operand points to the `null` symbol, and `undefined | add` produces a `Disjunction`.

##### Internal Representation

`Conjunction` and `Disjunction` store their operands directly in the symbol payload as `std::pair<uint32_t, uint32_t>` of (lhs symbol index, rhs symbol index). This makes them expression trees rather than flattened lists:

```warble
let requirement = add & sub & mul;
// First:  Conjunction(add, sub)
// Then:   Conjunction(Conjunction(add, sub), mul)
```

`Negation` is unary. Its payload stores a single `uint32_t` operand symbol index; the remaining payload bits are unused.

Unlike normal expressions, conjunctions, disjunctions, and negations do **not** generate TAC instructions. They are purely compile-time structures made of symbol-to-symbol links, and they may freely point to one another to form trees of arbitrary depth.

##### `any` as a Universal Conjunction Trait

The `any` trait is publicly exposed from the compiler-defined `"traits"` module. It is special in exactly one way: every symbol is considered to implement `any` by definition.

Because `any` is an ordinary imported trait rather than a keyword, an unannotated declaration does **not** imply `: any`. A declaration that omits its annotation simply skips the constructor-annotation pipeline step entirely (§3.1.5). Writing `: any` remains valid, but it is an explicit choice to invoke the imported `any` trait rather than a hidden default.

`any` exists mainly because conjunction syntax is binary. A bare annotation like `p: add` invokes `add` with `p`; it does **not** ask whether `p` has the `add` trait. Writing `p: any & add` forces conjunction mode, with `any` serving as the inert left-hand side and `add` as the real requirement.

##### Invocation and Presence Checking

When a conjunction or disjunction is used as a constructor annotation, the compiler invokes it through the pipeline operator like any other annotation:

```warble
import {any, add} from "traits" in compiler;

let value: any & add = expr;
// Initialized as: expr -> (any & add)
```

Invocation performs a **presence check**.

For a **conjunction**, every leaf in the tree must pass. For a **disjunction**, at least one top-level arm must pass. A **negation** inverts the result of its operand. The recursive rules are:

* A leaf must be a `Function`, a `Borrow` that resolves to a `Function`, or the marker symbol `null` or `undefined`.
* A conjunction succeeds only if both children succeed.
* A disjunction succeeds if either child succeeds.
* A negation succeeds if its operand fails, and fails if its operand succeeds.

The leaf check itself is identity-based. The compiler does **not** compare string spellings. It asks whether the argument has a child property named by that exact symbol.

For **object arguments**, this is a genuine child-property lookup: the compiler searches the object's declarations for an enum-keyed property whose symbol identity matches the trait symbol being checked. If the first such match is explicitly `undefined`, the lookup stops there and the trait is treated as not implemented.

For **non-object arguments** (built-in kinds such as integers, floats, strings, and so on), the compiler uses an internal static table that maps each kind to the set of symbols it satisfies. This table includes ordinary traits as well as marker-symbol requirements such as `null` and `undefined`, and it is likewise defined in terms of symbol identity rather than names. From the user's perspective the result is identical: the presence check either passes or fails.

Presence checks only test for **defined presence**. They do not inspect the matched property's truthiness, type, or signature. Any matching property whose value is defined counts as implemented, whether that value is `true`, `null`, a function, or something else entirely. A matching property whose value is explicitly `undefined` counts as an explicit "not implemented here" barrier and stops the search. Correctness is enforced later at the actual use site.

##### Result of Invocation

When a **conjunction** check passes, the compiler produces a symbol of kind `Intersection`.

An intersection is a simple wrapper around the argument's **true type**. Its payload stores two symbol indexes:

* the symbol index of the true type/value that was passed in, and
* the symbol index of the `Conjunction` that created it.

This makes metadata-oriented operations straightforward: the compiler can always recover both the underlying value and the exact constraint tree that was applied to it.

An `Intersection` always has the exact same runtime memory layout as its true type. It forwards all operations to that true type transparently. In other words, intersections are guaranteed to have zero runtime overhead: no extra tag, no wrapper allocation, and no distinct storage layout.

When a **disjunction** is invoked, the result is a kind `Union`, preserving the usual union semantics. This gives the language a clean symmetry: invoking a `Conjunction` produces an `Intersection`, and invoking a `Disjunction` produces a `Union`.

If a conjunction or disjunction check fails, the program is ill-typed at compile time.

##### Traits

Traits are public symbols from the standard-library `"traits"` pseudo-module in the `compiler` package. The module is implemented directly by the compiler and has no backing source file on disk. Each trait is itself a symbol of kind `Function`, and traits are matched by identity rather than by spelling.

Implementing a trait on an object means declaring a property whose key is an enum literal containing the exact trait symbol:

```warble
import {add} from "traits" in compiler;

let my_type = {
  public <add>(rhs) { return /* ... */; },
};
```

This is distinct from declaring a normal property named `add`:

```warble
public add(rhs) { /* ... */ }   // named by the identifier "add"
public <add>(rhs) { /* ... */ } // named by the trait symbol `add`
```

Import aliases preserve identity:

```warble
import {add as my_add} from "traits" in compiler;

let same = {
  public <my_add>(rhs) { return /* ... */; },
};
```

Marker traits are traits whose payload is irrelevant. A type implements a marker trait simply by declaring a property keyed by that trait symbol:

```warble
import {integral} from "traits" in compiler;

let my_int_type = {
  <integral> = true,
};
```

The standard library may also publicly expose composite requirements built from conjunctions and disjunctions:

```warble
// conceptually, inside the standard library:
public const numeric = any & (integral | floating);
public const arithmetic = any & add & sub & mul & div;
```

##### Nesting, Precedence, and Normalization

Conjunctions and disjunctions nest freely:

```warble
import {any, add, floating, integral} from "traits" in compiler;

let fn = (p: any & add & (floating | integral)) { /* ... */ };
```

This requires `p` to satisfy `add`, and to satisfy at least one of `floating` or `integral`.

`&` binds tighter than `|`, so parentheses are required when embedding a disjunction inside a conjunction. Without parentheses, `add & floating | integral` parses as `(add & floating) | integral`, which is a different top-level condition.

#### 4.2.4 Future

A **future** is a primitive, compiler-generated type used to represent an in-flight async function call.

In the compiler's internal representation, a future value is represented as a symbol of kind `Future`.

Representation:

* A future value is a pointer-sized memory address (typically 8 bytes).
* The address points to a **promise union** stored at the beginning of a heap-allocated async frame.
* Because the promise union begins at offset 0 of the async frame, the future's address is also the base address of the async frame.

Semantics:

* A future is an **owning handle** for its async frame.
* Futures have **unique ownership**: they cannot be copied, but they may be moved.
* Futures are typed by the async function they correspond to (not by the promise union's resolved value type). This gives the compiler static knowledge of the frame layout, enabling cleanup without dynamic dispatch.

Dropping a future:

* If the promise tag is no longer `unresolved`, the future destroys the async frame immediately.
* Otherwise, the future attempts to detach by atomically compare-exchanging the tag from `unresolved` to `detached`.
  * If the compare-exchange succeeds, the async task becomes responsible for cleanup when it eventually completes.
  * If the compare-exchange fails because the task completed concurrently, the future destroys the async frame immediately.

The only way to extract the result from a future is `await` (§5.2.1). `await` forwards to the underlying promise union and consumes the future handle.

#### 4.2.5 Unique

A **unique** is an owning reference with unique ownership, similar to `std::unique_ptr<T>`.

In the compiler's internal representation, a unique owning reference is represented as a symbol of kind `Unique`.

Representation:

* A unique value is pointer-sized (typically 8 bytes).
* It designates a single heap allocation containing a value of type `T`.
* Unique owning references do not carry a runtime size; `sizeof(T)` is a compile-time constant.

Semantics:

* A unique has **unique ownership**: it cannot be copied, but it may be moved.
* A unique is **non-empty**: it always designates an allocation. To represent an empty state, use an optional union `!null | unique<T>`.
* Using a unique to access members or elements forwards to the owned value (conceptually via an implicit borrow of the owned storage).

Dropping a unique:

* Dropping a unique destroys the owned value and frees its allocation.
* The compiler knows the deallocation size as `sizeof(T)` and passes that size to the heap allocator (§9.5).

#### 4.2.6 Shared

A **shared** is an owning reference with shared ownership, similar to `std::shared_ptr<T>`.

In the compiler's internal representation, a shared owning reference is represented as a symbol of kind `Shared`.

Representation:

* A shared value is pointer-sized (typically 8 bytes).
* A shared allocation contains a header followed immediately by the `T` object.
* The allocation size is a compile-time constant: `sizeof(shared_header) + sizeof(T)`.
* The header contains:
  * an atomic strong reference counter (`strong_count`), and
  * an atomic weak reference counter (`weak_count`).

The shared value designates the `T` object (not the header). The header is located at a fixed negative offset from the `T` address. This layout is compiler-defined but fixed for a target.

Semantics:

* A shared has **shared ownership**: it may be copied.
* Copying a shared atomically increments `strong_count`.
* Dropping a shared atomically decrements `strong_count`.
* A shared is **non-empty**: it always designates an allocation. To represent an empty state, use an optional union `!null | shared<T>`.

Finalization and deallocation:

* When `strong_count` transitions to 0, the `T` object is destroyed exactly once.
* The allocation remains alive as long as `weak_count > 0`.
* When `weak_count` transitions to 0 (and `strong_count` is already 0), the allocation (header + storage) is freed.

Note: the exact initial values and the sequencing between destroying `T` and releasing the allocation follow the conventional weak-pointer control-block design. The intent is that weak references can observe liveness and attempt to acquire shared ownership without risking use-after-free.

#### 4.2.7 Weak

A **weak** is a non-owning observer handle associated with a `shared<T>` allocation, similar to `std::weak_ptr<T>`.

In the compiler's internal representation, a weak reference is represented as a symbol of kind `Weak`.

Representation:

* A weak value is pointer-sized (typically 8 bytes).
* A weak value designates the shared allocation's header/control block.

Semantics:

* A weak may be copied.
* Copying a weak atomically increments `weak_count`.
* Dropping a weak atomically decrements `weak_count`.
* A weak does not provide direct access to `T`. The only way to obtain access is to attempt to upgrade it to a `shared<T>`.

Upgrading (locking):

* Upgrading a weak produces `!null | shared<T>`.
* If the `T` object is already destroyed (`strong_count == 0`), the result is `null`.
* Otherwise, upgrading atomically increments `strong_count` and returns a `shared<T>` designating the `T` object.

#### 4.2.8 Buffer

A **buffer** is an owning reference to a dynamically-sized heap allocation.

In the compiler's internal representation, a buffer owning reference is represented as a symbol of kind `Buffer`.

Representation:

* A buffer value is 16 bytes: an address plus an 8-byte size (`size_bytes`).
* The allocation contains `size_bytes` logically-addressable bytes.
* The buffer's stored `size_bytes` is the deallocation size passed to the heap allocator (§9.5).
* The buffer's address is never 0. (The address is not observable as a raw value; this invariant exists to support optimizations such as `!null | buffer`.)

Semantics:

* A buffer has **unique ownership**: it cannot be copied, but it may be moved.
* A buffer is **non-empty**: it always designates an allocation. To represent an empty state, use an optional union `!null | buffer`.
* A buffer's designated allocation is fixed for the lifetime of the buffer value (it is not retargetable).
Operations that conceptually "resize" storage therefore produce a new buffer value. Code that needs to represent "no allocation yet" or "may replace the allocation" uses an optional buffer (`!null | buffer`) and replaces the union value as needed.

The standard library uses this pattern for containers such as `vector` and `string`: their internal storage is represented as an optional buffer so they can be empty and can grow/shrink by rebuilding that optional buffer.

Warble provides no way to extract a raw address from a buffer. All interaction with buffer contents occurs through compiler-defined operations that preserve bounds safety.

#### 4.2.9 View

A **view** is a non-owning, dynamically-sized reference to a contiguous region of memory.

In the compiler's internal representation, a view is represented as a symbol of kind `View`.

Representation:

* A view value is 16 bytes: an address plus an 8-byte size (`size_bytes`).
* A view does not own storage; it does not free memory when dropped.
* A view's address is never 0, even when `size_bytes == 0`.

Semantics:

* A view is non-owning, and therefore must obey non-escaping rules similar to borrows.
* A view may be created from an owning reference (such as `buffer`, `unique<T>`, or `shared<T>`) or from other views.
* Warble provides no way to extract a raw address from a view.

##### View stability (no retargeting while a view is live)

In addition to the general non-escaping rule, the compiler enforces a *stability* rule for views:

* A view must not outlive the stability of the region it designates.
* In particular, if a view is derived (directly or indirectly) from an *optional buffer slot* (`!null | buffer`), then the underlying slot must not be replaced (retargeted) for the lifetime of the view.

To enforce this, the compiler performs a conservative analysis based on a per-function **retarget set**:

* A function's retarget set is the set of optional-buffer slots (including fields/paths) whose value the function may replace, either directly or transitively through calls.
* While a view derived from a particular optional-buffer slot is live, it is a compile-time error to perform any operation that the compiler cannot prove does not replace that slot.

This rule may forbid calls that are *logically* safe but not provably safe under the compiler's analysis; this is permitted.

##### Optional reference values (`!null | ...`)

Unique, shared, weak, future, buffer, and view values are non-empty primitives. The conventional way to represent an "optional reference" is to use a union with a failing `null` arm:

* `!null | unique<T>`
* `!null | shared<T>`
* `!null | weak<T>`
* `!null | future<F>`
* `!null | buffer<T>`
* `!null | view<T>`

Such unions typically arise from union-producing control flow (for example, `return pass ref` on one path and `return fail null` on another).

##### Automatic destruction and leaks

These reference primitives are designed to make "forgot to free" a non-problem in Warble: dropping an owning reference deterministically triggers destruction and deallocation.

It is still possible to exhaust memory in safe Warble code (for example, by growing a container without bound). Additionally, cyclic graphs built purely out of `shared<T>` may keep memory alive indefinitely; Warble does not attempt to provide general cycle collection.

#### 4.2.10 Module

In Warble, a **module** represents a single imported compilation unit. A module normally originates from a Warble source file, but it may also originate from another supported source representation or be generated as a compiler-defined pseudo-module. For every module-producing import, exactly one corresponding module object is created—no matter how many times its source is imported. The module acts as the root scope and primary container for all information defined within that unit.

Imports of data resources, such as JSON, plain text, and octet streams, instead produce literal values directly (§10.3.1). They do not create module objects.

##### Module Structure and Data Layout

Modules store extensive metadata required by the compiler, debugger, and runtime. Each module includes the following structures:

* **Symbol Table**
  The symbol table is stored in a columnar (struct-of-arrays) format rather than an array-of-structs. Each symbol's properties are stored as separate columns of data. Symbols are accessed exclusively via 32-bit indexes rather than pointers. Even constructs like symbol references and lookups internally resolve to these 32-bit symbol indexes. This design ensures memory compactness, cache efficiency, and simplified symbol management.

* **Data Buffer**
  The module stores a single per-module data buffer used to hold literal payloads. It stores UTF-32 text (for identifiers and string literals), sequences of 32-bit symbol indexes (for enum literals), and sequences of 32-bit limbs (for numeric literals). Literal symbols reference slices of this shared buffer, which improves locality and simplifies module storage.

* **Source Mapping Information**
  To support debugging, error reporting, and source reconstruction, the module maintains precise source mapping data. This consists of two tightly-coupled buffers:

  * **Tokens Buffer**: An array of token entries representing the lexed source code. Each entry identifies the token kind and also encodes its width (in characters), enabling faithful source reconstruction and precise character ranges for diagnostics and highlighting.

  Each symbol in the symbol table includes source mapping references that index into this buffer, enabling precise location information retrieval.

* **Lines Table**
  A module also maintains an array of 32-bit indexes called the "lines table", containing the index for each newline character (`\n`) in both the original source text and in the tokens buffer. This table enables efficient binary search operations to determine line and column information, essential for readable diagnostics and source code display.

##### Static Allocation and Memory

For self-contained executable output, all module data described above are statically allocated and embedded directly in the executable's data pages. When running a distributed `.wblp`, the corresponding package data is mapped from the program artifact as read-only pages (§10.2.1). Both representations avoid dynamic allocation for module metadata at runtime.

Additionally, the module object may contain user-defined top-level declarations. To accommodate these declarations, the compiler reserves a dedicated static memory block for each module. Each top-level declaration is assigned a specific slot within this memory block, analogous to how a function call uses a stack frame for its local variables.

#### 4.2.11 Symbol

Symbols are fundamental building blocks of Warble's type and runtime systems. Every value in Warble, whether it's a literal, an object, a function, or any other entity, is represented internally by a **symbol**. In practice, a symbol is simply a 32‑bit index into a module's columnar symbol table. Each column stores one property (such as the kind or name) for all symbols. Users do not manipulate these columns directly; instead, they obtain a symbol index and query properties through compiler-provided functions.

##### Symbol Structure and Properties

Because a symbol is just an index, each property lives in its own column and is accessed through compiler-defined helpers. The core columns are:

* `kindof(sym)` – an 8-bit **kind** ID (stored in a standalone `kinds` column). This is the primary classification of a symbol.
* `flagsof(sym)` – a 64-bit bitset of flags (modifiers, size hints, etc).
* `payloadof(sym)` – a 64-bit typeless payload interpreted according to the symbol's kind (immediate values, packed indexes, pointers, etc).
* `offsetof(sym)` – a 32-bit byte offset used for runtime memory layout.
* `parentof(sym)` – the parent symbol index.
* `nameof(sym)` – a symbol index naming this symbol (typically a `String` or `Enum` symbol), or `0` for anonymous symbols.
* `tokenof(sym)` – the token index where the symbol begins, used for source mapping.

##### Symbol Creation

Symbols are primarily produced by expressions in Warble. Each expression, no matter how simple or complex, generates exactly one symbol. Literals, arithmetic operations, function calls, and other constructs all yield symbols upon evaluation:

```warble
let a = 42; // creates a symbol representing the literal '42'
let b = a + 1; // creates symbols for 'a', '1', and the result of '+'
```

Symbols created by expressions are temporary and anonymous by default. To preserve a symbol beyond its immediate expression, it must be named explicitly through a declaration:

```warble
let namedValue = 100; // assigns the symbol for '100' a name
```

##### Symbol Addressing and Lookup

Every symbol has the capability to represent two addresses simultaneously:

* **Symbol address**: The offset into the module's symbol table, calculated from the symbol's index. Every symbol has a symbol address.
* **Value address**: A byte offset relative to some enclosing context (such as a function's stack frame or a module's static memory block), stored in the symbol's `offsetof` column.

For example, `const i = 42;` inside a function is represented by a symbol of kind `Integer` with its offset column set to the byte displacement from the enclosing function. This allows the runtime value address to be calculated as a displacement from `RSP`. But the symbol also has a symbol address—the index that leads to the entry in the symbol table where the kind, flags, name, and other metadata can be read. Symbol table data is embedded into the compiled binary as read-only data, so symbol addresses are available at runtime.

A symbol flagged as `Symbolic` only has a symbol address. It does not have a value address. Its offset column is unused. Any operation that requires a value address is a compile-time error.

Warble utilizes symbols extensively for efficient address resolution through a two-phase lookup process:

* **Downward Resolution**: To access nested symbols, Warble sums the displacements of child symbols.
* **Upward Resolution**: Starting from a given symbol, Warble recursively sums parent displacements until reaching a context symbol (such as a module or function).

Addressing strategies depend on the context:

* **Module Symbols**: Utilize RIP-relative addressing for top-level variables.
* **Function Symbols**: Utilize RSP-relative addressing for local variables.

##### Reflection and Runtime Access

Users access symbol metadata at runtime through the symbolic borrow operator `$` (§4.2.1). The expression `$x` produces a kind `Borrow` flagged `Symbolic`, designating the symbol table entry for `x`:

```warble
let sym = $namedValue;
print(nameof(sym)); // Prints "namedValue"
print(kindof(sym)); // Prints the kind of namedValue
```

Because a symbolic borrow carries no value address, it is purely a handle to symbol metadata. Reflection provides a powerful, dynamic interface for debugging, logging, and runtime type introspection.

##### Type-Checking and Identity Operators

Warble offers powerful type-checking operators leveraging symbols' structural metadata:

* **`is`**: Verifies structural equivalence between symbols.

  ```warble
  when (dog1) is (dog2) { /* structurally identical */ }
  ```

* **`has`**: Verifies that a symbol structurally includes required properties or methods.

  ```warble
  when (socket) has ({ send(()){}, recv(()){} }) { /* satisfies the interface */ }
  ```

* **`from`**: Checks provenance, confirming if a value originates from a particular constructor.

  ```warble
  when (cat) from (Cat) { /* cat was created by Cat constructor */ }
  ```

##### Object-Oriented Programming via Symbols

Warble's object-oriented system is fully symbol-based:

* Constructor functions define object structures.
* Spread (`...`) syntax supports composition by marking child symbols with the `Spread` flag.
* The four visibility categories enforce encapsulation at compile-time. Explicit modifiers set the `Private`, `Protected`, or `Public` flag; the absence of these flags selects default visibility.
* Overriding methods rely on symbol shadowing. To call an overridden implementation, reference the parent symbol directly.

##### Performance and Memory Considerations

Warble's columnar internal symbol layout provides excellent memory locality and efficiency. Rather than pretending a symbol is a contiguous struct, Warble exposes its columnar nature directly through the accessor functions above. Symbols are lightweight indexes, and all property lookups go through these compiler‑defined helpers. This straightforward model keeps memory compact while still allowing high‑level reflection and analysis.

This columnar design allows Warble symbols to scale linearly with the number of program operations, ensuring predictable memory usage even in large codebases.

Symbols thus form the backbone of Warble's powerful and expressive type system, providing efficient representation, strong type guarantees, flexible reflection capabilities, and performance-oriented internal design.

##### Symbol Columns

###### Flags

One of the symbol columns is a 64 bit bitset of flags. Every flag has a specific meaning and describes how the symbol should be used.

- Size8, Size16, Size32, Size64, Size128, Size256, Size512: Size-class flags used for layout and lowering.
- Extended: Marks an extended property in an object literal; lookups can transparently pass through it.
- Spread: Marks a symbol spread into another using the `...` operator.
- Import: References a symbol from another module.
- Private / Protected / Public: Explicit visibility flags. When none are set, the declaration has default visibility (§3.1).
- Static / Mut / Const / Let: Other declaration modifiers.
- Async / Generator / Varied: Function behavior flags.
- Returned / Captured / Parameter / ParameterPack: Function-structure flags.
- Impure / Used / Inline / Immediate / Internal / Accumulator: Miscellaneous analysis and lowering flags.
- Comtime / Runtime: Compile-time vs. runtime knowledge.
- NonZero / NonMax: Optimization hints.
- Symbolic: Symbol only has a symbol address, no value address. Its offset column is unused. Using it as a runtime value (any operation that requires a value address) is a compile-time error. See §4.2.1 for how borrows use this flag, and §4.2.3 for compile-time-only conjunction/disjunction/negation expressions.
- Halts: Indicates a function is proven to halt.
- Topic: Indicates that this symbol is a topic and is accessible via `this` or `that`.
- String-literal provenance flags (names unsettled): Can identify a Tuple produced by interpolation or multiline string syntax (§4.1.5).

###### Kinds

Every symbol has a standalone 8-bit `kinds` column storing its **kind**. Kind names are written in PascalCase.

Core kinds:

- Undefined, Unresolved, Null, Maximum, Minimum, Readonly
- Raw, Boolean, Character, Integer, Float
- Borrow, Unique, Shared, Weak, Future, Buffer, View
- Identifier, String, Enum, Union, Intersection, Conjunction, Disjunction, Negation
- Array, Tuple, Object, Range, Sequence
- Phi, Function, Module, Label

Statement kinds:

- Do, Error, If, ElseIf, Else, When
- For, Repeat, While, RepeatWhile
- Is, Has, From, Default
- Register, Import

The CFG block kinds are mostly treated as the same. Their payload typically encodes a contiguous slice of child symbols (in preorder) for everything declared in the block. This does not necessarily mean their lifetime begins in the block; that is determined by their constructor and destructor instructions. It is possible for the constructor instruction to be deferred into a different block. Blocks are used as operands for jump instructions.

###### Payloads

Symbols have a `payloads` column, which is a 64-bit piece of data. The exact interpretation of the payload depends on the symbol's kind (and sometimes its flags).

Common payload encodings (in terms of C++ types):

- Boolean: `bool`.
- Character: `char32_t`.
- Integer: `std::pair<uint32_t, uint32_t>` of (data slice start, limb count).
- Float: `std::pair<uint32_t, uint32_t>` of (data slice start, limb count). The referenced slice stores significand limbs followed by two exponent limbs.
- Borrow: `std::pair<uint32_t, uint32_t>` of (dependency module index, symbol index). The flag (`Const`, `Mut`, or `Symbolic`) determines the borrow variant.
- Identifier / String / Enum: `std::pair<uint32_t, uint32_t>` of (data slice start, slice length).
- Union: `std::tuple<uint32_t, uint32_t, uint16_t, uint16_t>` containing a data slice plus 16-bit counts (including `fail_count`).
- Intersection: `std::pair<uint32_t, uint32_t>` of (true type symbol index, conjunction symbol index).
- Conjunction / Disjunction: `std::pair<uint32_t, uint32_t>` of (lhs symbol index, rhs symbol index).
- Negation: a single `uint32_t` operand symbol index; remaining payload bits unused.
- Label: `std::pair<uint32_t, uint32_t>` of (instruction start index, length).
- Array / Tuple / Object / Function: `std::pair<uint32_t, uint32_t>` of (symbol slice start index, length).
- Range: `std::pair<uint32_t, uint32_t>` of (start symbol index, end symbol index).
- Module: a `compiler::program::Module*` during compilation.

### 4.3 Union Mechanics

This section provides a detailed explanation of how unions are created, manipulated, and represented in memory. Unions in Warble are conceptually straightforward as tagged unions, and Warble provides several powerful and ergonomic operators for working with them, ensuring both expressive power and performance efficiency.

#### 4.3.1 Creation (`||`, `&&`, `return`, `yield`)

Unions in Warble are created through expressions or by union-returning control flow. The main ways unions arise are:

In this section, notation like `A | B` is used descriptively to talk about union arms. It does not mean that the surface `|` operator constructs a symbolic union.

**Function-mode `|` and `!` are separate:**

When operands resolve to functions, `|` produces a `Disjunction` and `!` produces a `Negation` (§4.2.3). Those are compile-time presence-check expressions, not runtime unions.

**Value-Level Union Operators (`||`, `&&`):**

Both `||` and `&&` are value-level union operators. They produce a union that holds a value (not flagged `Symbolic`) and short-circuit based on whether the left-hand side is passing or failing (rather than on truthiness).

* `a || b` returns `a` (without evaluating `b`) when `a` is passing; otherwise it returns `b`.
* `a && b` returns `a` (without evaluating `b`) when `a` is failing; otherwise it returns `b`.

The resulting union type always includes all of the right-hand side's states, plus either the left-hand side's pass states (`||`) or fail states (`&&`).

A non-union value is treated as a union with a single passing arm for the purposes of `||` and `&&`. This is a semantic model; the compiler is expected to optimize the "single-arm union" case by eliding any runtime tag, since the active arm is statically known.

**Pass/Fail flip (`!`):**

Warble defines the unary prefix operator `!` as a built-in **union operator** that flips pass vs. fail classification.

This is the value-level meaning of `!`. When the operand resolves to a function, `!` instead produces a kind `Negation` as described in §4.2.3.

* If `x` is a non-union value of type `T` (treated as a single passing arm), then `!x` is a single failing arm of type `T`.
* If `x` is a union value, then `!x` flips the category of every arm: passing arms become failing arms and failing arms become passing arms.

In this specification's type notation, a union arm prefixed with `!` denotes a failing arm. For example:

* `A | B` means "pass `A`, pass `B`".
* `!A | B` means "fail `A`, pass `B`".
* `!(A | B)` is equivalent to `!A | !B` (all arms flipped).

`!` is the primary way to explicitly communicate "this value is failing" in expression form.

Example:

```warble
let parse_int = ((text)) {
  if (can_parse_int(text)) {
    return pass parse_int(text);
  }
  return fail "not an int";
};

let a = parse_int("123") || 0;        // pass → holds 123
let b = parse_int("nope") || 0;       // fail → holds 0

let c = parse_int("123") && parse_int("456");  // pass → holds 456
let d = parse_int("nope") && parse_int("456"); // fail → holds "not an int" (RHS not evaluated)
```

**Union Functions (`return` / `yield`):**

Union-returning functions are formed by using `yield`, `async`, `pass`, or `fail` in `return`/`yield` statements. See section 4.2.2 Union for the surface syntax rules.

#### 4.3.2 Flattening

Warble automatically flattens nested unions, simplifying union handling and preventing overly complex type trees.

Example:

```warble
let nested = 1 || false || "Hello";
// Instead of <integer, <boolean, string>>, Warble flattens it to <integer, boolean, string>
```

Flattening occurs at compile-time, merging all potential union types into a single, flat union type.

#### 4.3.3 Type-Tag Layout

Every union stores a type tag alongside its data to identify which arm is currently active.

The total size of a union is determined as:

* The size of the largest possible arm type.
* Plus a tag (one byte when there are 256 or fewer arms; otherwise two bytes).

Unions have a hard limit of $2^{16}-1$ arms (65535).

When a union has exactly one arm, the compiler is expected to avoid materializing a runtime tag:

* A union with a single **passing** arm is equivalent to its non-union value type and needs no runtime tag.
* A union with a single **failing** arm has a compile-time-known failing classification; the compiler may treat its tag as a compile-time constant.

##### Pass/Fail Ordering

Unions created by union functions have their arms ordered so that all failing arms come first and all passing arms come after them.

Each union type has compile-time metadata that includes:

* `arm_count`: total number of arms.
* `fail_count`: number of failing arms (a prefix of the arm list).

If the current runtime tag is `tag`, then:

* The union is in a failing state when `tag < fail_count`.
* The union is in a passing state when `tag >= fail_count`.

The compiler-defined `unresolved` (promise) and `exhausted` (generator) states are classified as failing states.

This ordering is important, because it allows any union to be tested for pass/fail status by a single comparison.

##### Tag remapping for `!`

For a multi-arm union, `!` produces a new union type whose arm list is the old pass arms followed by the old fail arms (so failing arms remain a prefix).

Let:

* `n = arm_count`
* `f = fail_count`

Then the resulting union has `new_fail_count = n - f`, and the runtime tag is remapped by a simple rotation:

* if `tag < f` (was failing, becomes passing): `new_tag = tag + (n - f)`
* otherwise (was passing, becomes failing): `new_tag = tag - f`

This remapping preserves the active payload and keeps pass/fail testing as a single comparison.

#### 4.3.4 Operator forwarding and postfix question (`?`)

Warble provides a unary postfix operator `?` for producing a pass/fail union.

The only special behavior of `?` is that it introduces a control-flow split (a failing path and a passing path) at that point in the expression.

This operator is intentionally designed so that optional chaining is spelled as `?` followed by the normal operator token, not as a dedicated `?.` token. For example, `obj?.prop` is lexed as `obj` `?` `.` `prop`.

##### Operator forwarding on unions (tag dispatch / jump tables)

Many operators in Warble are *applied to* their left operand and are therefore subject to overload resolution and structural checking (for example member access `.` and calls `()`). Borrows and other reference-like types are specified in terms of forwarding; unions follow the same overall pattern.

In contrast, the union operators `||` and `&&` are built-in control operators defined directly in terms of pass/fail state; they are not overloadable and are not "applied to" their left operand in this dispatch sense.

When such an operation is applied to a **union** value, the compiler must account for the fact that the active arm is not known at compile-time. Conceptually, the operation is lowered as a dispatch on the union's runtime tag:

* For each arm type, select the appropriate member / overload / implementation for that arm.
* Generate a code region for each arm that performs the operation with full static type knowledge.
* Emit one indirect jump (or equivalent dispatch) up front, indexed by the runtime tag, to enter the correct region.
* Each region ends with a direct jump to a common join point.

Type rule:

* If the union has arms `A0 | A1 | ... | An` and the operation is well-typed on every arm, then the overall result type is the union of the per-arm result types.
* The compiler flattens the resulting union (§4.3.2).
* When the union has only a single arm, the compiler is expected to elide the runtime tag and treat the value equivalently to the non-union case.

Implementations typically use a compact jump table indexed by the union's tag, but any equivalent strategy is permitted.

For an unguarded operation on a union (for example `pet.speak()` where `pet` is a union), the operation must be well-typed for **every** arm of the union. If any arm does not support the operation (for example `null.speak()`), it is a compile-time error.

The postfix `?` operator is the primary mechanism for making such operations conditional on the union's pass/fail state by splitting evaluation into a failing path and a passing path.

##### 4.3.4.1 Standalone form: `x?`

The expression `x?` evaluates `x` and produces a union value `u` (a pass/fail union).

Overload hook:

* If the static type of `x` defines a member function `question` that accepts an empty tuple, then `x?` is lowered as a call to `x.question()`.
* The return type of `question()` must be a union type. Otherwise it is a compile-time error.

Default behavior (when there is no `question()` member):

* If `x` is already a union value, `x?` is the identity (it yields the same union).
* Otherwise, `x?` treats `x` as a union with a single passing arm.

Because a single passing arm does not require a runtime tag, `x?` on a non-union value is typically optimized to a no-op unless it is immediately followed by guarded postfix chaining.

##### 4.3.4.2 Guarded postfix chaining

Because `?` is a high-precedence postfix operator, it naturally composes with other high-precedence postfix operators (such as `.` member access or `()` call) using normal operator precedence and associativity.

In a postfix chain like `x?.member()` (lexed as `x` `?` `.` `member` `(` `)`), the compiler lowers `x?` into a pass/fail split:

* In the failing path, the expression stops and yields the failing union state.
* In the passing path, the remainder of the postfix chain is evaluated on the passing arms only.

No special fusion rules are required: the set of operations that occur in the passing path is determined entirely by the parsed expression tree.

Examples:

```warble
let name = user?.name;
let sound = animal?.bark();
```

Conceptually:

1. Evaluate `u = x?` (as specified above).
2. If `u` is failing, the rest of the postfix chain is skipped and `u` is yielded.
3. Otherwise, `u` is passing and the postfix chain continues, applying each postfix operator by union forwarding on the passing arms.

The result type is a union containing:

* all failing arms of `u`, plus
* the result states produced by applying the remainder of the postfix chain to the passing state(s) of `u`.

The failing arms of `u` appear as the prefix of the result union in the same order, so a failing `u` state can be forwarded as a failing result state without tag remapping.

The postfix-chain operations in the passing path must be well-typed for **every passing arm** of `u` after the fail arms are excluded. If any passing arm does not support the operation, it is a compile-time error.

This is what makes patterns like `pet?.speak()` usable when `pet` is `null || Cat || Dog`: the failing `null` arm short-circuits, and the `Cat` and `Dog` arms dispatch to their respective `speak()` implementations.

Illustrative lowering (conceptual):

```warble
let u = pet?;
if (is_failing(u)) {
  return u; // propagate fail state (e.g. null)
}

// passing: dispatch based on active arm
when (u)
from (Cat) { return pass this.speak(); }
from (Dog) { return pass this.speak(); }
```

This pseudo-code is illustrative only. Real lowering uses jump-table-style dispatch and may avoid materializing intermediate unions.

##### 4.3.4.3 Two-stage dispatch for `?` chaining

When `x` is a union that includes failing arms (for example `null || Cat || Dog`) and an operation is written as `x?.member` / `x?.member()` / `x?[index]` (lexed as `x` `?` `.` ...), the compiler typically performs two distinct dispatch steps:

1. A fast pass/fail split based on `fail_count`.
2. In the passing path only, an arm-dispatch jump table to apply the operation to each passing arm.

This is why `x.member()` may be ill-typed (because it would require generating code for failing arms like `null.member()`), while `x?.member()` is well-typed: the `?` causes the failing arms to take a separate path that does not attempt the operation.

After these steps, evaluation continues normally at the join point. Any subsequent lower-precedence operators (such as `&&` and `||`) operate on the resulting union value produced by the join point, using their usual union semantics (§4.3.1).

### 4.4 Type Inference & Compatibility

### 4.5 Conversions & Coercions

## 5 Expressions & Operators

### 5.1 Evaluation Order & Short-Circuiting

### 5.2 Built-in Operators

#### 5.2.1 Control-flow Unary Operators `await`, `expect`, `assume`

| Operator     | Operand requirement | Fast path                                            | Slow path                                                 | Result type |
| ------------ | ------------------- | ---------------------------------------------------- | --------------------------------------------------------- | ----------- |
| `await`      | a promise union (a union with `unresolved` and `detached` fail arms), or a `future` that forwards to such a promise | If not unresolved: returns the union with `unresolved` and `detached` removed. If the operand is a future, it is consumed and its frame is destroyed as part of this fast path. | Suspends the current thread while the promise tag is `unresolved`, repeatedly returning to the work queue between checks. If the operand is a future, it remains owned by the awaiting site and is destroyed once the await completes. | union without `unresolved`/`detached` |
| **`expect`** | a union value        | If passing: returns the union with all fail arms removed. | If failing: `return fail <fail-value>`                    | pass-only union |
| **`assume`** | a union value        | If passing: returns the union with all fail arms removed. | If failing: `panic <fail-value>`                          | pass-only union |

* All three are **prefix** verbs with the same precedence (just above unary
  `&` and `@`).

* Each may skip the remainder of the current statement: `await` can suspend,
  `expect` can early-return, `assume` can abort.

* `expect` is only legal inside a function body. Because its failure path performs an implicit `return fail`, using `expect` forces the enclosing function to use explicit `pass`/`fail` markers for any other `return` or `yield` statements.

* `assume` may be used anywhere (including module top-level). Its failure path uses `panic`, so it does not impose any restrictions on the surrounding function's return/yield forms.

* The compiler lowers `expect`/`assume` to:

  ```warble
  let __tmp = expr;
  if (is_failing(__tmp)) {
    // expect → return fail fail_value(__tmp);
    // assume → panic fail_value(__tmp);
  }
  let value = drop_fails(__tmp);
  ```

* Because `assume` aborts the program on failure, the compiler may treat the
  failing path as non-returning (for example by emitting an `unreachable` IR
  node), enabling additional optimization.

> **Guideline:** Default to `expect`.  Reach for `assume` only when recovery is
> impossible or not worthwhile (e.g. out-of-memory on a desktop program).

#### 5.2.2 Postfix Union Operator `?`

`?` is a unary postfix operator that produces a pass/fail union and introduces a control-flow split (fail vs pass) at that point in the expression.

* Standalone: `x?` yields a union view of `x` (identity for unions; a single passing arm for non-unions).
* Chaining: `x?.prop` and `x?.method()` short-circuit when `x?` is failing.

Full semantics (including the overload hook `question()`) are defined in §4.3.4.

#### 5.2.3 Mutable Borrow Operator `:`

Warble provides `:` as an additional way to produce a mutable borrow.

##### Binary member form: `lhs:name`

The binary form behaves like `.` member access, but instead of producing the ordinary member access result it produces a mutable borrow to the selected property.

```warble
obj:value += 1;
obj:method();
```

This form has the same high precedence as `.` and composes the same way with postfix operators. In particular, `obj:method()` parses as `(obj:method)()`.

##### Unary prefix form: `:name`

The unary prefix form produces a mutable borrow to a standalone binding in the current lexical scope:

```warble
:fn();
```

This form is conceptually similar to borrowing a property from an implicit object representing the current lexical scope, but no such object exists in the language.

Unlike the other prefix borrow operators, unary `:` binds tighter than the call operator. Therefore `:fn()` is always parsed as `(:fn)()`: the mutable borrow is formed first, and the resulting function value is then called. This is intentionally different from `*fn()`, which parses as `*(fn())` under the ordinary prefix/call precedence rules.

##### Mutability checks

Both forms obey the same rules as any other mutable borrow. They may pass through default bindings and `mut` bindings, but they are rejected when the access path crosses a `const` binding (§3.1.6). Producing the mutable borrow does not itself make a write legal; the eventual target of a mutating operator must still be `mut`.

### 5.3 Operator Overloading via Symbols

Every overloadable built-in operator in Warble corresponds to a **public trait symbol** from the standard-library `"traits"` module (see §14.1). When the compiler resolves an operation, it first checks whether the left-hand side has a child property whose key is that exact trait symbol written as an enum literal. If such a property exists and is callable, the compiler calls it instead of emitting the default instruction. This is Warble's operator overloading mechanism.

The same trait symbols may also be invoked directly as ordinary-looking function calls. When the callee is one of the compiler-known traits, the compiler recognizes the call specially and emits the corresponding TAC instruction instead of a generic `Call` instruction:

```warble
import {add, log10, sqrt} from "traits" in compiler;

const result = add(lhs, rhs); // lowers directly to Add
const scale = log10(value);   // lowers directly to Log10
const root = sqrt(value);     // lowers directly to Sqrt
```

This applies whether or not the trait corresponds to surface syntax. `add` has both `a + b` and `add(a, b)` spellings, while traits such as `sqrt`, `sin`, and `log10` are only reachable through call syntax.

For example, defining a method keyed `<add>` on an object overloads the `+` operator for instances of that object:

```warble
import {add, sub, mul, eq} from "traits" in compiler;

let Vec2(x: float, y: float) => {
  x,
  y,

  public <add> = rhs => Vec2(this.x + rhs.x, this.y + rhs.y),
  public <sub> = rhs => Vec2(this.x - rhs.x, this.y - rhs.y),
  public <mul> = rhs => Vec2(this.x * rhs.x, this.y * rhs.y), // component-wise
  public <eq> = rhs => this.x == rhs.x && this.y == rhs.y,
};

const a = Vec2(1.0, 2.0);
const b = Vec2(3.0, 4.0);
const c = a + b; // calls b -> a.<add> → Vec2(4.0, 6.0)
const same = a == b; // calls b -> a.<eq>
```

The method receives the right-hand operand as its argument. The property key must be the exact trait symbol associated with the operator: `add` for `+`, `sub` for `-`, `mul` for `*`, and so on. A normal method named `add` is unrelated; only the enum-keyed trait form participates in operator lookup. The full correspondence is defined by the public interface of `"traits"` (§14.1).

Only the left-hand side is consulted. There is no implicit symmetry: if `a + b` checks `a` for an `<add>` overload and finds none, the compiler does not fall back to checking `b`. The overload must be present on the LHS, or the operation resolves to the default instruction.

### 5.4 Call Forms (Pipeline `->` and Callable Literal Shorthand)

The foundation of function calling in Warble is the **pipeline operator** `->`. This binary operator invokes its right-hand side with its left-hand side as the argument:

```warble
arg -> func;           // calls func with arg
"Hello!" -> print;     // calls print with the String directly
```

Like any binary operator, `->` produces a result—the result of invoking the callable. The left-hand side is one whole argument, regardless of its type. A function may destructure that argument as part of its parameter declaration (§6.2), but the call itself does not unpack it.

```warble
let identity = x => x;
let sum = (a, b) => a + b;

let tup = (1, 2);
tup -> identity; // passes the tuple as a single value
tup -> sum;      // passes the same tuple; sum destructures it
```

#### Callable Literal Shorthand

Most literals in Warble are classified as **callable literals**. A callable literal can be placed directly adjacent to a callable value to form a function call, without writing the `->` operator explicitly. The literal is the complete argument:

```warble
print("Hello, World!");        // tuple literal
func{ y = 2, x = 1 };          // object literal
vector<i32>;                   // enum literal
process[data];                 // array literal
func'c';                       // character literal
func"Hello world";             // string literal
```

Numeric literals are also callable literals, but because digits can appear in identifiers, the shorthand form is written in the **opposite direction**—the number comes first:

```warble
42func;             // shorthand for 42 -> func
3.14process;        // shorthand for 3.14 -> process
```

Writing `func42` would be parsed as the single identifier `func42`, so the reversed direction is required.

**Keyword literals** (`true`, `false`, `null`, `undefined`, `maximum`, `minimum`, `readonly`) do not have a shorthand form of their own. They can be passed directly using the pipeline operator, or as elements of a structured literal:

```warble
null -> func;       // passes the null value itself
func(null);         // passes a one-element tuple containing null
```

#### Equivalence of Pipeline and Shorthand

The explicit and implicit call forms pass the same argument to the same overload-resolution procedure. The literal delimiters are part of the argument, not delimiters of a separate list of arguments.

```warble
func();                 // exactly equivalent to () -> func
func(1);                 // exactly equivalent to (1) -> func
func(1, 2);              // exactly equivalent to (1, 2) -> func
func[1, 2];              // exactly equivalent to [1, 2] -> func
func{ x = 1, y = 2 };    // exactly equivalent to { x = 1, y = 2 } -> func
func<T>;                 // exactly equivalent to <T> -> func
func"Hello";             // exactly equivalent to "Hello" -> func
42func;                  // exactly equivalent to 42 -> func
```

For example, `func((1, 2))` supplies a one-element tuple whose element is another tuple. It does not implicitly unpack either tuple. The function may explicitly destructure one or both levels.

## 6 Functions & Calling Convention

### 6.1 Function Declarations

All functions in Warble are first-class values declared using function literal syntax (see §4.1.11). There is no separate `fn` or `function` keyword. A function is simply a value assigned to a binding:

```warble
let add = ((a, b)) { return a + b; };
let greet = (name) => "Hello, {name}!";

let sum = add(1, 2);
let greeting = greet("Warble");
```

Both functions receive a tuple and explicitly destructure it. For a function that takes one whole value rather than a tuple, write a simple parameter declaration instead:

```warble
let greet_value = name => "Hello, {name}!";
let greeting = "Warble" -> greet_value;
```

Functions are called using the pipeline operator `->` or callable literal shorthand (see §5.4). A call is a binary operation with a callable and exactly one argument. Passing an empty tuple is still passing an argument.

Every call also supplies the callee's invisible context reference (§4.1.11). This implicit implementation detail allows access to the function's captures; it is not an additional user-visible parameter. The capability is determined by how the callee is accessed:

* Calling a function directly by name passes context immutably.
* Calling through an immutable borrow also passes context immutably.
* Calling through a mutable borrow (`*fn`, `:fn`, `obj:method`) passes context mutably.

If a function requires mutable context, an immutable call is a compile-time error. The caller must explicitly acknowledge the side effect by calling through a mutable borrow.

### 6.2 Explicit Parameter Patterns, Defaults, and Rest

A function has one declaration for its parameter. A plain declaration binds the entire incoming value. A destructuring declaration explicitly selects the form of that value and binds its elements or properties.

#### Plain Parameters

```warble
let identity = (value) { return value; };

identity(1, 2);       // value is the entire tuple (1, 2)
identity[1, 2];       // value is the entire array [1, 2]
42identity;           // value is the Integer 42
```

The declaration may include an annotation that constrains the argument or specifies how to initialize the parameter. An unused parameter can be named `_`. The declaration is mandatory; a function never has to guess whether its argument should be discarded or unpacked.

#### Destructuring-Typed Parameters

The parameter declaration supports all four structured literal kinds:

```warble
const byObject = ({ x, y }) {};     // requires an object argument
const byTuple  = ((a, b)) {};       // requires a tuple argument
const byArray  = ([a, b]) {};       // requires an array argument
const byEnum   = (<T>) {};          // requires an enum argument
const byEmpty  = (()) {};           // requires an empty tuple
```

The declared pattern, not the spelling of the call, determines the expected kind:

```warble
byObject{ x = 1, y = 2 };          // valid
byObject(1, 2);                     // error — a tuple is not an object

byTuple(10, 20);                    // valid
byArray[10, 20];                    // valid
byEnum<MyType>;                     // valid
byEmpty();                         // valid
```

Parameter bindings can be annotated and patterns may be nested. Each binding is initialized from the corresponding element or property (or an applicable default initializer), applying any annotation or permitted declaration modifiers.

Indexed parameter patterns map elements by position. All required elements must be present; default-initialized bindings can account for omitted elements, and a rest pattern can accept additional elements. Object parameter patterns map properties by name, independent of ordering, and may ignore additional properties. Rest patterns may collect those properties. A mismatch in kind, required element count, required property, or declaration constraint makes the overload ineligible.

The four destructuring kinds are deliberately distinguished, so the two overloads below can coexist:

```warble
let func = ((value)) { /* tuple overload */ };
let func = ([value]) { /* array overload */ };

func(1);         // tuple overload
func[1];         // array overload
```

#### Default Initializers

A binding in a parameter destructuring pattern may specify a default initializer with `=`. It supplies a value if the corresponding argument element is omitted. This does not make the entire function call optional or change the rule that the call always has one whole argument.

Parameter bindings are established and initialized in declaration order during invocation, so a later default expression can refer to an earlier initialized parameter binding. For example:

```warble
let fn = ((a, b = a)) {
  return (a, b);
};

fn(3);       // (3, 3): b is initialized from a
fn(3, 4);    // (3, 4): b is initialized from the supplied element
// fn();     // error: required element a is absent
```

The arrow form follows the same rules:

```warble
let fn = (a, b = a) => (a, b);
```

The two declarations of `a` and `b` are bindings produced from the single tuple argument, not separate arguments. A default expression is evaluated when its value is needed, in the function's parameter-initialization context. It cannot use a later, not-yet-visible binding or read its own uninitialized value. The exact treatment of an explicitly supplied `undefined` and defaults for the other structured pattern kinds remains to be specified.

#### Rest Declarations

A destructuring pattern may contain a **rest declaration**, written with `...`, which collects the remaining elements or properties of that structured argument into a new value of the same kind. It is part of the destructuring pattern, not a variadic list of independent function arguments.

```warble
let first = ((head, ...tail)) { return head; };
let array_first = ([head, ...tail]) { return head; };
let extract = ({ id, ...rest }) { return rest; };

first(1, 2, 3);                    // tail is (2, 3)
array_first[1, 2, 3];              // tail is [2, 3]
extract{ id = 1, x = 10, y = 20 }; // rest is { x = 10, y = 20 }
```

A tuple rest is a tuple; an array rest is an array; an enum rest is an enum; an object rest is an object. A single rest may appear at the end of each applicable destructuring pattern. It can collect zero elements, provided all other required declarations can be satisfied. The rest's contents and shape participate in specialization, just as the other bindings in the pattern do.

Arrow function literals follow precisely the same rules, without the outer parameter delimiters:

```warble
let first = (head, ...tail) => head;
let array_first = [head, ...tail] => head;
let extract = { id, ...rest } => rest;
```

### 6.3 Implicit vs. Explicit Calls

Warble provides two equivalent ways to invoke a callable with one argument:

* **Explicit (pipeline):** `arg -> func`.
* **Implicit (shorthand):** a callable literal adjacent to a callable, for example `func(arg1, arg2)`.

In the latter example, the argument is one tuple containing two elements. Both forms perform the same overload resolution. There is no separate automatic destructuring phase and no preference based on whether the argument is supplied explicitly or via literal shorthand.

For function values, the access path to the callee also determines the capability of the invisible context reference. `fn()` and `(&fn)()` call with immutable context, while `:fn()` and `(*fn)()` call with mutable context. All four calls supply an empty tuple as the explicit argument.

### 6.4 Overload Resolution

The compiler resolves a call using its one argument and the available definitions of the callable. It searches from the most recent definition backwards according to Warble's ordinary shadowing and overload rules (§3.1, §4.1.9). It selects a compatible definition whose parameter declaration can be initialized from the argument.

A simple parameter declaration considers the argument as a whole. A destructuring declaration considers the argument against the specified structured pattern and its constituent declarations, including whether an omitted element can be supplied by a default initializer. Neither has special priority over the other: they are alternative overload signatures subject to the ordinary lookup order.

```warble
let process = (value) { /* general fallback for any value */ };
let process = ((a, b)) { /* handles a two-element tuple */ };
let process = ([a, b]) { /* handles a two-element array */ };

process(1, 2);       // newest compatible tuple definition
process[1, 2];       // array definition
42process;           // general fallback
```

The same matching process applies to `arg -> process` with the equivalent argument.

#### Borrow-Constrained Parameter Matching

Parameters that require a borrow are expressed through the borrow constraint system. As with other constraints, the argument must satisfy the declaration at the point where it is matched, whether it is the whole argument or an element explicitly destructured from it.

In the absence of an explicit parameter operation that forms a borrow, a borrow constraint does not manufacture one implicitly. A mutable-borrow constraint requires mutable borrow capability; an immutable-borrow constraint can accept an immutable or a mutable borrow.

```warble
import {string} from "string" in compiler;
import {borrow} from "traits" in compiler;

let mutate = ((mut text: borrow & string)) { text += "!"; };
let print_it = ((text: borrow & string)) { print(text); };

mutate(*message);   // legal
print_it(&message); // legal
print_it(*message); // legal

mutate(message);    // error
print_it(message);  // error
```

These functions deliberately destructure a one-element tuple so the calls above use tuple shorthand. A function accepting the borrow directly can instead declare a plain parameter and be invoked via the pipeline:

```warble
let print_ref = (text: borrow & string) { print(text); };
&message -> print_ref;
```

### 6.5 Compile-Time Specialization

Functions in Warble are inherently specializable. An unannotated parameter can specialize for each distinct argument type encountered at call sites (see §4.1.11). For a destructuring parameter, the kinds, identities, and shapes involved in the pattern participate in establishing the specialization. Enum destructuring enables template-like patterns for passing type symbols explicitly:

```warble
let make = <T> => { element_type = T, data = [] };
let instance = make<i32>;   // specializes using the enum's element T
```

## 7 Statements & Control Flow

Warble's statements provide structured control flow, clearly and predictably managing how code executes. Statements include blocks, conditionals, loops, and jumps, each serving distinct roles in controlling program execution.

### 7.1 Block Statements

In Warble, a **block statement** groups multiple statements into a single, compound statement. Unlike many curly-brace languages, Warble explicitly distinguishes between **object literals** (using `{}`) and **scope blocks** (using `do {}`). This explicit differentiation prevents parsing ambiguity and enhances readability.

Warble block statements have these characteristics:

* They form an explicit scope boundary, introducing a new nested scope.
* Declarations inside a block are scoped to that block and inaccessible from outside.
* Blocks may contain any number of statements, including further nested blocks, declarations, expressions, and control-flow constructs.

#### 7.1.1 Scoped Block (`do`)

To explicitly define a scoped block in Warble, you must use the `do` keyword followed by curly braces:

```warble
do {
  let localValue = 42; // Scoped to this block
  print(localValue);     // Accessible here
}

print(localValue); // Error: `localValue` is out of scope
```

Unlike object literals (`{}`), `do {}` blocks do not produce values or data structures. They exist purely to create local scopes and organize code logically.

**Nested blocks** clearly manage inner scopes and shadow outer-scope variables:

```warble
let value = 1;

do {
  let value = 2;  // shadows outer `value`
  
  do {
    let value = 3; // shadows the previous block's `value`
    print(value);    // prints 3
  }
  
  print(value);      // prints 2
}

print(value);        // prints 1
```

This explicit scope management, combined with clearly defined shadowing behavior, ensures code clarity and maintainability.

### 7.2 Statement Functions

Warble provides a special construct known as a **statement function**, allowing statements to be directly embedded within expressions. This capability enhances expressiveness and conciseness, enabling a smooth integration between statements and expressions.

Statement functions automatically translate into **immediately-invoked function expressions (IIFEs)**. The compiler wraps your statement inside a function that is immediately invoked, making it behave just like any other expression, allowing its result to be assigned to a declaration or passed directly into other expressions.

#### 7.2.1 Syntax & Motivation

Any single Warble statement can appear in an expression context, such as on the right-hand side of a declaration. This is especially useful for conditionals, loops, and other control-flow constructs that you want to use directly within expressions:

```warble
let value = if (condition) {
  return 42;
} else {
  return 0;
};
```

The compiler interprets this as:

```warble
let value = [condition](()) {
  if (condition) {
    return 42;
  } else {
    return 0;
  }
}(); // Immediately invoked
```

Using a statement function makes your intent clear and concise, removing the need for explicit function wrapping.

#### 7.2.2 Return Rules & Type Consistency

Within a statement function, `return` statements indicate the expression's resulting value. All possible code paths must return a value of the same (or compatible) type. Warble enforces this at compile-time, ensuring safety and consistency:

```warble
// Valid: consistent return types
let result = if (x > 0) {
  return "Positive";
} else if (x < 0) {
  return "Negative";
} else {
  return "Zero";
};
```

However, some statements—like loops—do not inherently guarantee that a `return` is executed on every path. For these cases, you use the special `default` keyword at the end of the statement function to provide a fallback value:

```warble
let found = for v in (values) {
  if (v == target) {
    return true;
  }
} default false;
```

Here, the compiler effectively interprets this as:

```warble
let found = [values, target](()) {
  for v in (values) {
    if (v == target) {
      return true;
    }
  }
  return false; // From `default`
}();
```

**Note:** The `default` keyword used in this manner is exclusive to statement functions. You cannot use it with normal loops or other statements outside this context, as it wouldn't make semantic sense.

#### 7.2.3 Inlining & Zero-Cost Guarantee

Because statement functions are always immediately invoked and have no references stored anywhere, the compiler guarantees they will always be fully inlined. No actual function calls or runtime overhead occurs:

```warble
// This incurs no overhead; it's fully optimized:
let value = if (a) { return b; } else { return c; };
```

The function interpretation is purely conceptual—an abstraction for understanding control flow. The compiled program never creates a real callable function object. You can freely use statement functions without concern about performance.

Statement functions are syntactic sugar—convenience shorthand for constructs you could write explicitly as an immediately-invoked function. However, because Warble handles this optimization seamlessly, there's no reason to write such functions manually. Statement functions are particularly useful given Warble's omission of a traditional ternary operator. They provide a clear, expressive alternative:

```warble
let minValue = if (a < b) { return a; } else { return b; };
```

This construct neatly captures conditional logic within expression contexts, promoting clarity, consistency, and conciseness throughout Warble programs.

### 7.3 Conditional Statements

Conditional statements in Warble allow branching execution paths based on runtime conditions. Warble's primary conditional construct is the familiar `if` statement, optionally followed by an `else` branch.

#### 7.3.1 Branching (`if`, `else`)

The basic syntax of Warble's `if` statement resembles that of many traditional languages. The condition must be enclosed in parentheses, followed by a body, either inline or within curly braces (`{}`):

```warble
if (x > 0) {
  print("Positive");
} else {
  print("Not positive");
}
```

An inline form is also currently permitted:

```warble
if (condition) print("Condition met"); // Currently valid, though this may change
```

However, allowing inline bodies remains a design decision under consideration and may be disallowed in the future for clarity or stylistic reasons.

**Condition Topics (`this`)**

Each conditional arm that has a condition expression (an `if` or `else if` arm) introduces a new topic for the duration of that arm's body.

Within that arm's body, `this` refers to the value produced by evaluating the condition expression.

Unconditional `else` arms do not introduce a topic.

Example:

```warble
if (a || b) {
  // `this` is the union produced by `a || b`
  print(this);
} else {
  // `this` is not introduced by an unconditional `else` arm
  print("no match");
}
```

#### 7.3.2 Conditional Matching (`when`, `is`, `has`, `from`)

Warble supports **conditional matching** through the `when` statement.

In this form, the expression inside `when ( ... )` produces the subject value, and the subsequent `is`, `has`, or `from` clauses test that value. The first clause that passes executes its body. This integrates naturally with `else if`, `else when`, and `else`.

```warble
when (value)
is (i32) { print("Is i32"); }
has (i32) { print("Has i32"); }
else if (another_value > 0) {
  print("Another value is positive");
} else {
  print("No conditions met");
}
```

Unlike `when`, `if` keeps its traditional conditional role. After `if (condition)`, the parser expects a statement body, so forms such as `if (value) is (i32) {}` are syntax errors.

There is no dedicated fallback clause for conditional matching; use `else` when you want a catch-all.

`when` chains freely with the rest of the conditional family:

```warble
when (subject)
from (i32) {}
from (i64) {}
else if (condition) {}
else {}

if (condition) {}
else when (subject)
from (i32) {}
from (i64) {}
else {}
```

**Matching Clauses**

* **`is (pattern)`**: Matches by type or value, depending on the type of the tested value.
* **`has (pattern)`**: Matches based on the presence of required structure (properties, methods, or other constraints).
* **`from (pattern)`**: Matches based on provenance (for example, whether a value originates from a particular constructor).

Each matching clause introduces a topic for the duration of its body. In a clause body, `this` refers to the matched value produced by that clause. An unconditional `else` arm does not introduce a topic.

#### 7.3.3 Type-Validity Branching (`try`)

Warble includes a `try` statement for **type-validity branching**.

`try` is not related to exceptions or error catching; Warble does not use exceptions. Instead, `try` is a compile-time mechanism for selecting code based on whether an expression (or a block of code) is *semantically valid* under the type system.

Conceptually, every `try` desugars into an `if` whose condition is a compile-time constant (`true` or `false`). When the condition is `false`, the corresponding body is deleted, preventing invalid code from becoming part of the program.

**Two Forms**

1) **Expression form**: `try (expression) { ... }`

The compiler attempts to type-check the expression. If it is valid, the branch becomes `if (true) { ... }`. If it is not valid, the branch becomes `if (false) { ... }` and the body is deleted.

```warble
try (obj.method()) {
  obj.method();
} else {
  fallback_operation();
}
```

2) **Body-only form**: `try { ... }`

This form uses the validity of the body itself as the condition. One way to think about it is that the compiler checks whether the body *could* be type-checked as-if it were inside a separate compilation context, and uses the result as the `try` condition.

```warble
try {
  some_operation();
} else try {
  another_operation();
} else {
  fallback_operation();
}
```

**Chaining and Mixing with `if`**

Because `try` is an alternative spelling of an `if` with a compile-time-known condition, it composes naturally with other conditional arms:

* `else try` chains multiple mutually exclusive type-validity tests.
* `else if`, `else when`, and `else` work normally.

**What "Validity" Means**

Validity is determined by semantic/type checking of otherwise well-formed code. `try` can be used to guard operations that are syntactically correct but may be ill-typed, such as a member access that may not exist, or a call that may not be callable.

`try` does not suppress structural errors.

* **Syntax errors** are still errors.
* **Unresolved identifiers** are still errors.

For example, this still produces an error because `hi` does not resolve to any declaration:

```warble
try {
  hi;
} else {
  // ...
}
```

In contrast, an operation like `obj.property()` may be syntactically valid, yet semantically invalid if `obj` has no such member or the member is not callable; `try` turns that semantic failure into a compile-time `false` branch, deleting the body.

### 7.4 Loop Statements

Warble provides standard loop constructs familiar from other programming languages, enabling repeated execution of statements or expressions. Loops in Warble include `while`, `repeat ... while`, a powerful single-form `for` loop for concise iteration over iterables or ranges, and the module-level `tick` loop.

#### 7.4.1 While (`while`)

The `while` loop repeatedly evaluates a condition and executes its body as long as the condition remains true. Its syntax closely resembles the Warble `if` statement:

```warble
while (condition) {
  // loop body executes repeatedly while condition is true
}
```

The `while` body is a statement arm that introduces a topic. Within the loop body, `this` refers to the value produced by evaluating the condition expression for that iteration:

```warble
// The loop body can use `this` to refer to the condition value.
while (getNextItem()) {
  print(this);
}
```

This feature simplifies loops where the condition yields useful data. The loop continues until the condition returns a falsy value, ending the iteration.

#### 7.4.2 Repeat While (`repeat ... while`)

The `repeat ... while` loop executes its body at least once before evaluating its condition. Because the condition is checked **after** each iteration, there is no condition topic available within the body before the first execution. If the body needs access to the condition value, use `while`.

```warble
repeat {
  // This body always executes at least once
} while (condition)
```

A trailing semicolon after `while (condition)` is optional.

The loop continues as long as the condition remains true. Once the condition evaluates to false, iteration stops immediately.

#### 7.4.3 For (`for`)

Warble's `for` loop is specifically designed for concise iteration over ranges or iterables. Warble does **not** support a traditional C-style `for` loop with explicit initialization, condition, and increment expressions. Instead, it provides a simpler and more powerful syntax designed explicitly for iteration.

The general syntax is:

```warble
for declaration in (iterable) {
  // loop body
}
```

While this differs from many other languages, the intent is to make the structure of the loop header unambiguous. A `for` header is made of two distinct parts: a *declaration* and an *iterable expression*. The combined text `declaration in iterable` is **not** a legal expression in Warble, and `in` is **not** a binary operator. By keeping `declaration in` outside the parentheses, Warble avoids accidentally suggesting that the whole header is a single parenthesized expression.

Conceptually, evaluation proceeds as follows:

1. Evaluate the parenthesized expression to produce an iterable.
2. On each iteration, extract the next value from that iterable.
3. Use that value to initialize the declaration for that iteration.

* **Declaration**:
  Declares the loop variable. Because the loop header expects a declaration, the `let` keyword may be omitted. Loop variables are immutable unless declared with `mut`:

  ```warble
  for i in (0..10) {
    print(i);
  }
  ```

* **Iterable**:
  Any expression evaluating to an iterable structure (range, sequence, array, string, or user-defined iterable types). A sequence produces its values by invoking its callable with successive indices (§4.1.12).

Stepping (changing an iterable to skip values or reverse iteration) is intentionally not a syntactic feature. If you need a different step behavior, use library helpers that transform an iterable into a new iterable before passing it to `for`.

* **Multiple Iteration Variables**:
  You may declare multiple iteration variables simultaneously by separating each declaration-expression pair with commas:

  ```warble
  for a in (arrayA), b in (arrayB), c in (arrayC) {
    print(a, b, c);
  }
  ```

  The loop advances each iterable in lockstep. Iteration stops as soon as **any** of the iterables transitions to `exhausted`.

This flexible `for` loop design makes Warble iterations expressive, concise, and efficient, covering most common iteration patterns without the complexity of a traditional `for` loop syntax.

#### 7.4.4 Tick (`tick`)

The `tick` loop is a special loop form used for module-level scheduling.

Syntax:

```warble
tick {
  // body
}
```

Rules:

* A `tick` loop is a module-level scheduling construct, not a function-body loop. For now, it is restricted to the top level of a module; whether nested module-context `tick` loops should be permitted is unsettled.
* A module may contain multiple `tick` loops. Control flows forward: after a `tick` loop terminates, execution continues with the statements that follow it.
* A `tick` loop runs until it terminates via `break` or until the program is shutting down (in which case it terminates as if `break` had executed).
* Externally visible module-level declarations (`public` or `protected`) must appear before the first `tick` loop and be fully initialized before the first successful suspension.

Scheduling semantics:

* Each iteration begins by checking whether the loop should continue. If it should, the loop reaches an implicit **suspension point before executing the body**, including on the first arrival at the loop.
* Successful suspension completes the current module cycle after the required dependency checks. Upon resumption, execution continues into the body in the next cycle. The runtime may also immediately continue the same module to catch up (§13.2.6).
* If the loop is not entered, or is exited via `break`, execution proceeds into the following statements without an additional suspension; these statements are part of the current execution region (§13.2.4).

The `tick` loop is the primary surface syntax hook for the module scheduler described in §13.

### 7.5 Jump Statements (`break`, `continue`, `return`, `yield`, `panic`)

Jump statements alter the normal execution flow by abruptly transferring control to a different part of your program. Warble provides five types of jump statements: `break`, `continue`, `return`, `yield`, and `panic`. These statements behave similarly to those in many traditional languages but include some useful and distinctive features.

#### 7.5.1 Break & Continue (`break`, `continue`)

* **`break`** immediately terminates the nearest enclosing loop (`for`, `while`, or `repeat ... while`). Control transfers to the statement immediately following that loop.

* **`continue`** immediately skips the rest of the current loop iteration, jumping directly to evaluating the loop condition again and starting the next iteration if applicable.

Example of basic usage:

```warble
for let i in (0..10) {
  if (i == 5) break;     // Exits loop when i == 5
  if (i % 2 == 0) continue; // Skips even numbers
  print(i); // Prints odd numbers less than 5
}
```

**Stacked Break and Continue:**

Warble uniquely allows stacking of `break` and `continue` statements to directly exit multiple nested loops without extra logic:

```warble
for x in (0..10) {
  for y in (0..10) {
    if (condition_met(x, y)) break break; // Exits both loops immediately
  }
}
```

This is convenient, avoiding cumbersome solutions like flag variables to communicate loop termination between nested loops.

* You must not stack more `break` or `continue` keywords than there are loops. Doing so results in a compile-time error.
* `break` and `continue` keywords are only valid inside loops. Using them outside a loop context results in a compile-time error.
* Stacking applies only within a single function context. You cannot use them to exit loops defined in another function or a surrounding context.

**No Expressions Allowed:**

In Warble, neither `break` nor `continue` allows expressions (unlike some languages that permit a value to be returned from these keywords). They are simple, expressionless jump statements.

#### 7.5.2 Return (`return`)

The `return` keyword immediately terminates execution of the current function context and returns control to the caller. Optionally, a `return` may provide an expression whose value is returned to the caller:

```warble
let add((a, b)) {
  return a + b; // Returns the sum of `a` and `b`
};
```

* A function without an explicit `return` statement implicitly returns `undefined`. This behavior matches a function explicitly written as `return undefined;`.

**Multiple Returns (Structured Literals):**

Warble does not directly support multiple return values using the `return` keyword. However, you can easily emulate multiple return values using structured literals, like tuples or objects, without performance overhead:

```warble
let getCoordinates(()) {
  return (x, y, z); // Returns a tuple
};

let (x, y, z) = getCoordinates(); // Destructures the tuple
```

The compiler optimizes this pattern efficiently, ensuring no runtime overhead compared to traditional multi-return semantics.

**Consistent Return Types (non-union functions):**

For non-union functions, Warble requires all explicit `return` statements within a function to return the same type. Any mismatch results in a compile-time error:

```warble
// Error: Inconsistent return types
let example((a)) {
  if (a) return "string";
  return 42; // Compiler error due to type mismatch
};
```

**Union Returns (`return` modifiers):**

Union functions may use `return` to produce a union value by categorizing each returned arm as `pass` or `fail`, and optionally producing the result asynchronously using `async`.

Examples:

```warble
let getValue((condition)) {
  if (condition == "number") {
    return pass 42;
  } else if (condition == "string") {
    return pass "Warble";
  } else {
    return fail "Unknown condition";
  }
};
```

Rules:

* `async` must appear before `pass`/`fail` when present.
* `pass` and `fail` are mutually exclusive.
* If any return/yield in a function uses `pass` or `fail`, all return/yield statements in that function must use exactly one of them.

#### 7.5.3 Yield (`yield`)

The `yield` keyword is a control-flow statement, like `return`. It suspends a generator function and produces a value for the caller. Any function that contains a `yield` statement is a generator function.

Like `return`, `yield` may be augmented with `async`, `pass`, and `fail`:

```warble
yield pass value;
yield fail error;
yield async pass value;
```

When a generator is exhausted, its union tag transitions to `exhausted` (a failing-state arm). In the `exhausted` state, the union's value slot is not meaningful and must not be accessed.

#### 7.5.4 Panic (`panic`)

The `panic` keyword immediately aborts execution by producing an error message and exiting the program.

Like `return`, `panic` may optionally include an expression:

```warble
panic;
panic "unreachable";
```

Unlike `return` and `yield`, `panic` cannot be augmented with any keywords such as `async`, `pass`, or `fail`.

## 8 Objects & Composition

### 8.1 Object Literals & Property Declarations

### 8.2 Spread (`...`) & Shallow Copy

### 8.3 `this` Binding

Warble uses an internal compiler concept called the **topic stack** to track certain in-progress constructs while building IR.

Some expressions are **topic expressions**: when the compiler begins building such an expression it pushes a topic onto the stack, and when it finishes building that expression it pops that topic.

Users can access the topic stack only through two keywords:

* `this` resolves to the topic symbol at the top of the topic stack.
* `that` resolves to the topic symbol one below the top of the topic stack.

Internally, topics are stored as symbol indexes; `this`/`that` behave like identifier lookup, producing the corresponding topic symbol.

Errors:

* `this` is a compile-time error if the topic stack is empty.
* `that` is a compile-time error if the topic stack has fewer than two entries.

Topic expressions specified so far:

* **Object literals**: when the compiler begins building an object literal, it pushes the symbol index of that object literal onto the topic stack.
* **Statement arms**: each arm with a condition introduces a topic for the duration of that arm's body. This includes `if` / `else if` arms, `while` bodies (condition checked before entry), and conditional-matching clause bodies in `when` statements (`is`, `has`, `from`). Unconditional `else` arms do not introduce a topic.

These rules are what make `this` (and in nested cases, `that`) meaningful inside object literal bodies and inside statement arm bodies.

Topic capture across contexts:

* The topic stack is not shared across compilation contexts. In particular, a function body does not automatically inherit the surrounding topic stack.
* If a function needs to use `this`/`that` from the surrounding context (for example, a member function declared inside an object literal), it must capture them.
* If a function literal omits an explicit capture list (`[ ... ]`), it uses automatic capturing and can capture `this`/`that` simply by referencing them in its body.

Example:

```warble
let obj = {
  a = 1,

  // Implicitly captures `this`.
  get_a = (()) { return this.a; },

  // Explicitly captures `this`.
  get_a2 = [this](()) { return this.a; },

  // Does not capture anything; `this` is an error.
  get_a3 = [](()) { return this.a; },
};
```

### 8.4 Custom Property Resolution (operator overrides)

### 8.5 Function-Based "Constructors"

Warble has no `class`, `struct`, or `new` keyword. There is no built-in notion of a nominal type or a compiler-privileged constructor. Instead, Warble relies entirely on ordinary functions to produce structured values, using a pattern conventionally called a **constructor**.

A constructor is any function that returns a value of a particular shape. Nothing in the language distinguishes a constructor from any other function—the term is purely conventional, describing *how* a function is used rather than anything special about how it is defined:

```warble
// A simple constructor for a 2D point
let Point = { x, y } => { x, y };

const p: Point = { x = 1, y = 2 };   // calls: { x = 1, y = 2 } -> Point
const q = Point{ x = 3, y = 4 };     // same call via shorthand
const r = { x = 5, y = 6 } -> Point; // same call via explicit pipeline
```

Because a constructor is just a function, it participates in normal overload resolution. Multiple overloads can represent different ways to construct the same conceptual value:

```warble
let Color = (r, g, b) => { r, g, b };                    // from components
let Color = hex: u32 => { /* decompose hex */ };        // from a packed integer
let Color = name: string => { /* lookup */ };  // from a name
```

The three overloads are simply shadow declarations of the same name (§3.1 Shadowing and §4.1.9 backward lookup). Calling `Color` resolves to the appropriate overload based on the argument.

Constructors work identically everywhere a callable is valid: as standalone calls, as the target of a pipeline, or as a constructor annotation (§3.1.5). In each case the same single-argument overload resolution applies.

## 9 Lifetime & Memory Model

### 9.1 Ownership & Moves

### 9.2 Branching Rules

### 9.3 Loop Interaction

### 9.4 Destructor Ordering

### 9.5 Allocation Strategies (power-of-2, etc.)

Warble's runtime uses a power-of-two free-list allocator optimized for frequent, short-lived allocations.

The heap allocator is organized into:

* A **per-thread local free list**, used for the fast path.
* An **atomic global free list**, used to share memory between threads.
* An **OS allocation path**, used for very large allocations and for refilling the global pool.

This section describes the allocator's observable behavior and its internal invariants. Exact data structures may vary as long as the semantics below are preserved.

#### 9.5.1 Size classes

Warble heap blocks are pooled in **size classes** that are powers of two.

* The minimum pooled block size is **8 bytes**.
  * This ensures that a free block can store a `next` pointer in its first 8 bytes.
* Size class `i` corresponds to blocks of size:

  $\mathrm{class\_size}(i) = 2^{i + 3}$ bytes.

Blocks in size class `i` are aligned to at least $2^{i + 3}$ bytes (and at least 8 bytes in all cases). This invariant ensures that splitting a larger block into two equal halves produces two valid, correctly aligned blocks of the next smaller size class.

The runtime is configured with a compile-time constant maximum pooled class index `max_index`.

* The maximum pooled block size is $2^{max\_index + 3}$ bytes.
* Example: `max_index = 23` implies a maximum pooled block size of $2^{26}$ bytes (64 MiB).

If a requested allocation exceeds the maximum pooled block size, the allocator bypasses the free lists and delegates directly to the OS.

Pooled allocations return a block of size `class_size(index(n))`, which may be larger than the requested `n`.

#### 9.5.2 Converting byte counts to a class index

When allocating a buffer of `n` bytes from the pooled allocator, the runtime rounds up to the next power of two and converts to a class index.

Let:

* $s = \max(n, 8)$
* $p = 2^{\lceil \log_2(s) \rceil}$ (the next power of two, with $p \ge s$)

Then the class index is:

$$
\mathrm{index}(n) = \log_2(p) - 3
$$

Equivalently, for unsigned integers, an efficient implementation is:

* `index(n) = bit_width(max(n, 8) - 1) - 3`

Where `bit_width(x)` is $\lfloor \log_2(x) \rfloor + 1$ for $x > 0$.

#### 9.5.3 Free-list representation

The heap allocator does not maintain per-allocation headers.

* When the runtime hands out a block, it does not retain any record of that block's size or origin.
* Freeing is therefore **size-aware**: the caller must provide the correct byte count for the allocation being freed.
* Freeing with an incorrect size is undefined behavior.

This design keeps allocations headerless and allows blocks to freely migrate between threads (it is common for one thread to allocate and another to free).

Each free list (local or global) contains:

* An array of slot heads `slots[0..max_index]`, where each slot is a singly-linked list of free blocks of that size class.
  * A free block stores its `next` pointer in the first 8 bytes of the block.
* A **bitset** `present`, with one bit per slot.
  * If `present[i]` is set, the list **may** contain at least one block of class `i`.
  * For the local free list, this bitset is authoritative.
  * For the global free list, this bitset is a hint and may contain false positives.
* A `size_bytes` counter tracking memory ownership (see §9.5.6).

Global free-list slot heads and metadata are atomic.

#### 9.5.4 Allocation (local fast path)

To allocate `n` bytes:

1. If `n` exceeds the maximum pooled block size, allocate directly from the OS and return.
2. Compute `i = index(n)`.
3. If the local slot `i` is non-empty, pop its head and return it.
    * Accounting: `local.size_bytes -= class_size(i)`.
    * If the slot becomes empty, clear `local.present[i]`.
4. Otherwise, search for a larger available local class `j > i`.
    * The runtime should use the local `present` bitset to hop directly between candidate slots rather than linearly scanning every slot.
5. If a larger class `j` is found, pop a block from slot `j` and repeatedly **split it in half** until it reaches size class `i`:
    * Accounting: popping the class `j` block decrements `local.size_bytes` by `class_size(j)`; each half that is pushed back increments `local.size_bytes` by its class size.
    * Each split of a class `k` block produces two class `k-1` blocks.
    * One half is pushed onto local slot `k-1`.
    * The other half is split again (or returned once `k-1 == i`).

At the end of this process, the net effect is that exactly `class_size(i)` bytes leave the local free list and become owned by the allocation result.

This allocator is a buddy-style splitter. Coalescing is not required for correctness; it is optional runtime maintenance.

#### 9.5.5 Allocation (global refill path)

If the local free list cannot satisfy an allocation (no suitable `j >= i` is available locally), the thread attempts to refill from the global free list.

Global search:

* The thread computes `i = index(n)` and searches for a class `j >= i` that may contain blocks.
  * The global `present` bitset is used as a hint to skip empty ranges.
  * Because the bitset is not authoritative, the thread must still validate that `slots[j]` is non-null when attempting to claim.

Claiming a global chain:

* To refill from class `j`, the thread claims the entire global chain in `slots[j]` by compare-exchanging the head pointer to `null`.
* The claimed chain is transferred into a private thread-local staging list for class `j`.
  * Until the thread performs its local "checkout" decision, the claimed chain is still considered to belong to the global free list for accounting purposes (§9.5.6).

Partial "checkout" and republishing:

* After claiming a chain from global, the thread may keep only some number of blocks locally and republish the remainder back to global.
* The number of blocks the thread keeps is implementation-defined and may be guided by heuristics.

One reasonable strategy is:

* Iterate the claimed chain only up to the heuristic limit, counting how many blocks `k` will be kept locally.
* Detach the remaining suffix of the chain (if any) and republish that suffix back to the global slot `j`.
* Transfer ownership for the `k` kept blocks by adjusting `local.size_bytes` and `global.size_bytes` (§9.5.6).

After ownership transfer, the thread may treat the `k` kept blocks as part of its local free list (updating `local.present` accordingly) and allocate from them.

After refilling locally (and optionally republishing), the thread continues with the local allocation algorithm (§9.5.4), splitting blocks down to the requested class as needed.

If no suitable global chain can be claimed for any `j >= i`, the allocator must allocate from the OS (§9.5.7).

#### 9.5.6 Ownership and accounting

Each local free list and the global free list maintain a `size_bytes` counter.

* `local.size_bytes` is authoritative: it is the total number of bytes currently held by the local free list.
* `global.size_bytes` represents the total number of bytes that **belong to** the global free list.
  * This is an ownership accounting concept, not an availability guarantee.
  * Claiming a global chain does not immediately change `global.size_bytes`.
  * Ownership transfers only when the thread decides how many blocks it will keep locally (the "checkout" step).

When a thread keeps `k` blocks of class `j` from a claimed global chain:

* `local.size_bytes += k * class_size(j)`
* `global.size_bytes -= k * class_size(j)` (atomically)

When a thread publishes `k` blocks of class `j` from its local free list to the global free list (for example, as part of rebalancing):

* `local.size_bytes -= k * class_size(j)`
* `global.size_bytes += k * class_size(j)` (atomically)

Additionally, the runtime maintains a global atomic counter `os_bytes` tracking the total number of bytes currently allocated from the OS.

* Each OS allocation increments `os_bytes` by the allocated byte count.
* Each OS free decrements `os_bytes` by the freed byte count.

#### 9.5.7 OS allocation and seeding the pool

Large allocations:

* If an allocation request exceeds the maximum pooled block size, the allocator bypasses the free lists and allocates directly from the OS.
  * Unlike pooled allocations, OS allocations are not required to round up to a power of two; the runtime should allocate the requested size (subject to OS constraints such as page rounding).
* When such a block is freed, it is returned directly to the OS.

Seeding when global is empty:

* If a thread fails to find any suitable global chain, it allocates a block from the OS of size $2^{max\_index + 4}$ bytes (the next power of two beyond the maximum pooled size).
* It splits that OS block into two blocks of size $2^{max\_index + 3}$ bytes.
  * One block is added to the thread's local slot `max_index`.
  * The other block is published to the global slot `max_index`.

#### 9.5.8 Publishing to the global free list

Publishing a chain to the global list is done by compare-exchange.

* The thread first attempts to publish by CAS'ing `slots[j]` from `null` to `chain_head`.
* If the CAS fails, some other thread published first. In that case:
  * The thread claims the newly-published chain (by CAS'ing `slots[j]` to `null`),
  * links it onto its own chain (merging),
  * and retries the publish.

This retry-merge loop continues until the publish succeeds.

##### ABA safety

The claim/publish protocol is inherently free of the ABA problem.

The two CAS operations are asymmetric: claiming always transitions a slot from a non-null chain head to `null`, while publishing always transitions from `null` to a non-null chain head. This means:

* **Publish CAS** (`null → Y`): An ABA scenario would require the slot to cycle `null → X → null` between a thread's read and its CAS. If that happens, the publishing thread's CAS simply succeeds into a freshly-empty slot. Correctness is not affected.

* **Claim CAS** (`X → null`): An ABA scenario would require `X` to be claimed by another thread, then a new chain starting at address `X` to be published before the first thread's CAS fires. Even in this case, the first thread's CAS atomically captures the *entire* chain currently attached to `X`. There is no pre-CAS read of `X.next` that becomes stale, because the thread reads the chain from scratch (starting at `X`) only *after* the CAS succeeds. No blocks are silently lost.

The root reason the ABA problem cannot manifest injuriously here is that claim always takes whole chains: there is no partial-pop operation that leaves a stale `.next` pointer dangling.

#### 9.5.9 Bitset maintenance

The local `present` bitset is authoritative and must be updated whenever a local slot transitions between empty and non-empty.

The global `present` bitset is a performance hint.

* Setting a bit (indicating that a slot may be non-empty) should occur when publishing a chain to that slot.
* A thread that claims a global chain is not required to immediately clear the corresponding `present` bit.
  * Leaving the bit set may cause extra probing by other threads (a false positive), but it does not affect correctness.
* Clearing a bit is best-effort and should avoid creating false negatives.
  * The runtime should not clear a bit unless it has reason to believe the corresponding global slot head is still `null`.
  * If the global bitset contains false positives, correctness is unaffected; it only impacts performance.

#### 9.5.10 Freeing pooled blocks

Freeing is size-aware and headerless: the free operation must be provided the same byte count `n` that was used to allocate the block.

When freeing a heap block with size `n`:

1. If `n` exceeds the maximum pooled block size, free the block to the OS and decrement `os_bytes` by the freed byte count.
2. Otherwise, compute `i = index(n)`.
3. Push the block onto the freeing thread's local free list slot `i`:
   * Write the current slot head pointer into the first 8 bytes of the block.
   * Update the slot head to point at the freed block.
   * Set `local.present[i]`.
4. Update accounting:
   * `local.size_bytes += class_size(i)`

Because blocks may be freed by threads other than the allocating thread, implementations should include a rebalancing policy to prevent one thread from permanently hoarding a disproportionate fraction of the heap (§9.5.11).

#### 9.5.11 Rebalancing local vs global memory

Blocks may freely migrate between threads: a block allocated by one thread may be freed by another, and the free operation pushes it onto the freeing thread's local free list.

To prevent long-term imbalance, each worker thread should implement a rebalancing policy that publishes excess local blocks to the global free list.

Inputs available to a rebalancing heuristic include:

* `os_bytes`: total bytes allocated from the OS for the program.
* `worker_count`: the number of worker threads.
* `local.size_bytes`: bytes currently held by this thread's local free list.

Exact thresholds are implementation-defined. A reasonable approach is to compare `local.size_bytes` to an estimate of a fair share (for example, `os_bytes / worker_count`) and publish blocks to global until the local share falls under a chosen multiple.

#### 9.5.12 Coalescing (buddy merges) and OS release

In addition to rebalancing, workers may perform background heap maintenance when they are otherwise idle (for example, while waiting for barriers to clear; see §13.2.6).

Coalescing is an optional optimization that merges free buddy blocks into larger blocks.

Buddy relationship:

* Two blocks of size $S$ are buddies if they are adjacent, their combined region is aligned to $2S$, and together they form a block of size $2S$.
* One common implementation test is: for a block at address `p`, its buddy is at `p ^ S`.

Global coalescing workflow (one reasonable strategy):

1. Claim an entire chain from a global slot `j` (CAS head pointer to `null`).
2. Locally partition the claimed blocks into:
   * an "unmerged" chain of class `j` blocks that could not be paired with their buddies, and
   * a "merged" chain of class `j+1` blocks produced by successful buddy merges.
3. Republish the unmerged chain back to global slot `j`.
4. To continue coalescing upward, claim the global chain from slot `j+1`, merge it together with the locally-produced merged chain, and repeat the process.

This process may continue until maintenance work should stop or until `max_index` is reached.

At the maximum size class, implementations may choose to either:

* republish the resulting blocks back to the global slot `max_index`, or
* return some of them to the OS to reduce memory usage.

When returning pooled blocks that belong to the global free list to the OS, the runtime must decrement `os_bytes` and also decrement `global.size_bytes` by the freed byte count.

The aggressiveness of coalescing and OS release is implementation-defined and may be guided by system memory pressure signals.

## 10 Modules & Packages

Warble organizes code through a carefully designed system of **packages** and **modules**. This system emphasizes security, clarity, and explicit dependency management, ensuring both efficiency and trustworthiness in project management and third-party code integration.

### 10.1 Overview

* A **package** is a collection of modules. External packages are explicitly registered from a Warble program artifact via a `register` statement.
* A **module** normally originates from a Warble source file (`.wbl`) within a package. Modules are imported explicitly, and their outward visibility is controlled by top-level `private`, `protected`, and `public` declarations.
* The **standard library** is represented by the pre-bound keyword `compiler`, which is a symbol of kind `Package` implicitly available in every module without needing to be registered.

Both packages and modules prioritize security through clear permissions and explicit declarations of dependencies.

Warble can build a `.wblp` into a platform-specific, self-contained executable. However, the recommended distribution format is the developer-built `.wblp`, including its dependency packages. End users install the small Warble compiler and open the `.wblp` locally; the compiler validates it and produces native code for the exact system on which it will run.

### 10.2 Packages

A **package** is explicitly registered through the `register` statement. The structure of a `register` statement is:

```warble
register [private|protected|public] name from "package_url" [is hash] [with <permissions>];
```

The statement always begins with `register`, optionally followed by a visibility modifier, then a package identifier, `from`, and a URL string literal. It creates a declaration of kind `Package`, which later `import` statements use as their package context. Like other declarations, a registration has default visibility when no visibility modifier is specified. At module scope, default and explicit `private` both keep the registration local to the module; `protected` makes it visible to importers in the same package, and `public` makes it visible to authorized importers in other packages as well. The optional `is` clause contains an integer literal package-hash assertion. The optional `with` clause contains an enum literal that grants permissions to the registered package.

#### 10.2.1 Registering Packages

The URL identifies a `.wblp` (**Warble Program**) artifact, not a `.wbl` source file or a source-root directory. It may name a remote resource or a local `file:///` resource.

`.wblp` is the default extension for a registration URL. When the URL has no explicit extension, the compiler first attempts the URL exactly as written; only if that fails does it try the same URL with `.wblp` appended. For example, `register pkg from "https://github.com/user/package";` checks `https://github.com/user/package` and then `https://github.com/user/package.wblp`. If the URL includes an extension, the compiler checks only that URL. As with MIME-qualified import specifiers (§10.3.1), the first resource found is authoritative: a decoding or validation failure does not cause a fallback to another candidate.

A `.wblp` is a compiled IR artifact containing an arbitrary number of packages. Each package contains an arbitrary number of modules, and a module contains the IR built from its source: tokens, symbols, TAC, and related metadata. A `.wblp` does not contain machine code. The root package of this artifact is the package named by the `register` statement; any other packages in the artifact are its dependencies.

The compiler validates this IR before using it. The IR cannot represent operations that Warble's security model forbids, such as arbitrary memory access. Manually modifying an artifact therefore either produces valid Warble IR subject to the normal model or causes a compile-time error.

The `with` clause is optional. Omitting it is exactly equivalent to writing `with <>`: it creates an empty permission list, so the registered package cannot import any standard-library module.

**Examples**:

```warble
import {vector, string, math} from "permissions/safe" in compiler;
import fs from "filesystem" in compiler;

register local_package from "file:///C:/packages/local";
register protected remote_package from "https://github.com/user/package" with <vector, math>;
register pinned_package from "https://example.com/lib/latest.wblp" is 0x1234 with <string>;
```

The compiler reads the root package definition from the artifact and computes its cryptographic package hash when first obtaining the artifact, before it processes the package's module contents. If an `is` clause is present, the computed hash must exactly equal its arbitrary-precision integer literal or compilation fails. The language does not require a particular hash algorithm; an implementation may use BLAKE3.

The `is` clause lets a project explicitly accept a particular package version. When the resource at a URL changes, the compiler fetches its current artifact normally; a hash mismatch then stops compilation until the user audits the change and accepts it by updating the assertion, changes the URL, or removes the dependency. Warble takes no position on version URL conventions: authors may publish stable URLs such as `latest` as well as URLs for individual releases. A version-specific URL plus a hash is the strongest ordinary pin.

If the same package is registered multiple times, its artifact is shared rather than duplicated. Each registration still contributes its own permission list, and all such lists constrain imports made by that package.

##### Distribution and Local Code Files

Installing the Warble compiler associates `.wblp` files with it. Opening a program file causes the compiler to decode the complete artifact, compute the hash of every contained package and a program hash derived from those package hashes, and look for a matching `.wblc` (**Warble Code**) file alongside it. The code file has the same base name as the program file; for example, opening `application.wblp` uses or produces `application.wblc`.

A `.wblc` contains the native machine code lowered from the module IR, together with compatibility metadata and a message authentication code (MAC). The MAC covers the hash of every package in the corresponding `.wblp` together with a secret key generated locally when the compiler is installed. It proves that the code file was built locally for exactly that program artifact: a third party cannot construct a valid MAC for substituted machine code without the local secret.

The compatibility metadata includes the exact target hardware and compiler version. The compiler discards and rebuilds a `.wblc` whose MAC does not verify, whose package hashes differ, whose hardware target differs from the current system, or whose compiler version is no longer current. A valid `.wblc` implies that its corresponding `.wblp` has already been validated, so the compiler may reuse it without revalidating the program IR.

When a usable `.wblc` is absent, the compiler validates the `.wblp` IR and presents a user interface describing the permissions required to run it. Only after the user accepts those permissions does the compiler lower the already-tokenized, parsed, and optimized module IR into native code, writes the `.wblc` and its MAC, and runs the program. This final lowering phase performs target-specific work such as physical register allocation, instruction selection, and encoding; it does not rebuild the source-level IR. The compiler can perform this work concurrently, so even large programs normally rebuild in seconds.

After validation and code generation, the runtime maps the adjacent artifacts into memory with their appropriate protections: machine-code pages are read-only and executable, while package data is read-only. Building locally also permits hardware-specific instruction selection and register allocation without runtime feature-dispatch overhead.

Distributing a prebuilt platform executable remains supported, but it does not provide this local correspondence guarantee. An executable may be substituted or altered before it reaches the user, whereas a `.wblp` is validated locally and its native code is accepted only when the local MAC proves it was derived from that artifact.

##### Visible registrations (`register protected` / `register public`)

A visible registration avoids needing a separate, differently named exported declaration that forwards a package binding solely to share it. This is normal declaration visibility, not a special permission rule: making a registration visible does not grant additional standard-library access or bypass the permission checks of §10.2.2.

It is common to centralize registrations in a package-local module and expose them as `protected`. Other modules in the same package can import that registry module and use the package bindings without repeating the full URLs, hashes, and permission lists:

```warble
// packages.wbl
import delegate {vector, string, math} from "permissions/safe" in compiler;

register protected serializer from "https://example.com/serializer.wblp" with <vector, string>;
register protected math_tools from "https://example.com/math-tools.wblp" with <math>;
```

```warble
// app.wbl, in the same package
import {serializer, math_tools} from "packages";

import {encode} from "encoding" in serializer;
import {average} from "statistics" in math_tools;
```

`public` registrations are legal and follow the ordinary public-visibility rules. However, exposing package bindings outside their owning package expands the externally reachable dependency surface, so `protected` is the recommended default for registry modules. The language may later prohibit public registrations after further security review.

#### 10.2.2 Permissions and Delegation

Warble uses permission lists to control standard-library access. Each successful `register` creates one permission list for the registered package. A standard-library module import is permitted only when its canonical module identity appears in **every** permission list associated with the importing package. The root package is the trust root and has unrestricted access to the standard library.

The `with` enum supplies the entries of the new list. Entries are canonical standard-library module identities, not paths through a particular aggregate. The compiler resolves a module to that canonical identity before checking permission. Thus, granting `vector` permits both of these imports, while granting `string` is required independently for either spelling that reaches `string`:

```warble
import {vector, string} from "permissions/safe" in compiler;

register pkg from "https://example.com/pkg.wblp" with <vector>;

// Within pkg:
import vector from "vector" in compiler;                     // permitted
import {vector} from "permissions/safe" in compiler;         // permitted
import string from "string" in compiler;                     // error
import {string} from "permissions/safe" in compiler;         // error
```

`"permissions/safe"` is a low-risk aggregate that exposes several standard-library modules. It does not bypass canonical permission checks: importing a member through that aggregate requires the same permission as importing the module directly. Sensitive modules, including `filesystem` and `network`, warrant careful review. The highest-risk module is `"memory/unsafe"`; access to it permits raw-pointer operations and opts out of Warble's normal memory-safety sandbox.

##### Delegable permissions

An import may use the `delegate` assertion:

```warble
import delegate fs from "filesystem" in compiler;
```

This does not create a different kind of imported value. It asserts that the named module is present and marked delegable in every permission list associated with the current package. A plain import requires only presence; an `import delegate` additionally requires the delegate flag.

Outside the trust root, only a successfully delegated import may be placed in a `with` enum. Doing so creates a delegable entry in the registered package's new permission list. The trust root may instead pass an ordinary import, creating a non-delegable entry, or pass a delegated import, creating a delegable entry. This prevents authority from growing along dependency edges: a package may use a non-delegable `filesystem` permission, but it cannot grant `filesystem` to a dependency. Conversely, a package granted `filesystem` as delegable may use it and choose to delegate it onward.

```warble
import delegate vector from "vector" in compiler;
register dependency from "https://example.com/dependency.wblp" with <vector>;
```

Each `with` entry preserves the delegation status of its imported binding. In a non-root package, the compiler checks every entry against the current package's permission lists: a module that is merely usable, but not delegable, cannot be passed onward. This is transitively enforced: a package cannot register a dependency whose required permissions it cannot itself delegate.

This also prevents capability laundering through exports. A package that has non-delegable `filesystem` may export a function such as `read_user_file` to its direct consumers, but a dependency package cannot register a usable path to that capability without itself being granted the necessary delegable permission. Module boundaries are immutable, so importing code cannot inject or retain an otherwise unauthorized capability reference.

##### Auditing and capability scope

Package authors should publish the required `register` statement with their package. Users must review its URL, hash, requested permissions, and delegation before accepting it; identifiers used in `with` must already be imported, so permission grants are explicit in the source. A package restricted to low-risk modules such as `string`, `vector`, and `math` has a materially smaller security surface than one requesting `filesystem`, `network`, or `memory/unsafe`.

Library authors should keep sensitive permissions narrowly scoped, avoid delegating them unless necessary, and avoid exposing capabilities through public APIs. Sensitive code should be isolated into small, readable, well-documented modules so an audit can focus on the operations that require authority rather than on the entire dependency graph.

### 10.3 Modules

A **module** corresponds to a single imported compilation unit, normally a Warble source file (`.wbl`) but potentially another supported source representation or a compiler-defined pseudo-module. Data-resource imports produce literal bindings rather than modules.

#### 10.3.1 Imports

Modules import code explicitly. The syntax for importing is:

```warble
import [delegate] [private|protected|public] identifier from "specifier" [in package] [as "mime_type"];
import [delegate] [private|protected|public] {a, b as alias} from "specifier" [in package] [as "mime_type"];
```

* The **specifier** is a string literal resolved as a relative path from the package root directory.
* The optional `in` clause takes a package identifier (a binding of kind `Package`). If omitted, imports resolve within the current package context.
* The optional `as` clause follows the optional `in` clause. Its argument is a string literal naming a MIME type recognized by the compiler. An unrecognized MIME type is a compile-time error, even when it is otherwise a valid MIME type.
* If `as` is omitted, the MIME type defaults to `"application/vnd.warble.source"`. This is equivalent to writing `as "application/vnd.warble.source"` explicitly.
* `delegate` is permitted only for standard-library module imports. It asserts that the selected canonical module is delegable in every permission list of the current package (§10.2.2).
* If no visibility modifier is specified, the imported binding has default visibility. At module scope, both default and explicit `private` keep the binding local to the current module.

**Examples**:

```warble
import fs from "filesystem" in compiler;          // Imports from standard library
import {util, helper as h} from "local_module";   // Local module imports
import vector from "vector" in compiler;          // Import a specific standard library module
import config from "config" in pkg as "application/json";
import image from "my_image.png" as "application/octet-stream";
import notes from "notes" as "text/plain; charset=utf-8";
```

##### Resource MIME Types and Lookup

The MIME type determines how the imported resource is interpreted and, for types with a default extension, how a specifier without an extension is resolved.

The compiler first attempts to load the specifier exactly as written. If no file exists at that path and the selected MIME type has a default extension, it attempts the specifier again with that extension appended. If either path exists, the compiler commits to that file: it does not fall back to another candidate when the selected file cannot be decoded or parsed. If neither candidate exists, the import is a compile-time error.

For example, the default Warble source MIME type has the `.wbl` extension, so `import mod from "mod";` first checks for `mod` and then `mod.wbl`. If an extensionless `mod` exists, it is interpreted as Warble source even when `mod.wbl` also exists.

Warble currently recognizes the following MIME types:

| MIME type | Default extension | Imported result |
| --- | --- | --- |
| `application/vnd.warble.source` | `.wbl` | A Warble source module. This is the default MIME type. |
| `application/json` | `.json` | The Warble literal corresponding to the root JSON value. |
| `application/octet-stream` | None | An arbitrary-size integer literal containing the raw binary data. |
| `text/plain` | `.txt` | A string literal decoded as UTF-8. |
| `text/plain; charset=us-ascii` | `.txt` | A string literal decoded as ASCII. |
| `text/plain; charset=utf-8` | `.txt` | A string literal decoded as UTF-8. |
| `text/plain; charset=utf-16` | `.txt` | A string literal decoded as UTF-16. |
| `text/plain; charset=utf-32` | `.txt` | A string literal decoded as UTF-32. |

`text/plain` intentionally defaults to UTF-8 rather than the historical ASCII interpretation. Text imports always produce a Warble string literal, whose internal representation is UTF-32 regardless of the source charset. Invalid source text for the selected charset is a compile-time error; the compiler never inserts replacement characters.

`application/octet-stream` has no implicit extension, so a filename extension must be present in the specifier when one is needed to locate the resource. For example, `import image from "my_image.png" as "application/octet-stream";` embeds the image file as raw data. A MIME type such as `image/png` is not interchangeable with `application/octet-stream`; it is rejected unless the compiler explicitly supports it.

An `application/json` import produces the literal matching the root JSON value: object, array or tuple, string, numeric, boolean, or `null`. A JSON array becomes a Warble array only when its elements are uniform under Warble's type rules; otherwise it becomes a tuple. For example, `[1, 2, 3]` produces an array, while `[42, 42.0]` produces a tuple because its elements are respectively an integer and a float.

The octet-stream integer representation is provisional and may change in a future version of the language. The `as` clause is intentionally extensible: a MIME type rejected today may be supported by a future compiler. Until then, arbitrary resources can be imported with `application/octet-stream`.

Imports expose ordinary module state immutably to the importing module. A dependent may read or copy that state but cannot perform ordinary mutation through the import, including through an indirectly exposed reference or function context (§13.2.4). Deliberately shared atomic state may have separate rules. Data-resource imports produce literal bindings and have no cross-module state.

Modules are shared: multiple imports of the same module access the same instance.

##### Visible imports (`import public` / `import protected`)

An `import` statement may be followed by `public` or `protected`. This makes the imported binding locally available within the current module and also visible to other modules according to the chosen visibility. In other words, `import public` or `import protected` is a single-statement way to both import a binding and expose it onward.

This works with both whole-module imports and destructured imports. Use `public` when the imported binding should be visible to every importer of the current module, and `protected` when it should only be visible to importers in the same package.

```warble
// io.wbl — assembles a focused public I/O API by exposing bindings from the standard library
import public fs from "filesystem" in compiler;
import public net from "network" in compiler;
// Consumers of io.wbl receive fs and net as Module bindings, exactly as if they had
// imported those modules from the standard library themselves.
```

```warble
// math.wbl — selectively exposes individual symbols from the standard library math module
import public {sin, cos, tan, sqrt, floor, ceil} from "math" in compiler;
// Only the six named bindings are made available. Other public bindings of the "math" module
// (e.g. log, exp) are not re-exposed and remain inaccessible through this module.
```

```warble
// geometry.wbl — uses publicly exposed imports locally and exposes results
import public {sin, cos, pi} from "math" in compiler;

public to_cartesian = ((r: float, theta: float)) {
  return {
    x = r * cos(theta),
    y = r * sin(theta),
  };
};

public tau = 2.0 * pi; // pi is also available locally for use within this module
```

With destructuring, only the specifically named bindings become visible through the current module — not the module they came from, and not any of its other public bindings. This makes `import public {a, b} from ...` a precise tool for building minimal, deliberate public APIs.

##### Deferred and circular imports (Unsettled)

Circular module dependencies are an intended feature for cyclic dataflow and feedback loops. An import that becomes usable only after the importing module has successfully suspended at least once may allow the compiler to infer deferred ordering. The syntax and precise synchronization semantics are not settled; in particular, the ordinary scheduling rules do not guarantee a separate snapshot of a previous cycle (§13.2.10). Normal imports are subject to the acyclic dependency and completion rules in §13.2.

#### 10.3.2 Module Visibility

Module-level declarations follow the four-category visibility model (§3.1). An unmarked declaration has **default visibility**. At the module boundary, default and explicit private visibility have the same effect: neither exports the binding.

```warble
let local = 1;              // default visibility: module-local
private secret = 2;         // explicitly private: module-local
protected package_value = 3; // accessible to other modules in the package
public fn = (()){};         // visible to authorized importers
```

| Visibility | Within the module | Other modules in the same package | Other packages |
|---|---|---|---|
| Default (unmarked) | Yes | No | No |
| `private` | Yes | No | No |
| `protected` | Yes | Yes | No |
| `public` | Yes | Yes | Yes |

These are visibility rules, not permission grants. An importer must still be permitted to import the module and access any capabilities involved. Names also remain subject to ordinary lexical visibility and initialization rules.

A top-level `protected` declaration uses package-level visibility. This differs from the composition-related meaning of protected object properties (§4.1.9).

The same module visibility rules apply to ordinary declarations and package or module bindings created by `import` and `register`. Their `protected` and `public` forms create a local binding and simultaneously expose it onward with the chosen reach (see §10.3.1 and §10.2.1).

A publicly exported object or constructor does not make its individual properties public. For instance, the unmarked properties of an object constructed by an exported function are normally accessible to other code within the function's defining module, but are not part of the object's public interface. This allows a module to implement cooperating constructors, methods, and other helpers without exposing internal details to dependent modules.

#### 10.3.3 Pseudo-Modules

Not every module in the standard library maps to a real `.wbl` source file. The compiler may define **pseudo-modules** that expose internal compiler concepts through the normal module/import interface, without having a backing file on disk.

For example, the compiler-defined symbols `unresolved`, `detached`, and `exhausted` (used by promises and generators) may be exposed from pseudo-modules within the standard library. The standard `"traits"` module is also a pseudo-module:

```warble
import {add, sqrt, integral} from "traits" in compiler;
```

The `"traits"` pseudo-module serves two roles at once:

* It publicly exposes trait symbols used for conjunction/disjunction presence checks and operator overloading.
* It publicly exposes compiler-known callable concepts such as `add`, `sqrt`, `sin`, and `log10`, which the compiler lowers directly to TAC instructions instead of normal calls.

The access pattern is uniform (normal import syntax), even though the backing implementation is compiler-internal. From the user's perspective, pseudo-modules are indistinguishable from regular modules—they are imported the same way and their visible bindings behave identically.

##### `"memory/unsafe"`

`"memory/unsafe"` is a compiler-defined pseudo-module for low-level memory operations that cannot safely be represented by normal TAC. Warble's ordinary TAC instruction set intentionally has no raw-pointer or arbitrary-memory-access operations: allowing them directly would require the compiler to prove that arbitrary pointer manipulation remained within the sandbox, which is not generally tractable.

The compiler generates the module's interface as IR. Its precise set of exported symbols is currently unspecified. When final code generation encounters a `Call` targeting one of those compiler-defined symbols, it recognizes the call and emits the corresponding low-level machine operation instead of a normal call. This permits deliberate escape hatches, such as foreign-function interfaces, without adding unsafe operations to the general TAC model.

Access is controlled through the normal standard-library import and package-permission rules. However, `"memory/unsafe"` is the most dangerous standard-library module: code that can import it is outside Warble's normal security and memory-safety guarantees, and may use raw addresses to access functions or data without the usual import boundaries. A package requesting this permission requires the highest level of review. When accepting such a package, users should normally pin the reviewed artifact with a `register ... is hash` assertion (§10.2.1).

### 10.4 Dependency Graph & Build Process

Warble packages and modules form a clear, explicit dependency graph defined by their registration, imports, and permissions:

* The project's own root package is the **trust root** of the entire dependency graph. It has unrestricted standard-library access and may grant imported modules; `import delegate` makes a resulting grant delegable.
* All other packages must be explicitly registered from `.wblp` artifacts. Each registration contributes a permission list; omitting `with` contributes an empty list.
* Each package registers dependencies explicitly, with every permission grant constrained by its own permission lists and delegation rights.
* Modules import other modules explicitly, creating a deterministic and transparent dependency graph.

The dependency graph determines build order and module initialization. Modules execute concurrently (details covered later), ensuring efficient execution without sacrificing safety or predictability.

### 10.5 Security-First Philosophy

The entire Warble package and module system is built around transparency, explicit permissions, and proactive security considerations. Unlike traditional package managers (e.g., Node.js), Warble intentionally avoids implicit trust in imported packages:

* Packages must be explicitly granted the standard library modules they are allowed to access. No implicit file-system, network, unsafe-memory, or other sensitive access occurs without explicit consent.
* Developers can quickly identify packages requiring deeper security review, particularly when they request sensitive modules or delegation rights.
* Packages restricted to low-risk modules such as `string`, `vector`, and `math` have a much smaller authority surface than packages granted `filesystem`, `network`, or `memory/unsafe`.

##### Audit boundaries

Warble makes the complete import graph and every standard-library capability request statically knowable. Tooling can therefore answer exhaustive questions such as which modules import `filesystem`, `network`, or `memory/unsafe`. Those modules form the initial audit boundary. `memory/unsafe` is an explicit exception to the ordinary sandbox and must be treated as opting out of the language's memory-safety guarantees (§10.3.3).

Delegation controls how far an authority may travel through a dependency graph. A package that receives only non-delegable sensitive permissions may use them itself, but its dependencies cannot receive them through that package. Consequently, a dependency tree can be arbitrarily deep without expanding access to a sensitive module unless each hop has explicitly been granted delegation. The remaining risk for packages confined to low-risk capabilities is principally resource consumption, such as excessive CPU or memory use, rather than unauthorized system access.

The standard library should expose narrowly scoped capabilities where practical. For example, `filesystem/read` can provide read-only access instead of the broader `filesystem` capability, and `filesystem/local` can restrict a full read/write interface to a package-specific directory. Such capabilities remain subject to review, especially when combined with communication capabilities such as `network/post`, but their narrower authority reduces the scope and complexity of an audit.

Capability exposure determines whether an audit must expand beyond the modules that import sensitive features. Packages should encapsulate sensitive operations, avoid leaking capability-bearing interfaces through exports, and avoid delegating sensitive modules unless their dependencies genuinely require them. This gives package authors a practical incentive to keep authority-bearing code small, readable, and well documented: a package with a narrow audit boundary is easier for users to trust and adopt.

**Example Security Consideration**:

```warble
import delegate fs from "filesystem" in compiler;
import delegate network from "network" in compiler;
register server_pkg from "https://example.com/server.wblp" with <fs, network>;
```

Granting `filesystem` and `network` explicitly informs you of the package's elevated capabilities. Their use may be legitimate, but the `delegate` assertions also make clear that the dependency may pass those capabilities further down its own dependency graph.

Warble's approach ensures no hidden surprises, fostering a safer and more responsible ecosystem.

## 11 Compile-Time & Metaprogramming

### 11.1 Attributes

### 11.2 Conditional Compilation

### 11.3 Symbol Introspection APIs

## 12 Error Handling & Diagnostics

### 12.1 Compile-Time Errors

### 12.2 Runtime Traps

### 12.3 Assertion Facilities

The `assert` keyword is a unary prefix operator. It evaluates its operand and requires the result to be true; otherwise compilation reports an assertion failure. The operator evaluates to its operand value when the assertion succeeds.

### 12.4 Union-based Error Propagation (`expect`, `assume`)

Warble's primary structured error flow is an extension of the existing union system.

Any union may include both **pass** arms and **fail** arms. A union is **passing** when its current runtime tag is in the pass region, and **failing** when its current runtime tag is in the fail region.

The `expect` keyword is a unary prefix operator that propagates failure. Its operand must be a union:

* If its operand is passing, the result is the same union type with all fail arms removed.
* If its operand is failing, it performs an implicit `return fail` using the operand's current failing value, preserving all possible fail states.

Because `expect` may synthesize a `return fail`, it is only legal inside a function body. Using `expect` also forces the enclosing function to use explicit `pass`/`fail` markers for any other `return` or `yield` statements (mixing a plain `return` with a `return fail` is a compile-time error).

Example:

```warble
let parse_int = ((text)) {
  if (can_parse_int(text)) {
    return pass parse_int(text);
  }
  return fail "not an int";
};

let add_one = ((text)) {
  let v = expect parse_int(text);
  return pass (v + 1);
};
```

The `assume` keyword performs the same pass/fail test, but aborts instead of returning. Its operand must be a union:

* If its operand is passing, the result is the same union type with all fail arms removed.
* If its operand is failing, it performs `panic <fail-value>`.

Because `assume` does not produce a `return fail`, it does not affect the enclosing function's return type rules, and it may be used at module top-level.

At module top-level, `assume` is a convenient way to enforce initialization invariants:

```warble
let config = assume load_config();
```

## 13 Concurrency & Parallelism

Warble programs are inherently concurrent. A pool of worker threads executes modules in parallel, using compiler-inserted barriers and implicit suspension points in `tick` loops to coordinate publication of module state. Asynchronous tasks and `await` provide additional ways to interleave work (§13.4).

Note: the `yield` statement is a feature of union / generator functions (§4.2.2, §7.5) and is unrelated to module scheduling.

### 13.1 Program Lifecycle

A Warble program begins execution on a single operating-system thread: the **main thread**. The main thread's first responsibility is to create and initialize the **thread pool**, spawning one worker thread per logical CPU core. Once all workers are active, the main thread's role as launcher is complete.

The main thread then enters a waiting state, waking periodically on a repeating interval (for example, once per second) to perform lightweight health monitoring. Its remaining responsibilities are to confirm that the pool is running smoothly, and to shut it down when it finishes—whether normally or due to an error.

#### 13.1.1 Normal Execution

Under normal operation, the main thread sleeps while the worker threads execute modules concurrently. When the pool finishes—all workers exhaust their work queues and stop—the pool wakes the main thread. The main thread tears down the pool (joining all worker threads and releasing pool resources) and returns, allowing the process to exit cleanly.

#### 13.1.2 Health Monitoring

On each monitoring wakeup, the main thread reads the pool's shared metadata to verify that progress is still being made. Workers publish lightweight diagnostics—their current worker cycle counter and a recent timestamp—that the main thread can inspect without acquiring locks. Using these values alongside the root epoch and cycle history (§13.2.9), the main thread checks whether the pool is advancing at a reasonable rate. Under normal operation this check is cheap and the main thread returns to sleep immediately.

#### 13.1.3 Stall Detection

A **stall** occurs when workers are failing to make progress but have not detected this themselves. The no-progress backoff mechanism (§13.2.6) avoids repeated tight spinning and allows other work to run. If a stall persists, the main thread's periodic monitoring wakeup provides a fallback. A lack of progress is a diagnostic rather than proof of deadlock.

When the main thread determines—via cycle history and timing heuristics (§13.2.9)—that the pool is in an unrecoverable stall, it:

1. Sets the pool's stop flag to signal all workers to halt.
2. Waits for all workers to exit.
3. Collects debug information (cycle counters, timestamps, scheduling state).
4. Tears down the pool and returns with an error status.

#### 13.1.4 Panic Handling

When a worker encounters a fatal runtime error, it immediately transfers control to a small **panic stub**. The stub performs exactly the following actions:

1. Updates the worker's metadata to record that a panic occurred and document relevant state for debugging.
2. Atomically sets the pool's stop flag.
3. Exits the worker thread.

The panic stub deliberately performs **no stack allocation**. This constraint is critical: a panic may originate from a stack overflow, in which case further stack use would be unsafe or impossible. All state written by the stub resides in the worker's pre-allocated metadata region.

When the main thread wakes—either because other workers stopped or because the monitoring interval fired—it observes the panic flag in the pool metadata. It then collects debug information from the panicked worker's metadata, tears down the pool, and returns with an error status.

### 13.2 Module Scheduling

This section describes the scheduling model for a statically established, acyclic module graph. The scheduler permits execution to run ahead of a module's dependencies, but constrains externally observable mutation, external reads, and the completion of each cycle.

#### 13.2.1 Modules as Singleton Tasks

At runtime, each module is a singleton instance:

* The module has persistent storage for its module-level bindings and internal bookkeeping.
* The module is compiled as a function with a fixed **entry point**.
* The module also stores a **resume point** in its static data.

Module entry points are runtime-owned (users do not call them directly). Conceptually, every module has the signature:

* `bool module_entry(u64 target_cycle)`

Where `target_cycle` is the scheduling anchor for that attempt, and the return value indicates whether the module should be retried (§13.2.6).

The entry point checks eligibility, attempts to claim the module, and transfers control to the module's resume point. Initially, the resume point starts execution at the top of the module. A blocked attempt resumes from where it stopped, rather than starting the region over again.

#### 13.2.2 Dependency Lists (Imports)

Each module instance carries a list of pointers to its dependency modules. A normal static `import` establishes a dependency edge when it resolves to a module; data-resource imports that produce literals do not create module dependency edges. Static imports are discovered during compilation, regardless of whether their declarations are placed inside a conditional statement or another scope.

The normal module graph must be acyclic (a DAG). The **root module** directly or indirectly depends on every participating module. It is the common point at which completion of a program-wide cycle is established.

The compiler ensures that the completed epoch of a module cannot advance beyond the completed epoch of any of its normal dependencies. This transitively makes the root's completed epoch a lower bound on completion throughout the graph.

A module needs to know its dependencies and the root module, but does not need to maintain a list of its dependents. In particular, the write barrier does not iterate over dependents.

Circular imports and dynamically loaded modules require additional rules; see §13.2.10.

#### 13.2.3 Module Epochs (Half-Cycles)

Each module maintains an atomic unsigned 64-bit **epoch** (also called its cycle counter).

* An even epoch `2k` means that the module has completed `k` cycles and is not currently claimed by a worker.
* An odd epoch `2k + 1` means that a worker has exclusively claimed the module for its next cycle.
* A claim advances the epoch by one (even to odd).
* Successful completion advances the epoch by one again (odd to even), announcing completion of the cycle.
* A blocked attempt releases its claim by decrementing the epoch by one (odd to the preceding even). This does not announce completion.

An even epoch does not necessarily signify that execution of the next cycle has not begun. A module may have performed some work before blocking and will resume that work when claimed again. The completed full-cycle count, obtained by dividing the epoch by two with integer division, never decreases.

Epochs use `u64` and must not overflow during execution. A distinguished maximum even value represents a permanently completed module (§13.2.7).

Epoch operations also establish memory ordering. A worker acquiring a module must observe its saved resume point and state; a worker observing the completion of a dependency must observe its published state. Claiming uses acquire synchronization, completion and release use release synchronization, and barrier observations use acquire loads (or equivalent stronger synchronization).

##### Worker Cycle Counter (Core)

Each worker maintains a separate atomic, publicly observable unsigned 64-bit **worker cycle counter**. It advances by one at the beginning of a local scheduling pass and by one when that pass ends.

The odd worker counter provides the normal `target_cycle` used to select work. It is not the epoch of every module the worker executes, nor does finishing a worker pass imply that a global cycle has completed. In particular, a worker may help a dependency that is further behind its own scheduling pass.

The semantic tests performed by barriers always use the currently owned module's actual epoch, not the worker's target.

#### 13.2.4 Eligibility and Barriers

The scheduler uses **eager execution with compiler-inserted barriers**. A module can begin running without first waiting for all of its dependencies to complete. The compiler inserts `ReadBarrier` and `WriteBarrier` instructions where synchronization is required, and inserts any remaining dependency checks before announcing completion of a cycle.

A barrier is an ordinary part of the module's control flow. It does not require a separate dependency-checking prelude before every claim. During code generation, the barrier instructions expand into atomic epoch checks and conditional suspension logic.

##### Execution regions

A region is the portion of execution between successful suspension points, including the initialization region before the first suspension. The implicit suspension point of a `tick` loop occurs at the **beginning** of the iteration (§7.4.4), after the condition to continue has been checked and before the body runs.

For example:

```warble
// Initialization region

tick {
  // Resumed region
}

// Still in the current region if the loop was exited via break.
```

Exiting a loop does not itself advance the epoch. Code following a `tick` is therefore not necessarily a new region. The compiler reasons about actual control-flow paths and suspension points rather than simply numbering statements. Another successful suspension begins another cycle; a barrier-triggered suspension merely interrupts the current cycle.

##### Read barriers

A module must establish that an external dependency has completed the current cycle before reading its externally observable mutable state.

Let `c` be the current module's odd epoch, and `d` the epoch loaded from the dependency. The read barrier is:

* If `d > c`, proceed.
* If `d == c`, release the current module and arrange a retry. The dependency is already being run for the required cycle.
* If `d < c`, release the current module and arrange a retry. If the dependency is unclaimed (even), the worker should attempt to claim and run that dependency.

A dependency that is odd but greater than `c` is **also** safe to read. It has already completed the reader's cycle and is now working ahead. Its write barriers prevent it from changing externally observable state while the reader is still using it.

For example, a reader with epoch `11` may read a dependency at epoch `12` or `13`, but not at `10` or `11`.

When helping a dependency, the worker uses the blocked module's actual epoch `c` as the target, and not a possibly later worker cycle. The dependency only needs to complete the cycle that is blocking the reader.

Read barriers are not required for static immutable data. Runtime-initialized immutable data must still be known to have been initialized before it is accessed. The compiler tracks the actual state being accessed, including external borrows and reads through functions, rather than merely whether the syntax contains a direct module lookup.

A successful read barrier establishes readiness for the remainder of the current cycle. Redundant checks can be eliminated where the compiler proves that a successful check dominates the subsequent access.

##### Write barriers

Only the owner of ordinary module state may mutate that state. Before a module writes to mutable memory that is externally observable, the compiler inserts a write barrier.

Let `c` be the current module's odd epoch, and `r` the root module's epoch. The write barrier passes when:

```text
(r / 2) >= (c / 2)    // integer division
```

In other words, the root must have completed the preceding full cycle. The writer must not publish changes while it is working ahead of the root.

For a writer with epoch `11`, a root epoch of `10` or `11` satisfies the barrier, while `8` and `9` do not. The root need not be inactive; it may already be executing the same cycle as the writer.

If the barrier fails, the writer saves its resume point and releases its claim, to retry after the root catches up. Once the write barrier has passed within a cycle, it cannot become false in that cycle because the root's completed full-cycle count never decreases.

The reason the root suffices is that completion constraints apply transitively throughout the graph. When the root has completed a cycle, every participating module has completed at least that cycle. Therefore, all readers from the preceding cycle have finished. Readers from the current cycle cannot pass their read barriers against the writer until it completes that cycle.

Writes to truly private state need no root barrier. The relevant distinction is whether the memory can be observed from another module, not only whether the declaration has a public visibility flag. For example, a private buffer exposed through a public view or a function can be externally observable. The compiler must also guard destruction, reallocation, and other operations that would invalidate externally observable memory.

This allows a module to perform expensive work in private storage while it is running ahead, then publish the result:

```warble
let temp = SomethingExpensive();
value = temp; // Write barrier if value is externally observable.
```

Only the publication must wait for the root. The computational work preceding it may already have been performed. This overlap is important to throughput: workers can begin preparing the next cycle while another worker is still executing the root of the current cycle.

The published state is not inherently a separate snapshot. It remains in the owner's ordinary module storage; the barriers determine when that storage may be read or changed.

##### Completion checks (guaranteed dependency barriers)

Before a module advances its completed epoch, it must establish that **each of its normal dependencies** has already completed the cycle. Otherwise it could complete ahead of a dependency, invalidating the root's role as a completion watermark.

This is the same epoch comparison used by a read barrier. A distinct completion-barrier instruction is not necessary.

For every path to a successful suspension or module completion, the compiler must establish a successful read barrier against each required dependency during that cycle. A barrier already passed for an actual read suffices; where a dependency has not yet been checked, the compiler emits a synthetic read barrier before completion. This applies even to imports used only for side effects and to paths that never read an imported binding.

Checks can be eliminated where their results are already established (including permanently completed dependencies), but the completion relationship itself must be preserved. Merely emitting a barrier somewhere in the source is insufficient, as control flow might skip it.

This permits a module, even the root, to complete its own computational work before all of its dependencies have finished. It must still wait before announcing completion.

##### External borrows must remain analyzable

These barriers rely on the compiler being able to observe every access to imported state and preserve its lifetime. External borrows must remain transparent (§4.2.1). A borrow cannot be concealed in an opaque value to bypass the barriers or used after the memory it refers to can be destroyed or replaced.

A successful check protects reads within the current cycle; it is not a lifetime guarantee across suspension into later cycles. Any subsequent access requires the appropriate readiness and lifetime guarantees for that cycle.

##### Cross-module mutation

Imports expose ordinary state immutably to their dependents. An importer can read and copy published state, but cannot perform ordinary mutation through an import, directly or through a function's captured context. An owned copy can be mutated freely by its new owner.

The same rule applies to mutable access to state indirectly exposed through an object, reference, view, or other interface. Visibility and context mutability alone do not authorize a dependent to change another module's state.

Atomic operations (§13.3) are a separate possible mechanism for deliberately shared state. Their precise cross-module interface is not settled; ordinary module publication must not rely on arbitrary atomic mutations by dependents.

#### 13.2.5 Claiming a Module

To attempt execution, a worker loads the module epoch `cm`:

* If `cm >= target_cycle`, the module has already been handled for the requested pass.
* If `cm` is odd, another worker owns it.
* Otherwise, the worker may attempt to claim it, provided doing so would not exceed the permitted amount of work ahead of the root.

A claim is an atomic compare-exchange with expected value `cm` (even) and desired value `cm + 1` (odd). If it succeeds, the worker exclusively owns the module and continues at its saved resume point. If the claim fails because another worker has acquired or advanced the module, the attempt is abandoned; the successful owner assumes responsibility for rescheduling.

A module may run ahead of the root, but the runtime imposes a finite limit on how many cycles it can run ahead. The same limit applies when immediately claiming another cycle after successful suspension. One full cycle of extra work is a possible limit (for example, when the root is at epoch `10` or `11`, a leaf could be allowed to reach `13` and complete at `14`). The exact amount is implementation-defined. An otherwise eligible module that is temporarily prevented from claiming due to this limit must remain eligible for a later retry and must not be lost from scheduling.

The root-relative limit prevents an inexpensive leaf from running indefinitely ahead and also constrains worker scheduling passes when their local work has been exhausted.

#### 13.2.6 Suspension and Rescheduling (`tick`)

The source-level cycle boundary is the implicit suspension point of a `tick` loop (§7.4.4). After passing the completion checks, a module saves the location where execution resumes (immediately after the suspension point, before the body of the iteration).

Let `c` be the current odd epoch. The worker can either release the module or immediately run another cycle to catch up:

* If `c + 1 < target_cycle`, the next cycle is still needed for the requested target. Provided the root-relative lead limit permits it, the worker can advance the epoch directly from `c` to `c + 2`, keeping the module claimed, and transfer control to its resume point.
* Otherwise, the worker enqueues the module entry into its private inactive buffer and advances the epoch from `c` to `c + 1`, releasing the module.

The direct advancement by two both publishes completion of the current cycle and claims the next one. It does not require the epoch to be observed as even in between. As long as the worker owns the module, it can advance the epoch with an atomic store rather than a compare-exchange, with the necessary publication ordering.

##### Barrier-triggered suspension (blocked run attempt)

A failed barrier does not complete a cycle.

* Save the resume point at the barrier (or an equivalent internal block).
* Release the claim by storing `c - 1`, the preceding even epoch.
* Retain the module for rescheduling in the current pass.
* If a read barrier observed an incomplete, unclaimed dependency, attempt to execute the dependency for target `c`.

The worker must release the blocked module before attempting the dependency. It may then retry the blocked module immediately or return to its scheduling pass. A dependency that itself blocks must also be retained for retry; helping a dependency cannot cause it to disappear from the scheduler.

The module's state and any work already performed remain intact. Upon reacquisition, execution resumes at the saved point and re-evaluates the failed barrier. Barriers therefore do not conflate interrupted execution with successful publication.

##### Worker-private scheduling buffers

Each worker maintains two private vectors of non-owning module entry pointers:

* **Active**: work to attempt in the current local pass.
* **Inactive**: work to attempt in a later local pass, normally the next cycle.

The worker maintains an index into active and records its initial length as `start_length`. It reads the next entry, advances the index as appropriate, and attempts to run it with `target_cycle = worker_cycle`.

A successful suspension enqueues the entry in inactive. An interrupted attempt requests a retry in active. If a module is already handled for the target, is owned by another worker, or is permanently complete, the worker forgets that entry. An owner that completes or releases a blocked module is responsible for ensuring its continuation is scheduled where necessary.

When active is exhausted, the worker swaps the two buffers, clears the old active buffer by resetting its length, resets its index to zero, records the new `start_length`, and advances its local pass. The vectors contain non-owning pointers, so no element copying or destruction is required for the swap or clear. No other worker accesses these vectors; they require no synchronization.

A local pass may finish without every module finishing that cycle. Worker passes and module epochs are distinct, and workers must not repeatedly advance empty passes without regard for the root-relative lead limit.

##### Return value and same-pass retry

The module entry point returns a boolean:

* `true` means that the module is blocked and its continuation needs to be reconsidered. This includes a claimed module that released at a barrier, or a module that cannot yet be claimed due to the lead limit.
* `false` means no retry of that entry is needed for the current attempt. It was handled, scheduled itself after successful suspension, is permanently complete, or another worker is responsible for it.

A caller processing a normal active entry schedules blocked attempts for retry. Recursive attempts to help dependencies must honor the same return-value contract. A blocked module must remain scheduled until it is successfully handled, or until responsibility for it passes to another worker that has claimed it.

##### Progress detection and backoff

Appending each blocked attempt indiscriminately would produce unbounded retries and potentially unbounded active-buffer growth. The worker uses `start_length` to distinguish two phases:

* **Initial phase** (`index < start_length`): process the entries that were present at the start of the pass. Append blocked entries to the end of active.
* **Retry phase** (`index >= start_length`): process the appended region in place rather than appending the same blocked entries again.

A retry sweep can use swap-pop filtering. Leave a blocked entry in place and advance the index. Remove a resolved entry by swapping it with the last entry and popping the last element, then attempt the newly swapped-in entry at the same index. Additional work discovered by helping must likewise be bounded or deduplicated as necessary.

A full sweep in which no entry is removed is a useful indication that the worker may not be making progress, though not proof: modules may have executed instructions before encountering another barrier.

When retries are not producing progress, the worker can search for other eligible modules, perform runtime maintenance, yield to the OS, or sleep with backoff. Blocked entries may be carried over to inactive and retried on a subsequent pass, allowing other work to proceed. Advancing a worker pass in this way does not advance any blocked module's epoch.

The exact retry budget, fallback priority, and backoff policy are implementation-defined. The scheduler must avoid unbounded tight spinning and must continue to provide opportunities for eligible modules to run.

##### Work discovery, migration, and locality

The runtime can seed workers with subsets of modules, or start from the root and discover work by traversing dependency lists. When a worker exhausts its local work, it can traverse the dependency graph (or scan the global module table) to look for modules that are eligible to run. Traversal must not stop merely because an intermediate module is owned by another worker or already handled.

Read barriers naturally provide opportunities to acquire dependencies that are lagging behind. If a worker executes a dependency previously scheduled to another worker, the new worker enqueues it in its own inactive buffer upon successful suspension. The original worker eventually encounters the old entry, observes that the module is already handled or owned, and discards its copy.

In this way, modules migrate between workers without explicit work transfers or shared ready queues. An acquired module is not preempted or taken from its current owner; migration occurs when another worker successfully claims an available module.

Because inactive is populated in completion order, related modules tend to accumulate on the same worker in dependency-first order. Once that ordering is established, many read barriers are merely successful atomic loads and comparisons. Workers that fall behind tend to lose available work to faster workers, which retain that work for later passes.

The system is intended to be self-balancing, not to guarantee an optimal partition or order. Many small or medium modules with consistent workloads give the scheduler the most flexibility. Unpredictable workloads and large indivisible modules can increase contention or reduce parallelism.

#### 13.2.7 Module Completion

When a module reaches the end of its top-level code, it must establish the same dependency completion guarantees as at a successful `tick` suspension. It is then permanently complete and is not scheduled again.

The module epoch is set to the maximum even `u64` value using the appropriate release synchronization. Its resume point may be set to a terminal epilogue. Eligibility checks treat the module as handled; read barriers against it pass permanently. Published state remains available for as long as the program's module lifetime rules permit.

The completion sentinel is distinguished from an ordinary epoch and must not be incremented or used as an ordinary worker scheduling target. The root's permanent completion must be coordinated with program shutdown: its sentinel cannot be used as an unlimited publication watermark while other modules continue normal cycles. The detailed shutdown protocol is unsettled.

#### 13.2.8 Safety and Progress of Normal Scheduling

The ordinary scheduling model relies on the following invariants:

* Each module is exclusively owned by at most one worker.
* A blocked attempt releases its claim without advancing its completed epoch.
* A module cannot complete a cycle before all normal dependencies have completed that cycle.
* A reader cannot access a dependency's mutable publication until the dependency has completed the reader's cycle.
* A writer cannot change externally observable state for a new cycle until the root has completed the preceding cycle.

Together these rules protect the state of the current publication from later writes, even if its owner has already started executing ahead. For a reader in cycle `n`, its dependency has completed cycle `n`. A write for cycle `n + 1` requires completion of cycle `n` by the root, which in turn requires completion by the reader. An active or interrupted reader has not completed its cycle, so it cannot race with that later write.

This reasoning requires the root to cover all participating modules and all normal dependency edges to be enforced at completion. It also requires the compiler to account for indirect accesses and the lifetimes of borrowed state.

Progress for a finite normal DAG follows the same ordering. Consider the earliest cycle that the root has not completed. The root has completed the preceding cycle, so write barriers for the unfinished cycle are passable. Leaf modules can finish their work for that cycle; their dependents can then pass read and completion barriers, and so on until the root can finish. Work running ahead may block temporarily without preventing eligible work for the earlier cycle from running.

This is a progress argument for the normal barrier model, assuming finite work in each region, fair scheduling of eligible modules, and a lead limit that permits the earliest unfinished cycle. It does not establish unconditional deadlock or livelock freedom for arbitrary user code, external waits, asynchronous tasks, or circular imports.

#### 13.2.9 Cycle History and Pool Health Monitoring

Worker cycle counters and recent timestamps provide lightweight diagnostics about the progress of the thread pool. Local scheduling-pass advancement is a useful diagnostic, but does not establish global completion.

The root's completed epoch establishes actual program-wide cycle progress. A fixed-size circular history of completion timestamps can record global cycle durations and support monitoring, profiling, and throttling decisions. Timestamp publication and concurrent inspection of this history must be synchronized appropriately. The precise sampling and storage mechanism is implementation-defined.

If workers repeatedly fail to make progress, the runtime can use the history and worker diagnostics to determine whether further waiting is likely to help. Timing heuristics (including a conservative cold-start timeout) can inform stall detection, but do not prove that a program is deadlocked. The buffer length and diagnostic thresholds are implementation-defined.

#### 13.2.10 Circular Dependencies and Dynamic Loading (Unsettled)

An intended extension is to permit feedback between modules across cycles. In particular, an import that only becomes usable after an initial successful suspension may be a candidate for deferred ordering. The compiler could infer this from the import's execution region instead of requiring an explicit modifier.

Such an import cannot simply use the normal same-cycle read and completion requirements in both directions: that would create a circular wait. Nor is observing only that the other module is inactive sufficient to guarantee that its state remains unmodified for the duration of the read. The ordering, publication, and lifetime guarantees for deferred dependencies still need to be established. No implicit snapshot is assumed by the normal scheduler.

Packages and modules loaded or unloaded at runtime also require extending the root-completion invariant to a changing set of participating modules. The runtime must coordinate when such modules begin participating, when their state is visible, and when their storage and code can be released. The exact mechanism for adding and removing dependency edges and preserving cycle boundaries is unsettled. The normal static graph rules above should not be assumed to solve this automatically.

### 13.3 Atomic Operations

The standard library provides atomic counters and flags. They offer lock‑free read, write and compare‑exchange operations with explicit memory ordering.

### 13.4 Async Tasks (Futures)

In addition to module execution, worker threads also execute **async tasks** created by async function calls.

#### 13.4.1 Async function calls

Calling an async function:

1. Heap-allocates an **async frame** large enough to hold the function's state (promise union, parameters, locals, and internal bookkeeping).
2. Initializes the promise tag in the frame to `unresolved`.
3. Returns a `future` handle pointing to the promise union at the beginning of the frame (§4.2.4).
4. Enqueues an async task entry into the calling worker's async-task queue.

The async task entry consists of:

* a function pointer (the async function's entry point), and
* a context pointer (the async frame pointer).

#### 13.4.2 Per-thread async-task queues

Each worker thread maintains private async-task queues distinct from the module entry-point queues described in §13.2.

Unlike module scheduling, async task scheduling requires both a code pointer and a context pointer, so each queue element is a pair `(fn_ptr, ctx_ptr)`.

To prevent pathological unbounded growth during a single scheduling pass (an async task enqueues another async task which enqueues another, etc.), workers may use the same active/inactive buffering strategy as module scheduling, but specialized for task pairs.

Scheduling point:

* At the beginning of each worker scheduling pass (before processing the module active buffer), the worker should process its async-task active queue.

Exact ordering between module work and async-task work is implementation-defined, but the runtime must ensure that async tasks are eventually executed (they must not starve behind module work forever).

#### 13.4.3 Completion and detachment

When an async task reaches completion:

* It writes its result payload into the promise union's value slot in its async frame.
* It atomically compare-exchanges the promise tag from `unresolved` to the correct tag representing the completed result arm.

If the compare-exchange succeeds, the result is now observable via `await`.

If the compare-exchange fails because the tag is `detached`, the future was dropped while the task was still unresolved. In this case the task must destroy the async frame (run any required cleanup and free the allocation).

#### 13.4.4 Awaiting

The `await` operator is defined in terms of the **promise union**: it waits until the promise tag transitions away from `unresolved`.

A `future` is a transparent handle to a promise union stored at the beginning of an async frame (§4.2.4). Using `await` on a future forwards to `await` on the underlying promise union.

Once complete, `await` destroys the async frame and returns the completed result as a union value with `unresolved` and `detached` removed.

## 14 Standard Library (overview)

The Warble standard library is accessed via `import ... in compiler`, using the pre-bound `compiler` package keyword. It consists of ordinary modules backed by `.wbl` source files, as well as **pseudo-modules** implemented directly by the compiler with no backing source file (see §10.3.3). This section covers the compiler-defined `"traits"` pseudo-module available from the outset.

### 14.1 `"traits"`

The `"traits"` module is a pseudo-module implemented directly by the compiler. It publicly exposes trait symbols used for presence checks, operator overloading, and direct compiler-recognized calls. Each trait is itself a symbol of kind `Function`, and traits are matched by **identity**, not by spelling.

The most visible operator traits include names such as `add`, `sub`, `mul`, `div`, `eq`, `lt`, and so on. The module also publicly exposes the special universal trait `any`, marker traits for broad categories such as `integral`, `floating`, `numeric`, and `arithmetic`, and callable compiler-known concepts without dedicated syntax such as `sqrt`, `pow`, `abs`, `floor`, `ceil`, `round`, `log2`, `log10`, `ln`, `sin`, `cos`, and `tan`.

##### The `any` trait

`any` is special in exactly one way: every symbol implements it by definition.

Its main role is to provide the inert left-hand side needed by binary conjunction syntax. A bare annotation like `p: add` invokes the function `add` with `p`; it does not form a conjunction. If you want a conjunction with only one substantive requirement, write `any & add` instead:

```warble
import {any, add} from "traits" in compiler;

let value: any & add = expr;
```

This lets the language keep conjunction syntax uniformly binary without treating `any` as a keyword or as a hidden default annotation.

Traits are implemented on user-defined objects by declaring enum-keyed properties:

```warble
import {add, integral} from "traits" in compiler;

let MyNumber = {
  public <add>(rhs) { return /* ... */; },
  <integral> = true,
};
```

Import aliases preserve identity:

```warble
import {add as plus} from "traits" in compiler;

let aliased = {
  public <plus>(rhs) { return /* ... */; },
};
```

This is distinct from a normal property named `add`, which does not implement the trait:

```warble
let plain = {
  public add(rhs) { return /* ... */; },
};
```

For built-in kinds, the compiler maintains a static table mapping each kind to the set of traits it satisfies. This lets literals and other built-in values participate in conjunction checks exactly the same way user-defined objects do.

Traits are also directly callable. When the callee is a compiler-known trait, the compiler emits the corresponding TAC instruction rather than a generic `Call` instruction:

```warble
import {add, log10, sqrt} from "traits" in compiler;

const result = add(lhs, rhs); // identical in execution to: const result = lhs + rhs;
                              // both lower to a single Add instruction in TAC

const magnitude = sqrt(x * x + y * y); // Sqrt instruction; no operator syntax exists for this
const scale = log10(value);            // Log10 instruction; likewise no operator syntax
```

This keeps the language surface uniform: traits are just compiler-known functions. Some of them also participate in operator syntax; others are available only by call syntax.

The standard library may also publicly expose composite requirements as conjunctions or disjunctions:

```warble
// conceptually, inside the standard library:
public const numeric = any & (integral | floating);
public const arithmetic = any & add & sub & mul & div;
```

These are still invoked through normal annotation syntax, because conjunctions and disjunctions are compile-time callables.

##### What Is and Is Not Exposed

The set of publicly exposed compiler-known traits is deliberately restricted to operations that the compiler can reason about fully:

* **Exposed**: all operations that correspond to existing syntax operators (`add`, `sub`, `mul`, `div`, `rem`, `band`, `bor`, `bxor`, `bnot`, `shl`, `shr`, `eq`, `ne`, `lt`, `le`, `gt`, `ge`, `neg`, and so on), plus numeric and math operations without operator syntax (`sqrt`, `pow`, `abs`, `floor`, `ceil`, `round`, `log2`, `log10`, `ln`, `sin`, `cos`, `tan`, and others).
* **Not exposed**: anything that would hinder optimization, compromise safety, or bypass the language's abstractions. Specifically:
  * No arbitrary control-flow instructions. Control flow is exclusively the domain of control statements (`if`, `for`, `while`, etc.).
  * No raw memory addressing. Warble has no raw pointers, and traits do not circumvent this.
  * No operations whose side effects are opaque to the compiler.

The set of publicly exposed traits will grow as the language matures. The guiding principle is: if exposing it makes the compiler's job harder or weakens its guarantees, it is not exposed.

##### Operator Overloading

Operator overloading works by importing from `"traits"` (§5.3, §14.1). Then the imported traits can be implemented on user-defined objects to define operator behavior, and they can also be called directly to invoke the corresponding compiler-known operation.

```warble
import {add, mul} from "traits" in compiler;

// Use add and mul as ordinary intrinsic calls:
const sum     = add(3, 4);     // → 7
const product = mul(3.0, 4.0); // → 12.0
```

To define operator overloads, simply implement the corresponding traits on an object. For example, to define addition and multiplication for a `Complex` type:

```warble
import {add, mul} from "traits" in compiler;
import {f64} from "core" in compiler;

let Complex(re: f64, im: f64) => {
  re,
  im,

  public <add> = rhs => Complex(this.re + rhs.re, this.im + rhs.im),
  public <mul> = rhs => Complex(this.re * rhs.re - this.im * rhs.im, this.re * rhs.im + this.im * rhs.re),
};

let a = Complex(1.0, 2.0);
let b = Complex(3.0, 4.0);
const sum     = a + b; // → Complex(4.0, 6.0)
const product = a * b; // → Complex(-5.0, 10.0)
```

##### Defined Traits

Here is an incomplete list of the traits currently defined in the `"traits"` pseudo-module, and what symbol kinds are considered to have each trait by default. This list is expected to grow over time.

Object literals may not have a trait by default, but they can implement traits by declaring enum-keyed properties as shown above. So an object literal could theoretically implement any trait, this is just about what the compiler considers to be default.

- `any`: Implemented by every symbol kind. This is the universal trait that all symbols satisfy by definition.

- `literal`: Implemented for every literal kind. The full list is `Undefined`, `Null`, `Readonly`, `Boolean`, `Integer`, `Float`, `Character`, `String`, `Array`, `Tuple`, `Object`, `Enum`, and `Function`.

- `keyword`: All literals that come from keywords. The full list is `Undefined`, `Null`, `Readonly`, and `Boolean`.

- `structured`: All literals that can be used in destructuring syntax. The full list is `Object`, `Tuple`, `Enum`, and `Array`.

- `shorthand_callable`: All literals that can be used in the shorthand call syntax. This is everything in `literal`, except for everything in `keyword`.

- `callable`: All symbols that can be invoked as functions. The full list is `Function`, `Conjunction`, `Disjunction`, and `Negation`.

- `integral`: Implemented by kind `Integer`.

- `floating`: Implemented by kind `Float`.

- `numeric`: Implemented by kinds `Integer` and `Float`.

- `borrow`: Implemented by kind `Borrow`.

### 15.1 Compiler Flags

### 15.2 Package Manager

### 15.3 IDE Integration

## 16 Best Practices & Idioms

## 17 Glossary

## 18 Appendices

### 18.1 Operator Precedence

### 18.2 Semantics Cross-References

For detailed semantics and behavior of specific constructs, see relevant chapters:

* **Declarations & Scope**: §3
* **Types & Signatures**: §4
* **Expressions & Operators**: §5
* **Functions & Calling Convention**: §6
* **Statements & Control Flow**: §7
* **Objects & Composition**: §8
* **Unions**: §4.2.2
* **Conjunctions / Disjunctions / Negations**: §4.2.3
* **Conditional Matching**: §7.3.2
* **Lifetime & Memory Model**: §9
* **Modules & Packages**: §10
* **Compile-Time & Metaprogramming**: §11
* **Error Handling & Diagnostics**: §12
* **Concurrency & Parallelism**: §13

### 18.3 Reserved Words

This appendix lists all reserved keywords in Warble. A reserved keyword is a token that is explicitly recognized by the Warble lexer and parser and cannot be redefined or used as an identifier name within the language.

Warble emphasizes minimalism; most language functionality is implemented as identifiers bound to built-in library symbols rather than reserved keywords. However, the following words form the minimal set of fundamental keywords required by the language syntax, and as such, they are strictly reserved.

#### Declaration and Binding

* **`let`** — Begins a declaration statement, introducing a new binding.

#### Declaration Modifiers

* **`mut`** — Declares a binding as mutable.
* **`const`** — Declares a binding as constant.
* **`private`** — Declares a binding or property as explicitly private. At module scope it is not exported; within an object it is accessible only in the defining object's internal context.
* **`protected`** — Declares a binding or property as protected. At module scope it is visible only within the same package; within an object it is accessible to internal lookups through transparent composition.
* **`public`** — Declares a binding or property as public. Object properties are accessible wherever the object is otherwise reachable, and module bindings are visible to authorized importers.

Omitting all three visibility modifiers selects **default visibility** (§3.1); it does not set the `Private` flag.

#### Control Flow

* **`if`** — Begins a conditional block.
* **`when`** — Begins a conditional-matching statement whose subject is tested by subsequent `is`, `has`, or `from` clauses.
* **`try`** — Begins a type-validity branch (compile-time `true`/`false` conditional).
* **`default`** — Supplies a fallback value for a statement function.
* **`else`** — Provides an alternative branch in a conditional statement.
* **`for`** — Begins a looping construct over an iterable.
* **`while`** — Begins a loop construct based on a boolean condition.
* **`do`** — Introduces a scoped block.
* **`repeat`** — Begins a loop, which can optionally end with a `while (condition)` portion.
* **`tick`** — Begins a module-level tick loop. Each iteration begins with an implicit suspension point before the body executes.
* **`assert`** — Unary prefix operator that requires its operand to be true and reports an assertion failure otherwise.
* **`await`** — Unary prefix operator that suspends the current thread while a promise is `unresolved`, repeatedly returning to the work queue between checks. Futures transparently forward `await` to their underlying promise.
* **`expect`** — Unary prefix operator that removes a union's fail arms when passing, or propagates failure via an implicit `return fail`.
* **`assume`** — Unary prefix operator that removes a union's fail arms when passing, or aborts via `panic` when failing.

#### Conditional Matching and Constraints

* **`is`** — Indicates a match clause in conditional matching and introduces a package-hash assertion in a `register` statement.
* **`from`** — Indicates a provenance match clause (and is also used in imports).
* **`has`** — Indicates a structural constraint match clause.
* **`as`** — Introduces aliases in object destructuring and supplies an import resource MIME type after the optional `in package` clause.

#### Jump Statements

* **`return`** — Returns a value from a function.
* **`yield`** — Produces a value from a generator function and suspends it.
* **`panic`** — Produces an error message and exits the program.
* **`break`** — Exits the nearest enclosing loop.
* **`continue`** — Skips to the next iteration of the nearest enclosing loop.
* **`async`** — May augment `return` and `yield` to define an async function. Async functions execute as scheduled tasks and produce a promise union that includes `unresolved` and `detached` as fail arms; calling an async function returns a future handle.
* **`pass`** — May augment `return` and `yield` to mark an arm as passing.
* **`fail`** — May augment `return` and `yield` to mark an arm as failing.

#### Module and Imports

* **`import`** — Imports a module or MIME-qualified resource. `delegate` asserts delegable standard-library access; `protected` and `public` make the imported binding visible beyond the current module.
* **`deferred`** — Reserved for possible deferred module imports; the eventual syntax and ordering rules are unsettled (§13.2.10).
* **`delegate`** — Marks a standard-library import as delegable, asserting that every permission list permits delegation of the imported module.
* **`register`** — Declares a `Package` binding for the root package of a `.wblp` URL artifact. It accepts normal declaration visibility modifiers and may include an `is` package-hash assertion and a `with` permission list.
* **`with`** — Used in a `register` statement to create a standard-library permission list for the registered package; entries preserve their imported delegation status.
* **`in`** — Used in `import` statements to specify the package to import from. Also used in `for` loops.

#### Literals

* **`undefined`** — Keyword literal that evaluates to a compiler-defined marker symbol used to mean "not provided / not set / not present".
* **`null`** — Keyword literal that evaluates to a compiler-defined marker symbol used as an absence / empty / failing state label.
* **`maximum`** — Keyword literal that evaluates to the compiler-defined `Maximum` marker symbol.
* **`minimum`** — Keyword literal that evaluates to the compiler-defined `Minimum` marker symbol.
* **`readonly`** — Keyword literal that evaluates to a compiler-defined marker symbol used as an immutable-interface policy contract for libraries.
* **`true`** — Boolean literal for logical truth.
* **`false`** — Boolean literal for logical falsehood.

#### Special Compiler Reserved

* **`this`** — Resolves to the top topic symbol.
* **`that`** — Resolves to the second-to-top topic symbol.
* **`compiler`** — Pre-bound keyword symbol of kind `Package` that represents the standard library. Implicitly available in every module without needing to be registered. Used with `in compiler` in import statements to access standard library modules.

---

#### Important Notes:

* The modifier keywords (`mut`, `const`, `private`, `protected`, `public`) are reserved and participate directly in declaration syntax.

This reserved keyword set is deliberately minimal and focused on structural, syntactic, and foundational compiler-level operations, preserving maximum flexibility for user-defined functionality within Warble.