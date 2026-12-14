# JBang: Complete Guide

JBang runs Java source files while taking care of their compiler, Java version, and library dependencies. Think of it as a launcher around Java: your program remains Java, and special comments tell JBang what it needs before execution.

A first invocation has this flow: read the source header → choose a JDK → resolve/download dependencies → compile → call your program's `main`. Later runs can reuse cached downloads and compilation. Network access is needed when required artifacts are not cached; a cached local program can run with `--offline`.

This guide uses Java 25 for compact source files with methods outside an explicit class. Java 21–24 offered related syntax as a preview; choose Java 25 for these examples without preview flags. A conventional `class Tool { public static void main(String[] args) { ... } }` also works on earlier releases when its other features are supported.

---

## Installation

Choose one installation method appropriate to your machine; the commands are alternatives. An installer sets up the `jbang` command, while a JDK supplies the Java compiler and runtime. JBang can manage JDKs as needed, so “JBang installed” and “this script's required Java version available” are separate checks.

Run `jbang --version` after installation. A version number means your shell found the launcher. If the shell says “command not found,” check whether the installer's bin directory is in `PATH` and reopen the terminal after any shell setup. `java --version` shows the shell's Java; a `//JAVA` directive can make JBang select a different one for a particular script.


```bash
# Mac
brew install jbangdev/tap/jbang

# Linux / Mac (curl)
curl -Ls https://sh.jbang.dev | bash -s - app setup

# SDKMAN (Unix-like shell environments)
sdk install jbang

# Verify
jbang --version
```

Windows PowerShell alternatives:

```powershell
# Installer
iex "& { $(iex (New-Object Net.WebClient).DownloadString('https://ps.jbang.dev')) } app setup"

# Or use Scoop:
scoop bucket add jbangdev https://github.com/jbangdev/scoop-bucket
scoop install jbang
jbang --version
```

---

## Project Structure

A one-file tool can start with only `hello.java`; there is no required `pom.xml` or `build.gradle`. For compact source files, use a filename stem that is a valid Java identifier, such as `resource_demo.java`; a hyphenated stem such as `resource-demo` cannot name the implicitly declared class. Add sibling sources when you want named helper classes, resources when the program needs bundled data, and project configuration when several scripts need the same launcher defaults.

Relative source/resource references in the script belong to that script's location. By contrast, a runtime argument such as `data.csv` is normally resolved by your Java file code against the process's working directory. This distinction matters when launching the script from another directory.


```
my-scripts/
├── hello.java              # single file script
├── fetch_api.java          # single file with deps
├── complex/
│   ├── main.java           # multi-file script
│   └── helper.java
└── .jbang/
    └── jbang.properties    # project config (optional)
```

---

## The JBang Header - All Options

A **directive** is a comment with a meaning to JBang. Java itself ignores `//DEPS`; JBang reads it before invoking Java. Keep directives at the beginning of the file, before imports or declarations, with no space between `//` and the directive name. The block below is an option menu: select the lines you need rather than copying its competing Java-version requirements together. See the [directive reference](https://www.jbang.dev/documentation/jbang/latest/script-directives.html).

Start with this complete example:

```java
// hello.java
//JAVA 25
//DESCRIPTION Greets one person

void main(String[] args) {
    String name = args.length == 0 ? "World" : args[0];
    System.out.println("Hello, " + name + "!");
}
```

`jbang hello.java Ada` prints `Hello, Ada!`. JBang consumes `//JAVA 25` before compiling. At runtime, `args` is `["Ada"]`, `args.length == 0` is false, the conditional expression chooses `args[0]`, and Java concatenates the chosen name into the greeting.

The major header choices have different consumers:

| Directive | Consumer and purpose | Familiar equivalent |
|---|---|---|
| `//JAVA 25` | JBang selects Java 25 | Select that JDK before using `javac`/`java` |
| `//DEPS group:artifact:version` | Resolver makes a library available | Add a build-file dependency |
| `//SOURCES Helper.java` | Compiler sees another source | Compile both source files together |
| `//FILES message.txt` | Build includes a resource | Put data on the runtime classpath |
| `//COMPILE_OPTIONS -parameters` | Compiler records parameter metadata | Pass a flag to `javac` |
| `//RUNTIME_OPTIONS -Xmx512m` | JVM limits the heap | Pass a flag to `java` |

`//DEPS com.google.code.gson:gson:2.10.1` identifies the publisher namespace `com.google.code.gson`, artifact `gson`, and release `2.10.1`. It resolves the library and its transitive dependencies. `import com.google.gson.Gson;` then lets Java use the short name `Gson`; the import alone cannot download the jar.

For example, this dependency is equivalent to a Maven `<dependency>` with matching `groupId`, `artifactId`, and `version`:

```xml
<dependency>
  <groupId>com.google.code.gson</groupId>
  <artifactId>gson</artifactId>
  <version>2.10.1</version>
</dependency>
```

Use fixed versions when a script must behave consistently for other people. Updating that version is a deliberate library upgrade, independent of changing your Java version.

The first `///usr/bin/env jbang ...` line is a shell/Java trick for direct Unix execution. Java sees a `//` comment; a shell interpreting the executable file runs `/usr/bin/env jbang`, passes `"$0"` as the script path and `"$@"` as the original arguments, and exits with JBang's status. You can omit it when always invoking `jbang file.java`. `chmod +x` changes the file's execute permission; it does not compile the program.


```java
///usr/bin/env jbang "$0" "$@" ; exit $?

// ─── JAVA VERSION ───────────────────────────────────────────
//JAVA 25
//JAVA 25+          // minimum version, use whatever is higher
//JAVA 17+

// ─── DEPENDENCIES (Maven coordinates) ───────────────────────
//DEPS com.google.code.gson:gson:2.10.1
//DEPS org.slf4j:slf4j-simple:2.0.9
//DEPS io.quarkus:quarkus-rest-client:3.6.0

// Multiple on one line
//DEPS com.google.guava:guava:32.1.3-jre commons-io:commons-io:2.15.0

// ─── COMPILE OPTIONS ────────────────────────────────────────
//COMPILE_OPTIONS --enable-preview
//COMPILE_OPTIONS -parameters

// ─── RUNTIME OPTIONS (JVM flags) ────────────────────────────
//RUNTIME_OPTIONS -Xmx512m
//RUNTIME_OPTIONS -Xms256m -Xmx512m
//RUNTIME_OPTIONS --enable-preview
//RUNTIME_OPTIONS -Dfile.encoding=UTF-8

// ─── SOURCES (multi-file) ───────────────────────────────────
//SOURCES helper.java
//SOURCES utils/*.java
//SOURCES **/*.java

// ─── RESOURCE FILES ─────────────────────────────────────────
//FILES resource.properties
//FILES META-INF/MANIFEST.MF=manifest.mf

// ─── GAV (if publishing this script as artifact) ────────────
//GAV com.mycompany:my-tool:1.0.0

// ─── DESCRIPTION ────────────────────────────────────────────
//DESCRIPTION Fetches data from API and formats as table

void main() {
    System.out.println("Hello JBang!");
}
```


### Bundled Resources and Runtime Files

`//FILES` includes data in the built application; a path supplied at runtime refers to a file outside it. A bundled default is useful when every installation needs the same starting value.

Create `message.txt` next to this source, containing exactly `Hello from a resource` followed by a newline:

```java
// resource_demo.java
//JAVA 25
//FILES message.txt

import java.nio.charset.StandardCharsets;

void main() throws Exception {
    try (var input = getClass().getResourceAsStream("/message.txt")) {
        if (input == null) throw new IllegalStateException("Missing message.txt");
        String message = new String(input.readAllBytes(), StandardCharsets.UTF_8);
        System.out.print(message);
    }
}
```

`jbang resource_demo.java` prints `Hello from a resource`. The leading `/` in `getResourceAsStream` means the classpath resource root, not your filesystem root. The call returns an input stream; `readAllBytes()` consumes its bytes; `new String(..., UTF_8)` decodes them; `print` preserves the file's existing newline. Try-with-resources closes the stream.

The external-file equivalent is `Files.readString(Path.of(args[0]))`, launched as `jbang external.java ./message.txt`. Choose a bundled resource for defaults shipped with the program and an external path for user-selected input that changes independently. Neither `//FILES` nor an `import` automatically reads the data into a variable.

---

## Running Scripts

Read a launch as `jbang [launcher options] script [program arguments]`. Launcher options configure compilation or the JVM. Arguments after the script are strings delivered to `main(String[] args)` and interpreted by your program.

```bash
jbang -Dgreeting=Hi hello.java "Ada Lovelace"
```

Here `System.getProperty("greeting")` is `"Hi"`, and `args` contains one value, `"Ada Lovelace"`. `-D` does not create an environment variable. To pass a path with spaces, quote it for the shell in the same way.

Remote URLs, catalog aliases, and Maven coordinates are different ways to identify the program to run. A URL retrieves source; `group:artifact:version` identifies a published artifact with an entry point. A library jar without a suitable main class is not automatically a command-line application.

For a local no-network check, `jbang --offline hello.java Ada` either runs from available resources or fails because a JDK/dependency is missing. `--fresh` asks for fresh resources; use it deliberately because it may involve downloads and recompilation.


```bash
# Run a local file
jbang hello.java

# Run with arguments
jbang hello.java Alice 42

# Run directly from URL
jbang https://raw.githubusercontent.com/user/repo/main/hello.java

# Run from GitHub (shorthand)
jbang user/repo/hello.java

# Run from GitHub Gist
jbang https://gist.github.com/user/abc123def456

# Run specific version from Maven Central
jbang com.mycompany:my-cli-tool:1.0.0

# Run with JVM flags
jbang -Dmy.prop=value hello.java

# Run with extra classpath
jbang --cp extra.jar hello.java

# Verbose output (see what's happening)
jbang --verbose hello.java

# Force re-download dependencies
jbang --fresh hello.java
```

---

## Script Examples

### Hello World (Minimal)

`main` is the entry point. Its zero-argument form means this sample does not inspect command-line arguments. `System.out.println` writes one line to standard output, so either launch below prints:

```text
Hello from JBang!
```

The direct executable route delegates to JBang through the first line. Both routes compile and run the same Java body; no `javac` command is required at the terminal.


```java
///usr/bin/env jbang "$0" "$@" ; exit $?
//JAVA 25

void main() {
    System.out.println("Hello from JBang!");
}
```

```bash
chmod +x hello.java
./hello.java         # run directly like a shell script
# OR
jbang hello.java
```

---

### HTTP Client + JSON

This sample has two data formats: the HTTP body is a `String` containing JSON text; the parsed result is a Java `Todo[]` array of records. Gson bridges those formats. A record gives each parsed todo named accessors: `id()`, `title()`, and `completed()`.

Follow one controlled response body:

```json
[
  {"id": 7, "title": "Read the guide", "completed": true},
  {"id": 8, "title": "Try the example", "completed": false}
]
```

`client.send` waits for that response. The status check rejects non-200 responses. `gson.fromJson(body, Todo[].class)` asks for an **array** of `Todo`; `Todo[].class` is Java's runtime type token for that target. `Arrays.stream` visits each todo, `limit(10)` retains up to ten, and `forEach` prints the formatted row. Ignoring padding, the rows are `7 ✓ Read the guide` and `8 ✗ Try the example`.

`%-5d` prints a left-aligned integer in at least five columns, `%-8s` does the same for a string, and `%n` adds a line separator. `condition ? a : b` chooses one value: completed `true` becomes `✓`; `false` becomes `✗`. The lambda `t -> ...` is a function invoked for each todo; `t` is that element, not a global variable.

The URL must return a JSON **array**. The `/todos/1` endpoint returns one object and needs `Todo.class` instead of `Todo[].class`. The commands below keep the array endpoint. Choose an HTTP/JSON script for small reports and automation; add explicit validation/error handling before relying on external response shapes.


```java
///usr/bin/env jbang "$0" "$@" ; exit $?
//JAVA 25
//DEPS com.google.code.gson:gson:2.10.1

import com.google.gson.*;
import java.net.http.*;
import java.net.URI;
import java.util.*;

record Todo(int id, String title, boolean completed) {}

void main(String[] args) throws Exception {
    var url = args.length > 0
        ? args[0]
        : "https://jsonplaceholder.typicode.com/todos";

    var client  = HttpClient.newHttpClient();
    var request = HttpRequest.newBuilder()
        .uri(URI.create(url))
        .header("Accept", "application/json")
        .build();

    var response = client.send(request, HttpResponse.BodyHandlers.ofString());

    if (response.statusCode() != 200) {
        System.err.println("Error: " + response.statusCode());
        System.exit(1);
    }

    var gson = new Gson();
    var todos = gson.fromJson(response.body(), Todo[].class);

    // Print as table
    System.out.printf("%-5s %-8s %s%n", "ID", "DONE", "TITLE");
    System.out.println("-".repeat(60));

    Arrays.stream(todos)
        .limit(10)
        .forEach(t -> System.out.printf(
            "%-5d %-8s %s%n",
            t.id(),
            t.completed() ? "✓" : "✗",
            t.title()
        ));
}
```

```bash
jbang todos.java
jbang todos.java "https://jsonplaceholder.typicode.com/todos?_limit=1"
```

---

### CLI Tool with PicoCLI

Picocli turns command-line strings into typed fields before calling your business logic. An **annotation** is metadata attached to a class, field, or method; `@Command`, `@Parameters`, and `@Option` tell Picocli how to perform that conversion.

For `jbang fileinfo.java . --recursive --extension .java --sort size`, the path field receives `Path.of(".")`, `recursive` becomes `true`, `extension` becomes `".java"`, and `sortBy` becomes `"size"`. Picocli then invokes `call()`. Without those options the boolean stays `false`, extension stays `null`, and the declared default sort is `"name"`.

The handwritten equivalent would scan `args`, recognize option names, validate missing values, parse paths, print help, and finally call the file-listing function. Picocli handles those repeated mechanics. `Callable<Integer>` says that `call` returns an `Integer` result and can throw; here that result is the process exit code. The `<>` type argument is part of Java's generics syntax, not an option value.

After parsing, `Files.walk` includes descendant paths while `Files.list` lists immediate children. The regular-file filter drops directories; the extension filter retains every file when extension is null, otherwise checks its suffix. Each switch branch constructs a sorted list, then the display loop prints one row per file and the total. Sizes use integer division: `1536` bytes formats as `1KB`, not `1.5KB`. Dates depend on local files and timezone, so only a controlled fixture can have fixed full output.

Use a CLI parser once flags, defaults, and help are part of the user interface. For one positional string, checking `args.length` directly is often enough. File streams should be closed after collecting their paths, as shown below.


```java
///usr/bin/env jbang "$0" "$@" ; exit $?
//JAVA 25
//DEPS info.picocli:picocli:4.7.5
//DEPS com.google.code.gson:gson:2.10.1

import picocli.CommandLine;
import picocli.CommandLine.*;
import java.nio.file.*;
import java.util.*;
import java.util.concurrent.Callable;

@Command(
    name        = "fileinfo",
    description = "Display information about files",
    mixinStandardHelpOptions = true,  // adds --help and --version
    version     = "fileinfo 1.0"
)
class FileInfo implements Callable<Integer> {

    @Parameters(
        index       = "0",
        description = "File or directory to inspect"
    )
    Path path;

    @Option(
        names       = {"-r", "--recursive"},
        description = "Recurse into directories"
    )
    boolean recursive;

    @Option(
        names       = {"-e", "--extension"},
        description = "Filter by extension (e.g. .java)"
    )
    String extension;

    @Option(
        names       = {"-s", "--sort"},
        description = "Sort by: name, size, date",
        defaultValue = "name"
    )
    String sortBy;

    public static void main(String[] args) {
        int code = new CommandLine(new FileInfo()).execute(args);
        System.exit(code);
    }

    @Override
    public Integer call() throws Exception {
        if (!Files.exists(path)) {
            System.err.println("Path not found: " + path);
            return 1;
        }

        List<Path> files;
        try (var stream = recursive ? Files.walk(path) : Files.list(path)) {
            files = stream
                .filter(Files::isRegularFile)
                .filter(p -> extension == null || p.toString().endsWith(extension))
                .toList();
        }

        // Sort
        var sorted = switch (sortBy) {
            case "size" -> files.stream()
                .sorted(Comparator.comparingLong(p -> p.toFile().length()))
                .toList();
            case "date" -> files.stream()
                .sorted(Comparator.comparingLong(p -> p.toFile().lastModified()))
                .toList();
            default -> files.stream()
                .sorted(Comparator.comparing(Path::toString))
                .toList();
        };

        // Display
        System.out.printf("%-50s %10s %s%n", "FILE", "SIZE", "MODIFIED");
        System.out.println("-".repeat(80));

        sorted.forEach(p -> {
            var file = p.toFile();
            System.out.printf("%-50s %10s %s%n",
                p.getFileName(),
                formatSize(file.length()),
                new java.util.Date(file.lastModified())
            );
        });

        System.out.printf("%nTotal: %d files%n", sorted.size());
        return 0;
    }

    String formatSize(long bytes) {
        if (bytes < 1024)        return bytes + "B";
        if (bytes < 1024 * 1024) return (bytes / 1024) + "KB";
        return (bytes / 1024 / 1024) + "MB";
    }
}
```

```bash
jbang fileinfo.java .
jbang fileinfo.java . --recursive --extension .java --sort size
jbang fileinfo.java --help
```

---

### Database Script (JDBC)

JDBC is Java's standard interface to a database driver. `//DEPS` supplies H2's driver; the `jdbc:h2:mem:...` URL selects an in-memory database for this process. The sample creates a table, inserts five rows, queries them, and discards the in-memory state when the process ends. It does not connect to a company database.

A `Connection` represents a session. A `PreparedStatement` contains SQL with `?` slots; calls such as `setString(1, "Alice")` bind values to those slots, numbered from **1**. For the first row, the bindings are name `Alice`, department `Engineering`, and salary `95000`; `executeUpdate()` inserts the row. Binding values keeps data separate from SQL syntax.

A query returns a `ResultSet` positioned before its first row. `while (rs.next())` advances one row at a time; `getString("name")` and other getters read that row. The helper converts each row into an `Employee` record, so its caller can format Java objects without knowing JDBC cursor rules.

The salary-ordered names are Diana, Alice, Bob, Charlie, Eve. Engineering's average is `95000` across three people; Marketing's is `70000` across two. The printed averages round with `%.0f`. Try-with-resources closes connections, statements, and result sets when their blocks finish, including on exceptions. Use this pattern for short data checks or controlled migrations; real persistent updates need transaction and rollback decisions appropriate to that database.


```java
///usr/bin/env jbang "$0" "$@" ; exit $?
//JAVA 25
//DEPS com.h2database:h2:2.2.224
//DEPS org.slf4j:slf4j-nop:2.0.9

import java.sql.*;
import java.util.*;

record Employee(int id, String name, String dept, double salary) {}

void main() throws Exception {
    // H2 in-memory database - great for scripts and testing
    var url = "jdbc:h2:mem:testdb;DB_CLOSE_DELAY=-1";

    try (var conn = DriverManager.getConnection(url, "sa", "")) {
        setup(conn);
        seedData(conn);
        runQueries(conn);
    }
}

void setup(Connection conn) throws Exception {
    try (var stmt = conn.createStatement()) {
        stmt.execute("""
        CREATE TABLE employees (
            id     INT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
            name   VARCHAR(100),
            dept   VARCHAR(50),
            salary DOUBLE
        )
        """);
    }
}

void seedData(Connection conn) throws Exception {
    var sql = "INSERT INTO employees (name, dept, salary) VALUES (?, ?, ?)";
    try (var stmt = conn.prepareStatement(sql)) {
        var data = List.of(
            new Object[]{"Alice",   "Engineering", 95000},
            new Object[]{"Bob",     "Engineering", 88000},
            new Object[]{"Charlie", "Marketing",   72000},
            new Object[]{"Diana",   "Engineering", 102000},
            new Object[]{"Eve",     "Marketing",   68000}
        );

        for (var row : data) {
            stmt.setString(1, (String) row[0]);
            stmt.setString(2, (String) row[1]);
            stmt.setInt(3,    (Integer) row[2]);
            stmt.executeUpdate();
        }
    }
}

void runQueries(Connection conn) throws Exception {
    // All employees
    System.out.println("=== ALL EMPLOYEES ===");
    query(conn, "SELECT * FROM employees ORDER BY salary DESC")
        .forEach(e -> System.out.printf(
            "%-10s %-15s $%.0f%n",
            e.name(), e.dept(), e.salary()
        ));

    // Average salary by dept
    System.out.println("\n=== AVG SALARY BY DEPT ===");
    try (var stmt = conn.createStatement();
         var rs = stmt.executeQuery("""
            SELECT dept, AVG(salary) as avg_sal, COUNT(*) as headcount
            FROM employees
            GROUP BY dept
            ORDER BY avg_sal DESC
            """)) {
        while (rs.next()) {
            System.out.printf("%-15s $%.0f  (%d people)%n",
                rs.getString("dept"),
                rs.getDouble("avg_sal"),
                rs.getInt("headcount")
            );
        }
    }
}

List<Employee> query(Connection conn, String sql) throws Exception {
    var result = new ArrayList<Employee>();
    try (var stmt = conn.createStatement();
         var rs = stmt.executeQuery(sql)) {
        while (rs.next()) {
            result.add(new Employee(
                rs.getInt("id"),
                rs.getString("name"),
                rs.getString("dept"),
                rs.getDouble("salary")
            ));
        }
    }
    return result;
}
```

---

### Multi-File Script

`//SOURCES` tells JBang which extra source files to compile with the entry script. It does not run each file's methods. In this example, `main.java` owns the entry point, `ApiClient` owns HTTP retrieval, and `Formatter` owns JSON-to-text formatting. All compiled classes share the script's resolved dependencies.

The value flow is `base URL + path` → request → response body string → JSON array → one object at a time → formatted string → `println`. `new ApiClient(...)` constructs an object and stores the base URL in its field. `client.get(...)` invokes that object's method; `return ...body()` passes the fetched string back to `main`, which passes it into `formatter.toTable(data)`.

For response `[{"id":1,"title":"Read"}]`, the formatter appends an `id` line, a `title` line, and a separator. Gson's `JsonElement.toString()` keeps JSON quotation around the title, so the title value displays as `"Read"`. Object-member ordering depends on the input; this formatter is a vertical key/value report, despite its `toTable` name.

Choose helper files when they give responsibilities useful names or can be reused by several scripts. A small `main` plus two focused classes is easier to follow than introducing a full project solely to split one long file.


```
project/
├── main.java
├── ApiClient.java
└── Formatter.java
```

```java
///usr/bin/env jbang "$0" "$@" ; exit $?
// main.java
//JAVA 25
//DEPS com.google.code.gson:gson:2.10.1
//SOURCES ApiClient.java
//SOURCES Formatter.java

void main(String[] args) throws Exception {
    var client    = new ApiClient("https://jsonplaceholder.typicode.com");
    var formatter = new Formatter();

    var data = client.get("/todos?_limit=5");
    System.out.println(formatter.toTable(data));
}
```

```java
// ApiClient.java
import java.net.http.*;
import java.net.URI;

public class ApiClient {
    private final String baseUrl;
    private final HttpClient client = HttpClient.newHttpClient();

    public ApiClient(String baseUrl) {
        this.baseUrl = baseUrl;
    }

    public String get(String path) throws Exception {
        var request = HttpRequest.newBuilder()
            .uri(URI.create(baseUrl + path))
            .build();
        return client.send(request, HttpResponse.BodyHandlers.ofString()).body();
    }
}
```

```java
// Formatter.java
import com.google.gson.*;

public class Formatter {
    private final Gson gson = new GsonBuilder().setPrettyPrinting().create();

    public String toTable(String json) {
        var array = JsonParser.parseString(json).getAsJsonArray();
        var sb    = new StringBuilder();

        for (var element : array) {
            var obj = element.getAsJsonObject();
            obj.entrySet().forEach(e ->
                sb.append("%-15s: %s%n".formatted(e.getKey(), e.getValue()))
            );
            sb.append("-".repeat(40)).append("\n");
        }
        return sb.toString();
    }
}
```

```bash
jbang main.java
```

---

## JBang App - Install Scripts as Commands

`jbang app install` creates a launcher in JBang's application bin directory. After that directory is in `PATH`, the shell can find the command by name. It does not turn every script into a native executable or install a command for every user on the machine.

If `hello.java` prints a greeting from `args[0]`, `jbang app install --name greet hello.java` lets `greet Ada` reach the same Java entry point with argument `Ada`. The installed command supplies the script reference for you. Use an installed app for a tool you run repeatedly; use `jbang file.java` while editing or for occasional commands. Updating the installed reference and editing the Java program are separate operations.


```bash
# Install a script as a named command
jbang app install fileinfo.java

# Now run it from anywhere
fileinfo . --recursive

# Install from URL
jbang app install https://raw.githubusercontent.com/user/repo/main/tool.java

# Install with a specific name
jbang app install --name greet hello.java

# List installed apps
jbang app list

# Uninstall
jbang app uninstall fileinfo

# Update
jbang app update fileinfo
```

---

## JBang Init - Templates

A template is starter source code. `jbang init hello.java` writes a file; it does not run your finished program. Open the generated file to see its directives and entry point, edit its body, then run it with `jbang hello.java`.

A `cli` template saves Picocli setup; it is useful when you already need options/help. A basic hello template keeps the first program smaller. Template names depend on the installed catalogs, so list them before choosing one. Generate into a new filename while learning to avoid overwriting a file you already edited.


```bash
# List available templates
jbang template list

# Create from template
jbang init hello.java                    # basic script
jbang init --template=cli mytool.java    # picocli CLI
jbang init --template=qcli mytool.java  # quarkus CLI
jbang init --template=hello hello.java  # hello world

# See all templates
jbang template list
```

---

## Dependency Management

The classpath is the set of locations Java searches for your program's classes and libraries. A dependency tree explains **why** each library is present; a classpath lists the resolved jar locations. `jbang info classpath hello.java` shows that resolved classpath, not a graphical dependency tree.

Build, export, and run answer different questions:

```bash
jbang build hello.java
# Compiles/prepares and caches the program; does not call main.
jbang hello.java Ada
# Prepares if needed, then calls main with Ada.
jbang export fatjar --output hello.jar hello.java
# Creates a distributable jar containing program/dependencies.
java -jar hello.jar Ada
# Runs that artifact with a compatible Java runtime.
```

The last run prints the program's normal greeting. A fat jar packages Java bytecode and libraries; the receiving machine still needs Java. A native export uses GraalVM's native-image tooling to create a platform-specific executable and has different reflection/resource requirements. Choose the simplest artifact your recipients can run.


```bash
# Search Maven Central from command line
jbang gavsearch@jbangdev gson
jbang gavsearch@jbangdev jackson

# Show resolved classpath
jbang info classpath hello.java

# Export a jar referring to locally available dependencies
jbang export local --output ./hello-local.jar hello.java

# Export as fatjar (single executable jar)
jbang export fatjar --output hello.jar hello.java
java -jar hello.jar  # run the fatjar

# Export as native binary (requires GraalVM)
jbang export native hello.java
```

---

## Catalog - Share Collections of Scripts

A **catalog** is a JSON address book mapping short aliases to program references. An alias chooses the script; it does not contain the script's implementation. In `jbang hello@mytools Ada`, `hello` is the alias, `mytools` identifies the catalog, and `Ada` is a runtime argument.

Given the JSON below, JBang locates the `hello` entry, resolves its `script-ref` relative to the catalog, loads `hello.java`, processes that file's header, and finally invokes its main method. The expanded equivalent is running the resolved `hello.java` path directly. An app installation can then make that reference a plain shell command.

Use catalogs to share several tools under stable names. Use a URL pinned to a reviewed tag/commit when reproducing an exact version matters; a catalog tracking a moving branch can change as its owner updates it. The [catalog documentation](https://www.jbang.dev/documentation/jbang/latest/alias_catalogs.html) describes local and remote lookup.

The catalog contents must be valid JSON: put the filename in prose, not a `//` comment inside the file.


```bash
# Create a catalog
# jbang-catalog.json in your git repo root

# Use scripts from a catalog
jbang alias@user/repo           # GitHub
jbang mytool@myorg/tools        # org repo

# Add alias to local catalog
jbang catalog add mytools https://github.com/me/my-jbang-tools/blob/main/jbang-catalog.json

# List catalogs
jbang catalog list

# Run from catalog
jbang tool@mytools
```

```json
{
  "aliases": {
    "hello": {
      "script-ref": "hello.java",
      "description": "Says hello"
    },
    "fileinfo": {
      "script-ref": "fileinfo.java",
      "description": "File information tool",
      "java-options": "-Xmx256m"
    }
  }
}
```

---

## Environment & Configuration

Configuration provides defaults for JBang commands; it is separate from data read by your Java program. For example, `run.java=25` tells JBang which JDK to choose, while `System.getenv("REPORT_FORMAT")` reads an environment variable inside the running program. Setting one does not automatically create the other.

Configuration keys follow command/option names. A global setting affects later invocations on this account; a local properties file can override it for a directory tree. Inspect effective values and origins before changing a shared setup:

```bash
jbang config list --show-origin
jbang config list --show-available
# Set a project-local default rather than a user-wide one:
jbang config set --file=. run.java 25
```

That last command creates/updates the local properties file; it does not execute a Java program. A per-script `//JAVA` requirement keeps the script's own compatibility needs visible to recipients. See [configuration](https://www.jbang.dev/documentation/jbang/latest/configuration.html) for the option-to-key mapping.


```bash
# Set default Java version
jbang config set run.java 25

# See all config
jbang config list

# Set custom Maven repo
jbang config set run.repos central,myrepo=https://my.nexus.com/repository/maven-public

# Maven repository proxy settings are configured in ~/.m2/settings.xml.
# A Java application's own HTTP proxy is a separate runtime concern.

# Cache location
# Linux/Mac: ~/.jbang/cache
# Windows:   %USERPROFILE%\.jbang\cache

# Clear cache
jbang cache clear

# Clear dependency cache specifically
jbang cache clear --deps
```

---

## Using Snapshot & Custom Deps

A **repository** answers “where can the resolver fetch this artifact?”; a dependency coordinate answers “which artifact/version does the program require?” A `-SNAPSHOT` version identifies a changing development build. Fixed releases are easier to reproduce; snapshots are useful while collaborating on an unpublished change.

A private library is not configured by importing its package. JBang must first find its jar in an explicitly available repository and authenticate if required. Keep repository identity (`mycompany`) consistent with the matching server ID in Maven settings. Credentials belong in settings/environment-backed configuration, described in the private-repository section below.


```java
///usr/bin/env jbang "$0" "$@" ; exit $?
//JAVA 25

// Snapshot versions
//DEPS com.example:my-lib:1.0.0-SNAPSHOT
//REPOS mavencentral,snapshots=https://oss.sonatype.org/content/repositories/snapshots

// Local Maven repo (your own built jars)
//DEPS com.mycompany:my-local-lib:1.0.0
//REPOS mavencentral,local

// Private Nexus / Artifactory
//REPOS mycompany=https://nexus.mycompany.com/repository/maven-public

// For auth, use a matching <server><id>myrepo</id> in settings.xml.
//REPOS myrepo=https://nexus.company.com/repo

void main() {
    System.out.println("Using custom deps!");
}
```

---

## JBang in CI/CD

A CI runner starts with a fresh workspace and may lack your local JDK, dependency cache, and credentials. The workflow checks out source, installs the launcher, and runs the same command a developer would run. Exit code zero passes the step; an uncaught Java exception or explicit nonzero exit fails it.

The Dockerfile separates image creation from container startup. `COPY` puts source in the image; `jbang build` resolves/compiles while building the image; `ENTRYPOINT` runs the application when a container starts. This can reuse build-time caches, but an image containing a Java 25 compact script also needs a compatible Java 25 runtime. External API calls happen only if the running Java body performs them; compiling is not the same as running `main`.


### A Local Build Task with Predictable Results

A build task is just a program that checks input or produces an artifact and signals success/failure. JBang handles its Java build; the task's body performs the project's work. This example converts a small text file into a numbered report without libraries or network calls:

```java
// report.java
//JAVA 25

import java.nio.file.*;
import java.util.*;

void main(String[] args) throws Exception {
    if (args.length != 2) {
        System.err.println("Usage: report.java <input> <output>");
        System.exit(2);
    }
    Path input = Path.of(args[0]);
    Path output = Path.of(args[1]);
    List<String> lines = Files.readAllLines(input);
    List<String> report = new ArrayList<>();
    for (int i = 0; i < lines.size(); i++) {
        String text = lines.get(i).strip();
        if (!text.isEmpty()) report.add((i + 1) + ": " + text);
    }
    Files.write(output, report);
    System.out.println("Wrote " + report.size() + " lines");
}
```

For an `input.txt` containing these three lines:

```text
  alpha

beta
```

Run:

```bash
jbang report.java input.txt report.txt
```

Standard output is `Wrote 2 lines`; `report.txt` contains:

```text
1: alpha
3: beta
```

The shell supplies two argument strings. `Path.of` converts them to paths; `readAllLines` loads a list; the index loop strips each string and skips the blank one. The line number uses the original index plus one, which explains `3: beta`. `Files.write` creates/replaces the output only after the list is built. If reading or writing fails, the uncaught exception yields a nonzero process result; the success message is not reached.

The expanded-loop style makes the numbering rule visible. A stream can also transform lines, but an index is helpful here because output depends on each line's original position. Use this pattern for small code-generation and validation tasks; use a streaming reader for files that should not fit entirely in memory.

### Running the Task in Automation

```yaml
# GitHub Actions
name: Run JBang Script
on: [push]

jobs:
  run:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup JBang
        uses: jbangdev/setup-jbang@main

      - name: Run script
        run: jbang hello.java

      - name: Run with args
        run: jbang process_data.java --input data.csv --output result.json
```

```dockerfile
# Dockerfile
FROM eclipse-temurin:25-jdk-alpine

# Install JBang
RUN curl -Ls https://sh.jbang.dev | bash -s - app setup
ENV PATH="/root/.jbang/bin:$PATH"

WORKDIR /app
COPY *.java .

# Pre-download dependencies (cache in layer)
RUN jbang build myapp.java

ENTRYPOINT ["jbang", "myapp.java"]
```

---

## Debugging & Troubleshooting

Classify the stage before changing anything. “Cannot resolve dependency” happens before your main method; a compiler error points to Java syntax/type checking; an exception with your method in the stack trace happens during program execution. A print statement in `main` cannot diagnose a resolution failure that prevents compilation.

`--verbose` shows launcher/resolver activity. `jbang build file.java` checks preparation without application side effects; if that succeeds but a run fails, inspect the runtime inputs and Java code. A debugger stops inside the running JVM so you can inspect `args`, record fields, or loop values; attaching it does not fix missing dependencies.


```bash
# See verbose output - what JBang is doing
jbang --verbose hello.java

# See generated code / classpath
jbang info classpath hello.java
jbang info tools hello.java

# Compile/cache without executing main
jbang build hello.java

# Debug mode - attach debugger on port 4004
jbang --debug hello.java
# Then in IntelliJ/VS Code: attach remote debugger to localhost:4004

# Custom debug port
jbang --debug=5005 hello.java

# Run with specific Java installation
JAVA_HOME=/usr/lib/jvm/java-25 jbang --java 25 hello.java

# Force fresh download (if dep seems corrupt)
jbang --fresh hello.java

# Show what java is being used
jbang jdk list
jbang jdk default 25
```

---

## JBang manages JDKs too

A **JDK** supplies both a compiler and a runtime. Managing it through JBang is useful when one script needs Java 17 and another needs Java 25. `jdk install` downloads an installation; `jdk default` chooses a default; `--java` chooses for a single launch. None of these upgrades an existing Java library dependency.

Use an exact major version when source/preview compatibility matters. `//JAVA 25+` allows newer releases; `//JAVA 25` asks for that major release. A vendor suffix chooses a distribution and may depend on the providers supported by your JBang version. Inspect the available list before assuming a particular vendor/version identifier exists.


```bash
# List available JDKs to install
jbang jdk list --available

# Install a specific JDK (downloads automatically!)
jbang jdk install 25
jbang jdk install 17

# List installed JDKs
jbang jdk list

# Set default
jbang jdk default 25

# Use specific JDK for one run
jbang --java 17 hello.java

# Use Temurin, GraalVM etc
jbang jdk install 25-graalvm
jbang jdk install 25-temurin
```

---

## Quick Reference

```
COMMAND                              WHAT IT DOES
────────────────────────────────────────────────────────────────
jbang init hello.java                Create new script
jbang hello.java                     Run script
./hello.java                         Run directly (after chmod +x)
jbang hello.java arg1 arg2           Run with args
jbang --debug hello.java             Debug on port 4004
jbang --fresh hello.java             Force re-download deps
jbang --verbose hello.java           Verbose output
jbang export fatjar hello.java       Build executable jar
jbang export native hello.java       Build native binary
jbang app install hello.java         Install as command on your PATH
jbang app list                       List installed apps
jbang jdk list                       List JDKs
jbang jdk install 21                 Download JDK 21
jbang gavsearch@jbangdev gson                    Search Maven Central
jbang cache clear                    Clear default JBang caches
jbang info classpath hello.java      Show resolved classpath

HEADER DIRECTIVES
────────────────────────────────────────────────────────────────
//JAVA 25                            Require Java 25
//DEPS group:artifact:version        Add Maven dependency
//SOURCES other.java                 Include other source files
//FILES config.properties            Include resource files
//RUNTIME_OPTIONS -Xmx512m             JVM flags at runtime
//COMPILE_OPTIONS --enable-preview   Compiler flags
//REPOS myrepo=https://...           Custom Maven repo
//DESCRIPTION My script              Script description
//GAV com.example:tool:1.0          Maven coordinates for publishing
```


# Private Maven Repositories with JBang: Comprehensive Guide

---

## Why This Matters

Most JBang tutorials only show `mavencentral` dependencies. But in the real world, your company almost certainly has:

- An **internal Nexus or Artifactory** instance hosting proprietary libraries
- **Snapshot repositories** for pre-release artifacts
- **GitHub Packages** for org-level artifact sharing
- A **mirror** that proxies Maven Central for security/compliance reasons

A dependency failure can mean the coordinate is wrong, the repository is unavailable, or authentication failed. Read the resolver error to distinguish those cases; a later Java error handler cannot run until dependencies have been resolved and the program compiled.

This guide covers every approach, when to use each one, and the exact pitfalls to avoid.

---

## Understanding How JBang Resolves Dependencies

A **Maven coordinate** is an address inside a repository, not a Java package name or an HTTP API URL. For `com.mycompany:internal-sdk:2.1.0`, the conventional artifact path ends with `com/mycompany/internal-sdk/2.1.0/internal-sdk-2.1.0.jar`. Metadata describes which other artifacts it needs. A Java `import com.mycompany.sdk.ApiClient` names a class inside the resolved library and need not mirror the artifact ID exactly.

Keep three separate identities straight:

| Identity | Example | Used for |
|---|---|---|
| Artifact coordinate | `com.mycompany:internal-sdk:2.1.0` | Choose library/version |
| Repository ID | `mycompany` | Match repository to server credentials |
| Repository URL | `https://nexus.../maven-public` | Locate repository contents |

Changing the Java import cannot fix a failed repository login; changing a password cannot fix a misspelled artifact version. Diagnose the stage that failed.


Before diving into configuration, it helps to know what JBang is doing under the hood.

JBang resolves Maven artifacts and their transitive dependencies. You describe the requested artifact with coordinates and its repository with a separate directive. When you write:

```java
//DEPS com.mycompany:internal-sdk:2.1.0
//REPOS myrepo=https://nexus.mycompany.com/repository/maven-public
```

JBang will:
1. Look for a usable cached/local artifact
2. Consult configured remote repositories when resolution requires it
3. Apply repository credentials, fetch metadata/jars, and resolve dependencies
4. Compile only after resolution succeeds; report a resolution error otherwise

The `//REPOS` line controls **where** JBang looks. The credentials control **whether** it can authenticate to get there.

```
Script Header         JBang             Nexus/Artifactory
─────────────         ─────             ─────────────────
//REPOS myrepo=... ──► resolves ──────► authenticates with
//DEPS com.x:y:1.0     coordinates      matching settings.xml server IDs
                       checks cache     downloads artifact
                       ◄─────────────── returns jar
```

---

## Approach 1: Environment Variables Through Maven Settings

Use environment variables for credential **values** and Maven settings to associate them with a repository **ID**. Keep the script's `//REPOS` line explicit and credential-free. This uses the documented settings mechanism instead of adding credential suffixes to repository URLs. [JBang dependency documentation](https://www.jbang.dev/documentation/jbang/latest/dependencies.html) describes server credentials and settings locations.

### Basic Syntax

Create a user-local settings file (merge with an existing one rather than replacing it blindly):

```xml
<!-- ~/.m2/settings.xml -->
<settings>
  <servers>
    <server>
      <id>mycompany</id>
      <username>${env.NEXUS_USER}</username>
      <password>${env.NEXUS_PASS}</password>
    </server>
  </servers>
</settings>
```

The `${env.NAME}` form is Maven settings interpolation: it reads the process environment. It is not Java's `${...}` syntax, a shell expression to paste into Java, or a JBang header directive. Settings interpolation is documented in the [Maven settings reference](https://maven.apache.org/settings.html).

Match its ID in the Java source:

```java
// private_check.java
//JAVA 25
//REPOS central,mycompany=https://nexus.mycompany.com/repository/maven-public
//DEPS com.mycompany:internal-sdk:2.1.0

void main() {
    System.out.println("Dependencies resolved; Java is now running");
}
```

### Full Working Shape

The coordinate and hostname above are placeholders for your organization's real artifact and repository. The program does not need to instantiate the private SDK to demonstrate resolution: JBang resolves every declared dependency before running `main`.

Trace the names: `//DEPS` requests `internal-sdk` version `2.1.0`; `//REPOS` names a remote repository `mycompany`; the settings `<server>` with the same ID supplies its username/password from the environment. The URL can change without changing the server ID, provided that ID still describes the intended credential scope.

The success message appears only after all of those steps succeed. A `401` prevents reaching that message; cached artifacts may allow the program to run without a new remote request. The message alone is therefore not a test that a server accepted a credential on this invocation.

### Setting Up Environment Variables Locally

For a current Bash/zsh session, set the username and read the password without echoing it into terminal history:

```bash
export NEXUS_USER=your-username
read -r -s NEXUS_PASS
export NEXUS_PASS
jbang private_check.java
```

`export` makes a shell variable available to child processes. A variable assigned without exporting may exist in the shell but be absent from the JBang process. In another terminal, set it again or load it through your existing credential-management setup.

For PowerShell, `$env:` sets a process environment variable:

```powershell
$env:NEXUS_USER = "your-username"
# Populate NEXUS_PASS through your credential-management setup.
jbang private_check.java
```

For Windows Command Prompt, `set NEXUS_USER=your-username` applies to the current shell and its child processes. A persistent user environment setting applies to subsequently started processes; it does not retroactively update already-open terminals.

### What Happens If Variables Are Missing?

Do not rely on a single fallback behavior: the resolver's request and error depend on the settings and repository. Check presence **before** invoking JBang when clear setup feedback is required:

```bash
: "${NEXUS_USER:?Set NEXUS_USER before running this command}"
: "${NEXUS_PASS:?Set NEXUS_PASS before running this command}"
jbang private_check.java
```

`${VAR:?message}` is shell parameter expansion: it fails if the variable is unset or empty. It never prints the password value. When both are present, the shell starts JBang; when either is absent, it fails before dependency resolution.

A Java `System.getenv` check in `main` can validate runtime inputs, but cannot prevent a pre-compilation dependency failure. Use the longer [Shell Wrapper Pattern](#shell-wrapper-pattern) when the same checks should be reusable by teammates.

---

## Approach 2: Maven settings.xml

Maven's `settings.xml` centralizes repository authentication for Maven and JBang. Gradle has its own repository/authentication configuration; do not assume it automatically adopts this file.

JBang automatically reads `~/.m2/settings.xml` when resolving dependencies.

### File Location

```
~/.m2/settings.xml          ← user-level (recommended)
JBANG_MAVEN_SETTINGS       ← environment variable selecting another settings path
```

### Full settings.xml Example

```xml
<?xml version="1.0" encoding="UTF-8"?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0
                              http://maven.apache.org/xsd/settings-1.0.0.xsd">

  <!-- ─── SERVER CREDENTIALS ─────────────────────────────────────────────── -->
  <!-- The <id> here must match the <id> in your repositories section below   -->
  <servers>

    <server>
      <id>mycompany-releases</id>
      <username>${env.NEXUS_USER}</username>
      <password>${env.NEXUS_PASS}</password>
    </server>

    <server>
      <id>mycompany-snapshots</id>
      <username>${env.NEXUS_USER}</username>
      <password>${env.NEXUS_PASS}</password>
    </server>

    <!-- GitHub Packages uses your GitHub username + a Personal Access Token -->
    <server>
      <id>github-packages</id>
      <username>${env.GITHUB_USER}</username>
      <password>${env.GITHUB_TOKEN}</password>
    </server>

  </servers>

  <!-- ─── PROFILES ────────────────────────────────────────────────────────── -->
  <profiles>
    <profile>
      <id>company-repos</id>
      <repositories>

        <repository>
          <id>mycompany-releases</id>
          <name>MyCompany Releases</name>
          <url>https://nexus.mycompany.com/repository/maven-releases</url>
          <releases>
            <enabled>true</enabled>
          </releases>
          <snapshots>
            <enabled>false</enabled>
          </snapshots>
        </repository>

        <repository>
          <id>mycompany-snapshots</id>
          <name>MyCompany Snapshots</name>
          <url>https://nexus.mycompany.com/repository/maven-snapshots</url>
          <releases>
            <enabled>false</enabled>
          </releases>
          <snapshots>
            <enabled>true</enabled>
            <!-- Check for new snapshots daily -->
            <updatePolicy>daily</updatePolicy>
          </snapshots>
        </repository>

        <repository>
          <id>github-packages</id>
          <name>GitHub Packages - MyOrg</name>
          <url>https://maven.pkg.github.com/myorg/myrepo</url>
        </repository>

      </repositories>
    </profile>
  </profiles>

  <!-- ─── ACTIVATE PROFILE ────────────────────────────────────────────────── -->
  <activeProfiles>
    <activeProfile>company-repos</activeProfile>
  </activeProfiles>

</settings>
```

### Using It in Scripts

The server entries hold authentication. Keep repositories explicit in the script rather than assuming Maven profile repositories will be imported into every JBang resolver configuration:

```java
///usr/bin/env jbang "$0" "$@" ; exit $?
//JAVA 25

// Explicit repo IDs match the <server> IDs in settings.xml
//REPOS central,mycompany-releases=https://nexus.mycompany.com/repository/maven-releases
//REPOS mycompany-snapshots=https://nexus.mycompany.com/repository/maven-snapshots
//DEPS com.google.code.gson:gson:2.10.1
//DEPS com.mycompany:internal-sdk:2.1.0
//DEPS com.mycompany:data-models:1.5.3-SNAPSHOT

void main() {
    System.out.println("Resolved from private repo via settings.xml");
}
```

Each teammate supplies their own settings values; the shared script declares where its artifacts live. A `<profile>` groups Maven repository settings and `<activeProfiles>` enables a Maven profile; it is a different concept from `<servers>`, which maps IDs to credentials. For this JBang recipe, explicit `//REPOS` declarations make that dependency visible.

### Encrypting Passwords in settings.xml

An encrypted Maven password is an encoded value that Maven-compatible tooling decrypts using a local master-password file. It avoids a plainly readable repository password in settings, but someone with access to both files can still recover it. Environment-backed settings and encrypted stored settings are alternative ways to supply a credential; neither changes the required repository/server ID match.

The following commands are configuration operations, not part of your Java program. Run them only when choosing this storage approach; they write user-local Maven configuration. The displayed brace-delimited values are illustrative, not credentials to copy.


Storing plaintext passwords in `settings.xml` is uncomfortable. Maven has a built-in password encryption mechanism:

```bash
# Step 1: Create a master password
mvn --encrypt-master-password
# Enter your master password when prompted
# Outputs something like: {jSMOWnoPFgsHVpMvz5VrIt5kRbzGpI8u+9EF1iFQyJQ=}

# Step 2: Store it in ~/.m2/settings-security.xml
cat > ~/.m2/settings-security.xml << 'EOF'
<settingsSecurity>
  <master>{jSMOWnoPFgsHVpMvz5VrIt5kRbzGpI8u+9EF1iFQyJQ=}</master>
</settingsSecurity>
EOF

# Step 3: Encrypt your actual password
mvn --encrypt-password
# Enter your Nexus/Artifactory password when prompted
# Outputs: {COQLCE6DU6GtcS5P=}

# Step 4: Use the encrypted form in settings.xml
```

```xml
<server>
  <id>mycompany-releases</id>
  <username>john.smith</username>
  <password>{COQLCE6DU6GtcS5P=}</password>  <!-- encrypted -->
</server>
```

---

## Approach 3: JBang Global Config

JBang configuration supplies command defaults. The `run.repos` key corresponds to `jbang run --repos`, so it can avoid repeating a repository option for your own invocations:

```bash
jbang config set run.repos central,mycompany=https://nexus.mycompany.com/repository/maven-public
jbang config list --show-origin
jbang myapp.java
# Remove the default when it is no longer needed:
jbang config unset run.repos
```

The expanded single-run equivalent is:

```bash
jbang --repos central,mycompany=https://nexus.mycompany.com/repository/maven-public myapp.java
```

The repository list still needs separate authentication through matching settings server IDs. A global default is convenient for one person's environment, but another person does not receive it when copying your `.java` file. Prefer explicit script directives for a shared tool's required repositories, or project-local configuration when a group of tools shares defaults. A generic-looking key such as `repo.mycompany` is not the `run.repos` option.

---

## GitHub Actions: Complete Workflows

### Approach A: Environment Variables from Secrets

GitHub secrets are stored outside the workflow source. A step's `env` map supplies them to its child processes; the settings file uses `${env.NEXUS_USER}` and `${env.NEXUS_PASS}` to read them. A quoted heredoc delimiter preserves those placeholders literally while creating XML.

```yaml
# .github/workflows/run-script.yml
name: Run JBang Script
on: [workflow_dispatch]
jobs:
  run:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: jbangdev/setup-jbang@main
      - name: Create credential mapping
        shell: bash
        run: |
          mkdir -p ~/.m2
          cat > ~/.m2/settings.xml <<'XML'
          <settings>
            <servers>
              <server>
                <id>mycompany</id>
                <username>${env.NEXUS_USER}</username>
                <password>${env.NEXUS_PASS}</password>
              </server>
            </servers>
          </settings>
          XML
      - name: Run script
        env:
          NEXUS_USER: ${{ secrets.NEXUS_USER }}
          NEXUS_PASS: ${{ secrets.NEXUS_PASS }}
        run: jbang myapp.java
```

Its matching script header is:

```java
//JAVA 25
//REPOS central,mycompany=https://nexus.mycompany.com/repository/maven-public
//DEPS com.mycompany:internal-sdk:2.1.0
```

The flow is secret store → process environment → settings interpolation → repository authentication → compilation → `main`. Passing an environment variable to one step does not automatically make it available to a later step. A cache stores downloaded/build artifacts to reduce work; it does not grant repository permissions or replace credentials.

### Approach B: Generate settings.xml in Workflow

The workflow above generates a settings file without writing the secret values into it. The same file can contain multiple `<server>` entries with different IDs and variable names. Each invocation gets only the environment values it needs:

```yaml
- name: Run two tools with the same repository access
  env:
    NEXUS_USER: ${{ secrets.NEXUS_USER }}
    NEXUS_PASS: ${{ secrets.NEXUS_PASS }}
  run: |
    jbang first.java
    jbang second.java
```

Both commands run in the same step, inherit the same environment, and use the same settings file. If the first fails, the step's shell normally stops before the second. A script can still declare a different dependency list; sharing credentials does not share program arguments or outputs.

Avoid inserting secrets into `sed` replacement expressions: `&`, backslashes, delimiters, and XML characters have meanings at different layers. Preserving environment placeholders avoids that substitution problem. If you must generate concrete XML values, use an XML serializer with proper escaping.

### Approach C: GitHub Packages

GitHub Packages is a Maven repository with package-access rules. A workflow token needs both the appropriate permissions and access to the specific package; a token existing does not imply every organization package is readable. See [GitHub's Maven registry authentication documentation](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-apache-maven-registry).

Use this server entry in the generated settings:

```xml
<server>
  <id>github</id>
  <username>${env.GITHUB_USER}</username>
  <password>${env.GITHUB_TOKEN}</password>
</server>
```

The consuming workflow job and step can provide:

```yaml
permissions:
  contents: read
  packages: read
# Under steps:
# - name: Run package consumer
#   env:
#     GITHUB_USER: ${{ github.actor }}
#     GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
#   run: jbang myapp.java
```

The script explicitly declares the repository identity:

```java
//JAVA 25
//REPOS central,github=https://maven.pkg.github.com/myorg/myrepo
//DEPS com.myorg:shared-library:1.0.0
```

`github` must match the settings server ID. `myorg/myrepo` identifies the package's publishing repository, while `com.myorg:shared-library:1.0.0` identifies the artifact itself.

### Approach D: Reusable Workflow for Multiple Repos

A reusable workflow runs a job on its own runner. Files created there do not appear automatically in a separate caller job. Therefore the reusable job should configure settings **and run the tool**, or a composite action should configure settings within the caller's existing job. GitHub documents this boundary in [reusing workflows](https://docs.github.com/en/actions/sharing-automations/reusing-workflows).

A minimal reusable workflow can encapsulate the entire run:

```yaml
# .github/workflows/run-private-tool.yml
name: Run private tool
on:
  workflow_call:
    secrets:
      NEXUS_USER:
        required: true
      NEXUS_PASS:
        required: true
jobs:
  run:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: jbangdev/setup-jbang@main
      - name: Configure repository credentials
        shell: bash
        run: |
          mkdir -p ~/.m2
          cat > ~/.m2/settings.xml <<'XML'
          <settings>
            <servers>
              <server>
                <id>mycompany</id>
                <username>${env.NEXUS_USER}</username>
                <password>${env.NEXUS_PASS}</password>
              </server>
            </servers>
          </settings>
          XML
      - name: Run tool on this runner
        env:
          NEXUS_USER: ${{ secrets.NEXUS_USER }}
          NEXUS_PASS: ${{ secrets.NEXUS_PASS }}
        run: jbang myapp.java
```

Invoke it from another workflow in the same repository:

```yaml
jobs:
  private-tool:
    uses: ./.github/workflows/run-private-tool.yml
    secrets:
      NEXUS_USER: ${{ secrets.NEXUS_USER }}
      NEXUS_PASS: ${{ secrets.NEXUS_PASS }}
```

The caller delegates the whole job. It does not receive a modified `~/.m2` directory afterward. Use this pattern when all repositories should run the same setup and command; use a composite action when each caller needs several custom steps in the same filesystem.

---

## Snapshot Dependencies

A release coordinate such as `2.0.0` is intended to identify a published release. `2.0.0-SNAPSHOT` can resolve to a newer timestamped development build later without a source change. That is useful while testing a library under development and less suitable for reproducing a historical run.

For example, yesterday's snapshot might return a field `title`, while today's adds a required field. The same Java source can therefore compile/run against different library contents on different days. Record the resolved build when investigating such changes, and move to a fixed release when the shared tool needs repeatable behavior. The printed success message below does not identify the exact timestamped build; it only indicates resolution and execution succeeded.


Snapshots need special handling — they can change between builds, so you need to tell JBang where to find them and how often to check for updates.

```java
///usr/bin/env jbang "$0" "$@" ; exit $?
//JAVA 25

// Snapshot repo must be explicitly listed — not included in 'mavencentral'
//REPOS mavencentral,snapshots=https://nexus.mycompany.com/repository/maven-snapshots

//DEPS com.mycompany:bleeding-edge-lib:2.0.0-SNAPSHOT

void main() {
    System.out.println("Using snapshot build!");
}
```

```bash
# Force JBang to re-check for newer snapshot version
# (otherwise it uses cached version even if a newer snapshot exists)
jbang --fresh myapp.java
```

In GitHub Actions, add `--fresh` to always pull the latest snapshot in CI:

```yaml
- name: Run with latest snapshot
  env:
    NEXUS_USER: ${{ secrets.NEXUS_USER }}
    NEXUS_PASS: ${{ secrets.NEXUS_PASS }}
  run: jbang --fresh myapp.java
```

---

## Shell Wrapper Pattern

The wrapper is executed by Bash before Java starts. `set -u` treats an unguarded unset variable as an error; `${NAME:-}` safely substitutes an empty string when absent. `missing=()` creates an array; `missing+=("NEXUS_USER")` appends one missing name; `${#missing[@]}` counts its entries.

With neither variable set, the wrapper lists both names and exits `1`, so JBang is never launched. With both set, it prints `✓ Credentials present` and calls `exec`. `exec` replaces the shell process with JBang so its exit code becomes the wrapper's exit code. `"$@"` forwards each original argument without losing spaces: `./run-myapp.sh "data files/input.csv"` passes one path argument to Java.

This checks presence, not validity: a nonempty expired token passes the shell checks and can still receive an HTTP authentication error later. Use the wrapper for setup feedback and the resolver/server response for authentication diagnosis.


For scripts that must validate credentials **before** attempting resolution, use a shell wrapper. This gives users a clear error message without waiting for a failed download:

```bash
#!/usr/bin/env bash
# run-myapp.sh

set -euo pipefail

# ─── CREDENTIAL CHECK ───────────────────────────────────────────────────────
missing=()

[[ -z "${NEXUS_USER:-}" ]] && missing+=("NEXUS_USER")
[[ -z "${NEXUS_PASS:-}" ]] && missing+=("NEXUS_PASS")

if [[ ${#missing[@]} -gt 0 ]]; then
    echo "❌ Missing required environment variables:"
    for var in "${missing[@]}"; do
        echo "   export $var=<value>"
    done
    echo ""
    echo "These are needed to access the private Maven repository."
    echo "Ask your team lead for the correct values."
    exit 1
fi

echo "✓ Credentials present"

# ─── RUN ────────────────────────────────────────────────────────────────────
exec jbang myapp.java "$@"
```

```bash
chmod +x run-myapp.sh
./run-myapp.sh --input data.csv
```

---

## Multiple Repositories

Each repository entry is another possible source for a requested artifact, not an assignment of particular dependencies to particular servers. The resolver uses metadata, cache state, and repository rules; do not treat comments grouping “public” and “internal” dependencies as access-control rules.

For a public Gson dependency and an internal SDK, include the required public source plus your internal repository (or a company mirror that intentionally serves both). If both servers publish the same coordinate, determine your organization's repository policy rather than relying on a casual ordering change. A repository manager can provide one curated endpoint while its settings keep authentication local.


Real-world projects often need artifacts from several sources simultaneously:

```java
///usr/bin/env jbang "$0" "$@" ; exit $?
//JAVA 25

// ─── REPOS ──────────────────────────────────────────────────────────────────
// Keep IDs aligned with server IDs in settings.xml.
//REPOS central,releases=https://nexus.mycompany.com/repository/maven-releases
//REPOS snapshots=https://nexus.mycompany.com/repository/maven-snapshots
//REPOS partner=https://repo.partner-company.com/maven

// ─── DEPS ───────────────────────────────────────────────────────────────────
// Public
//DEPS com.google.code.gson:gson:2.10.1
//DEPS info.picocli:picocli:4.7.5

// Internal releases
//DEPS com.mycompany:internal-sdk:2.1.0
//DEPS com.mycompany:data-models:1.5.3

// Internal snapshot
//DEPS com.mycompany:new-feature-lib:3.0.0-SNAPSHOT

// Partner library
//DEPS com.partner:integration-kit:4.2.1

void main() {
    System.out.println("All deps resolved from mixed sources!");
}
```

---

## Troubleshooting

### Dependency Not Found

Start with the full coordinate and repository identity, then inspect the resolver error. For example, requesting `internal-sdk:2.1.O` with the letter `O` instead of zero can look like a missing artifact even when authentication is correct. An HTTP 401 points toward authentication, a 404 may mean wrong coordinates or hidden private content, and DNS/TLS failures happen before artifact lookup can complete.

A classpath listing can show what resolved successfully. A Java compiler message `package ... does not exist` may instead mean the dependency was never declared or the expected package is absent in that release. Re-downloading the same wrong version does not correct its API.


```bash
# Step 1: Run with verbose to see what repos JBang is actually trying
jbang --verbose myapp.java 2>&1 | grep -i "trying\|resolv\|error\|404\|401"

# Step 2: Check your resolved classpath
jbang info classpath myapp.java

# Step 3: Force fresh resolution (clear any bad cache)
jbang --fresh myapp.java

# Step 4: Clear dependency cache and retry (requires downloads)
jbang cache clear --deps
jbang myapp.java
```

### 401 Unauthorized

The repository was reached and requested authentication it did not accept. Check whether the server ID matches the repository ID, the environment variables are exported into the actual process, and the token is valid for that host. A password working in a browser does not establish that a repository token has the same permissions or authentication scheme.

The direct `curl` check below is a separate network request using the supplied credentials. If it succeeds while JBang fails, compare IDs/settings selection and proxy/TLS configuration. Do not assume their credential lookup rules are identical.


This means JBang reached the repo but credentials were rejected.

```bash
# Verify env vars are actually set in current shell
echo "User: '$NEXUS_USER'"
echo "Pass length: ${#NEXUS_PASS}"

# Test credentials directly with curl
curl -u "$NEXUS_USER:$NEXUS_PASS" \
  "https://nexus.mycompany.com/repository/maven-public/com/mycompany/internal-sdk/2.1.0/internal-sdk-2.1.0.pom"

# Expected: XML content
# Got 401: wrong credentials
# Got 404: artifact doesn't exist at this path
```

### 403 Forbidden

The server refused access. This often indicates insufficient permission; some servers also use 403 for authentication or policy failures. Contact your Nexus/Artifactory administrator to check repository permissions for your service account.

### SSL / Certificate Errors

TLS trust and repository login are separate layers. A truststore tells a JVM which certificate authorities it trusts; a repository password authenticates an account after a secure connection is established. Fixing a 401 with a truststore will not help, and bypassing certificate checks is not a credential solution.

Also distinguish the JVM running JBang's resolver from the JVM running your program. A runtime option in the script configures the launched application; it may be too late for a dependency download that already failed. Configure the resolver's JVM through your environment/tool setup when that is the failing stage. The commands below illustrate the application's truststore configuration.


Common in corporate environments with internal CAs:

```bash
# Option 1: Point JBang to a custom truststore
jbang --java-options "-Djavax.net.ssl.trustStore=/path/to/truststore.jks -Djavax.net.ssl.trustStorePassword=changeit" myapp.java

# Option 2: Add to script header
```

```java
//RUNTIME_OPTIONS -Djavax.net.ssl.trustStore=/etc/ssl/certs/company-truststore.jks
//RUNTIME_OPTIONS -Djavax.net.ssl.trustStorePassword=changeit
```

### Artifact Resolves Locally But Not in CI

Your local machine may already hold a cached artifact, so a successful local invocation may not test credentials at all. A fresh CI runner also lacks local settings, VPN routes, and manually configured certificates. Compare those inputs explicitly before changing Java source that never reached execution.

For a settings file containing `${env.NEXUS_PASS}`, verify the variable exists in the same step that launches JBang. Creating the XML in an earlier step is enough for the file, but its environment belongs to each process and must be supplied again where used.


Nine times out of ten, this is one of:
1. Secret not added to the repository (check Settings → Secrets)
2. Secret name typo (`NEXUS_PASS` vs `NEXUS_PASSWORD`)
3. The CI service account has different permissions than your personal account
4. Settings use a different repository/server ID, or the credential variables were not passed to this step

Check IDs, file existence, and environment-variable presence without printing the complete settings file. A one-line password masking expression can miss multiline values or other sensitive fields.

---

## Security Checklist

```
✓  Credentials are in environment variables or settings.xml, never in script headers
✓  settings.xml is not committed to version control (.gitignore it)
✓  CI uses service accounts with minimal permissions (read-only to artifact repos)
✓  GitHub secrets are scoped to the environments that need them
✓  Rotate credentials regularly; update secrets when you do
✓  Don't use --verbose in CI logs when credentials are involved (it can expose URLs with embedded tokens)
✓  Restrict access to settings and master-password files; encryption is not account isolation
```

---

## Summary: Which Approach to Use

| Situation | Recommended Approach | Why |
|---|---|---|
| Personal machine, one or two repos | Explicit `//REPOS` + environment-backed settings | Clear repository identity, local credential values |
| Team-shared scripts, company Nexus | `~/.m2/settings.xml` | Scripts stay credential-free and shareable |
| GitHub Actions, Nexus/Artifactory | Generate `settings.xml` in workflow step | Secrets stay in GitHub, scripts stay clean |
| GitHub Actions, GitHub Packages | `settings.xml` with `GITHUB_TOKEN` | No extra secrets needed |
| Unauthenticated internal mirror | `//REPOS` or `run.repos` default | Repository URL needs no credential entry |
| Multiple scripts in same job | Shared settings-creation step | All commands use the same runner filesystem |
