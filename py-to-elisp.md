# From Python to Emacs Lisp: A Comprehensive Guide

## Table of Contents

1. [Mental Model Shift](#1-mental-model-shift)
2. [The Environment](#2-the-environment)
3. [Basic Syntax](#3-basic-syntax)
4. [Data Types](#4-data-types)
5. [Variables and Binding](#5-variables-and-binding)
6. [Functions](#6-functions)
7. [Control Flow](#7-control-flow)
8. [Lists and Sequences](#8-lists-and-sequences)
9. [Hash Tables and Association Lists](#9-hash-tables-and-association-lists)
10. [Strings](#10-strings)
11. [Macros](#11-macros)
12. [Error Handling](#12-error-handling)
13. [Object System](#13-object-system)
14. [Buffers and Text](#14-buffers-and-text)
15. [Processes and Async](#15-processes-and-async)
16. [Modules and Libraries](#16-modules-and-libraries)
17. [Testing](#17-testing)
18. [Common Patterns](#18-common-patterns)
19. [Debugging](#19-debugging)
20. [Style and Conventions](#20-style-and-conventions)

---

## 1. Mental Model Shift

This is the most important section. Before writing a single line, you need to understand how Emacs Lisp differs fundamentally from Python.

### Python thinks in objects. Emacs Lisp thinks in buffers and symbols.

In Python, your program manipulates objects in memory. In Emacs Lisp, your program manipulates **the editor itself**. Everything is live. When you evaluate code, it immediately affects the running Emacs instance. There is no separate compile-run cycle.

### The REPL is the program

In Python:

```
write code → run interpreter → see result → modify file → repeat
```

In Emacs Lisp:

```
everything is already running → evaluate expressions anywhere → changes take effect immediately
```

### Evaluation is everywhere

In Python you run a file or a REPL. In Emacs Lisp you can evaluate:

- Any expression in any buffer with `C-x C-e` (eval last sexp)
- An entire buffer with `M-x eval-buffer`
- A region with `M-x eval-region`
- A single expression with `M-: ` (eval-expression)
- Definitions with `C-M-x` (eval-defun)

### Choose lexical scope explicitly

Python uses lexical scope everywhere. Emacs Lisp historically used **dynamic scope** (variables are looked up in the call stack, not the definition environment). Modern Emacs Lisp uses lexical scope when you add this to the top of your file:

```elisp
;;; myfile.el --- description  -*- lexical-binding: t; -*-
```

**Always add this.** Without it you will encounter baffling bugs. All code in this guide assumes lexical binding is enabled.

### Lisp-2

Python has a single namespace for ordinary variable and function names, similar to a Lisp-1. Emacs Lisp is a **Lisp-2**: functions and variables have **separate namespaces**. A variable named `foo` and a function named `foo` can coexist without conflict.

```elisp
(defun foo (x) (* x 2))
(setq foo 42)

foo        ; → 42   (variable)
(foo 10)   ; → 20   (function)
```

This is why you will see `(funcall fn arg)` and `(apply fn args)` instead of just `(fn arg)` when calling a function stored in a variable.

A **namespace** is a separate lookup table for names. In `(foo 10)`, Emacs
looks in `foo`'s function slot; in `(+ foo 1)`, it looks in its value slot.
Changing one slot does not change the other:

```elisp
(let ((operation #'+))
  (funcall operation 2 3))       ; → 5
```

Here `#'+` supplies a function name as a value. `funcall` first reads the
value of `operation`, gets `+`, then calls that function with `2` and `3`.
Writing `(operation 2 3)` would instead look for a function literally named
`operation`. Use `funcall` for a function obtained from an argument, a list,
or a variable; use `(known-name ...)` for a function you already know.

---

## 2. The Environment

### Setting Up

This guide targets Emacs 29.1 or later, where `use-package` is included.
The basic language and many examples also work in older versions. The
built-in tools are sufficient to start:

- `*scratch*` buffer: a live Lisp playground, starts in `lisp-interaction-mode`
- `M-x ielm`: a proper Emacs Lisp REPL
- `M-x describe-function` (`C-h f`): documentation for any function
- `M-x describe-variable` (`C-h v`): documentation for any variable
- `M-x describe-key` (`C-h k`): what a key binding does
- `M-x apropos` (`C-h a`): search for functions/variables by pattern

In Emacs key notation, `C-` means hold Control and `M-` means Meta
(often Alt, or press Escape first). `M-x ielm RET` means open the command
prompt, type `ielm`, then press Return. A **buffer** is an editable text
container; a **window** displays a buffer. A buffer can exist without being
visible, so evaluating code need not change what a window displays.

### The _scratch_ Buffer

Think of it as Python's interactive interpreter but better. Type an expression and press `C-j` to evaluate it and insert the result, or `C-x C-e` to evaluate and show the result in the minibuffer.

```elisp
(+ 1 2 3)    ; press C-x C-e → shows 6 in minibuffer
             ; press C-j     → inserts 6 into buffer
```

### Package Management

`package.el` downloads and installs Emacs packages. `use-package` describes
when to load and how to configure one; `:ensure t` asks the package manager
to install it if necessary:

```elisp
;; In your init.el

;; Add MELPA repository
(require 'package)
(add-to-list 'package-archives
             '("melpa" . "https://melpa.org/packages/") t)
(package-initialize)

;; Install and configure a package
(use-package magit
  :ensure t
  :bind ("C-c g" . magit-status))
```

Python equivalent:

```python
# requirements.txt
# magit==1.0.0

# in your code
import magit
```

Read the declaration in three parts: `magit` is the package being configured,
`:ensure t` requests installation, and `:bind` assigns `magit-status` to the
key sequence `C-c g`. This is more like combining a dependency declaration
with startup configuration than a Python `import`. Adding an archive changes
where packages can be found; it does not download every package in it.

### File Structure

A typical Emacs Lisp file (`.el`) has this structure:

```elisp
;;; my-package.el --- Short description  -*- lexical-binding: t; -*-

;; Copyright (C) 2024  Your Name
;; Author: Your Name <you@example.com>
;; Version: 1.0.0
;; Package-Requires: ((emacs "29.1"))
;; Keywords: tools

;;; Commentary:
;; Longer description of what this package does.

;;; Code:

(require 'some-dependency)

;; ... your code here ...

(provide 'my-package)
;;; my-package.el ends here
```

Python equivalent:

```python
"""
Short description.

Longer description of what this module does.
"""

import some_dependency

# ... your code here ...
```

---

## 3. Basic Syntax

### Everything is an S-expression

The fundamental syntactic unit is the **symbolic expression** (sexp). It is either an atom (a single value) or a list enclosed in parentheses.

```elisp
42           ; atom: integer
3.14         ; atom: float
"hello"      ; atom: string
t            ; atom: true
nil          ; atom: false AND empty list
:keyword     ; atom: keyword symbol
'symbol      ; atom: quoted symbol
foo          ; atom: symbol (variable reference)

(+ 1 2)      ; list: function call
(if t 1 2)   ; list: special form
```

### Function calls

In Python: `function(arg1, arg2)`
In Emacs Lisp: `(function arg1 arg2)`

In a call, the function or operator goes first. Parenthesized data and
binding lists also use parentheses, but they are not function calls.

```python
# Python
print("hello")
len([1, 2, 3])
1 + 2 + 3
x = 5
if x > 3:
    print("big")
```

```elisp
;; Emacs Lisp
(message "hello")
(length '(1 2 3))
(+ 1 2 3)
(setq x 5)
(if (> x 3)
    (message "big"))
```

For an ordinary function call, Emacs evaluates argument expressions from
left to right, then passes their values to the function:

```elisp
(+ (* 2 3) (- 10 6))          ; → 10
```

First `(* 2 3)` produces `6`. Next `(- 10 6)` produces `4`. Finally `+`
receives those two numbers and returns `10`. A **special form**, such as
`if`, controls evaluation itself: it evaluates only the selected branch.
Otherwise an unused branch could still run code or signal an error.

### No operator precedence

Because every expression has explicit parentheses, there is no precedence to remember:

```python
# Python - need to know precedence
result = 2 + 3 * 4    # = 14, not 20
```

```elisp
;; Emacs Lisp - explicit grouping
(+ 2 (* 3 4))   ; = 14: multiply 3*4 first, then add 2
(* (+ 2 3) 4)   ; = 20: add 2+3 first, then multiply by 4
```

### Comments

```elisp
;; Double semicolon for top-level comments (most common)
; Single semicolon for inline or marginal comments
;;; Triple semicolon for section headers / file headers

(defun foo (x)
  ;; This comment explains the function body
  (* x 2))   ; inline comment

;;; Section: Utility Functions
;;; These are used throughout the package.
```

Python equivalent:

```python
# regular comment
x = 1  # inline comment
```

### Quoting

This has no direct Python equivalent. When Emacs sees a symbol, it tries to evaluate it (look up its value). Quoting prevents evaluation:

```elisp
foo          ; evaluates foo → its variable value
'foo         ; the symbol foo itself, not its value

(+ 1 2)      ; evaluates the expression → 3
'(+ 1 2)     ; the list (+ 1 2) as data, not evaluated
```

The Python string analogy explains the intent, but symbols and lists are
not strings. `'foo` is shorthand for `(quote foo)`: it returns a symbol
object, whereas `"foo"` returns three characters:

```python
# Python - strings are data, not evaluated
x = "foo"        # the string "foo"
x = foo          # the value of variable foo
```

```elisp
;; Emacs Lisp
(setq x 'foo)    ; the symbol foo
(setq x foo)     ; the value of variable foo
```

```elisp
(let ((amount 7))
  (list amount 'amount '(+ amount 1)))
; → (7 amount (+ amount 1))
```

`list` evaluates its three arguments. The first reads the variable and
becomes `7`; the second returns the name `amount`; the third returns an
unevaluated list. Choose quoting for fixed data such as mode names or
literal lists. Choose `(list ...)` when the elements must be computed:
`(list (+ 1 2) 4)` returns `(3 4)`, while `'((+ 1 2) 4)` keeps the addition
as data. Treat quoted lists as constants; build a fresh list before mutation.

---

## 4. Data Types

### Comparison Table

| Python              | Emacs Lisp            | Notes                            |
| ------------------- | --------------------- | -------------------------------- |
| `int`               | `integer`             | arbitrary precision via bignum   |
| `float`             | `float`               | IEEE 754 double                  |
| `str`               | `string`              | mutable in-place, unlike Python  |
| `bool` (True/False) | `t` / `nil`           | nil is also empty list           |
| `None`              | `nil`                 | same as false                    |
| `list`              | `list`                | linked list, not array           |
| `tuple`             | `vector`              | fixed-size, random access        |
| `dict`              | `hash-table` or alist | two different things             |
| `set`               | no built-in           | use hash-table                   |
| class instance      | record / EIEIO object |                                  |
| function            | function / closure    |                                  |
| `bytes`             | `string`              | strings can hold arbitrary bytes |

### Numbers

```elisp
42          ; integer
-7          ; negative integer
3.14        ; float
1.0e10      ; scientific notation
#b1010      ; binary → 10
#o17        ; octal  → 15
#xff        ; hex    → 255

(+ 1 2)     ; → 3
(- 10 3)    ; → 7
(* 4 5)     ; → 20
(/ 10 3)    ; → 3  (integer division when both args are integers)
(/ 10 3.0)  ; → 3.3333...
(% 10 3)    ; → 1  (modulo)
(expt 2 8)  ; → 256
(sqrt 16.0) ; → 4.0
(abs -5)    ; → 5
(max 1 2 3) ; → 3
(min 1 2 3) ; → 1
```

```python
# Python equivalents
10 // 3    # integer division
10 % 3     # modulo
2 ** 8     # exponentiation
```

### Booleans and nil

```elisp
t           ; true
nil         ; false (also: empty list, also: null)

;; IMPORTANT: anything that is not nil is true
;; 0, "", and 0.0 are true; '() is nil and therefore false.
(if 0   "yes" "no")   ; → "yes"  (unlike Python!)
(if ""  "yes" "no")   ; → "yes"  (unlike Python!)
(if nil "yes" "no")   ; → "no"

;; Only nil and () are false
(if '() "yes" "no")   ; → "no"  ('() is the same as nil)
```

```python
# Python - many things are falsy
bool(0)    # False
bool("")   # False
bool([])   # False
bool(None) # False
```

### Symbols

A **symbol** is a named object, used for names and labels. Reading an
ordinary symbol interns it: Emacs reuses the symbol with that name from its
symbol table. `make-symbol` can also create distinct, uninterned symbols
with the same printed name, so the uniqueness applies to interned symbols:

```elisp
'hello        ; the symbol hello
'my-function  ; symbols can contain hyphens (preferred over underscores)
'some/thing   ; can contain slashes
:keyword      ; keyword symbol — evaluates to itself

;; Symbols are used as:
;; - variable names
;; - function names
;; - keys in association lists
;; - enumeration values
;; - mode names

(symbolp 'foo)          ; → t
(symbol-name 'foo)      ; → "foo"  (convert to string)
(intern "foo")          ; → foo    (convert string to symbol)
```

Choose an equality test according to the question:

```elisp
(let ((left (list 1 2))
      (right (list 1 2)))
  (list (eq left right) (equal left right) (= 3 3.0)))
; → (nil t t)
```

`left` and `right` are different list objects, so `eq` gives `nil`.
`equal` walks their contents and finds the same elements, so it gives `t`.
`=` compares numbers and accepts the integer/float pair. Use `eq` for
interned symbol labels, `equal` for structured values, and `string=` for
strings. Do not use `eq` as general numeric equality.

### Strings

```elisp
"hello"                    ; basic string
"line1\nline2"             ; escape sequences work
"say \"hello\""            ; escaped quotes

;; String operations
(length "hello")            ; → 5
(concat "hello" " " "world") ; → "hello world"
(substring "hello" 1 3)     ; → "el"  (like Python's "hello"[1:3])
(upcase "hello")            ; → "HELLO"
(downcase "HELLO")          ; → "hello"
(string= "foo" "foo")       ; → t  (equality)
(string< "abc" "abd")       ; → t  (less than)
(string-match "lo" "hello") ; → 3  (like Python's re.search, returns position)
(replace-regexp-in-string "o" "0" "hello") ; → "hell0"

;; Format strings (like Python's str.format or f-strings)
(format "Hello, %s! You are %d years old." "Alice" 30)
; → "Hello, Alice! You are 30 years old."

;; Python equivalent:
;; f"Hello, {name}! You are {age} years old."
;; "Hello, {}! You are {} years old.".format(name, age)
```

Format specifiers:

```
%s  - any object (calls prin1-to-string or just inserts string)
%S  - any object, with quotes (prin1)
%d  - integer
%f  - float
%e  - scientific notation
%g  - shorter of %f and %e
%c  - character
```

---

## 5. Variables and Binding

### Global Variables

```python
# Python
x = 42
MY_CONSTANT = "hello"
```

```elisp
;; Emacs Lisp

;; setq: set a variable (creates it if needed, but bad practice globally)
(setq x 42)

;; defvar: declare a global variable with documentation
(defvar my-variable 42
  "Documentation string for my-variable.")

;; defconst: declare a constant (convention only, not enforced)
(defconst my-constant "hello"
  "Documentation for my-constant.")

;; defcustom: user-customizable variable (appears in M-x customize)
(defcustom my-setting t
  "Whether to enable my feature."
  :type 'boolean
  :group 'my-package)
```

`setq` contains a built-in quote for each variable name: `(setq x 42)`
assigns the value `42` to `x`, rather than looking up `x` first. Its lower
level relative `set` takes a computed symbol, so the comparable form is
`(set 'x 42)`. Both return the value assigned.

`defvar` initializes a variable only if it is not already bound, which
preserves user settings when a library is loaded again. `defconst`
reevaluates its initializer, but the constant status is a convention.
Variables declared with `defvar`, `defcustom`, or `defvar-local` are
**special variables**: their temporary `let` bindings remain dynamic even
in a file with lexical binding. This lets editor settings affect functions
called inside the temporary binding.

### Local Variables

```python
# Python - local variables in functions are automatic
def foo():
    x = 10  # local to foo
    return x
```

```elisp
;; Emacs Lisp - local variables require explicit let or let*

;; let: evaluate initializers in the outer environment, then bind names
(let ((x 10)
      (y 20))
  (+ x y))   ; → 30

;; let*: bindings happen sequentially (can reference earlier bindings)
(let* ((x 10)
       (y (* x 2)))   ; can use x here
  (+ x y))   ; → 30

;; Python equivalent of let*:
;; x = 10
;; y = x * 2
;; result = x + y
```

Common mistake from Python:

```elisp
;; WRONG: trying to reference x in the same let binding
(let ((x 10)
      (y (* x 2)))   ;; Uses an OUTER x if one exists; otherwise void-variable
  y)

;; RIGHT: use let*
(let* ((x 10)
       (y (* x 2)))
  y)   ; → 20
```

The shape is `(let ((name initializer) ...) body...)`. The outer pair of
parentheses groups the bindings; each inner pair names one variable and
its starting value. The body runs in that temporary scope and the last
body expression supplies the result:

```elisp
(let ((score 5))
  (list (let ((score 10)
              (doubled (* score 2)))
          (list score doubled))
        score))
; → ((10 10) 5)
```

The inner `let` computes `doubled` using the outer `score`, so it gets
`10`. It then binds its own `score` to `10`, returns `(10 10)`, and removes
those inner bindings. The outer `score` is still `5`. With `let*`, the
inner result would be `(10 20)` because the new binding exists before the
next initializer runs. Use `let*` when that dependency is intentional.

### Buffer-Local Variables

This has no Python equivalent. Variables can be **local to a specific buffer**:

```elisp
;; Declare a variable that can be buffer-local
(defvar-local my-mode-state nil
  "State variable local to each buffer.")

;; Or make any variable buffer-local in the current buffer
(make-local-variable 'some-variable)
(setq some-variable "local value")

;; permanent-local: survives major mode changes
(put 'my-variable 'permanent-local t)
```

A buffer-local variable has one value per buffer, rather than one per
function call. For example, different buffers can have different
`tab-width` values. `(setq-local tab-width 4)` changes that setting in the
current buffer; `(setq-default tab-width 8)` changes the default inherited
by buffers without a local value. Use lexical locals for a calculation and
buffer locals for state that should last as long as an editing context.

### Dynamic vs Lexical Binding Deep Dive

```elisp
;;; -*- lexical-binding: t; -*-

;; With lexical binding (modern, recommended):
(let* ((captured-number 10)
       (reader (lambda () captured-number)))
  (let ((captured-number 99))
    (funcall reader)))
; → 10, because the closure retains the original lexical binding

;; Without lexical binding (dynamic, old behavior):
;; reader would look up captured-number in active dynamic bindings at call time
;; It would see 99 during the inner let, rather than retain the outer 10
;; This leads to action-at-a-distance bugs
```

A **closure** is a function plus access to its surrounding lexical
bindings. The callback above keeps the binding created when it was
constructed, so the later binding of the same name does not replace it.
With dynamic binding, a function instead uses the currently active binding
when called. Lexical scope matters especially for callbacks that run after
the creating function has returned.

The file header selects lexical binding when Emacs loads or evaluates that
file. Pasting the header into an arbitrary existing REPL does not switch
that REPL's evaluation mode. For experiments, use a `.el` file with the
header, or pass `t` as the lexical environment to `(eval FORM t)`.

---

## 6. Functions

### Defining Functions

```python
def greet(name, greeting="Hello"):
    """Greet someone."""
    return f"{greeting}, {name}!"
```

```elisp
(defun greet (name &optional greeting)
  "Greet someone.
NAME is the person's name.
GREETING defaults to \"Hello\"."
  (format "%s, %s!"
          (or greeting "Hello")
          name))

(greet "Alice")           ; → "Hello, Alice!"
(greet "Bob" "Hi")        ; → "Hi, Bob!"
```

A function returns the value of its last body expression; it does not
need Python's `return`. For `(greet "Alice")`, `greeting` starts as `nil`,
`(or greeting "Hello")` chooses `"Hello"`, and `format` returns
`"Hello, Alice!"`. Passing `nil` explicitly also selects that fallback;
ordinary `&optional` parameters do not distinguish omitted from explicit
`nil` without additional bookkeeping. Use `cl-defun` when you need richer
parameter lists, including keyword arguments.

### Parameter Types

```elisp
;; Required parameters
(defun foo (a b c) ...)

;; Optional parameters
(defun foo (a &optional b c) ...)

;; Rest parameters (like *args in Python)
(defun foo (a &rest args) ...)
;; args will be a list of remaining arguments

;; Combined
(defun foo (a b &optional c &rest rest) ...)

;; Calling with apply (like Python's func(*args))
(apply #'+ '(1 2 3 4))    ; → 10
(apply #'+ 1 2 '(3 4))    ; → 10  (some args before the list)
```

### Anonymous Functions (Lambdas)

```python
# Python
square = lambda x: x * x
add = lambda x, y: x + y
```

```elisp
;; Emacs Lisp
(lambda (x) (* x x))
(lambda (x y) (+ x y))

;; Assign to a variable
(setq square (lambda (x) (* x x)))

;; Call it (function namespace requires funcall)
(funcall square 5)   ; → 25

;; A lambda expression already constructs a function (and a lexical closure).
;; The following function form is also valid, but #' is unnecessary here:
(setq square #'(lambda (x) (* x x)))
;; Do not quote a lambda with plain ': that prevents normal evaluation.
```

### Higher-Order Functions

```python
# Python
numbers = [1, 2, 3, 4, 5]
squares = list(map(lambda x: x**2, numbers))
evens = list(filter(lambda x: x % 2 == 0, numbers))
total = sum(numbers)
```

```elisp
;; Emacs Lisp
(require 'seq)
(require 'cl-lib)
(setq numbers '(1 2 3 4 5))

(mapcar (lambda (x) (* x x)) numbers)
; → (1 4 9 16 25)

(seq-filter (lambda (x) (= (% x 2) 0)) numbers)
; → (2 4)

(apply #'+ numbers)
; → 15

;; Also available:
(seq-map    #'function list)     ; like mapcar
(seq-reduce #'function list 0)  ; like functools.reduce
(seq-every-p #'cl-evenp '(2 4 6))  ; like all()
(seq-some   #'cl-oddp  '(1 2 3))   ; like any()
```

`mapcar` calls the function once for each element and collects each return
value. With the square function, `1` becomes `1`, `2` becomes `4`, and so
on, giving `(1 4 9 16 25)`. `seq-filter` instead keeps the original values
whose predicate returns non-`nil`. Neither operation updates `numbers`.
Use `dolist` when you want effects such as printing rather than a new list.

`apply` expands its final list into separate arguments:
`(apply #'+ 1 '(2 3))` calls `(+ 1 2 3)` and returns `6`. `funcall` keeps
its arguments separate already; `(funcall #'+ 1 2 3)` also returns `6`.

### Closures

```python
def make_adder(n):
    def adder(x):
        return x + n  # closes over n
    return adder

add5 = make_adder(5)
add5(3)  # → 8
```

```elisp
;;; -*- lexical-binding: t; -*-

(defun make-adder (n)
  (lambda (x) (+ x n)))   ; closes over n

(setq add5 (make-adder 5))
(funcall add5 3)   ; → 8
```

Without `lexical-binding: t`, the closure would not capture `n` and this would fail.

### The `#'` Function Reader Syntax

```elisp
;; These three are equivalent ways to refer to a named function:
(mapcar 'upcase '("hello" "world"))     ; quoted symbol (works but not ideal)
(mapcar #'upcase '("hello" "world"))    ; function shorthand (preferred)
(mapcar (function upcase) ...)          ; explicit function special form

;; Use #' when:
;; - passing named functions as arguments
;; - storing functions in variables
;; - anywhere you want the compiler to know it's a function reference

;; Use lambda when defining anonymous functions:
(mapcar (lambda (x) (* x 2)) '(1 2 3))
```

For a named function, both `'upcase` and `#'upcase` produce the symbol
`upcase`; `#'` expands to `(function upcase)` and tells the compiler that
this name is intended as a function reference. It does not call `upcase`.
An unquoted `upcase` in an argument position would try to read a variable.
For a lambda, `(function (lambda ...))` preserves its interpretation as
function code, including lexical capture. A plain `(lambda ...)` already
has that behavior in modern Emacs Lisp.

---

## 7. Control Flow

### If / Cond

```python
# Python
if x > 0:
    print("positive")
elif x < 0:
    print("negative")
else:
    print("zero")
```

```elisp
;; if: only two branches
(if (> x 0)
    (message "positive")
  (message "not positive"))   ; else branch

;; if has one condition and one then form, followed by zero or more else forms.
;; If false, all else forms run in order; the last supplies the result.

;; cond: multiple branches (like if/elif/else)
(cond
 ((> x 0) (message "positive"))
 ((< x 0) (message "negative"))
 (t        (message "zero")))   ; t is the else/default

;; when: if without else (returns nil if condition is false)
(when (> x 0)
  (message "positive")
  (do-something-else))   ; can have multiple forms in body

;; unless: inverted when
(unless (= x 0)
  (message "not zero"))
```

`if`, `cond`, `when`, and `unless` are expressions that return values:

```elisp
(let ((score -2))
  (cond ((> score 0) "positive")
        ((< score 0) "negative")
        (t "zero")))
; → "negative"
```

`cond` tests clauses from top to bottom. The first condition gives `nil`;
the second gives `t`, so its body returns `"negative"` and evaluation
stops before the default clause. Choose `if` for two outcomes and `cond`
for several. `and` and `or` also stop early and return an operand value:
`(or nil "fallback")` returns `"fallback"`, not merely `t`.

### Progn (Sequencing)

In Python, a function body can have multiple statements. In Emacs Lisp, most forms take a single expression. `progn` sequences multiple expressions:

```python
def foo():
    print("first")
    print("second")
    return 42
```

```elisp
(defun foo ()
  ;; defun body is implicitly a progn
  (message "first")
  (message "second")
  42)

;; But if branch only takes one form, so use progn:
(if condition
    (progn
      (do-thing-1)
      (do-thing-2))
  (do-else))

;; when and unless implicitly include progn:
(when condition
  (do-thing-1)    ; multiple forms allowed
  (do-thing-2))
```

### Loops

```python
# Python
for i in range(5):
    print(i)

for item in my_list:
    print(item)

i = 0
while i < 10:
    print(i)
    i += 1
```

```elisp
;; dotimes: like range(n)
(dotimes (i 5)
  (message "%d" i))   ; prints 0 1 2 3 4

;; dolist: like for item in list
(dolist (item '(a b c))
  (message "%s" item))

;; while: explicit while loop
(let ((i 0))
  (while (< i 10)
    (message "%d" i)
    (setq i (1+ i))))

;; cl-loop: powerful loop macro (like Python's itertools + for in one)
(require 'cl-lib)
(cl-loop for i from 0 to 9
         do (message "%d" i))

(cl-loop for x in '(1 2 3 4 5)
         when (> x 2)
         collect (* x x))
; → (9 16 25)

;; Named return value from dolist
(let ((result nil))
  (dolist (x '(1 2 3 4 5) result)   ; result is the return value
    (push (* x x) result)))
; → (25 16 9 4 1)  (reversed because of push)
```

`dotimes` and `dolist` normally return `nil`; their optional result form
is evaluated after the loop. `push` both prepends a value and updates the
variable: `(push 4 result)` acts like `(setq result (cons 4 result))`.
Starting from `nil`, pushing `1`, then `4`, then `9` gives `(9 4 1)`.
That explains the reversed order above.

Read `cl-loop` as a small language implemented by a macro: `for x in`
selects each input, `when` filters it, and `collect` builds a list of the
following expression's values. For `(1 2 3)`, filtering `x > 1` and
collecting `x*x` gives `(4 9)`. Use it when spelling out several loops and
accumulators would hide the purpose.

### Pattern Matching with pcase

This is like Python's `match` statement (Python 3.10+):

```python
# Python 3.10+
match command:
    case "quit":
        quit_game()
    case "go" if direction in valid_directions:
        go(direction)
    case ["go", direction]:
        go(direction)
    case _:
        print("unknown command")
```

```elisp
;; Emacs Lisp pcase
(pcase command
  ("quit"
   (quit-game))
  ((pred stringp)
   (message "got a string: %s" command))
  (`(go ,direction)           ; pattern matching on lists
   (go direction))
  ((and (pred numberp) x)     ; bind and test
   (message "got number %d" x))
  (_
   (message "unknown command")))

;; pcase-let: destructuring bind
(pcase-let ((`(,a ,b ,c) '(1 2 3)))
  (+ a b c))   ; → 6

;; seq-let: simpler destructuring
(seq-let (a b c) '(1 2 3)
  (+ a b c))   ; → 6
```

In a `pcase` backquote pattern, fixed parts must match and comma-prefixed
names receive the matching data. In `` `(go ,direction) ``, `go` is the
literal symbol and `direction` is a new local variable:

```elisp
(pcase '(go north)
  (`(go ,direction) (symbol-name direction))
  (_ "unknown"))
; → "north"
```

The list has two elements, the first is `go`, and the second binds
`direction` to `north`. `symbol-name` then returns `"north"`. `_` ignores
any value and is the fallback. The similar notation in a backquote
*expression* builds data; here `pcase` interprets it as a matching rule.
Use `pcase-let` when the shape is known, and `pcase` when it can vary.

---

## 8. Lists and Sequences

Lists are the fundamental data structure in Lisp. Unlike Python lists (arrays), Lisp lists are **linked lists**.

### Basic List Operations

```python
# Python
lst = [1, 2, 3, 4, 5]
lst[0]          # first element
lst[1:]         # all but first
lst.append(6)   # add to end (mutates)
[0] + lst       # add to front (new list)
len(lst)        # length
1 in lst        # membership
```

```elisp
;; Emacs Lisp
(setq lst '(1 2 3 4 5))

(car lst)             ; → 1       first element (like lst[0])
(cdr lst)             ; → (2 3 4 5) rest of list (like lst[1:])
(cadr lst)            ; → 2       second element (car of cdr)
(caddr lst)           ; → 3       third element
(nth 2 lst)           ; → 3       nth element (0-indexed)

(cons 0 lst)          ; → (0 1 2 3 4 5)  prepend (new list)
(append lst '(6))     ; → (1 2 3 4 5 6)  append (new list)

(length lst)          ; → 5
(member 3 lst)        ; → (3 4 5)  truthy if 3 is in lst (returns tail)
(memq 3 lst)          ; like member but uses eq for comparison

;; car/cdr shorthand: up to 4 levels
;; c[ad]+r where a=car, d=cdr
(cadr '(1 2 3))       ; → 2    (car (cdr '(1 2 3)))
(cddr '(1 2 3))       ; → (3)  (cdr (cdr '(1 2 3)))
(caddr '(1 2 3))      ; → 3    (car (cdr (cdr '(1 2 3))))
```

A **cons cell** holds two slots: `car` for an element and `cdr` for the
next cell. `(list 1 2)` has the structure `(cons 1 (cons 2 nil))`.
`cdr` therefore returns a shared tail, rather than Python's copied slice:

```elisp
(let* ((original (list 1 2 3))
       (tail (cdr original)))
  (setcar tail 99)
  original)
; → (1 99 3)
```

`tail` points at the cell holding `2`; changing that cell changes what
`original` sees. Use `copy-sequence` for a separate top-level list before
mutating it; nested mutable elements still need their own copies.
Repeated `nth` access walks cells from the front, so choose a vector for
frequent access by index.

### Building Lists

```python
# Python
result = []
for i in range(5):
    result.append(i * 2)
```

```elisp
;; Common pattern: push then nreverse
(let ((result nil))
  (dotimes (i 5)
    (push (* i 2) result))   ; push adds to front
  (nreverse result))         ; reverse to restore order
; → (0 2 4 6 8)

;; Or use mapcar for transformations
(mapcar (lambda (i) (* i 2)) '(0 1 2 3 4))
; → (0 2 4 6 8)

;; list: create a list from arguments
(list 1 2 3)     ; → (1 2 3)
(list 'a 'b 'c)  ; → (a b c)
```

### Destructive Operations

```elisp
;; nreverse rewires existing list cells; keep its returned new head.
(setq x (list 1 2 3))
(setq x (nreverse x))   ; → (3 2 1), and x now names that list

;; setcar / setcdr: mutate fresh list cells, never quoted constants.
(setq x (list 1 2 3))
(setcar x 99)     ; → 99, x is now (99 2 3)
(setcdr x '(a b)) ; → (a b), x is now (99 a b)
```

`nreverse` changes the links between cells, but a variable is still pointing
at the cell it previously held. Without assigning the return value, that
variable can end up pointing at the last cell of the reversed list. It is
not garbage; it is the wrong starting point for traversing the full result.
Use `reverse` for a new list when other code must retain the original links.
Likewise, `append` copies the earlier list spines but shares its final
argument; a new outer list is not necessarily a deep copy.

### seq Library (Modern, Recommended)

The `seq` library provides Python-like sequence operations that work on lists, vectors, and strings:

```elisp
(require 'seq)

(seq-length '(1 2 3))          ; → 3
(seq-elt '(a b c) 1)           ; → b
(seq-first '(1 2 3))           ; → 1
(seq-rest '(1 2 3))            ; → (2 3)
(seq-take '(1 2 3 4 5) 3)      ; → (1 2 3)  like lst[:3]
(seq-drop '(1 2 3 4 5) 2)      ; → (3 4 5)  like lst[2:]
(seq-subseq '(1 2 3 4 5) 1 3)  ; → (2 3)    like lst[1:3]
(seq-reverse '(1 2 3))         ; → (3 2 1)
(seq-sort #'< '(3 1 2))        ; → (1 2 3)
(seq-contains-p '(1 2 3) 2)    ; → non-nil (membership predicate)
(seq-position '(a b c) 'b)     ; → 1
(seq-count #'cl-oddp '(1 2 3 4 5)); → 3  count matching elements
(seq-uniq '(1 2 1 3 2))        ; → (1 2 3)  remove duplicates
(seq-concatenate 'list '(1 2) '(3 4)) ; → (1 2 3 4)
```

### Vectors

Vectors are like Python tuples or lists but with O(1) random access:

```elisp
[1 2 3 4 5]         ; literal vector

(vector 1 2 3)      ; create vector
(make-vector 5 0)   ; vector of 5 zeros: [0 0 0 0 0]

(aref [a b c] 1)    ; → b  (array reference)
(aset v 1 'x)       ; mutate element (like v[1] = 'x')
(length [a b c])    ; → 3
(vconcat [1 2] [3 4]) ; → [1 2 3 4]  concatenate vectors
```

`[a b c]` is a self-evaluating vector literal: its symbols are stored as
data. `(vector a b c)` instead evaluates the three variables first, just
as `list` evaluates its arguments. Vectors have fixed length but mutable
elements, so the Python tuple analogy describes their size, not immutability.

---

## 9. Hash Tables and Association Lists

### Association Lists (alists)

Alists are lists of `(key . value)` pairs. They are simple but O(n) for lookup. Used extensively in Emacs Lisp.

```python
# Python dict (sort of)
d = {"name": "Alice", "age": 30}
d["name"]   # "Alice"
```

```elisp
;; Association list
(setq person (list (cons 'name "Alice")
                   (cons 'age 30)
                   (cons 'city "NYC")))

;; Lookup
(assoc 'name person)        ; → (name . "Alice")  returns the pair
(cdr (assoc 'name person))  ; → "Alice"           just the value
(alist-get 'name person)    ; → "Alice"           convenience function

;; assoc uses equal for comparison
;; assq uses eq (faster, for symbols and integers)
(assq 'age person)          ; → (age . 30)

;; Add/update (alists are typically prepended, shadowing old keys)
(push '(email . "alice@example.com") person)
;; Now person has email at front, and looking up email finds it first

;; alist-get with default
(alist-get 'missing person nil)    ; → nil (default)
(alist-get 'missing person 'none)  ; → none

;; Remove a key
(setq person (assoc-delete-all 'city person))

;; setf with alist-get (gv.el setter)
(setf (alist-get 'age person) 31)  ; update age to 31
```

The dot means the cell's `cdr` is the value itself. `(name . "Alice")`
is `(cons 'name "Alice")`, whereas `(name "Alice")` has a one-element
list as its `cdr`. Thus `assoc` finds the pair and `cdr` extracts the
string in two steps. Use alists for small configurations, especially when
order or duplicate keys are useful. `alist-get` defaults to identity-style
key comparison; for string keys, supply `#'equal` as its test function.

### Hash Tables

For O(1) lookup. Like Python dicts:

```python
# Python
d = {}
d["key"] = "value"
d.get("key", "default")
"key" in d
del d["key"]
for k, v in d.items():
    print(k, v)
```

```elisp
;; Create
(setq h (make-hash-table :test 'equal))  ; equal compares by value
;; other :test options: eq (by identity), eql (numbers and symbols)

;; Set
(puthash "key" "value" h)
(puthash 'symbol-key 42 h)

;; Get
(gethash "key" h)           ; → "value"
(gethash "missing" h)       ; → nil
(gethash "missing" h 'none) ; → none (default value)

;; A nil value is valid, so plain gethash is not a membership test.
(let ((missing (make-symbol "missing")))
  (not (eq (gethash "key" h missing) missing))) ; → t

;; Delete
(remhash "key" h)

;; Iterate
(maphash (lambda (key value)
           (message "%s → %s" key value))
         h)

;; Size
(hash-table-count h)

;; :test options explained:
;; 'eq    - same object (use for symbols, integers)
;; 'eql   - same value for numbers, same object otherwise
;; 'equal - same value (deep equality, use for strings)
```

Hash tables choose how to compare keys at construction. With `equal`, two
separately constructed strings with the same characters address one entry.
With `eq`, they may be treated as different keys. For the membership test,
the fresh `missing` symbol cannot be a value previously stored in this
table. An absent key returns that marker; a present key returns its stored
value, even if that value is `nil`. Choose a hash table for repeated lookup
in a growing collection; do not rely on its iteration order.

---

## 10. Strings

### String Operations Reference

```python
s = "Hello, World!"
len(s)                  # 13
s.upper()               # "HELLO, WORLD!"
s.lower()               # "hello, world!"
s[7:12]                 # "World"
s.split(", ")           # ["Hello", "World!"]
", ".join(["a", "b"])   # "a, b"
s.strip()               # remove whitespace
s.startswith("Hello")   # True
s.endswith("!")         # True
s.replace("o", "0")     # "Hell0, W0rld!"
"World" in s            # True
```

```elisp
(setq s "Hello, World!")

(length s)                          ; → 13
(upcase s)                          ; → "HELLO, WORLD!"
(downcase s)                        ; → "hello, world!"
(substring s 7 12)                  ; → "World"
(split-string s ", ")               ; → ("Hello" "World!")
(mapconcat #'identity '("a" "b") ", ") ; → "a, b"
(string-trim s)                     ; → remove whitespace
(string-prefix-p "Hello" s)         ; → t
(string-suffix-p "!" s)             ; → t
(replace-regexp-in-string "o" "0" s); → "Hell0, W0rld!"
(string-match-p "World" s)          ; → truthy (position)
(string-search "World" s)           ; → 7 (position, Emacs 28+)
```

Load `(require 'subr-x)` for utilities such as `string-trim`. `mapconcat`
transforms each element, then joins the resulting strings: `identity`
returns each input unchanged, so `(mapconcat #'identity '("a" "b") ", ")`
joins `"a"` and `"b"` with `", "`, giving `"a, b"`.

Positions are numeric, and a successful search can return `0`. This works
in an Emacs Lisp condition because `0` is true. Use `string-search` for
literal text, and `string-match-p` for a regular expression when you need
only the existence or start position of a match.

### Regular Expressions

Emacs uses its own regex syntax (not PCRE):

```
.       any char
*       zero or more (greedy)
+       one or more (greedy)
?       zero or one
^       start of string/line
$       end of string/line
[abc]   character class
[^abc]  negated class
\(  \)  grouping (note: backslash required!)
\|      alternation
\w      word character
\b      word boundary
```

```elisp
;; Test if string matches regex
(string-match "hel+o" "hello")        ; → 0 (match start position)
(string-match "hel+o" "goodbye")      ; → nil (no match)
(string-match-p "hel+o" "hello")      ; → 0 (doesn't modify match data)

;; Extract groups
(string-match "\\(\\w+\\), \\(\\w+\\)" "Smith, John")
(match-string 1 "Smith, John")  ; → "Smith"
(match-string 2 "Smith, John")  ; → "John"

;; Replace
(replace-regexp-in-string "\\b\\w" #'upcase "hello world")
; → "Hello World"  (capitalize first letter of each word)

;; Split on regex
(split-string "a  b  c" "\\s-+")   ; → ("a" "b" "c")
```

There are two readers involved in a regexp string: the Lisp string reader
and the regexp engine. Source `"\\(ab\\)"` becomes regexp `\(ab\)` after
Lisp removes one layer of backslashes; the regexp engine then treats the
parentheses as a capture group. `(rx (group "ab"))` is an alternative that
lets Emacs construct the regexp from a readable form.

`string-match` records **match data**, the start and end of each group.
Read `(match-string 1 original-string)` immediately after a successful
match, since another search can replace that data. Wrap helper searches
in `save-match-data` when callers must keep their own match information.
A failed match returns `nil`; do not then read groups from an older match.

### String Formatting

```elisp
;; format is like Python's % formatting or str.format()
(format "Name: %s, Age: %d" "Alice" 30)
; → "Name: Alice, Age: 30"

;; message also formats but prints to echo area
(message "Processing %d of %d items..." current total)

;; prin1-to-string: convert any Lisp object to string
(prin1-to-string '(1 2 3))    ; → "(1 2 3)"
(prin1-to-string "hello")     ; → "\"hello\""  (with quotes)

;; princ-to-string: like prin1 but without quotes for strings
(with-output-to-string
  (princ "hello"))             ; → "hello"

;; number-to-string / string-to-number
(number-to-string 42)         ; → "42"
(string-to-number "42")       ; → 42
(string-to-number "3.14")     ; → 3.14
(string-to-number "ff" 16)    ; → 255
```

---

## 11. Macros

A **macro** is a function used by the evaluator or compiler to generate
code from unevaluated arguments. Reading text first creates Lisp objects;
macro expansion is a later step. A macro returns another expression, which
is then evaluated or compiled. Python decorators receive function objects;
macros instead receive the code forms supplied at their call site.

### Why Macros?

In Python, you cannot define new syntax or new control structures. In Emacs Lisp you can.

```python
# Python - you cannot define something like this yourself:
with open("file") as f:
    data = f.read()
# 'with' is baked into the language
```

```elisp
;; Emacs Lisp - you CAN define new control structures:
(defmacro with-resource (binding &rest body)
  "Execute BODY with resource BINDING, cleaning up after."
  `(let ((,(car binding) ,(cadr binding)))
     (unwind-protect
         (progn ,@body)
       (cleanup-resource ,(car binding)))))

;; Now you can use it like a built-in:
(with-resource (r (acquire-resource))
  (use-resource r)
  (more-work r))
```

`acquire-resource`, `use-resource`, and `cleanup-resource` stand for
application-specific functions in this sketch. For the shown call, the
macro generates a `let` binding named `r`, runs the body, then cleans up
`r`, even if the body signals an error. The explicit variable in
`(r EXPRESSION)` is why the body can refer to `r`.

An ordinary function could not accept arbitrary body forms with this
evaluation order: its arguments would already have run before it could
acquire the resource. Prefer a function when evaluated argument values
are sufficient; choose a macro to control when code runs or introduce a
binding that the caller's body uses.

### The Backquote Template

Backquote (`` ` ``) is to macros what f-strings are to Python strings — it creates a template with interpolation:

```python
# Python f-string
name = "Alice"
f"Hello, {name}!"   # → "Hello, Alice!"
```

```elisp
;; Emacs Lisp backquote
(setq name "Alice")
`(hello ,name)      ; → (hello "Alice")   , inserts one value
`(1 2 ,@'(3 4) 5)  ; → (1 2 3 4 5)       ,@ splices in a list
```

Comma inserts **one object**; comma-at inserts each element of a list as a
separate element:

```elisp
(let ((values '(2 3)))
  (list `(1 ,values 4)
        `(1 ,@values 4)))
; → ((1 (2 3) 4) (1 2 3 4))
```

The first template keeps `(2 3)` as one nested list; the second spreads
its two elements into the surrounding list. In a macro, `,@body` places
the caller's separate body expressions inside a generated `progn`. This
builds syntax; those body expressions run when the expanded code runs.

### Simple Macro Examples

```elisp
;; swap: like Python's a, b = b, a
(defmacro swap (a b)
  "Swap the values of variables A and B."
  `(let ((tmp ,a))
     (setq ,a ,b)
     (setq ,b tmp)))

(let ((x 1) (y 2))
  (swap x y)
  (list x y))   ; → (2 1)

;; A teaching macro: loop while an expression is true, binding its value.
;; Prefix the name so it does not replace Emacs's built-in while-let macro.
(defmacro guide-while-let (binding &rest body)
  (declare (indent 1))
  `(let ((,(car binding) ,(cadr binding)))
     (while ,(car binding)
       ,@body
       (setq ,(car binding) ,(cadr binding)))))
```

### Checking Macro Expansion

```elisp
;; Use macroexpand to see what a macro generates
(macroexpand '(when (> x 0)
                (message "positive")
                (do-thing)))
; → (if (> x 0) (progn (message "positive") (do-thing)))

;; macroexpand-all expands nested macros too
(macroexpand-all '(when (> x 0)
                    (when (< x 10) (message "in range"))))
```

### Macro Hygiene

A common macro pitfall is **variable capture** — the macro accidentally uses a variable name from the calling context:

```elisp
;; BAD: uses 'tmp' which might clash with caller's 'tmp'
(defmacro bad-swap (a b)
  `(let ((tmp ,a))
     (setq ,a ,b)
     (setq ,b tmp)))

;; GOOD: make-symbol creates an uninterned symbol that cannot capture a caller name
(defmacro good-swap (a b)
  (let ((tmp (make-symbol "tmp")))
    `(let ((,tmp ,a))
       (setq ,a ,b)
       (setq ,b ,tmp))))
```

For `(good-swap x y)`, expansion creates a fresh temporary symbol, stores
`x`'s old value there, sets `x` to `y`, and sets `y` to the saved value.
Starting with `x=1` and `y=2`, those assignments produce `x=2`, `y=1`.
A caller variable also printed as `tmp` cannot be the same symbol, so it
cannot be captured. This macro accepts variable names; supporting places
like `(aref vector index)` requires handling their evaluation carefully.
The built-in `cl-rotatef` already supports generalized places.

---

## 12. Error Handling

### Basic Error Handling

```python
try:
    result = risky_operation()
except ValueError as e:
    print(f"Value error: {e}")
except (TypeError, RuntimeError) as e:
    print(f"Other error: {e}")
else:
    print("Success!")
finally:
    cleanup()
```

```elisp
;; condition-case is the try/except equivalent
(condition-case err
    (risky-operation)           ; protected form
  (file-error                   ; specific handlers must come first
   (message "File error: %s" (cadr err)))
  (error                        ; catch remaining errors
   (message "Error: %s" (error-message-string err))))

;; With multiple handlers:
(condition-case err
    (progn
      (do-thing-1)
      (do-thing-2))
  (wrong-type-argument
   (message "Wrong type: %s" err))
  (error
   (message "General error: %s" (error-message-string err))))

;; unwind-protect is the try/finally equivalent
(unwind-protect
    (risky-operation)           ; protected form
  (cleanup))                    ; always runs (like finally)

;; Combined:
(condition-case err
    (unwind-protect
        (risky-operation)
      (cleanup))                ; always runs
  (error
   (handle-error err)))         ; runs on error
```

The protected expression's value is returned on success. On failure,
`condition-case` chooses the first matching handler and returns that
handler's last value:

```elisp
(condition-case problem
    (/ 1 0)
  (arith-error (list 'failed (car problem))))
; → (failed arith-error)
```

Division signals `arith-error`; `problem` becomes an error description
whose first element is the condition symbol. The handler builds the
result list instead of resuming the failed division. `unwind-protect`
runs cleanup regardless of the outcome and normally preserves the
protected expression's value. Use it for restoring state and releasing
resources; use `condition-case` only where you can meaningfully recover.

### Signaling Errors

```python
raise ValueError("something went wrong")
raise RuntimeError("bad state")
```

```elisp
(error "Something went wrong: %s" details)  ; like raise Exception(...)
(user-error "Invalid input: %s" input)       ; user-facing error (no debug)

;; signal: like raise with a specific error type
(signal 'wrong-type-argument (list 'stringp value))
(signal 'file-error (list "Cannot open file" filename))

;; Define custom error type:
(define-error 'my-error "My custom error" 'error)
(signal 'my-error '("specific message"))
```

### Common Error Types

```
error              base error type
wrong-type-argument  passed wrong type
wrong-number-of-arguments  wrong arg count
void-variable      unbound variable
void-function      undefined function
args-out-of-range  index out of bounds
file-error         file operation failed
search-failed      regexp search failed
user-error         user-facing (no backtrace)
```

---

## 13. Object System

### EIEIO (Enhanced Implementation of Emacs Interpreted Objects)

EIEIO is Emacs's CLOS-like object system. Think of it as Python's classes but with multiple inheritance done via method specialization.

```python
class Animal:
    def __init__(self, name, sound):
        self.name = name
        self.sound = sound

    def speak(self):
        return f"{self.name} says {self.sound}"

class Dog(Animal):
    def __init__(self, name):
        super().__init__(name, "woof")

    def fetch(self):
        return f"{self.name} fetches!"
```

```elisp
(require 'eieio)

(defclass animal ()
  ((name  :initarg :name  :accessor animal-name)
   (sound :initarg :sound :accessor animal-sound))
  "An animal.")

(cl-defmethod speak ((a animal))
  (format "%s says %s" (animal-name a) (animal-sound a)))

(defclass dog (animal)
  ()
  "A dog.")

(cl-defmethod initialize-instance :after ((d dog) &rest _)
  (setf (animal-sound d) "woof"))

(cl-defmethod fetch ((d dog))
  (format "%s fetches!" (animal-name d)))

;; Usage
(setq rex (make-instance 'dog :name "Rex"))
(speak rex)   ; → "Rex says woof"
(fetch rex)   ; → "Rex fetches!"
```

`defclass animal ()` declares a class with no parent. Each slot specifies
`:initarg`, the keyword accepted by the constructor, and `:accessor`, a
function for reading that slot and a `setf` place for writing it.
`(cl-defmethod speak ((a animal)) ...)` specializes the method on the
class of argument `a`; call `(speak rex)`, not `(rex.speak)`.

Creating the dog first sets `name` from `:name "Rex"`. The `:after`
initialization method then sets `sound` to `"woof"`. `speak` reads both
slots and formats `"Rex says woof"`. Use EIEIO when method specialization
and inheritance help; plain records are often enough for storing data.

### Records (Simpler Alternative)

For simple data structures without methods, use `cl-defstruct`:

```python
from dataclasses import dataclass

@dataclass
class Point:
    x: float
    y: float

p = Point(1.0, 2.0)
p.x   # 1.0
```

```elisp
(cl-defstruct point
  x y)

(setq p (make-point :x 1.0 :y 2.0))
(point-x p)              ; → 1.0
(setf (point-y p) 3.0)   ; → 3.0 (mutation)
(point-p p)              ; → t   (type predicate)

;; Can add defaults and type metadata (:type is not general runtime validation):
(cl-defstruct (point (:constructor make-point (x y)))
  (x 0.0 :type float)
  (y 0.0 :type float))
```

`cl-defstruct` generates several functions for you: `make-point` constructs
a value, `point-x` reads a field, and `point-p` tests the record type.
`setf` uses the field accessor as an assignable location. The second
`point` definition is an alternative declaration with a positional
constructor, so use it instead of the first definition in a real file.
Require `cl-lib` before using these macros.

---

## 14. Buffers and Text

This is where Emacs Lisp truly diverges from Python. **Buffers are first-class objects** and most interesting operations work on them.

### Buffer Basics

```elisp
;; Create a buffer
(get-buffer-create "*my-buffer*")    ; get or create
(generate-new-buffer "*my-buffer*")  ; always creates new, unique name

;; Switch to a buffer
(with-current-buffer "*my-buffer*"
  ;; code here runs as if *my-buffer* is current
  (insert "hello\n"))

;; Get current buffer
(current-buffer)

;; Check if buffer exists
(get-buffer "*my-buffer*")   ; → buffer or nil

;; Kill (close) a buffer
(kill-buffer "*my-buffer*")

;; List all buffers
(buffer-list)
```

Most text functions use the **current buffer** implicitly, much as file
methods use a particular open file. `with-current-buffer` temporarily
selects that target for Lisp operations, then restores the previous
current buffer. It does not by itself display the target in a window.
Use `display-buffer` to show it; use `with-temp-buffer` for a private
scratch buffer that Emacs automatically kills after the body:

```elisp
(with-temp-buffer
  (insert "abc")
  (goto-char 2)
  (insert "X")
  (list (buffer-string) (point)))
; → ("aXbc" 3)
```

Positions count gaps between characters, starting at `1`. Inserting
`"abc"` leaves point at `4`; moving to `2` puts it between `a` and `b`.
Inserting `X` changes the text and advances point to `3`. The returned
string survives after the temporary buffer is killed.

### Writing to Buffers

```elisp
(with-current-buffer (get-buffer-create "*output*")
  (erase-buffer)                        ; clear buffer
  (insert "Line 1\n")                   ; insert at point
  (insert (format "Value: %d\n" 42))    ; with formatting
  (goto-char (point-min))               ; move to beginning
  (display-buffer (current-buffer)))    ; show it
```

### Reading from Buffers

```elisp
(with-current-buffer some-buffer
  ;; Get entire buffer contents
  (buffer-string)

  ;; Get region
  (buffer-substring (point-min) (point-max))

  ;; Get current line
  (thing-at-point 'line)

  ;; Get word at point
  (thing-at-point 'word)

  ;; Search forward
  (when (re-search-forward "pattern" nil t) ; t = no error on failure
    (match-string 0))                      ; read data only after success

  ;; Move around
  (goto-char (point-min))               ; beginning
  (goto-char (point-max))               ; end
  (forward-line 1)                      ; next line
  (beginning-of-line)
  (end-of-line)
  (forward-word 1))
```

### Point and Mark

The **point** is the cursor position (a number from 1 to `point-max`). The **mark** is a saved position used to define a region.

```elisp
(point)           ; current cursor position
(point-min)       ; minimum valid position (usually 1)
(point-max)       ; maximum valid position (= buffer size + 1)

(save-excursion   ; save and restore point
  (goto-char (point-min))
  (do-something))
;; point is back where it was after save-excursion
```

`save-excursion` saves the current buffer and point, then restores them
when its body exits, even after an error. It does not undo text edits.
For narrowed buffers, `point-min` and `point-max` bound the accessible
portion rather than necessarily the whole text. `save-restriction` is the
corresponding form for restoring narrowing. Choose these forms when a
helper must inspect or edit text without leaving the user's position or
accessible region changed.

### The Minibuffer (User Input)

```python
# Python
name = input("Enter your name: ")
choice = input(f"Enter choice ({'/'.join(options)}): ")
```

```elisp
;; Read a string
(read-string "Enter your name: ")

;; Read with completion
(completing-read "Choose: " '("option1" "option2" "option3"))

;; Read a file name
(read-file-name "Open file: ")

;; Read a number
(read-number "Enter a number: " 42)  ; 42 is default

;; Yes or no question
(yes-or-no-p "Are you sure? ")   ; requires "yes" or "no"
(y-or-n-p "Proceed? ")           ; accepts "y" or "n"
```

---

## 15. Processes and Async

### Synchronous Process Execution

```python
import subprocess
result = subprocess.run(["ls", "-la"], capture_output=True, text=True)
print(result.stdout)
```

```elisp
;; call-process: synchronous, like subprocess.run
(call-process "ls" nil t nil "-la")   ; output goes to current buffer

;; with output to string
(with-temp-buffer
  (call-process "ls" nil t nil "-la")
  (buffer-string))

;; process-lines: get output as list of lines
(process-lines "git" "log" "--oneline" "-5")
; → ("abc1234 first commit" "def5678 second commit" ...)

;; call-process-region: pipe buffer region to process
(call-process-region (point-min) (point-max)
                     "python3" nil t nil "-c" "import sys; print(sys.stdin.read().upper())")
```

`call-process` returns the process exit status, not its captured text.
In the temporary-buffer pattern, `t` sends output to that buffer and the
following `buffer-string` returns it. Program arguments are separate
strings, without shell expansion: `"*.el"` stays a literal argument.
Use a shell only when shell syntax is actually needed. Synchronous calls
block Emacs until completion, so keep them short in interactive commands.

### Asynchronous Process

```python
import subprocess
proc = subprocess.Popen(["long-running-command"],
                        stdout=subprocess.PIPE)
# ... do other things ...
output, _ = proc.communicate()
```

```elisp
;; make-process: async, like subprocess.Popen
(make-process
 :name    "my-process"
 :buffer  (get-buffer-create "*my-process-output*")
 :command '("long-running-command" "arg1" "arg2")
 :sentinel
 (lambda (proc status)
   (when (and (eq (process-status proc) 'exit)
              (= (process-exit-status proc) 0)
              (buffer-live-p (process-buffer proc)))
     (message "Process completed!")
     (with-current-buffer (process-buffer proc)
       (message "Received %d characters" (buffer-size)))))
 :filter
 (lambda (proc output)
   ;; OUTPUT is an arbitrary chunk, not necessarily one complete line.
   (when (buffer-live-p (process-buffer proc))
     (with-current-buffer (process-buffer proc)
       (save-excursion
         (goto-char (point-max))
         (insert output))))))

;; start-process: simpler async process
(start-process "my-proc" "*output*" "command" "arg1" "arg2")
```

A **filter** receives each chunk of process output; a **sentinel** receives
status-change notifications. A custom filter replaces the default output
insertion, which is why this one explicitly calls `insert`. Output
`"hello\n"` might arrive as `"he"` and `"llo\n"`; accumulate chunks before
parsing complete lines. The sentinel checks process state rather than
matching human-readable event text.

Callbacks run later, when Emacs handles events. Their current buffer need
not be the process buffer, and the user may have killed the output buffer,
so select it explicitly after checking `buffer-live-p`. Emacs timers and
process callbacks cooperate in the editor's event loop; a long Lisp
calculation can delay them. Use an external process for work that must
proceed independently of the editor.

### Timers

```python
import threading
timer = threading.Timer(5.0, my_function)
timer.start()
```

```elisp
;; run after delay
(run-with-timer 5.0 nil #'my-function)

;; repeat every N seconds
(run-with-timer 0 30 #'my-refresh-function)

;; cancel a timer
(setq my-timer (run-with-timer 5.0 nil #'foo))
(cancel-timer my-timer)

;; run when idle
(run-with-idle-timer 2.0 nil #'my-function)  ; after 2s of idleness
```

The arguments to `run-with-timer` are delay, repeat interval, function,
and then any callback arguments. `nil` means no repeat. The return value
is a timer object, which you keep if you need to cancel it.

```elisp
;; With lexical binding, each callback retains its own local message.
(let ((notice "ready"))
  (run-with-timer 0.1 nil
                  (lambda () (message "%s" notice))))
```

The `let` ends immediately, but the closure keeps `notice` available.
After at least 0.1 seconds, when Emacs processes timers, the callback
prints `ready`. The delay is not an exact scheduling guarantee. Passing
`#'message "%s" notice` as the function and arguments is a shorter choice
when all the callback needs is a fixed argument value.

---

## 16. Modules and Libraries

### Python Import vs Emacs Require

```python
# Python
import os
import os.path
from pathlib import Path
from functools import partial
```

```elisp
;; Emacs Lisp
(require 'cl-lib)         ; common lisp extensions (always useful)
(require 'seq)            ; sequence functions
(require 'subr-x)         ; extra string/list utilities
(require 'map)            ; map/alist/hash-table abstraction

;; Optional require (don't error if not available)
(require 'some-package nil t)    ; t = noerror

;; With autoloads (lazy loading — like Python's lazy import)
(autoload 'some-function "some-file" "Docstring." t)
;; some-function won't load until actually called
```

### Providing a Library

```python
# Python - nothing needed, module system is automatic
```

```elisp
;; At end of your .el file:
(provide 'my-library)

;; Other files can then:
(require 'my-library)
```

`provide` adds a symbol to Emacs's loaded **features**. `require` checks
that set first; if the feature is absent, it searches `load-path` for the
library and loads it. The file must then provide the requested feature.
There is no Python-style module object: definitions enter the shared
function and variable namespaces, so package prefixes prevent collisions.

`(require 'some-package nil t)` returns `nil` if it cannot find the
library; code that needs it should check that result. `autoload` installs
a function placeholder that knows which file to load on first call.
The final `t` says that the function is an interactive command, suitable
for invocation through `M-x`.

### cl-lib: Common Lisp Compatibility

`cl-lib` is essential. It provides many functions Python programmers expect:

```elisp
(require 'cl-lib)

;; cl-loop: powerful iteration
(cl-loop for i from 1 to 5 collect (* i i))
; → (1 4 9 16 25)

;; cl-remove-if / cl-remove-if-not (like filter)
(cl-remove-if #'cl-oddp '(1 2 3 4 5))     ; → (2 4)
(cl-remove-if-not #'cl-oddp '(1 2 3 4 5)) ; → (1 3 5)

;; cl-find-if (like next(filter(...)))
(cl-find-if #'cl-evenp '(1 3 5 6 7))      ; → 6

;; cl-position (like list.index())
(cl-position 'c '(a b c d))            ; → 2

;; cl-count-if
(cl-count-if #'cl-oddp '(1 2 3 4 5))      ; → 3

;; cl-sort can mutate its input; copy first to preserve the original
(cl-sort (copy-sequence '(3 1 4 1 5)) #'<)  ; → (1 1 3 4 5)

;; cl-reduce (like functools.reduce)
(cl-reduce #'+ '(1 2 3 4 5))           ; → 15
(cl-reduce #'max '(3 1 4 1 5))         ; → 5

;; cl-case (like case/switch/match)
(cl-case day
  (monday  (message "Start of week"))
  (friday  (message "End of week"))
  (t       (message "Midweek")))

;; cl-destructuring-bind (like tuple unpacking)
(cl-destructuring-bind (a b &rest rest) '(1 2 3 4 5)
  (list a b rest))   ; → (1 2 (3 4 5))
```

---

## 17. Testing

### ERT: Emacs Regression Testing

ERT is the built-in test framework. It's similar to Python's `unittest`:

```python
import unittest

class TestMyFunctions(unittest.TestCase):
    def test_addition(self):
        self.assertEqual(add(2, 3), 5)

    def test_greeting(self):
        self.assertEqual(greet("Alice"), "Hello, Alice!")

    def test_error(self):
        with self.assertRaises(ValueError):
            parse_number("not a number")

if __name__ == "__main__":
    unittest.main()
```

```elisp
(require 'ert)

(ert-deftest test-addition ()
  "Test that addition works."
  (should (= (+ 2 3) 5))
  (should-not (= (+ 2 3) 6)))

(ert-deftest test-greeting ()
  "Test greeting function."
  (should (string= (greet "Alice") "Hello, Alice!")))

(ert-deftest test-error ()
  "Test that errors are signaled correctly."
  (should-error (parse-number "not a number") :type 'error))

;; Run tests:
;; M-x ert RET t RET    (run all tests)
;; M-x ert-run-tests-interactively

;; In a running Emacs, M-x ert selects and runs tests.
;; CI can run ERT in a separate batch Emacs process.
```

`ert-deftest` registers a named test; it does not run the assertions when
the file is loaded. Running `test-addition` evaluates its body, and each
`should` records whether the expression returned non-`nil`.
`should-error` deliberately evaluates its form and fails if no matching
error occurs. The `parse-number` function above is an application-defined
example, not a built-in parser; supply it before running that test.
Use `with-temp-buffer` inside tests of editing behavior so the tests own
and clean up their text.

### Assertions Reference

```elisp
(should FORM)                    ; assert FORM is truthy
(should-not FORM)                ; assert FORM is nil
(should-error FORM)              ; assert FORM signals an error
(should-error FORM :type 'error-type)  ; assert specific error type

;; should checks truthiness; explicitly choose the equality predicate
(should (equal (my-func 1) '(1 2 3)))
(should (string= (my-string-func) "expected"))
(should (= (my-number-func) 42))
```

---

## 18. Common Patterns

### Reading a Pipeline with `thread-first` and `thread-last`

These built-in macros insert the previous result into the next call.
They do not create operating-system threads. `thread-last` inserts it as
that call's last argument, which fits `mapcar` and `seq-filter`:

```elisp
(require 'seq)
(require 'cl-lib)

(thread-last '(1 2 3)
  (seq-filter #'cl-oddp)
  (mapcar (lambda (n) (* n 10))))
; → (10 30)

;; The same calls, written without a pipeline:
(mapcar (lambda (n) (* n 10))
        (seq-filter #'cl-oddp '(1 2 3)))
; → (10 30)
```

First the input is `(1 2 3)`. Filtering odd numbers produces `(1 3)`;
mapping multiplication by ten then produces `(10 30)`. The macro changes
how the calls are written; it does not change their return values.

`thread-first` inserts the result as the first argument instead:

```elisp
(thread-first "abc"
  (substring 1)
  upcase)
; → "BC"

(upcase (substring "abc" 1))       ; → "BC", expanded equivalent
```

`substring` receives `"abc"` and `1`, yielding `"bc"`; `upcase` then
receives `"bc"` and yields `"BC"`. Choose the form that matches the
functions' argument positions, or use explicit intermediate `let*`
bindings when those positions vary. The names are `thread-first` and
`thread-last`; Clojure's `->` and `->>` are not core Emacs Lisp names.

### Advice (Monkey Patching)

Python allows monkey patching but it's ad hoc. Emacs Lisp has a formal advice system:

```python
# Python monkey patching
original_func = some_module.some_function
def patched_func(*args, **kwargs):
    print("before")
    result = original_func(*args, **kwargs)
    print("after")
    return result
some_module.some_function = patched_func
```

```elisp
;; around advice: most like Python monkey patching
(defun my-around-advice (orig-fn &rest args)
  "Advice that wraps orig-fn."
  (message "before")
  (let ((result (apply orig-fn args)))
    (message "after")
    result))

(advice-add 'some-function :around #'my-around-advice)

;; Remove advice
(advice-remove 'some-function #'my-around-advice)

;; before advice: runs before the function
(advice-add 'some-function :before
            (lambda (&rest _) (message "about to call")))

;; after advice: runs after success, receives the ORIGINAL ARGUMENTS
(advice-add 'some-function :after
            (lambda (&rest _) (message "just called")))

;; filter-args: modify arguments
(advice-add 'some-function :filter-args
            (lambda (args) (cons (1+ (car args)) (cdr args))))

;; filter-return: modify return value
(advice-add 'some-function :filter-return
            (lambda (result) (* result 2)))
```

`:around` advice receives the original function followed by its arguments.
For an original call `(some-function 2 3)`, `args` is `(2 3)`;
`(apply orig-fn args)` invokes that original call and stores its result.
The last expression returns that result so the advice preserves behavior.
Use `:filter-return` when you need the returned value: `:after` receives
the original call arguments and its own return value is ignored.
Prefer a documented hook when the package offers one; use advice for a
specific behavior that has no suitable extension hook.

### Hooks

Hooks are lists of functions called at specific times. Like Python's event system or signals:

```python
# Python equivalent concept:
on_open_handlers = []
def register_open_handler(fn):
    on_open_handlers.append(fn)

def open_file():
    # ... open the file ...
    for handler in on_open_handlers:
        handler()
```

```elisp
;; Add to a hook
(add-hook 'after-init-hook #'my-startup-function)
(add-hook 'before-save-hook #'delete-trailing-whitespace)
(add-hook 'python-mode-hook
          (lambda ()
            (setq indent-tabs-mode nil)
            (setq python-indent-offset 4)))

;; Remove from a hook
(remove-hook 'after-init-hook #'my-startup-function)

;; Run a hook manually
(run-hooks 'my-custom-hook)

;; Buffer-local hook (only applies to current buffer)
(add-hook 'some-hook #'my-function nil t)   ; final t = local

;; Hooks are just variables containing lists of functions
(setq my-hook nil)   ; create a hook variable
(defvar my-hook nil "Runs when something happens.")
(run-hooks 'my-hook) ; runs all functions in my-hook
```

A normal hook is a variable whose value is a list of zero-argument
functions. `(add-hook 'before-save-hook #'delete-trailing-whitespace)`
passes the hook's **name** and a function reference; Emacs later invokes
that function before saving. The final `t` in a buffer-local `add-hook`
limits the addition to the current buffer. Keep named functions when you
expect to remove them later, because `remove-hook` needs the same function
value that was registered.

### Property Lists (plists)

```elisp
;; A plist is a flat list of key-value pairs
(setq my-plist (list :name "Alice" :age 30 :city "NYC"))

(plist-get my-plist :name)          ; → "Alice"
(plist-put my-plist :age 31)        ; returns new plist
(setq my-plist (plist-put my-plist :email "alice@example.com"))

(plist-member my-plist :city)       ; → (:city "NYC")  or nil

;; Symbol property lists (stored on the symbol itself)
(put 'my-symbol 'my-property "value")
(get 'my-symbol 'my-property)       ; → "value"
```

`plist-get` scans alternating keys and values: in
`(:name "Alice" :age 30)`, `:name` pairs with the next element,
`"Alice"`. A missing key and a stored `nil` both produce `nil`;
`plist-member` tests presence by returning the tail starting at that key.
Always retain `plist-put`'s return value: it can reuse existing cells or
return a new head when adding a key. Use plists for small records with
keyword fields, alists for explicit pairs, and hash tables for many keys.

### Generalized Variables (setf)

`setf` allows setting "places" — not just variables but computed locations:

```python
# Python
lst[0] = 99
d["key"] = "new-value"
obj.attr = "new"
```

```elisp
;; setf works on many "places"
(setf (car my-list) 99)                    ; set first element
(setf (nth 2 my-list) 99)                  ; set nth element
(setf (aref my-vector 0) 99)              ; set vector element
(setf (gethash key my-hash) "new-value")  ; set hash table entry
(setf (alist-get key my-alist) "value")   ; set alist entry
(setf (point) 100)                         ; move point

;; You can define your own setf targets with gv-define-setter
```

`setf` is a macro that translates a readable access expression into the
corresponding update. `(setf (gethash key table) value)` expands to code
that updates that table entry; it does not assign to a temporary result
of `gethash`. `(setf (point) 100)` moves point through the supported
setter. Use `setq` for ordinary variable names and `setf` when the left
side describes a field, element, or other supported place.

---

## 19. Debugging

### Interactive Debugging

```elisp
;; Toggle debug on error (like Python's pdb.set_trace() but automatic)
(setq debug-on-error t)

;; Debug a specific function
(debug-on-entry 'my-function)
(cancel-debug-on-entry 'my-function)

;; Insert a breakpoint in code
(debug)   ; drops into debugger at this point
```

### The Debugger

When an unhandled error occurs with `debug-on-error` enabled, you enter the
ordinary Lisp debugger, displaying a backtrace. Edebug is a separate
stepping debugger that requires instrumenting source definitions:

```
Useful Lisp debugger commands:
  c  - continue (when continuation is possible)
  d  - step through the next expression
  e  - evaluate an expression in the selected frame
  q  - leave the debugger
  v  - show source for the selected frame
```

### Edebug: Stepping Debugger

```elisp
;; Instrument a function for stepping:
;; Place point inside defun and press: C-u C-M-x
;; Or: M-x edebug-defun

(defun my-function (x y)
  (let ((result (+ x y)))    ; pause here
    (* result 2)))            ; and here

;; Edebug key bindings while stepping:
;;   SPC  - step
;;   n    - next (step over)
;;   i    - step in
;;   o    - step out
;;   c    - continue
;;   G    - run to end
;;   e    - evaluate
;;   q    - quit
```

Use the ordinary debugger when an unexpected error needs a call stack.
Use Edebug when you need to watch a calculation develop expression by
expression. In `my-function` with arguments `2` and `3`, stepping first
shows `(+ x y)` become `5`, then `result` receive `5`, then `(* result 2)`
return `10`. Reevaluate the definition normally when finished to remove
instrumentation. Temporarily bind debugging variables around an operation
when possible, so troubleshooting does not permanently change the session.

### Printing Debug Output

```python
print(f"Debug: x = {x}")
import pprint
pprint.pprint(complex_object)
```

```elisp
;; message: print to echo area and *Messages* buffer
(message "Debug: x = %S" x)

;; prin1: print to *standard-output*
(prin1 complex-object)

;; pp: pretty-print
(require 'pp)
(pp complex-object)

;; In a buffer:
(with-current-buffer (get-buffer-create "*debug*")
  (goto-char (point-max))
  (insert (format "%S\n" complex-object)))
```

---

## 20. Style and Conventions

Emacs Lisp libraries share a running editor, so a package prefix is part
of making code coexist with other packages. `my-package-count` and
`other-package-count` name separate symbols even if both libraries count
items. A doubled separator such as `my-package--cache` communicates that
callers should treat the name as internal; it does not enforce access
control. Document public functions so callers know their inputs, return
values, and changes to buffers or other editor state.

### Naming Conventions

```elisp
;; Functions and variables use hyphen-separated-words (kebab-case)
;; NOT snake_case, NOT camelCase
(defun my-great-function (x) ...)
(defvar my-global-variable nil)

;; Package prefix to avoid name collisions
(defun kubed-list-pods () ...)     ; kubed- prefix
(defvar kubed--private-var nil)    ; kubed-- for package-private

;; Predicates end in -p
(defun my-thing-p (x) ...)        ; returns t or nil
(defun stringp (x) ...)           ; built-in example

;; Destructive built-ins often start with n- or use verbs such as setcar.
;; A trailing ! is not the usual Emacs Lisp convention.

;; Constants normally use the same package prefix as other definitions.
(defconst my-package-limit 42)
```

### Docstrings

```elisp
(defun my-function (arg1 arg2 &optional arg3)
  "Short summary on first line.  End with period.

Longer description on subsequent paragraphs.  ARG1 should be a string.
ARG2 is a number.  Optional ARG3 defaults to nil.

Returns a list of results.

See also `other-function' and `another-function'."
  ...)

;; Conventions:
;; - First line: one complete sentence ending with period
;; - Arguments mentioned in UPPER CASE
;; - References to other functions in `backtick-quotes'
;; - Blank line between paragraphs
```

### When to Use What

```
Use defvar for:     global state that changes
Use defconst for:   values that shouldn't change
Use defcustom for:  user settings

Use let for:        temporary local bindings
Use let* for:       sequential local bindings

Use mapcar for:     transform every element
Use seq-filter for: keep elements matching predicate
Use dolist for:     side effects on each element
Use cl-loop for:    complex iteration

Use alist for:      small, ordered lists of key/value pairs
Use hash-table for: large lookup tables

Use condition-case for:  catching errors
Use unwind-protect for:  cleanup/finally
```

### The Lisp Style Aesthetic

```elisp
;; GOOD: closing parens at end of last line (NOT on their own line)
(defun foo (x)
  (if (> x 0)
      (progn
        (message "positive")
        (* x 2))
    0))

;; BAD: allman-style (don't do this)
(defun foo (x)
  (if (> x 0)
      (progn
        (message "positive")
        (* x 2)
      )
    0
  )
)

;; GOOD: indent consistently with 2 spaces
;; GOOD: align continuation arguments
(some-function arg1
               arg2
               arg3)

;; GOOD: blank line between top-level definitions
(defvar x 1)

(defun foo () ...)

(defun bar () ...)
```

---

## Quick Reference Card

### Python → Emacs Lisp Cheat Sheet

| Python                     | Emacs Lisp                           |
| -------------------------- | ------------------------------------ |
| `x = 5`                    | `(setq x 5)`                         |
| `x = y = 0`                | `(setq x 0 y 0)`                     |
| `def f(x): return x*2`     | `(defun f (x) (* x 2))`              |
| `lambda x: x*2`            | `(lambda (x) (* x 2))`               |
| `f(x)`                     | `(f x)`                              |
| `fn_var(x)`                | `(funcall fn-var x)`                 |
| `f(*args)`                 | `(apply #'f args)`                   |
| `if a: b else: c`          | `(if a b c)`                         |
| `a and b`                  | `(and a b)`                          |
| `a or b`                   | `(or a b)`                           |
| `not a`                    | `(not a)`                            |
| `a == b`                   | `(equal a b)`                        |
| `a is b`                   | `(eq a b)`                           |
| `print(x)`                 | `(message "%S" x)`                   |
| `[1,2,3]`                  | `'(1 2 3)`                           |
| `lst[0]`                   | `(car lst)`                          |
| `lst[1:]`                  | `(cdr lst)`                          |
| `lst[n]`                   | `(nth n lst)`                        |
| `[x]+lst`                  | `(cons x lst)`                       |
| `lst+[x]`                  | `(append lst (list x))`              |
| `len(lst)`                 | `(length lst)`                       |
| `x in lst`                 | `(member x lst)`                     |
| `[f(x) for x in lst]`      | `(mapcar f lst)`                     |
| `[x for x in lst if p(x)]` | `(seq-filter p lst)`                 |
| `{}`                       | `(make-hash-table :test 'equal)`     |
| `d[k]`                     | `(gethash k d)`                      |
| `d[k] = v`                 | `(puthash k v d)`                    |
| `try/except`               | `(condition-case ... )`              |
| `try/finally`              | `(unwind-protect ...)`               |
| `raise Exception(msg)`     | `(error msg)`                        |
| `import mod`               | `(require 'mod)`                     |
| `from mod import f`        | just `(require 'mod)` then `(f ...)` |
| `# comment`                | `; comment`                          |
| `"""docstring"""`          | first string in `defun` body         |
| `True`                     | `t`                                  |
| `False` / `None`           | `nil`                                |

---

## Where to Go From Here

1. **Read existing packages** — open any `.el` file and read it. The Emacs source itself is written in Emacs Lisp.

2. **The Emacs Lisp Reference Manual** — `C-h i m Elisp RET` — this is the authoritative reference, kept up to date with your exact version of Emacs.

3. **Write your own `init.el`** — configuring Emacs in Lisp is the best practice environment.

4. **Start small** — write a function that does something you do manually. Bind it to a key. Use it daily.

5. **Use `M-x describe-function` constantly** — every function has documentation. Read it.

6. **Study the `kubed.el` and `kubed-ext.el` files you already have** — they demonstrate nearly every concept covered here: macros (`kubed-define-resource`), advice, hooks, async processes, buffer manipulation, hash tables, and more.
