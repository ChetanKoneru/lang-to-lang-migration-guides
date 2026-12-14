# From Bash to Babashka: A Comprehensive Guide

For paired Python examples, see [Python to Babashka](py-to-babashka.md).

## Table of Contents

1. [Mental Model Shift](#1-mental-model-shift)
2. [The Environment](#2-the-environment)
3. [Reading Clojure Syntax](#3-reading-clojure-syntax)
4. [Values, Bindings, and Collections](#4-values-bindings-and-collections)
5. [Arguments, Environment, and Strings](#5-arguments-environment-and-strings)
6. [Functions and Control Flow](#6-functions-and-control-flow)
7. [Errors, Standard Error, and Exit Status](#7-errors-standard-error-and-exit-status)
8. [Files, Paths, and Globs](#8-files-paths-and-globs)
9. [Text Processing Without External Tools](#9-text-processing-without-external-tools)
10. [Pipelines, Laziness, and Streaming](#10-pipelines-laziness-and-streaming)
11. [JSON Instead of jq](#11-json-instead-of-jq)
12. [HTTP Instead of curl](#12-http-instead-of-curl)
13. [YAML Instead of yq](#13-yaml-instead-of-yq)
14. [A Complete API and Configuration Report](#14-a-complete-api-and-configuration-report)
15. [Command Line Interfaces](#15-command-line-interfaces)
16. [Tasks and Project Organization](#16-tasks-and-project-organization)
17. [Testing and Debugging](#17-testing-and-debugging)
18. [Optional External Commands](#18-optional-external-commands)
19. [Optional Clojure Dependencies](#19-optional-clojure-dependencies)
20. [Optional Pods](#20-optional-pods)
21. [Migration Checklist and Reference](#21-migration-checklist-and-reference)

---

## 1. Mental Model Shift

Bash connects programs. Babashka lets you write the data processing between
those programs in Clojure, with fast startup and many useful libraries inside
one executable, `bb`.

The main path through this guide requires **only Babashka**. HTTP, JSON, YAML,
filesystem operations, argument parsing, and tests use its bundled libraries.
Bash examples show the starting point; examples using `curl`, `jq`, or `yq`
illustrate familiar commands and are not prerequisites for the Babashka version.
Optional external programs, dependencies, and pods have their own chapters.

### Text streams become structured values

Suppose a Bash function computes a number:

```bash
count_services() {
  printf '%s\n' 3
}
count=$(count_services)
printf 'Services: %s\n' "$count"
```

Its result travels through standard output. Command substitution captures text
and removes trailing newlines. A status code separately indicates success.

```clojure
(defn count-services []
  3)

(let [n (count-services)]
  (println "Services:" n))
```

Here the function returns a number directly. `println` is a separate output
operation. You can return a vector, map, boolean, or number without serializing
it to text and reparsing it in the next function.

| Bash habit | Babashka approach |
|---|---|
| Run a command to get output | Call a function to get a value |
| Pipe bytes to another process | Pass collections to another function |
| Quote variables to prevent splitting | Values keep their boundaries automatically |
| Parse structured data repeatedly | Parse once, transform values, serialize once |
| Use global mutable variables | Pass arguments and bind local immutable values |
| Test `$?` or use `set -e` | Handle exceptions and inspect explicit status values |
| Launch `grep`, `sed`, `awk` for each stage | Compose string and collection functions |

### Two kinds of pipelines

```bash
# Example only: requires jq and an existing services.json.
jq -r '.services[] | select(.enabled) | .name' services.json
```

```clojure
(require '[cheshire.core :as json])

(let [document (json/parse-string (slurp "services.json"))]
  (->> (get document "services")
       (filter #(true? (get % "enabled")))
       (map #(get % "name"))
       (run! println)))
```

`->>` threads a value through function calls. This pipeline stays in one
process and retains maps and booleans until the final printing step. It is not
an operating system pipe and does not start programs concurrently.

### Babashka is not a complete JVM

Babashka interprets a substantial subset of Clojure and includes selected Java
classes. A normal script needs neither a JVM installation nor Clojure CLI.
For CPU-heavy applications or libraries needing arbitrary Java classes, full
Clojure on the JVM may be the better runtime. See the official
[Babashka introduction and differences](https://book.babashka.org/#differences-with-clojure).

---

## 2. The Environment

### Install and verify

Install the release for your operating system from the official
[Babashka installation instructions](https://github.com/babashka/babashka#installation).
For example, with Homebrew already installed:

```bash
brew install borkdude/brew/babashka
bb --version
bb -e '(println "Hello from bb")'
```

Code-block syntax and complete report workflows were verified using
**Babashka v1.13.231**. Earlier checks used 1.12.208. These are verification
versions, not minimum requirements.
Bundled library versions follow your Babashka release.

### One-liners, scripts, and the REPL

```bash
# Evaluate Clojure code.
bb -e '(+ 10 20)'

# Start an interactive read-evaluate-print loop.
bb

# Run a script, passing two arguments.
bb hello.bb Ada 'Grace Hopper'
```

Save this as `hello.bb`:

```clojure
#!/usr/bin/env bb

(doseq [name *command-line-args*]
  (println "Hello," name))
```

On Unix-like systems, make it executable once:

```bash
chmod +x hello.bb
./hello.bb Ada
```

On Windows, `bb hello.bb Ada` avoids relying on Unix shebang handling. Bash
single-quote examples in this guide assume Bash or a compatible Unix shell;
PowerShell and `cmd.exe` have different quoting rules.

### A returned value is not always printed

`bb -e '(+ 1 2)'` displays its result. A script should explicitly print its
public output:

```clojure
(+ 1 2)           ; Computes 3; don't rely on this as script output.
(println (+ 1 2)) ; Writes 3 and a newline.
```

Use `println` for human-readable text, `prn` for Clojure's readable EDN
representation, and JSON/YAML encoders for those formats. These formats are
not interchangeable. `{:ok true}` is EDN, not JSON.

The official [usage chapter](https://book.babashka.org/#usage) documents script
execution, input/output flags, and REPL options.

---

## 3. Reading Clojure Syntax

### Function first, arguments afterward

```bash
printf '%s\n' 'hello'
result=$((2 + 3))
```

```clojure
(println "hello")
(+ 2 3)
```

Read `(f a b)` as “call `f` with `a` and `b`.” Parentheses group a call;
whitespace separates arguments. There are no commas required between them.

```clojure
(* (+ 2 3) 4) ; Evaluate the inner call, then multiply: 20.
```

| Syntax | Meaning | Example |
|---|---|---|
| `(...)` | Usually a call | `(str "a" "b")` |
| `[...]` | Vector or binding/parameter list | `["api" "worker"]` |
| `{...}` | Map of alternating keys and values | `{:port 8080 :tls true}` |
| `#{...}` | Set of unique values | `#{"prod" "stage"}` |
| `:name` | Keyword, often a map key | `:enabled` |
| `"text"` | String | `"hello\nworld"` |
| `; text` | Comment to end of line | `; explain why` |
| `'(...)` | Quoted data, not a call | `'(1 2 3)` |

A symbol such as `port` refers to a binding. A keyword such as `:port` is a
value. A string such as `"port"` is another distinct value.

```clojure
(let [port 8080]
  (prn port :port "port"))
;; Prints: 8080 :port "port"
```

### Loading namespaces

```clojure
(require '[clojure.string :as str]
         '[babashka.fs :as fs])

(str/upper-case "hello")
(fs/exists? "hello.bb")
```

`require` makes a library namespace available; `:as` gives it a short alias.
It does not install a command. The namespaces above are included in Babashka.
Use explicit requires in scripts even when a REPL offers convenient aliases.

Read `(require '[clojure.string :as str])` in parts:

1. `clojure.string` is the library namespace to load.
2. `:as str` gives it the short local name `str`.
3. The quote before `[...]` passes this description as data to `require`.
4. `(str/upper-case "hello")` then calls its `upper-case` function and returns
   `"HELLO"`. The slash separates the namespace alias from the function name.

The colon in `:as` marks an option keyword; it does not define a variable.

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

---

## 4. Values, Bindings, and Collections

### Local bindings replace casual global variables

```bash
name='Ada'
message="Hello, $name"
printf '%s\n' "$message"
```

```clojure
(let [name "Ada"
      message (str "Hello, " name)]
  (println message))
```

`let` bindings apply inside their body. Later bindings can use earlier ones.
`def` names a top-level value; reserve it for script constants or shared
fixtures, and use `defn` for named functions.

### Numbers and explicit conversion

Arguments and environment variables arrive as strings:

```clojure
(+ 2 3)                  ; => 5
(/ 5 2)                  ; => 5/2, an exact ratio
(quot 5 2)               ; => 2, integer quotient
(Double/parseDouble "2.5") ; => 2.5
(parse-long "42")        ; => 42
(parse-long "forty-two") ; => nil
```

Validate failed conversions. Do not pass arbitrary text to `read-string` as
an arithmetic shortcut. For configuration, parse the specified format with
its parser.

The slash in `Double/parseDouble` names a static Java method: call
`parseDouble` on the class `Double`. In `System/getenv`, `System` is also a
Java class. By comparison, `str/upper-case` uses a Clojure namespace alias.
Both forms name a callable operation, but Java interop is limited to the
classes that Babashka makes available.

### Vectors replace arrays of strings

```bash
services=('api' 'worker')
services+=('scheduler')
printf '%s\n' "${services[0]}"
```

```clojure
(let [services ["api" "worker"]
      expanded (conj services "scheduler")]
  (println (first expanded))
  (prn services expanded))
```

`conj` returns a new vector. It does not modify `services`. Use `count`, `nth`,
`first`, `last`, and `subvec` to inspect vectors. Prefer `(get v index)` when
a missing index should return `nil` rather than throw.

### Maps replace associative arrays and encoded records

```bash
declare -A service=([name]='api' [port]='8080')
printf '%s\n' "${service[port]}"
```

```clojure
(let [service {:name "api" :port 8080}
      updated (assoc service :port 9090)]
  (println (:port service))
  (prn updated))
```

```clojure
(get {:port 8080} :port)      ; => 8080
(get {} :port 8080)          ; => 8080, default for an absent key
(contains? {:enabled nil} :enabled) ; => true, key exists
(dissoc {:name "api" :port 80} :port) ; => {:name "api"}
(update {:attempts 1} :attempts inc) ; => {:attempts 2}
(get-in {:db {:host "localhost"}} [:db :host])
(assoc-in {} [:db :port] 5432)
```

String keys and keyword keys are different:

```clojure
(get {"name" "api"} :name)  ; => nil
(get {"name" "api"} "name") ; => "api"
```

This guide uses keyword keys for program-owned records, and string keys for
JSON/YAML read from outside. Keeping the boundary consistent prevents subtle
missing-field bugs.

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

### Sets express membership

```clojure
(let [allowed #{"dev" "stage" "prod"}]
  (contains? allowed "prod")) ; => true
```

For a vector, `contains?` tests an index, not whether a value occurs in it.
Convert to a set for repeated membership checks. The
[Clojure data structure reference](https://clojure.org/reference/data_structures)
explains the collection types and their immutable operations.

---

## 5. Arguments, Environment, and Strings

### Positional arguments

```bash
name=${1:-world}
printf 'Hello, %s\n' "$name"
printf 'Argument count: %s\n' "$#"
```

```clojure
(let [name (or (first *command-line-args*) "world")]
  (println "Hello," name)
  (println "Argument count:" (count *command-line-args*)))
```

`*command-line-args*` contains script arguments, not the script filename.
`(or "" "world")` returns the empty string; Bash `${1:-world}` also defaults
for an empty string. Match that behavior explicitly when needed:

```clojure
(require '[clojure.string :as str])

(let [arg (first *command-line-args*)
      name (if (str/blank? arg) "world" arg)]
  (println "Hello," name))
```

### Environment variables

```bash
port=${PORT:-8080}
printf '%s\n' "$HOME"
```

```clojure
(require '[clojure.string :as str])

(let [raw (System/getenv "PORT")
      port (if (str/blank? raw) 8080 (parse-long raw))]
  (when-not (and port (<= 1 port 65535))
    (throw (ex-info "PORT must be an integer from 1 to 65535" {})))
  (println port))

(println (System/getenv "HOME"))
```

An absent environment variable is `nil`. Reading `"false"` does not produce
the boolean `false`. Parse a documented set of values:

```clojure
(defn parse-flag [s]
  (case s
    (nil "" "false" "0") false
    ("true" "1") true
    (throw (ex-info "Expected true, false, 1, or 0" {}))))
```

The parenthesized values inside this `case` are a group of alternatives:
`nil`, `""`, `"false"`, and `"0"` all select the result `false`. They are
not a function call in this position. Thus `(parse-flag "0")` returns `false`
and `(parse-flag "1")` returns `true`. An unlisted value such as `"maybe"`
reaches the final `throw`. Use this when environment variables need a small,
documented vocabulary rather than a language's general truthiness rules.

`System/getenv` reads the process environment. It does not export changes back
to the parent shell. Child-process overrides belong in process options.

### Interpolation and quoting

```bash
printf 'Deploy %s to %s\n' "$service" "$environment"
```

```clojure
(let [service "api" environment "stage"]
  (println (str "Deploy " service " to " environment))
  (println (format "Deploy %s to %s" service environment)))
```

`"Hello $USER"` is literal text in Clojure. Use `str`, `format`, or explicit
values. Clojure strings do not undergo word splitting, pathname expansion,
command substitution, or environment expansion.

Ordinary double-quoted strings can span multiple lines, which is useful for
messages and embedded configuration:

```clojure
(def message "Deployment finished.
Check the service report.
Then review any drift.")

(println message)
```

Newlines and indentation inside the quotes are preserved. Single quotes are
for quoting Clojure expressions, not for delimiting strings. Use `\"` for an
embedded double quote. A short `"\n"` remains useful when appending a line ending
or constructing a record separator.

```clojure
(str "a" "b")              ; => "ab"
(str/join "," ["a" "b"])   ; => "a,b"
(str/split "a:b:c" #":")   ; => ["a" "b" "c"]
(str/replace "a-b" "-" "_") ; => "a_b"
(str/includes? "service-api" "api") ; => true
```

Unlike `println`, `print` does not add a newline. Call `flush` when interactive
output must become visible before a subsequent read.

---

## 6. Functions and Control Flow

### Functions return values

```bash
greet() {
  local name=$1
  printf 'Hello, %s\n' "$name"
}
greet Ada
```

```clojure
(defn greeting [name]
  (str "Hello, " name))

(println (greeting "Ada"))
```

The last expression is the return value. There is no `return` statement.
Clojure functions can receive functions:

```clojure
(mapv str/upper-case ["api" "worker"]) ; => ["API" "WORKER"]
(mapv (fn [n] (* n n)) [1 2 3])      ; => [1 4 9]
(mapv #(* % %) [1 2 3])              ; Same anonymous function.
```

In `#(...)`, `%` is the first argument, `%2` the second. Use an explicit `fn`
when argument names make the operation clearer. See the official
[function tutorial](https://clojure.org/guides/learn/functions).

For the square calculation, `(fn [n] (* n n))` means “receive one argument
named `n`, then return `n` multiplied by itself.” `#(* % %)` is the shorter
spelling. `mapv` calls that function with `1`, then `2`, then `3`, and collects
the results `1`, `4`, and `9` into a vector. The original numbers do not change.

### Destructuring names parts of a value

```clojure
(let [[name port] ["api" 8080]]
  (println name port))

(let [{:keys [name port] :or {port 8080}} {:name "api"}]
  (println name port))
```

The first binding unpacks a vector by position. `:keys` unpacks keyword-keyed
map entries into local names; `:or` supplies defaults for absent entries.
For string-keyed maps, `{:strs [name port]}` binds the same local names from
`"name"` and `"port"`. This is why later examples can use `[name port]` while
iterating CSV rows or `{:keys [fail error]}` for a test result.

The vector example is equivalent to naming each lookup explicitly:

```clojure
(let [row ["api" 8080]
      name (nth row 0)
      port (nth row 1)]
  (println name port))
;; Prints: api 8080
```

In the map example, `name` comes from `:name`. Since `:port` is absent, `:or`
supplies `8080`. A present value of `nil` would stay `nil`; the default is for
a missing key. Use destructuring when several fields need local names together.

### Truth means something different

Bash uses a command's exit status: zero means success. Clojure conditions
consider only `nil` and `false` false; **zero, empty strings, and empty
collections are true**.

```bash
if [[ -n "$name" ]]; then
  printf '%s\n' "$name"
fi
```

```clojure
(when-not (str/blank? name)
  (println name))
```

```clojure
(if 0 "yes" "no")       ; => "yes"
(if [] "yes" "no")      ; => "yes"
(if (seq []) "yes" "no") ; => "no"
(if false "yes" "no")   ; => "no"
```

Use `seq` to ask whether a collection has elements, `zero?` for numeric zero,
and predicates such as `str/blank?` for meaningful text checks.

### Branches are expressions

```clojure
(let [n 12
      size (if (> n 10) "large" "small")]
  (println size))

(defn environment-label [env]
  (case env
    "prod" "production"
    "stage" "staging"
    "development")) ; Default case.

(defn classify-port [port]
  (cond
    (nil? port) :missing
    (< port 1024) :privileged
    :else :ordinary))
```

`when` executes its body only when its condition is true. `if` has one then
expression and an optional else expression; use `do` to group several actions.

Follow `(classify-port 8080)` through the `cond`:

1. `(nil? 8080)` is false, so skip `:missing`.
2. `(< 8080 1024)` is false, so skip `:privileged`.
3. `:else` is the fallback condition, so return `:ordinary`.

`cond` tests conditions in order and returns the expression paired with the
first true condition. `case` instead selects by an exact value, such as
`"prod"`, and the unpaired final expression is its fallback. Use `if` for two
choices, `cond` for a list of tests, and `case` for fixed named choices.

### Loop for effects, map for values

```bash
for service in api worker; do
  printf 'Checking %s\n' "$service"
done
```

```clojure
(doseq [service ["api" "worker"]]
  (println "Checking" service))

(mapv #(str "Checking " %) ["api" "worker"])
;; => ["Checking api" "Checking worker"]
```

`doseq` executes effects and returns `nil`. `mapv` computes a vector.
`map` and `for` produce lazy sequences; merely creating one may not execute
its body. Avoid hiding writes or HTTP calls inside an unconsumed `map`.

For a loop with explicit evolving state:

```clojure
(loop [attempt 1]
  (println "Attempt" attempt)
  (when (< attempt 3)
    (recur (inc attempt))))
```

`recur` must be in tail position. It is a jump back with new bindings, not
mutation. More examples appear in the official
[flow control guide](https://clojure.org/guides/learn/flow).

In the loop above, `attempt` begins at `1`, which is printed. Since it is less
than `3`, `(recur (inc attempt))` starts the next iteration with `2`. The same
step starts the third iteration with `3`. That value is printed, but the
condition is now false, so there is no fourth iteration. Use `doseq` to visit
an existing collection; use `loop`/`recur` when you need to calculate the state
for the next iteration yourself.

---

## 7. Errors, Standard Error, and Exit Status

### Exceptions replace implicit shell error rules

```bash
set -euo pipefail
if [[ ! -r config.yml ]]; then
  printf '%s\n' 'Cannot read config.yml' >&2
  exit 1
fi
```

```clojure
(try
  (println (slurp "config.yml"))
  (catch Exception e
    (binding [*out* *err*]
      (println "Cannot read config.yml:" (.getMessage e)))
    (System/exit 1)))
```

An uncaught exception makes `bb` fail. Handle expected failures near the script
boundary and keep reusable functions free of `System/exit`.

```clojure
(defn required-env [name]
  (let [value (System/getenv name)]
    (when (str/blank? value)
      (throw (ex-info (str "Missing environment variable: " name)
                      {:variable name})))
    value))
```

`ex-info` attaches structured data, retrievable with `ex-data`. Include status
codes or field names; avoid putting credentials or entire sensitive responses
in diagnostic data.

### Clean output is part of the interface

```clojure
(defn log! [& xs]
  (binding [*out* *err*]
    (apply println xs)))

(log! "Reading configuration")
(println "api\t8080")
```

The data stays on stdout, while progress goes to stderr:

```bash
bb report.bb > report.tsv 2> report.log
```

Use `try`/`finally` or `with-open` for cleanup. Terminate with `System/exit`
only after resource scopes have unwound; an immediate process exit does not
perform normal stack unwinding. Babashka also supports an uncaught
`ex-info` with `:babashka/exit` for a terse failing exit; see the
[exit recipe](https://book.babashka.org/#throwing-exception-to-exit-program).

### Missing, false, and null are distinct

```clojure
(get {"enabled" false} "enabled" true) ; => false
(or (get {"enabled" false} "enabled") true) ; => true
(contains? {"enabled" nil} "enabled") ; => true
```

Use a `get` default when only an absent key should default. Use `nil?` when
JSON/YAML null should also default. `or` defaults for both `nil` and `false`.

---

## 8. Files, Paths, and Globs

Use `babashka.fs` for paths and filesystem operations, and `clojure.java.io`
for readers and writers. They are bundled libraries, not external commands.

```clojure
(require '[babashka.fs :as fs]
         '[clojure.java.io :as io])
```

| Bash command | Babashka expression |
|---|---|
| `[[ -e "$p" ]]` | `(fs/exists? p)` |
| `[[ -f "$p" ]]` | `(fs/regular-file? p)` |
| `[[ -d "$p" ]]` | `(fs/directory? p)` |
| `mkdir -p out/reports` | `(fs/create-dirs "out/reports")` |
| `basename "$p"` | `(fs/file-name p)` |
| `dirname "$p"` | `(fs/parent p)` |
| `cp source target` | `(fs/copy source target)` |
| `mv source target` | `(fs/move source target)` |
| `rm file` | `(fs/delete file)` |
| `cat file` into a variable | `(slurp file)` |
| `printf ... > file` | `(spit file text)` |

Some fs results are `java.nio.file.Path` values. Use `(str path)` to display
them and `(fs/file path)` when a reader/writer needs a `java.io.File`.

### Path construction and matching

```bash
shopt -s nullglob
for file in logs/*.log; do
  printf '%s\n' "$file"
done
```

```clojure
(doseq [path (sort-by str (fs/glob "logs" "*.log"))]
  (println (str path)))
```

No match produces an empty collection. Babashka does not expand `"*.log"`
inside an ordinary string. Globs run when you call `fs/glob`:

```clojure
(fs/path "out" "reports" "daily.json")
(fs/glob "." "**.clj") ; Recursive: matches .clj files throughout the tree.
(fs/glob "." "*.edn" {:hidden true})
```

Patterns follow Java filesystem matching rules and have filesystem-specific
case behavior. Hidden files and symbolic link traversal are options; see the
[fs API](https://github.com/babashka/fs/blob/master/API.md#glob).
Sort explicitly when output order matters.

### Reading and writing

```clojure
(spit "status.txt" "ready\n")
(spit "status.txt" "done\n" :append true)
(println (slurp "status.txt"))

(with-open [r (io/reader "status.txt" :encoding "UTF-8")]
  (doseq [line (line-seq r)]
    (println line)))
```

`slurp` is convenient for small files and loads all text into memory.
Use a reader for large inputs. For reproducible encodings, specify UTF-8 for
readers/writers rather than relying on machine defaults.

### Temporary files and replacement

For a generated configuration, write a temporary sibling before replacing the
target. This prevents a parse or generation failure from truncating the input:

```clojure
(defn replace-text! [filename text]
  (let [target (fs/absolutize filename)
        tmp (fs/create-temp-file {:dir (fs/parent target)
                                  :prefix ".bb-write-"
                                  :suffix ".tmp"})]
    (try
      (spit (fs/file tmp) text :encoding "UTF-8")
      (fs/move tmp target {:replace-existing true})
      (finally
        (fs/delete-if-exists tmp)))))
```

The parent directory must exist. A replacement creates a new file and may
change permissions, ownership, or symlink behavior. The move above does not
promise atomicity on every filesystem; coordinate concurrent writers and
handle important metadata explicitly. See the
[fs move and temporary-file APIs](https://github.com/babashka/fs/blob/master/API.md).

The function separates preparation from replacement: create a temporary file,
write the complete new text there, then move it to the requested filename.
`finally` attempts to remove the temporary file whether writing or moving
succeeds or throws. If the move already consumed the temporary file,
`delete-if-exists` has nothing left to remove. This is useful when generating a
replacement configuration; use a direct `spit` for an ordinary new output file.

---

## 9. Text Processing Without External Tools

Most line-oriented shell transformations map cleanly to string and sequence
operations. Treat these as text recipes, not general parsers for every format.

### grep, sed, cut, sort, and uniq

```bash
# Shell comparison: selects ERROR lines and changes a literal label.
grep 'ERROR' app.log | sed 's/ERROR/FAIL/g' | sort -u
```

```clojure
(require '[clojure.string :as str]
         '[clojure.java.io :as io])

(with-open [r (io/reader "app.log" :encoding "UTF-8")]
  (->> (line-seq r)
       (filter #(str/includes? % "ERROR"))
       (map #(str/replace % "ERROR" "FAIL"))
       distinct
       sort
       (run! println)))
```

`distinct` removes duplicates across the whole sequence; `dedupe` removes
only adjacent duplicates, like `uniq` without sorting. Sorting still requires
the complete selected input in memory.

For input lines `"ERROR api"`, `"INFO worker"`, and `"ERROR api"`, the stages do
the following:

1. `filter` keeps the two lines containing `"ERROR"`.
2. `map` changes each kept line to `"FAIL api"`.
3. `distinct` keeps one occurrence of that string.
4. `sort` orders the remaining lines, and `run! println` prints them.

The `#(...)` forms are short functions. In `#(str/includes? % "ERROR")`, the
`%` stands for the line currently being tested. The pipeline is the same
select/change/deduplicate flow as the shell example, with strings kept in one
process until printing.

```clojure
;; Equivalent idea to cutting the second tab-separated field.
(mapv #(get (str/split % #"\t" -1) 1)
      ["api\t8080" "worker\t9090"])
;; => ["8080" "9090"]
```

The `-1` keeps trailing empty fields. A simple split is inappropriate for CSV
with quoted separators. Babashka includes `clojure.data.csv` for that case:

```clojure
(require '[clojure.data.csv :as csv])

(with-open [r (io/reader "services.csv" :encoding "UTF-8")]
  (doseq [[name port] (rest (csv/read-csv r))]
    (println name port)))
```

### Regular expressions

```bash
# Shell comparison: requires sed with extended regular-expression support.
printf '%s\n' 'version=1.2.3' | sed -E 's/^version=(.*)$/\1/'
```

```clojure
(second (re-matches #"version=(.*)" "version=1.2.3")) ; => "1.2.3"
(re-find #"\d+" "worker-42")                        ; => "42"
(re-seq #"[A-Za-z]+" "api=ok worker=ready")
```

`re-matches` requires a whole-string match. `re-find` searches within a
string. With capturing groups, a match returns a vector containing the full
match and captures. These are Java-style regular expressions, so test patterns
when porting from grep, sed, awk, or Bash `[[ =~ ]]`.

### A histogram without awk

```bash
# Shell comparison: assumes one service name per line.
sort service-names.txt | uniq -c
```

```clojure
(with-open [r (io/reader "service-names.txt" :encoding "UTF-8")]
  (doseq [[name n] (sort-by key (frequencies (line-seq r)))]
    (println n name)))
```

`frequencies` counts equal values. Its memory use grows with the number of
distinct names, rather than the number of lines.

---

## 10. Pipelines, Laziness, and Streaming

### A stdin-to-stdout filter

```bash
# Shell comparison.
while IFS= read -r line || [[ -n "$line" ]]; do
  [[ "$line" == *ERROR* ]] && printf '%s\n' "$line"
done < app.log
```

Save as `errors.bb`:

```clojure
#!/usr/bin/env bb
(require '[clojure.java.io :as io]
         '[clojure.string :as str])

(let [r (io/reader *in*)]
  (doseq [line (line-seq r)
          :when (str/includes? line "ERROR")]
    (println line)))
```

```bash
bb errors.bb < app.log > errors.log
```

This consumes lines incrementally. It normalizes output to newline-terminated
lines and does not preserve original line-ending bytes.

### Keep lazy reads inside their resource scope

This is a common bug:

```clojure
;; Incorrect: the reader closes before the caller consumes the sequence.
(defn broken-lines [filename]
  (with-open [r (io/reader filename)]
    (line-seq r)))
```

Consume inside `with-open`, or eagerly materialize a small result there:

```clojure
(defn read-lines [filename]
  (with-open [r (io/reader filename :encoding "UTF-8")]
    (vec (line-seq r))))
```

For a large count, use `transduce` without retaining matching lines:

```clojure
(with-open [r (io/reader "app.log" :encoding "UTF-8")]
  (println
    (transduce
      (comp (filter #(str/includes? % "ERROR"))
            (map (constantly 1)))
      + 0
      (line-seq r))))
```

A transducer describes transformations separately from the input and reduction.
Here the running result is a number, so memory stays bounded by the current
line and reader buffers. The official
[sequence reference](https://clojure.org/reference/sequences) explains lazy
consumption.

Unpack the `transduce` call into its four arguments:

1. `(comp ...)` combines two transformation steps: keep error lines, then
   replace each kept line with the number `1`.
2. `+` combines the transformed numbers by addition.
3. `0` is the initial total.
4. `(line-seq r)` supplies lines from the open file.

`constantly` creates a function that always returns a particular value;
`(constantly 1)` therefore turns any kept line into `1`. For two error lines,
the reduction adds `0 + 1 + 1` and prints `2`.

For a small in-memory collection, the same idea can be written without
transducers:

```clojure
(let [lines ["ERROR api" "INFO worker" "ERROR worker"]]
  (count (filter #(str/includes? % "ERROR") lines)))
;; => 2
```

Use this direct form while learning. A transducer separates the transformations
from the source and lets `transduce` apply them while calculating the total.

### What does and does not stream

| Operation | Behavior |
|---|---|
| `line-seq` on an open reader | Reads lines as consumed |
| `map`, `filter`, `take` | Lazy sequence transformations |
| `doseq`, `run!` | Consume input for effects |
| `reduce`, `transduce` | Consume input into the chosen accumulator |
| `slurp` | Loads the complete text |
| `mapv`, `vec` | Materialize all results |
| `sort`, `group-by` | Need all relevant values in memory |
| `json/parse-string` | Starts from a complete string |
| `yaml/parse-string` | Parses the supplied document text |

A lazy sequence is not automatically a bounded-memory program. Retaining its
head can retain realized values. A JSON array parser may also realize a whole
array. For record-by-record data, newline-delimited JSON is often simpler:

```clojure
(require '[cheshire.core :as json])

(with-open [r (io/reader "events.ndjson" :encoding "UTF-8")]
  (doseq [line (line-seq r)
          :when (not (str/blank? line))]
    (let [event (json/parse-string line)]
      (when (= "error" (get event "level"))
        (println (json/generate-string event))))))
```

Malformed input fails the script. Add an explicit per-line error policy only
when discarding or isolating bad records is acceptable for the application.

---

## 11. JSON Instead of jq

### Parse once, keep types, encode at the boundary

The built-in `cheshire.core` library supplies JSON parsing and generation:

```clojure
(require '[cheshire.core :as json])

(def document
  (json/parse-string
    "{
      \"services\": [
        {
          \"name\": \"api\",
          \"enabled\": true,
          \"replicas\": 3,
          \"team\": \"web\"
        },
        {
          \"name\": \"worker\",
          \"enabled\": false,
          \"replicas\": 1,
          \"team\": \"data\"
        }
      ]
    }"))

(get-in document ["services" 0 "name"]) ; => "api"
(json/generate-string {"ok" true "count" 2})
;; => "{\"ok\":true,\"count\":2}"
```

Ordinary double-quoted strings can span multiple lines; newlines and indentation
are preserved. Embedded JSON quotes still need escaping as `\"`. Single quotes
quote Clojure expressions, as in the `require` above; they are not string
delimiters. When JSON is already in a file, `(json/parse-string (slurp
"services.json"))` avoids embedding and escaping it in Clojure source.

JSON objects become maps, arrays become sequential collections, null becomes
`nil`, and booleans remain booleans. The optional second argument `true` to
`parse-string` converts object keys to keywords. Choose one key convention
and use it consistently. See the
[Cheshire usage documentation](https://github.com/dakrone/cheshire#usage).

### Query, filter, project, and aggregate

These jq commands are comparisons; they require jq. The Clojure column uses
the `document` value above and requires only bb.

| jq expression | Clojure expression |
|---|---|
| `.services` | `(get document "services")` |
| `.services[0].name` | `(get-in document ["services" 0 "name"])` |
| `.services \| length` | `(count (get document "services"))` |
| `[.services[].name]` | `(mapv #(get % "name") (get document "services"))` |
| `[.services[] \| select(.enabled == true)]` | `(filterv #(true? (get % "enabled")) (get document "services"))` |
| `.services \| sort_by(.name)` | `(sort-by #(get % "name") (get document "services"))` |
| `[.services[].replicas] \| add` | `(reduce + 0 (map #(get % "replicas") (get document "services")))` |

A **projection** keeps selected fields from each record. For example,
`(select-keys {"name" "api" "replicas" 3 "team" "web"} ["name" "replicas"])`
returns `{"name" "api" "replicas" 3}`. Filtering chooses which records survive;
projection chooses which fields survive.

A complete projection:

```clojure
(let [services (get document "services")
      selected (->> services
                    (filter #(true? (get % "enabled")))
                    (sort-by #(get % "name"))
                    (mapv #(select-keys % ["name" "replicas"])))]
  (println (json/generate-string selected {:pretty true})))
```

**Grouping** collects records with the same field value together. Here
`group-by` makes a map whose keys are team names and whose values are the
records for that team. The next function counts each group's records, then
`into` collects those name/count pairs into a map.

Group and count:

```clojure
(->> (get document "services")
     (group-by #(get % "team"))
     (map (fn [[team rows]] [team (count rows)]))
     (into (sorted-map))
     json/generate-string
     println)
;; Prints: {"data":1,"web":1}
```

Clojure `group-by` returns a **map keyed by the grouping value**. jq
`group_by` returns an array of arrays. When you need that shape, explicitly
sort the grouped entries and take their values.

### Defaults and safe updates

```clojure
(get document "region" "us-east-1")

(-> document
    (assoc "region" "us-east-1")
    (update "services"
            (fn [services]
              (mapv (fn [service]
                      (if (= "api" (get service "name"))
                        (assoc service "replicas" 4)
                        service))
                    services)))
    (dissoc "temporary"))
```

`get`'s default handles a missing key, not a key with null. For “default only
if null or missing, preserving false,” use:

```clojure
(defn default-if-nil [x fallback]
  (if (nil? x) fallback x))
```

Do not build JSON by concatenating strings around variables. Encoders handle
quotes, newlines, booleans, and null correctly:

```clojure
(json/generate-string {"message" "She said \"hello\"\n"})
```

---

## 12. HTTP Instead of curl

### A public request you can try immediately

[JSONPlaceholder](https://jsonplaceholder.typicode.com/guide/) is a public
practice API that needs no token. Compare this curl/jq pipeline:

```bash
curl --fail --silent --show-error \
  'https://jsonplaceholder.typicode.com/posts?userId=1' |
  jq -r '.[0:3][] | "\(.id) \(.title)"'
```

With just `bb` installed, the equivalent is:

```bash
bb -e '(require (quote [babashka.http-client :as http])
                (quote [cheshire.core :as json]))
       (let [response (http/get "https://jsonplaceholder.typicode.com/posts"
                                {:query-params {:userId 1} :timeout 10000})
             posts (json/parse-string (:body response) true)]
         (doseq [post (take 3 posts)]
           (println (:id post) (:title post))))'
```

Both print the first three returned posts. Later examples use placeholder
application routes to explain authentication and request policies.

`babashka.http-client` is built in. It returns a response map; JSON decoding
is a separate operation. Its supported body modes include `:string`,
`:stream`, and `:bytes`; **`:as :json` is not its JSON parser**. Consult the
[HTTP client API](https://github.com/babashka/http-client/blob/main/API.md).

Examples use `https://api.example.com` as a placeholder. Replace it with an
API you can access and adapt paths, schemas, and authentication to its contract.

### GET with query parameters and headers

```bash
# Shell comparison only: requires curl and jq.
curl --fail-with-body --silent --show-error --get \
  --data-urlencode 'q=api worker' \
  --data-urlencode 'limit=20' \
  -H 'Accept: application/json' \
  https://api.example.com/items | jq '.items'
```

```clojure
(require '[babashka.http-client :as http]
         '[cheshire.core :as json]
         '[clojure.java.io :as io]
         '[clojure.string :as str])

(let [response (http/get "https://api.example.com/items"
                         {:query-params {"q" "api worker" "limit" 20}
                          :headers {"Accept" "application/json"}
                          :timeout 10000
                          :throw false})]
  (when-not (<= 200 (:status response) 299)
    (throw (ex-info "GET /items failed" {:status (:status response)})))
  (let [body (json/parse-string (:body response))]
    (prn (get body "items"))))
```

Pass raw values in `:query-params`; the client encodes them. Manual URL
concatenation breaks when values contain spaces, `&`, `?`, or Unicode. A
sequence value can represent repeated query keys, as documented by the client.

### Bearer tokens from the environment

```clojure
(let [token (required-env "API_TOKEN")]
  (http/get "https://api.example.com/items"
            {:headers {"Accept" "application/json"}
             :oauth-token token
             :timeout 10000
             :throw false}))
```

The `required-env` helper is defined in the error-handling chapter.
Alternatively supply `"Authorization"` as `"Bearer ..."` in `:headers`.
Never print the token or the entire request options map. For APIs using Basic
auth, the client also supports `:basic-auth {:user user :pass password}`.

### POST and PATCH JSON

```bash
# Shell comparison only: requires curl.
curl --fail-with-body --silent --show-error \
  -X POST https://api.example.com/items \
  -H "Authorization: Bearer $API_TOKEN" \
  -H 'Content-Type: application/json' \
  --data '{"name":"api","enabled":true}'
```

```clojure
(defn json-request! [method url value]
  (let [response
        (http/request
          {:method method
           :uri url
           :oauth-token (required-env "API_TOKEN")
           :headers {"Accept" "application/json"
                     "Content-Type" "application/json"}
           :body (json/generate-string value)
           :timeout 10000
           :throw false})]
    (when-not (<= 200 (:status response) 299)
      (throw (ex-info "JSON request failed"
                      {:method method :status (:status response)})))
    (when-not (str/blank? (:body response))
      (json/parse-string (:body response)))))

(json-request! :post "https://api.example.com/items"
               {"name" "api" "enabled" true})

(json-request! :patch "https://api.example.com/items/42"
               {"enabled" false})
```

PATCH formats are API-specific. The example assumes the server accepts an
ordinary JSON object with `application/json`. JSON Patch and JSON Merge Patch
use different payloads and media types; follow the server's documentation.
Do not parse a 204 No Content body as JSON.

### DELETE and status checks

```clojure
(let [response (http/delete "https://api.example.com/items/42"
                            {:oauth-token (required-env "API_TOKEN")
                             :timeout 10000
                             :throw false})]
  (case (:status response)
    204 (println "Deleted")
    404 (println "Already absent") ; Only if this is your intended policy.
    (throw (ex-info "Delete failed" {:status (:status response)}))))
```

A successful network exchange can still carry a failing HTTP status. Conversely,
DNS, TLS, connection, and timeout failures throw before you receive a normal
response. Distinguish these from invalid JSON in an otherwise successful body.
The client normally throws for exceptional statuses; `:throw false` lets you
apply your own success policy.

### Connection timeout, request timeout, and redirects

```clojure
(def api-client
  (http/client {:connect-timeout 3000
                :follow-redirects :never}))

;; Use this client in a request:
;; (http/get url {:client api-client :timeout 10000 :throw false})
```

Client construction controls connection timeout; `:timeout` belongs to the
request. Keeping redirects disabled makes an authenticated API script's target
explicit. Handle redirects deliberately if your API needs them. A streaming
response also needs its own consumption policy; acquiring a response stream
is not the same as bounding the time to read an unlimited body.

### A bounded retry for GET

Retry a narrowly chosen set of transient responses and transport failures.
This helper makes at most three attempts. It deliberately does not retry JSON
parsing, authentication failures, or writes:

```clojure
(def retry-statuses #{429 502 503 504})

(defn get-with-retry! [url options]
  (loop [attempt 1]
    (let [result (try
                   {:response (http/get url (assoc options :throw false))}
                   (catch java.io.IOException e
                     {:transport-error e}))
          response (:response result)
          again? (or (:transport-error result)
                     (contains? retry-statuses (:status response)))]
      (if (and again? (< attempt 3))
        (do
          (Thread/sleep (* 250 attempt))
          (recur (inc attempt)))
        (if-let [e (:transport-error result)]
          (throw e)
          response)))))
```

For responses 503 then 200, attempt 1 records the 503, waits, and starts
attempt 2. Attempt 2 returns the 200 response because it is not retryable.
For three successive 503 responses, the helper returns the third response
instead of making a fourth request. The caller then decides that the final
status is a failure. A final transport exception is thrown instead.

The `try` expression stores either a response or an exception in `result`.
The loop decides whether to retry only after leaving `try`; this keeps
`recur` in a legal position without jumping across an exception handler.

Callers still check the final status. This simple backoff is appropriate for a
small script. A production rate-limit policy may need `Retry-After`, jitter,
and a total deadline. Do not automatically reuse this for POST/PATCH: a server
may have committed a write even when its response was lost.

### Pagination follows the API's schema

Suppose `/items?page=N` returns `{"items": [...], "next_page": 2}` and uses
null when finished. Fetch only that known endpoint, validate progress, and cap
the number of pages:

```clojure
(defn fetch-items! [base-url options]
  (loop [page 1 seen #{} all []]
    (when (or (contains? seen page) (>= (count seen) 100))
      (throw (ex-info "Pagination loop or page limit" {:page page})))
    (let [response (get-with-retry!
                     (str base-url "/items")
                     (assoc options :query-params {"page" page "limit" 100}))]
      (when-not (<= 200 (:status response) 299)
        (throw (ex-info "Page request failed" {:status (:status response)})))
      (let [body (json/parse-string (:body response))
            rows (get body "items")
            next-page (get body "next_page")]
        (when-not (sequential? rows)
          (throw (ex-info "Expected an items array" {:page page})))
        (when-not (or (nil? next-page)
                      (and (integer? next-page) (pos? next-page)))
          (throw (ex-info "Invalid next_page" {:page page})))
        (let [result (into all rows)]
          (if next-page
            (recur next-page (conj seen page) result)
            result))))))
```

For a two-page response, page 1 might contain two records with
`"next_page": 2`; page 2 might contain one record with `"next_page": null`.
The first iteration appends two records and recurs with `page` set to `2`.
The second appends one record and returns all three because there is no next
page. `seen` remembers requested page numbers, so a server that points back
to a previous page produces an error instead of an endless loop.

This collects all items in memory. For large exports, process or write each
page before fetching the next. APIs using cursor tokens or `Link` headers need
a different pagination adapter. Avoid forwarding credentials to arbitrary
URLs taken from an unvalidated response.

### Download binary data without curl

```clojure
(let [response (http/get "https://example.com/archive.zip"
                         {:as :stream :timeout 10000 :throw false})]
  (with-open [input (:body response)]
    (when-not (= 200 (:status response))
      (throw (ex-info "Download failed" {:status (:status response)})))
    (with-open [output (io/output-stream "archive.zip")]
      (io/copy input output))))
```

The body is copied incrementally and closed even on a failing status. Add size
limits or integrity verification when your workflow requires them.

---

## 13. YAML Instead of yq

Babashka bundles `clj-yaml.core`. You can read YAML, manipulate the resulting
maps/vectors, and write YAML without launching `yq`.

The shell comparisons below use **Mike Farah's yq v4**, not the unrelated
Python wrapper around jq. Consult the official
[yq select](https://mikefarah.gitbook.io/yq/operators/select),
[grouping](https://mikefarah.gitbook.io/yq/operators/group-by), and
[assignment](https://mikefarah.gitbook.io/yq/operators/assign-update) pages.

### A shared configuration fixture

Save as `services.yml`:

```yaml
region: us-east-1
services:
  - name: api
    team: web
    enabled: true
    replicas: 3
    port: 8080
  - name: worker
    team: data
    enabled: false
    replicas: 1
    port: 9090
  - name: scheduler
    team: data
    enabled: true
    replicas: 2
    port: 7070
```

```clojure
(require '[clj-yaml.core :as yaml]
         '[cheshire.core :as json]
         '[clojure.string :as str])

(def config (yaml/parse-string (slurp "services.yml") :keywords false))
(def services (get config "services"))
```

`:keywords false` keeps ordinary YAML string keys as strings, aligning this
configuration with the JSON examples. The default keyword conversion is also
available; mixed key conventions make queries fail unexpectedly. See the
[clj-yaml user guide](https://github.com/clj-commons/clj-yaml/blob/master/doc/01-user-guide.adoc).

### Read scalars, arrays, and defaults

```bash
# Shell comparison only: requires Mike Farah yq v4.
yq '.region' services.yml
yq '.services[0].name' services.yml
yq '.services | length' services.yml
yq '.missing // "fallback"' services.yml
```

```clojure
(println (get config "region"))                    ; us-east-1
(println (get-in config ["services" 0 "name"]))    ; api
(println (count services))                         ; 3
(println (get config "missing" "fallback"))       ; fallback
```

The last pair is equivalent for a missing field. yq's alternative operator can
also replace false or null, whereas `get`'s default replaces only an absent
key. Choose the behavior your schema needs rather than mechanically translating
operators.

### Select and project

```bash
yq '.services[] | select(.enabled == true) | .name' services.yml
yq '[.services[] | {"name": .name, "port": .port}]' services.yml
```

```clojure
(doseq [service services
        :when (true? (get service "enabled"))]
  (println (get service "name")))

(println
  (yaml/generate-string
    (mapv #(select-keys % ["name" "port"]) services)
    :dumper-options {:flow-style :block}))
```

Filter on numeric ranges and strings with normal functions:

```clojure
(filterv #(and (>= (get % "replicas" 0) 2)
               (str/starts-with? (get % "name" "") "a"))
         services)
```

Here a missing replicas field defaults to zero. A present null or wrong type
still needs validation before numeric comparison.

### Sort, group, and count

```bash
yq '.services | sort_by(.replicas)' services.yml
yq '.services | group_by(.team)' services.yml
```

```clojure
(sort-by #(get % "replicas") services)

;; A map is convenient for lookup by team.
(group-by #(get % "team") services)

;; An array of groups resembles yq's group_by result.
(->> services
     (group-by #(get % "team"))
     (sort-by key)
     (mapv val))

;; Produce a stable, compact summary.
(->> services
     (group-by #(get % "team"))
     (map (fn [[team rows]]
            {"team" team
             "services" (count rows)
             "replicas" (reduce + 0 (map #(get % "replicas") rows))}))
     (sort-by #(get % "team"))
     vec)
```

For the shared fixture, grouping by team produces one `"web"` group containing
`api` and one `"data"` group containing `worker` and `scheduler`.
The summary function receives each pair as `[team rows]`: `team` is the name
and `rows` is that group's records. The `"data"` group has two services and
`1 + 2 = 3` replicas. `sort-by` places the resulting summary records in team
name order.

Explicit sorting makes output stable even when map iteration order changes.
Sort numbers as numbers; a string sort places `"10"` before `"2"`.

### Update a nested scalar

```bash
yq '.services[0].replicas = 4' services.yml
```

```clojure
(def changed (assoc-in config ["services" 0 "replicas"] 4))

(println (yaml/generate-string changed
                               :dumper-options {:flow-style :block}))
```

The original `config` value remains available. To update by name rather than
array position:

```bash
yq '(.services[] | select(.name == "api").replicas) = 4' services.yml
```

```clojure
(def changed-by-name
  (update config "services"
          (fn [rows]
            (mapv (fn [service]
                    (if (= "api" (get service "name"))
                      (assoc service "replicas" 4)
                      service))
                  rows))))
```

Read `changed-by-name` from the outside inward: `update` reads the current
`"services"` vector and passes it to a function. That function uses `mapv`
to visit every service. For a row named `"api"`, `assoc` returns a copy with
four replicas. For any other row, the `if` returns the original row unchanged.
Finally, `update` stores the returned vector in a new configuration map.

This updates every matching service. Validate uniqueness first when duplicate
names should be an error.

### Relative updates, deletion, and appending

```bash
yq '.services[].replicas |= . + 1' services.yml
yq 'del(.region)' services.yml
yq '.services += [{"name":"cache","replicas":1}]' services.yml
```

```clojure
(update config "services"
        #(mapv (fn [service] (update service "replicas" inc)) %))

(dissoc config "region")

(update config "services" conj {"name" "cache" "replicas" 1})
```

`update` receives the old value and a transformation function. `assoc` sets a
new value. Use `update-in` for a nested relative change:

```clojure
(update-in config ["services" 0 "replicas"] inc)
```

### YAML to JSON, JSON to YAML

```bash
# Shell comparisons only.
yq -o=json '.' services.yml
yq -p=json -o=yaml '.' services.json
```

```clojure
(println (json/generate-string config {:pretty true}))

(println
  (yaml/generate-string
    (json/parse-string (slurp "services.json"))
    :dumper-options {:flow-style :block}))
```

YAML supports data beyond JSON's model, including non-string map keys and
special tags. Conversion is straightforward for a JSON-shaped configuration;
it is not a universal lossless conversion for arbitrary YAML.

### Multiple YAML documents

A file can contain a YAML stream separated by `---`, such as Kubernetes
manifests. Use the parser's `:load-all` option; do not split on separator-looking
text, which can occur inside block scalar content.

```clojure
(def manifest-text
  "kind: Service
metadata:
  name: api
---
kind: Deployment
metadata:
  name: api
")

(def documents
  (yaml/parse-string manifest-text :keywords false :load-all true))

(mapv #(get % "kind") documents) ; => ["Service" "Deployment"]

(def deployments
  (filterv #(= "Deployment" (get % "kind")) documents))
```

Serialize each document separately and add explicit document separators:

```clojure
(defn yaml-stream [documents]
  (apply str
         (map (fn [document]
                (str "---\n"
                     (yaml/generate-string
                       document :dumper-options {:flow-style :block})))
              documents)))

(spit "deployments.yml" (yaml-stream deployments))
```

Check the exact API in your installed version with:

```bash
bb -e "(require '[clojure.repl :refer [doc]] '[clj-yaml.core :as yaml]) (doc yaml/parse-string)"
```

### Writing back changes the presentation

Parsing into maps retains values, not the original source formatting.
Generating YAML can lose comments, original quotes, anchor/alias presentation,
block styles, and layout. Do not promise a comment-preserving round trip.

```clojure
;; Uses replace-text! from the files chapter, after generation succeeds.
(replace-text! "services.yml"
               (yaml/generate-string changed-by-name
                                     :dumper-options {:flow-style :block}))
```

Prefer a generated output file when humans maintain the input. If preserving
comments and formatting is a requirement, retain an appropriate YAML editing
tool in the workflow and verify its behavior on representative documents.
That is an optional external-tool workflow, not a built-in bb capability.

---

## 14. A Complete API and Configuration Report

This script reads YAML service configuration, fetches observed replicas from
an API, joins by service name, and emits one JSON report. It also supports an
offline JSON fixture so you can try it with no network or token.

The API contract for this example is explicit:

- `GET /items?page=N&limit=100` returns an object with an `items` array.
- Each item has a string `name` and nonnegative integer `replicas`.
- `next_page` is a positive integer or null.
- `API_TOKEN` supplies a bearer token for live requests.

Adapt these four details for a real API. Pagination has a page cap, repeated
pages fail, GET retry is bounded, and output is emitted only after success.
All application operations below use libraries bundled with bb.

Use `services.yml` from the YAML chapter. Save this fixture as `observed.json`:

```json
[
  {"name": "api", "replicas": 3},
  {"name": "scheduler", "replicas": 1},
  {"name": "worker", "replicas": 0}
]
```

Save as `report.bb`:

```clojure
#!/usr/bin/env bb
(require '[babashka.cli :as cli]
         '[babashka.http-client :as http]
         '[cheshire.core :as json]
         '[clj-yaml.core :as yaml]
         '[clojure.string :as str])

(defn fail! [message data]
  (throw (ex-info message data)))

(defn required-env [name]
  (let [value (System/getenv name)]
    (when (str/blank? value)
      (fail! (str "Missing environment variable: " name) {}))
    value))

(defn read-config [filename]
  (let [config (yaml/parse-string (slurp filename) :keywords false)
        rows (get config "services")]
    (when-not (and (sequential? rows)
                   (every? #(and (map? %)
                                  (string? (get % "name"))
                                  (not (str/blank? (get % "name")))
                                  (boolean? (get % "enabled"))
                                  (integer? (get % "replicas"))
                                  (not (neg? (get % "replicas"))))
                           rows))
      (fail! "Config requires services with name, enabled, and replicas" {}))
    (let [names (map #(get % "name") rows)]
      (when-not (= (count names) (count (set names)))
        (fail! "Service names must be unique in config" {})))
    config))

(def retry-statuses #{429 502 503 504})

(defn get-page! [url client token page]
  (loop [attempt 1]
    (let [result
          (try
            {:response (http/get url
                                  {:client client
                                   :oauth-token token
                                   :headers {"Accept" "application/json"}
                                   :query-params {"page" page "limit" 100}
                                   :timeout 10000
                                   :throw false})}
            (catch java.io.IOException e {:error e}))
          response (:response result)
          retry? (or (:error result)
                     (contains? retry-statuses (:status response)))]
      (if (and retry? (< attempt 3))
        (do (Thread/sleep (* 250 attempt))
            (recur (inc attempt)))
        (do
          (when (:error result)
            (fail! "API transport request failed" {:page page}))
          (when-not (<= 200 (:status response) 299)
            (fail! "API request failed" {:page page :status (:status response)}))
          (json/parse-string (:body response)))))))

(defn fetch-observed [base-url max-pages]
  (let [client (http/client {:connect-timeout 3000 :follow-redirects :never})
        token (required-env "API_TOKEN")
        url (str (str/replace base-url #"/+$" "") "/items")]
    (loop [page 1 seen #{} rows []]
      (when (or (contains? seen page) (>= (count seen) max-pages))
        (fail! "Pagination repeated a page or exceeded --max-pages" {}))
      (let [body (get-page! url client token page)
            items (get body "items")
            next-page (get body "next_page")]
        (when-not (sequential? items)
          (fail! "API response requires an items array" {:page page}))
        (when-not (or (nil? next-page)
                      (and (integer? next-page) (pos? next-page)))
          (fail! "Invalid next_page from API" {:page page}))
        (let [all (into rows items)]
          (if next-page
            (recur next-page (conj seen page) all)
            all))))))

(defn index-observed [rows]
  (when-not (and (sequential? rows)
                 (every? #(and (map? %)
                                (string? (get % "name"))
                                (integer? (get % "replicas"))
                                (not (neg? (get % "replicas"))))
                         rows))
    (fail! "Observed data requires name and nonnegative integer replicas" {}))
  (reduce (fn [index row]
            (let [name (get row "name")]
              (when (contains? index name)
                (fail! "Duplicate service in observed data" {:name name}))
              (assoc index name row)))
          {} rows))

(defn build-report [config observed]
  (let [index (index-observed observed)]
    {"region" (get config "region")
     "services"
     (->> (get config "services")
          (filter #(true? (get % "enabled")))
          (sort-by #(get % "name"))
          (mapv (fn [service]
                  (let [name (get service "name")
                        desired (get service "replicas")
                        actual (get-in index [name "replicas"])]
                    {"name" name
                     "desired" desired
                     "actual" actual
                     "status" (cond
                                (nil? actual) "missing"
                                (= desired actual) "ok"
                                :else "drift")}))))}))

(defn -main [args]
  (let [opts (cli/parse-opts args
                            {:restrict true
                             :coerce {:help :boolean :max-pages :long}
                             :spec {:config {} :fixture {} :base-url {}}
                             :exec-args {:config "services.yml"
                                         :max-pages 100}})]
    (if (:help opts)
      (println (str "Usage: bb report.bb [--config services.yml] "
                    "[--fixture observed.json | --base-url https://api.example.com] "
                    "[--max-pages 100]"))
      (do
        (when-not (pos? (:max-pages opts))
          (fail! "--max-pages must be positive" {}))
        (when (= (boolean (:fixture opts)) (boolean (:base-url opts)))
          (fail! "Supply exactly one of --fixture or --base-url" {}))
        (let [config (read-config (:config opts))
              observed (if-let [filename (:fixture opts)]
                         (json/parse-string (slurp filename))
                         (fetch-observed (:base-url opts) (:max-pages opts)))
              report (build-report config observed)]
          (println (json/generate-string report {:pretty true})))))))

;; Allows load-file in tests without running the command line entry point.
(when (= *file* (System/getProperty "babashka.file"))
  (let [exit-code (try
                    (-main *command-line-args*)
                    0
                    (catch Exception e
                      (binding [*out* *err*]
                        (println "report:" (.getMessage e)))
                      1))]
    (when-not (zero? exit-code)
      (System/exit exit-code))))
```

Run offline:

```bash
bb report.bb --fixture observed.json > report.json
```

The report contains these service rows:

```json
[
  {"name": "api", "desired": 3, "actual": 3, "status": "ok"},
  {"name": "scheduler", "desired": 2, "actual": 1, "status": "drift"}
]
```

The actual output is an object containing both `region` and `services`.
Disabled services are excluded; a service absent from the API receives JSON
null for `actual` and `"missing"` for `status`. Zero is a valid replica count.

For a live API, set `API_TOKEN` in your environment and run:

```bash
bb report.bb --base-url https://api.example.com --max-pages 20 > report.json
```

Follow the offline fixture through the script:

1. `-main` parses the options and checks that exactly one input mode was chosen.
2. `read-config` validates the desired services from YAML.
3. Fixture mode parses `observed.json`; live mode calls `fetch-observed`.
   Both modes give `build-report` a collection with the same record shape.
4. `index-observed` builds a lookup map, so a service name can find its actual
   replica count without rescanning every observation.
5. `build-report` keeps enabled services and compares desired against actual:
   `api` has `3 = 3`, so it is `"ok"`; `scheduler` has `2 != 1`, so it is
   `"drift"`. Disabled `worker` is excluded.
6. The final JSON encoding turns the report map into the text written to stdout.

The explicit `nil?` check distinguishes an unobserved service from one with
zero replicas. Both can look “empty” in other languages, but they represent
different observations here.

A transport, status, schema, parse, or pagination error yields a failing exit
status and a diagnostic on stderr. Drift is report data and does not itself
fail the script; add an explicit policy if CI should reject drift. The script
accumulates pages in memory, so use page-by-page processing for very large APIs.

---

## 15. Command Line Interfaces

Hand-reading positional arguments works for a tiny script. For named options,
`babashka.cli` handles coercion, aliases, defaults, and restrictions.

```bash
# A familiar shape for a command line interface.
bb inspect.bb --port 9090 --verbose
```

Save as `inspect.bb`:

```clojure
#!/usr/bin/env bb
(require '[babashka.cli :as cli])

(let [opts (cli/parse-opts *command-line-args*
                            {:alias {:p :port :v :verbose}
                             :coerce {:port :long :verbose :boolean}
                             :restrict true
                             :exec-args {:port 8080 :verbose false}})]
  (when-not (<= 1 (:port opts) 65535)
    (throw (ex-info "Port must be between 1 and 65535" {})))
  (prn opts))
```

`--port` becomes keyword `:port`; the specified coercion produces a number.
For `bb inspect.bb --port 9090 --verbose`, the parser associates the text
`"9090"` with `:port`, converts it to an integer, and sets `:verbose` to
`true`. When an option is absent, `:exec-args` supplies its default.
`:alias {:p :port :v :verbose}` lets `-p` and `-v` select the same options.
The range check runs after parsing, so it compares a number rather than text.

Unknown options fail because of `:restrict true`. Without restrictions, the
library permits a more open interface. The
[CLI documentation](https://github.com/babashka/cli#options) covers option specs,
validation, positional arguments, dispatch, and help generation.

Do not parse a numeric option with a generic code evaluator. Keep documented
option types, validate ranges, and keep secrets in environment variables or
an appropriate credential source rather than normal command line flags.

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

## 16. Tasks and Project Organization

A `bb.edn` file can define source paths, task dependencies, and project-local
dependencies. You do not need one for a script using only built-in namespaces.

A small project might look like:

```text
service-report/
├── bb.edn
├── report.bb
├── report_task.clj
├── services.yml
├── observed.json
└── report_test.clj
```

With the report and tests from this guide, use:

```clojure
{:tasks
 {report {:doc "Generate a report using the offline fixture"
          :task (load-file "report_task.clj")}
  test {:doc "Run report tests"
        :task (load-file "report_test.clj")}}}
```

Because `report.bb` guards its entry point, a task wrapper should call it
explicitly. Save this as `report_task.clj`:

```clojure
(load-file "report.bb")
(-main ["--config" "services.yml" "--fixture" "observed.json"])
```

```bash
bb tasks
bb report
bb test
```

For an even smaller demonstration, the following `bb.edn` needs no files:

```clojure
{:tasks
 {prepare {:doc "Prepare the workspace"
           :task (println "Prepared")}
  report {:doc "Run after preparation"
          :depends [prepare]
          :task (println "Reported")}}}
```

For a task with `:depends [test]`, the runner finishes `test` before it
evaluates the dependent task's body. A failing test command prevents that body
from running. `:requires` makes aliases available to task expressions;
`:doc` is the description shown by `bb tasks`. Configuration names the work
to run; a command such as `bb report` starts it.

Tasks are named operations, not Make's timestamp-based file rebuild rules.
They can run Clojure directly and can depend on other tasks. Do not assume
file freshness or incremental caching simply because tasks have dependencies.
The [task runner documentation](https://book.babashka.org/#task-runner)
explains task-local requires, arguments, hooks, and parallel execution.

For reusable code, move pure functions into a namespace under `src/` and add
`{:paths ["src"]}` to `bb.edn`. A namespace `report.core` lives in
`src/report/core.clj`; use `(require '[report.core :as report])` and invoke its
functions. Keep CLI parsing and process exit at the executable boundary.

---

## 17. Testing and Debugging

### Test transformations before the network boundary

Babashka bundles `clojure.test`. Tests can call pure functions with fixtures,
without a live API, credentials, or external test command.

Save as `report_test.clj`, next to `report.bb`:

```clojure
(require '[clojure.test :refer [deftest is run-tests]])
(load-file "report.bb")

(deftest report-statuses
  (let [config {"region" "test"
                "services" [{"name" "zero" "enabled" true "replicas" 0}
                            {"name" "drift" "enabled" true "replicas" 2}
                            {"name" "missing" "enabled" true "replicas" 1}
                            {"name" "off" "enabled" false "replicas" 9}]}
        observed [{"name" "zero" "replicas" 0}
                  {"name" "drift" "replicas" 1}]
        report (build-report config observed)
        by-name (into {} (map (juxt #(get % "name") identity)
                              (get report "services")))]
    (is (= "ok" (get-in by-name ["zero" "status"])))
    (is (= "drift" (get-in by-name ["drift" "status"])))
    (is (= "missing" (get-in by-name ["missing" "status"])))
    (is (nil? (get-in by-name ["missing" "actual"])))
    (is (not (contains? by-name "off")))))

(deftest duplicate-observations-fail
  (is (thrown? clojure.lang.ExceptionInfo
               (index-observed [{"name" "api" "replicas" 1}
                                {"name" "api" "replicas" 2}]))))

(let [{:keys [fail error]} (run-tests)]
  (when (pos? (+ fail error))
    (System/exit 1)))
```

```bash
bb report_test.clj
```

The final check matters: a test report with failures must also produce a
nonzero exit for CI.

A `deftest` form defines a named test; `is` checks whether an expression is
true. In `(is (= "ok" ...))`, `=` compares the expected status against the
actual report field. `thrown?` instead checks that an operation raises the
named exception type. `run-tests` executes the definitions and returns counts;
the final `when` converts any failure count into a failing process exit.

The fixture deliberately includes a disabled service and one with zero replicas.
Those rows check that the report uses explicit enablement and missing-value
rules, rather than assuming every nonempty row should appear.

Include tests for missing fields, zero, false, duplicate
identifiers, and malformed input; these are common migration mistakes.

### Probe the installed runtime

```bash
bb -e "(require '[clojure.repl :refer [doc]] '[babashka.fs :as fs]) (doc fs/glob)"
bb -e "(require '[clj-yaml.core :as yaml]) (prn (keys (ns-publics 'clj-yaml.core)))"
```

`doc` shows a function's arguments and documentation. `prn`, `type`, and
`keys` help distinguish an unexpected string, map, nil, or keyword key.
Use stderr for temporary diagnostics when stdout carries machine-readable
output. Remove credentials before sharing logs.

For HTTP tests, separate request construction from result transformation, or
use the client's documented `:client` function hook to simulate responses.
A local HTTP fixture server is useful for status, timeout, and pagination
behavior that pure transformation tests cannot exercise.

---

## 18. Optional External Commands

This chapter requires the named external programs to be installed. Babashka's
process library starts them; it does not bundle Git, tar, curl, jq, yq, Docker,
or a platform shell.

### Structured arguments preserve boundaries

```bash
# Shell starting point; Git must be installed.
git log --format='%h %s' -n 3
```

```clojure
(require '[babashka.process :as process])

(process/shell "git" "log" "--format=%h %s" "-n" "3")
```

Despite its name, `shell` does **not** run Bash. It waits, inherits the
terminal streams by default, and throws for a failing command. For constructed
arguments, the vector form of `process` is explicit:

```clojure
(let [filename "reports/December report.txt"
      argv ["git" "log" "--oneline" "--" filename]
      result (-> (process/process argv {:out :string :err :string})
                 process/check)]
  (print (:out result)))
```

The vector preserves the filename as one argument. This form is supported;
the process project recommends the newer options-first, variadic syntax for
ordinary calls. Both avoid assembling a shell command from user input. See
the [process documentation](https://github.com/babashka/process#syntax).

Do not put shell quoting characters around an individual argv value. The
spaces in the value are already preserved.

### No implicit shell language

```clojure
;; This does not mean “list, then grep”:
;; (process/shell "ls | grep .clj")

;; Nor does this expand a glob:
;; (process/shell "ls" "*.clj")
```

There is no shell expansion of `|`, `>`, `$HOME`, `~`, `*`, `&&`, or `$(...)`.
Use the filesystem/string libraries or explicit process options. To retain a
small fixed shell fragment, invoke a shell deliberately and pass data as
positional arguments:

```clojure
;; Requires Bash and printf through that shell.
(process/shell "bash" "-c" "printf '%s\\n' \"$1\"" "bb" "a file with spaces")
```

Here `bb` supplies Bash's `$0` and the final value becomes `$1`. Keep the
script string fixed; interpolating untrusted data into it reintroduces shell
injection.

### Capture status and set child environment

```clojure
(let [result (process/shell {:out :string
                             :err :string
                             :continue true
                             :dir "."
                             :extra-env {"LANG" "C"}}
                            "git" "diff" "--quiet")]
  (case (:exit result)
    0 (println "No changes")
    1 (println "Changes found")
    (throw (ex-info "git diff failed" {:exit (:exit result)}))))
```

`:continue true` lets you interpret a normal nonzero status; it does not hide
startup failures such as a missing executable. `:extra-env` augments the child
environment. The lower-level `process` starts asynchronously; dereferencing it
waits and supplies `:exit`. `check` waits and throws on failure. See the
[process API and lifecycle](https://github.com/babashka/process#process).

### Retain a specialist tool when it earns its place

For an operation deliberately using Mike Farah yq v4, state that prerequisite
and invoke it with explicit arguments:

```clojure
;; Optional: installed Mike Farah yq v4 required.
(process/shell "yq" "--version")
(process/shell "yq" "-i" ".services[0].replicas = 4" "services.yml")
```

This modifies the YAML file through the installed tool. Review its handling
of comments, aliases, tags, and formatting for your documents. The earlier
chapters show the bb-only data transformation path.

---

## 19. Optional Clojure Dependencies

A compatible pure Clojure library can extend a script through `bb.edn`.
The dependency is downloaded on first use, so this path adds network/cache
requirements beyond the self-contained examples.

### A pinned Medley example

The official [Medley README](https://github.com/weavejester/medley#installation)
currently documents the coordinate and version used here:

```clojure
{:deps {dev.weavejester/medley {:mvn/version "1.10.0"}}}
```

Save as `index.bb` beside that `bb.edn`:

```clojure
(require '[medley.core :as medley])

(prn (medley/index-by :name
                      [{:name "api" :port 8080}
                       {:name "worker" :port 9090}]))
```

```bash
bb index.bb
```

`index-by` makes a lookup map, keyed by the function's result. If keys repeat,
later records replace earlier ones; validate uniqueness when that would lose
important data. The same operation can be written with bundled core functions:

```clojure
(into {} (map (juxt :name identity)
              [{:name "api" :port 8080} {:name "worker" :port 9090}]))
```

### Dependency resolution is version-sensitive

Babashka 1.13.221 changed the default to dependency resolution without a Java
installation, with an optional JVM resolver. The older 1.12.208 runtime
predates that change and requires Java for dependency resolution, even though
its built-in-library scripts run without Java. Check your installed version
and matching documentation. See the official
[1.13.221 changelog](https://github.com/babashka/babashka/blob/master/CHANGELOG.md#113221-2026-09-14).

A downloaded JAR is not proof that its contents can execute in Babashka.
Arbitrary Java classes cannot be added to the native runtime by listing them
in `:deps`. A pure Clojure library must also avoid unsupported namespaces,
classes, and runtime behavior. For a JVM-specific library, use full JVM
Clojure, a suitable pod, or an external program. See the
[project setup and dependency limitations](https://book.babashka.org/#project-setup).

---

## 20. Optional Pods

A pod is a separate executable exposing functions to Babashka through the pod
protocol. A pod can bridge native functionality without loading arbitrary
Java classes. Registry pods may be downloaded on first use and must have a
build for your operating system and architecture.

These are **optional dependencies**, not capabilities provided by a fresh bb
binary alone. Versions below are pinned examples from the projects' official
usage documentation, not guarantees that every platform has every artifact.
See the [pod protocol and loader documentation](https://github.com/babashka/pods).

### SQLite without the sqlite3 command

The official [SQLite pod README](https://github.com/babashka/pod-babashka-go-sqlite3#usage)
documents version `0.3.9`, namespace `pod.babashka.go-sqlite3`, and its
`execute!`/`query` functions:

```clojure
(require '[babashka.pods :as pods])

(pods/load-pod 'org.babashka/go-sqlite3 "0.3.9")
(require '[pod.babashka.go-sqlite3 :as sqlite])

(def database "report.sqlite")
(sqlite/execute! database
                 ["CREATE TABLE IF NOT EXISTS runs (name TEXT, replicas INTEGER)"])
(sqlite/execute! database
                 ["INSERT INTO runs (name, replicas) VALUES (?, ?)" "api" 3])
(prn (sqlite/query database
                    ["SELECT name, replicas FROM runs WHERE replicas >= ?" 2]))
```

Pass SQL parameters separately from SQL text. The pod starts its own native
executable; it does not require the `sqlite3` CLI. This small example appends a
row each time it runs. Choose a schema and transaction policy appropriate to
real persistence rather than treating it as an idempotent migration.

### Watch files with the fswatcher pod

The official [fswatcher README](https://github.com/babashka/pod-babashka-fswatcher#usage-in-bbedn)
includes version `0.0.7` in its `bb.edn` example and marks the project
experimental. Its API creates a watcher with `watch` and stops it with
`unwatch`:

```clojure
(require '[babashka.pods :as pods])

(pods/load-pod 'org.babashka/fswatcher "0.0.7")
(require '[pod.babashka.fswatcher :as watcher])

(def handle
  (watcher/watch "." (fn [event] (prn event))))

(try
  (println "Watching for 30 seconds")
  (Thread/sleep 30000)
  (finally
    (watcher/unwatch handle)))
```

Native filesystem notifications vary by operating system and may combine or
duplicate events. Do not assume one event per edit or recursive coverage
without checking the pod's platform behavior. A long-running script must stay
alive to receive callbacks; the finite wait makes this demonstration terminate.

### Registry configuration and local executables

Instead of `load-pod`, a project can declare registry pods in `bb.edn`:

```clojure
{:pods {org.babashka/go-sqlite3 {:version "0.3.9"}
        org.babashka/fswatcher {:version "0.0.7"}}}
```

Then require the pod namespace from the script. Do not also explicitly load a
second copy unnecessarily.

For an executable you have already downloaded or built for your platform,
`load-pod` also accepts its path:

```clojure
(require '[babashka.pods :as pods])

;; Optional local installation: replace with an existing pod executable.
(pods/load-pod "/absolute/path/to/pod-babashka-go-sqlite3")
(require '[pod.babashka.go-sqlite3 :as sqlite])
```

The local file must be executable, compatible with the host, and implement the
pod protocol. An ordinary command line program is not automatically a pod.
Use the release assets or build instructions for the exact OS/architecture;
keep downloaded versions and provenance reviewable.

---

## 21. Migration Checklist and Reference

### Move one boundary at a time

1. Write down the script's input format, stdout format, stderr diagnostics,
   exit policy, and external commands.
2. Start with a bb script that accepts the same arguments and prints the same
   public result for a small fixture.
3. Replace JSON/YAML command chains with parse-transform-encode functions.
4. Replace path and text commands with bundled fs/string/IO functions.
5. Keep external programs whose specialized behavior the script still needs.
6. Add tests around transformations and failure policies, including zero,
   false, missing fields, whitespace, and duplicate identifiers.
7. Exercise the executable boundary: arguments, redirected streams, missing
   files, malformed responses, failing statuses, and pagination limits.

### Common translation mistakes

| Mistake | Correct approach |
|---|---|
| `(if exit-code ...)` treats 0 as failure | `(zero? exit-code)` tests success explicitly |
| `(if [] ...)` tests nonemptiness | `(seq collection)` tests whether there are elements |
| `map` is used for writes and nothing happens | Use `doseq`/`run!` for effects |
| A `line-seq` escapes `with-open` | Consume it before the reader closes |
| `:name` is queried in a string-keyed map | Use `"name"` or choose keyword parsing consistently |
| `or` overwrites a deliberate false | Use a missing-key default or explicit `nil?` policy |
| A JSON body is built through interpolation | Use `json/generate-string` |
| HTTP 500 is mistaken for valid application data | Check status before parsing the response |
| All request methods are blindly retried | Restrict retry by method, failure type, and attempt count |
| A YAML rewrite is expected to preserve comments | Treat generation as a value-level rewrite |
| A shell command is passed as one interpolated string | Supply explicit argv or use built-in functions |
| A Java dependency resolves but cannot execute | Check runtime compatibility; use JVM Clojure when needed |

### Handy built-in namespaces

| Namespace | Purpose |
|---|---|
| `clojure.core` | Bindings, functions, collections, sequence operations |
| `clojure.string` | String predicates, splitting, replacement, joining |
| `clojure.java.io` | Readers, writers, streams, copying |
| `babashka.fs` | Paths, globbing, filesystem operations |
| `babashka.http-client` | HTTP requests and response maps |
| `cheshire.core` | JSON parsing and generation |
| `clj-yaml.core` | YAML parsing and generation |
| `babashka.cli` | Command line option parsing and dispatch |
| `babashka.process` | Optional external process execution |
| `clojure.test` | Tests and assertions |
| `clojure.data.csv` | CSV readers and writers |

### Official references

- [Babashka book](https://book.babashka.org/): runtime, scripts, tasks, built-ins, pods, and limitations.
- [Babashka releases](https://github.com/babashka/babashka/releases): binaries and release history.
- [Clojure functions](https://clojure.org/guides/learn/functions), [flow control](https://clojure.org/guides/learn/flow), [data structures](https://clojure.org/reference/data_structures), and [sequences](https://clojure.org/reference/sequences).
- [Filesystem API](https://github.com/babashka/fs/blob/master/API.md).
- [HTTP client README](https://github.com/babashka/http-client) and [API](https://github.com/babashka/http-client/blob/main/API.md).
- [Cheshire JSON documentation](https://github.com/dakrone/cheshire).
- [clj-yaml user guide](https://github.com/clj-commons/clj-yaml/blob/master/doc/01-user-guide.adoc).
- [Mike Farah yq v4 documentation](https://mikefarah.gitbook.io/yq/).
- [Babashka CLI](https://github.com/babashka/cli) and [process library](https://github.com/babashka/process).
- [Medley](https://github.com/weavejester/medley).
- [Pods](https://github.com/babashka/pods), [SQLite pod](https://github.com/babashka/pod-babashka-go-sqlite3), and [fswatcher pod](https://github.com/babashka/pod-babashka-fswatcher).
