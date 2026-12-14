# Java 8 → 25: Complete Feature Guide

This guide starts with the timeline, then revisits the features with longer before/after examples. A code fragment usually belongs inside a method; declarations such as `record` and `interface` define types. Fragments that use `Person`, `day`, or `getPeople()` assume the surrounding example supplies them. Complete scripts are marked with a filename.

A Java release number is a compatibility boundary. Java 8 introduced lambdas, but a lambda example that also uses `List.of` needs Java 9 or later. A **preview** feature requires an explicit opt-in on its matching JDK; preview code is not a promise of the same API in the next release. The versions below identify when each feature became permanent unless a preview is explicitly labeled. [Oracle's language feature table](https://docs.oracle.com/en/java/javase/25/language/java-language-changes-summary.html) records those boundaries.

To try a fragment on Java 25 without a build tool, put its imports above this wrapper and its statements inside `main`:

```java
// Demo.java
import java.util.*;

class Demo {
    public static void main(String[] args) {
        System.out.println("Ready");
    }
}
```

`java Demo.java` prints `Ready`. Java compiles the source for this invocation and calls `main`; it does not print the result of every expression automatically. `List.of(1, 2)` alone creates a value; `System.out.println(List.of(1, 2))` shows `[1, 2]`.

---

## Java Version Timeline & Features

### Java 8 (2014) - The Big One

A **lambda** is a short implementation of one operation that another piece of code can call later. Java's `->` separates its parameters from its body. It does not pass an already computed value through functions.

```java
import java.util.function.IntUnaryOperator;

IntUnaryOperator twice = n -> n * 2;
System.out.println(twice.applyAsInt(3)); // 6

// Expanded implementation of the same operation:
IntUnaryOperator expanded = new IntUnaryOperator() {
    public int applyAsInt(int n) {
        return n * 2;
    }
};
```

The assignment stores behavior. `applyAsInt(3)` supplies `3`, binds it to `n`, evaluates `n * 2`, and returns `6`. The target type, `IntUnaryOperator`, tells the compiler that this operation accepts an `int` and returns an `int`. Such a type is a **functional interface**: it has one abstract operation to implement.

Read the common shapes as follows:

| Lambda | Meaning |
|---|---|
| `() -> work()` | No parameters; call `work` when invoked |
| `name -> name.length()` | One parameter; return its length |
| `(a, b) -> a + b` | Two parameters; return their sum |
| `n -> { int doubled = n * 2; return doubled; }` | A block body; use `return` for a result |

A **method reference**, written `::`, supplies an existing method as that operation. It does not call the method immediately. Compare the equivalent pairs:

```java
names.forEach(name -> System.out.println(name));
names.forEach(System.out::println);

names.stream().map(name -> name.toUpperCase());
names.stream().map(String::toUpperCase);

names.stream().filter(value -> Objects.nonNull(value));
names.stream().filter(Objects::nonNull);
```

`System.out::println` already has a receiver (`System.out`). In `String::toUpperCase`, each incoming string becomes the receiver: `"Ada"` becomes `"Ada".toUpperCase()`. In `Objects::nonNull`, the incoming value becomes a static method's argument. Choose a reference when this direct forwarding is clear; use a lambda when you need extra work such as `s -> s.trim().toUpperCase()`.

A **stream** describes a sequence of operations on elements. `filter` keeps or discards each element; `map` changes each retained element. A terminal operation such as `collect` or `forEach` triggers processing:

```java
List<Integer> squares = IntStream.rangeClosed(1, 4)
    .filter(n -> n % 2 == 0)
    .map(n -> n * n)
    .boxed()
    .collect(Collectors.toList());
System.out.println(squares); // [4, 16]
```

The values start as `1, 2, 3, 4`; filtering keeps `2, 4`; mapping produces `4, 16`; `boxed` changes primitive `int` elements into `Integer` objects for the list. The ordinary-loop equivalent is:

```java
List<Integer> squares = new ArrayList<>();
for (int n = 1; n <= 4; n++) {
    if (n % 2 == 0) squares.add(n * n);
}
```

Use streams for readable transformations and aggregations. A loop is often clearer when you need several unrelated side effects or complicated early exits.

`Optional<T>` represents either one `T` value or no value. `Optional.of("Ada")` is present; `Optional.empty()` is absent; `ofNullable(value)` converts a possible `null` into that representation. `map` runs only for a present value and `orElse` supplies a fallback:

```java
String answer = Optional.ofNullable((String) null)
    .map(String::toUpperCase)
    .orElse("UNKNOWN");
System.out.println(answer); // UNKNOWN
```

Use an optional return value when a lookup can legitimately find nothing. It does not make every use of `null` safe, and calling `get()` on an empty optional still throws.

```java
// Lambdas
Runnable r = () -> System.out.println("Hello");
Comparator<String> c = (a, b) -> a.compareTo(b);

// Method References
List<String> names = Arrays.asList("Alice", "Bob");
names.forEach(System.out::println);          // instance method ref
names.stream().map(String::toUpperCase);     // unbound method ref
names.stream().filter(Objects::nonNull);     // static method ref

// Streams
List<Integer> result = IntStream.rangeClosed(1, 10)
    .filter(n -> n % 2 == 0)
    .map(n -> n * n)
    .boxed()
    .collect(Collectors.toList());

// Optional
Optional<String> name = Optional.of("Alice");
String value = name
    .filter(s -> s.length() > 3)
    .map(String::toUpperCase)
    .orElse("default");

// Default & Static interface methods
interface Greeter {
    String greet(String name);

    default String greetLoudly(String name) {
        return greet(name).toUpperCase();
    }

    static Greeter formal() {
        return name -> "Good day, " + name;
    }
}

// Date/Time API
LocalDate date = LocalDate.now();
LocalDateTime dt = LocalDateTime.of(2024, Month.JANUARY, 15, 10, 30);
ZonedDateTime zdt = ZonedDateTime.now(ZoneId.of("America/New_York"));
Duration duration = Duration.between(dt, LocalDateTime.now());
```


A **default interface method** supplies a reusable implementation to classes that implement the interface. In `Greeter`, only `greet` is abstract; `greetLoudly` calls that operation and uppercases its result. The static factory `Greeter.formal()` returns a lambda implementing `greet`:

```java
Greeter formal = Greeter.formal();
System.out.println(formal.greet("Ada"));       // Good day, Ada
System.out.println(formal.greetLoudly("Ada")); // GOOD DAY, ADA
```

The factory runs once to create the behavior. Calling `greet("Ada")` then binds `name` to `"Ada"` in the returned lambda. Choose default methods for behavior that can be expressed in terms of an interface's operations, and static factories for named ways to construct an implementation.

The date/time API distinguishes a calendar date (`LocalDate`), a date plus wall-clock time without a zone (`LocalDateTime`), and a date/time in a zone (`ZonedDateTime`). Use fixed values when checking behavior:

```java
LocalDate start = LocalDate.of(2024, 1, 15);
LocalDate next = start.plusDays(2);
System.out.println(start); // 2024-01-15
System.out.println(next);  // 2024-01-17
```

`plusDays` returns a new value; it does not change `start`. A `Duration` represents elapsed seconds/nanoseconds, useful for timeouts and elapsed time; a date-based amount such as months belongs to `Period`. Choose a zoned time or an `Instant` when an event must identify a point on the global timeline; a local time alone cannot distinguish repeated wall-clock times around daylight-saving changes.

---

### Java 9 (2017) - Modules & Collections

A **module** groups packages and states which other modules it needs and which packages outsiders can access. `requires` declares a dependency; `exports` permits ordinary API access; `opens` permits deep reflective access, for example to a JSON serializer. The `module-info.java` block is a separate file, not a statement inside `main`. Its `java.net.http` example uses the finalized HTTP module name from Java 11; Java 9's HTTP client was an incubating API.

`List.of`, `Set.of`, and `Map.of` construct small **unmodifiable** collections. This controls the collection itself; objects stored inside can still be mutable.

```java
List<String> fixed = List.of("red", "blue");
System.out.println(fixed.get(0)); // red
// fixed.add("green");           // throws UnsupportedOperationException
List<String> editable = new ArrayList<>(fixed);
editable.add("green");
System.out.println(editable); // [red, blue, green]
```

Choose `of` for fixed lookup data or input values; copy into an `ArrayList` when elements need adding or removing. These factories reject `null` elements (and null map keys/values).

`takeWhile` and `dropWhile` operate on a leading run, unlike `filter`, which examines every element:

```java
System.out.println(Stream.of(1, 2, 5, 2)
    .takeWhile(n -> n < 3).collect(Collectors.toList())); // [1, 2]
System.out.println(Stream.of(1, 2, 5, 2)
    .dropWhile(n -> n < 3).collect(Collectors.toList())); // [5, 2]
```

`takeWhile` stops at `5` and never reaches the last `2`; `dropWhile` discards `1, 2`, then retains the entire remainder. Use them for prefixes of ordered data, such as reading entries until a sentinel.

```java
// Module System (module-info.java)
module com.myapp {
    requires java.net.http;
    requires com.google.gson;
    exports com.myapp.api;
    opens com.myapp.model to com.google.gson;
}

// Collection Factory Methods
List<String> list = List.of("a", "b", "c");           // immutable
Set<Integer> set = Set.of(1, 2, 3);                   // immutable
Map<String, Integer> map = Map.of("a", 1, "b", 2);   // immutable
Map<String, Integer> map2 = Map.ofEntries(
    Map.entry("a", 1),
    Map.entry("b", 2)
);

// Stream improvements
Stream.of(1, 2, null, 3)
    .takeWhile(n -> n != null)    // NEW
    .dropWhile(n -> n < 2)        // NEW
    .collect(Collectors.toList());

Stream.iterate(0, n -> n < 10, n -> n + 1); // NEW: with predicate

// Optional improvements
optional.ifPresentOrElse(
    value -> System.out.println(value),
    () -> System.out.println("empty")
);
optional.stream(); // Optional -> Stream

// Private interface methods
interface MyInterface {
    default void publicMethod() {
        helper();  // can call private
    }

    private void helper() {
        System.out.println("shared logic");
    }
}
```

---

### Java 10 (2018) - Local Variable Type Inference

`var` asks the compiler to infer a local variable's type from its initializer. It removes a repeated type name, not the type check:

```java
String explicit = "Ada";
var inferred = "Ada"; // exactly String, not a dynamic box
System.out.println(inferred.length()); // 3
// inferred = 42; // compile error: an int is not a String
```

First the compiler sees `"Ada"`, determines its type is `String`, and fixes the variable's type for the rest of its scope. `var list = new ArrayList<String>()` similarly chooses `ArrayList<String>`. Prefer an explicit type when the expression hides useful information, such as the return type of `loadData()`.

```java
// var keyword (local variables only)
var list = new ArrayList<String>();        // inferred: ArrayList<String>
var map = new HashMap<String, Integer>();  // inferred: HashMap<String, Integer>
var name = "Alice";                        // inferred: String

// Works in for loops
for (var entry : map.entrySet()) {
    System.out.println(entry.getKey() + "=" + entry.getValue());
}

// Works in try-with-resources
try (var stream = Files.newInputStream(path)) {
    // ...
}

// Does NOT work:
// var x;              // no initializer
// var x = null;       // can't infer from null
// var x = {1,2,3};   // array initializer not allowed
// class fields        // only local variables
```

---

### Java 11 (2018) - LTS

The HTTP client separates three roles: a **client** manages connections, a **request** describes one outgoing message, and a **response** contains the status and body returned by a server. Builder calls configure an object one step at a time; `.build()` finishes it. `GET()` selects the HTTP method; it sends nothing by itself. `client.send(...)` performs the request and waits.

`BodyHandlers.ofString()` says to decode the response body into a Java `String`; it does not parse JSON. A `404` is normally an HTTP response you must inspect, whereas connection failures can throw exceptions. Results depend on the server, so the URL examples below do not promise a fixed body.

`sendAsync` returns a `CompletableFuture` before the response is ready. `thenApply` transforms its future result and `thenAccept` consumes that transformed value. The conceptual steps are `response -> response.body() -> print body`; a command-line program usually waits with `.join()` if it must finish printing before exiting.

String helpers return new strings:

```java
String raw = "  Ada  ";
System.out.println(raw.strip()); // Ada
System.out.println(raw.length()); // 7; raw did not change
System.out.println("ha".repeat(3)); // hahaha
```

`Files.readString(path)` reads the whole file into memory; `Files.writeString(path, text)` writes text, creating or replacing the file with its default options. Use these for modest text files; use a reader or stream when input is large.

```java
// String methods
"  hello  ".strip();           // Unicode-aware trim
"  hello  ".stripLeading();
"  hello  ".stripTrailing();
"".isBlank();                  // true
"line1\nline2".lines()         // Stream<String>
    .collect(Collectors.toList());
"ha".repeat(3);                // "hahaha"

// var in lambda parameters (for annotations)
// @NotNull is supplied by an external annotation library, not java.base.
list.stream()
    .filter((@NotNull var s) -> s.length() > 3)
    .collect(Collectors.toList());

// HTTP Client (finalized from Java 9 incubator)
HttpClient client = HttpClient.newBuilder()
    .version(HttpClient.Version.HTTP_2)
    .connectTimeout(Duration.ofSeconds(10))
    .build();

HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create("https://api.example.com/data"))
    .header("Content-Type", "application/json")
    .GET()
    .build();

// Synchronous
HttpResponse<String> response = client.send(
    request, HttpResponse.BodyHandlers.ofString()
);
System.out.println(response.statusCode());
System.out.println(response.body());

// Async
client.sendAsync(request, HttpResponse.BodyHandlers.ofString())
    .thenApply(HttpResponse::body)
    .thenAccept(System.out::println);

// Files utility methods
Path path = Path.of("/tmp/test.txt");
String content = Files.readString(path);
Files.writeString(path, "Hello World");
```

---

### Java 14 (2020) - Switch Expressions & Helpful NPE

A **statement** performs work; an **expression** produces a value. A switch expression chooses one branch and makes that branch's value the result:

```java
int code = 2;
String label = switch (code) {
    case 1 -> "one";
    case 2 -> "two";
    default -> "other";
};
System.out.println(label); // two

// Expanded equivalent for this input:
String expanded;
if (code == 1) expanded = "one";
else if (code == 2) expanded = "two";
else expanded = "other";
```

Java evaluates `code` once, chooses `case 2`, evaluates `"two"`, and assigns it to `label`. Here `->` separates a case label from its action; it is a different syntax role from a lambda's parameter/body separator. Arrow cases do not fall through into the next case.

A block case uses `yield value;` to supply the switch expression's value. `return` would leave the enclosing method instead. Choose a switch expression when every branch computes the same conceptual result; choose a switch statement for separate actions.

```java
// Switch Expressions (finalized)
// Old style was statement, this is EXPRESSION (returns value)
String result = switch (day) {
    case MONDAY, TUESDAY -> "Weekday";
    case SATURDAY, SUNDAY -> "Weekend";
    default -> "Other";
};

// With yield for multi-line cases
int numLetters = switch (day) {
    case MONDAY, FRIDAY, SUNDAY -> 6;
    case TUESDAY -> 7;
    default -> {
        String s = day.toString();
        yield s.length();  // yield returns value from block
    }
};

// Helpful NullPointerException messages
// Old: "NullPointerException"
// New: "Cannot invoke String.length() because 'name' is null"
String name = null;
name.length();  // Now tells you EXACTLY what was null

// Records (PREVIEW in 14, final in 16)
record Point(int x, int y) {}
```

---

### Java 15 (2020) - Text Blocks

A **text block** is a multiline string literal, delimited by three quotes. It creates an ordinary `String`; it is useful when JSON, SQL, or HTML should look like its actual contents.

```java
String ordinary = "hello\nworld\n";
String multiline = """
    hello
    world
    """;
System.out.println(ordinary.equals(multiline)); // true
```

The opening delimiter is followed by a line break. Java removes the common incidental indentation; the closing delimiter on its own line leaves a final newline. `%s` inside a text block is just text until `.formatted(value)` replaces it. Text blocks do not interpolate arbitrary Java variables and do not escape values for HTML or SQL; a prepared SQL statement still needs parameters.

```java
// Text Blocks (finalized)
String json = """
        {
            "name": "Alice",
            "age": 30,
            "active": true
        }
        """;

String html = """
        <html>
            <body>
                <p>Hello %s</p>
            </body>
        </html>
        """.formatted("World");

// Indentation is stripped based on closing """
// The closing """ position matters:
String a = """
    hello
    """;   // "hello\n" - indent stripped

// Text block methods
String stripped = """
    line1
    line2
    """.stripIndent();

String escaped = "hello\nworld".translateEscapes();
```

---

### Java 16 (2021) - Records & Pattern Matching

A **record** is a class whose declared components describe its data. In `record Point(int x, int y) {}`, Java supplies a constructor `Point(int, int)`, accessors `x()` and `y()`, and value-based `equals`, `hashCode`, and `toString` implementations.

```java
record Point(int x, int y) {}
var p = new Point(2, 3);
System.out.println(p.x()); // 2
System.out.println(p); // Point[x=2, y=3]
System.out.println(p.equals(new Point(2, 3))); // true
```

`new Point(2, 3)` passes `2` to the `x` component and `3` to `y`. Accessors read those components; there are no generated setters. A compact constructor such as `Person { ... }` validates or normalizes the incoming constructor parameters before Java assigns the component fields. A record's immutability is shallow: a `List` component can still refer to a mutable list unless you copy it.

The angle brackets in `Pair<A, B>` declare **type parameters**: placeholders for types selected by callers. `Pair<String, Integer>` means the first value is a `String` and the second is an `Integer`. The diamond `<>` in `new Pair<>("hello", 42)` asks Java to infer those types. Java boxes primitive `42` as an `Integer`; `Pair<String, int>` is not valid Java 25.

Use a record for transparent data such as coordinates, request values, or results. Use a regular class when identity, mutable lifecycle, or hidden representation is central.

A **type pattern** combines a test with a named variable. `obj instanceof String s` asks whether `obj` is a non-null string and, if so, makes it available as `s`. That replaces a separate test and cast. With `obj = "Hello World"`, both versions below print `11`; with `obj = null`, neither enters its body. In `test && condition`, the right side runs only after the test succeeds, so `s` is safe to use there.

```java
// Records (FINAL) - Immutable data carriers
record Person(String name, int age) {
    // Compact canonical constructor (validation)
    Person {
        Objects.requireNonNull(name);
        if (age < 0) throw new IllegalArgumentException("Age negative");
        name = name.trim();  // can normalize in compact constructor
    }

    // Custom constructor
    Person(String name) {
        this(name, 0);
    }

    // Additional methods
    boolean isAdult() {
        return age >= 18;
    }

    // Static members allowed
    static Person unknown() {
        return new Person("Unknown", 0);
    }
}

// Records auto-generate: constructor, getters, equals, hashCode, toString
Person p = new Person("Alice", 30);
p.name();   // "Alice"  (getter = field name, no "get" prefix)
p.age();    // 30

// Records implement interfaces
interface Printable { void print(); }
record LogEntry(String message, Instant time) implements Printable {
    public void print() { System.out.println(time + ": " + message); }
}

// Generic records
record Pair<A, B>(A first, B second) {}
Pair<String, Integer> pair = new Pair<>("hello", 42);

// instanceof Pattern Matching (FINAL)
Object obj = "Hello World";

// Old way:
if (obj instanceof String) {
    String s = (String) obj;
    System.out.println(s.length());
}

// New way:
if (obj instanceof String s) {
    System.out.println(s.length());  // s is scoped here
}

// With conditions (guarded):
if (obj instanceof String s && s.length() > 5) {
    System.out.println("Long string: " + s);
}
```

---

### Java 17 (2021) - LTS - Sealed Classes

A **sealed** type explicitly lists its permitted direct subtypes. `permits Circle, Rectangle, Triangle` is a compiler-enforced boundary: an unrelated `Hexagon extends Shape` cannot be added without changing that list. Each permitted class must continue the restriction with `sealed`, close it with `final`, or reopen its branch with `non-sealed`. Records are implicitly final.

In a named module, permitted subtypes must be in that module; otherwise they must be in the same package. Public top-level classes in the following overview belong in separate source files. A sealed type is useful when your domain has a controlled set of alternatives, such as success/failure results or syntax-tree nodes. Ordinary interfaces remain useful for extension points intended for unknown implementations.

Trace the expression example at the end: `new Add(new Num(2), new Num(3))` reaches the `Add` test. It evaluates the left `Num` to `2`, the right `Num` to `3`, and returns `5`. The Java 17 version uses `instanceof`; permanent pattern switches arrive in Java 21.

```java
// Sealed Classes - restrict which classes can extend/implement
public sealed class Shape
    permits Circle, Rectangle, Triangle {}

public final class Circle extends Shape {
    private final double radius;
    Circle(double radius) { this.radius = radius; }
    double radius() { return radius; }
}

public final class Rectangle extends Shape {
    private final double width, height;
    Rectangle(double w, double h) { this.width = w; this.height = h; }
}

// Non-sealed allows further extension
public non-sealed class Triangle extends Shape {
    // anyone can extend Triangle
}

// Sealed interfaces
public sealed interface Expr
    permits Num, Add, Mul {}

record Num(int value) implements Expr {}
record Add(Expr left, Expr right) implements Expr {}
record Mul(Expr left, Expr right) implements Expr {}

// Calculate expression (preview of what pattern matching enables)
int eval(Expr expr) {
    if (expr instanceof Num n) return n.value();
    if (expr instanceof Add a) return eval(a.left()) + eval(a.right());
    if (expr instanceof Mul m) return eval(m.left()) * eval(m.right());
    throw new AssertionError("unreachable");
}
```

---

### Java 21 (2023) - LTS - The BIG Release

A **virtual thread** is a Java thread scheduled by the JVM onto carrier platform threads. It is useful for many independent tasks that spend time waiting for I/O. It does not make a CPU calculation faster, remove database connection limits, or guarantee that a million tasks fit your machine.

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    var answer = executor.submit(() -> 20 + 22);
    System.out.println(answer.get()); // 42
}
```

`submit` gives a task to the executor and immediately returns a `Future<Integer>`: a handle for its eventual result. `get()` waits if necessary and returns `42` (or reports the task's failure). The try-with-resources block closes the executor and waits for submitted tasks. Use concurrency for independent work; if task B needs task A's result immediately, keeping them sequential is often clearer.

A **pattern switch** selects by type and can bind a variable; a `when` clause adds a boolean condition after matching that type. Cases are tested in order, so a specialized guarded case must precede the general case it refines. With `classify(-2)`, the first integer case binds `i = -2`, its guard is true, and the result is `"negative int"`. With `classify(3)`, the first two guards fail and the general integer case produces `"positive int"`.

A sealed hierarchy lets the compiler check that all non-null alternatives are covered. Null needs its own `case null` if you want a result for it; an otherwise exhaustive switch can still throw for null.

A **record pattern** extracts components while matching. `Point(int x, int y)` matches a `Point` and binds the results of its accessors, equivalent to checking the type and then calling `point.x()` and `point.y()`. Nested patterns repeat that operation on nested records. The `Line` example below prints `from 1,2 to 3,4`.

A **sequenced collection** has a defined encounter order and common first/last/reversed operations. A reversed view shares the underlying data: it is a different way to see the collection, not a copy. Keep a copy with `new ArrayList<>(list.reversed())` when changes must be independent.

```java
// ===== VIRTUAL THREADS =====
// Lightweight threads managed by JVM, not OS
// Many waiting tasks can share fewer carrier platform threads

// Old way (OS thread per request - expensive)
Thread osThread = new Thread(() -> handleRequest());
osThread.start();

// Virtual thread
Thread vThread = Thread.ofVirtual().start(() -> handleRequest());

// Virtual thread per task executor (useful for blocking I/O tasks)
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 1_000_000; i++) {
        executor.submit(() -> {
            Thread.sleep(1000);  // parks this virtual thread while it waits
            return fetchFromDatabase();
        });
    }
}

// Structured Concurrency (Preview in 21)
try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
    var user = scope.fork(() -> fetchUser(id));
    var order = scope.fork(() -> fetchOrder(id));

    scope.join();
    scope.throwIfFailed();

    return new Response(user.get(), order.get());
}

// ===== PATTERN MATCHING FOR SWITCH (FINAL) =====
sealed interface Shape permits Circle, Rectangle, Triangle {}
record Circle(double radius) implements Shape {}
record Rectangle(double w, double h) implements Shape {}
record Triangle(double base, double height) implements Shape {}

double area(Shape shape) {
    return switch (shape) {
        case Circle c    -> Math.PI * c.radius() * c.radius();
        case Rectangle r -> r.w() * r.h();
        case Triangle t  -> 0.5 * t.base() * t.height();
    };  // compiler knows all cases covered (sealed!) - no default needed
}

// Guarded patterns
String classify(Object obj) {
    return switch (obj) {
        case Integer i when i < 0  -> "negative int";
        case Integer i when i == 0 -> "zero";
        case Integer i             -> "positive int";
        case String s when s.isBlank() -> "blank string";
        case String s              -> "string: " + s;
        case null                  -> "null";   // can handle null!
        default                    -> "other";
    };
}

// ===== RECORD PATTERNS =====
// Destructure records in pattern matching
record Point(int x, int y) {}
record Line(Point start, Point end) {}

Object obj = new Line(new Point(1, 2), new Point(3, 4));

// Old way
if (obj instanceof Line l) {
    Point start = l.start();
    int x = start.x();
}

// Record pattern - destructures inline
if (obj instanceof Line(Point(var x1, var y1), Point(var x2, var y2))) {
    System.out.println("from " + x1 + "," + y1 + " to " + x2 + "," + y2);
}

// In switch
String describe(Object obj) {
    return switch (obj) {
        case Point(int x, int y) when x == y -> "on diagonal: " + x;
        case Point(int x, int y)             -> "point at " + x + "," + y;
        case Line(Point(var x, var y), Point(var x2, var y2))
            when y == y2 -> "horizontal line";
        default -> "unknown";
    };
}

// ===== SEQUENCED COLLECTIONS =====
// New interfaces: SequencedCollection, SequencedSet, SequencedMap
List<String> list = new ArrayList<>(List.of("a", "b", "c"));

list.getFirst();         // "a"
list.getLast();          // "c"
list.addFirst("z");      // ["z", "a", "b", "c"]
list.addLast("z");       // append
list.removeFirst();
list.removeLast();
list.reversed();         // reversed VIEW of collection

// Works on Deque, LinkedList, etc.
LinkedList<Integer> deque = new LinkedList<>(List.of(1, 2, 3));
deque.getFirst();
deque.reversed().forEach(System.out::println);  // 3, 2, 1

// SequencedMap
LinkedHashMap<String, Integer> map = new LinkedHashMap<>();
map.put("a", 1); map.put("b", 2); map.put("c", 3);
map.firstEntry();   // Map.Entry("a", 1)
map.lastEntry();    // Map.Entry("c", 3)
map.reversed();     // reversed view
```

---

### Java 22-24 (2024) - Incremental Improvements

These releases span 2024–2025: Java 22 and 23 shipped in 2024; Java 24 in 2025.

An unnamed variable or pattern, `_`, marks a value you intentionally will not read. In `catch (IOException _)`, you handle an error without binding a useful exception name. `_` cannot be referenced later. Use a real name when logging or inspecting the exception matters.

A **gatherer** is an intermediate stream operation that can keep state and emit a different number of outputs from its inputs. `windowFixed(3)` groups inputs into disjoint chunks; `windowSliding(3)` emits overlapping windows. For `1,2,3,4,5`, these produce `[[1,2,3],[4,5]]` and `[[1,2,3],[2,3,4],[3,4,5]]` respectively.

`scan` emits every running accumulated value, while `fold` emits only the final accumulated value. With initial `0` and addition over `1,2,3`, scan yields `[1,3,6]`; fold yields `[6]`. The supplier `() -> 0` creates the initial accumulator. `Integer::sum` is equivalent to `(a, b) -> Integer.sum(a, b)`.

Use the built-in gatherers first. A custom gatherer exposes mutable state and downstream emission, so it needs more care than a stateless `map`. The running-sum example's `state[0]` holds the current total; `downstream.push(total)` emits it. Its boolean result tells the gatherer whether downstream wants more elements.

```java
// ===== UNNAMED VARIABLES (Java 22, final) =====
// Use _ when you don't need the variable

// Old
try {
    riskyOperation();
} catch (Exception e) {   // e is never used
    log("failed");
}

// New
try {
    riskyOperation();
} catch (Exception _) {   // clearly intentional ignore
    log("failed");
}

// In patterns
switch (shape) {
    case Circle(var _) -> "a circle";   // don't need the radius
    case Rectangle(var w, var _) -> "width: " + w;
}

// In for loops
for (var _ : list) {
    count++;
}

// ===== UNNAMED CLASSES (Java 21 preview, Java 23 evolving) =====
// Simple scripts without boilerplate
// (see scripting section below)

// ===== STRING TEMPLATES (Preview Java 21, withdrawn/redesigned) =====
// Note: was previewed then withdrawn for redesign - NOT in Java 25 yet
// Tentative future syntax:
// String name = "Alice";
// String msg = STR."Hello \{name}";   // may look different when finalized

// ===== STREAM GATHERERS (Java 22 preview, Java 24 final) =====
// Custom intermediate stream operations
import java.util.stream.Gatherers;

// Built-in gatherers
List<List<Integer>> windows = Stream.of(1,2,3,4,5)
    .gather(Gatherers.windowFixed(3))    // [[1,2,3],[4,5]]
    .toList();

List<List<Integer>> sliding = Stream.of(1,2,3,4,5)
    .gather(Gatherers.windowSliding(3))  // [[1,2,3],[2,3,4],[3,4,5]]
    .toList();

Stream.of(1,2,3,4,5,6)
    .gather(Gatherers.fold(() -> 0, Integer::sum))  // final fold result: [21]
    .toList();

Stream.of("a","b","c","d")
    .gather(Gatherers.scan(() -> "", (acc, s) -> acc + s))  // running concat
    .toList();  // ["a", "ab", "abc", "abcd"]

// Custom gatherer
Gatherer<Integer, ?, Integer> runningSum = Gatherer.of(
    () -> new int[]{0},           // initializer
    (state, element, downstream) -> {
        state[0] += element;
        return downstream.push(state[0]);
    }
);

Stream.of(1,2,3,4,5)
    .gather(runningSum)
    .toList();  // [1, 3, 6, 10, 15]

// Structured concurrency remains preview in Java 25.
// The Java 21 preview block above illustrates its purpose;
// preview API shapes change, so use the docs for your exact JDK.

// ===== SCOPED VALUES (preview in 21; permanent in 25) =====
// Better alternative to ThreadLocal, works with virtual threads
static final ScopedValue<User> CURRENT_USER = ScopedValue.newInstance();

ScopedValue.where(CURRENT_USER, user)
    .run(() -> {
        processRequest();  // can access CURRENT_USER.get() here
    });

// In nested method
void processRequest() {
    User user = CURRENT_USER.get();  // always available in this scope
    auditLog(user, "processed request");
}
```

---

### Java 25 (2025) - LTS

Java 25 permanently supports compact source files, module imports, flexible constructor bodies, and scoped values. Structured concurrency is still a preview API in this release. These statuses are documented in the [JDK 25 migration guide](https://docs.oracle.com/en/java/javase/25/migrate/significant-changes-jdk-25.html).

**Compact source files** remove the class wrapper for a small entry-point program:

```java
// Hello.java — Java 25, no preview flag
void main() {
    System.out.println("Hello");
}
```

`java Hello.java` prints `Hello`. Compare the explicit `class Demo` wrapper at the start of the guide: both supply a `main` entry point. Use the compact form for small scripts and learning; use named classes/packages when organizing a larger application.

**Flexible constructor bodies** allow safe preparatory work before invoking the superclass constructor:

```java
class Parent {
    final int value;
    Parent(int value) { this.value = value; }
}
class Child extends Parent {
    Child(String text) {
        int parsed = Integer.parseInt(text);
        if (parsed < 0) throw new IllegalArgumentException("negative");
        super(parsed);
    }
}
```

`new Child("12")` parses `"12"` into `12`, validates it, then passes `12` to `Parent`, which stores it as `value`. Previously, a common workaround was a separate static parsing/validation helper called inside `super(...)`. The early-construction context has restrictions; do not call instance methods or expose the partially initialized object. Use this when constructor arguments need several validation steps.

**Module imports** make public types from a module's exported packages available by simple name:

```java
import module java.base;

class ImportsDemo {
    public static void main(String[] args) {
        List<String> names = List.of("Ada", "Lin");
        System.out.println(names.size()); // 2
    }
}
```

For this example, `import java.util.List;` is the familiar narrower equivalent. An import changes name lookup; it does not download dependencies or execute module code. Choose explicit imports when they communicate dependencies more clearly or avoid ambiguous simple names.

**Scoped values** pass a context binding down a bounded call tree:

```java
class ContextDemo {
    static final ScopedValue<String> USER = ScopedValue.newInstance();

    static void report() {
        System.out.println(USER.get());
    }

    public static void main(String[] args) {
        ScopedValue.where(USER, "Ada").run(ContextDemo::report); // Ada
        System.out.println(USER.isBound()); // false
    }
}
```

`where` prepares the binding `USER = "Ada"`; `run` activates it while `report` and its callees execute. Leaving `run` restores any outer binding. An explicit-parameter equivalent is `report("Ada")` with `void report(String user)`. Prefer parameters for local, visible dependencies; a scoped value is useful for context needed through many layers. The binding is fixed for that scope; a referenced mutable object does not become immutable.

**Generics still use reference types in Java 25.** Use `List<Integer>` rather than `List<int>`; Java boxes and unboxes as needed:

```java
List<Integer> scores = new ArrayList<>();
scores.add(42);                 // boxes int as Integer
int first = scores.get(0);      // unboxes Integer as int
System.out.println(first);     // 42
```

Project Valhalla's value classes and primitive-specialized generics are not permanent Java 25 features. Do not paste tentative `value class` or `ArrayList<int>` syntax into these examples.

---

## Pattern Matching - Complete Picture

This example models an arithmetic expression as data. `Num` is a number; `Add` and `Mul` contain two child expressions; `Neg` contains one. The recursive `eval` method follows those children until it reaches numbers.

For `Add(Num(3), Mul(Num(4), Num(5)))`, the specialized `Add(Num(...), Num(...))` case fails because the right child is a `Mul`. The general `Add` case binds its two children to `l` and `r`, returns `eval(l) + eval(r)`, and therefore computes `3 + (4 * 5) = 23.0`. This is the same calculation as nested method calls with explicit `instanceof` checks, expressed as cases that also extract values.

Put specialized patterns first: placing `case Add(var l, var r)` first would already match every `Add`, making a later specialized `Add` case unreachable. Choose this representation when you need to inspect or transform expressions as well as evaluate them; plain `3 + 4 * 5` is enough when you only need the answer.


```java
// The evolution of pattern matching across versions:

// Java 14-15: instanceof (preview)
// Java 16: instanceof (final)
// Java 17: switch (preview)
// Java 21: switch (final) + record patterns (final)

// All patterns in one example:
sealed interface Expr permits Num, Add, Mul, Neg {}
record Num(double value) implements Expr {}
record Add(Expr left, Expr right) implements Expr {}
record Mul(Expr left, Expr right) implements Expr {}
record Neg(Expr expr) implements Expr {}

double eval(Expr expr) {
    return switch (expr) {
        // Record pattern with destructuring
        case Num(var v)              -> v;

        // Nested record patterns
        case Add(Num(var a), Num(var b)) -> a + b;        // specialized
        case Add(var l, var r)           -> eval(l) + eval(r);  // general

        case Mul(var l, var r)       -> eval(l) * eval(r);

        // Guarded pattern
        case Neg(Num(var v)) when v == 0 -> 0;            // -0 = 0
        case Neg(var e)              -> -eval(e);
    };
    // No default needed! Compiler verifies all sealed cases covered
}

// Usage (Java 25 compact source file; types/patterns themselves need Java 21):
void main() {
    System.out.println(eval(new Add(new Num(3), new Mul(new Num(4), new Num(5))))); // 23.0
}
```

---

## Java Scripting Complete Guide

### Setup & Basics

There are three separate activities: **compiling** checks Java source and produces executable bytecode, **launching** starts the JVM, and your `main` method performs the actual work. Source-file mode combines compilation and launch into one command. It does not provide dependency downloads; JBang adds that layer.

```bash
javac Hello.java
java Hello Ada
# Source-file alternative, on Java 11+:
java Hello.java Ada
```

For a conventional `Hello` class, both routes call `main` with `args[0]` equal to `"Ada"`. The filename/class name is not an argument. Java 11 supports this execution mode with an explicit class and `public static void main`; the compact `void main()` form used below needs Java 25 for permanent support.

A Unix shebang is an instruction to the operating system at the very start of an executable file. It is not a Java method. For a direct executable Java source script, the launcher requires a file without a `.java` extension when the shebang is included. Use a file such as `hello` and `chmod +x hello`, then `./hello`; for `java Hello.java`, omit the shebang. `env -S` splits the interpreter arguments and depends on the system's `env` implementation. The [Java launcher reference](https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html) documents source-file and shebang behavior.


```bash
# Check your Java version
java --version

# Java 11+ supports single-file source execution
java Hello.java          # compile + run, no javac needed
java Hello.java arg1 arg2  # with arguments

# Shebang scripts (Unix/Mac/Linux)
#!/usr/bin/java --source 21
# or find java dynamically:
#!/usr/bin/env -S java --source 25
```

### Simple Script (Java 25+)

Save this as `hello` for direct Unix execution, or remove the shebang and save it as `hello.java` for `java hello.java` on JDK 25. Execution starts in `main`, prints the first message, creates a string value, and calls `greet("World")`. That call binds `"World"` to `name`, so `%s` prints it and `%n` prints the platform's line separator.

Expected output:

```text
Hello from Java script!
Hello, World!
```

The text-block variable is assigned but never printed. Creating a string does not display it.


```java
#!/usr/bin/env -S java --source 25
// File: hello (make executable: chmod +x hello)

// Java 25 compact source file: no class wrapper needed

void main() {
    System.out.println("Hello from Java script!");

    var args_note = """
        NOTE: In compact source files you can define methods
        and call them directly without wrapping in a class
        """;

    greet("World");
}

void greet(String name) {
    System.out.printf("Hello, %s!%n", name);
}
```

### Old Style Single-File (Java 11)

Here the explicit `class` supplies a named container and `public static void main(String[] args)` supplies the launcher entry point. `static` means Java can call it without constructing an `OldStyle` object. `String[]` is an array of command-line strings; an empty invocation supplies an empty array.

Remove the shebang when saving as `OldStyle.java`, then run `java OldStyle.java`. The list starts as `[a, b, c]`; `map(String::toUpperCase)` transforms each element; `forEach` prints each on its own line after `Old style - needs class + main`.


```java
// File: OldStyle.java

public class OldStyle {
    public static void main(String[] args) {
        System.out.println("Old style - needs class + main");

        // But all Java features available!
        var list = java.util.List.of("a", "b", "c");
        list.stream()
            .map(String::toUpperCase)
            .forEach(System.out::println);
    }
}
```

### Real Script Examples

The next examples use Java 25 compact source files. The fetch example is network-dependent; the CSV example uses local input; the watcher waits for future operating-system events. They have different completion behavior: a fetch returns a response, the CSV pipeline finishes after the last row, and the watcher deliberately runs until interrupted or its directory becomes unavailable.

For the fetch script, `args[0]` is the supplied URL. `URI.create` validates its syntax; the request builder adds the `Accept` header and a 30-second request timeout. `send` returns an `HttpResponse<String>`, and the caller prints its status, body length, and body. `throws Exception` lets connection, URI, or file errors terminate the sample; a production CLI can catch them and print a shorter message.

For the CSV script, use this controlled input:

```csv
name,age,city
Ada,30,Boston
Lin,40,Boston
Sam,20,Austin
```

The stream skips the header, ignores blank rows, splits each remaining row into three fields, trims them, parses the age, and constructs three `Person` records. The result has total `3`, average age `30.0`, Boston count `2`, and Austin count `1`. The oldest Boston resident is Lin; the oldest Austin resident is Sam. Map output order is unspecified. This parser is intentionally for simple comma-separated rows; quoted commas require a CSV library.

`Files.lines` owns an open file stream. The pipeline below closes it using try-with-resources, including if parsing fails. `.toList()` materializes the results so later statistics can traverse the people repeatedly; a stream itself can only be consumed once.

For the watcher, `register` subscribes the directory to create/modify/delete events. `take()` waits for a key; `pollEvents()` drains that key's pending events; `reset()` makes it ready for more. Events may be combined, repeated, or overflow, so this is a notification demo rather than an audit log. A possible event suffix after creating `notes.txt` is `ENTRY_CREATE: notes.txt`; timestamps and event counts vary.


```java
// File: fetch.java — run: java fetch.java <url>

import java.net.http.*;
import java.net.URI;
import java.nio.file.*;
import java.time.*;
import java.util.*;
import java.util.stream.*;

/**
 * Practical script: Fetch JSON from API and process it
 * Run: java fetch.java https://api.example.com
 */
void main(String[] args) throws Exception {
    if (args.length == 0) {
        System.err.println("Usage: fetch.java <url>");
        System.exit(1);
    }

    var url = args[0];
    var response = fetch(url);

    System.out.println("Status: " + response.statusCode());
    System.out.println("Body length: " + response.body().length());
    System.out.println(response.body());
}

HttpResponse<String> fetch(String url) throws Exception {
    var client = HttpClient.newHttpClient();
    var request = HttpRequest.newBuilder()
        .uri(URI.create(url))
        .header("Accept", "application/json")
        .timeout(Duration.ofSeconds(30))
        .build();
    return client.send(request, HttpResponse.BodyHandlers.ofString());
}
```

```java
// File: process_csv.java - Process a CSV file

import java.nio.file.*;
import java.util.*;
import java.util.stream.*;

record Person(String name, int age, String city) {
    static Person fromCsv(String line) {
        var parts = line.split(",");
        return new Person(parts[0].trim(),
                         Integer.parseInt(parts[1].trim()),
                         parts[2].trim());
    }
}

void main(String[] args) throws Exception {
    var file = args.length > 0 ? args[0] : "people.csv";

    List<Person> people;
    try (var lines = Files.lines(Path.of(file))) {
        people = lines
            .skip(1)  // skip header
            .filter(line -> !line.isBlank())
            .map(Person::fromCsv)
            .toList();
    }

    // Stats using streams
    var avgAge = people.stream()
        .mapToInt(Person::age)
        .average()
        .orElse(0);

    var byCity = people.stream()
        .collect(Collectors.groupingBy(Person::city, Collectors.counting()));

    System.out.println("Total: " + people.size());
    System.out.printf("Average age: %.1f%n", avgAge);
    System.out.println("By city: " + byCity);

    // Find oldest per city
    people.stream()
        .collect(Collectors.groupingBy(
            Person::city,
            Collectors.maxBy(Comparator.comparingInt(Person::age))
        ))
        .forEach((city, person) ->
            System.out.println(city + ": " + person.map(Person::name).orElse("none"))
        );
}
```

```java
// File: watch.java - File watcher script

import java.nio.file.*;
import java.nio.file.attribute.*;

void main(String[] args) throws Exception {
    var dir = Path.of(args.length > 0 ? args[0] : ".");
    System.out.println("Watching: " + dir.toAbsolutePath());

    try (var watchService = FileSystems.getDefault().newWatchService()) {
        dir.register(watchService,
            StandardWatchEventKinds.ENTRY_CREATE,
            StandardWatchEventKinds.ENTRY_MODIFY,
            StandardWatchEventKinds.ENTRY_DELETE
        );

        while (true) {
            var key = watchService.take();  // blocks

            for (var event : key.pollEvents()) {
                var kind = event.kind();
                var filename = (Path) event.context();
                System.out.printf("[%s] %s: %s%n",
                    java.time.LocalTime.now(), kind.name(), filename);
            }

            if (!key.reset()) break;
        }
    }
}
```

### Script with Dependencies (JBang)

A standard Java `import` only makes a type name available; it does not install that type's library. JBang reads `//DEPS` before compiling and resolves the listed Maven artifacts. In `group:artifact:version`, the first part identifies the publisher's namespace, the second the library, and the third a specific release.

The script below requests Gson, then uses `Gson` to turn response JSON text into a `JsonObject`. `json.get("title")` looks up one member; `getAsString()` converts that JSON value into a Java string. For a hypothetical body `{"title":"Read","completed":false}`, it prints `Title: Read` and `Done: false`. Actual remote content can change. Use JBang when a small standalone tool needs external libraries; a build tool becomes useful when the application has a longer build/test/release lifecycle.


```bash
# JBang - the real solution for Java scripting with deps
# Install: curl -Ls https://sh.jbang.dev | bash -s - app setup
```

```java
///usr/bin/env jbang "$0" "$@" ; exit $?
//JAVA 25
//DEPS com.google.code.gson:gson:2.10.1
//DEPS org.slf4j:slf4j-simple:2.0.9

import com.google.gson.*;
import java.net.http.*;
import java.net.URI;
import java.util.*;

// With JBang: automatic dependency download!
// Run: jbang script.java  OR  ./script.java (after chmod +x)

void main() throws Exception {
    var client = HttpClient.newHttpClient();
    var request = HttpRequest.newBuilder()
        .uri(URI.create("https://jsonplaceholder.typicode.com/todos/1"))
        .build();

    var response = client.send(request, HttpResponse.BodyHandlers.ofString());

    var gson = new GsonBuilder().setPrettyPrinting().create();
    var json = gson.fromJson(response.body(), JsonObject.class);

    System.out.println("Title: " + json.get("title").getAsString());
    System.out.println("Done: " + json.get("completed").getAsBoolean());
}
```

### Passing Arguments & Environment

Three input channels reach different consumers:

| Input | Example | Read in Java |
|---|---|---|
| Program argument | `java Args.java Ada` | `args[0]` |
| Environment variable | `MY_VAR=demo java Args.java Ada` | `System.getenv("MY_VAR")` |
| JVM system property | `java -Dmy.prop=demo Args.java Ada` | `System.getProperty("my.prop")` |

JVM options must precede the source filename. Text after the filename becomes program arguments, so placing `-Dmy.prop=demo` there would put that string into `args` instead of setting a property. Shell quoting determines argument boundaries: `"Ada Lovelace"` is one string containing a space; unquoted `Ada Lovelace` is two strings.

With argument `Ada`, `Arrays.toString(args)` prints `[Ada]`. With no arguments, the array is `[]`, the program prints its error to standard error, and exit code `1` signals failure to a calling shell. Exit code `0` normally indicates success.


```java
// Args.java — run with Java 25
import java.util.*;

void main(String[] args) {
    // Command line arguments
    System.out.println("Args: " + Arrays.toString(args));

    // Environment variables
    var home = System.getenv("HOME");
    var path = System.getenv().getOrDefault("MY_VAR", "default");

    // System properties (set with -D)
    // Run: java -Dmy.prop=value --source 25 script.java
    var prop = System.getProperty("my.prop", "not set");

    // Exit codes
    if (args.length == 0) {
        System.err.println("No args provided");
        System.exit(1);
    }
}
```

### Script with JVM Flags

`-Xmx512m` limits the Java heap, not the whole process's memory use. The sample prints the JVM-reported maximum heap in MiB; the exact value can depend on JVM allocation choices. `--enable-preview` opts into preview language/API behavior on the selected release; it is unnecessary for Java 25's compact source-file syntax. The shebang below uses Java 25; a Java 21 preview example must be compiled and run by JDK 21 with the matching flags.


```java
#!/usr/bin/env -S java --source 25 --enable-preview -Xmx512m
// Multiple flags in shebang
// --enable-preview: use preview features
// -Xmx512m: limit heap

void main() {
    // preview features available
    long mem = Runtime.getRuntime().maxMemory();
    System.out.println("Max memory: " + mem / 1024 / 1024 + "MB");
}
```

---

## Quick Reference: What to Use When

```
DATA CONTAINERS       → records
RESTRICT HIERARCHY    → sealed classes + permits
OPTIONAL RESULT      → Optional
TYPE CHECKING         → instanceof pattern matching
COMPLEX BRANCHING     → pattern matching switch
CONCURRENT I/O        → virtual threads
BOUNDED CONTEXT       → scoped values (Java 25+)
FUNCTIONAL PIPELINES  → streams + lambdas + method refs
CUSTOM STREAM OPS     → gatherers (Java 24+)
ORDERED COLLECTIONS   → sequenced collections API
SIMPLE SCRIPTS        → compact source files + void main() (Java 25+)
SCRIPTS + DEPS        → JBang
```

---

## Key Mindset Shifts Since 2018

```
Data carriers with boilerplate        → Records for transparent data
❌ class + main boilerplate for scripts → ✅ void main() / compact source files
Many independent blocking I/O tasks    → Consider virtual threads
Bounded, read-only context binding      → Consider ScopedValue
Possibly absent return value            → Consider Optional
❌ instanceof + cast                    → ✅ instanceof pattern matching
❌ complex if/else type dispatch        → ✅ pattern matching switch
❌ custom stream workarounds            → ✅ gatherers
❌ verbose switch statements            → ✅ switch expressions with ->
```

# Java 8→25: Before & After Examples

---

## Java 8: Lambdas & Method References

### Anonymous Classes → Lambdas

Both blocks pass behavior to an API. `sort` calls the comparator with pairs of names; a negative result puts the first name earlier, zero treats the pair as equal for ordering, and a positive result puts it later. After either sort, printing `names` gives `[Alice, Bob, Charlie]`.

The anonymous class explicitly names `Comparator<String>` and overrides `compare`. In the lambda, the surrounding `sort` call supplies that target type, so Java can infer that `a` and `b` are strings. `names.sort(String::compareTo)` forwards the first name as the receiver and the second as the method argument. A GUI listener's `e` is supplied later by a click; a thread's zero-argument `Runnable` is invoked after `start()` schedules it.


```java
// ❌ BEFORE (Java 7)
List<String> names = Arrays.asList("Charlie", "Alice", "Bob");

Collections.sort(names, new Comparator<String>() {
    @Override
    public int compare(String a, String b) {
        return a.compareTo(b);
    }
});

button.addActionListener(new ActionListener() {
    @Override
    public void actionPerformed(ActionEvent e) {
        System.out.println("clicked");
    }
});

new Thread(new Runnable() {
    @Override
    public void run() {
        System.out.println("running");
    }
}).start();
```

```java
// ✅ AFTER (Java 8)
List<String> names = Arrays.asList("Charlie", "Alice", "Bob");

Collections.sort(names, (a, b) -> a.compareTo(b));
// or even shorter:
names.sort(String::compareTo);

button.addActionListener(e -> System.out.println("clicked"));

new Thread(() -> System.out.println("running")).start();
```

---

### For Loops → Streams

Read the pipeline from the source toward the terminal operation. All four input names have more than three characters, so `filter` retains them all. `map` produces uppercase names, `sorted` orders them, and `collect` builds `[ALICE, BOB, CHARLIE, DAVE]`. The original `names` list keeps its contents and order.

`map(String::toUpperCase)` is the compact form of `.map(name -> name.toUpperCase())`; neither spelling mutates each original `String`. Use the loop when you need to debug a complicated multi-step body; use the pipeline when the sequence of operations reads naturally as the task.


```java
// ❌ BEFORE
List<String> names = Arrays.asList("Alice", "Bob", "Charlie", "Dave");
List<String> result = new ArrayList<>();

for (String name : names) {
    if (name.length() > 3) {
        result.add(name.toUpperCase());
    }
}
Collections.sort(result);
```

```java
// ✅ AFTER
List<String> result = names.stream()
    .filter(name -> name.length() > 3)
    .map(String::toUpperCase)
    .sorted()
    .collect(Collectors.toList());
```

---

### Null Checks → Optional

These methods intentionally have different return types. The first returns the fallback string itself; the second returns an optional and lets the caller choose what to do when absent. Each optional `map` skips its function once an earlier value is absent. A null user, null address, or null city therefore leads to an empty optional; a city `"Paris"` leads to a present `"PARIS"`.

`orElse("UNKNOWN")` unwraps that result with a default. `ifPresentOrElse` prints either the value or the fallback and was added in Java 9; the rest of this example uses Java 8 Optional operations. For expensive fallback work, `orElseGet(() -> loadDefault())` computes the fallback only when needed, whereas `orElse(loadDefault())` evaluates the argument before the call.


```java
// ❌ BEFORE
public String getUpperCaseCity(User user) {
    if (user != null) {
        Address address = user.getAddress();
        if (address != null) {
            String city = address.getCity();
            if (city != null) {
                return city.toUpperCase();
            }
        }
    }
    return "UNKNOWN";
}

// Caller
String city = getUpperCaseCity(user);
if (city != null) {
    System.out.println(city);
}
```

```java
// ✅ AFTER
public Optional<String> getUpperCaseCity(User user) {
    return Optional.ofNullable(user)
        .map(User::getAddress)
        .map(Address::getCity)
        .map(String::toUpperCase);
}

// Caller
getUpperCaseCity(user).ifPresentOrElse(
    System.out::println,
    () -> System.out.println("UNKNOWN")
);

// Or with default
String city = getUpperCaseCity(user).orElse("UNKNOWN");
```

---

### Manual Aggregations → Stream Collectors

A **collector** describes how to combine incoming elements into a final result. `groupingBy(Person::getDepartment)` chooses a key for each person, creates one bucket per department, and appends each person to its bucket. Adding a downstream collector changes what each bucket accumulates.

For Engineering employees with salaries `100` and `200`, and Marketing with salary `90`, the grouped map has two Engineering people and one Marketing person. `counting()` produces Engineering `2L`, Marketing `1L`; `averagingDouble(...)` produces Engineering `150.0`, Marketing `90.0`. The `L` denotes a `long`; counting returns `Long`, explaining the type change from the manual count map. Map iteration order is not guaranteed here.


```java
// ❌ BEFORE
List<Person> people = getPeople();

// Group by department
Map<String, List<Person>> byDept = new HashMap<>();
for (Person p : people) {
    String dept = p.getDepartment();
    if (!byDept.containsKey(dept)) {
        byDept.put(dept, new ArrayList<>());
    }
    byDept.get(dept).add(p);
}

// Count per department
Map<String, Integer> countByDept = new HashMap<>();
for (Map.Entry<String, List<Person>> entry : byDept.entrySet()) {
    countByDept.put(entry.getKey(), entry.getValue().size());
}

// Average salary per department
Map<String, Double> avgSalaryByDept = new HashMap<>();
for (Map.Entry<String, List<Person>> entry : byDept.entrySet()) {
    double total = 0;
    for (Person p : entry.getValue()) {
        total += p.getSalary();
    }
    avgSalaryByDept.put(entry.getKey(), total / entry.getValue().size());
}
```

```java
// ✅ AFTER
List<Person> people = getPeople();

Map<String, List<Person>> byDept = people.stream()
    .collect(Collectors.groupingBy(Person::getDepartment));

Map<String, Long> countByDept = people.stream()
    .collect(Collectors.groupingBy(
        Person::getDepartment,
        Collectors.counting()
    ));

Map<String, Double> avgSalaryByDept = people.stream()
    .collect(Collectors.groupingBy(
        Person::getDepartment,
        Collectors.averagingDouble(Person::getSalary)
    ));
```

---

## Java 9: Collection Factories

The factory calls produce the same listed values with fewer construction steps. For `Map.of("one", 1, "two", 2)`, read alternating arguments as key/value pairs: `"one" → 1`, then `"two" → 2`. `Map.entry` packages each pair explicitly for `ofEntries`.

The factory results cannot have entries added, removed, or replaced; `new ArrayList<>(list)` makes a mutable copy. Unlike a wrapper around a separately retained mutable list, a factory list has no backing list available to mutate. Set and map display order is unspecified, so assert membership/key lookup rather than a particular printed ordering.


```java
// ❌ BEFORE
List<String> list = new ArrayList<>();
list.add("a");
list.add("b");
list.add("c");
list = Collections.unmodifiableList(list);

Set<String> set = new HashSet<>();
set.add("x");
set.add("y");
set = Collections.unmodifiableSet(set);

Map<String, Integer> map = new HashMap<>();
map.put("one", 1);
map.put("two", 2);
map.put("three", 3);
map = Collections.unmodifiableMap(map);
```

```java
// ✅ AFTER
List<String> list = List.of("a", "b", "c");
Set<String> set  = Set.of("x", "y");
Map<String, Integer> map = Map.of(
    "one", 1,
    "two", 2,
    "three", 3
);

// More than 10 entries use ofEntries
Map<String, Integer> big = Map.ofEntries(
    Map.entry("one",   1),
    Map.entry("two",   2),
    Map.entry("three", 3),
    Map.entry("four",  4)
    // ... unlimited entries
);
```

---

## Java 10: var

The inferred types are determined from the complete initializer. `var iterator = map.entrySet().iterator()` saves typing but requires knowing the type of `map` to understand the result. By contrast, `var data = new ArrayList<Map<String, List<Integer>>>()` leaves the element type visible on the right.

Nested angle brackets describe nested containers: `Map<String, List<Integer>>` maps a string key to a list of integer values. For example, `Map.of("scores", List.of(10, 20))` has that shape; `data.add(...)` adds one such map to the outer list. Prefer explicit types when inference makes readers chase declarations.


```java
// ❌ BEFORE - Redundant type declarations
ArrayList<Map<String, List<Integer>>> data = new ArrayList<Map<String, List<Integer>>>();
Iterator<Map.Entry<String, Integer>> iterator = map.entrySet().iterator();
HttpURLConnection connection = (HttpURLConnection) url.openConnection();

for (Map.Entry<String, List<Person>> entry : groupedPeople.entrySet()) {
    String department = entry.getKey();
    List<Person> employees = entry.getValue();
    // ...
}
```

```java
// ✅ AFTER
var data = new ArrayList<Map<String, List<Integer>>>();
var iterator = map.entrySet().iterator();
var connection = (HttpURLConnection) url.openConnection();

for (var entry : groupedPeople.entrySet()) {
    var department = entry.getKey();
    var employees  = entry.getValue();
    // ...
}

// Especially useful with streams
var result = people.stream()
    .filter(p -> p.getAge() > 18)
    .collect(Collectors.groupingBy(Person::getDepartment));
```

---

## Java 11: String Methods & HTTP Client

### String Methods

For `s = "  hello  "`, `isBlank()` is `false`, `strip()` returns `"hello"`, `stripLeading()` returns `"hello  "`, and `stripTrailing()` returns `"  hello"`. Blank means every character is whitespace, so `"   ".isBlank()` is `true`; it does not mean any string with outer spaces.

`text.lines()` returns a stream of lines without the line terminators. In this section, `.toList()` needs Java 16 or later; on Java 11 use `.collect(Collectors.toList())`. Choose `strip` when Java's Unicode-aware whitespace definition matches the task; `trim` has an older, narrower character rule.


```java
// ❌ BEFORE
String s = "  hello  ";

// Check blank
boolean blank = s.trim().isEmpty();  // trim doesn't handle unicode whitespace

// Split to lines
String[] lines = text.split("\\r?\\n");

// Repeat
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 3; i++) sb.append("ha");
String repeated = sb.toString();

// Strip (had to use Apache Commons or similar)
String stripped = s.trim();  // not unicode-aware
```

```java
// ✅ AFTER
String s = "  hello  ";

boolean blank   = s.isBlank();         // unicode-aware
String stripped = s.strip();           // unicode-aware
String leading  = s.stripLeading();
String trailing = s.stripTrailing();

List<String> lines = text.lines().toList();

String repeated = "ha".repeat(3);      // "hahaha"
```

### HTTP Client

The modern block assembles the same GET request as the older connection code. `.header("Accept", "application/json")` asks for JSON; it does not guarantee the server returns it. Calling `response.body()` retrieves the body already read by `ofString()`. It does not send a second request.

The POST changes the method and supplies a UTF-8 text body. Its text block requires Java 15 even though the HTTP API itself is permanent in Java 11. The async chain produces a future response, extracts its body, prints it, and `.join()` waits for that chain to finish. Inspect the status code explicitly in either style when non-success responses need special handling.


```java
// ❌ BEFORE (HttpURLConnection - painful)
URL url = new URL("https://api.example.com/users");
HttpURLConnection conn = (HttpURLConnection) url.openConnection();
conn.setRequestMethod("GET");
conn.setRequestProperty("Accept", "application/json");
conn.setConnectTimeout(10000);

int status = conn.getResponseCode();

BufferedReader reader = new BufferedReader(
    new InputStreamReader(conn.getInputStream())
);
StringBuilder response = new StringBuilder();
String line;
while ((line = reader.readLine()) != null) {
    response.append(line);
}
reader.close();
conn.disconnect();

String body = response.toString();
```

```java
// ✅ AFTER
var client = HttpClient.newBuilder()
    .connectTimeout(Duration.ofSeconds(10))
    .build();

var request = HttpRequest.newBuilder()
    .uri(URI.create("https://api.example.com/users"))
    .header("Accept", "application/json")
    .GET()
    .build();

var response = client.send(request, HttpResponse.BodyHandlers.ofString());
String body = response.body();
int status   = response.statusCode();

// POST with body
var postRequest = HttpRequest.newBuilder()
    .uri(URI.create("https://api.example.com/users"))
    .header("Content-Type", "application/json")
    .POST(HttpRequest.BodyPublishers.ofString("""
        {"name": "Alice", "age": 30}
        """))
    .build();

// Async - doesn't block
client.sendAsync(request, HttpResponse.BodyHandlers.ofString())
    .thenApply(HttpResponse::body)
    .thenAccept(System.out::println)
    .join();
```

---

## Java 14: Switch Expressions

Assume `day` is a `java.time.DayOfWeek`. With `day = DayOfWeek.TUESDAY`, the first expression assigns `"Weekday"` and the second assigns `7`. The final example's default branch prints `processing: TUESDAY`, computes ordinal `1` times `2`, and yields `2` into `result2`; enum ordinals start at zero.

The semicolon after `};` ends the variable declaration. Exhaustiveness means the expression produces a result (or throws) for every permitted selector value. Covering all seven enum constants removes the need for a default for non-null input. A switch on null still needs separate consideration.


```java
// ❌ BEFORE - Switch statement, fall-through bugs waiting to happen
String result;
switch (day) {
    case MONDAY:
    case TUESDAY:
    case WEDNESDAY:
    case THURSDAY:
    case FRIDAY:
        result = "Weekday";
        break;           // forget this = bug
    case SATURDAY:
    case SUNDAY:
        result = "Weekend";
        break;
    default:
        result = "Unknown";
}

// Calculating with switch was painful
int numLetters;
switch (day) {
    case MONDAY:
    case FRIDAY:
    case SUNDAY:
        numLetters = 6;
        break;
    case TUESDAY:
        numLetters = 7;
        break;
    case THURSDAY:
    case SATURDAY:
        numLetters = 8;
        break;
    case WEDNESDAY:
        numLetters = 9;
        break;
    default:
        throw new IllegalArgumentException(day.toString());
}
```

```java
// ✅ AFTER - Switch expression, returns a value, no fall-through
String result = switch (day) {
    case MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY -> "Weekday";
    case SATURDAY, SUNDAY                             -> "Weekend";
};  // no default needed if all enum cases covered

int numLetters = switch (day) {
    case MONDAY, FRIDAY, SUNDAY    -> 6;
    case TUESDAY                   -> 7;
    case THURSDAY, SATURDAY        -> 8;
    case WEDNESDAY                 -> 9;
};

// Multi-line with yield
int result2 = switch (day) {
    case MONDAY -> 1;
    default -> {
        System.out.println("processing: " + day);
        var value = day.ordinal() * 2;
        yield value;   // return value from block
    }
};
```

---

## Java 15: Text Blocks

The new blocks make the *source code* easier to read while creating ordinary string values. The shown JSON text block has a trailing newline because its closing delimiter is on a separate line; the older concatenation ends at `}`, so the two strings differ in that final character. Keep the delimiter on the final content line when you want no final newline.

For `name = "Ada"`, `.formatted(name)` replaces the `%s` slot with `Ada`. It does not evaluate `${name}` or a Java expression embedded in the string. For SQL with user-supplied values, use a `PreparedStatement` and `?` placeholders; text blocks improve formatting, not query parameter handling.


```java
// ❌ BEFORE - String escaping nightmare
String json = "{\n" +
    "    \"name\": \"Alice\",\n" +
    "    \"age\": 30,\n" +
    "    \"roles\": [\"admin\", \"user\"]\n" +
    "}";

String html = "<html>\n" +
    "    <body>\n" +
    "        <h1>Hello " + name + "</h1>\n" +
    "        <p>Welcome back</p>\n" +
    "    </body>\n" +
    "</html>";

String sql = "SELECT u.name, u.email, o.total " +
    "FROM users u " +
    "JOIN orders o ON u.id = o.user_id " +
    "WHERE u.active = true " +
    "AND o.total > 100 " +
    "ORDER BY o.total DESC";
```

```java
// ✅ AFTER
String json = """
        {
            "name": "Alice",
            "age": 30,
            "roles": ["admin", "user"]
        }
        """;

String html = """
        <html>
            <body>
                <h1>Hello %s</h1>
                <p>Welcome back</p>
            </body>
        </html>
        """.formatted(name);

String sql = """
        SELECT u.name, u.email, o.total
        FROM users u
        JOIN orders o ON u.id = o.user_id
        WHERE u.active = true
        AND o.total > 100
        ORDER BY o.total DESC
        """;
```

---

## Java 16: Records

`new Person("Alice", 30, "Alice@Example.com")` passes the three component values into the compact constructor. It checks the name and age, normalizes the email, and then Java assigns the component fields. The accessor `email()` consequently returns `"alice@example.com"`.

Two `Person` records with equal component values compare equal, even when constructed separately. That helps when using records as map keys or comparing test results. Their fields cannot be reassigned, but `UserProfile`'s `orders` component may still reference a mutable list; a constructor can use `orders = List.copyOf(orders)` to take an unmodifiable snapshot of that list's elements.


```java
// ❌ BEFORE - Boilerplate data class
public final class Person {
    private final String name;
    private final int age;
    private final String email;

    public Person(String name, int age, String email) {
        Objects.requireNonNull(name, "name required");
        if (age < 0) throw new IllegalArgumentException("age negative");
        this.name  = name;
        this.age   = age;
        this.email = email;
    }

    public String getName()  { return name; }
    public int    getAge()   { return age; }
    public String getEmail() { return email; }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Person)) return false;
        Person p = (Person) o;
        return age == p.age &&
            Objects.equals(name,  p.name) &&
            Objects.equals(email, p.email);
    }

    @Override
    public int hashCode() {
        return Objects.hash(name, age, email);
    }

    @Override
    public String toString() {
        return "Person[name=" + name +
               ", age=" + age +
               ", email=" + email + "]";
    }
}
```

```java
// ✅ AFTER - All of the above in ONE line
record Person(String name, int age, String email) {
    // Compact constructor for validation only
    Person {
        Objects.requireNonNull(name, "name required");
        if (age < 0) throw new IllegalArgumentException("age negative");
        email = email.toLowerCase();  // normalize
    }
}

// Usage is identical but accessors have no "get" prefix
Person p = new Person("Alice", 30, "Alice@Example.com");
p.name();   // "Alice"
p.age();    // 30
p.email();  // "alice@example.com"  (normalized)

// equals, hashCode, toString all work automatically
System.out.println(p); // Person[name=Alice, age=30, email=alice@example.com]

// Nesting records - great for API responses
record Address(String street, String city, String country) {}
record Order(String id, double total) {}
record UserProfile(Person person, Address address, List<Order> orders) {}
```

---

## Java 16: instanceof Pattern Matching

`instanceof Circle c` has two outcomes: a matching non-null circle binds `c` and enters the body; any other value skips that branch. The variable's scope follows where the compiler knows the match succeeded. In the equals example, `&&` means later comparisons run only after `other` is available.

For `obj = "abcdef"`, the string branch binds `s`, verifies length `6 > 5`, and prints `Long string: abcdef`. For `"abc"`, the type matches but its guard fails, so that branch prints nothing. Use this form when you need a value as a narrower type for a few statements.


```java
// ❌ BEFORE - Cast after check (redundant)
Object obj = getShape();

if (obj instanceof Circle) {
    Circle c = (Circle) obj;        // redundant cast
    double area = Math.PI * c.getRadius() * c.getRadius();
    System.out.println("Circle area: " + area);
} else if (obj instanceof Rectangle) {
    Rectangle r = (Rectangle) obj; // redundant cast
    double area = r.getWidth() * r.getHeight();
    System.out.println("Rectangle area: " + area);
} else if (obj instanceof String) {
    String s = (String) obj;        // redundant cast
    System.out.println("String length: " + s.length());
}
```

```java
// ✅ AFTER - Pattern variable declared inline
Object obj = getShape();

if (obj instanceof Circle c) {
    double area = Math.PI * c.radius() * c.radius();
    System.out.println("Circle area: " + area);
} else if (obj instanceof Rectangle r) {
    double area = r.width() * r.height();
    System.out.println("Rectangle area: " + area);
} else if (obj instanceof String s && s.length() > 5) {
    // guard condition using the pattern variable directly
    System.out.println("Long string: " + s);
}

// Great for equals() implementations
@Override
public boolean equals(Object obj) {
    // ❌ BEFORE
    // if (!(obj instanceof Person)) return false;
    // Person other = (Person) obj;
    // return this.name.equals(other.name);

    // ✅ AFTER
    return obj instanceof Person other
        && this.name.equals(other.name)
        && this.age == other.age;
}
```

---

## Java 17: Sealed Classes

Sealing controls the allowed direct implementations; it does not supply methods or automatically process instances. In the after example, the records store data, and a separate `area` function handles each alternative. `area(new Rectangle(3, 4))` selects the rectangle case and returns `12.0`.

The type declarations need Java 17; the pattern switch shown with them needs Java 21. Declaring the three permitted alternatives lets that switch omit a catch-all for non-null shapes. A `non-sealed` permitted branch would allow further descendants under that branch; a case for that branch can handle them together.


```java
// ❌ BEFORE - No way to restrict who implements your interface
// Anyone can add a new Shape anywhere in the codebase
public interface Shape {
    double area();
}

// SomeRandomDeveloper.java in another package
public class Hexagon implements Shape { ... }   // you had no idea
public class Blob     implements Shape { ... }  // this exists now

// Processing was risky - you could never know all subtypes
double process(Shape shape) {
    if (shape instanceof Circle) { ... }
    else if (shape instanceof Rectangle) { ... }
    else {
        throw new RuntimeException("Unknown shape: " + shape);
        // this could happen at runtime!
    }
}
```

```java
// ✅ AFTER - Sealed: you control ALL permitted subtypes
public sealed interface Shape
    permits Circle, Rectangle, Triangle {}

// Same named module, or same package when using the unnamed module
public record Circle(double radius)         implements Shape {}
public record Rectangle(double w, double h) implements Shape {}
public record Triangle(double b, double h)  implements Shape {}

// Pattern switch below requires Java 21+, while sealed types need Java 17.
// Compiler verifies all permitted non-null alternatives are covered
double area(Shape shape) {
    return switch (shape) {
        case Circle c    -> Math.PI * c.radius() * c.radius();
        case Rectangle r -> r.w() * r.h();
        case Triangle t  -> 0.5 * t.b() * t.h();
    };
    // If you add Diamond to permits but forget here = COMPILE ERROR
    // Recompile clients when changing the hierarchy; null still needs handling
}
```

---

## Java 21: Pattern Matching for Switch

Take `obj = -4`: the integer pattern matches, binds `i = -4`, its `when i < 0` condition succeeds, and the expression returns `"negative: -4"`. For `obj = List.of("a", "b")`, earlier type tests fail, `List<?> list` matches, and the result is `"list of size 2"`.

`<?>` is an **unbounded wildcard**: a list of some element type that this code does not need to know. You can safely ask its size or read an element as `Object`; you cannot assume the elements are strings. Java generally cannot test `List<String>` at runtime because its element type is erased. Put `case null` explicitly when null is part of the domain.


```java
// ❌ BEFORE - Chained instanceof checks
Object obj = getData();
String description;

if (obj instanceof Integer i) {
    if (i < 0) {
        description = "negative: " + i;
    } else if (i == 0) {
        description = "zero";
    } else {
        description = "positive: " + i;
    }
} else if (obj instanceof String s) {
    if (s.isBlank()) {
        description = "blank string";
    } else {
        description = "string: " + s.toUpperCase();
    }
} else if (obj instanceof List<?> list) {
    description = "list of size " + list.size();
} else if (obj == null) {
    description = "null value";
} else {
    description = "unknown: " + obj.getClass().getName();
}
```

```java
// ✅ AFTER - Pattern matching switch
String description = switch (obj) {
    case Integer i when i < 0  -> "negative: " + i;
    case Integer i when i == 0 -> "zero";
    case Integer i             -> "positive: " + i;
    case String s  when s.isBlank() -> "blank string";
    case String s               -> "string: " + s.toUpperCase();
    case List<?> list           -> "list of size " + list.size();
    case null                   -> "null value";
    default                     -> "unknown: " + obj.getClass().getName();
};
```

---

## Java 21: Record Patterns

A record pattern follows the declared component order. For `new Line(new Point(0, 0), new Point(3, 4))`, `x1 = 0`, `y1 = 0`, `x2 = 3`, and `y2 = 4`; the length calculation returns `5.0`. The equivalent expanded form calls `start()`, `end()`, and each point accessor separately, as the before block shows.

You cannot put literal `0` values directly in a Java 21 record pattern. The origin case below binds `ox` and `oy`, then checks `when ox == 0 && oy == 0`. That separates extraction from a value condition. Nested record patterns also require matching non-null nested records; use simpler type patterns and explicit checks when null components need special handling.


```java
// ❌ BEFORE - Manual destructuring
record Point(int x, int y) {}
record Line(Point start, Point end) {}
record Circle(Point center, double radius) {}

Object shape = getShape();

if (shape instanceof Line l) {
    Point start = l.start();   // manual extraction
    Point end   = l.end();
    int x1 = start.x();        // manual extraction again
    int y1 = start.y();
    int x2 = end.x();
    int y2 = end.y();
    double length = Math.sqrt(Math.pow(x2-x1, 2) + Math.pow(y2-y1, 2));
    System.out.println("Line length: " + length);
}

if (shape instanceof Circle c) {
    Point center = c.center();
    int cx = center.x();
    int cy = center.y();
    System.out.println("Circle at " + cx + "," + cy);
}
```

```java
// ✅ AFTER - Record patterns destructure inline
// Variables are declared and bound in one step
if (shape instanceof Line(Point(var x1, var y1), Point(var x2, var y2))) {
    double length = Math.sqrt(Math.pow(x2-x1, 2) + Math.pow(y2-y1, 2));
    System.out.println("Line length: " + length);
}

if (shape instanceof Circle(Point(var cx, var cy), var r)) {
    System.out.println("Circle at " + cx + "," + cy + " r=" + r);
}

// Shines in switch
String describe(Object shape) {
    return switch (shape) {
        // Destructure and guard in one case
        case Circle(Point(var x, var y), var r) when r > 100
            -> "big circle at %d,%d".formatted(x, y);

        case Circle(Point(var x, var y), var r)
            -> "circle at %d,%d r=%.1f".formatted(x, y, r);

        case Line(Point(var ox, var oy), Point(var x, var y)) when ox == 0 && oy == 0
            -> "line from origin to %d,%d".formatted(x, y);

        case Line(Point(var x1, var y1), Point(var x2, var y2))
            -> "line from %d,%d to %d,%d".formatted(x1, y1, x2, y2);

        default -> "unknown shape";
    };
}
```

---

## Java 21: Virtual Threads

Virtual threads change how tasks are scheduled; futures still carry their results and exceptions. A fixed pool queues tasks once all its workers are occupied. A virtual-thread-per-task executor starts a virtual thread for each submitted task, letting many I/O waits overlap. Your database can still accept only its configured number of connections, so bound pressure on that resource separately.

Close the executor or shut it down after submitting work, and inspect futures when failures matter. Discarding a future can hide a task exception. The structured-concurrency fragment below is specifically a **Java 21 preview** illustration and is not source-compatible with every later preview. Its purpose is to keep related child tasks within their parent's lifetime; use the API documentation for the exact JDK before adopting it.


```java
// ❌ BEFORE - Thread per request, expensive OS threads
// A typical web server handling 10,000 concurrent requests
// could require substantial thread-stack memory (depends on JVM/OS settings)

ExecutorService executor = Executors.newFixedThreadPool(200); // hard limit

for (int i = 0; i < 10_000; i++) {
    executor.submit(() -> {
        // This BLOCKS an OS thread while waiting for DB
        String result = database.query("SELECT ...");  // blocks for 50ms
        // Thread is sleeping, wasting OS resources
        return processResult(result);
    });
}
// Most requests queued waiting for a thread - high latency!
```

```java
// ✅ AFTER - Virtual threads, millions of lightweight threads
// JVM parks virtual threads during blocking, reuses OS threads

ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor();

for (int i = 0; i < 10_000; i++) {  // choose a workload your services can handle
    executor.submit(() -> {
        // Virtual thread is PARKED (not blocking OS thread) during wait
        String result = database.query("SELECT ...");
        return processResult(result);
    });
}

// Spring Boot / web frameworks just need one config change:
// spring.threads.virtual.enabled=true
// Supported components depend on the Spring Boot version/configuration

// Java 21 PREVIEW API: requires JDK 21 --enable-preview; changed in later JDKs.
// Structured approach - tasks tied to scope lifetime
Dashboard handleRequest(String userId) throws Exception {
    try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
        // Fork concurrent tasks
        var userFuture    = scope.fork(() -> fetchUser(userId));
        var ordersFuture  = scope.fork(() -> fetchOrders(userId));
        var profileFuture = scope.fork(() -> fetchProfile(userId));

        scope.join();           // wait for all
        scope.throwIfFailed();  // propagate any errors

        // All results available
        var user    = userFuture.get();
        var orders  = ordersFuture.get();
        var profile = profileFuture.get();

        return new Dashboard(user, orders, profile);
    }
    // scope auto-closed: if ANY task fails, others are cancelled
}
```

---

## Java 21: Sequenced Collections

After adding `z` at both ends and removing both ends, the list is back to `[a, b, c]`. Iterating `list.reversed()` therefore prints `c`, then `b`, then `a`. Merely obtaining the view does not reorder the original list.

A view is still connected to the original: for a mutable list, changing an element through the reversed view changes the corresponding original element. Also, shared method names do not mean every implementation supports every mutation: an unmodifiable list rejects additions, and a sorted set cannot accept arbitrary first/last insertion that would violate its sort order. `getFirst()` throws on an empty collection; `Deque.peekFirst()` instead returns null.


```java
// ❌ BEFORE - Inconsistent first/last access across collection types
List<String> list = new ArrayList<>(List.of("a", "b", "c"));

// Get first/last from List
String first = list.get(0);
String last  = list.get(list.size() - 1);  // verbose

// Add to front of List
list.add(0, "z");  // not obvious

// First/last from Deque was different API
Deque<String> deque = new LinkedList<>(List.of("a", "b", "c"));
String dequeFirst = deque.peekFirst();   // different method name
String dequeLast  = deque.peekLast();

// Reversed iteration was painful
List<String> reversed = new ArrayList<>(list);
Collections.reverse(reversed);          // mutates! need a copy first
for (String s : reversed) { ... }
```

```java
// ✅ AFTER - Consistent API via SequencedCollection interface
List<String> list = new ArrayList<>(List.of("a", "b", "c"));

// Uniform first/last for ALL sequenced collections
String first = list.getFirst();   // "a"
String last  = list.getLast();    // "c"

list.addFirst("z");   // ["z", "a", "b", "c"]
list.addLast("z");    // append
list.removeFirst();
list.removeLast();

// Non-mutating reversed VIEW
for (String s : list.reversed()) {  // no copy needed
    System.out.println(s);
}

// Works the same on LinkedList, TreeSet, LinkedHashMap etc.
LinkedHashMap<String, Integer> map = new LinkedHashMap<>();
map.put("a", 1); map.put("b", 2); map.put("c", 3);

Map.Entry<String,Integer> firstEntry = map.firstEntry(); // ("a", 1)
Map.Entry<String,Integer> lastEntry  = map.lastEntry();  // ("c", 3)
map.reversed().forEach((k, v) -> System.out.println(k + "=" + v));
```

---

## Java 22: Unnamed Variables

`_` documents that a bound value will not be used, and the compiler prevents reading it. In the `UserCreated` pattern, `user` remains available for the welcome-email call while timestamp and request ID are ignored. That is equivalent to extracting all three values and leaving the latter two unused, but the intent is visible immediately.

The counting loop increments once per element; for a list of three items it produces `count = 3`. Prefer `largeList.size()` if the collection's size is all you need. The loop illustrates the syntax; unnamed variables are most useful when an API supplies values that your particular callback or branch does not need.


```java
// ❌ BEFORE - Forced to name variables you never use
try {
    loadConfig();
} catch (IOException e) {     // e is never referenced
    log.warn("Config not found, using defaults");
}

// In pattern matching
switch (event) {
    case UserCreated(var user, var timestamp, var requestId) ->
        // only need user, but must declare all
        sendWelcomeEmail(user);
}

// In for loops
int count = 0;
for (String ignored : largeList) {   // "ignored" naming convention hack
    count++;
}

// Decomposing - only want key
for (Map.Entry<String, List<Order>> entry : ordersByUser.entrySet()) {
    String key = entry.getKey();  // value never used
    process(key);
}
```

```java
// ✅ AFTER - _ signals intentionally unused
try {
    loadConfig();
} catch (IOException _) {    // clearly intentional
    log.warn("Config not found, using defaults");
}

// Only destructure what you need
switch (event) {
    case UserCreated(var user, var _, var _) ->
        sendWelcomeEmail(user);
}

// Clean counting loop
int count = 0;
for (var _ : largeList) {
    count++;
}

// Multiple _ is fine (they're not variables, no name conflict)
for (var _ : list1) {
    for (var _ : list2) {  // would be a compile error with any real name
        count++;
    }
}
```

---

## Java 24: Stream Gatherers

A regular `map` emits one output per input and is best for independent conversions. A window needs to remember neighboring inputs, while a running total needs an accumulator. A gatherer makes that state part of the stream operation rather than an external mutable variable.

Trace `runningMax` for `3, 1, 4`: its initial state is the smallest integer. `3` changes it to `3` and emits `3`; `1` leaves it at `3` and emits `3`; `4` changes it to `4` and emits `4`. The returned `downstream.push(...)` boolean propagates whether downstream still accepts output. Use `Gatherers.scan(() -> Integer.MIN_VALUE, Math::max)` for this common operation; the custom version demonstrates the mechanism.


```java
// ❌ BEFORE - Custom intermediate operations were impossible without hacks
// Had to collect, transform, re-stream, or write complex Spliterators

// Sliding window - had to use index tricks
List<Integer> nums = List.of(1, 2, 3, 4, 5);
List<List<Integer>> windows = new ArrayList<>();
for (int i = 0; i <= nums.size() - 3; i++) {
    windows.add(nums.subList(i, i + 3));
}

// Running total - had to use external state (ugly with streams)
List<Integer> runningTotal = new ArrayList<>();
int sum = 0;
for (int n : nums) {
    sum += n;
    runningTotal.add(sum);
}

// First n distinct by key - no clean stream way
Map<String, Person> seen = new LinkedHashMap<>();
for (Person p : people) {
    seen.putIfAbsent(p.department(), p);
    if (seen.size() == 3) break;
}
List<Person> firstThreeDepts = new ArrayList<>(seen.values());
```

```java
// ✅ AFTER - Gatherers as custom intermediate stream operations
import java.util.stream.Gatherers;

// Built-in: sliding windows
List<List<Integer>> sliding = Stream.of(1,2,3,4,5)
    .gather(Gatherers.windowSliding(3))
    .toList();
// [[1,2,3], [2,3,4], [3,4,5]]

// Built-in: fixed windows (non-overlapping)
List<List<Integer>> chunks = Stream.of(1,2,3,4,5)
    .gather(Gatherers.windowFixed(2))
    .toList();
// [[1,2], [3,4], [5]]

// Built-in: running scan (like running total)
List<Integer> running = Stream.of(1,2,3,4,5)
    .gather(Gatherers.scan(() -> 0, Integer::sum))
    .toList();
// [1, 3, 6, 10, 15]

// Built-in: fold (reduce but as a stream)
Stream.of(1,2,3,4,5)
    .gather(Gatherers.fold(() -> 0, Integer::sum))
    .findFirst();  // Optional[15]

// For the first distinct-by-department example above, retain the loop
// when it expresses the stopping rule more clearly than a custom gatherer.

// Real custom gatherer
Gatherer<Integer, ?, Integer> runningMax = Gatherer.of(
    () -> new int[]{Integer.MIN_VALUE},          // state
    (state, element, downstream) -> {
        state[0] = Math.max(state[0], element);
        return downstream.push(state[0]);        // emit running max
    }
);

Stream.of(3, 1, 4, 1, 5, 9, 2, 6)
    .gather(runningMax)
    .toList();
// [3, 3, 4, 4, 5, 9, 9, 9]
```

---

## Putting It All Together: A Complete Before/After

### Real-World: User Order Processing

This example combines data records, stream grouping, optional maxima, and a sealed success/failure result. The function name says “top spenders,” but its calculation actually selects the **largest single matching order per region**, not total spending per user.

Use these concrete orders to follow its data flow:

| ID | User region | Total | Status |
|---|---|---|---|
| A | East | 20.0 | COMPLETED |
| B | East | 50.0 | COMPLETED |
| C | West | 30.0 | COMPLETED |
| D | East | 99.0 | PENDING |

The first filter removes D. The second removes any order missing a user or region. `groupingBy` forms East `[A,B]` and West `[C]`; downstream `maxBy` produces East `Optional[B]` and West `Optional[C]`. The entry stream unwraps those orders and constructs `{East=50.0, West=30.0}` (display order may differ). `Success` wraps that map; the caller's record pattern extracts it for printing.

For these positive totals the two implementations agree. The modern version deliberately returns `Failure` for no input; it also handles zero/negative totals differently from the old `maxTotal = 0` loop, which never selects them. Its assumptions are a non-null status and non-null order elements. Use the sealed result when callers should handle failure explicitly instead of receiving an ambiguous empty map.


```java
// ❌ BEFORE (Java 7 style)
public class OrderProcessor {

    public Map<String, Double> getTopSpendersByRegion(
            List<Order> orders, String status) {

        Map<String, List<Order>> byRegion = new HashMap<>();
        for (Order order : orders) {
            if (order.getStatus().equals(status) &&
                order.getUser() != null &&
                order.getUser().getRegion() != null) {

                String region = order.getUser().getRegion();
                if (!byRegion.containsKey(region)) {
                    byRegion.put(region, new ArrayList<>());
                }
                byRegion.get(region).add(order);
            }
        }

        Map<String, Double> topSpenders = new HashMap<>();
        for (Map.Entry<String, List<Order>> entry : byRegion.entrySet()) {
            String region = entry.getKey();
            List<Order> regionOrders = entry.getValue();

            Order topOrder = null;
            double maxTotal = 0;
            for (Order order : regionOrders) {
                if (order.getTotal() > maxTotal) {
                    maxTotal = order.getTotal();
                    topOrder = order;
                }
            }

            if (topOrder != null) {
                topSpenders.put(region, maxTotal);
            }
        }

        return topSpenders;
    }
}
```

```java
// ✅ AFTER (Modern Java)

// Data modeled as records
record User(String name, String region) {}
record Order(String id, User user, double total, String status) {}

// Sealed result type - explicit success/failure
sealed interface ProcessResult permits Success, Failure {}
record Success(Map<String, Double> data) implements ProcessResult {}
record Failure(String reason)            implements ProcessResult {}

public class OrderProcessor {

    public ProcessResult getTopSpendersByRegion(
            List<Order> orders, String status) {

        if (orders == null || orders.isEmpty()) {
            return new Failure("no orders provided");
        }

        var result = orders.stream()
            .filter(o -> status.equals(o.status()))
            .filter(o -> o.user() != null && o.user().region() != null)
            .collect(Collectors.groupingBy(
                o -> o.user().region(),
                Collectors.maxBy(Comparator.comparingDouble(Order::total))
            ))
            .entrySet().stream()
            .filter(e -> e.getValue().isPresent())
            .collect(Collectors.toMap(
                Map.Entry::getKey,
                e -> e.getValue().get().total()
            ));

        return new Success(result);
    }
}

// Caller uses pattern matching on the sealed result
var processor = new OrderProcessor();
switch (processor.getTopSpendersByRegion(orders, "COMPLETED")) {
    case Success(var data) ->
        data.forEach((region, total) ->
            System.out.printf("%s: $%.2f%n", region, total));
    case Failure(var reason) ->
        System.err.println("Failed: " + reason);
}
```

---

## Quick Cheat Sheet

```
FEATURE                    JAVA    BEFORE              AFTER
─────────────────────────────────────────────────────────────────
Lambdas                    8       new Runnable(){}    () -> ...
Method refs                8       x -> x.method()     Class::method
Streams                    8       for loops           .stream().filter().map()
Optional                   8       null checks         Optional.ofNullable()
Collection factories       9       add(), add(), add() List.of(a, b, c)
var                        10      Type name = ...     var name = ...
String methods             11      s.trim().isEmpty()  s.isBlank()
HTTP Client                11      HttpURLConnection   HttpClient.newHttpClient()
Switch expression          14      statement+break     -> with return value
Text blocks                15      "line\n" + "..."    """..."""
Records                    16      POJO + boilerplate  record Point(int x, int y){}
instanceof pattern         16      cast after check    instanceof Type t
Sealed classes             17      open interfaces     sealed + permits
Switch pattern matching    21      if/else instanceof  switch with case Type t
Record patterns            21      manual extraction   case Point(var x, var y)
Virtual threads            21      new Thread()        Thread.ofVirtual()
Sequenced collections      21      list.get(size-1)    list.getLast()
Unnamed variables          22      IOException e       IOException _
Stream gatherers           24      external state hack .gather(Gatherers.*)
```
