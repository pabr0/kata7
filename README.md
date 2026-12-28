# Kata 7 · CI/CD with GitHub Actions

Software Engineering 2 ULPGC

Pablo Campos Rico


## Goal

Run the tests of the Fibonacci service and client from kata 5 **automatically on a GitHub virtual machine (runner)** on every push, and publish the JAR files as a **GitHub Release** when a version tag is created.

## Structure

```text
kata7/
├── .gitignore
├── .github/workflows/
│   └── tests-and-release.yaml           # CI/CD pipeline
├── pom.xml                              # Parent pom (packaging pom, two modules)
└── applications/
    ├── fibonacci-service/
    │   ├── pom.xml                      # Javalin + Gson, shade plugin (fat JAR)
    │   └── src/
    │       ├── main/java/kata5/
    │       │   ├── Main.java            # Reads id, host, port and Consul URL from args
    │       │   ├── Webservice.java      # GET /?n= and /health, registers in Consul
    │       │   └── Fibonacci.java       # sequence(n)
    │       └── test/java/kata5/
    │           ├── FibonacciTest.java
    │           └── WebserviceTest.java
    └── fibonacci-client/
        ├── pom.xml                      # jar plugin with mainClass
        └── src/
            ├── main/java/kata5/
            │   ├── Main.java            # Infinite loop with random n
            │   └── FibonacciClient.java # request(n) and showResponse(...)
            └── test/java/kata5/
                └── FibonacciClientTest.java
```

- **Parent pom**: defines the modules, Java 27, UTF-8 and the versions of the compiler and surefire plugins. The modules inherit them through `<parent>`.
- **`Fibonacci`** and **`FibonacciClient`** were extracted from `Webservice` and the client `Main`, so the logic can be tested without running the infinite loop or a real server.
- **`Webservice`** returns `400` with `{"error": "n must be an integer between 0 and 47"}` when `n` is missing, not a number or out of range. `47` is the largest `n` whose last term (`1836311903`) fits in an `int`.
- **`init(JavalinConfig)`** is package-private, so the tests can start the routes without registering in Consul.

## Tests

26 JUnit 5 tests. They need neither Docker nor Consul: they start local servers on free ports.

| Class | Tests | What it checks |
|---|---|---|
| `FibonacciTest` | 2 | Empty sequence for `n = 0`, correct sequence for `n = 10` |
| `WebserviceTest` | 15 | `200` + JSON + `X-Node` header, `n = 47` without overflow, `/health`, registration request sent to a fake Consul that answers `503` (the service fails and frees the port), `400` for invalid inputs |
| `FibonacciClientTest` | 9 | URI, method and timeout of the request; output of `showResponse` for `2xx`, a missing `X-Node` header and error codes |

Run them locally from the project root:

```bash
mvn test
```

## CI/CD pipeline

File: `.github/workflows/tests-and-release.yaml`

| Trigger | Jobs |
|---|---|
| Push to `master` or `develop` | `test` |
| Push of a new tag `v*` | `test` → `release` |

- **`test`** (`ubuntu-latest`): checkout, Java 27 (Temurin), `mvn test`, `mvn package -DskipTests`, and upload of `applications/*/target/fibonacci-*.jar` as the artifact `distribution`.
- **`release`**: runs only for a newly created tag and only if `test` passes (`needs: test`). It downloads the artifact and runs `gh release create` with the two JAR files and automatic release notes.
- **Permissions**: `contents: read` by default and `contents: write` only in `release`. The token is the temporary `GITHUB_TOKEN` of each run, so no secrets are needed.

### Create a release

```bash
git tag v1.0
git push origin v1.0
```

The release appears in the *Releases* tab with `fibonacci-service-1.0-SNAPSHOT.jar` and `fibonacci-client-1.0-SNAPSHOT.jar`.

## Dependencies

| Dependency | Version | Use |
|---|---|---|
| JDK | 27 | `static void main()` without `String[] args` |
| `io.javalin:javalin` | 7.2.4 | Web service |
| `com.google.code.gson:gson` | 2.14.0 | JSON |
| `org.junit.jupiter:junit-jupiter` | 5.11.4 | Tests |

## How to run

The service needs Consul and the client needs NGINX, as in kata 5 (`load-balancer/` of kata 5).

```bash
mvn package -DskipTests
java -jar applications/fibonacci-service/target/fibonacci-service-1.0-SNAPSHOT.jar f1 localhost 8081 http://localhost:8500
java -jar applications/fibonacci-client/target/fibonacci-client-1.0-SNAPSHOT.jar
```
