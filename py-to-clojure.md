# From Python to Clojure: A Comprehensive Guide

## Table of Contents

1. [Mental Model Shift](#1-mental-model-shift)
2. [The Environment](#2-the-environment)
3. [Basic Syntax](#3-basic-syntax)
4. [Data Types](#4-data-types)
5. [Variables and Binding](#5-variables-and-binding)
6. [Functions](#6-functions)
7. [Control Flow](#7-control-flow)
8. [Collections](#8-collections)
9. [Sequences and Lazy Evaluation](#9-sequences-and-lazy-evaluation)
10. [Destructuring](#10-destructuring)
11. [Namespaces and Modules](#11-namespaces-and-modules)
12. [Macros](#12-macros)
13. [Concurrency](#13-concurrency)
14. [Protocols and Multimethods](#14-protocols-and-multimethods)
15. [Error Handling](#15-error-handling)
16. [Java Interop](#16-java-interop)
17. [I/O and Side Effects](#17-io-and-side-effects)
18. [Testing](#18-testing)
19. [Build Tools and Dependencies](#19-build-tools-and-dependencies)
20. [Common Patterns and Idioms](#20-common-patterns-and-idioms)
21. [Transducers](#21-transducers)
22. [core.async](#22-coreasync)
23. [Debugging and REPL](#23-debugging-and-repl)
24. [Style and Conventions](#24-style-and-conventions)

---

## 1. Mental Model Shift

This is the most important section. Before writing a single line, you need to understand how Clojure differs fundamentally from Python.

### Python thinks in objects and mutation. Clojure thinks in values and transformation.

In Python, your program is a sequence of instructions that mutate state. Objects have identity and you change them over time. In Clojure, your program is a series of **transformations on immutable values**. Data doesn't change — you produce new data from old data.

```python
# Python - mutation is normal
my_list = [1, 2, 3]
my_list.append(4)      # mutates my_list
my_list[0] = 99        # mutates my_list
# my_list is now [99, 2, 3, 4]
```

```clojure
;; Clojure - values never change
(def my-list [1 2 3])
(conj my-list 4)       ; → [1 2 3 4]  (new vector, my-list unchanged)
(assoc my-list 0 99)   ; → [99 2 3]   (new vector, my-list unchanged)
;; my-list is still [1 2 3]
```

### Follow the old and new values

A **value** is the data at one moment. A **binding** gives a name to a value.
An immutable operation returns a new value; it does not move the old name to
that value for you. Use the returned value in the next expression:

```clojure
(let [before [10 20]
      after (conj before 30)]
  [before after])
; => [[10 20] [10 20 30]]
```

First, `before` names the two-element vector. Next, `conj` returns a vector
with one more element, and `after` names it. Both values remain usable.
Persistent means old versions remain available; it does not mean saved to disk.
Java objects obtained through interop can still be mutable, so the guarantee
here concerns Clojure's persistent collections.

### The Three Pillars

**1. Immutability by default** — Data structures cannot be changed. All operations return new data structures. This eliminates an entire class of bugs.

**2. Pure functions preferred** — Functions that take values and return values, with no side effects. The same input always produces the same output. Programs become easier to reason about, test, and parallelize.

**3. Explicit side effects** — Mutation exists but is explicit and controlled through reference types (`atom`, `ref`, `agent`). You always know when something is changing state.

### Clojure is a Lisp on the JVM

Clojure compiles to JVM bytecode, which means:

- You get access to the entire Java ecosystem
- Performance is close to Java
- Startup time is slow (JVM warmup) — mitigated by tools like `clj` with socket REPL
- ClojureScript compiles to JavaScript for browser/Node.js use

### Everything is Data

In Clojure, code is data. This is the core Lisp insight. A function call `(+ 1 2)` is literally a list containing the symbol `+` and the numbers `1` and `2`. This makes metaprogramming (macros) natural and powerful.

### Persistent Data Structures

Clojure's immutable collections are **structurally shared** — when you "change" a collection, the new version shares most of its structure with the old version. This makes immutability efficient, not slow:

```
Original: [1 2 3 4 5]
After (assoc v 2 99): [1 2 99 4 5]

These two vectors share nodes in memory — only the changed path is new.
O(log32 n) for most operations, effectively O(1) in practice.
```

---

## 2. The Environment

### Installation

```bash
# Install Clojure CLI tools (recommended)
# macOS
brew install clojure/tools/clojure

# Linux
curl -L -O https://github.com/clojure/brew-install/releases/latest/download/linux-install.sh
chmod +x linux-install.sh
sudo ./linux-install.sh

# Verify
clj --version
```

### The REPL

The Clojure REPL (Read-Eval-Print Loop) is central to the development workflow. Unlike Python's REPL which is mostly for quick tests, Clojure developers write entire programs interactively through the REPL:

```bash
clj
```

At the REPL, enter the expressions after the prompt. The lines below show
an example session, including the returned values:

```text
user=> (+ 1 2 3)
6
user=> (str "Hello, " "World!")
"Hello, World!"
user=> (def x 42)
#'user/x
user=> x
42
```

### Reading the examples in this guide

Enter each complete Clojure expression at the REPL, without the `user=>`
prompt. A comment beginning `; =>` shows the returned value. Printing is a
separate action: `println` writes text and then returns `nil`.

```clojure
(+ 2 3)             ; => 5
(str "sum=" (+ 2 3)) ; => "sum=5"
(println "sum=" 5)   ; prints: sum= 5
                    ; returns: nil
```

A REPL may therefore display both printed text and `nil`. Definitions such as
`def` normally display a Var reference such as `#'user/x`; evaluating `x`
afterward shows its value. A code block containing `...`, application functions
such as `fetch-user`, or a named source file is a template that needs that
application context. Small examples with all inputs supplied can be evaluated
on their own. Keep definitions from a section in the same REPL namespace.

### Project Structure

```bash
# Create a new project with deps.edn (modern approach)
# deps.edn is like Python's pyproject.toml + setup.cfg

my-project/
├── deps.edn           # dependencies and build config
├── src/
│   └── my_project/   # note: hyphens in ns → underscores in dirs
│       └── core.clj  # main namespace
├── test/
│   └── my_project/
│       └── core_test.clj
└── resources/         # static files, config
```

```clojure
;; deps.edn
{:paths ["src" "resources"]
 :deps {org.clojure/clojure {:mvn/version "1.11.1"}}
 :aliases
 {:test {:extra-paths ["test"]
         :extra-deps {io.github.cognitect-labs/test-runner
                      {:git/tag "v0.5.1" :git/sha "dfb30dd"}}
         :main-opts ["-m" "cognitect.test-runner"]}
  :dev {:extra-deps {nrepl/nrepl {:mvn/version "1.0.0"}}}}}
```

Python equivalent:

```toml
# pyproject.toml
[build-system]
requires = ["setuptools"]

[project]
name = "my-project"
version = "0.1.0"
dependencies = []

[project.optional-dependencies]
test = ["pytest"]
dev = ["ipython"]
```

### Leiningen (Alternative Build Tool)

```bash
# Leiningen is the older, also widely used build tool
# Like a combination of pip, virtualenv, and setuptools

lein new app my-project
cd my-project
lein repl        # start REPL
lein test        # run tests
lein run         # run main
lein uberjar     # build standalone JAR
```

```clojure
;; project.clj (Leiningen)
(defproject my-project "0.1.0-SNAPSHOT"
  :description "My Clojure project"
  :dependencies [[org.clojure/clojure "1.11.1"]]
  :main my-project.core)
```

### Editor Setup

The best Clojure editors have REPL integration where you evaluate code directly from your editor:

- **Emacs + CIDER**: the gold standard
- **VS Code + Calva**: most accessible for newcomers
- **IntelliJ + Cursive**: best IDE experience
- **Neovim + Conjure**: for vim users

All of them connect to a running nREPL server and let you:

- Evaluate the expression under the cursor
- Evaluate the whole file
- Inspect values inline
- Navigate to definitions

---

## 3. Basic Syntax

### Everything is a Function Call (Almost)

```python
# Python - different syntax for different constructs
result = add(1, 2)      # function call
x = 5                   # assignment
if x > 3: ...           # statement
for i in range(5): ...  # statement
```

```clojure
;; Clojure - everything is an expression in prefix form
(add 1 2)               ; function call
(def x 5)               ; var definition
(if (> x 3) ...)        ; expression (returns a value)
(dotimes [i 5] ...)     ; expression
```

### Prefix Notation

Arithmetic and comparison operators are functions called in prefix form.
Short-circuiting constructs such as `and` and `or` are macros:

```python
# Python - infix operators
1 + 2 + 3 + 4
x > 3 and y < 10
not True
```

```clojure
;; Clojure - prefix, can take multiple args
(+ 1 2 3 4)          ; → 10
(and (> x 3) (< y 10))
(not true)
```

Arithmetic never has ambiguity:

```python
2 + 3 * 4    # = 14 (need to know precedence)
```

```clojure
(+ 2 (* 3 4))    ; = 14: multiply first, then add
(* (+ 2 3) 4)    ; = 20: add first, then multiply
```

### Read the delimiters before reading the names

A **form** is a piece of Clojure source that the reader recognizes as one unit.
Parentheses group a call, square brackets hold vector data or bindings, and
braces hold map entries. The same bracket shape can have a different role
because the surrounding form decides how to interpret it.

```clojure
(+ 2 (* 3 4))                    ; => 14
[2 (+ 3 4)]                     ; => [2 7]
{:name "Ada" :score (+ 2 3)}     ; => {:name "Ada", :score 5}
(let [score 5] (+ score 1))      ; => 6
```

In the first form, evaluate `(* 3 4)` to get `12`, then call `(+ 2 12)`.
In the last form, `[score 5]` is a binding vector: a name followed by its value.
The body `(+ score 1)` uses that name and supplies the result of the `let`.
`let`, `if`, and `def` have evaluation rules of their own; they are not
ordinary functions. For example, `if` evaluates only the chosen branch.

A **symbol** names something to look up. A **keyword** is a value that names
itself. Quoting with `'` asks for data rather than evaluating the next form:

```clojure
(let [label "Ada"]
  [label :label 'label])         ; => ["Ada" :label label]
'(+ 1 2)                        ; => (+ 1 2), a list of data
(+ 1 2)                         ; => 3, the evaluated call
(= :name "name")                ; => false
(get {:name "Ada"} "name")      ; => nil: different keys
```

The punctuation is part of the reader syntax: `#{...}` creates a set,
`#"..."` creates a regular expression, and `#(...)` creates an anonymous
function. These three uses of `#` are different constructs, not interchangeable
ways to quote text. Strings always use double quotes; `'hello` is a quoted
symbol, not a string.

### Literals

```clojure
;; Numbers
42          ; Long (64-bit integer)
42N         ; BigInteger (arbitrary precision)
3.14        ; Double
3.14M       ; BigDecimal (exact)
22/7        ; Ratio (exact fraction!)
0xff        ; hex → 255
2r1010      ; binary → 10
8r17        ; octal → 15

;; Strings
"hello"
"line1\nline2"
"tab\there"

;; Characters
\a          ; the character 'a'
\newline    ; newline character
\space      ; space character
\tab        ; tab character

;; Booleans
true
false

;; Nil
nil         ; null / None / null pointer

;; Keywords (like Ruby symbols or Elixir atoms)
:name
:user/name  ; namespaced keyword
::name      ; auto-namespace to current ns

;; Symbols
foo
my-func
+           ; + is just a symbol that refers to a function
```

### Keywords: A Critical Clojure Concept

Keywords have no Python equivalent but are extremely common in Clojure. They are like strings that evaluate to themselves and are used as map keys, option flags, and enumerations:

```clojure
:name          ; evaluates to :name
:status        ; evaluates to :status
:ok            ; common as a status value

;; Keywords are functions that look themselves up in maps!
(def person {:name "Alice" :age 30})
(:name person)     ; → "Alice"  (keyword as function)
(:age person)      ; → 30
(:city person "NYC") ; → "NYC"  (default value)
```

### Comments

```clojure
;; Double semicolon for top-level comments (conventional)
; Single semicolon for inline comments

;; Line comment
(def x 5)   ; x is five

;; Block comment (form comment — comments out an entire expression)
#_(this entire form is ignored
   even if it spans multiple lines)

;; Rich comment block — source retained for REPL experiments, not evaluated
;; Convention for REPL experiments at the bottom of files
(comment
  (start-server! {:port 3000})
  (stop-server!)
  (run-tests))
```

### Whitespace and Formatting

Commas are whitespace in Clojure:

```clojure
;; These are identical:
{:a 1, :b 2, :c 3}
{:a 1 :b 2 :c 3}

;; Commas sometimes aid readability in maps:
{:name "Alice", :age 30, :city "NYC"}
```

---

## 4. Data Types

### Type Comparison Table

| Python         | Clojure                 | Notes                      |
| -------------- | ----------------------- | -------------------------- |
| `int`          | `Long` / `BigInteger`   | `42` or `42N`              |
| `float`        | `Double` / `BigDecimal` | `3.14` or `3.14M`          |
| `complex`      | no built-in             | use library                |
| `str`          | `String`                | immutable, Java strings    |
| `bool`         | `Boolean`               | `true`/`false`             |
| `None`         | `nil`                   | also falsy                 |
| `list`         | `vector` / `list`       | `[1 2 3]` / `(list 1 2 3)` |
| `tuple`        | `vector`                | `[1 2 3]`                  |
| `dict`         | `map`                   | `{:a 1 :b 2}`              |
| `set`          | `set`                   | `#{1 2 3}`                 |
| `frozenset`    | `set`                   | all sets are immutable     |
| class instance | `record` / `map`        |                            |
| `bytes`        | `byte-array`            | Java byte array            |

### Numbers

```clojure
;; Integer arithmetic is exact
(+ 1000000000 2000000000)  ; → 3000000000 (within Long range)

;; Use N for arbitrary precision
(* 1000000000N 1000000000N) ; → 1000000000000000000N

;; Ratios are exact fractions (no floating point error!)
(/ 1 3)         ; → 1/3  (not 0.333...)
(+ 1/3 2/3)     ; → 1    (exact!)
(* 3 1/3)       ; → 1

;; Coerce to float when needed
(double 1/3)    ; → 0.3333333333333333

;; Math functions
(Math/abs -5)       ; → 5       (Java interop)
(Math/sqrt 16.0)    ; → 4.0
(Math/pow 2 10)     ; → 1024.0
(max 1 2 3)         ; → 3
(min 1 2 3)         ; → 1
(mod 10 3)          ; → 1
(quot 10 3)         ; → 3   (truncating division)
(rem 10 3)          ; → 1   (remainder, sign follows dividend)
(inc 5)             ; → 6   (increment)
(dec 5)             ; → 4   (decrement)
(zero? 0)           ; → true
(pos? 1)            ; → true
(neg? -1)           ; → true
(even? 4)           ; → true
(odd? 3)            ; → true
```

### Exact numbers and numeric conversion

A ratio such as `1/3` keeps a numerator and denominator. A decimal literal
without a suffix, such as `0.1`, is a floating point approximation. Choose an
exact representation when the calculation requires it; converting an already
rounded double afterward does not recover the original decimal intent.

```clojure
[(/ 1 2) (/ 1.0 2)]  ; => [1/2 0.5]
(+ 0.1M 0.2M)        ; => 0.3M
(quot 7 2)           ; => 3
(rem 7 2)            ; => 1
```

`/` means division, `quot` gives the truncated integer quotient, and `rem`
gives the remainder. Ordinary fixed-width integer arithmetic can overflow;
use `N` literals or the promoting operators `+'` and `*'` when larger integers
are required. Numeric suffixes are part of the literal, not function calls.

### Strings

```clojure
;; String operations
(count "hello")                 ; → 5      (like len())
(str "hello" " " "world")       ; → "hello world"  (concat)
(str 42)                        ; → "42"   (any value to string)
(subs "hello" 1 3)              ; → "el"   (like "hello"[1:3])
(.toUpperCase "hello")          ; → "HELLO" (Java method)
(.toLowerCase "HELLO")          ; → "hello"
(clojure.string/upper-case "hello")   ; → "HELLO"  (Clojure wrapper)
(clojure.string/lower-case "HELLO")   ; → "hello"
(clojure.string/trim "  hello  ")     ; → "hello"
(clojure.string/split "a,b,c" #",")   ; → ["a" "b" "c"]
(clojure.string/join ", " ["a" "b"])  ; → "a, b"
(clojure.string/starts-with? "hello" "hel") ; → true
(clojure.string/ends-with? "hello" "lo")    ; → true
(clojure.string/includes? "hello" "ell")    ; → true
(clojure.string/replace "hello" "l" "r")    ; → "herro"
(clojure.string/blank? "")              ; → true
(clojure.string/blank? "  ")            ; → true

;; Require the namespace first:
(require '[clojure.string :as str])
;; Then use:
(str/upper-case "hello")
(str/split "a,b,c" #",")
```

### String Formatting

```python
# Python
f"Hello, {name}! You are {age} years old."
"Hello, {}!".format(name)
"Hello, %s!" % name
```

```clojure
;; format (Java's String.format)
(format "Hello, %s! You are %d years old." name age)

;; str for concatenation
(str "Hello, " name "! You are " age " years old.")

;; Clojure has no f-string equivalent built-in
;; Libraries like clojure.pprint or stencil fill this gap
;; Or use format:
(format "%.2f" 3.14159)  ; → "3.14"
```

### Characters

```clojure
\a          ; character literal
\A          ; uppercase A
\1          ; character '1'
\space      ; space
\newline    ; newline
\tab        ; tab

(char 65)   ; → \A  (from int)
(int \A)    ; → 65  (to int)
(char? \a)  ; → true
```

### Booleans and Truthiness

Critical difference from Python:

```clojure
;; In Clojure, ONLY nil and false are falsy
;; Everything else (including 0, "", []) is truthy!

(if 0   "yes" "no")   ; → "yes"  (unlike Python!)
(if ""  "yes" "no")   ; → "yes"  (unlike Python!)
(if []  "yes" "no")   ; → "yes"  (unlike Python!)
(if nil "yes" "no")   ; → "no"
(if false "yes" "no") ; → "no"

;; Empty collections are truthy in Clojure too
;; Python: 0, "", [], {}, 0.0, set() are all falsy
;; Clojure: only nil and false are falsy
```

---

## 5. Variables and Binding

### Vars (Global Definitions)

```python
# Python
x = 42
MY_CONSTANT = "hello"
message = "initial"
message = "changed"  # reassignment is normal
```

```clojure
;; def: create a var (global in a namespace)
(def x 42)
(def my-constant "hello")

;; Vars are not variables — redefining is possible but discouraged
;; Use def only for things that are truly global and stable
(def message "initial")
;; Redefining is possible but signals a design smell:
(def message "changed")   ; works but avoid this pattern
```

### Local Bindings with let

```python
# Python - local variables in functions are automatic
def foo():
    x = 10
    y = 20
    return x + y
```

```clojure
;; let: create local bindings (immutable)
(let [x 10
      y 20]
  (+ x y))   ; → 30

;; let bindings are sequential (like Python's walrus in a chain):
(let [x 10
      y (* x 2)    ; can reference x
      z (+ x y)]  ; can reference x and y
  z)   ; → 30

;; Unlike Python, you can't reassign a let binding:
(let [x 10]
  (def x 20)   ; BAD - don't do this
  x)           ; → 10: the local x still wins over the namespace Var
```

### A binding vector is a sequence of name/value pairs

Read `[x 10 y (* x 2)]` as “bind `x` to `10`, then bind `y` to twice `x`.”
There is no assignment operator between each name and value. The body may have
several expressions; its last expression is the returned value.

```clojure
(let [x 10
      y (* x 2)]
  (str "temporary: " y) ; evaluated, but this value is not returned
  [x y])               ; => [10 20]
```

`def` creates or updates a namespace Var. A local binding in `let` is a
different name lookup and cannot be reassigned by `def`. Use another binding
to name the next value, or an atom when the program needs changing shared state.
`@counter` is reader shorthand for `(deref counter)`: read the current value
inside the reference. It is not an ordinary dereference of every Clojure value.

### Destructuring in let

```python
# Python
a, b, c = [1, 2, 3]
first, *rest = [1, 2, 3, 4]
x, y = point  # if point is a tuple
```

```clojure
;; Sequential destructuring (vectors/lists)
(let [[a b c] [1 2 3]]
  (+ a b c))   ; → 6

(let [[first & rest] [1 2 3 4]]
  [first rest])   ; → [1 (2 3 4)]

(let [[a _ c] [1 2 3]]   ; _ is convention for "ignore"
  [a c])   ; → [1 3]

;; Map destructuring
(let [{:keys [name age]} {:name "Alice" :age 30}]
  (str name " is " age))   ; → "Alice is 30"

;; With defaults
(let [{:keys [name age]
       :or {age 18}} {:name "Bob"}]
  age)   ; → 18 (default)

;; Nested
(let [{:keys [name]
       {:keys [city]} :address}
     {:name "Alice" :address {:city "NYC"}}]
  (str name " lives in " city))
```

### Atoms: Managed Mutable State

When you need state that changes over time, use an `atom`:

```python
# Python - mutable state is the default
class Counter:
    def __init__(self):
        self.count = 0

    def increment(self):
        self.count += 1
```

```clojure
;; Clojure - explicit mutable state with atom
(def counter (atom 0))

;; Read the current value with @
@counter          ; → 0

;; Update with swap! (applies a function to current value)
(swap! counter inc)    ; → 1
(swap! counter + 5)    ; → 6
(swap! counter (fn [n] (* n 2)))  ; → 12

;; Reset to a specific value
(reset! counter 0)     ; → 0
@counter               ; → 0

;; swap! is atomic — safe for concurrent use
;; It may retry if another thread changes the value simultaneously
```

### The Four Reference Types

| Type    | Use case           | Coordination     | Async        |
| ------- | ------------------ | ---------------- | ------------ |
| `atom`  | independent state  | uncoordinated    | synchronous  |
| `ref`   | coordinated state  | STM transactions | synchronous  |
| `agent` | independent state  | uncoordinated    | asynchronous |
| `var`   | thread-local state | per-thread       | synchronous  |

---

## 6. Functions

### Defining Functions

```python
def greet(name, greeting="Hello"):
    """Greet someone."""
    return f"{greeting}, {name}!"
```

```clojure
(defn greet
  "Greet someone."
  ([name] (greet name "Hello"))           ; 1-arg version
  ([name greeting]                         ; 2-arg version
   (str greeting ", " name "!")))

(greet "Alice")           ; → "Hello, Alice!"
(greet "Bob" "Hi")        ; → "Hi, Bob!"
```

### Read a function definition from left to right

`defn` takes the function name, an optional documentation string, a parameter
vector, and a body. Parameters are local bindings. There is no `return`
keyword: the body's last expression supplies the result.

```clojure
(defn add-tax [price tax]
  (let [total (+ price tax)]
    total))
(add-tax 10 2)                  ; => 12
((fn [price] (+ price 2)) 10)    ; => 12
(#(+ % 2) 10)                   ; => 12
```

The last two calls use equivalent anonymous functions. In `#(+ % 2)`, `%`
means the first argument; `%1` means the same thing and `%2` means the second.
Use `(fn [item] ...)` when naming parameters makes the expression easier to
read. Nested `#(...)` shorthand is not supported; use named `fn` parameters
for an inner function. A zero-argument function is `(fn [] "Hello")` or
`#(str "Hello")`; `#"Hello"` is a regex, which cannot serve as that function.

A function's **arity** is how many arguments it accepts. `[a b]` accepts two;
`[a & more]` accepts one required argument and gathers the rest into `more`.
Calling with the wrong arity raises an error rather than filling missing
parameters automatically.

### Parameter Variations

```clojure
;; Required parameters
(defn foo [a b c] ...)

;; Variadic (rest) parameters
(defn foo [a b & more] ...)
;; more is a seq of remaining args (like *args in Python)

(defn sum [& nums]
  (apply + nums))

(sum 1 2 3 4 5)   ; → 15

;; Keyword arguments (via destructuring)
(defn create-user [{:keys [name age email]
                    :or {age 18 email "none"}}]
  {:name name :age age :email email})

(create-user {:name "Alice" :age 30 :email "alice@example.com"})
(create-user {:name "Bob"})   ; age=18, email="none" by default
```

### Anonymous Functions

```python
# Python
square = lambda x: x * x
add = lambda x, y: x + y
```

```clojure
;; Full syntax
(fn [x] (* x x))
(fn [x y] (+ x y))

;; Shorthand syntax #() — very common
#(* % %)         ; single arg: % refers to it
#(+ %1 %2)       ; multiple args: %1, %2, %3, etc.
#(apply + %&)    ; %& is the rest args

;; Examples:
(map #(* % %) [1 2 3 4 5])     ; → (1 4 9 16 25)
(filter #(> % 2) [1 2 3 4 5])  ; → (3 4 5)
(reduce #(+ %1 %2) [1 2 3])    ; → 6

;; Assign to a var
(def square #(* % %))
(square 5)   ; → 25
```

### Higher-Order Functions

```python
# Python
numbers = [1, 2, 3, 4, 5]
squares = list(map(lambda x: x**2, numbers))
evens = list(filter(lambda x: x % 2 == 0, numbers))
total = sum(numbers)
```

```clojure
(def numbers [1 2 3 4 5])

(map #(* % %) numbers)          ; → (1 4 9 16 25)
(filter even? numbers)          ; → (2 4)
(reduce + numbers)              ; → 15
(reduce + 0 numbers)            ; → 15 (with initial value)

;; map and filter return lazy sequences; reduce returns the accumulated value
;; Usually that's fine — they behave like sequences

;; apply: spread a collection as arguments
(apply + [1 2 3 4 5])   ; → 15  (like calling a function with Python's *args)
(apply str ["a" "b" "c"]) ; → "abc"

;; comp: function composition
(def inc-and-double (comp #(* % 2) inc))
(inc-and-double 3)   ; → 8  (* (inc 3) 2)

;; partial: partial application
(def add5 (partial + 5))
(add5 3)   ; → 8

;; Python equivalent:
;; from functools import partial
;; add5 = partial(operator.add, 5)
```

### Trace map, filter, and reduce separately

A higher-order function takes or returns a function. Pass `inc`, the function
value, when a transformation needs it. `(inc 4)` calls that function now and
produces the number `5`, which is a different kind of argument.

```clojure
(mapv inc [1 2 3])                    ; => [2 3 4]
(vec (filter even? [2 3 4]))          ; => [2 4]
(reduce + 0 [2 4])                   ; => 6
```

`mapv` calls `inc` once for each input and collects results in a vector.
`filter` keeps inputs for which its predicate returns a truthy result.
`reduce` starts with `0`, then calls `(+ 0 2)` to get `2`, then `(+ 2 4)` to
get `6`. The accumulator is the result passed from one reduction step to the
next. An explicit initial value also defines the result for empty input:
`(reduce + 0 [])` returns `0`.

`apply` solves a different problem: `(apply + [2 3 4])` calls `(+ 2 3 4)`.
It spreads the final collection into arguments. `partial` saves leading
arguments for a later call: `((partial + 2) 3)` is `(+ 2 3)`, or `5`.
`comp` builds a function that runs right to left:
`((comp str inc) 4)` is `(str (inc 4))`, returning `"5"`.

### Closures

```python
def make_adder(n):
    def adder(x):
        return x + n
    return adder

add5 = make_adder(5)
add5(3)  # → 8
```

```clojure
(defn make-adder [n]
  (fn [x] (+ x n)))   ; closes over n

(def add5 (make-adder 5))
(add5 3)   ; → 8

;; Closures over mutable atoms:
(defn make-counter []
  (let [count (atom 0)]
    {:increment #(swap! count inc)
     :decrement #(swap! count dec)
     :value     #(deref count)}))

(def c (make-counter))
((:increment c))   ; → 1
((:increment c))   ; → 2
((:value c))       ; → 2
```

### Threading Macros: The Pipeline Pattern

This is one of the most important Clojure idioms. It replaces nested function calls with a readable pipeline, similar to Python's method chaining:

```python
# Python - nested calls (read inside-out)
result = sorted(filter(lambda x: x > 2, map(lambda x: x * 2, [1, 2, 3, 4, 5])))

# Python - method chaining (more readable)
result = (pd.DataFrame(data)
          .query("value > 2")
          .assign(doubled=lambda df: df.value * 2)
          .sort_values("doubled"))
```

```clojure
;; Without threading — nested, read inside-out
(sort (filter #(> % 4) (map #(* % 2) [1 2 3 4 5])))

;; With -> (thread-first): inserts as FIRST argument
(-> {:age 30}
    (assoc :name "Alice")
    (update :age inc))   ; => {:age 31, :name "Alice"}

;; With ->> (thread-last): inserts as LAST argument — use for sequences
(->> [1 2 3 4 5]
     (map #(* % 2))       ; → (2 4 6 8 10)
     (filter #(> % 4))    ; → (6 8 10)
     (sort)               ; → (6 8 10)
     (take 2))            ; → (6 8)
; Reads top to bottom like a pipeline!

;; -> (thread-first) — use for object-style operations
(-> "hello world"
    (clojure.string/upper-case)    ; "HELLO WORLD"
    (clojure.string/split #" ")   ; ["HELLO" "WORLD"]
    (first))                       ; "HELLO"

;; as-> for mixed threading
(as-> 5 x
  (* x 2)     ; x = 10
  (+ x 3)     ; x = 13
  (str "Result: " x))  ; → "Result: 13"

;; some-> (short-circuits on nil)
(some-> {:user {:name "Alice"}}
        :user
        :name
        clojure.string/upper-case)  ; → "ALICE"

(some-> {:user nil}
        :user
        :name
        clojure.string/upper-case)  ; → nil (short-circuits at :user)
```
### How `->` and `->>` insert the previous value

Both macros pass the previous value into the next call. They rewrite code;
they do not create threads or run steps concurrently. The difference is the
argument position where each macro inserts that value.

`->` inserts the value as the **first argument after the function name**:

```clojure
(-> {:name "Ada"}
    (assoc :age 31)
    (update :age inc)
    :age)
; => 32

;; The same ordinary nested calls:
(:age (update (assoc {:name "Ada"} :age 31) :age inc))
; => 32
```

1. `(assoc {:name "Ada"} :age 31)` produces `{:name "Ada" :age 31}`.
2. `(update {:name "Ada" :age 31} :age inc)` produces age `32`.
3. `(:age {:name "Ada" :age 32})` returns `32`.

`assoc` has the shape `(assoc MAP KEY VALUE)`, so the map belongs first.
A bare step such as `:age` or `inc` is treated as a one-argument call.

`->>` inserts the value as the **last argument**:

```clojure
(->> [1 2 3]
     (map inc)
     (filter even?)
     (into []))
; => [2 4]

;; The same ordinary nested calls:
(into [] (filter even? (map inc [1 2 3])))
; => [2 4]
```

1. `(map inc [1 2 3])` produces the sequence `(2 3 4)` when consumed.
2. `(filter even? '(2 3 4))` keeps `(2 4)`.
3. `(into [] '(2 4))` collects those values into `[2 4]`.

`map` has the shape `(map FUNCTION COLLECTION)`, so the collection belongs
last. Choose by the signatures of the functions in your pipeline: `assoc`,
`update`, and string functions commonly fit `->`; `map`, `filter`, and `reduce`
commonly fit `->>`. This is an argument-position rule, not a rule about the
value's type. `(-> [1 2] (conj 3))` works because `conj` takes its collection
first. `(->> [1 2] (map inc))` works because `map` takes its collection last.

If positions change between steps, `as->` gives the intermediate value a name:

```clojure
(as-> [1 2 3] value
  (map inc value)
  (conj (vec value) 9))
; => [2 3 4 9]
```

`value` first names the input vector, then the mapped sequence, then the final
vector. Use this explicit name when insertion at one fixed position would make
the calls incorrect or hard to follow.


---

## 7. Control Flow

### If and Its Relatives

```python
if x > 0:
    print("positive")
elif x < 0:
    print("negative")
else:
    print("zero")
```

```clojure
;; if: exactly two branches, returns a value
(if (> x 0)
  "positive"
  "not positive")

;; if with side effects needs do (like progn in Emacs Lisp)
(if (> x 0)
  (do (println "positive")
      (log-it x)
      "positive")
  "not positive")

;; cond: multiple branches (like elif chain)
(cond
  (> x 0) "positive"
  (< x 0) "negative"
  :else   "zero")       ; :else is just a truthy keyword, convention

;; condp: cond with a shared predicate/value
(condp = status
  :ok      "Success"
  :error   "Failed"
  :pending "Waiting"
  "Unknown")             ; default (no test)

;; case: constant dispatch (like switch, must be compile-time constants)
(case day
  :monday    "Start of week"
  :friday    "End of week"
  (:saturday :sunday) "Weekend"  ; multiple values → same result
  "Midweek")            ; default

;; when: if without else (returns nil if false)
(when (> x 0)
  (println "positive")
  (* x 2))              ; returns value of last expression

;; when-not: inverted when
(when-not (empty? coll)
  (first coll))

;; if-let: bind and test in one
(if-let [user (find-user id)]
  (str "Found: " (:name user))
  "User not found")

;; when-let: like if-let without else
(when-let [result (expensive-operation)]
  (process result))
```

### Loop and Recur

Clojure does not have `for` loops that mutate a variable. Instead it has `loop`/`recur` for explicit recursion, and sequence operations for most iteration:

```python
# Python imperative loop
result = 0
for i in range(1, 11):
    result += i
```

```clojure
;; Idiomatic: use sequence functions
(reduce + (range 1 11))   ; → 55

;; loop/recur: explicit tail recursion (when you need manual control)
(loop [i 1
       result 0]
  (if (> i 10)
    result
    (recur (inc i) (+ result i))))   ; → 55

;; recur jumps back to the loop binding with new values
;; It's a TCO (tail call optimization) construct
;; The JVM doesn't support TCO natively so recur is how you do it

;; Recursive function with recur
(defn factorial [n]
  (loop [n n acc 1]
    (if (zero? n)
      acc
      (recur (dec n) (* acc n)))))

(factorial 10)   ; → 3628800
```

### For (Sequence Comprehension)

```python
# Python list comprehension
squares = [x**2 for x in range(10) if x % 2 == 0]
pairs = [(x, y) for x in [1,2,3] for y in [4,5,6]]
```

```clojure
;; Clojure for is a sequence comprehension (returns lazy seq)
(for [x (range 10)
      :when (even? x)]
  (* x x))
; → (0 4 16 36 64)

;; Multiple bindings → cartesian product (like nested for in Python)
(for [x [1 2 3]
      y [4 5 6]]
  [x y])
; → ([1 4] [1 5] [1 6] [2 4] [2 5] [2 6] [3 4] [3 5] [3 6])

;; With :let and :while
(for [x (range 10)
      :let [squared (* x x)]
      :while (< squared 50)]   ; stop when condition fails
  squared)
; → (0 1 4 9 16 25 36 49)

;; for is LAZY — use doall to force evaluation
(doall (for [x (range 3)] (println x)))
```

### doseq: Iteration for Side Effects

```python
for item in collection:
    print(item)
```

```clojure
;; doseq: like for but for side effects, returns nil
(doseq [item collection]
  (println item))

;; Multiple bindings
(doseq [x [1 2 3]
        y [:a :b]]
  (println x y))
```
### Which expressions run, and what comes back?

Only `nil` and `false` are false in a condition. Zero, empty strings, empty
vectors, and empty maps are all true. `if` accepts one expression per branch;
wrap several expressions in `do` when needed. `do` returns its last value.

```clojure
(if [] :present :absent)       ; => :present
(if false :yes)               ; => nil (else may be omitted)
(if true
  (do (str "not printed") :done)
  :skipped)                   ; => :done
(cond (< 3 0) :negative
      (zero? 3) :zero
      :else :positive)        ; => :positive
```

`cond` reads test/result pairs from top to bottom and evaluates only the result
for the first truthy test. `:else` is a truthy keyword used by convention for
the final fallback. If no test matches, `cond` returns `nil`. `case` compares
against literal alternatives, so use `cond` for ranges or predicate tests.

For `loop`/`recur`, trace the bindings rather than looking for mutation:

```clojure
(loop [remaining [2 3]
       total 0]
  (if (empty? remaining)
    total
    (recur (rest remaining) (+ total (first remaining)))))
; => 5
```

The binding states are `[[2 3] 0]`, then `[(3) 2]`, then `[() 5]`.
Each `recur` supplies one next value per loop binding, computed from the old
bindings. It must be in tail position: its result must be the whole result of
the branch. You cannot place another calculation after `recur` or recur across
a `try` boundary. Use `doseq` for repeated effects, `map` for new values, and
`reduce` when a running result expresses the operation directly.


---

## 8. Collections

Clojure's four core collection types are all immutable and persistent.

### Vectors

Vectors are Clojure's sequential, indexed collection. Unlike Python lists they're immutable but structurally shared:

```python
# Python list
lst = [1, 2, 3, 4, 5]
lst[2]        # 3
lst[1:4]      # [2, 3, 4]
lst.append(6) # mutates
```

```clojure
;; Vector literal
(def v [1 2 3 4 5])

;; Access
(v 2)          ; → 3   (vector is a function of its index)
(get v 2)      ; → 3   (safer, returns nil for out-of-bounds)
(get v 10)     ; → nil (no exception)
(get v 10 :default) ; → :default
(first v)      ; → 1
(last v)       ; → 5
(rest v)       ; → (2 3 4 5)   as seq
(next v)       ; → (2 3 4 5)   as seq (nil if empty, rest returns ())
(nth v 2)      ; → 3
(subvec v 1 4) ; → [2 3 4]   like v[1:4]

;; "Modification" (returns new vector)
(conj v 6)          ; → [1 2 3 4 5 6]   append
(assoc v 2 99)      ; → [1 2 99 4 5]    "update" index
(pop v)             ; → [1 2 3 4]       remove last
(update v 2 inc)    ; → [1 2 4 4 5]    apply fn to element

;; Info
(count v)       ; → 5   (like len())
(empty? v)      ; → false
(seq v)         ; → (1 2 3 4 5) as a seq

;; Build
(vec (range 5))         ; → [0 1 2 3 4]
(vector 1 2 3)          ; → [1 2 3]
(into [] (range 5))     ; → [0 1 2 3 4]
(mapv #(* % 2) [1 2 3]) ; → [2 4 6]  (map that returns vector)
```

### Lists

Clojure lists are singly-linked lists. They're rarely used as data structures (use vectors instead) but are the fundamental structure of code:

```clojure
;; List literal (must quote to avoid evaluation as function call)
'(1 2 3 4 5)
(list 1 2 3 4 5)

;; Access
(first '(1 2 3))   ; → 1
(rest '(1 2 3))    ; → (2 3)
(second '(1 2 3))  ; → 2

;; "Modification"
(conj '(1 2 3) 0)  ; → (0 1 2 3)  prepends! (vs vector which appends)

;; When to use list vs vector:
;; - vector []: when you need indexed access, building data
;; - list (): when building code (macros), or need efficient prepend
```

### Maps

Maps are Clojure's primary key-value structure, like Python dicts but immutable:

```python
# Python
d = {"name": "Alice", "age": 30}
d["name"]           # "Alice"
d.get("city", "NYC") # "NYC" (default)
d["email"] = "..."  # mutate
del d["age"]        # mutate
"name" in d         # True
d.keys()
d.values()
d.items()
```

```clojure
(def person {:name "Alice" :age 30})

;; Access (three ways)
(get person :name)       ; → "Alice"  (safe, returns nil if missing)
(person :name)           ; → "Alice"  (map as function)
(:name person)           ; → "Alice"  (keyword as function — most idiomatic)

;; With default
(get person :city "NYC")  ; → "NYC"
(:city person "NYC")      ; → "NYC"

;; "Modification" (returns new map)
(assoc person :email "alice@example.com")  ; → new map with :email
(dissoc person :age)                        ; → new map without :age
(merge {:a 1} {:b 2} {:a 99})              ; → {:a 99 :b 2}
(assoc-in person [:address :city] "NYC")   ; → nested assoc
(update person :age inc)                    ; → apply fn to value
(update-in person [:stats :score] (fnil + 0) 10) ; missing score starts at 0

;; Query
(contains? person :name)   ; → true  (key exists)
(keys person)              ; → (:name :age)
(vals person)              ; → ("Alice" 30)
(count person)             ; → 2

;; Build
(hash-map :a 1 :b 2)      ; → {:a 1 :b 2}
(zipmap [:a :b :c] [1 2 3]) ; → {:a 1 :b 2 :c 3}
(into {} [[:a 1] [:b 2]])   ; → {:a 1 :b 2}

;; Nested access
(get-in {:user {:name "Alice" :scores [10 20 30]}} [:user :scores 1])
; → 20
```

### Read, replace, or transform a map value

`get` reads a value, `assoc` supplies a replacement value, and `update` computes
a replacement from the old value. All three take the map first. Here each
expression starts from the same input map:

```clojure
(let [person {:name "Ada" :age 30}]
  [(get person :age)
   (assoc person :age 31)
   (update person :age + 2)
   person])
; => [30 {:name "Ada", :age 31} {:name "Ada", :age 32}
;     {:name "Ada", :age 30}]
```

`(update person :age + 2)` looks up `30`, calls `(+ 30 2)`, then associates
`32` at `:age`. It is equivalent here to
`(assoc person :age (+ (get person :age) 2))`.
The original `person` remains unchanged.

A default supplied to `get` applies to an **absent key**, not a present `nil`:

```clojure
(get {} :score 0)                  ; => 0
(get {:score nil} :score 0)        ; => nil
(contains? {:score nil} :score)    ; => true
(update {} :score (fnil inc 0))    ; => {:score 1}
```

`fnil` returns a wrapper that replaces a `nil` argument with the given default
before calling the function. Without it, incrementing a missing score would
try to call `(inc nil)`, which fails.

An `-in` operation follows a path of keys or indexes through nested data:

```clojure
(get-in {:users [{:score 10}]} [:users 0 :score]) ; => 10
(update-in {:users [{:score 10}]} [:users 0 :score] + 5)
; => {:users [{:score 15}]}
```

Read the path as “the `:users` value, its element at index `0`, then its
`:score` value.” Maps and sets do not promise insertion or sorted iteration
order. Treat displayed entry order as incidental; compare their values with
`=`. `contains?` checks keys or indexes, so `(contains? [10 20] 1)` is `true`
because index `1` exists, regardless of the elements' values.

### Sets

```python
# Python
s = {1, 2, 3, 4}
s.add(5)           # mutate
s.remove(1)        # mutate
3 in s             # True
s1 & s2            # intersection
s1 | s2            # union
s1 - s2            # difference
```

```clojure
;; Set literal
#{1 2 3 4}

;; "Modification" (returns new set)
(conj #{1 2 3} 4)      ; → #{1 2 3 4}
(disj #{1 2 3} 2)      ; → #{1 3}

;; Query
(contains? #{1 2 3} 2)  ; → true
(#{1 2 3} 2)            ; → 2  (set as function — returns element or nil)

;; Set operations
(require '[clojure.set :as set])
(set/union #{1 2 3} #{3 4 5})        ; → #{1 2 3 4 5}
(set/intersection #{1 2 3} #{2 3 4}) ; → #{2 3}
(set/difference #{1 2 3} #{2 3})     ; → #{1}
(set/subset? #{1 2} #{1 2 3})        ; → true

;; Build
(set [1 2 2 3 3 3])     ; → #{1 2 3}  (deduplication!)
(into #{} [1 2 2 3])    ; → #{1 2 3}
```

### The target collection controls how values are added

`conj` adds at the collection's natural insertion point. It appends to a
vector, prepends to a list, and adds a member to a set. `into` repeatedly
conjoins source elements into a destination collection:

```clojure
(conj [1 2] 3)        ; => [1 2 3]
(conj '(1 2) 3)       ; => (3 1 2)
(into [] '(1 2 3))    ; => [1 2 3]
(into '() [1 2 3])    ; => (3 2 1)
(into {} [[:a 1] [:b 2]]) ; => {:a 1, :b 2}
```

The last example works because each input is a key/value pair. Do not assume
`into` preserves order for every destination type. If membership must work for
`nil` or `false` elements too, use `contains?` on a set: using a set as a
predicate returns the matching element, and those two elements are falsy.

### Nested Data Manipulation

This is where Clojure really shines — working with nested immutable data:

```clojure
(def state
  {:users [{:name "Alice" :score 10}
           {:name "Bob"   :score 20}]
   :config {:max-score 100
            :active true}})

;; Deep access
(get-in state [:users 0 :name])   ; → "Alice"
(get-in state [:config :max-score]) ; → 100

;; Deep update
(update-in state [:users 0 :score] + 5)
;; → {:users [{:name "Alice" :score 15} ...] :config ...}

(assoc-in state [:config :debug] true)
;; → adds :debug key to :config

;; update with function
(update state :users
        (fn [users]
          (map #(update % :score inc) users)))
```

---

## 9. Sequences and Lazy Evaluation

### The Sequence Abstraction

One of Clojure's most powerful features. Almost all collection operations return **lazy sequences** — they're not computed until needed:

```python
# Python generators are similar
def squares():
    for i in range(1000000):
        yield i * i

# takes memory for only one element at a time
first_five = list(itertools.islice(squares(), 5))
```

```clojure
;; Infinite lazy sequences — memory efficient
(def naturals (iterate inc 0))       ; 0, 1, 2, 3, ... forever
(def powers-of-2 (iterate #(* % 2) 1)) ; 1, 2, 4, 8, ...

(take 5 naturals)         ; → (0 1 2 3 4)
(take 10 powers-of-2)     ; → (1 2 4 8 16 32 64 128 256 512)

;; range: like Python's range (lazy)
(range)           ; 0, 1, 2, 3 ... forever
(range 5)         ; → (0 1 2 3 4)
(range 2 10)      ; → (2 3 4 5 6 7 8 9)
(range 0 10 2)    ; → (0 2 4 6 8)  with step

;; Sequence and collection operations (return types vary)
(map f coll)          ; transform every element
(filter pred coll)    ; keep elements matching pred
(remove pred coll)    ; remove elements matching pred
(take n coll)         ; first n elements
(drop n coll)         ; all but first n elements
(take-while pred coll); take while pred is true
(drop-while pred coll); drop while pred is true
(partition n coll)    ; split into chunks of n
(partition-by f coll) ; split on function changes
(group-by f coll)     ; group into map by function
(sort-by f coll)      ; sort by key function
(frequencies coll)    ; count occurrences
(distinct coll)       ; remove duplicates
(flatten coll)        ; flatten nested collections
(interpose sep coll)  ; insert sep between elements
(interleave c1 c2)    ; interleave two collections
(concat c1 c2 c3)     ; concatenate collections
(mapcat f coll)       ; map then concatenate (like flatMap)
(zipmap keys vals)    ; create map from key/val seqs
```

### A collection and a sequence view are different ideas

A collection stores values with its own access rules. A **sequence** provides
an ordered traversal of values using `first` and `rest`, regardless of whether
the source is a vector, a list, or a map. `seq` returns a sequence view when
there is at least one element, and `nil` otherwise.

```clojure
(seq [10 20])             ; => (10 20)
(seq [])                  ; => nil
(rest [10])               ; => ()
(next [10])               ; => nil
(mapv inc [1 2 3])        ; => [2 3 4], computed now
(vec (take 3 (iterate inc 10))) ; => [10 11 12]
```

`map` and `filter` return lazy sequences: the transformation waits until
something consumes the result. `mapv`, `into`, and `reduce` consume their input
now. `sort` needs all its input before it can deliver sorted results; functions
such as `group-by` and `frequencies` return maps rather than lazy sequences.
“Sequence function” does not mean “every function is lazy.”

For the final example, `iterate` describes `10`, then `(inc 10)`, then
`(inc 11)`, and so on. `take` limits consumption to three values, and `vec`
collects them. Calling `vec`, `count`, or `doall` on an unbounded infinite
sequence never finishes.

Lazy sequences cache realized values. Reusing one can reuse those cached
results; keeping its head reachable can retain them in memory. Creating a new
`map` expression creates a new computation. Implementations may also compute
chunks ahead, so taking one item does not guarantee one call to the mapping
function. Keep mapping functions pure; use `doseq` or `run!` for effects.

For a file reader, consume `line-seq` inside `with-open`; otherwise later
realization could try to read a closed file. Laziness controls *when* work
happens, including when exceptions and effects occur.

### Realizing Lazy Sequences

```clojure
;; Lazy sequences are computed on demand
;; They must be "realized" to get a concrete value

;; These force realization:
(doall (map println [1 2 3]))  ; realize and keep
(dorun (map println [1 2 3]))  ; realize but discard (for side effects)
(vec (map inc [1 2 3]))        ; → [2 3 4]
(into [] (map inc [1 2 3]))    ; → [2 3 4]

;; WARNING: don't hold onto the head of a lazy seq
;; This causes memory issues (lazy seq gets materialized in memory):
(last (map inc (range 1000000))) ; => 1000000; no saved head needed
```

### Common Sequence Patterns

```python
# Python
numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

# sum of squares of even numbers
sum(x**2 for x in numbers if x % 2 == 0)

# group by even/odd
from itertools import groupby
sorted_nums = sorted(numbers, key=lambda x: x % 2 == 0)
groups = {k: list(v) for k, v in groupby(sorted_nums, lambda x: x % 2 == 0)}

# running total
from itertools import accumulate
list(accumulate(numbers))
```

```clojure
(def numbers (range 1 11))

;; sum of squares of even numbers
(->> numbers
     (filter even?)
     (map #(* % %))
     (reduce +))
; → 220

;; group by even/odd
(group-by even? numbers)
; → {false [1 3 5 7 9], true [2 4 6 8 10]}

;; running total (reductions = Python's accumulate)
(reductions + numbers)
; → (1 3 6 10 15 21 28 36 45 55)

;; Frequency count
(frequencies ["a" "b" "a" "c" "b" "a"])
; → {"a" 3, "b" 2, "c" 1}

;; Partition into pairs
(partition 2 [1 2 3 4 5 6])
; → ((1 2) (3 4) (5 6))

;; Sliding window of size 3
(partition 3 1 [1 2 3 4 5])
; → ((1 2 3) (2 3 4) (3 4 5))
```

---

## 10. Destructuring

Clojure's destructuring is more powerful than Python's tuple unpacking:

```python
# Python
a, b, c = [1, 2, 3]
first, *rest = [1, 2, 3, 4]
# {name, age} = person  # Not valid Python syntax; use explicit lookups instead.
name = person["name"]
age = person["age"]
```

```clojure
;; In let, function params, for, doseq, etc.

;; Sequential destructuring
(let [[a b c] [1 2 3]]
  [a b c])   ; → [1 2 3]

;; With rest
(let [[first & rest] [1 2 3 4 5]]
  {:first first :rest rest})
; → {:first 1, :rest (2 3 4 5)}

;; Ignore positions
(let [[_ _ third] [1 2 3]]
  third)   ; → 3

;; Nested
(let [[[a b] c] [[1 2] 3]]
  [a b c])   ; → [1 2 3]

;; Map destructuring
(let [{:keys [name age]} {:name "Alice" :age 30}]
  (str name " is " age))

;; With rename
(let [{n :name a :age} {:name "Alice" :age 30}]
  [n a])   ; → ["Alice" 30]

;; With defaults
(let [{:keys [name age]
       :or {age 18}} {:name "Bob"}]
  [name age])   ; → ["Bob" 18]

;; Capture the whole map too
(let [{:keys [name] :as person} {:name "Alice" :age 30}]
  [name person])
; → ["Alice" {:name "Alice" :age 30}]

;; In function parameters
(defn greet [{:keys [name title]
              :or {title "Dr."}}]
  (str title " " name))

(greet {:name "Smith" :title "Prof."})   ; → "Prof. Smith"
(greet {:name "Jones"})                   ; → "Dr. Jones"
```
### Read a destructuring pattern as a set of bindings

Destructuring extracts names from a value; it does not check whether the value
matches a complete schema. The outer binding vector in `let` still alternates
binding form and value. A binding form can itself be a vector or map.

```clojure
(let [[first-item second-item & remaining :as all] [10 20 30 40]]
  [first-item second-item remaining all])
; => [10 20 (30 40) [10 20 30 40]]

(let [{local-name :name :keys [age] :or {age 18} :as person}
      {:name "Ada"}]
  [local-name age person])
; => ["Ada" 18 {:name "Ada"}]
```

In the vector pattern, bind the first two positions, collect the rest after
`&`, and bind the original vector with `:as`. In the map pattern,
`local-name :name` means “bind `local-name` from key `:name`.” The direction is
local name first, lookup key second. `:keys [age]` abbreviates `{age :age}`;
`:or {age 18}` uses the local name `age`, not the keyword `:age`.

```clojure
(let [{:keys [age] :or {age 18}} {:age nil}] age) ; => nil
(let [[a b] [10]] [a b])                       ; => [10 nil]
```

Defaults apply when a key is absent, not when it contains `nil`. Missing
sequential positions also bind `nil`; destructuring is not validation. `_` is
an ordinary binding name conventionally used for an ignored value. Validate
required fields separately when the application needs them.


---

## 11. Namespaces and Modules

### Namespace Basics

```python
# Python
# file: myproject/utils.py
def helper():
    return 42

# file: myproject/core.py
from myproject.utils import helper
from myproject import utils
import myproject.utils as utils
```

```clojure
;; file: src/myproject/utils.clj
(ns myproject.utils
  "Utility functions for myproject.")

(defn helper []
  42)

;; file: src/myproject/core.clj
(ns myproject.core
  (:require [myproject.utils :as utils]
            [myproject.utils :refer [helper]]  ; import specific fn
            [clojure.string :as str]
            [clojure.set :refer [union intersection]]))

(utils/helper)    ; → 42  (qualified reference)
(helper)          ; → 42  (unqualified, from :refer)
(str/upper-case "hello")  ; → "HELLO"
```

### Namespace Forms

```clojure
(ns my.namespace
  "Docstring for the namespace."

  ;; Import Java classes
  (:import [java.util Date UUID]
           [java.io File])

  ;; Require Clojure namespaces
  (:require [clojure.string :as str]
            [clojure.set :as set]
            [some.library :refer [func1 func2]]
            [other.library :refer :all]))   ; import everything (avoid)

;; In REPL, require at any time:
(require '[clojure.string :as str])
(require '[my.namespace :reload])   ; reload after changes
```

### An alias changes how you write a qualified name

At a REPL, this loads a namespace and gives it a short alias:

```clojure
(require '[clojure.string :as str])
(str/upper-case "Ada")             ; => "ADA"
(str "Hello, " "Ada")              ; => "Hello, Ada"
```

The quote in `require` passes the vector as data instead of evaluating its
symbols. In an `ns` declaration's `(:require [...])` clause, omit that quote:
`ns` already treats the clause as declaration syntax. `:as str` lets
`str/upper-case` resolve to `clojure.string/upper-case`; the unqualified `str`
function still means `clojure.core/str`.

`:refer [join]` brings a particular Var into unqualified lookup. Prefer aliases
when they make the source of a name easier to see. A library dependency makes
code available on the classpath; `require` loads its namespace into this
process. Neither one substitutes for the other. A namespace such as
`my-app.core` normally lives at `src/my_app/core.clj` when `src` is a source
path: namespace hyphens become underscores in file names.

### The ns-map and Vars

```clojure
;; Every var is fully qualified by namespace
;; clojure.core/+ is the full name of +
;; user/my-var is the full name of my-var in the user namespace

;; Get current namespace
*ns*

;; List everything in a namespace
(ns-publics 'clojure.string)    ; public vars
(ns-interns 'clojure.string)    ; all vars including private

;; Private vars (not exported)
(defn- private-helper []        ; defn- creates private fn
  "This is not in ns-publics")
```

---

## 12. Macros

Macros are code transformations at compile time. Clojure macros are more powerful and natural than Python decorators:

### Why a macro can do what a function cannot

Ordinary function arguments are evaluated before the function runs. A macro
receives the unevaluated forms and returns replacement code. That lets it
control which forms run and introduce bindings around them.

```clojure
(defmacro when-positive [number & body]
  `(when (pos? ~number)
     ~@body))

(when-positive 2 (+ 10 20)) ; => 30
(when-positive 0 (/ 1 0))   ; => nil: division is never evaluated
```

Read `& body` as a sequence of all remaining source forms. The backtick starts
a code template. `~number` inserts one supplied form into that template.
`~@body` inserts the body forms individually, rather than as one extra list.
For `(when-positive 2 (+ 10 20))`, the meaningful expanded code is
`(when (pos? 2) (+ 10 20))`; `when` itself then expands to an `if` with a `do`.
Expansion may show fully qualified names such as `clojure.core/when`.

Macros must avoid accidentally evaluating an argument twice. Bind a form once
when its value is needed repeatedly. A name ending in `#` inside a syntax-quote
asks Clojure to generate a fresh local name, avoiding collisions with caller
bindings. Use `macroexpand-1` on quoted input to inspect a transformation;
quoting prevents the example from running before it can be expanded. Prefer an
ordinary function when you only need to transform values.

### Why Macros

```python
# Python - you cannot define new syntax
# This is impossible in Python:
# with-retry 3:          # Illustrative syntax, not valid Python.
#     risky_operation()

# Python decorators work on functions only
@retry(times=3)
def risky_operation():
    ...
```

```clojure
;; Clojure - you can define any syntax
(defmacro with-retry [n & body]
  `(loop [attempts# ~n]
     (let [outcome# (try
                      [:ok (do ~@body)]
                      (catch Exception error# [:error error#]))]
       (if (= :ok (first outcome#))
         (second outcome#)
         (if (> attempts# 1)
           (recur (dec attempts#))
           (throw (second outcome#)))))))

;; Now use it like a language construct:
(with-retry 3
  (risky-operation)
  (do-more-work))
```

The retry example expects a positive attempt count. Each attempt returns a
success/error pair from `try`, then decides whether to recur *outside* `try`.
A successful body runs once per attempt and its final value is returned.
Retries repeat effects too; only retry operations whose repeated execution is
acceptable for the application.

### The Backquote Template

```clojure
;; Like Python f-strings but for code
;; ` (backtick) = template
;; ~ (tilde) = unquote (insert value)
;; ~@ (tilde-at) = unquote-splicing (insert sequence)

(defmacro my-and [x y]
  `(if ~x ~y false))

;; Expands to:
;; (if x-value y-value false)

;; Auto-gensym (# suffix) prevents variable capture
(defmacro with-timing [& body]
  `(let [start# (System/nanoTime)
         result# (do ~@body)
         elapsed# (/ (- (System/nanoTime) start#) 1e6)]
     (println (format "Elapsed: %.2f ms" elapsed#))
     result#))

;; start#, result#, elapsed# get unique names like start__1234__auto__
```

### Checking Macro Expansion

```clojure
;; macroexpand-1: expand one level
(macroexpand-1 '(when true (println "yes")))
; → (if true (do (println "yes")))

;; macroexpand: expand until no more macros
(macroexpand '(-> x (inc) (str)))
; → (str (inc x))

;; clojure.walk/macroexpand-all: deep expansion
(require '[clojure.walk :as walk])
(walk/macroexpand-all '(doto (java.util.ArrayList.) (.add 1) (.add 2)))
```

### Common Macro Patterns

```clojure
;; Define a timing macro (Python has timeit, this is more flexible)
(defmacro time-it [& body]
  `(let [start# (System/currentTimeMillis)]
     (let [result# (do ~@body)]
       (println "Time:" (- (System/currentTimeMillis) start#) "ms")
       result#)))

;; Define a debug macro that prints name and value
(defmacro dbg [x]
  `(let [v# ~x]
     (println (str '~x " => " v#))
     v#))

(dbg (* 2 3))
; prints: (* 2 3) => 6
; returns: 6

;; unless (because Clojure doesn't have it built in)
(defmacro unless [condition & body]
  `(when (not ~condition)
     ~@body))
```

---

## 13. Concurrency

This is where Clojure truly distinguishes itself from Python. Python's GIL makes true parallelism difficult; Clojure was designed from the ground up for concurrency.

### Atoms (Independent State)

```clojure
(def counter (atom 0))

;; swap! is atomic and retry-safe
(swap! counter inc)

;; Concurrent updates are safe
(def workers
  (repeatedly 10 #(future (dotimes [_ 1000] (swap! counter inc)))))

(doseq [w workers] @w)  ; wait for all
@counter   ; → 10000 (always, no race conditions)
```

### Futures (Asynchronous Execution)

```python
from concurrent.futures import ThreadPoolExecutor
with ThreadPoolExecutor() as executor:
    future = executor.submit(expensive_computation)
    result = future.result()
```

```clojure
;; future: run in a thread pool, returns a future
(def f (future (Thread/sleep 2000) (+ 1 2)))

;; @ (deref) blocks until ready
@f         ; → 3  (blocks if not done)

;; with timeout
(deref f 3000 :timeout)   ; wait max 3 seconds, return :timeout if timeout

;; realized? checks without blocking
(realized? f)   ; → true/false

;; Run multiple things in parallel
(defn parallel-fetch [urls]
  (->> urls
       (mapv #(future (fetch-url %)))
       (mapv deref)))  ; create all futures, then wait for results
```

### Promises

```python
# Python - like Future but you set the value manually
import concurrent.futures
p = concurrent.futures.Future()
p.set_result(42)
p.result()  # → 42
```

```clojure
(def p (promise))

;; In another thread:
(future (deliver p (compute-something)))

;; Wait for the value
@p   ; blocks until delivered
```

### Refs and Software Transactional Memory (STM)

For coordinating changes to multiple pieces of state atomically:

```python
# Python - no built-in STM
# You'd use locks and hope you get it right:
import threading
lock = threading.Lock()
with lock:
    account1.balance -= 100
    account2.balance += 100
```

```clojure
;; Clojure STM - atomic coordinated updates
(def account1 (ref 1000))
(def account2 (ref 500))

;; dosync: all changes inside are atomic
(defn transfer [from to amount]
  (dosync
    (when (>= @from amount)
      (alter from - amount)
      (alter to   + amount)
      true)))

(transfer account1 account2 200)
;; Both refs updated atomically, or neither changed
@account1   ; → 800
@account2   ; → 700

;; alter: apply function to ref value
;; ref-set: set ref to specific value
;; commute: like alter but more relaxed (order doesn't matter)
```

### Agents (Asynchronous State)

```clojure
(def agent-state (agent {:count 0 :log []}))

;; send: dispatch to thread pool (non-blocking)
(send agent-state update :count inc)
(send agent-state update :log conj "event-1")

;; send-off: for blocking operations (uses different thread pool)
(send-off agent-state (fn [state]
                         (Thread/sleep 1000)
                         (assoc state :done true)))

;; await: block until all sent actions are processed
(await agent-state)
@agent-state   ; → {:count 1 :log ["event-1"] :done true}
```

### Separate changing state from background work

An atom holds one current value. A future runs a computation. A promise is a
place to deliver one result. These tools solve different problems even though
`@` reads all three. Reading an atom returns its current snapshot immediately;
reading an unfinished future or promise waits for its result.

```clojure
(let [counter (atom 0)
      jobs (mapv (fn [_] (future (swap! counter inc))) (range 3))]
  (doseq [job jobs] @job)
  @counter)
; => 3

(let [answer (promise)]
  (deliver answer 42)
  @answer)
; => 42
```

`mapv` creates all three futures eagerly. Then `doseq` dereferences every future
to wait for completion. Finally `@counter` reads the completed count. A lazy
`map` of futures would start them only as that sequence is consumed; prefer
`mapv` when you mean “start all these jobs now.” A promise accepts one delivered
value; later delivery attempts do not replace it.

`swap!` may call its update function more than once when concurrent updates
compete. Compute the new value with a pure function; do not send email, write a
file, or charge a payment inside it. The final atom update is atomic, not all
effects surrounding that update. STM transaction bodies can also retry, so keep
irreversible I/O outside `dosync`.

For multiple related refs, `dosync` commits their changes together. An agent
queues actions and applies them serially to its own value; `send` returning
does not mean the action finished. `await` waits for queued work, and
`agent-error` inspects an action failure. A timeout from `(deref f 100 :timeout)`
limits the wait, not the computation's lifetime or side effects. Plan cancellation
and exception handling when background work becomes part of an application.

### core.async Channels (Brief Preview)

```clojure
(require '[clojure.core.async :as async])

;; Channels: like Go channels or Python asyncio queues
(def ch (async/chan 10))   ; buffered channel

;; Put value onto channel
(async/go (async/>! ch "hello"))

;; Take value from channel
(async/go (println (async/<! ch)))

;; Pipeline
(let [in  (async/chan 10)
      out (async/chan 10)]
  (async/pipeline 4 out (map inc) in)
  (async/onto-chan! in (range 10))
  (async/<!! (async/into [] out)))
; → [1 2 3 4 5 6 7 8 9 10]
```

---

## 14. Protocols and Multimethods

### Protocols (like Python Abstract Base Classes)

```python
from abc import ABC, abstractmethod

class Drawable(ABC):
    @abstractmethod
    def draw(self):
        pass

    @abstractmethod
    def area(self):
        pass

class Circle(Drawable):
    def __init__(self, radius):
        self.radius = radius

    def draw(self):
        print(f"Drawing circle r={self.radius}")

    def area(self):
        return 3.14159 * self.radius ** 2
```

```clojure
;; Define protocol (interface)
(defprotocol Drawable
  "Things that can be drawn."
  (draw [this] "Draw this shape.")
  (area [this] "Calculate area."))

;; Implement with defrecord
(defrecord Circle [radius]
  Drawable
  (draw [this]
    (println (str "Drawing circle r=" radius)))
  (area [this]
    (* Math/PI radius radius)))

(defrecord Rectangle [width height]
  Drawable
  (draw [this]
    (println (str "Drawing rect " width "x" height)))
  (area [this]
    (* width height)))

;; Usage
(def c (->Circle 5))
(draw c)          ; prints: Drawing circle r=5; returns nil
(area c)          ; → 78.539...

;; Extend existing types (like Python monkey-patching but structured)
(extend-protocol Drawable
  String
  (draw [s] (println s))
  (area [s] 0))

(draw "hello")   ; prints: hello; returns nil
```

### Multimethods (Open Dispatch)

More flexible than protocols — dispatch on anything, not just type:

```python
# Python - usually done with if/elif or dict dispatch
def speak(animal):
    if animal["type"] == "dog":
        return "woof"
    elif animal["type"] == "cat":
        return "meow"
    else:
        return "..."
```

```clojure
;; Define dispatch function
(defmulti speak :type)   ; dispatch on :type key

;; Define methods
(defmethod speak :dog [animal]
  "woof")

(defmethod speak :cat [animal]
  "meow")

(defmethod speak :default [animal]
  "...")

;; Usage
(speak {:type :dog :name "Rex"})   ; → "woof"
(speak {:type :cat :name "Whiskers"}) ; → "meow"

;; Dispatch can be any function:
(defmulti process-shape (fn [shape] (:type shape)))

;; Dispatch on multiple values:
(defmulti collision-handler
  (fn [a b] [(:type a) (:type b)]))

(defmethod collision-handler [:circle :circle] [a b]
  (resolve-circle-circle a b))

(defmethod collision-handler [:circle :rect] [a b]
  (resolve-circle-rect a b))
```

### Follow a protocol call and a multimethod call

A protocol declares named operations. Each implementation supplies those
operations for a type. The first parameter is the value used to choose the
implementation, so `(area shape)` replaces a method call such as `shape.area()`.
`this` is a normal parameter name, not a reserved keyword; `_` marks an unused
parameter by convention. Fields from a `defrecord` are available by name in
its method bodies.

`defrecord` also creates two constructor functions: `->Circle` takes fields in
declaration order, and `map->Circle` takes a map. The arrow in `->Circle` is
part of the generated function's name, not the `->` threading macro. Records
have a named type and support map lookup; plain maps often suffice when only
storing data. Protocols are open to extension and do not provide a sealed
hierarchy or an exhaustive check of implementations.

For a multimethod, a dispatch function computes a value that selects a method:

```clojure
(defmulti delivery-cost :method)
(defmethod delivery-cost :pickup [_] 0)
(defmethod delivery-cost :post [{:keys [weight]}] (* 2 weight))
(defmethod delivery-cost :default [_] :unknown-method)

(delivery-cost {:method :post :weight 3}) ; => 6
(delivery-cost {:method :pickup})         ; => 0
(delivery-cost {:method :courier})        ; => :unknown-method
```

First `:method` looks itself up in the argument map and returns `:post`.
That selects the `:post` method. The method then receives the original map,
extracts `weight`, and returns `(* 2 3)`, or `6`. `:default` is the fallback
method. Without a matching method or fallback, the call throws an exception.
Use a protocol for behavior selected by the first argument's type; use a
multimethod when the choice depends on data, several arguments, or a hierarchy
of dispatch values.

### Records vs Maps

```clojure
;; defrecord: named type with fields (like a Python class for data)
(defrecord Person [name age email])

;; Create
(->Person "Alice" 30 "alice@example.com")  ; positional
(map->Person {:name "Alice" :age 30 :email "alice@example.com"}) ; from map

;; Records implement the map interface
(def alice (->Person "Alice" 30 "alice@example.com"))
(:name alice)         ; → "Alice"
(assoc alice :age 31) ; → new Person with age=31
(keys alice)          ; → (:name :age :email)

;; Check type
(instance? Person alice)   ; → true
(= (->Person "A" 1 "") (->Person "A" 1 ""))  ; → true (value equality)
```

---

## 15. Error Handling

### Try/Catch

```python
try:
    result = risky_operation()
except ValueError as e:
    print(f"Value error: {e}")
except (TypeError, IOError) as e:
    print(f"Other: {e}")
else:
    print("Success!")
finally:
    cleanup()
```

```clojure
(try
  (risky-operation)
  (catch clojure.lang.ExceptionInfo e
    ;; ExceptionInfo is Clojure's structured exception
    (println "Clojure error:" (ex-message e))
    (println "Data:" (ex-data e)))
  (catch java.lang.NumberFormatException e
    (println "Number format error:" (.getMessage e)))
  (catch Exception e
    (println "General error:" (.getMessage e)))
  (finally
    (cleanup)))
```

### Throwing Exceptions

```python
raise ValueError("something went wrong")
raise RuntimeError({"code": 404, "message": "not found"})
```

```clojure
;; throw: like Python's raise
(throw (Exception. "something went wrong"))
(throw (RuntimeException. "bad state"))

;; ex-info: Clojure's structured exception (recommended)
(throw (ex-info "Something went wrong"
                {:code 404
                 :message "not found"
                 :data some-value}))

;; Catch and inspect ex-info:
(try
  (throw (ex-info "Not found" {:code 404}))
  (catch clojure.lang.ExceptionInfo e
    (ex-message e)   ; → "Not found"
    (ex-data e)))    ; → {:code 404}
```

### An exception is a value until you throw it

`ex-info` creates an exception with a message and data map. `throw` interrupts
the normal return path. `catch` binds the thrown exception if its class matches;
the matching catch body's final expression becomes the value of `try`.

```clojure
(try
  (throw (ex-info "Missing user" {:user-id 7}))
  (catch clojure.lang.ExceptionInfo error
    [(.getMessage error) (:user-id (ex-data error))]))
; => ["Missing user" 7]
```

First the exception is constructed, then thrown, then caught and inspected.
`finally` runs for cleanup on both success and failure, but its value does not
replace the normal result of `try`. Catch specific exceptions before broad
ones. Returning `nil` or `{:error ...}` is a separate convention for expected
failure; callers must branch on that convention explicitly. A nonempty error
map is truthy, so `(if result ...)` alone cannot distinguish such an error map
from a successful result map.

### Error Handling Patterns

```clojure
;; Option 1: Return nil on failure
(defn safe-divide [a b]
  (when (not= b 0)
    (/ a b)))

(safe-divide 10 2)   ; → 5
(safe-divide 10 0)   ; → nil

;; Option 2: Return {:ok value} or {:error message}
(defn parse-int [s]
  (try
    {:ok (Integer/parseInt s)}
    (catch NumberFormatException e
      {:error (str "Not a number: " s)})))

(parse-int "42")    ; → {:ok 42}
(parse-int "abc")   ; → {:error "Not a number: abc"}

;; Option 3: Use the `either` pattern from functional programming
;; Libraries like cats or failjure provide this

;; Option 4: Nilable with some->
(some-> (parse-user-id request)
        find-user
        :email
        send-email)
;; Short-circuits if any step returns nil
```

---

## 16. Java Interop

Clojure has seamless Java interop, giving access to the entire Java ecosystem:

```python
# JVM interop is part of the Clojure runtime
# But the concepts map to:
# - import java.util.Date  →  calling obj.method()
# - new Date()             →  constructors
```

```clojure
;; Import in ns declaration
(ns my.ns
  (:import [java.util Date HashMap ArrayList]
           [java.io File]))

;; Create objects (ClassName.)
(Date.)                      ; new Date()
(HashMap.)                   ; new HashMap()
(ArrayList. [1 2 3])         ; new ArrayList with collection

;; Call methods (.methodName object args)
(.toUpperCase "hello")       ; "hello".toUpperCase()  → "HELLO"
(.substring "hello" 1 3)     ; "hello".substring(1, 3) → "el"
(.length "hello")            ; "hello".length() → 5
(.get (HashMap.) "key")      ; hashmap.get("key")

;; Static methods (ClassName/method)
(System/currentTimeMillis)   ; System.currentTimeMillis()
(Math/sqrt 16.0)             ; Math.sqrt(16.0)
(Integer/parseInt "42")      ; Integer.parseInt("42")

;; Static fields
Math/PI                      ; Math.PI → 3.14159...
Integer/MAX_VALUE            ; Integer.MAX_VALUE

;; doto: call multiple methods on same object
(doto (ArrayList.)
  (.add 1)
  (.add 2)
  (.add 3))
; → ArrayList [1 2 3]

;; .. (dot dot): chain method calls
(.. "hello world"
    toUpperCase
    (substring 0 5))
; → "HELLO"

;; Type checking
(instance? String "hello")   ; → true
(type "hello")               ; → java.lang.String
(class "hello")              ; → java.lang.String

;; Access fields
(.-x (java.awt.Point. 3 4))           ; access public field x of Point
```
### Separate constructor, instance, and static syntax

The dot and slash identify different Java operations. Read the receiver as an
explicit argument for an instance method:

```clojure
(java.lang.String. "Ada")       ; => "Ada", constructor has trailing dot
(.substring "Clojure" 0 3)      ; => "Clo", instance method has leading dot
(Integer/parseInt "42")         ; => 42, static method uses Class/method
Integer/MAX_VALUE               ; => 2147483647, static field has no call
```

`(.substring "Clojure" 0 3)` means `"Clojure".substring(0, 3)` in Java.
The first value after `.substring` is the receiver; the remaining values are
method arguments. `(:name person)` is map lookup, not Java field access.

`doto` keeps returning the original object while calling methods for effects.
`->` keeps passing each method's return value to the next step. This matters
because methods such as `ArrayList.add` return a boolean rather than the list:

```clojure
(let [items (doto (java.util.ArrayList.)
              (.add "a")
              (.add "b"))]
  (vec items))
; => ["a" "b"]
```

Java objects can mutate even when their Clojure binding is immutable. Type
hints such as `^String` supply compiler information for method resolution;
they do not validate data or convert a value to that type. Implementing JVM
interfaces with `reify` or generating JVM classes may need a full JVM Clojure
runtime; those examples should be run in the target Java environment.


---

## 17. I/O and Side Effects

### Printing

```python
print("Hello")
print(f"Value: {x}")
import pprint
pprint.pprint(complex_obj)
```

```clojure
(println "Hello")                ; prints with newline
(print "No newline")             ; prints without newline
(prn "With quotes")              ; prints readable form (with quotes for strings)
(pr "readable")                  ; pr without newline
(pprint/pprint complex-obj)      ; pretty print

;; Format to string
(format "Value: %d" x)          ; → string

;; Print to stderr
(binding [*out* *err*]
  (println "Error message"))
```

### File I/O

```python
# Python
with open("file.txt", "r") as f:
    content = f.read()
    lines = f.readlines()

with open("output.txt", "w") as f:
    f.write("hello\n")
```

```clojure
(require '[clojure.java.io :as io])

;; Read entire file
(slurp "file.txt")                         ; → string
(slurp (io/resource "config.edn"))         ; from classpath

;; Read lines
(with-open [rdr (io/reader "file.txt")]
  (doall (line-seq rdr)))                  ; → seq of lines

;; Write to file
(spit "output.txt" "hello\n")              ; overwrite
(spit "output.txt" "more\n" :append true) ; append

;; Copy files
(io/copy (io/file "src.txt") (io/file "dst.txt"))

;; Check existence
(.exists (io/file "myfile.txt"))   ; → true/false

;; List directory
(->> (io/file ".")
     .listFiles
     (map #(.getName %)))
```

### Keep resource lifetime around the work that uses it

`with-open` closes its resources after its body finishes, including when the
body throws. A lazy result can outlive that body, so realize file-backed data
before the reader closes:

```clojure
(require '[clojure.java.io :as io])
(with-open [reader (java.io.StringReader. "first\nsecond")]
  (vec (line-seq (io/reader reader))))
; => ["first" "second"]
```

The input here is an in-memory string, so no fixture file is needed. `line-seq`
describes reads, while `vec` performs them inside the open scope. For a large
file, reduce or process lines inside `with-open` instead of collecting the
whole file. `slurp` reads everything into one string; `spit` writes a whole
value. Choose based on data size and how much must be retained.

`pr-str` produces a readable data representation; `str` produces display text.
Use `clojure.edn/read-string` for EDN data. Reading data is different from
executing code with `eval`, and an EDN parser does not require evaluating its
contents as a program.

### Parsing EDN (Clojure's Data Format)

EDN (Extensible Data Notation) is like JSON but richer — it's Clojure's native data format:

```python
import json
data = json.loads('{"name": "Alice", "age": 30}')
```

```clojure
(require '[clojure.edn :as edn])

;; Parse EDN string
(edn/read-string "{:name \"Alice\" :age 30}")
; → {:name "Alice" :age 30}

;; Parse from file
(edn/read-string (slurp "config.edn"))

;; Write EDN
(pr-str {:name "Alice" :age 30})
; → "{:name \"Alice\", :age 30}"

;; JSON via cheshire library
(require '[cheshire.core :as json])
(json/parse-string "{\"name\": \"Alice\"}" true)  ; true = keyword keys
; → {:name "Alice"}
(json/generate-string {:name "Alice" :age 30})
; → "{\"name\":\"Alice\",\"age\":30}"
```

---

## 18. Testing

### Start with a self-contained test

`deftest` defines a test function, `is` checks whether an expression is truthy,
and `testing` adds context to failure reports. Defining a test does not run it.
Here the function and test share one namespace so no application files are
required:

```clojure
(require '[clojure.test :as t])
(defn double-score [score] (* 2 score))
(t/deftest double-score-test
  (t/testing "doubling an integer"
    (t/is (= 6 (double-score 3)))
    (t/is (= 0 (double-score 0)))))
(t/test-vars [#'double-score-test]) ; two passing assertions; returns nil
```

`#'double-score-test` gives `test-vars` the Var holding the test definition.
The assertion `(= 6 (double-score 3))` compares expected and actual values.
A failing assertion reports both, so it is more informative than printing a
value and inspecting it manually. A property test describes a rule over
many generated inputs; it does not replace examples for important edge cases.
Application examples below need the namespaces and fixtures they reference.

### clojure.test

```python
import pytest

def test_addition():
    assert add(2, 3) == 5

def test_greeting():
    assert greet("Alice") == "Hello, Alice!"

@pytest.mark.parametrize("input,expected", [
    ("42", 42),
    ("-1", -1),
    ("0", 0),
])
def test_parse_int(input, expected):
    assert parse_int(input) == expected
```

```clojure
(ns my.core-test
  (:require [clojure.test :refer [deftest testing is are]]
            [my.core :as sut]))  ; sut = system under test

(deftest test-addition
  (is (= (sut/add 2 3) 5))
  (is (not= (sut/add 2 3) 6))
  (is (= (sut/add 0 0) 0)))

(deftest test-greeting
  (is (= (sut/greet "Alice") "Hello, Alice!"))
  (is (string? (sut/greet "Bob"))))

;; testing: sub-groups within a deftest
(deftest test-user-operations
  (testing "creating users"
    (is (= (:name (sut/create-user "Alice")) "Alice")))
  (testing "validating users"
    (is (sut/valid-user? {:name "Alice" :age 30}))
    (is (not (sut/valid-user? {})))))

;; are: like parametrize in pytest
(deftest test-parse-int
  (are [input expected]
       (= (sut/parse-int input) expected)
    "42"   42
    "-1"  -1
    "0"    0))

;; Test for exceptions
(deftest test-error
  (is (thrown? Exception (sut/divide-by-zero)))
  (is (thrown-with-msg? Exception #"divide by zero"
                        (sut/divide-by-zero))))

;; Run tests
;; From REPL:
(clojure.test/run-tests 'my.core-test)

;; From command line:
;; clj -M:test
```

### Property-Based Testing with test.check

```python
# Python - hypothesis
from hypothesis import given
from hypothesis import strategies as st

@given(st.lists(st.integers()))
def test_reverse_reverse(lst):
    assert list(reversed(list(reversed(lst)))) == lst
```

```clojure
;; deps.edn:
;; org.clojure/test.check {:mvn/version "1.1.1"}

(require '[clojure.test.check :as tc]
         '[clojure.test.check.generators :as gen]
         '[clojure.test.check.properties :as prop])

(def reverse-reverse-prop
  (prop/for-all [lst (gen/vector gen/int)]
    (= (reverse (reverse lst)) lst)))

(tc/quick-check 1000 reverse-reverse-prop)
; → {:result true, :num-tests 1000, ...}

;; Integrated with clojure.test:
(require '[clojure.test.check.clojure-test :refer [defspec]])

(defspec reverse-is-involution 1000
  (prop/for-all [v (gen/vector gen/int)]
    (= v (vec (reverse (reverse v))))))
```

---

## 19. Build Tools and Dependencies

### Dependencies, aliases, and entry points have separate jobs

`deps.edn` is data read by the Clojure CLI. `:paths` identifies source/resource
roots; `:deps` puts libraries on the classpath. An alias is a named set of
options that participates only when selected. Dependency versions in this
guide are examples, not a promise that they are the newest releases.

An alias that only adds a test directory and test-runner dependency does not
run tests by itself. It also needs a main function or an execution function:

```clojure
;; Example fragment inside the top-level :aliases map:
{:test {:extra-paths ["test"]
        :main-opts ["-m" "cognitect.test-runner"]}}
```

With the test-runner dependency present, `clj -M:test` selects the alias and
runs its `-main` function. `clj -M -m myapp.core` runs `myapp.core/-main`.
`clj -X:alias` calls an execution function with an options map; `clj -T:build`
uses the tool-oriented execution mode for build tasks. A plain `clj` starts a
REPL. Adding a dependency does not automatically require its namespaces, and
requiring a namespace does not download an undeclared dependency.

### deps.edn in Depth

```clojure
;; deps.edn — the modern approach

{;; Source paths
 :paths ["src" "resources"]

 ;; Maven dependencies
 :deps {org.clojure/clojure          {:mvn/version "1.11.1"}
        org.clojure/core.async        {:mvn/version "1.6.673"}
        cheshire/cheshire             {:mvn/version "5.11.0"}
        ring/ring-core                {:mvn/version "1.10.0"}
        metosin/malli                 {:mvn/version "0.13.0"}}

 :aliases
 {;; Dev alias — extra deps for development
  :dev
  {:extra-deps {nrepl/nrepl {:mvn/version "1.0.0"}
                cider/cider-nrepl {:mvn/version "0.42.1"}}
   :extra-paths ["dev"]}

  ;; Test alias
  :test
  {:extra-paths ["test"]
   :extra-deps {io.github.cognitect-labs/test-runner
                {:git/tag "v0.5.1"
                 :git/sha "dfb30dd7f88a71fa3f5d9d0d3c3a6dcccddc2bfb"}}}

  ;; Run tests
  :run-tests
  {:main-opts ["-m" "cognitect.test-runner"
               "-d" "test"]}

  ;; Uber jar
  :uberjar
  {:replace-deps {com.github.seancorfield/depstar {:mvn/version "2.1.303"}}
   :exec-fn hf.depstar/uberjar
   :exec-args {:aot true :main-class my.core}}

  ;; Start REPL with nREPL server
  :nrepl
  {:extra-deps {nrepl/nrepl {:mvn/version "1.0.0"}}
   :main-opts ["-m" "nrepl.cmdline" "--interactive"]}

  ;; Git dependency
  :some-lib
  {:extra-deps
   {io.github.some/library
    {:git/url "https://github.com/some/library"
     :git/sha "abc1234def5678"}}}}}
```

### Common Libraries

| Category        | Library                   | Python Equivalent    |
| --------------- | ------------------------- | -------------------- |
| HTTP Client     | `clj-http`                | `requests`           |
| HTTP Server     | `ring` + `compojure`      | `flask` / `django`   |
| JSON            | `cheshire`                | `json`               |
| SQL             | `next.jdbc`               | `sqlalchemy`         |
| Data validation | `malli` or `spec`         | `pydantic`           |
| Testing         | `clojure.test`            | `pytest`             |
| Async           | `core.async`              | `asyncio`            |
| Logging         | `timbre`                  | `logging`            |
| Config          | `aero`                    | `python-dotenv`      |
| Web scraping    | `enlive`                  | `beautifulsoup4`     |
| CLI             | `tools.cli`               | `argparse` / `click` |
| Dates           | `clj-time` or `java.time` | `datetime`           |

---

## 20. Common Patterns and Idioms

### Data-Oriented Programming

Clojure favors plain maps and vectors over custom types:

```python
# Python OOP approach
class User:
    def __init__(self, name, age, email):
        self.name = name
        self.age = age
        self.email = email

    def to_dict(self):
        return {"name": self.name, "age": self.age}
```

```clojure
;; Clojure data-oriented approach — just use maps
(def user {:name "Alice" :age 30 :email "alice@example.com"})

;; Functions operate on maps
(defn user-display-name [{:keys [name age]}]
  (str name " (" age ")"))

(user-display-name user)   ; → "Alice (30)"

;; Build pipelines that transform data
(defn process-users [users]
  (->> users
       (filter #(>= (:age %) 18))
       (map #(select-keys % [:name :email]))
       (sort-by :name)))
```

### Separate pure transformations from the action that stores them

A function returning a new map does not save it anywhere. Let callers decide
whether the result should become the next state, an HTTP response, or a file:

```clojure
(defn birthday [person]
  (update person :age inc))
(let [original {:name "Ada" :age 30}
      revised (birthday original)]
  [(:age original) (:age revised)])
; => [30 31]
```

This separation lets a test call `birthday` with data and compare the result
without starting a database. `memoize` fits pure functions with repeat inputs:
it remembers prior arguments and results. Avoid memoizing a function for its
effects or expecting cached answers to refresh automatically. Its cache can
also grow as new distinct arguments arrive.

### The Update Pattern

```python
# Python - often mutate
user.age = user.age + 1
user.scores.append(100)
```

```clojure
;; Clojure - produce new values
(update user :age inc)
(update user :scores conj 100)
(update-in user [:address :city] str/upper-case)
```

### Memoization

```python
from functools import lru_cache

@lru_cache(maxsize=None)
def fibonacci(n):
    if n <= 1:
        return n
    return fibonacci(n-1) + fibonacci(n-2)
```

```clojure
;; Built-in memoize
(def fibonacci
  (memoize
    (fn [n]
      (if (<= n 1)
        n
        (+ (fibonacci (- n 1))
           (fibonacci (- n 2)))))))

(fibonacci 40)   ; fast — cached
```

### Spec: Data Validation and Generation

```python
# Python - pydantic
from pydantic import BaseModel, validator

class User(BaseModel):
    name: str
    age: int

    @validator('age')
    def age_must_be_positive(cls, v):
        if v < 0:
            raise ValueError('must be positive')
        return v
```

```clojure
(require '[clojure.spec.alpha :as s])

;; Define specs
(s/def ::name string?)
(s/def ::age (s/and int? pos?))
(s/def ::email (s/and string? #(re-matches #".+@.+" %)))

(s/def ::user
  (s/keys :req-un [::name ::age]
          :opt-un [::email]))

;; Validate
(s/valid? ::user {:name "Alice" :age 30})   ; → true
(s/valid? ::user {:name "Bob" :age -1})     ; → false

;; Explain what's wrong
(s/explain ::user {:age -1})
;; Prints: val: {:age -1} fails spec: :my.ns/user
;;         at: [:name] predicate: clojure.core/string?

;; Generate test data!
(require '[clojure.spec.gen.alpha :as gen])
(gen/sample (s/gen ::user) 3)
; → ({:name "a" :age 1} {:name "bc" :age 3} ...)

;; Instrument functions
(s/fdef greet
  :args (s/cat :name ::name)
  :ret string?)

(require '[clojure.spec.test.alpha :as stest])
(stest/instrument `greet)   ; now greet validates args at runtime
```
Read `(s/def ::age (s/and int? pos?))` as “register a spec named `::age`
that requires an integer greater than zero.” `::age` expands to a keyword in
the current namespace. In `s/keys`, `:req-un [::name ::age]` uses the specs
identified by those qualified keywords while requiring unqualified input keys
`:name` and `:age`. Defining a spec does not automatically validate every map.
Call `s/valid?`, `s/explain`, or an appropriate validation boundary explicitly.

`stest/instrument` checks function arguments against the registered `:args`
spec; it does not by itself check `:ret` on every call. Generative checking
with `stest/check` can check results too and requires the test.check library.
Spec generation examples also need that dependency.


---

## 21. Transducers

Transducers are composable, reusable transformations that work independently of the data source. They can avoid intermediate sequence layers when applying map/filter-style operations; the consumer chooses the source and result.
### Build the transformation, then choose how to consume it

The collection argument is the key difference between a sequence operation and
its transducer form:

```clojure
(map inc [1 2 3]) ; sequence form: values appear when consumed
(map inc)         ; transducer form: a reusable transformation, no input yet
```

A transducer describes how incoming values reach a **reducing function**.
A reducing function combines an accumulator with the next value, like `+` in
`(reduce + 0 [1 2 3])`. A transducer can change, skip, or stop inputs before
they reach that function. It does not contain a source collection or result.

```clojure
(def increment-then-even
  (comp (map inc)
        (filter even?)))

(into [] increment-then-even [1 2 3 4])       ; => [2 4]
(transduce increment-then-even + 0 [1 2 3 4]) ; => 6
(into [] increment-then-even [9 10])          ; => [10]
```

Trace one value at a time: `1` becomes `2` and reaches the reducer; `2` becomes
`3` and is skipped; `3` becomes `4` and reaches the reducer; `4` becomes `5`
and is skipped. `into` gathers `2` and `4` into a vector. `transduce` uses `+`
to combine them, starting at `0`, so its result is `6`.

For composed transducers, inputs pass through the listed transformations from
left to right. This differs from the right-to-left call order of ordinary
function composition. The transducers wrap the reducer, which accounts for
that input-processing order. `into` and `transduce` consume now; `sequence`
exposes transformed results lazily. Reusing the transformation starts a new
run; it does not reuse prior output.

Choose a transducer when the same transformation feeds different destinations,
or when avoiding intermediate sequence layers helps. A short ordinary sequence
pipeline is often easier to read. Neither approach automatically runs in
parallel, and a normal lazy pipeline does not build a full intermediate vector
at each step.


```python
# Python - map/filter are lazy iterators; list collects the final result
result = list(filter(lambda x: x % 2 == 0,
                     map(lambda x: x * 2,
                         range(1000000))))
```

```clojure
;; Without transducers - creates intermediate lazy seqs
(->> (range 1000000)
     (map #(* % 2))
     (filter even?)
     (take 5))

;; With transducers - single pass, no intermediates
(def xf
  (comp (map #(* % 2))    ; note: no collection argument!
        (filter even?)
        (take 5)))

;; Apply to different sources
(transduce xf conj [] (range 1000000))   ; → [0 2 4 6 8]
(transduce xf + 0 (range 1000000))       ; → 20 (sum)
(sequence xf (range 1000000))            ; → lazy seq

;; Transducers work on channels too!
(async/chan 10 xf)   ; channel that transforms values as they pass through

;; Creating custom transducers
(defn my-map [f]
  (fn [rf]                    ; returns a reducing function
    (fn
      ([] (rf))               ; arity 0: init
      ([result] (rf result))  ; arity 1: completion
      ([result input]         ; arity 2: step
       (rf result (f input))))))
```

---

## 22. core.async

`core.async` brings Go-style concurrency with channels and goroutines (called `go` blocks):
### A channel is a handoff point for values

Putting sends a value; taking receives one. A buffer lets puts complete before
a receiver arrives, up to its capacity. An unbuffered channel requires a
matching take. A put or take can therefore wait even though creating a channel
returns immediately.

```clojure
(require '[clojure.core.async :as async])
(let [messages (async/chan 1)]
  (async/>!! messages "hello")
  (async/close! messages)
  [(async/<!! messages) (async/<!! messages)])
; => ["hello" nil]
```

First the one-slot buffer accepts `"hello"`. Closing says there will be no
more puts. The first take drains the buffered value; the next take returns
`nil`, signaling a closed, drained channel. Channels cannot carry `nil`, so
that marker is unambiguous. `false` is a valid channel value: use `if-some` or
`when-some` when a consumer should continue after receiving `false`.

`>!!` and `<!!` block the current thread. Inside a `go` block, `>!` and `<!`
can park the operation while the thread does other `go` work. The single-`!`
forms must appear in a supported `go` context; they cannot be called in an
ordinary helper function that a `go` block happens to invoke. Use `thread` or
futures for blocking I/O rather than occupying the `go` execution pool.

`go` returns a channel carrying its body's result. It is not a future with
future-style exception propagation or automatic cancellation of sibling tasks.
Pass explicit result/error values and arrange channel closure when the program
needs those guarantees. On JVM Clojure, add `org.clojure/core.async` to the
project dependencies before requiring it.


```python
# Python asyncio
import asyncio

async def producer(queue):
    for i in range(5):
        await queue.put(i)
        await asyncio.sleep(0.1)

async def consumer(queue):
    while True:
        item = await queue.get()
        print(f"Got: {item}")

async def main():
    queue = asyncio.Queue()
    await asyncio.gather(producer(queue), consumer(queue))
```

```clojure
(require '[clojure.core.async :as async
           :refer [go >! <! >!! <!! chan close! timeout]])

;; Channels
(def ch (chan))           ; unbuffered
(def ch (chan 10))        ; buffered with size 10
(def ch (chan 10 (map inc)))  ; buffered with transducer

;; go blocks: lightweight "goroutines" (run on thread pool)
(go
  (dotimes [i 5]
    (<! (timeout 100))    ; non-blocking wait 100ms
    (>! ch i)))           ; put value onto channel

;; Take from channel
(go
  (loop []
    (when-some [v (<! ch)]
      (println "Got:" v)
      (recur))))

;; Blocking operations (outside go blocks)
(>!! ch "value")          ; blocking put
(<!! ch)                  ; blocking take

;; Select: wait for first ready channel (like Go's select)
(let [c1 (chan) c2 (chan)]
  (go (>! c1 "one"))
  (go (>! c2 "two"))
  (let [[value port] (async/alts!! [c1 c2])]
    (println (if (= port c1) "From c1:" "From c2:") value)))

;; Pipeline: parallel processing
(let [in  (chan 10)
      out (chan 10)]
  (async/pipeline-async
   4                          ; parallelism
   out
   (fn [x result-chan]        ; async processing fn
     (go
       (<! (timeout (rand-int 100)))  ; simulate async work
       (>! result-chan (* x x))
       (close! result-chan)))
   in)

  (async/onto-chan! in (range 10))
  (async/<!! (async/into [] out)))
```

---

## 23. Debugging and REPL

### The REPL-Driven Workflow

This is fundamentally different from Python's edit-run-debug cycle:

```python
# Python workflow
# 1. Write code in file
# 2. Run script / test
# 3. See error
# 4. Add print statements
# 5. Repeat
```

```clojure
;; Clojure workflow
;; 1. Start REPL connected to your editor
;; 2. Write function
;; 3. Evaluate it in place (C-c C-e in CIDER, Ctrl+Enter in Calva)
;; 4. Try it immediately in REPL
;; 5. Modify and re-evaluate
;; No restart needed — changes are live
```

### Inspect one step at a time

At the REPL, evaluate an inner expression before the full pipeline. Supply
small input values so that each intermediate result can be checked:

```clojure
(mapv inc [1 2 3])                        ; => [2 3 4]
(vec (filter even? [2 3 4]))              ; => [2 4]
(reduce + 0 [2 4])                        ; => 6
```

The REPL keeps prior definitions until changed or removed. Editing a source
file does not update an already running process until you evaluate or reload
the changed definition. Re-evaluating a function also does not rerun callers
or replace data already held elsewhere. Test a fresh call after each change.

`doc`, `source`, and `pst` are REPL helpers from `clojure.repl`; if they are
not already referred by your REPL startup, require them with
`(require '[clojure.repl :refer [doc source pst find-doc apropos dir]])`.
`#break` is CIDER-specific reader syntax, and Swing inspectors require a JVM
with a graphical environment. `tap>` schedules delivery to tap handlers;
its return value is not the handler's output and printing can happen later.

### Inspecting Values

```clojure
;; Print and return (like Python's print but returns value)
(defmacro spy [x]
  `(let [v# ~x]
     (println "=>" '~x "=>" v#)
     v#))

(spy (* 2 3))   ; prints: => (* 2 3) => 6, returns 6

;; tap> and add-tap (Clojure 1.10+)
;; Like a pub/sub for debug values
(add-tap (fn [v] (println "TAP:" v)))
(tap> {:user "Alice" :action "login"})   ; → TAP: {:user Alice, :action login}

;; Clojure inspector
(require '[clojure.inspector :as inspector])
(inspector/inspect-tree {:a {:b {:c 42}}})   ; opens Swing GUI

;; pp/pprint for pretty printing
(require '[clojure.pprint :as pp])
(pp/pprint {:name "Alice" :scores [1 2 3] :address {:city "NYC"}})
```

### CIDER Debugger (Emacs)

```clojure
;; Add #break before any expression in source
(defn factorial [n]
  (if (zero? n)
    1
    (* n #break (factorial (dec n)))))
;; Evaluating this function will pause at #break

;; Debugger commands:
;; n = next step
;; c = continue
;; i = inspect value
;; e = eval expression in current context
;; q = quit
```

### Common REPL Operations

```clojure
;; Documentation
(doc map)              ; show docstring
(doc clojure.string/split)
(find-doc "reduce")    ; search docs by string

;; Source
(source map)           ; show source code!
(source defn)

;; Apropos: find functions by pattern
(apropos "filter")     ; → (filter filterv keep keep-indexed ...)

;; Reflection
(class "hello")        ; → java.lang.String
(type [1 2 3])         ; → clojure.lang.PersistentVector
(meta #'map)           ; metadata on the var
(dir clojure.string)   ; list all public vars in namespace

;; Reload namespace
(require '[my.namespace :reload])
(require '[my.namespace :reload-all])  ; reload and all dependencies

;; Stacktrace
(pst)                  ; print last stacktrace
(pst 10)               ; print last 10 frames
```

---

## 24. Style and Conventions

### Naming Conventions

```clojure
;; Functions and variables: kebab-case (hyphen-separated)
(defn calculate-user-score [user] ...)
(def default-timeout 5000)

;; Predicates end in ?
(defn valid? [x] ...)
(defn empty? [coll] ...)

;; Destructive/side-effecting functions end in !
(defn reset! [atom val] ...)      ; built-in example
(defn save-to-db! [user] ...)     ; your convention

;; Private: use defn- or metadata
(defn- internal-helper [] ...)
(def ^:private my-private-var 42)

;; Dynamic vars (rebindable): *earmuffs*
(def ^:dynamic *debug-mode* false)
(def ^:dynamic *current-user* nil)

;; Constants: just regular defs (no special convention)
(def max-retries 3)

;; Namespace aliases: short and meaningful
(require '[clojure.string :as str])
(require '[clojure.set :as set])
(require '[clojure.java.io :as io])
(require '[clojure.core.async :as async])
```

### Punctuation in names is usually a convention

`empty?` and `swap!` are complete function names. `?` suggests a predicate;
`!` warns about mutation or effects. Those characters do not add runtime
behavior. Likewise, hyphens belong to names: `user-score` is one symbol,
whereas `(- user score)` calls subtraction.

A dynamic Var is an explicit exception to ordinary local binding rules:

```clojure
(def ^:dynamic *greeting* "Hello")
[(binding [*greeting* "Hi"] *greeting*)
 *greeting*]
; => ["Hi" "Hello"]
```

`^:dynamic` is metadata that permits `binding` to give this Var a temporary
thread-local value. The outer value is restored when the body finishes, even
on exception. Use `let` for ordinary local names; reserve dynamic Vars for
context that called code deliberately reads, such as output streams.

### Formatting

```clojure
;; Closing parens stay on the last line (same as Emacs Lisp)
;; NOT on their own lines

;; GOOD:
(defn foo [x y]
  (let [result (+ x y)]
    (* result 2)))

;; BAD (C-style):
(defn foo [x y]
  (let [result (+ x y)]
    (* result 2)
  )
)

;; Indent with 2 spaces
;; Align map literals
{:name  "Alice"
 :age   30
 :email "alice@example.com"}

;; Threading macros: each step on its own line
(->> users
     (filter active?)
     (map :email)
     (sort)
     (take 10))

;; Use cljfmt or zprint for automatic formatting
```

### When to Use What

```
Use def for:        global stable values and functions
Use let for:        local bindings within a function
Use atom for:       one changing value, with atomic concurrent updates
Use ref for:        coordinated changes across multiple values (STM)
Use agent for:      async state updates

Use map for:        transforming every element
Use filter for:     keeping elements matching a predicate
Use reduce for:     aggregating a sequence to a single value
Use for for:        comprehension with multiple bindings
Use doseq for:      side effects over a sequence

Use vector [] for:  ordered sequences, indexed access
Use list () for:    code representation, stack-like use
Use map {} for:     key-value data
Use set #{} for:    unique values, membership testing

Use protocol for:   defining interfaces across types
Use multimethod for: dispatch on arbitrary values
Use record for:     named structured data with known fields

Use ->> for:        sequence pipelines (data flows through last position)
Use -> for:         object-style chains (data in first position)
Use as-> for:       mixed threading
```

### The Functional Style

```clojure
;; AVOID: imperative style
(defn process-orders [orders]
  (let [result (atom [])]
    (doseq [order orders]
      (when (= (:status order) :pending)
        (swap! result conj (process-order order))))
    @result))

;; PREFER: functional style
(defn process-orders [orders]
  (->> orders
       (filter #(= (:status %) :pending))
       (map process-order)))

;; AVOID: nested ifs
(defn categorize [n]
  (if (< n 0)
    :negative
    (if (= n 0)
      :zero
      (if (< n 10)
        :small
        :large))))

;; PREFER: cond
(defn categorize [n]
  (cond
    (< n 0)  :negative
    (= n 0)  :zero
    (< n 10) :small
    :else    :large))
```

---

## Quick Reference Card

### Python → Clojure Cheat Sheet

| Python                    | Clojure                          |
| ------------------------- | -------------------------------- |
| `x = 5`                   | `(def x 5)`                      |
| `x = y = 0`               | `(def x 0) (def y 0)`            |
| local `x = 5`             | `(let [x 5] ...)`                |
| `def f(x): return x*2`    | `(defn f [x] (* x 2))`           |
| `lambda x: x*2`           | `#(* % 2)` or `(fn [x] (* x 2))` |
| `f(x)`                    | `(f x)`                          |
| `f(*args)`                | `(apply f args)`                 |
| `if a: b else: c`         | `(if a b c)`                     |
| `a and b`                 | `(and a b)`                      |
| `a or b`                  | `(or a b)`                       |
| `not a`                   | `(not a)`                        |
| `a == b`                  | `(= a b)`                        |
| `a is b`                  | `(identical? a b)`               |
| `print(x)`                | `(println x)`                    |
| `[1,2,3]`                 | `[1 2 3]`                        |
| `(1,2,3)`                 | `[1 2 3]` (use vector)           |
| `{"a":1}`                 | `{:a 1}`                         |
| `{1,2,3}`                 | `#{1 2 3}`                       |
| `lst[0]`                  | `(first lst)` or `(lst 0)`       |
| `lst[-1]`                 | `(last lst)`                     |
| `lst[1:]`                 | `(rest lst)`                     |
| `lst[a:b]`                | `(subvec lst a b)`               |
| `len(lst)`                | `(count lst)`                    |
| `x in lst`                | `(contains? (set lst) x)`                |
| `lst.append(x)`           | `(conj lst x)`                   |
| `d["k"]`                  | `(:k d)` or `(get d :k)`         |
| `d.get("k",v)`            | `(get d :k v)`                   |
| `d["k"] = v`              | `(assoc d :k v)`                 |
| `del d["k"]`              | `(dissoc d :k)`                  |
| `"k" in d`                | `(contains? d :k)`               |
| `map(f, lst)`             | `(map f lst)`                    |
| `filter(f, lst)`          | `(filter f lst)`                 |
| `sum(lst)`                | `(reduce + lst)`                 |
| `sorted(lst)`             | `(sort lst)`                     |
| `zip(a, b)`               | `(map vector a b)`               |
| `enumerate(lst)`          | `(map-indexed vector lst)`       |
| `[f(x) for x in xs]`      | `(for [x xs] (f x))`             |
| `[x for x in xs if p(x)]` | `(filter p xs)`                  |
| `try/except`              | `(try ... (catch ...))`          |
| `try/finally`             | `(try ... (finally ...))`        |
| `raise Exception(m)`      | `(throw (ex-info m {}))`         |
| `import mod`              | `(require '[mod ...])`           |
| `from mod import f`       | `(require '[mod :refer [f]])`    |
| `True`/`False`            | `true`/`false`                   |
| `None`                    | `nil`                            |
| `@dataclass`              | `defrecord`                      |
| `threading.Thread`        | `future`                         |
| `threading.Lock`          | `atom` or `ref`                  |
| `functools.partial`       | `partial`                        |
| `functools.reduce`        | `reduce`                         |
| `itertools.chain`         | `concat`                         |
| `itertools.islice`        | `take` / `drop`                  |
| `itertools.groupby`       | `group-by`                       |

---

## Where to Go From Here

1. **[Clojure.org](https://clojure.org)** — the official site with guides and reference.

2. **[Clojure for the Brave and True](https://www.braveclojure.com)** — the best free book for beginners, written with humor.

3. **[ClojureDocs](https://clojuredocs.org)** — documentation with community examples for every function.

4. **[4Clojure / Exercism](https://exercism.org/tracks/clojure)** — practice problems specifically for Clojure.

5. **[Clojurians Slack](https://clojurians.net)** — the main community chat. The `#beginners` channel is welcoming.

6. **Build something real** — pick a small project: a web scraper, a CLI tool, a small API. The [Clojure Cookbook](https://github.com/clojure-cookbook/clojure-cookbook) has recipes for common tasks.

7. **Learn the REPL workflow properly** — set up CIDER or Calva and force yourself to evaluate code from the editor instead of running scripts. This changes how you think about programming.

8. **Read [The Joy of Clojure](https://www.manning.com/books/the-joy-of-clojure)** — after you've written some code, this book explains the _why_ behind Clojure's design decisions.

9. **Study Rich Hickey's talks** — _Simple Made Easy_, _The Value of Values_, and _Hammock Driven Development_ on YouTube. These explain the philosophy that makes Clojure coherent rather than arbitrary.
