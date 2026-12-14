# From Python to Babashka: A Comprehensive Guide

Babashka lets you write command-line tools in Clojure with a fast-starting native
executable called `bb`. This guide starts with Python concepts and builds toward
scripts that read configuration, call REST APIs, transform data, and automate work.

For shell-focused examples, see the companion [Bash to Babashka guide](bash-to-babashka.md).

**Main path:** install `bb`; use the libraries it includes. JSON, YAML, HTTP,
filesystem operations, command-line parsing, subprocesses, tasks, and tests below
need no extra library dependencies. External libraries and pods appear only in
chapters 21 and 22.

Code-block syntax and complete report workflows were verified using
**Babashka 1.13.231**. Earlier checks used 1.12.208. These are verification
versions, not minimum requirements. Version-sensitive dependency resolution is
explained in chapter 21.

## Table of Contents

1. [Mental Model Shift](#1-mental-model-shift)
2. [The Environment](#2-the-environment)
3. [Basic Syntax](#3-basic-syntax)
4. [Values and Types](#4-values-and-types)
5. [Bindings and Immutability](#5-bindings-and-immutability)
6. [Functions](#6-functions)
7. [Control Flow and Truth](#7-control-flow-and-truth)
8. [Collections and Nested Data](#8-collections-and-nested-data)
9. [Sequences and Data Pipelines](#9-sequences-and-data-pipelines)
10. [Strings and Regular Expressions](#10-strings-and-regular-expressions)
11. [Namespaces and Script Structure](#11-namespaces-and-script-structure)
12. [Files and Safe Resource Lifetimes](#12-files-and-safe-resource-lifetimes)
13. [JSON and NDJSON](#13-json-and-ndjson)
14. [YAML Configuration](#14-yaml-configuration)
15. [REST API Requests](#15-rest-api-requests)
16. [Pagination and Bounded Retries](#16-pagination-and-bounded-retries)
17. [Command-Line Interfaces](#17-command-line-interfaces)
18. [Processes and Shell Automation](#18-processes-and-shell-automation)
19. [Errors and Exit Codes](#19-errors-and-exit-codes)
20. [Tasks and Tests](#20-tasks-and-tests)
21. [Optional Clojure Dependencies](#21-optional-clojure-dependencies)
22. [Optional Pods and SQLite](#22-optional-pods-and-sqlite)
23. [Complete Configuration-to-API Report](#23-complete-configuration-to-api-report)
24. [REPL Workflow and Migration Checklist](#24-repl-workflow-and-migration-checklist)
25. [Official References](#25-official-references)

---

## 1. Mental Model Shift

### Clojure syntax, scripting priorities

Babashka is a Clojure interpreter built using SCI and distributed as a native
binary. Ordinary scripts do not start a separate JVM or require Java to be
installed. It implements a substantial part of Clojure and bundles useful
libraries. It does **not** provide arbitrary access to every JVM library or Java
class. See the [Babashka introduction and compatibility notes](https://book.babashka.org/#_introduction).

| Python habit | Babashka approach |
|---|---|
| Python interpreter plus installed packages | `bb` plus its built-in namespaces |
| Call `f(x, y)` | Call `(f x y)` |
| Mutate a list or dictionary | Produce a new collection |
| Classes for many small records | Maps passed to functions |
| Statements inside blocks | Expressions that return values |
| Install HTTP/YAML packages separately | Require the bundled namespace |
| Virtual environment | Optional `bb.edn` project configuration |
| Reach for a shell pipeline | Compose functions or run explicit subprocesses |

The change in syntax is visible immediately. The change in how data moves is
more significant.

```python
# Python: update an existing dictionary.
account = {"name": "Maya", "active": False}
account["active"] = True
```

```clojure
;; Babashka: create an updated value.
(def account {:name "Maya" :active false})
(def enabled-account (assoc account :active true))

(:active account)          ; => false
(:active enabled-account) ; => true
```

`assoc` does not deep-copy the entire structure. Clojure's persistent collections
share unchanged structure. Prefer functions that receive values and return
values; keep network calls and file writes near the edge of your program.

### Choose the right runtime

Babashka is particularly convenient for command-line tools, CI tasks, API clients,
and data transformations. Use JVM Clojure when you need unrestricted JVM
libraries, JVM compilation features, or sustained compute performance. Keep
Python when an existing Python library is the central requirement; translating a
NumPy workflow into a scripting interpreter is a different project.

---

## 2. The Environment

### Install and verify

Install a binary for your operating system and CPU from the
[official installation instructions](https://github.com/babashka/babashka#installation).
For example:

```bash
# macOS with Homebrew
brew install borkdude/brew/babashka

# Windows with Scoop
scoop bucket add scoop-clojure https://github.com/littleli/scoop-clojure
scoop bucket add extras
scoop install babashka

# Verify the executable you will actually run.
bb --version
bb -e '(println "Hello from Babashka")'
```

Linux users can use the official release binaries or the installation options
linked above. Choose a build matching the platform, architecture, and, where
applicable, libc. Installing the native executable does not require installing
Clojure CLI, Leiningen, Java, or GraalVM.

### Expressions, files, and the REPL

| Goal | Command |
|---|---|
| Evaluate an expression | `bb -e '(+ 20 22)'` |
| Start an interactive REPL | `bb` |
| Run a script | `bb hello.clj Maya` |
| Run a namespaced main function | `bb -m app.main Maya` |
| List project tasks | `bb tasks` |
| Inspect available command options | `bb --help` |

Create `hello.clj`:

```clojure
(println "Hello," (or (first *command-line-args*) "world"))
```

On Unix-like systems an executable script can start with a shebang:

```clojure
#!/usr/bin/env bb
(println "Arguments:" *command-line-args*)
```

```bash
chmod +x hello.clj
./hello.clj Maya
```

Use `bb hello.clj` on platforms where shebang execution is unavailable. Shell
quoting differs between Bash, PowerShell, and `cmd.exe`; files are easier to share
than long quoted expressions.

### Learn incrementally

At the REPL, evaluate one expression at a time:

```clojure
(+ 1 2)                 ; => 3
(type {:name "Maya"})   ; inspect a value's type
(require '[clojure.repl :refer [doc]])
(doc mapv)              ; inspect the installed API
```

REPL results may include a printed return value. A script should call `println`,
`prn`, or another output function when output is required.

---

## 3. Basic Syntax

### Read calls from the outside inward

```python
print(max(3, 8) + 2)
```

```clojure
(println (+ (max 3 8) 2)) ; prints 10
```

A call is a list with the operation first: `(operation argument ...)`.
Parentheses group expressions; indentation helps humans see the nesting.

Follow the example from its smallest inner call to the outside:

1. `(max 3 8)` returns `8`.
2. The surrounding expression is now `(+ 8 2)`, which returns `10`.
3. `(println 10)` prints `10`. Its own return value is `nil`.

Use the parentheses to identify arguments. In `(+ (max 3 8) 2)`, the first
argument to `+` is the result of a whole call, not the name `max` by itself.

| Python | Babashka |
|---|---|
| `a + b` | `(+ a b)` |
| `a == b` | `(= a b)` |
| `a != b` | `(not= a b)` |
| `a <= b <= c` | `(<= a b c)` |
| `len(xs)` | `(count xs)` |
| `print(value)` | `(println value)` |
| `# comment` | `; comment` |
| `None` | `nil` |
| `True`, `False` | `true`, `false` |

### The four common collection literals

```clojure
[1 2 3]                  ; vector: indexed collection
{:name "Maya" :age 32}   ; map: key/value associations
#{"red" "blue"}          ; set: distinct values
'(1 2 3)                 ; quoted list: data, not a function call
```

Vectors use square brackets. Maps and sets use braces; a set has a leading `#`.
Unquoted lists are normally evaluated as calls. A quote asks the reader to treat
the following form as data.

Commas are optional whitespace, so `{:x 1, :y 2}` and `{:x 1 :y 2}` mean the
same thing. Strings always use double quotes; `'hello` is a quoted symbol, not a
string. See the [official syntax tutorial](https://clojure.org/guides/learn/syntax).

### Keywords and symbols are different

```clojure
(def status :ready)
status                   ; => :ready
:status                  ; => :status
"status"                 ; => "status"
```

`status` is a symbol that names a value. `:status` is a keyword value, often used
as a map key or a fixed choice. `"status"` is a string. These are different keys:

```clojure
(= :name "name")           ; => false
(get {:name "Maya"} "name") ; => nil
```

---

## 4. Values and Types

### Practical translations

| Python value | Babashka value | Important detail |
|---|---|---|
| `None` | `nil` | Missing lookup also commonly returns `nil` |
| Boolean | Boolean | Only `nil` and `false` are falsey |
| Integer | Integer | Arithmetic overflow rules differ |
| Float | Double | Binary floating-point approximation |
| `decimal.Decimal` | `12.50M` | BigDecimal literal; use explicit rounding policies |
| String | String | Double-quoted, immutable |
| List | Usually vector | `conj` appends to vectors |
| Tuple | Often vector | No separate tuple literal is needed |
| Dictionary | Map | Usually immutable |
| Set | Set | Usually immutable |
| Generator | Often lazy sequence | Deferred work has resource-lifetime implications |

### Numbers and division

```python
7 / 2       # 3.5
7 // 2      # 3
```

```clojure
(/ 7 2)        ; => 7/2, an exact ratio
(double (/ 7 2)) ; => 3.5
(quot 7 2)     ; => 3
(mod 7 2)      ; => 1
```

For negative values, Python `//` rounds down; Clojure `quot` truncates toward
zero. Do not mechanically translate negative integer division.

```clojure
(quot -7 2)   ; => -3
(mod -7 2)    ; => 1
(rem -7 2)    ; => -1
```

Use `+'` and `*'` when you want promoting integer arithmetic rather than overflow
at fixed-width limits. JSON cannot directly represent ratios; convert to the
numeric representation your external format expects.

### Parse text deliberately

```python
port = int("8080")
```

```clojure
(parse-long "8080")  ; => 8080
(parse-long "oops")  ; => nil
```

`parse-long` returning `nil` makes validation explicit. It does not raise the
same exception as Python's `int`.

This means `(when-not port ...)` can reject a failed parse, but it does not
reject numeric zero: zero is truthy in Clojure. To require a usable port, test
both conditions with `(and port (<= 1 port 65535))`. The `and` stops as soon as
a condition is false, so a failed parse never reaches the numeric comparison.

---

## 5. Bindings and Immutability

### Local names with `let`

```python
price = 12
quantity = 3
total = price * quantity
print(total)
```

```clojure
(let [price 12
      quantity 3
      total (* price quantity)]
  (println total))
```

Bindings in a `let` are sequential: later expressions can use earlier names.
The body returns its last expression. Use `def` for top-level values and `let`
inside functions; using `def` inside a function creates namespace-level state.

### Updating values

```python
scores = {"Maya": 10, "Leo": 8}
new_scores = {**scores, "Maya": scores["Maya"] + 1}
```

```clojure
(def scores {"Maya" 10 "Leo" 8})
(def new-scores (update scores "Maya" inc))

(dissoc new-scores "Leo") ; => {"Maya" 11}
scores                   ; => {"Maya" 10 "Leo" 8}
```

`assoc` replaces a value; `update` transforms a value using a function. Both
return a collection.

### Choosing between `assoc`, `dissoc`, and `update`

These functions return new collections. They do not change the original map.
The removal function is named **`dissoc`**, not `disassoc`.

```clojure
(def person {:name "Maya" :age 30})

;; assoc: add a missing key or replace an existing value.
(assoc person :role "admin")
;; => {:name "Maya" :age 30 :role "admin"}

(assoc person :age 31)
;; => {:name "Maya" :age 31}

;; dissoc: remove one or more keys. Missing keys are harmless.
(dissoc person :age)
;; => {:name "Maya"}

(dissoc person :age :name)
;; => {}

;; update: pass the current value to a function and store its result.
(update person :age inc)
;; => {:name "Maya" :age 31}

(update person :age + 5)
;; => {:name "Maya" :age 35}

person
;; => {:name "Maya" :age 30}, still unchanged
```

Use `assoc` when you already know the replacement value. Use `update` when
you want to calculate it from the current value. In `(update person :age + 5)`,
`update` calls `(+ 30 5)` and associates the result with `:age`.

For nested maps, a vector describes the path:

```clojure
(def settings {:server {:host "localhost" :port 8080}})

(get-in settings [:server :port])
;; => 8080

(assoc-in settings [:server :port] 9090)
;; => {:server {:host "localhost" :port 9090}}

(update-in settings [:server :port] inc)
;; => {:server {:host "localhost" :port 8081}}
```

Each expression above starts from the original `settings`. To combine updates,
thread the returned map into the next operation with `->`:

```clojure
(-> person
    (assoc :role "admin")
    (update :age inc)
    (dissoc :name))
;; => {:age 31 :role "admin"}
```

Related operations worth keeping nearby:

| Operation | Purpose | Example and result |
|---|---|---|
| `get` | Read a key, optionally defaulting when absent | `(get person :city "Unknown")` → `"Unknown"` |
| Keyword lookup | Read a keyword key | `(:name person)` → `"Maya"` |
| `select-keys` | Keep only selected keys | `(select-keys person [:name])` → `{:name "Maya"}` |
| `merge` | Combine maps; later values win | `(merge person {:age 40})` → `{:name "Maya" :age 40}` |
| `conj` | Add at the collection's natural insertion point | `(conj [1 2] 3)` → `[1 2 3]` |
| `disj` | Remove a member from a set | `(disj #{1 2 3} 2)` → `#{1 3}` |

### Explicit state with an atom

When a long-lived process needs shared state, an atom holds a replaceable value:

```clojure
(def counters (atom {:processed 0}))
(swap! counters update :processed inc)
@counters ; => {:processed 1}
```

`@` dereferences the atom. `swap!` can retry its function under contention, so
keep that function free of external side effects. Most short scripts need only
local bindings and transformations.

Read those three lines as separate actions:

1. `(atom {:processed 0})` creates a container holding a map; `counters` names
   the container.
2. `swap!` passes its current map to `(update current-map :processed inc)` and
   stores the returned map in the same container.
3. `@counters` reads the value currently inside it. It is shorthand for
   `(deref counters)`.

The map is still immutable. The atom supplies the explicit place where a
program can replace one map with another. The `!` in `swap!` is part of its
name and conventionally signals an operation that changes state.

---

## 6. Functions

### Named and anonymous functions

```python
def greet(name):
    return f"Hello, {name}"

names = ["Maya", "Leo"]
messages = list(map(greet, names))
```

```clojure
(defn greet [name]
  (str "Hello, " name))

(def names ["Maya" "Leo"])
(mapv greet names) ; => ["Hello, Maya" "Hello, Leo"]

(mapv (fn [x] (* x x)) [2 3 4]) ; => [4 9 16]
(mapv #(* % %) [2 3 4])        ; same shorthand
```

There is no `return` keyword for ordinary function bodies. The last expression
is the result. In `#(...)`, `%` is the first argument; `%1`, `%2`, and `%&` are
available for multiple or remaining arguments. Do not nest `#(...)` literals;
use `fn` for an inner function.

The two square-producing expressions differ only in how the function is written:

```clojure
(fn [n] (* n n)) ; A function with one named parameter, n.
#(* % %)        ; The same calculation with % naming its argument.
```

`mapv` calls that function once for each input value and collects its return
values into a vector: `2` produces `4`, `3` produces `9`, and `4` produces `16`.
Use `fn` when names help explain the calculation. Use `#(...)` for short
functions whose arguments are clear from the surrounding call.

### Defaults and variable arguments

```python
def greet(name="world"):
    return f"Hello, {name}"
```

```clojure
(defn greet
  ([] (greet "world"))
  ([name] (str "Hello, " name)))

(defn add-all [& numbers]
  (reduce + 0 numbers))

(add-all 1 2 3) ; => 6
```

Each bracketed argument vector defines one supported arity.

An **arity** is the number of arguments a call accepts. In the `greet` definition,
`[]` handles `(greet)` and calls `(greet "world")`; `[name]` handles a call with
one argument. In `[& numbers]`, `&` collects all supplied arguments into one
sequence named `numbers`. `(reduce + 0 numbers)` starts at zero and adds them.
For many options, pass a map:

```clojure
(require '[clojure.string :as str])

(defn greeting [{:keys [name loud?]
                 :or {name "world" loud? false}}]
  (let [text (str "Hello, " name)]
    (if loud?
      (str/upper-case text)
      text)))
```

Map destructuring defaults apply to missing keys, not keys present with `nil`.

### Functions are values

```clojure
(def add-tax #(* % 1.2))
(mapv add-tax [10 20])          ; => [12.0 24.0]
(apply max [3 9 4])            ; => 9
((partial + 10) 5)             ; => 15
```

`apply` supplies a collection as positional arguments, like Python's `f(*args)`.

For example, `(apply max [3 9 4])` makes the call `(max 3 9 4)`. By contrast,
`partial` creates a new function with some arguments already filled in:
`(partial + 10)` waits for another number, and calling it with `5` computes
`(+ 10 5)`. Use `apply` when you already have the arguments in a collection;
use `partial` when you want to pass a configured function to another function.

---

## 7. Control Flow and Truth

### The falsey trap

Only `nil` and `false` are falsey. Empty strings, empty collections, and zero are
truthy. This affects default values, optional arguments, and API fields.

| Value | Python truth | Babashka truth |
|---|---|---|
| None / `nil` | False | False |
| False / `false` | False | False |
| Zero | False | True |
| Empty string | False | True |
| Empty list/vector | False | True |
| Empty map | False | True |

```python
if users:
    print("Has users")
```

```clojure
(def users [])
(when (seq users)
  (println "Has users"))
```

`seq` returns `nil` for an empty collection. Use `empty?`, `seq`, `zero?`,
`nil?`, and `clojure.string/blank?` to express the condition you mean.
The [flow-control tutorial](https://clojure.org/guides/learn/flow) explains these
expression-oriented forms.

### Branches return values

```clojure
(defn label [n]
  (if (pos? n) "positive" "zero or negative"))

(defn temperature-label [n]
  (cond
    (< n 0) :freezing
    (< n 25) :mild
    :else :hot))

(case :json
  :json "application/json"
  :text "text/plain"
  "application/octet-stream")
```

`when` is useful for a conditional action with no alternative. `do` groups
multiple expressions where one expression is expected.

### Preserve `false` when it is data

```clojure
(def config {:enabled false})
(or (:enabled config) true)      ; => true, loses the explicit false!
(get config :enabled true)       ; => false, defaults only when key is absent
(contains? config :enabled)      ; => true
(some? (:enabled config))        ; => true
```

`if-let` tests truthiness. `if-some` tests whether a value is non-`nil` and
therefore keeps `false` as a valid present value.

### Loops for effects and loops for values

```python
for name in ["Maya", "Leo"]:
    print(name)

squares = [x * x for x in range(4)]
```

```clojure
(doseq [name ["Maya" "Leo"]]
  (println name))

(vec (for [x (range 4)] (* x x))) ; => [0 1 4 9]
```

`doseq` executes effects now. `for` produces a lazy sequence; use `mapv`,
`into`, or `vec` when you need an eager result. For explicit state transitions:

```clojure
(loop [n 3 result []]
  (if (zero? n)
    result
    (recur (dec n) (conj result n)))) ; => [3 2 1]
```

`recur` must be in tail position and target the nearest enclosing loop or
function. It cannot jump across a `try` boundary.

---

## 8. Collections and Nested Data

### Everyday operations

| Python | Babashka | Result or caveat |
|---|---|---|
| `xs[0]` | `(nth xs 0)` | Throws if index is invalid |
| `d.get("name")` | `(get m :name)` | `nil` when absent |
| `d.get("name", "?")` | `(get m :name "?")` | Default for an absent key |
| `"name" in d` | `(contains? m :name)` | Key existence |
| `xs + [x]` | `(conj xs x)` | Append when `xs` is a vector |
| `{**a, **b}` | `(merge a b)` | Later maps win |
| `set(xs)` | `(set xs)` | Distinct values |
| `x in s` | `(contains? s x)` | Boolean set membership |
| `sorted(xs)` | `(sort xs)` | Sequence result |
| `sorted(rows, key=...)` | `(sort-by :name rows)` | Keyword reads each map |

`contains?` on a vector checks whether an **index** exists. It does not search
for a value. `(contains? [10 20] 1)` is true; `(contains? [10 20] 20)` is false.
For an arbitrary sequence use `(some #(= target %) xs)`.

`conj` adds at the natural insertion point of its collection:

```clojure
(conj [1 2] 3)   ; => [1 2 3]
(conj '(1 2) 3)  ; => (3 1 2)
```

### Maps can describe domain records

```python
user = {"name": "Maya", "address": {"city": "Boston"}}
city = user["address"]["city"]
```

```clojure
(def user {:name "Maya" :address {:city "Boston"}})
(get-in user [:address :city])                 ; => "Boston"
(assoc-in user [:address :city] "Cambridge")    ; updated copy
(update-in user [:address :city] str " MA")    ; updated copy
(select-keys user [:name])                     ; => {:name "Maya"}
```

Maps and keywords can act as lookup functions:

```clojure
(:name user)      ; => "Maya"
(user :name)      ; => "Maya"
(mapv :name [{:name "Maya"} {:name "Leo"}]) ; => ["Maya" "Leo"]
```

In that last call, `mapv` receives `:name` as its function. For each row it
performs a lookup such as `(:name {:name "Maya"})`. The longer equivalent is
`(mapv (fn [row] (get row :name)) rows)`, for a collection named `rows`.
This convention explains why later examples use `(filter :active rows)`:
the lookup result becomes the condition for keeping each row.

### Destructuring names the fields you need

```python
first, second, *rest = [10, 20, 30, 40]
name = user["name"]
```

```clojure
(let [[first-value second-value & more] [10 20 30 40]]
  [first-value second-value more]) ; => [10 20 (30 40)]

(let [{:keys [name address]} user
      {:keys [city]} address]
  (str name " lives in " city))
```

For string-keyed maps use `:strs`, or explicit bindings:

```clojure
(let [{:strs [name]} {"name" "Maya"}]
  name) ; => "Maya"
```

**Destructuring** means giving local names to parts of a value. It is a binding
pattern, not an instruction to change the collection:

- `[first-value second-value & more]` takes the first two elements by position;
  `& more` collects the remaining elements.
- `{:keys [name address]}` reads `:name` and `:address` from `user`. It has the
  same purpose as binding `name` to `(:name user)` and `address` to `(:address user)`.
- The next binding reads `:city` from the already-bound `address`, so the
  example returns `"Maya lives in Boston"`.
- `:strs` performs the corresponding lookups for string keys such as `"name"`.

Use destructuring when several fields are needed together. A single `get` can
be easier to follow when you only need one field.

---

## 9. Sequences and Data Pipelines

### Translate comprehensions into transformations

```python
rows = [
    {"name": "Maya", "active": True},
    {"name": "Leo", "active": False},
]
names = sorted(row["name"].upper() for row in rows if row["active"])
```

```clojure
(require '[clojure.string :as str])

(def rows [{:name "Maya" :active true}
           {:name "Leo" :active false}])

(->> rows
     (filter :active)
     (map :name)
     (map str/upper-case)
     sort
     vec) ; => ["MAYA"]
```

`->>` inserts the preceding value as the **last** argument of each next form.
It fits sequence functions such as `map` and `filter`. `->` inserts it as the
**first** argument and fits many map and string operations:

```clojure
(-> {:count 2}
    (update :count inc)
    (assoc :status :ready)) ; => {:count 3 :status :ready}
```

### How `->` and `->>` pass values between calls

Both arrows let you write a calculation **from top to bottom**. Each step
receives the previous step's result. The difference is where that result is
inserted in the next call:

| Arrow | Insertion position | Shape of the next call |
|---|---|---|
| `->` | First argument, immediately after the function name | `(f result other-argument)` |
| `->>` | Last argument | `(f other-argument result)` |

#### `->`: put the data first

Start with a map. `assoc` adds or replaces a key's value; `dissoc` removes a key:

```clojure
(def person {:name "Maya" :age 30})

(-> person
    (assoc :age 31)
    (dissoc :name))
;; => {:age 31}
```

Read it as:

1. Start with `person`, which is `{:name "Maya" :age 30}`.
2. Insert it first in `(assoc :age 31)`, making `(assoc person :age 31)`.
   That returns `{:name "Maya" :age 31}`.
3. Insert that map first in `(dissoc :name)`, making
   `(dissoc {:name "Maya" :age 31} :name)`. That returns `{:age 31}`.

Without the arrow, write the same calculation as nested calls:

```clojure
(dissoc (assoc person :age 31) :name)
;; => {:age 31}
```

The arrow has not mutated `person`. Each map operation returned the value used
by the next operation.

#### `->>`: put the data last

Sequence functions commonly expect the collection after their other arguments:

```clojure
(->> [1 2 3 4]
     (map inc)
     (take 2)
     vec)
;; => [2 3]
```

Read it as:

1. Start with `[1 2 3 4]`.
2. Insert it last in `(map inc)`, making `(map inc [1 2 3 4])`.
   `inc` adds one, so the resulting values are `2, 3, 4, 5`.
3. Insert that result last in `(take 2)`, keeping its first two values.
4. Pass them to `vec`, producing the vector `[2 3]`.

Without the arrow:

```clojure
(vec (take 2 (map inc [1 2 3 4])))
;; => [2 3]
```

A bare function name such as `vec` means call it with the previous result:
`(vec result)`. With only one argument, first and last are the same position.

#### Choose by the function's argument order

Look at the ordinary call you want to make:

```clojure
(assoc person :age 31) ; Map first: use ->.
(map inc [1 2 3 4])    ; Collection last: use ->>.
```

Common first-argument functions include `get`, `assoc`, `dissoc`, and `update`.
Common last-argument functions include `map`, `filter`, `take`, and `reduce`.

These arrows are **macros**: they rewrite the call structure before it is
evaluated. They do not start threads or operating-system pipes. If argument
positions vary, use ordinary calls or name intermediate values with `let`:

```clojure
(let [older (assoc person :age 31)
      without-name (dissoc older :name)]
  without-name)
;; => {:age 31}
```

Choose the form that makes the data flow easiest to follow.

### Select the operation by intent

| Need | Function |
|---|---|
| Transform and return a vector | `mapv` |
| Filter lazily | `filter`, `remove` |
| Drop `nil` results while transforming | `keep` |
| Accumulate one result | `reduce` |
| Categorize rows | `group-by` |
| Count occurrences | `frequencies` |
| Flatten one level of mapped sequences | `mapcat` |
| Execute effects | `doseq`, `run!` |
| Collect into a chosen type | `into` |

```clojure
(reduce + 0 [10 20 30]) ; => 60
(group-by :team [{:team "ops" :name "Maya"}
                 {:team "ops" :name "Leo"}])
(frequencies ["ok" "failed" "ok"]) ; => {"ok" 2 "failed" 1}
(into {} (map (juxt :id identity)) [{:id 1 :name "Maya"}])
; => {1 {:id 1 :name "Maya"}}
```

The accumulator in `(reduce + 0 [10 20 30])` starts at `0`. It becomes
`10`, then `30`, then `60` as each element is added. Use `reduce` when many
values need to become one total or one accumulated result.

The lookup-map expression introduces three helpers:

- `identity` returns its argument unchanged.
- `juxt` creates a function that calls several functions on the same argument
  and returns their results in a vector.
- `into {}` collects two-element key/value pairs into a map.

Calling that new function with `{:id 1 :name "Maya"}` produces
`[1 {:id 1 :name "Maya"}]`: `((juxt :id identity) {:id 1 :name "Maya"})`.
Collecting that pair makes the lookup map shown.
The longer version below makes the pair construction explicit:

```clojure
(let [records [{:id 1 :name "Maya"}]
      pairs (map (fn [row] [(:id row) row]) records)]
  (into {} pairs))
;; => {1 {:id 1 :name "Maya"}}
```

In the earlier three-argument `into` call, `(map ...)` has no collection yet:
it describes a mapping step, and `into` supplies the collection. This is a
transducer form; the files chapter compares it with ordinary sequence calls.

### Laziness is deferred work

```clojure
(def pending (map #(do (println "working" %) (* % %)) [1 2 3]))
;; Defining pending does not promise to perform the work now.
(vec pending) ; realizes the sequence and returns a vector
```

A REPL may realize a sequence when it prints it. Chunking can also realize more
items than a consumer requested. Do not rely on lazy `map` to perform exactly
one side effect per requested element; use explicit effectful iteration.

A transducer describes a transformation without attaching it to an input:

```clojure
(def active-names (comp (filter :active) (map :name)))
(into [] active-names rows) ; => ["Maya"]
```

This becomes useful when you want an eager result with several transformations
and no intermediate lazy collections. It is optional for learning the basics.

In that transducer, `filter` tests each row's `:active` value, and `map`
extracts `:name` only for rows that passed the test. `comp` combines these
transformation steps. `into` supplies `rows` as input and `[]` as the result
type. The expanded sequence version is `(vec (map :name (filter :active rows)))`.
Both return `["Maya"]` for the two rows defined earlier.

---

## 10. Strings and Regular Expressions

```python
text = "  Maya,Leo  "
names = text.strip().split(",")
message = f"Found {len(names)} names"
```

```clojure
(require '[clojure.string :as str])

(def text "  Maya,Leo  ")
(def names (str/split (str/trim text) #","))
(def message (str "Found " (count names) " names"))
```

| Python | Babashka |
|---|---|
| `s.strip()` | `(str/trim s)` |
| `s.lower()` | `(str/lower-case s)` |
| `sep.join(xs)` | `(str/join sep xs)` |
| `s.startswith(prefix)` | `(str/starts-with? s prefix)` |
| `part in s` | `(str/includes? s part)` |
| `s.replace(a, b)` | `(str/replace s a b)` |
| `s.splitlines()` | `(str/split-lines s)` |
| `s == ""` | `(empty? s)` |
| Empty or whitespace-only text | `(str/blank? s)` |

```clojure
(re-find #"\d+" "build-204")    ; => "204"
(re-matches #"\d+" "204")      ; => "204"
(re-matches #"\d+" "build-204") ; => nil
(re-seq #"[A-Za-z]+" "one 2 two") ; => ("one" "two")
(format "%s processed %d files" "Maya" 3)
```

Regex literals start with `#"`. Capturing groups change the shape returned by
`re-find` and `re-matches`; inspect the result before destructuring it. Use
`str` to concatenate text rather than trying to add strings with `+`.

For a concrete capture, parentheses in the pattern name the part you want:

```clojure
(re-matches #"build-(\d+)" "build-204")
;; => ["build-204" "204"]

(second (re-matches #"build-(\d+)" "build-204"))
;; => "204"
```

The first vector element is the complete match; the second is the captured
digits. A failed match returns `nil`, so check for a match before parsing
captured text as a number. Use `re-find` to search within text and `re-matches`
when the entire input must fit the pattern.

---

## 11. Namespaces and Script Structure

### Require bundled libraries explicitly

```python
import json
from pathlib import Path
```

```clojure
(ns app.report
  (:require [cheshire.core :as json]
            [babashka.fs :as fs]
            [clojure.string :as str]))
```

A namespace organizes names. An alias such as `json` abbreviates a namespace;
`json/parse-string` names its function. `require` loads a namespace, not a PyPI
package. These three libraries are already available in `bb`.

Read the declaration from outside inward:

1. `ns` names this file's namespace `app.report`.
2. `:require` lists the other namespaces the file needs.
3. `[cheshire.core :as json]` loads Cheshire and assigns the alias `json`.
4. After this declaration, `(json/parse-string text)` calls a function in that
   library. The slash separates the alias from the function name.

At the REPL or in a small script, write `(require '[cheshire.core :as json])`.
The quote passes the library description as data. Inside `ns`, the declaration
already treats `:require` entries as descriptions, so that extra quote is absent.

### A small multi-file project

```text
report-project/
├── bb.edn
├── src/
│   └── app/
│       ├── main.clj
│       └── transform.clj
└── test/
    └── app/
        └── transform_test.clj
```

`bb.edn`:

```clojure
{:paths ["src" "test"]}
```

`src/app/transform.clj`:

```clojure
(ns app.transform)

(defn active-names [rows]
  (mapv :name (filter :active rows)))
```

`src/app/main.clj`:

```clojure
(ns app.main
  (:require [app.transform :as transform]))

(defn -main [& args]
  (prn {:arguments args
        :names (transform/active-names [{:name "Maya" :active true}])}))
```

```bash
bb -m app.main hello
```

For the command above, Babashka loads `app.main`, then calls its `-main`
function with the string `"hello"`. The `[& args]` parameter gathers the
arguments into a sequence. The function calls `transform/active-names` with
one active row and prints a map containing `:names ["Maya"]` plus the arguments.
The `-` at the start of `-main` is part of the conventional entry-point name.

A namespace segment with a hyphen maps to a filename with an underscore:
`app.transform-test` lives in `app/transform_test.clj`. Run project commands
from the project directory to make relative paths predictable.

A file invoked with `bb -m` does not need a top-level call to `-main`. A direct
script invoked with `bb script.clj` normally makes its own call. Do not combine
both entry-point conventions accidentally and run the same job twice.

---

## 12. Files and Safe Resource Lifetimes

### Small files with `slurp` and `spit`

```python
from pathlib import Path

text = Path("input.txt").read_text(encoding="utf-8")
Path("output.txt").write_text(text.upper(), encoding="utf-8")
```

```clojure
(require '[clojure.string :as str])

(def text (slurp "input.txt" :encoding "UTF-8"))
(spit "output.txt" (str/upper-case text) :encoding "UTF-8")
(spit "events.log" "finished\n" :append true :encoding "UTF-8")
```

`slurp` reads the entire input into memory. `spit` replaces the file unless
`:append true` is supplied. Neither creates missing parent directories.

### Paths with `babashka.fs`

```python
from pathlib import Path

out = Path("build") / "reports"
out.mkdir(parents=True, exist_ok=True)
files = sorted(str(p) for p in Path("src").rglob("*.clj"))
```

```clojure
(require '[babashka.fs :as fs])

(def out (fs/path "build" "reports"))
(fs/create-dirs out)
(def files (sort (map str (fs/glob "src" "**.clj"))))

(fs/exists? out)       ; => true
(fs/directory? out)    ; => true
(str (fs/absolutize out))
```

Filesystem helpers often return `java.nio.file.Path` objects; use `str` for
printing or an explicit conversion such as `fs/file` when an API requires a
`File`. Glob semantics follow Java path matching; test the pattern against your
actual tree. See [babashka.fs documentation](https://github.com/babashka/fs).

### Read lines while the reader is open

```python
with open("events.log", encoding="utf-8") as stream:
    errors = [line.rstrip("\n") for line in stream if "ERROR" in line]
```

```clojure
(require '[clojure.java.io :as io]
         '[clojure.string :as str])

(def errors
  (with-open [reader (io/reader "events.log" :encoding "UTF-8")]
    (into []
          (filter #(str/includes? % "ERROR"))
          (line-seq reader))))
```

`with-open` closes the resource after its body. `line-seq` is lazy: returning
`(map ... (line-seq reader))` from that body can leave work referring to an
already-closed reader. Realize the data with `into`, `mapv`, or `doall` **inside**
`with-open`, or perform the effect there with `doseq`.

In this example, `reader` names the open file handle. `line-seq` makes its lines
available one at a time, `filter` keeps lines containing `"ERROR"`, and `into []`
collects the kept strings into a vector before the handle closes. The returned
`errors` value is then ordinary in-memory data.

There are two equivalent ways to express that collection step:

```clojure
(into [] (filter even? [1 2 3 4]))
;; => [2 4]

(into [] (filter even?) [1 2 3 4])
;; => [2 4]
```

The first supplies the collection directly to `filter`. In the second,
`(filter even?)` describes a reusable filtering step called a **transducer**,
and `into` applies it while collecting from its third argument. Start with the
first form when learning; the file example uses the second form.

For very large files, compute a summary inside the scope instead of collecting
all matching lines. Keep resource ownership visible; do not close `*in*` in a
helper that does not own standard input.

---

## 13. JSON and NDJSON

Babashka includes `cheshire.core`. Python's standard `json` module and Cheshire
both turn JSON text into data; their key conventions need an explicit choice.
See the [Cheshire documentation](https://github.com/dakrone/cheshire).

### Parse and generate

```python
import json

text = """{
  "name": "Maya",
  "active": true,
  "manager": null
}"""
record = json.loads(text)
print(record["name"])
encoded = json.dumps(record, indent=2)
```

```clojure
(require '[cheshire.core :as json])

(def text
  "{
    \"name\": \"Maya\",
    \"active\": true,
    \"manager\": null
  }")
(def record (json/parse-string text))
(get record "name") ; => "Maya"

(json/generate-string record {:pretty true})
```

Babashka strings use ordinary double quotes even when they span multiple lines;
Python uses triple quotes for this purpose. Newlines and indentation inside a
Babashka string are preserved. Embedded double quotes still need `\"`; a single
quote quotes a Clojure expression rather than delimiting a string. The JSON
parser accepts the whitespace in the multiline example above.

| JSON | Clojure data |
|---|---|
| Object | Map |
| Array | Sequential collection; use `vec` when a vector is required |
| `true`, `false` | `true`, `false` |
| `null` | `nil` |
| String object key | String by default, keyword when requested |

### String keys versus keyword keys

```clojure
(def strings (json/parse-string "{\"name\":\"Maya\"}"))
(def keywords (json/parse-string "{\"name\":\"Maya\"}" true))

(get strings "name") ; => "Maya"
(:name strings)      ; => nil
(:name keywords)     ; => "Maya"

(json/generate-string {:name "Maya" :active false})
; => "{\"name\":\"Maya\",\"active\":false}"
```

Choose one representation at the boundary. String keys are useful for arbitrary
external field names; keyword keys are concise for a known application schema.
Keyword conversion does not validate that the data has the expected shape.

There are three separate values in the parse/transform/generate workflow:
the input JSON string, the map returned by parsing, and the output JSON string
returned by generation. A lookup such as `(get record "name")` operates on the
map. It does not search within the original text. Call `generate-string` only
when another program or file needs JSON text again.

### Files and explicit encoding

```clojure
(def data (json/parse-string (slurp "input.json" :encoding "UTF-8") true))
(spit "output.json"
      (str (json/generate-string data {:pretty true}) "\n")
      :encoding "UTF-8")
```

A JSON string is not an EDN string. Do not parse JSON with `read-string` or `eval`.
Use `clojure.edn/read-string` when the file format actually is EDN.

### NDJSON: one independent JSON value per line

```python
import json

with open("events.ndjson", encoding="utf-8") as source:
    for line in source:
        if line.strip():
            event = json.loads(line)
            print(event["id"])
```

```clojure
(require '[cheshire.core :as json]
         '[clojure.java.io :as io]
         '[clojure.string :as str])

(with-open [reader (io/reader "events.ndjson" :encoding "UTF-8")]
  (doseq [[index line] (map-indexed vector (line-seq reader))
          :when (not (str/blank? line))]
    (let [event (try
                  (json/parse-string line true)
                  (catch Exception _
                    (throw (ex-info "Invalid NDJSON"
                                    {:line (inc index)}))))]
      (println (:id event)))))
```

Write compact JSON and a newline for every record:

```clojure
(with-open [writer (io/writer "out.ndjson" :encoding "UTF-8")]
  (doseq [event [{:id 1} {:id 2}]]
    (.write writer (json/generate-string event))
    (.write writer "\n")))
```

Pretty-printed, multi-line JSON records are incompatible with the one-record-per-
line convention. This loop processes one line at a time, though an individual
line still needs to fit in memory.

---

## 14. YAML Configuration

`clj-yaml.core` is built into Babashka; a separate PyYAML-like installation is
unnecessary. Its keyword arguments are alternating keys and values, not one
options map. See the [clj-yaml project and user guide](https://github.com/clj-commons/clj-yaml).

### Read and write a configuration

```python
# Python comparison: PyYAML is an external Python dependency.
import yaml

config_text = """name: report
enabled: false
"""
config = yaml.safe_load(config_text)
print(config["enabled"])
text = yaml.safe_dump(config)
```

```clojure
(require '[clj-yaml.core :as yaml])

(def config-text
  "name: report
enabled: false
")
(def config (yaml/parse-string config-text))
(:name config)    ; => "report"
(:enabled config) ; => false

(yaml/generate-string {:name "report" :enabled false})
```

The YAML fields start at the same column inside each string. Indentation is
part of YAML syntax, so retain the intended spacing when formatting a literal.

Unlike Cheshire's default JSON parsing, YAML parsing defaults to keyword keys.
Specify the representation when you want the choice to be obvious:

```clojure
(yaml/parse-string "name: report" :keywords true)  ; keyword keys
(yaml/parse-string "name: report" :keywords false) ; string keys
```

Use strings for identifiers that happen to look numeric or Boolean:

```yaml
account_id: "00123"
enabled: false
api_url: "https://api.example.com/items"
```

The parser determines scalar types. Validate the resulting data, including
whether `:enabled` is a Boolean and `:api_url` is a string.

### Multiple YAML documents

```python
# Python with PyYAML
yaml_text = """---
name: dev
---
name: prod
"""
configs = list(yaml.safe_load_all(yaml_text))
```

```clojure
(def documents
  (vec (yaml/parse-string
         "---
name: dev
---
name: prod
"
         :load-all true)))
(mapv :name documents) ; => ["dev" "prod"]
```

The supported API is **`parse-string` with `:load-all true`**, not a
`parse-string-all` function. Use `:load-all true` for a stream containing multiple
documents; the default single-document mode can reject additional documents.
Do not split YAML on `---` with a regular expression; document structure and
scalar content belong to the YAML parser.

### Configuration is data, not a formatting-preserving document

```clojure
(def config
  (yaml/parse-string (slurp "config.yaml" :encoding "UTF-8")
                     :keywords true
                     :allow-duplicate-keys false))

(spit "generated.yaml"
      (yaml/generate-string (assoc config :enabled true))
      :encoding "UTF-8")
```

A parse/generate cycle can change comments, quoting, whitespace, flow style,
anchors, and ordering. Use it for reading data or generating configuration, not
for promising a minimal textual edit to a hand-maintained YAML file. Keep the
normal safe parsing behavior; enabling `:unsafe true` changes which tagged
values may be constructed.

---

## 15. REST API Requests

### Try a public API without credentials

[JSONPlaceholder](https://jsonplaceholder.typicode.com/guide/) provides a public
practice API. Save this as `posts.clj` and run `bb posts.clj`; it needs network
access but no token or added library:

```clojure
(require '[babashka.http-client :as http]
         '[cheshire.core :as json])

(let [response (http/get "https://jsonplaceholder.typicode.com/posts"
                         {:query-params {:userId 1}
                          :headers {"Accept" "application/json"}
                          :timeout 10000})
      posts (json/parse-string (:body response) true)]
  (doseq [post (take 3 posts)]
    (println (:id post) (:title post))))
```

The query selects one user's posts; `take` limits the printed results locally.
The authenticated examples below introduce a hypothetical application API.

Use built-in `babashka.http-client` for requests and Cheshire for JSON encoding.
The examples below use illustrative API routes; substitute your service's actual
URLs and schema. The [HTTP client API](https://github.com/babashka/http-client/blob/main/API.md)
defines request options and response maps.

### GET with query parameters, headers, and a token

```python
# Python comparison: requests is an external Python dependency.
import os
import requests

response = requests.get(
    "https://api.example.com/items",
    params={"limit": 50, "state": "open"},
    headers={"Accept": "application/json",
             "Authorization": "Bearer " + os.environ["API_TOKEN"]},
    timeout=10,
)
response.raise_for_status()
items = response.json()
```

```clojure
(require '[babashka.http-client :as http]
         '[cheshire.core :as json])

(def token
  (or (System/getenv "API_TOKEN")
      (throw (ex-info "Set API_TOKEN" {}))))

(def response
  (http/get "https://api.example.com/items"
            {:query-params {:limit 50 :state "open"}
             :headers {"Accept" "application/json"
                       "Authorization" (str "Bearer " token)}
             :timeout 10000
             :throw false}))

(def items
  (if (<= 200 (:status response) 299)
    (json/parse-string (:body response) true)
    (throw (ex-info "GET failed" {:status (:status response)}))))
```

Let `:query-params` encode query values; concatenating user input into a URL can
produce broken queries. Read tokens from the environment, and keep request maps
containing tokens out of routine logs. An empty environment string is truthy:
use `str/blank?` as in the complete example when validating a required token.

### Understand the response boundary

A normal response map includes `:status`, `:headers`, and `:body`. The default
body is a string. Header keys in responses are strings, commonly lower-cased.
Use the actual response shape when inspecting a particular header.

`:as :string`, `:as :stream`, and `:as :bytes` concern body representation.
**`:as :json` is not this client's JSON decoding API.** Decode JSON explicitly.
For streamed bodies, close the stream after consuming it; an `Accept` header
requests a representation but does not parse it.

An HTTP error and a transport failure are different:

| Situation | What your code receives |
|---|---|
| HTTP 200 | A response, then parse its body |
| HTTP 404/429/500 with `:throw false` | A response with that status |
| Exceptional HTTP status with normal throwing enabled | An exception |
| DNS, connection, TLS, or request timeout failure | An exception even with `:throw false` |
| HTTP 200 containing invalid JSON | JSON parsing failure after the request |

Validate your API's success contract. A successful HTTP response does not imply
that its body has the fields or types your script expects.

### POST a JSON body

```python
created = requests.post(
    "https://api.example.com/items",
    json={"name": "Nightly report", "enabled": True},
    headers={"Authorization": "Bearer " + os.environ["API_TOKEN"]},
    timeout=10,
)
created.raise_for_status()
```

```clojure
(def created
  (http/post "https://api.example.com/items"
             {:headers {"Content-Type" "application/json"
                        "Accept" "application/json"
                        "Authorization" (str "Bearer " token)}
              :body (json/generate-string {:name "Nightly report"
                                           :enabled true})
              :timeout 10000
              :throw false}))
```

Serialize the body yourself. `:form-params` sends form data, not JSON. Setting
`Content-Type` alone does not serialize a Clojure map.

### PATCH, DELETE, and empty responses

```clojure
(def patched
  (http/patch "https://api.example.com/items/42"
              {:headers {"Content-Type" "application/json"
                         "Authorization" (str "Bearer " token)}
               :body (json/generate-string {:enabled false})
               :timeout 10000
               :throw false}))

(def deleted
  (http/delete "https://api.example.com/items/42"
               {:headers {"Authorization" (str "Bearer " token)}
                :timeout 10000
                :throw false}))
```

PATCH document formats vary by service: an ordinary partial JSON object is only
correct for APIs that define that contract. DELETE and PATCH may return 204,
which has no body. Do not blindly parse every successful response:

```clojure
(require '[clojure.string :as str])

(defn decode-json-response [{:keys [status body]}]
  (when-not (<= 200 status 299)
    (throw (ex-info "HTTP request failed" {:status status})))
  (when-not (or (= 204 status) (str/blank? body))
    (json/parse-string body true)))
```

This helper expects a string body. If a particular operation requires a JSON
body, reject a missing body instead of treating `nil` as valid application data.

### Request and connection timeouts

`:timeout` is a request timeout in **milliseconds**. A separate client can set a
connection timeout:

```clojure
(def client
  (http/client {:connect-timeout 3000 :follow-redirects :never}))

;; Pass this client to a request along with its request timeout.
;; (http/get url {:client client :timeout 10000 :throw false})
```

These timeouts have different meanings and are not exact translations of every
Python client's timeout behavior. Redirect policy is explicit here; if your API
redirects, review the destination before forwarding authentication.

---

## 16. Pagination and Bounded Retries

Both features need an API-specific contract. A retry budget bounds repeated
requests; a page limit bounds successful but endless pagination.

### Retry selected GET failures

This example retries only a small set of transient HTTP statuses and transport
exceptions for **GET**. It does not automatically retry JSON parsing errors or
programming errors. There are at most three attempts, including the first.

```clojure
(require '[babashka.http-client :as http])

(def retryable-statuses #{429 502 503 504})

(defn attempt-get [url opts]
  (try
    {:response (http/get url (assoc opts :throw false))}
    (catch java.io.IOException e
      {:transport-error e})))

(defn get-with-retry [url opts]
  (loop [attempt 1]
    (let [{:keys [response transport-error]} (attempt-get url opts)
          retry? (or transport-error
                     (contains? retryable-statuses (:status response)))]
      (if (and retry? (< attempt 3))
        (do
          (Thread/sleep (+ (* 250 attempt) (rand-int 100)))
          (recur (inc attempt)))
        (if transport-error
          (throw transport-error)
          response)))))
```

The `try` returns data, and `recur` happens outside it. Clojure does not allow
`recur` to cross a `try` boundary. Interrupted execution propagates instead of
being treated as an ordinary retryable failure.

Follow a request that receives 503, then 200:

1. Attempt 1 produces a response whose status belongs to `retryable-statuses`.
2. Since the budget allows another attempt, the loop waits briefly and starts
   attempt 2 with the same URL and options.
3. Attempt 2 produces 200, which is not retryable, so the helper returns that
   response. The caller still checks success and parses its body.

A sequence of three 503 responses instead returns the final 503 response;
a third transport exception is thrown. “Three attempts” includes the original
call, so it means at most two retries.

This short policy uses bounded delay and jitter. A service may require respecting
`Retry-After`, which can be seconds or an HTTP date. Add a validated, capped wait
and an overall deadline when implementing that policy; do not sleep indefinitely
because a remote header says to. Do not generalize this helper to POST or PATCH
without an explicit idempotency design supported by the server.

### Numbered pages with a documented stopping rule

Assume a hypothetical endpoint accepts `page` and `per_page`, returns a JSON
array, and documents that a short page ends the list:

```clojure
(require '[cheshire.core :as json])

(defn fetch-all-items [url opts]
  (let [page-size 50
        max-pages 20]
    (loop [page 1 all-items []]
      (let [request-opts
            (update opts :query-params merge {:page page :per_page page-size})
            response (get-with-retry url request-opts)]
        (when-not (<= 200 (:status response) 299)
          (throw (ex-info "Page request failed"
                          {:page page :status (:status response)})))
        ;; parse-string-strict eagerly realizes a top-level JSON array.
        (let [batch (json/parse-string-strict (:body response) true)]
          (when-not (vector? batch)
            (throw (ex-info "Expected an array" {:page page})))
          (let [result (into all-items batch)]
            (cond
              (< (count batch) page-size) result
              (>= page max-pages)
              (throw (ex-info "Pagination limit reached" {:max-pages max-pages}))
              :else (recur (inc page) result))))))))
```

For example, if page 1 returns 50 rows and page 2 returns 12, the first page
is full, so the loop requests the next page. It appends the 12 new rows to the
previous 50 and returns 62 rows because the second page is short. In
`(update opts :query-params merge ...)`, `update` passes the existing query map
to `merge`, preserving unrelated query parameters while adding the page values.

Reaching the cap raises an error rather than silently claiming that a partial
report is complete. Set a per-request timeout in `opts`. For large exports,
process each batch while fetching instead of accumulating all rows.

An API may instead return a cursor, `next` link, or `Link` header. Follow that
API's documented rule; a short page is not a universal signal. If following URLs
supplied by a server, restrict destinations before forwarding credentials.

---

## 17. Command-Line Interfaces

`*command-line-args*` holds raw script arguments. Built-in `babashka.cli` parses
options and coerces values; see the [CLI reference](https://github.com/babashka/cli).

```python
import argparse

parser = argparse.ArgumentParser()
parser.add_argument("--limit", type=int, default=20)
parser.add_argument("--output", default="report.json")
parser.add_argument("--verbose", action="store_true")
args = parser.parse_args()
```

```clojure
(require '[babashka.cli :as cli])

(def spec
  {:limit {:coerce :long :default 20 :validate pos?
           :desc "Maximum number of rows"}
   :output {:coerce :string :default "report.json"
            :desc "Output filename"}
   :verbose {:coerce :boolean :desc "Show progress"}})

(def opts (cli/parse-opts *command-line-args* {:spec spec}))
(prn opts)
```

```bash
bb options.clj --limit 50 --output results.json --verbose
```

Coercion turns `"50"` into a number; validation rejects inappropriate numbers.
Use explicit coercion for values that resemble numbers but are identifiers.
`parse-opts` supplies low-level parsing; you decide the help and error behavior.
For a predictable small script, handle `--help` before calling it:

```clojure
(if (some #{"--help" "-h"} *command-line-args*)
  (do
    (println "Usage: bb options.clj [--limit N] [--output FILE] [--verbose]")
    (println (cli/format-opts {:spec spec})))
  (let [opts (cli/parse-opts *command-line-args* {:spec spec})]
    (prn opts)))
```

Do not include the earlier top-level `def opts` in this help-aware variant,
which parses only after checking for help. Subcommands can use `cli/dispatch`;
consult the API bundled with your runtime because newer dispatch/help features
have expanded across releases.

### What `:coerce` means

Command-line arguments arrive as text. **Coercion converts that text into the
type your program expects.** The colon marks a Clojure keyword: `:coerce` is
a configuration key understood by `babashka.cli`, and `:long`, `:boolean`,
and `:string` name conversion choices. They are values, not function calls.

This example supplies an argument vector directly so you can try it at the REPL:

```clojure
(require '[babashka.cli :as cli])

(cli/parse-opts
  ["--port" "8080" "--verbose"]
  {:spec {:port {:coerce :long :validate pos?}
          :verbose {:coerce :boolean}}})
;; => {:port 8080 :verbose true}
```

| Setting | Meaning |
|---|---|
| `:coerce :long` | Convert a numeric argument such as `"8080"` to an integer |
| `:coerce :boolean` | Interpret a boolean flag such as `--verbose` as `true` |
| `:coerce :string` | Keep text as text, including identifiers such as `"00123"` |
| `:validate pos?` | Check that the converted value is positive |

Conversion and validation are separate steps: `"-5"` can become the integer
`-5`, but it fails the positive-value check. Port validation may also need an
upper bound of 65535.

The per-option `:spec` above can also be expressed with a top-level coercion
map when you only need conversion:

```clojure
(cli/parse-opts
  ["--port" "8080" "--verbose"]
  {:coerce {:port :long :verbose :boolean}})
;; => {:port 8080 :verbose true}
```

Coercion happens at this parsing boundary. It does not change how ordinary map
operations work: `(assoc {} :port "8080")` still stores a string.

---

## 18. Processes and Shell Automation

`babashka.process` invokes external programs. Those programs still need to exist
on the target machine. See the [process documentation](https://github.com/babashka/process).

### Capture output and check failure

```python
import subprocess

result = subprocess.run(
    ["git", "status", "--short"],
    check=True, capture_output=True, text=True,
)
print(result.stdout)
```

```clojure
(require '[babashka.process :as process])

(def result
  (process/shell {:out :string :err :string}
                 "git" "status" "--short"))
(print (:out result))
```

`shell` waits and checks the exit code. Despite its name, it starts a program
without launching Bash, zsh, or `cmd.exe`; wildcard expansion, `|`, `$VAR`, and
redirection are not shell syntax here.

Keep arguments separate, especially when values contain spaces:

```clojure
(def filename "quarterly report.txt")
;; filename stays one argument; no quoting is needed inside its string value.
(process/shell "git" "diff" "--" filename)
```

The `--` option is interpreted by `git`, not Babashka. It separates options from
filenames for this particular command.

### Inspect expected nonzero exits

```clojure
(let [{:keys [exit out err]}
      (process/shell {:out :string :err :string :continue true}
                     "git" "diff" "--quiet")]
  (case exit
    0 (println "No changes")
    1 (println "Changes exist")
    (throw (ex-info "git diff failed" {:exit exit}))))
```

`:continue true` allows nonzero exit codes. A missing executable or process
startup failure can still throw. Keep diagnostic output separate from structured
stdout if a downstream tool is parsing it.

### Directory, environment, and lower-level control

```clojure
(process/shell {:dir "."
                :extra-env {"REPORT_MODE" "summary"}}
               "bb" "worker.clj")

;; process returns a running process wrapper; deref waits for completion.
(def running (process/process {:out :string :err :string}
                              "bb" "--version"))
(def completed (process/check @running))
(println (:out completed))
```

Use `:extra-env` to add environment entries. If you explicitly invoke
`"bash" "-c" ...`, shell parsing becomes your responsibility and Bash becomes
an additional platform requirement. Prefer filesystem and string functions when
a command would only implement a simple data transformation.

---

## 19. Errors and Exit Codes

### Exceptions can carry structured data

```python
try:
    port = int(text)
except ValueError:
    raise ValueError("Port must be an integer")
```

```clojure
(defn parse-port [text]
  (let [port (parse-long text)]
    (when-not (and port (<= 1 port 65535))
      (throw (ex-info "Port must be between 1 and 65535"
                      {:kind :invalid-port})))
    port))

(try
  (parse-port "oops")
  (catch clojure.lang.ExceptionInfo e
    (println (ex-message e))
    (prn (ex-data e))))
```

`ex-info` adds a data map to an exception; `ex-data` retrieves it. Keep sensitive
values out of error maps you intend to print. Catch exceptions at a boundary
where your script can recover or report them usefully.

### Main function boundary

```clojure
(defn run! []
  (println "Work goes here"))

(try
  (run!)
  (catch Exception e
    (binding [*out* *err*]
      (println "Error:" (ex-message e)))
    (System/exit 1)))
```

Use stdout for data, stderr for diagnostics, and a nonzero exit code for failure.
When `parse-port` rejects `"oops"`, execution leaves that function at `throw`.
The matching `catch` receives the exception as `e`. `ex-message` reads the
human-readable explanation, while `ex-data` retrieves the map containing
`:kind`. A caller can use that structured field to choose a response without
parsing the message string.

Let reusable functions throw rather than calling `System/exit` from deep inside
the application; that keeps them usable at the REPL and in tests. Use `finally`
for cleanup when `with-open` does not cover the resource.

---

## 20. Tasks and Tests

### A task runner without another tool

A `bb.edn` file can define named tasks, comparable to small Makefile targets or
Python automation entry points. These task bodies use Babashka's task context:

```clojure
{:paths ["src" "test"]
 :tasks
 {hello {:doc "Print a greeting"
         :task (println "Hello from a task")}
  test {:doc "Run unit tests"
        :task (shell "bb" "test_runner.clj")}
  report {:doc "Generate an API report"
          :task (apply shell "bb" "report.clj" *command-line-args*)}
  check {:doc "Run checks before reporting"
         :depends [test]
         :task (println "Checks passed")}}}
```

```bash
bb tasks
bb hello
bb test
bb report --config config.yaml --output report.json
bb check
```

The task `shell` helper comes from `babashka.tasks`; in ordinary scripts use
`babashka.process/shell` explicitly. The names `hello`, `test`, and `report` are
symbols in EDN. Task dependencies express an execution graph; choose parallel
execution only for tasks whose effects are independent. See the
[official task runner documentation](https://book.babashka.org/#tasks).

For `bb check`, read the configuration as an execution order: locate `check`,
run the task named in `:depends [test]`, and only then evaluate the `check`
body. The `test` task starts `bb test_runner.clj`; a failing child exit stops
the task chain. `:doc` supplies the description shown by `bb tasks`, while
`:task` supplies the expression to run. Task configuration stores these
expressions until the task runner invokes them.

### Unit tests with built-in `clojure.test`

For the `app.transform` namespace from chapter 11, create
`test/app/transform_test.clj`:

```clojure
(ns app.transform-test
  (:require [clojure.test :refer [deftest is testing]]
            [app.transform :as transform]))

(deftest active-names-test
  (testing "explicit false stays inactive"
    (is (= ["Maya"]
           (transform/active-names [{:name "Maya" :active true}
                                    {:name "Leo" :active false}]))))
  (testing "empty input"
    (is (= [] (transform/active-names [])))))
```

Create `test_runner.clj`:

```clojure
(require '[clojure.test :as test]
         '[app.transform-test])

(let [{:keys [fail error]} (test/run-tests 'app.transform-test)]
  (when (pos? (+ fail error))
    (System/exit 1)))
```

```bash
bb test_runner.clj
```

With `:paths ["src" "test"]` in `bb.edn`, no external test framework is needed.
Explicitly require the test namespaces; merely putting files under `test/` does
not automatically discover or run them. The exit-code check matters in CI.

Read `(is (= expected actual))` as an assertion that two values are equal.
`deftest` gives a test a name; `testing` adds a description to failure messages.
Defining a test does not run it. `run-tests` executes the loaded tests and
returns a summary map. The runner takes its `:fail` and `:error` counts and
exits with status 1 if either is nonzero. A shell or CI job can then detect
failure without interpreting the printed test report.

### Isolate network behavior in tests

Pass a request function into application logic rather than contacting a live
service in every test:

```clojure
(defn load-count [get-json url]
  (count (get-json url)))

;; A fake boundary is enough to test the counting logic.
(assert (= 2 (load-count (fn [_url] [{:id 1} {:id 2}]) "unused")))
```

Separately test request construction against a local fixture server when query
encoding, authentication headers, timeouts, or status handling are the behavior
under test. Keep the full workflow testable without a real token.

---

## 21. Optional Clojure Dependencies

Everything before this chapter works with bundled libraries. Add an external
library when it solves a concrete need and is compatible with Babashka.

### Pin a compatible source library

The [official Medley README](https://github.com/weavejester/medley) documents
`dev.weavejester/medley` version `1.10.0`. In a separate project, use:

```clojure
;; bb.edn
{:paths ["src"]
 :deps {dev.weavejester/medley {:mvn/version "1.10.0"}}}
```

```clojure
;; src/demo.clj
(ns demo
  (:require [medley.core :as medley]))

(defn -main [& _args]
  (prn (medley/index-by :id [{:id 1 :name "Maya"}
                             {:id 2 :name "Leo"}])))
```

```bash
bb -m demo
```

The dependency coordinate and required namespace differ, much like a Python
distribution name can differ from its import name. Versions are pinned so that a
future upstream release does not silently change the script.

The configuration and script play different roles:

1. The symbol `dev.weavejester/medley` identifies an artifact to resolve.
2. `:mvn/version` selects the exact artifact version to download or reuse.
3. `:paths ["src"]` tells Babashka where to find your own `demo` namespace.
4. `require` makes `medley.core` available as `medley`, and `bb -m demo`
   invokes `demo/-main`.

Inside `index-by`, `:id` is a lookup function applied to each record.
The returned value becomes the key, and the original record becomes the value.
This creates a map such as `{1 {:id 1 :name "Maya"}}`, which supports direct ID
lookups instead of repeatedly scanning a vector.

### Resolution requirements changed across versions

Starting with **Babashka 1.13.221**, dependency resolution works without a JVM by
default. Older releases, including 1.12.208, use the older
Java-based dependency-resolution path. Basic scripts using built-in libraries
still do not require Java. The boundary is documented in the
[official changelog](https://github.com/babashka/babashka/blob/master/CHANGELOG.md#113221-2026-09-14).

On current releases, `:deps-resolver :jvm` in `bb.edn`, or
`BABASHKA_DEPS_RESOLVER=jvm`, selects Java-based resolution explicitly. Initial
downloads need access to the configured artifact repositories; a compatible
library being cached on one machine does not make a fresh machine offline-ready.

### Compatibility is a separate question

A dependency in a JAR can contain Clojure source. Babashka can interpret
compatible source libraries. Downloading a JAR does **not** let the native
runtime dynamically load arbitrary Java bytecode or classes. A library can fail
because it needs unsupported classes, compilation behavior, or runtime features,
even if dependency resolution succeeded.

Check the project's Babashka support, its dependencies, and the
[known compatible projects](https://github.com/babashka/babashka/blob/master/doc/projects.md).
Test the exact pinned version in your deployment environment. The Medley example
here is an optional dependency example, not a prerequisite for the main guide.

---

## 22. Optional Pods and SQLite

A pod is a separate executable that exposes functions through the pod protocol.
It adds capabilities through a process boundary rather than by dynamically
loading a Java library. Built-in `babashka.pods` loads pods, but individual pod
binaries are optional downloads. See the [official pods documentation](https://github.com/babashka/pods).

### SQLite through a pinned pod

Python includes `sqlite3`; Babashka's SQLite example here uses an extra pod.
The [SQLite pod README](https://github.com/babashka/pod-babashka-go-sqlite3)
documents version `0.3.9` and its `execute!` / `query` functions:

```python
import sqlite3

with sqlite3.connect("reports.db") as db:
    db.execute("CREATE TABLE IF NOT EXISTS reports (name TEXT, total INTEGER)")
    db.execute("INSERT INTO reports (name, total) VALUES (?, ?)", ("daily", 12))
    rows = db.execute("SELECT name, total FROM reports WHERE total > ?", (5,)).fetchall()
```

```clojure
(require '[babashka.pods :as pods])

(pods/load-pod 'org.babashka/go-sqlite3 "0.3.9")
(require '[pod.babashka.go-sqlite3 :as sqlite])

(def db "reports.db")
(sqlite/execute! db
                 ["CREATE TABLE IF NOT EXISTS reports (name TEXT, total INTEGER)"])
(sqlite/execute! db
                 ["INSERT INTO reports (name, total) VALUES (?, ?)" "daily" 12])
(sqlite/query db
              ["SELECT name, total FROM reports WHERE total > ?" 5])
; => [{:name "daily" :total 12}]
```

These are separate calls, not a demonstration of a shared transaction. Use bound
SQL parameters for values; do not concatenate user-supplied values into SQL.
Repeated execution inserts another row. Use a temporary database when exploring.

The pod example has a setup step followed by ordinary-looking function calls:

1. `load-pod` obtains and starts the pod executable.
2. `require` exposes its functions under the local alias `sqlite`.
3. `execute!` creates the table, then inserts a row.
4. `query` returns rows as Clojure maps, so `(:total (first rows))` can read
   a result when the returned collection is bound to `rows`.

In `["... WHERE total > ?" 5]`, the first element is SQL text and the next
element supplies the value for `?`. The database receives a bound parameter,
rather than a new SQL command assembled by inserting text into the query.

### Declare a pod in project configuration

Alternatively, let `bb.edn` arrange loading:

```clojure
{:pods {org.babashka/go-sqlite3 {:version "0.3.9"}}}
```

Then a script can directly require `pod.babashka.go-sqlite3`. Do not also call
`load-pod` unless you intentionally choose the explicit loading approach.

### Platform availability and local binaries

A pod release needs a binary matching the target OS and CPU. Check its release
assets and registry entry before treating it as portable; a Babashka binary being
available for a platform does not imply that every pod supports it. Downloads,
executable permissions, native library requirements, and process-launch policies
can also affect deployment.

If you already have a suitable pod executable, load its path:

```clojure
(require '[babashka.pods :as pods])
(pods/load-pod "/absolute/path/to/pod-babashka-go-sqlite3")
(require '[pod.babashka.go-sqlite3 :as sqlite])
```

A local executable is a pod only if it implements the pod protocol. A normal
`sqlite3` command-line executable does not become a pod when passed to
`load-pod`. A project can also configure a local pod with `:path` as described
in the pods documentation. Pin and provision that binary separately.

---

## 23. Complete Configuration-to-API Report

This standalone example combines YAML configuration, CLI options, an environment
token, an HTTP request, JSON validation, transformations, directory creation,
and JSON output. It needs only `bb` and the built-in namespaces.

The example API contract is deliberately small: `GET api_url` accepts `limit`
and returns a JSON array such as:

```json
[
  {"id": 1, "name": "Maya", "active": true},
  {"id": 2, "name": "Leo", "active": false}
]
```

The report describes **one response**, bounded by `limit`. It does not pretend to
fetch an entire paginated collection. Adapt chapter 16 when the real API
requires pagination.

### Configuration

Create `config.yaml`:

```yaml
api_url: "https://api.example.com/items"
limit: 50
timeout_ms: 10000
active_only: true
```

`API_TOKEN` is read from the environment rather than stored in configuration.
Set it through your shell or secret manager before running the script.

### Complete `report.clj`

```clojure
#!/usr/bin/env bb
(ns report
  (:require [babashka.cli :as cli]
            [babashka.fs :as fs]
            [babashka.http-client :as http]
            [cheshire.core :as json]
            [clj-yaml.core :as yaml]
            [clojure.string :as str]))

(def cli-spec
  {:config {:coerce :string :default "config.yaml"
            :desc "YAML configuration path"}
   :output {:coerce :string :default "build/report.json"
            :desc "JSON report path"}})

(defn fail! [message data]
  (throw (ex-info message data)))

(defn read-config [path]
  (let [config (yaml/parse-string (slurp path :encoding "UTF-8")
                                 :keywords true
                                 :allow-duplicate-keys false)]
    (when-not (map? config)
      (fail! "Configuration must be a YAML mapping" {}))
    (let [{:keys [api_url limit timeout_ms active_only]
           :or {limit 50 timeout_ms 10000 active_only true}} config]
      ;; HTTPS is the expected deployment protocol. HTTP is accepted for a
      ;; local fixture server; choose destinations under your control.
      (when-not (and (string? api_url)
                     (re-matches #"https?://.+" api_url))
        (fail! "api_url must be an HTTP or HTTPS URL" {}))
      (when-not (and (integer? limit) (<= 1 limit 1000))
        (fail! "limit must be an integer between 1 and 1000" {}))
      (when-not (and (integer? timeout_ms) (<= 1 timeout_ms 120000))
        (fail! "timeout_ms must be an integer between 1 and 120000" {}))
      (when-not (instance? Boolean active_only)
        (fail! "active_only must be true or false" {}))
      {:api-url api_url :limit limit :timeout-ms timeout_ms
       :active-only? active_only})))

(defn require-token []
  (let [token (System/getenv "API_TOKEN")]
    (when (str/blank? token)
      (fail! "Set a nonempty API_TOKEN environment variable" {}))
    token))

(defn fetch-items [{:keys [api-url limit timeout-ms]} token]
  (let [client (http/client {:connect-timeout 3000
                             :follow-redirects :never})
        response (http/get api-url
                           {:client client
                            :query-params {:limit limit}
                            :headers {"Accept" "application/json"
                                      "Authorization" (str "Bearer " token)}
                            :timeout timeout-ms
                            :throw false})
        {:keys [status body]} response]
    (when-not (<= 200 status 299)
      ;; Report the status, not the token or the full response body.
      (fail! "API returned an unsuccessful status" {:status status}))
    (when (or (= status 204) (str/blank? body))
      (fail! "API must return a JSON array body" {}))
    (let [rows (try
                 (json/parse-string-strict body true)
                 (catch Exception _
                   (fail! "API returned invalid JSON" {})))]
      (when-not (vector? rows)
        (fail! "API response must be a JSON array" {}))
      (doseq [[index row] (map-indexed vector rows)]
        (when-not (and (map? row)
                       (string? (:name row))
                       (instance? Boolean (:active row)))
          (fail! "Each row needs a string name and Boolean active"
                 {:row (inc index)})))
      rows)))

(defn summarize [rows active-only?]
  (let [selected (if active-only? (filter :active rows) rows)]
    {:received (count rows)
     :selected (count selected)
     :active-only active-only?
     :names (vec (sort (map :name selected)))}))

(defn write-report! [path report]
  (let [target (fs/path path)]
    (when-let [parent (fs/parent target)]
      (fs/create-dirs parent))
    ;; This intentionally replaces the requested output file.
    (spit (str target)
          (str (json/generate-string report {:pretty true}) "\n")
          :encoding "UTF-8")))

(defn run! [{:keys [config output]}]
  (let [settings (read-config config)
        rows (fetch-items settings (require-token))
        report (summarize rows (:active-only? settings))]
    (write-report! output report)
    (binding [*out* *err*]
      (println "Wrote" output "with" (:selected report) "selected rows"))))

(defn -main [& args]
  (if (some #{"--help" "-h"} args)
    (do
      (println "Usage: bb report.clj [--config FILE] [--output FILE]")
      (println (cli/format-opts {:spec cli-spec})))
    (try
      (run! (cli/parse-opts args {:spec cli-spec}))
      (catch Exception e
        (binding [*out* *err*]
          ;; Known application errors expose only the small data maps above.
          ;; Transport exceptions get a fixed message to avoid logging URLs.
          (if (instance? clojure.lang.ExceptionInfo e)
            (println "Error:" (ex-message e))
            (println "Error: request or file operation failed")))
        (System/exit 1)))))

(apply -main *command-line-args*)
```

### Run and inspect

```bash
bb report.clj --help
bb report.clj --config config.yaml --output build/report.json
```

For the two-row sample response, the output is equivalent to:

```json
{
  "received": 2,
  "selected": 1,
  "active-only": true,
  "names": ["Maya"]
}
```

Follow the sample through the named functions:

1. `read-config` parses the YAML mapping, validates it, and changes external
   names such as `timeout_ms` into internal keys such as `:timeout-ms`.
2. `require-token` obtains the credential; `fetch-items` checks the HTTP
   status before parsing and validating the response.
3. `summarize` receives two rows. With `active_only: true`, `filter` keeps
   Maya's row and excludes Leo's, giving `:received 2` and `:selected 1`.
4. The selected names are sorted and collected into a vector.
5. `write-report!` creates the parent directory and writes JSON. The progress
   message goes to stderr so it does not become part of the report.

The bottom `(apply -main *command-line-args*)` supplies each CLI argument to
the entry function. Without that call, invoking this file directly would define
the functions without starting the report.

Set `active_only: false` to include both names. That explicit `false` survives
configuration loading and defaults. Invalid configuration, a missing token,
HTTP failure, invalid JSON, an incorrect row shape, or a failed file write
produces a nonzero exit code.

The equivalent Python workflow would combine `argparse`, environment lookup,
PyYAML, `requests`, comprehensions, `pathlib`, and `json`. Here their roles remain
visible, but the implementation uses the libraries already shipped in `bb`.

For a real integration, choose the service's authentication scheme, schema,
response size policy, and pagination contract. The `limit` query parameter is a
request to this example server, not a client-enforced maximum response size.
The file write is an ordinary replacement, not an atomic publish operation.

---

## 24. REPL Workflow and Migration Checklist

### Explore values before assembling a script

```clojure
(require '[clojure.repl :refer [doc apropos]])
(doc get-in)
(apropos "parse")

;; Inspect data using a small fixture before making a live request.
(require '[cheshire.core :as json])
(def fixture
  (json/parse-string
    "[
      {\"name\": \"Maya\", \"active\": true}
    ]"
    true))
(mapv :name fixture) ; => ["Maya"]
```

A useful development loop is: evaluate a small expression, inspect the result,
turn it into a function, add a boundary test when needed, and then connect the
function to files or HTTP. `prn` shows Clojure data representation; `println`
is for human-readable output. `clojure.pprint/pprint` helps inspect nested data.

### Frequent Python-to-Babashka mistakes

| Symptom | Check |
|---|---|
| Empty input takes the true branch | Empty collections are truthy; use `seq` |
| An explicitly disabled setting becomes enabled | `or` discards `false`; use `get` with a default |
| JSON field lookup returns `nil` | Check string keys versus keyword keys |
| Multiple YAML documents fail to parse | Use `:load-all true` |
| A file is already closed during iteration | Realize lazy I/O within `with-open` |
| A `map` seems to do nothing | Lazy work is not realized; use `doseq` for effects |
| Appending reverses order | `conj` on a list adds at the front |
| Membership test gives surprising results | `contains?` on a vector checks indexes |
| HTTP JSON decoding fails | Inspect status and body; do not use `:as :json` |
| Process wildcard or pipe is literal | `process/shell` does not invoke a shell |
| A library resolves but fails to load | Resolution does not establish runtime compatibility |
| A task succeeds despite failed tests | Propagate the test failure exit code |
| Calling a function runs code twice | Separate direct-script and `-m` entry-point conventions |

### A small migration sequence

1. Write down the script's inputs, outputs, exit codes, and external commands.
2. Model records as maps and choose a consistent external key convention.
3. Translate pure transformations first using vectors, maps, and functions.
4. Add explicit JSON/YAML parsing and validate boundary data.
5. Add file or HTTP effects with resource lifetimes and request timeouts.
6. Preserve absent-versus-false distinctions in configuration and API data.
7. Run a local fixture through the complete entry point and inspect the output.
8. Add a task or external dependency only when the script needs it.

---

## 25. Official References

These sources document Babashka and the APIs used in this guide. The installed
runtime's `(doc namespace/function)` is useful when upstream documentation has
newer features than your binary.

- [Babashka book](https://book.babashka.org/): execution, projects, tasks, bundled namespaces, pods, and compatibility.
- [Babashka installation](https://github.com/babashka/babashka#installation): platform-specific installation choices.
- [Babashka changelog](https://github.com/babashka/babashka/blob/master/CHANGELOG.md): runtime and resolver version changes.
- [Clojure syntax tutorial](https://clojure.org/guides/learn/syntax): literals, calls, symbols, keywords, and quoting.
- [Clojure flow-control tutorial](https://clojure.org/guides/learn/flow): expressions, truth, iteration, and exceptions.
- [Clojure collections tutorial](https://clojure.org/guides/learn/collections): collection semantics.
- [Clojure sequences reference](https://clojure.org/reference/sequences): sequence abstractions and lazy operations.
- [Cheshire](https://github.com/dakrone/cheshire): JSON parsing and generation.
- [clj-yaml](https://github.com/clj-commons/clj-yaml): YAML parsing options and generation.
- [babashka.http-client API](https://github.com/babashka/http-client/blob/main/API.md): HTTP request options and body representations.
- [babashka.fs](https://github.com/babashka/fs): filesystem paths and operations.
- [babashka.cli](https://github.com/babashka/cli): CLI parsing, coercion, validation, and dispatch.
- [babashka.process](https://github.com/babashka/process): child processes, capture, and exit-code checking.
- [clojure.test API](https://clojure.github.io/clojure/clojure.test-api.html): test assertions and runners.
- [Medley](https://github.com/weavejester/medley): optional pure Clojure utility library.
- [Babashka pods](https://github.com/babashka/pods): process-based extensions and local pod loading.
- [SQLite pod](https://github.com/babashka/pod-babashka-go-sqlite3): optional SQL operations and supported release artifacts.
