# Getting Started

## Overview

JPro allows you to run your JavaFX applications directly in the browser - no rewriting required. Your app runs on the server, and the browser displays the UI in real time via WebSockets.

This means you can **write once** and deploy to **desktop and web** simultaneously. Users only need a modern browser; no plugins or installations are required.

---

### Key Points

> **Server-side runtime**
>
> Only your application's UI is streamed to the browser. This keeps client devices lightweight and ensures your business logic stays secure.

> **Full JavaFX support**
>
> Most JavaFX APIs work out of the box. The [JPro Platform](https://github.com/JPro-one/JPro-Platform) open source libraries provide useful utilities for web-specific features.

> **Flexible scaling options**
>
> JPro's load balancer supports both multi-user and single-user JVMs, allowing you to scale efficiently according to your application's architecture.

### Prerequisites

Before you start, ensure you have:

| Requirement | Notes |
| --- | --- |
| **Java 17+** | JPro officially supports up to Java 27 |
| **JavaFX 21 - 27** | Ensure your project uses a supported JavaFX version. JavaFX 27 needs Java 25 or newer |
| **Gradle or Maven** | Use whichever suits your preference |
| **Modern Browser** | JPro works on both desktop and mobile browsers so long as there is a stable internet connection |

### Hello World

The quickest way to get started is the [Hello World for Gradle](https://github.com/JPro-one/HelloJPro) or [Maven](https://github.com/JPro-one/HelloJPro-Maven). Clone either, then run:

```bash
# Gradle
./gradlew jproRun

# Maven
mvn jpro:run
```

Your JavaFX app will appear in the browser within seconds.


## Gradle setup

The simplest way to begin is by using **Gradle** as your build tool.
JPro offers a plugin for Gradle that enables you to effortlessly launch JPro from an existing project.

For a straightforward reference project, consider exploring the [HelloJPro-gradle](https://github.com/JPro-one/HelloJPro) example, which is also [available to view online](https://demos.jpro.one/helloworld.html) in our demos.

### `1` Set up Gradle

We generally recommend adding a Gradle wrapper for your project to keep version management simple for all developers.

To set this up for your project, you will need to [download & install Gradle](https://gradle.org/install/).

```html
$ gradle wrapper --gradle-version {gradleVersion} --distribution-type all
```

You only need to set this up once, and other users can use the project without having Gradle installed if they wish by using `./gradlew` commands.

### `2` Create the Gradle scripts

Create the file `settings.gradle` and put it into your **project's root directory**.
Then add the following `buildscript` configuration to the file:

```groovy
buildscript {
  repositories {
    gradlePluginPortal()

    maven {
      url "https://sandec.jfrog.io/artifactory/repo"
    }
  }

  dependencies {
    classpath "one.jpro:jpro-gradle-plugin:2026.5.0"
  }
}
```

Create or open the `build.gradle` file in your **project's root directory**, then add the following configuration.

```groovy
plugins {
    id 'org.openjfx.javafxplugin' version "$javafxPluginVersion"
    id 'jpro-gradle-plugin'
}

version = "$projectVersion"
group = 'one.jpro'

compileJava {
    sourceCompatibility = 21
    targetCompatibility = 21
}

repositories {
    mavenCentral()
}

javafx {
    version = "$javafxVersion"
    modules = ['javafx.controls', 'javafx.fxml']
}

dependencies {
    implementation "one.jpro:jpro-webapi:$jproVersion"
}

application {
    // Define the main class for the application.
    mainClass = 'one.jpro.hellojpro.HelloJPro'
}

jpro {
    // jpro server port
    port = 8080
}
```

The `gradle.properties` file defines all necessary version strings. It looks like the following:

```
projectVersion = 1.0-SNAPSHOT
jproVersion = 2026.5.0
javafxPluginVersion = 0.1.0
javafxVersion = 25.0.4
```

### `3` Run the app

In a terminal session, navigate to the main project directory and enter the command:

```bash
./gradlew jproRun
```

Your app will start running and, by default, will automatically open in your default browser.

## Maven setup

JPro provides a plugin for Maven, which allows you to easily start JPro from an existing project.

For a straightforward reference project, consider exploring the [HelloJPro-Maven](https://github.com/JPro-one/HelloJPro-Maven/) example, which is also [available to view online](https://demos.jpro.one/helloworld.html) in our demos.

### `1` Install Maven

Maven can be downloaded and installed [here](https://maven.apache.org/).

### `2` Create the Maven script

Create the file `pom.xml` and put it into your **project's root directory**.

You can either download a template file [here](https://github.com/JPro-one/HelloJPro-Maven/blob/main/pom.xml) or use the following:

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.example</groupId>
  <artifactId>example-maven</artifactId>
  <version>1.0-SNAPSHOT</version>
  <packaging>jar</packaging>
  <properties>
    <jpro.version>2026.5.0</jpro.version>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <java.version>21</java.version>
    <maven.compiler.source>${java.version}</maven.compiler.source>
    <maven.compiler.target>${java.version}</maven.compiler.target>
    <maven.compiler.release>${java.version}</maven.compiler.release>
    <javafx.version>25.0.4</javafx.version>
  </properties>
  <name>Hello JPro!</name>
  <url>https://www.jpro.one/</url>
  <build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-compiler-plugin</artifactId>
        <version>3.11.0</version>
      </plugin>
      <plugin>
        <groupId>one.jpro</groupId>
        <artifactId>jpro-maven-plugin</artifactId>
        <version>${jpro.version}</version>
        <configuration>
          <mainClassName>com.example.JavaFXApp</mainClassName>
        </configuration>
      </plugin>
    </plugins>
  </build>
  <pluginRepositories>
    <pluginRepository>
      <id>jpro - sandec repository</id>
      <url>https://sandec.jfrog.io/artifactory/repo</url>
    </pluginRepository>
  </pluginRepositories>
  <repositories>
    <repository>
      <id>jpro - sandec repository</id>
      <url>https://sandec.jfrog.io/artifactory/repo</url>
    </repository>
  </repositories>
  <dependencies>
    <dependency>
      <groupId>org.openjfx</groupId>
      <artifactId>javafx-controls</artifactId>
      <version>${javafx.version}</version>
      <scope>compile</scope>
    </dependency>
    <dependency>
      <groupId>org.openjfx</groupId>
      <artifactId>javafx-fxml</artifactId>
      <version>${javafx.version}</version>
      <scope>compile</scope>
    </dependency>
    <dependency>
      <groupId>one.jpro</groupId>
      <artifactId>jpro-webapi</artifactId>
      <version>${jpro.version}</version>
      <scope>compile</scope>
    </dependency>
  </dependencies>
</project>
```

### `3` Run the app

Start a **Terminal session**, move to the **main project directory** and enter the command:

```groovy
mvn jpro:run
```

Now you should see your app running inside your standard browser.

## Build commands

The `gradle` & `maven` JPro plugins provide simple commands to **run your application locally** during development as well as **create a production release**.

---

For users with Gradle installed, you can replace `./gradlew` with `gradle` for all commands.

### Local Development

To test your application during development, the `jproRun` command will run your app on [localhost](http://localhost).

| **JPro Command**                     | **Description**                                                                                                      |
|--------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| `./gradlew jproRun` / `mvn jpro:run` | Runs and opens the application in a new browser tab, starting the main class set in your build.gradle or pom.xml. |
| `ctrl+c`                             | Stops the app / server process running in the current terminal.                                                      |

You can also run your server in the background and manage it using these commands:

| **JPro Command**                             | **Description** |
|----------------------------------------------| --- |
| `./gradlew jproStart` / `mvn jpro:start`     | Starts a single JPro server in the background. |
| `./gradlew jproRestart` / `mvn jpro:restart` | Automatically stops the currently running JPro server before restarting it. |
| `./gradlew jproStop` / `mvn jpro:stop`       | Stops the JPro server running in the background. |

### Production Release & Server Commands

When it's time to release or run your JPro server remotely, you can use the following commands to create a **zip-file** containing a build of the your project, including dependencies for both JPro and the current project.

| Command                    | Release Path                              |
|----------------------------|-------------------------------------------|
| `./gradlew jproRelease`    | `build/distributions/<app-name>-jpro.zip` |
| `mvn jpro:release`         | `target/<app-name>-jpro.zip`              |
| `./gradlew jproReleaseDir` | `build/distributions/<app-name>-jpro/`    |
| `mvn jpro:release-dir`     | `target/<app-name>-jpro/`                 |

In the release folder (unzipped, or produced directly by `jproReleaseDir` / `jpro:release-dir`) you can find a start-script: `bin/start.sh`. Run this to start your JPro server.

# Using JPro

## Build configuration

JPro properties below are available in both Gradle & Maven.

- The Gradle plugin is configured under the `jpro` tag of `build.gradle`.
- The Maven plugin is configured under the `<plugin>` tag of `pom.xml`.

| Property | Default value | Description |
| --- | --- | --- |
| jproVersion | The version of the `jpro-gradle-plugin` | The JPro-version to be used, for example: `2026.5.0` |
| javafxVersion | "auto" | Possible values are `auto`, `latest`, or a specific supported version number e.g. `21`. `auto` and `latest` pick JavaFX 27, which needs Java 25 or newer. |
| openingPath | "/" | On `jproRun` the Browser is automatically opened. This variable defines the path of the opened URL. |
| port | 8080 | The port to which the server should listen. |
| workingDir |  | The working directory of the JPro application. |
| releaseName |  | Sets the name of the zip generated by `jproRelease`. Also, `-jpro` postfix will be added to the resulting filename. If this property is not set, the project name will be used instead. |
| releasePlatforms | ["current"] | Includes the binaries for the specified platforms in the release zip generated by `jproRelease`. Possible values are `linux`, `linux-aarch64`, `mac`, `mac-aarch64`, `win`. Default value is `current`, which means the current platform is included and can be used in combination with the others, otherwise use `all` as shortcut to include them all. |
| jproReleaseFiles | [:] | A map of paths and files, which should be added to the zip, generated by `jproRelease` |
| JVMArgs | [ ] | A list of arguments, which are used to run JPro. |
| openURLOnStartup | true | Tells JPro, whether the Browser should be opened after calling `jproRun` |
| visible | false | If true, an additional window, beside the browser window, hosts the original javafx-application. This is for debugging, only. It impacts the performance negatively. |
| useFontConfig | false | Tells the Server, whether the library fontconfig should be used to resolve fonts. It's deactivated by default to make sure, the font is always the same. |
| useModuleSystem | false | When set to true, all dependencies are loaded as modules. |
| useZGC | true | When set to true, the ZGC is used as the garbage collector. |
| ssl | false | When true, `jproRun` / `jproStart` serve HTTPS with an auto-generated self-signed localhost cert. Dev convenience only; `jproRelease` is unaffected. |
| desktop | `jpro.desktop` from `jpro.conf` | When true, runs the app in desktop mode: one user per JVM, behind the loadbalancer. |
| useLoadbalancer | `false` (`true` in desktop mode) | When true, the app runs behind the JPro Loadbalancer: the release is self-contained and load-balanced (deploy with unzip + `./bin/start.sh`), and the run tasks run it the same way locally on `port`. Configured via the `jpro.loadbalancer` block in `jpro.conf`. With Maven, a load-balanced run builds a release and therefore needs the packaged jar, so use `mvn package jpro:run`. |
| includeWindowsService | false | When true, a Windows release includes `install.bat` to run the app as a Windows service. Needs `nssm.exe` added via `jproReleaseFiles`, see [Windows service](#windows-service). |
| verbose | false | If set to true, the start arguments of the JPro server are printed to the console. |

### JPro-only dependencies with Gradle

In Gradle, `jproOnly` can be used to configure any dependencies which should only be used when running the application as a JPro server.

```jsx
...
dependencies {
  jproOnly "com.mycompany:some-library-jpro-implementation:1.0.0"
}
...
```

### Example `build.gradle` configuration

For Gradle, properties are set inside of `jpro { ... }`.

```jsx
jpro {
  visible = true
  port = 8083
  jproVersion = "2026.5.0"
  openURLOnStartup = false
  openingPath = "/fullscreen/"

  JVMArgs << '-Xmx3500m'    // Sets the memory for the JPro-Server
  

  // The following adds three files to the "data" folder, in the release zip.
  
  // These files have their names changed:
  jproReleaseFiles << JProReleaseFile(new File("target/file1.dat"), "/data/newname1.dat")
  jproReleaseFiles << JProReleaseFile(new File("target/file2.dat"), "/data/newname2.dat")

  // This adds a file with its default file name (file3.dat):
  jproReleaseFiles << JProReleaseFile(new File("target/file3.dat"), "/data/")
}
```

### Example `pom.xml` configuration

Note how for maven, the `version` is set directly under `<plugin>` while other properties are set under the `<configuration>` tag.

```xml
<plugin>
  <groupId>one.jpro</groupId>
  <artifactId>jpro-maven-plugin</artifactId>
  <version>${jproVersion}</version>
  <configuration>
      <visible>false</visible>
      <JVMArgs>
          <JVMArg>arg1</JVMArg>
          <JVMArg>arg2</JVMArg>
      </JVMArgs>
      <mainClassName>one.jpro.hellojpro.HelloJPro</mainClassName>
      <openingPath>/</openingPath>
      
      <jproReleaseFiles>
          <JProReleaseFile>
              <inputFile>${project.build.outputDirectory}/file1.dat</inputFile>
              <outputFile>/data/newname1.dat</outputFile>
          </JProReleaseFile>
          <JProReleaseFile>
              <inputFile>${project.build.outputDirectory}/file2.dat</inputFile>
              <outputFile>/data/newname2.dat</outputFile>
          </JProReleaseFile>
          
          <JProReleaseFile>
              <inputFile>${project.build.outputDirectory}/file3.dat</inputFile>
              <outputFile>/data/</outputFile>
          </JProReleaseFile>
      </jproReleaseFiles>
  </configuration>
</plugin>
```

## JPro config

The following properties can be set in the `jpro.conf` file:

| Property                                  | Default value | Description |
|-------------------------------------------| --- | --- |
| jpro.preventSystemExit                    | false | Prevents calls to `java.lang.System.exit`. Only available up to Java 23: it needs the Java SecurityManager, which Java 24 removed; on Java 18 to 23, start the JVM with `-Djava.security.manager=allow`. |
| jpro.adminUsername                        | "" | The username, to access logs, passwords etc. |
| jpro.adminPassword                        | "" | The password, to access logs, passwords etc. |
| jpro.gcWorkaroundStage                    | true | Activated a workaround for a memory leak in JavaFX when closing a stage. |
| jpro.debug.logResourceAccess              | false | Log resource access bookkeeping and requests. |
| jpro.resourceAccessGracePeriodSeconds     | 30 | Grace window after a resource's last registrant is GC'd during which the browser may still fetch it. Access in the second half logs a WARN. Set to 0 to disable. |
| jpro.logUserInputEvents                   | true | Log all input events. |
| jpro.logConsole                           | true | Redirects the console output to the logging system. |
| jpro.logToJUL                             | false | Redirects the logging to the java.util.logging system. |
| jpro.logToJsonFormat                      | false | Logs the structured messages in JSON format. |
| jpro.logger.resource                      | "" | Location of the new logging configuration accessed as a resource. |
| jpro.logger.file                          | "" | Location of the new logging configuration accessed as a file. |
| jpro.logger.url                           | "" | Location of the new logging configuration accessed as a URL. |
| jpro.onJVMStartup                         | null | A string to a class, which should be executed during the startup of the JVM. |
| jpro.onFXStartup                          | null | A string to a class, which should be executed during the startup of the application, on the JavaFX Application Thread, after the server has started. |
| jpro.onJVMShutdown                        | null | A string to a class, which should be executed during the shutdown of the JVM. The open sessions are closed before, which calls their `Application.stop()`; the JavaFX Application Thread is still available. |
| jpro.forceShutdown                        | 30 | Time (in seconds) the application gets to close, counted from the stop request. After that, JPro prints the running threads to stderr and halts the JVM. `-1` waits as long as the shutdown takes. |
| jpro.addInstanceID                        | false | When true, all requests from the client, contain the current instance ID. |
| jpro.linkUnownedWindowsToFirstInstance    | false | When true, all unowned windows are linked to the first instance. |
| jpro.desktop | false | When true, runs the app in desktop mode: one user per JVM. Mainly for existing desktop apps. See Desktop mode. |
| jpro.maxSessions | -1 | Maximum number of users one JVM serves. `-1` means no limit. |
| jpro.websocketMaxFragmentSize             | 64kb | Max size of a single outbound WebSocket fragment. Larger messages are split into fragments and reassembled. |
| [jpro.parent.pid](http://jpro.parent.pid) | null | The parent process id. When the parent process stops, the JPro server will also stop. |
| jpro.shortcutSource                       | "browser" | Possible values: "server" or "browser". This choice determines whether the server's or browser's OS sets the shortcut key mapping. On Mac, it's usually cmd. |
| jpro.liveCheck                            | "" | When calling `/jpro/status/alive` on the server, the main method of the defined class will be called. If it throws an exception, the server is considered not alive. |
| jpro.debug.delayWS                        | 0 | Adds an artificial delay (in milliseconds) before sending WebSocket messages to the browser. Useful for simulating slow network conditions during development. `0` means no delay. |
| jpro.serverAccessToken                    | "" | When set, all HTTP and WebSocket requests must include a matching `X-JPro-Server-Token` header or they are rejected with 403. Used by the loadbalancer to prevent direct access to JPro instances. Empty means no validation (standalone mode). |
| jpro.security.allowedOrigins              | [] | The single cross-site allow-list (drives CORS, the WebSocket Origin check, and clickjacking's `frame-ancestors`). CSP-style source list: `[]` = same-origin only (default); `["*"]` = any origin; otherwise each entry is `"<scheme>://<host>[:<port>]"` for an exact origin or `"<scheme>://*.<host>[:<port>]"` for a subdomain wildcard. See "Cross-site security headers". |
| jpro.security.contentSecurityPolicy.mode | "strict" | `"strict"` sends the resource CSP (`directives` + `extraSources`); `"off"` sends only `frame-ancestors`, so every form of external/inline loading works as before. |
| jpro.security.contentSecurityPolicy.directives | (hardened default) | Resource half of the CSP, prepended to `frame-ancestors` in every mode. Overwrite to paste your own full policy. Used only when `mode = "strict"`. |
| jpro.security.contentSecurityPolicy.extraSources | {} | Additive sources merged into `directives`, keyed by directive name (e.g. `{ "script-src" = ["https://www.googletagmanager.com"] }`). Use it to allow a third-party script/beacon without restating the policy. A directive absent from the base is created, seeded from `default-src`. |
| jpro.upload.mode                          | "blacklist" | Controls which file types can be uploaded. Possible values: `whitelist` (only listed extensions allowed), `blacklist` (listed extensions blocked), `disabled` (all uploads rejected), `unrestricted` (no server-level filtering). |
| jpro.upload.whitelist                     | [] | List of allowed file extensions when mode is `whitelist`. Each entry should start with `.` (e.g. `[".png", ".jpg", ".pdf"]`). |
| jpro.upload.blacklist                     | [".exe", ".bat", ".sh", ...] | List of blocked file extensions when mode is `blacklist`. The default list blocks dangerous executable and script types. |
| jpro.upload.maxFileSize                   | 2147483648 (2 GB) | Maximum upload file size in bytes. Set to `0` or a negative value to disable the limit. |
| jpro.mirrorCSSToDOM                       | false | When true, JavaFX `styleClass` and `id` are mirrored to the DOM as CSS classes `jpro-<class>` and `jpro-id-<id>`, making rendered nodes inspectable in browser dev tools. |
| jpro.client                               | {} | Client settings sent to the browser at connection start. Keys match the `<jpro-app>` tag attribute names (case-insensitive); attributes set on the tag win. Supported: `nativeScrolling`, `nativeZooming`, `scrollSpeedFactor`, `scrollPixelsPerNotch`, `userSelect`, `fxContextMenu`, `readonly`, `disableEffects`, `disableShadows`, `disableClip`, `disablePointerCapture`, `disableBlockFileDrop`, `disableVirtualKeyboard`, `setThemeColor`, `syncStageAttributes`, `rememberInstanceIDInCookie`, and the `print*` debug flags. |

### Upload Policy

JPro provides a server-level upload policy that restricts which files can be uploaded, independent of per-app `supportedExtensions()` settings. This is useful for security audits and ensures that dangerous file types are blocked even if an application developer forgets to set restrictions.

The policy is configured in `jpro.conf`:

```hocon
jpro.upload {
  mode = "whitelist"
  whitelist = [".png", ".jpg", ".jpeg", ".pdf", ".txt", ".csv", ".zip"]
  maxFileSize = 10485760  // 10 MB
}
```

#### Modes

| Mode | Behavior |
|------|----------|
| `blacklist` (default) | Extensions in the blacklist are blocked; all others are allowed. |
| `whitelist` | Only extensions in the whitelist are allowed; all others are blocked. |
| `disabled` | All file uploads are rejected. |
| `unrestricted` | No server-level filtering is applied. |

The server-level policy is enforced **before** the per-app `supportedExtensions()` check. The effective allowed set is always the intersection of both: the server policy can only make things stricter, never weaker.

Blocked uploads return HTTP 403 with a descriptive error message. Uploads exceeding `maxFileSize` return HTTP 413.

The default blacklist blocks the following extensions:
`.exe`, `.bat`, `.cmd`, `.com`, `.msi`, `.sh`, `.bash`, `.csh`, `.ksh`, `.zsh`, `.ps1`, `.psm1`, `.psd1`, `.dll`, `.so`, `.dylib`, `.jsp`, `.jspx`, `.php`, `.phtml`, `.php3`, `.php4`, `.php5`, `.asp`, `.aspx`, `.ascx`, `.cgi`, `.pl`, `.py`, `.rb`, `.htaccess`, `.htpasswd`, `.war`, `.ear`, `.scr`, `.pif`, `.vbs`, `.vbe`, `.wsf`, `.wsh`, `.ws`

### Cross-site security headers

The single `jpro.security.allowedOrigins` allow-list drives every cross-site response header JPro emits: CORS, the WebSocket Origin check, and clickjacking protection. One allow-list, three protections, no separate knobs.

```hocon
jpro.security {
  allowedOrigins = ["https://*.partner.example"]
}
```

#### Embedding policy

- `[]` (default): same-origin only. Cross-origin WS upgrades are refused.
- `["*"]`: any origin; responds with `Access-Control-Allow-Origin: *`. Use only when you intentionally need wildcard cross-origin embedding.
- Source list: each entry is either `"<scheme>://<host>[:<port>]"` (exact origin) or `"<scheme>://*.<host>[:<port>]"` (any subdomain). Matching is case-insensitive on scheme and host. On a match, the server echoes the Origin and adds `Vary: Origin`; on a miss, it refuses the WebSocket upgrade (HTTP 403). Invalid entries fail fast at startup.

The grammar is the relevant subset of CSP source expressions, so the same list also drives `frame-ancestors` (below). `*` is only valid as the entire entry or as a leading subdomain wildcard (`*.host`); embedded wildcards (e.g. `foo.*.example`) are rejected.

Requests without an `Origin` header (desktop JPro client, tests, health checks) are always accepted. Enforcement lives in the JPro server; the loadbalancer forwards `Origin` unchanged. Behind the loadbalancer the same-origin check honors `X-Forwarded-Host` so the browser-visible host (not the proxied backend) is what gets compared.

#### Clickjacking protection

JPro emits `Content-Security-Policy: frame-ancestors …` on every response, derived from the same allow-list. `X-Frame-Options` is sent alongside whenever the policy can be expressed as `SAMEORIGIN` (the legacy header has no value for "any origin" or for a multi-origin list, so it is omitted in those cases).

| `allowedOrigins` | `X-Frame-Options` | `Content-Security-Policy` |
|---|---|---|
| `[]` (default) | `SAMEORIGIN` | `frame-ancestors 'self'` |
| `["*"]` | *omitted* | `frame-ancestors *` |
| source-list | *omitted* | `frame-ancestors 'self' <list>` |

Same-origin framing is always permitted, mirroring the WebSocket Origin behaviour.

The loadbalancer's own admin pages (`/jpro/loadbalancer*`, `/jpro/api*`) sit outside this policy and are locked to `X-Frame-Options: DENY` / `frame-ancestors 'none'`, as they have no legitimate embedding use case.

#### Resource Content-Security-Policy

JPro also prepends a hardened resource policy (configured under `jpro.security.contentSecurityPolicy`) ahead of `frame-ancestors`. The default in `jpro.default.conf`:

```hocon
jpro.security.contentSecurityPolicy {
  mode = "strict"
  directives = "default-src 'self'; script-src 'self' 'unsafe-eval'; style-src 'self' 'unsafe-inline'; connect-src 'self' blob:; img-src 'self' data: blob:; font-src 'self' data:; base-uri 'self'; form-action 'self'"
  extraSources {}
}
```

`script-src` keeps `'unsafe-eval'` (the client evaluates server-sent JS via `eval`) and `style-src` keeps `'unsafe-inline'` (CSS is mirrored to the DOM and pages carry inline `style="…"`). It deliberately omits `script-src 'unsafe-inline'`, because JPro loads its client as an external script, not inline.

**Turn it off** (send `frame-ancestors` only; every form of external/inline loading works as before):

```hocon
jpro.security.contentSecurityPolicy.mode = "off"
```

**Allow extra sources** (analytics, a CDN, a tag manager, or inline `<script>`) without restating the policy. List each source under the directive it belongs to; entries merge into `directives`, and a directive absent from the base is created seeded from `default-src`:

```hocon
jpro.security.contentSecurityPolicy.extraSources {
  "script-src"  = ["https://www.googletagmanager.com", "'unsafe-inline'"]  // a host, or 'unsafe-inline' / a 'sha256-…' hash to allow inline <script>
  "connect-src" = ["https://*.google-analytics.com"]
  "img-src"     = ["https://*.google-analytics.com"]
}
```

Quote each token: the `'…'` keywords and hashes contain literal single quotes. Inline `<script>` is blocked by default; a hash allows just one block, `'unsafe-inline'` allows all (if both are listed, browsers honour the hash).

For full control, **overwrite `directives`** with your own policy. These directives govern JPro's own (same-origin) document and apply in every embedding mode; `allowedOrigins` only widens `frame-ancestors`/CORS.

#### Other security headers

Independently of the embedding policy, JPro and the loadbalancer emit a fixed set of hardening headers, with no configuration needed:

- `Referrer-Policy: strict-origin-when-cross-origin`: on every response.
- `Strict-Transport-Security: max-age=31536000; includeSubDomains`: only when that process terminates TLS (the JPro server when it serves HTTPS directly, otherwise the loadbalancer).
- `Cache-Control: no-store`: on admin and `/jpro/info` responses, so credentialed output is never cached.
- `Server: JPro`: replaces the underlying Helidon version string to avoid disclosing it.

### Declaring multiple runnable applications

For an app to be **JPro enabled**, it must extend the class called `javafx.application.Application`.

It is possible to define multiple applications for JPro to run. Do do so, simply add multiple definitions under `jpro.applications`:

```jsx
jpro.applications {
  "appname1" = package.Application1
  "appname2" = package.Application2
}
```

By default, the `jproRun` or `jpro:run` command will run the main class set in your `build.gradle` or `pom.xml`, as normal.

Specific applications can be accessed via URL, for example: "[https://localhost:8083/appname1](https://localhost:8083/appname1)" or "[https://localhost:8083/fullscreen/appname1](https://localhost:8083/fullscreen/appname1)"

Declared apps can also be specified in the `<jpro-app>` tag in your index.html or when embedded into another webpage by using the tag like follows:

```html
<jpro-app href="jpro/app/appname1" />
```

## Desktop mode

Desktop mode gets an existing desktop JavaFX app running in the browser quickly, without re-architecting
it for multiple users or web features. Each user gets their own JVM, so the app can keep assuming it
is the only user. Turn it on in `jpro.conf`:

```
jpro.desktop = true
```

Or in the build: `jpro { desktop = true }` in Gradle (`isDesktop = true` in the Kotlin DSL), or
`<desktop>true</desktop>` in Maven.

In desktop mode:

* Each JVM serves one user (`jpro.maxSessions = 1`), and new windows without an owner belong to that user.
* `WebAPI.getGlobalWebAPI()` returns that user's WebAPI, for code without access to a window or node.
* `jproRun` and the release run behind the loadbalancer, which starts one JVM per user. Set
  `useLoadbalancer = false` to turn this off.
* Behind the loadbalancer, the JVM ends with its session. The app gets `jpro.forceShutdown` (30 s by default) to
  close, so do cleanup such as a logout in `Application.stop()` and wait there until it is done; work left running in
  other threads ends with the JVM.

### Several browser tabs of one running app

With `rememberInstanceIDInCookie="true"` on the `<jpro-app>` tag, new tabs and reloads join the
running app instead of starting a new one. To turn this on for all tags without the attribute, set
`jpro.client.rememberInstanceIDInCookie = true` in `jpro.conf`. `WebAPI.addViewOpenedListener(...)` is called on the
JavaFX thread when a new tab joins, with that tab's URL. This lets the running app react to links
opened in a new tab, for example opening the report from `https://myapp.example/?open=report-42`.
`WebAPI.getViews()` lists the open tabs.

```java
// in Application.start(Stage stage)
WebAPI webAPI = WebAPI.getWebAPI(stage);
webAPI.addViewOpenedListener(view -> {
    String report = view.getURLQueryParams().get("open");
    if (report != null) {
        openReport(report);
    }
});
```

`view.js()` runs JavaScript in that tab only, while `webAPI.js()` runs it in all tabs of the app. A result asked from
all tabs is the answer of the tab that responds first. For example, to remove a parameter from the address bar of the
tab that was just opened:

```java
webAPI.addViewOpenedListener(view -> {
    view.js().execute("history.replaceState(null, '', location.pathname);");
});
```

### File dialogs and links

`FileChooser`, `Desktop.browse` and `HostServices.showDocument` open in the browser, as described
under File chooser. In desktop mode they also work outside a user event, for example after a
network call.

## HTTP routes & resources

### Home route

In general, the `index.html` file is the default resource within each folder. This means that [http://localhost:8080/](http://localhost:8080/) will automatically point to `jpro/html/index.html`.

This is where your JPro app is typically embedded.

### Static resources

Any resources underneath `jpro/html/` are made publicly available by the JPro server. These can be accessed via URL based on their file path. For example:

`jpro/html/mypage.html` with "[http://localhost:8080/mypage.html](http://localhost:8080/)"

`jpro/html/myImage.jpg` with "[http://localhost:8080/myImage.jpg](http://localhost:8080/myImage.jpg)"

`jpro/html/folder/myImage.jpg` with "[http://localhost:8080/folder/myImage.jpg](http://localhost:8080/folder/myImage.jpg)"

### Adding a global default resource

JPro allows you to define a default resource that will be returned when a URL does not find a specific resource. This is most useful when used with the JPro Platform's Routing library.

To do this, add a file named `defaultpage` (without file type suffix) under `jpro/html/`.

This is typically an HTML file with the same content & structure as your home `index.html`.

### Custom HTTP handlers

JPro allows you to add custom request handlers to the server API:

```jsx
ServerAPI.getServerAPI().addRequestHandler(request -> {
    if (request.getPath().equals("/test")) {
        return Response.of("Hello World!".getBytes());
    }

    return Response.empty();
});
```

You can then register this handler on startup, or anywhere inside the code of your website. This can be done by defining the `jpro.onFXStartup` flag inside your `build.gradle` file like this:

```jsx
jpro.onFXStartup = one.jpro.hellojpro.StartServer
```

The corresponding class should look like this:

```jsx
package one.jpro.hellojpro;

public class StartServer {

    public static void main(String[] args) {
        // your code
    }
}
```

#### Streaming request and response bodies

Use streaming for large or generated bodies, so they don't have to fit into memory.

Use `Response.ofStream` for existing data, and `Response.ofWriter` for data you generate while sending it. Call `flush()` to send what was written so far, for example for Server-Sent Events:

```java
ServerAPI.getServerAPI().addRequestHandler(request -> {
    if (request.getPath().equals("/video")) {
        return Response.ofStream(getClass().getResourceAsStream("/video.mp4"), "video/mp4");
    }
    if (request.getPath().equals("/events")) {
        return Response.ofWriter(out -> {
            out.write("data: hello\n\n".getBytes());
            out.flush();
        }, "text/event-stream");
    }
    return Response.empty();
});
```

The writer runs after the handler has returned, on the request thread and not on the JavaFX thread. It does not run for `HEAD` requests. If it throws, the connection is aborted, so the client doesn't mistake a partial body for a complete one. A client that disconnects is only noticed on a later write or flush, so a writer that waits for events should write a heartbeat regularly. Set `Content-Length` in the response headers if the size is known; otherwise the response is sent chunked.

To read a request body without buffering it, use `request.getBodyStream()`. The stream can only be taken once, so a handler that takes it must return a non-empty response. Read `getBody()` or `getBodyStream()` before the handler returns.

Custom HTTP handlers can also be combined with the JPro load balancer to direct specific requests to specific JVMs. To do this, you first need to retrieve the instance ID:

```jsx
WebAPI.getWebAPI(stage).getInstanceID(); // e.g. 82489-1-1-1
```

Once you have the instance ID, you can add it as a query parameter to your request URL. The load balancer will then forward the request to the correct JVM:

```jsx
[object Object]
```

## JavaFX node attributes

In some cases, you may wish to override certain behavior for a specific element or area of your application instead of the entire application.

You can do this **from your JavaFX code** at either the Window or Node level by applying attributes that will only be used by JPro.

### **JavaFX Window Attributes**

The following can be set by calling `window.getProperties().put("attributeName", attributeValue)` in your JavaFX code:

| Attribute | Default value | Description |
| --- | --- | --- |
| jpro-hidden | false | When true, then the window is not rendered as part of it's owners instance. |

### **JavaFX Node Attributes**

These attributes can be set by calling `node.getProperties().put("attributeName", attributeValue)` in your JavaFX code.

| Attribute | Default value | Description |
| --- | --- | --- |
| translate | true | When false, disables the text translation from the browser.

The translation rule is inherited from the parent node.

For example, this can be useful if want to disable translation for a specific text-input control. |
| vkType | null | Defines the virtual keyboard, used for a given `TextInputControl`.

Reference the [mdn web docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#input_types) for possible values.

Only values that change the virtual keyboard have an effect. Other values will not work. |

## Instance close strategies

This documentation describes the structure for configuring the close instance strategies JPro should use under different circumstances, which can be set in the `jpro.conf` file.

The ideal configuration for your app will depend on how long you want sessions to persist for each user or browser tab. This may look very different for an internal back office tool with one instance per user versus a website with many visitors who may frequently open and close multiple tabs.

Independent of the strategy, an instance is closed when the application closes or hides its main stage and has no other window open (like an application exit on the desktop; windows opened with `WebAPI.openStageAsTab` or `openStageAsPopup` count as open), or when `Application.start()` throws. The page then shows a message; after a closed main stage, a click starts a new instance. `WebAPI.closeInstance()` closes the instance too, and the page connects to a new one right away.

### Configuration Structure

JPro's default configuration is structured into three optional strategies: `short`, `medium`, and `long`. Each strategy contains the following properties:

- `until`: This property defines the duration of each strategy. The last strategy **must not** have this value defined.
- `closeOnTabCloseAfter`: Number of seconds the instance will remain open after the tab is closed. `-1` means it will not close after tab close.
- `closeOnDisconnectAfter`: Number of seconds the instance will remain open if a disconnect is detected. `-1` means it will not close after disconnect.
- `closeOnAFKAfter`: Number of seconds the instance will remain open after a user is detected to be inactive / AFK (Away From Keyboard). `-1` means it will not close after AFK.
- `closeOnBackgroundAfter`: Number of seconds the instance will remain open if the application goes to the background. `-1` means it will not close after going to the background.

The current default configuration looks like this:

```jsx
jpro {
  closeInstanceStrategy = null // important to disable all values of the default strategy
  closeInstanceStrategy {
    short {
      until = 60
      closeOnTabCloseAfter = 0
      closeOnDisconnectAfter = 5
      closeOnAFKAfter = -1
      closeOnBackgroundAfter = -1
    }
    medium {
      until = 900
      closeOnTabCloseAfter = 0
      closeOnDisconnectAfter = 30
      closeOnAFKAfter = -1
      closeOnBackgroundAfter = -1
    }
    long {
      closeOnTabCloseAfter = 0
      closeOnDisconnectAfter = 180
      closeOnAFKAfter = -1
      closeOnBackgroundAfter = -1
    }
  }
}
```

## Debug utilities

JPro servers provide a variety of utilities that can be useful for debugging or for system administrators to monitor information at runtime. These can most easily be accessed via URL while your app is running.

> In production, these pages are only accessible if a password has been configured.
>

| URL | Content |
| --- | --- |
| /jpro/status | Returns a page with some statistics about the running server. |
| /jpro/status/alive | Asks the running server whether it's alive and ok., When the javafx-thread is not being blocked and running normally, the server responds with the word "alive". |
| /jpro/info/log/console.log | Returns a log-file with all the console-output of the application. The logging of the console-output can be deactivated in the `jpro.conf`. |
| /jpro/info/log/info.log | Returns a log-file with all the info-logs in the jpro-server. |
| /jpro/info/log/warning.log | Returns a log-file with all the warning-logs in the jpro-server. |
| /jpro/info/log/error.log | Returns a log-file with all the error-logs in the jpro-server. |
| /jpro/info/log/activity.log | Returns a log-file with all the activity-logs in the jpro-server. |
| /jpro/info/log/all.zip | Returns all files in the log-folder as a zip-file. |
| /jpro/info/fxstack | Returns the whole stack-trace of the javafx-thread. Useful for debugging blocked javafx-threads. |
| /jpro/info/minmemory | Returns the memory-usage of the jvm, after running the garbage-collector. |
| /jpro/test/ | Creates a simple test-page, which opens the provided application. Only available when `jpro.mode = dev` (set automatically by the Gradle/Maven plugins during local runs); hidden in production builds. |
| /jpro/test/fullscreen/ | Same as `/jpro/test/` but in fullscreen. Only available when `jpro.mode = dev`. |
| /jpro/test/scrolling/ | Same as `/jpro/test/` but natively scrollable. Only available when `jpro.mode = dev`. |
| /jpro/info/heapdumps/heapdump.hprof | Downloads the heapdump of the server. Useful for finding memory-leaks with tools like [VisualVM](https://visualvm.github.io/) |
| /jpro/api/instances | A list of all currently open instances. |

For example, the `/jpro/status` route might return the following information:

```json
{
  "Start time" : "Thu, 9 Oct 2025 14:00:22 GMT",
  "Time running" : "00:01:41.310",
  "Instances created": 1016,
  "Instances active": 7,
  "Instances afk": 6,
  "Views created": 1039,
  "Views active": 7,
  "Views afk": 6,
  "Framerate": 1,
  "Windows open": 7,
  "Max memory": "3000 mB",
  "Used memory(heap)": "582 mB",
  "Used memory(% heap)": "19.41%",
  "Used memory(non-heap)": "28 mB",
  "Committed memory(non-heap)": "32 mB",
  "JavaFX thread CPU usage": "0.00%",
  "Java version": "24.0.2",
  "JavaFX version": "24.0.2-jpro+4",
  "JPro version": "2025.3.0",
  "Latest JPro GIT commit": "41baf2814ad516ef3668d44d7d8c22732e3973ca",
  "JPro build time": "Wed, 10 Sep 2025 07:41:53 GMT",
  "Server name": "X584",
  "Mode": "prod",
  "Deployment": "GRADLE-Distribution",
  "Free system memory": "282 mB",
  "Total system memory": "15610 mB",
  "System load": "4.27%",
  "JVM Load": "2.76%",
  "Free disk space": "128005 mB",
  "Total disk space": "153513 mB",
  "Default Java encoding": "UTF-8",
  "Default Java local" : "en_DE",
  "Default Java timezone" : "Central European Time",
  "Open instances" : [ "hellojpro", "hellojpro" ]
}
```

### Restricting access

Access can be restricted by a `username` and `password`. Your

This can be set up in the `jpro.conf` file, for example:

```jsx
jpro.adminUsername = "admin"
jpro.adminPassword = "secret"
```

### Additional utilities

> We find [ScenicView](https://github.com/JonathanGiles/scenic-view) very useful while developing, and it works perfectly in the web!
>

In the case that a server is no longer responding, these commands can be useful:

```bash
jstack `cat RUNNING_PID`
jcmd  `cat RUNNING_PID` GC.heap_info
jmap -dump:format=b,file=heapdump.hprof `cat RUNNING_PID`
```

## Logging

JPro provides the following a set of structured log messages out of the box:

| Log message | Description | Parameters |
| --- | --- | --- |
| Instance created | A new instance is created | app name, host name, instance id, browser, browser address, client address |
| Instance closed | An instance is closed | app name, host name, instance id, browser, browser address, client address, reason for closure |
| View created | A new view is created | app name, host name, instance id, browser, browser address, client address |
| View closed | A view is closed | app name, host name, instance id, browser, browser address, client address, reason for closure |
| Server started | A server is started | start time, operating system, jpro version |
| Server stopped | A server is stopped | running time, instances count, views count, operating system, jpro version, reason for stop |

### Custom logback configurations

To override the default JPro logging configuration, simply provide a new `logback.xml` file and specify its path in the `jpro.conf` file using one of the following options:

1. `jpro.logger.resource` - to access the file as a resource in the classpath
2. `jpro.logger.file` - to access the file as an external file
3. `jpro.logger.url` - to access the file as a URL

If the new configuration includes a `console` output, you have two options to address this:

1. Disable the `jpro.logConsole` option by setting its value to `false`.
2. Set the `additivity` attribute for your `Console` logger to `false` as shown below:

```xml
<logger name="Console" additivity="false"/>
```

### Logging to JSON

Enabling the `jpro.logToJsonFormat` option in your `jpro.conf` file will make JPro output its structured log messages in JSON format. This option is disabled by default.

The following table describes each parameter:

| Parameter | JSON key | Description |
| --- | --- | --- |
| source | source | The source of the log message |
| event | event | The event being logged |
| app name | app_name | The name of the application |
| host name | host_name | The name of the host |
| instance id | instance_id | The ID of the instance |
| browser | browser | The name of the browser used by the client |
| browser url | browser_url | The URL displayed on the client's browser |
| client address | client_ip | The ip address of the client |
| start time | start_time | The time when the server was started |
| running time | running_time | The time when the server was stopped |
| instances count | instances_count | The number of instances running on the server |
| views count | views_count | The number of views running on the server |
| operating system | os_name | The name operating system of the server |
| jpro version | jpro_version | The version of JPro running on the server |
| reason for closure | reason | The reason why the instance/view/server was closed or stopped |

## Tips & Limitations

### Potential issues

- Wait-, sleep-, and showAndWait commands in the JavaFX thread stop your app from being accessible. Dialogue boxes are a common culprit here.
- JDKs which bundle JavaFX (e.g. Zulu FX, Liberica Full) hide the JavaFX of JPro. `jproRun`/`jproStart` and `jpro:run`/`jpro:start`
  add `--limit-modules` with all other modules of the JDK, unless `useModuleSystem` or `useLoadbalancer` is set. For releases and
  `useLoadbalancer`, set it yourself from the JDK the server runs on, e.g. in bash before starting it:
  `export JDK_JAVA_OPTIONS="--limit-modules=$(java --list-modules | sed 's/@.*//' | grep -vE '^(javafx|jfx)\.' | paste -sd, -)"`.
  `--limit-modules` disables class data sharing (CDS), so the JVM starts a bit slower. With `useModuleSystem`, use a JDK without JavaFX.
- Be careful with **static variables**, as they can be shared between multiple instances on a single JVM. This may impact your instance management & how you approach horizontal scaling.

### Working with stages

JavaFX **Stages** can be opened with the [WebAPI](/api/2026.5.0/jpro.webapi/com/jpro/webapi/WebAPI.html)'s `openStageAsPopup(Stage stage)` and `openStageAsTab(Stage stage)` methods. An alternative is to create new windows or dialogues using a StackPane at the root of your application.

We have an example of implementing JPro-ready popups in this [sample-project](https://github.com/JPro-one/JPro-Samples/tree/master/popups).

By default, the stage passed to `Application.start(Stage)` is the root that JPro renders in the browser. You can switch to a different stage at runtime (for example, from a preloader stage to the main application stage) with `WebAPI.setMainStage(Stage)`. The new stage becomes the root of scene-graph serialization and may be called multiple times.

### Performance tips

Generally, the better your JavaFX app's performance, the better its performance will be when running on the server & scaled to many users.

To help minimize the load on your servers, you can optimize your apps by trying to:

- Minimize the number of nodes that are used to represent the scenegraph.
- Reuse existing nodes instead of creating new instances when possible. The TableView and ListView controls are great examples of where this can be applied.
- Try to avoid excessive use of shadow effects, as they can slow rendering performance.

### Features with limited support

- JavaFX 3D (open beta, `jpro.beta.enable3D = true`): a `SubScene` with a `PerspectiveCamera` or
  `ParallelCamera`, `Box`, `Sphere`, `Cylinder` and `MeshView`, `PhongMaterial` with its colors and
  maps, ambient, point, spot and directional lights, and `ImageView`s or filled 2D shapes inside the
  scene are rendered with WebGL. Known limits: `PointLight.maxRange`, attenuation, light scopes and
  `SpotLight.falloff` are ignored; strokes, gradient fills, `Text` and controls inside a 3D scene
  are not drawn; `ArcTo` path segments are drawn as straight lines and the path fill rule is
  ignored; a `SubScene` needs its depth buffer for 3D shapes and only a colour fill; inside faces
  under `CullFace.FRONT` are lit as if facing the light; translucent shapes may blend in a different
  order than in JavaFX; and a scaled parent scales the SubScene around its top-left corner.
- The WebView class is very limited with JPro. To avoid issues, it can be replaced with `com.jpro.webapi.HTMLView`, as shown in [this sample](https://github.com/JPro-one/JPro-Samples/tree/master/html-jpro).
- MediaPlayer can be implemented using the [JPro Media](https://github.com/JPro-one/jpro-platform/tree/main/jpro-media) module.
- FileChooser works in the browser. For drag and drop and upload progress, use the [JPro File](https://github.com/JPro-one/jpro-platform/tree/main/jpro-file) module. See File chooser.
- Effects: all standard effects except `DisplacementMap` are rendered. They are simulated with browser filters rather than JavaFX's shaders, so results are close but not guaranteed pixel-perfect. Known limits: `Reflection` is unavailable in Firefox, `Reflection` and `PerspectiveTransform` don't apply to nodes rendered as SVG (e.g. `Text` with a gradient fill), and `MotionBlur` at non-axis angles is limited to radius 7.

### Unsupported JavaFX features

- SwingNode
- Clipboard
- The `DisplacementMap` effect
- [Dialog](https://openjfx.io/javadoc/21/javafx.controls/javafx/scene/control/Dialog.html), due to potential issues with blocking the JavaFX thread.

# Web Integration

## Custom index.html

To make your JPro application accessible via URL, an "index.html" needs to exist in the project structure under `src/main/resources/jpro/html/index.html`. If none exists, JPro will automatically add a default to your project.

You may want customize this in order to adjust meta information, or add additional scripts for analytics or cookie banners.

### Index.html Structure

As an example, let's look at the `index.html` file from the HelloJPro project:

```html
<!DOCTYPE html>
<html>

<head>    
	<title>jpro Application: Hello JPro</title>
	<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
	<link rel="stylesheet" type="text/css" href="${JPRO_ROOT}/jpro/css/jpro-fullscreen.css">    
	<link rel="stylesheet" type="text/css" href="${JPRO_ROOT}/jpro/css/jpro.css">    

	<script src="${JPRO_ROOT}/jpro/js/jpro.js" type="text/javascript"></script>
</head>

<body>
	<jpro-app href="jpro/app/default" fullscreen="true"></jpro-app>
</body>

</html>
```

There are two key elements to look at:

- The `jpro.js` script in the `<head>` is what loads JPro and starts your app on the page.
- The `<jpro-app>` tag in the `<body>` tells JPro which app to start, and where to place it in the DOM. `jpro/app/default` starts the main class set in your `build.gradle` or `pom.xml`. Any other name in the tag's `href` property starts the app with that name in your `jpro.conf` file.

We also see some additional tags in the `<head>`, let's break them down:

- The `<title>` tag describes the default title of your app shown on the browser tab or read by search engines. Your application can override this at runtime.
- The viewport `<meta>` tag ensures the browser's scale is at default, and disallows the user from attempting to resize, as this behavior should typically be handled by your JavaFX app.
- The two stylesheet `<link>` elements prepares the browser to ready to render your app without any interfering default styles.

---

### Specifying the app name in jpro.conf

To start an app other than `default` from your `index.html`, the name specified in the `<jpro-app>` tag must be defined in your `jpro.conf` file. It should point to the class that you want JPro to launch.

For example, `<jpro-app href="jpro/app/hellojpro">` needs the following in `jpro.conf`:

```
jpro.applications {
    "hellojpro" = one.jpro.hellojpro.HelloJPro
}
```

## Embedding JPro

JPro can be **embedded into an existing html-page** by using the  `<jpro-app>` tag, similar to how it is included in a fullscreen app's index.html.

To do so, your app must be running on a JPro server & publicly available via URL.

### Adding the JPro app tag to your HTML

First, the `jpro.js` script and `jpro.css` styling must be loaded from the server that is serving your JPro application. You can do this by adding the following to the HTML `<head>`:

```html
<link rel="stylesheet" type="text/css" href="https://your-jpro-server/jpro/css/jpro.css">
<script src="https://your-jpro-server/jpro/js/jpro.js" type="text/javascript"></script>
```

Second, add your JPro app to the HTML body where you wish to embed it. For example:

```html
<body>
	<h1>My JavaFX app in a website card</h1>
	<div class="Card">
		<!-- Your JPro will be loaded inside this div -->
		<jpro-app loader="none" href="https://your-jpro-server/jpro/app/default" loader="false" />
	</div>
</body>
```

### Adjusting behavior with `<jpro-app>` tag attributes

The following attributes can be added to the HTML tag in order to customize how your app behaves when loaded.

| Attribute name | Default value | Description |
| --- | --- | --- |
| href |  | The URL of the application to be started. It is either a full URL such as `https://yourServer.com/jpro/app/myAppName` (to embed from another origin), or a URL relative to the JPro server root, `jpro/app/myAppName`. |
| fullscreen | "false" | When true, the JPro app is resized to the entire page. It also **sets autofocus** to true. |
| loader |  | Defines whether or not to activate the loading animation for this JPro-app. Valid values are: `"default"` `"none"` |
| loaderURL |  | Defines a gif file which can be used to replace the standard loader. |
| readonly | "false" | When true, the user can NOT do any data authoring to the scene. |
| disableShadows | "false" | Disables all shadows in the JPro-renderer. This might be useful, for rendering performance reasons. |
| disableEffects | "false" | Disables all effects in the JPro-renderer. This might be useful, for rendering performance reasons. |
| disableClip | "false" | Disables all clips in the JPro-renderer. This is useful for debugging. |
| disablePointerCapture | "false" | Disables the usage of pointer capture to get the mouse events. This is useful for debugging. |
| disableVirtualKeyboard | "false" | Disables the virtual keyboard on mobile devices. |
| autofocusEnabled | "false" | When true, the JPro-tag gets focused when the page is opened. This is useful for text-input, for example to enable the TextInput for a login-mask. |
| nativescrolling | "false" | When true, the scroll events are managed by html. Otherwise they are managed by the JPro app. To hide horizontal overflow on such a page, use `overflow-x: clip` on `<html>` and `<body>`, not `overflow-x: hidden`, which breaks `position: sticky`. |
| nativezooming | "false" | When true, the zoom events are managed by html. Otherwise they are managed by the JPro app. |
| scrollSpeedFactor | "1.0" | Scales the strength of scroll events delivered to the JPro app. |
| scrollPixelsPerNotch | "auto" | How many scroll-pixels one mouse-wheel notch represents, reported through `ScrollEvent.getMultiplierX/Y`. `"auto"` uses 100 for pixel-based wheel events. |
| userSelect | "false" | When true, the text selection is managed by html. Otherwise it is managed by the JPro app. |
| scale | "false" | When true, the JPro app's scene is scaled to fit the html container. It works similar to `background-size: cover`in html. |
| stretch | "false" | When true, the JPro app's scene is stretched to fit the html container. |
| fxwidth | "false" | **Deprecated**, use `prefwidth="auto"`. When true, the width of the JPro-tag is managed by the JPro app. Otherwise the width is managed by html. |
| fxheight | "false" | **Deprecated**, use `prefheight="auto"`. When true, the height of the JPro-tag is managed by the JPro app. Otherwise the height is managed by html. |
| prefwidth | (unset) | Preferred scene width. Accepts a pixel number (e.g. `"400"`), `"auto"` (JPro app decides, same as legacy `fxwidth="true"`), or `"viewport"` (track `window.innerWidth`, re-sent on browser resize). Unset = use the jpro-tag's measured width. Supersedes `fxwidth`. |
| prefheight | (unset) | Same semantics as `prefwidth` but for height. Supersedes `fxheight`. |
| minwidth | "0" | Minimum scene width in pixels. The scene is bumped to at least this width even when the jpro-tag element is smaller. Pass the literal keyword `viewport` to track `window.innerWidth` (re-sent on resize). `0` = no minimum. |
| minheight | "0" | Minimum scene height in pixels. Same semantics as `minwidth`. Use `minheight="viewport"` for a full-viewport embed. |
| fxContextMenu | "true" | When true, the context menu of the browser is suppressed and NOT shown. Is useful, when the JPro app itself has got a context-menu to show instead. |
| printJSCommands | "false" | When true, all js-commands executed through the WebAPI are logged on the browser console. |
| timeUntilReconnect | "10000" | It specifies after how much time, the client tries to reconnect, when he didn't hear anything from the server. |
| snapshot | "auto" | When set to true, the JPro app is rendered as a static image. On "auto" this only happens, when it's indexed and WebSocket is not available. |
| rememberInstanceIDInCookie | "false" | When set to true, only one instance of the app is created per browser. |
| syncStageAttributes | "true" | When set to true, the stage title and icons attributes are synchronized between the JPro app and the browser. |
| image-render-quality | "" | It's value is forwarded to the image elements of JPro. Possibles values are for example `smooth` and `pixelated`. |

#### Reacting to root pref-size changes with `WebAPI.layoutRoot(scene)`

JPro does **not** automatically resize the scene when the root's preferred size changes. If your app uses `prefheight="auto"`, `minheight="viewport"`, or content that grows/shrinks over time, call `WebAPI.layoutRoot(scene)` from the root's `layoutChildren()` override. This is the pattern jpro-platform's `RouteNode` uses:

```java
@Override
protected void layoutChildren() {
  if (getScene() != null && WebAPI.isBrowser()) {
    WebAPI.getWebAPI(getScene().getWindow()).layoutRoot(getScene());
  }
  super.layoutChildren();
}
```

## WebAPI Overview

The WebAPI enables you to create custom JavaScript code that interoperates with JPro. It also allows you to make use of existing JavaScript code, and provides useful methods that help you build cross-platform solutions.

For example, the WebAPI allows you to:

- Detect the currently running platform, via `com.jpro.web.WebAPI.isBrowser`
- Get information about your current session, language, cookies, URL, etc.
- Communicate bi-directionally between client-side Javascript and server-based java code.

For details about the API itself, please reference the [WebAPI-documentation](/api/2026.5.0/jpro.webapi/com/jpro/webapi/WebAPI.html).

### Using the WebAPI with JPro

There are two ways to get access to the WebAPI:

- Let your app `extend JProApplication` and call `getWebAPI()`.
- Call either `WebAPI.getWebAPI(javafx.scene.Scene scene)` or
  `WebAPI.getWebAPI(javafx.stage.Window window)`.

### Using the WebAPI without JPro

The WebAPI can be imported as a jar without requiring JPro.

**Using Gradle**

```jsx
dependencies {
    ...
    implementation "one.jpro:jpro-webapi:2026.5.0"
    ...
}
```

**Using Maven**

```xml
<dependencies>
    ...
    <dependency>
        <groupId>one.jpro</groupId>
        <artifactId>jpro-webapi</artifactId>
        <version>${jproVersion}</version>
        <scope>compile</scope>
    </dependency>
    ...
</dependencies>
```

### Downloading the WebAPI Jar

If you need access to the WebAPI without Maven or Gradle, it can be downloaded from our [repository](https://sandec.jfrog.io/ui/native/repo/com/sandec/jpro/jpro-webapi/). Here is the [download link](https://sandec.jfrog.io/artifactory/repo/com/sandec/jpro/jpro-webapi/2026.5.0/jpro-webapi-2026.5.0.jar) for the latest version.

## File chooser

JavaFX apps use `FileChooser` to let the user open and save files. In JPro, these dialogs are shown
in the user's browser, so apps written for the desktop work without code changes:

* **Open** (`showOpenDialog`, `showOpenMultipleDialog`): the browser shows an upload dialog. The
  call waits until the file is uploaded to the server, then returns it as a `File` with the original
  name and content. Extension filters apply.
* **Save** (`showSaveDialog`): returns a temporary `File` on the server right away. Once your app has
  written and closed it, the browser downloads it to the user's computer. Writing it again downloads
  it again.

Links opened with `Desktop.browse` or `HostServices.showDocument` open in a new browser tab.

### Default compatibility

One JVM can serve many users at once, so JPro needs to know which user's browser shows the
dialog. It uses:

* the owner window passed to the dialog, for example `fileChooser.showOpenDialog(stage)`, or
* the user event being handled, for example a button click.

`Desktop.browse` and `HostServices.showDocument` take no window, so call them from an event handler.
A call with neither, for example with a `null` owner after a network call, throws an
`UnsupportedOperationException`.

### In desktop mode

In desktop mode each JVM serves only one user, so the calls always go to that user's browser, even
without an owner window or outside an event handler. See Desktop mode.

### Drag and drop and upload progress with JPro File

JPro File is an optional, open-source library from JPro Platform. Add `one.jpro.platform:jpro-file`
as a dependency and use its `FileOpenPicker`, `FileSavePicker` and `FileDropper` instead of
`FileChooser`. The same code works on the desktop and in the browser, and adds:

* Dropping files onto any part of your UI.
* Upload progress and cancelling.
* No blocking: your code receives the files in a callback.

See the [JPro File documentation](https://github.com/JPro-one/JPro-Platform/tree/main/jpro-file).

### Requirements

JPro handles these calls with a Java agent. The JPro Gradle and Maven plugins and the release start
scripts add it for you. If you start the server with your own launcher, pass
`-javaagent:<path to the jpro-boot jar>`. A custom runtime built with jlink needs the modules
`java.instrument` and `jdk.unsupported`.

`DirectoryChooser` is not supported.

# Deployment

## Deploying on Linux

### Deployment Requirements

JPro can run on any server with a JVM. In most cases, Linux is used for production backends, and is thus also our go-to for JPro. Our recommended platform for JPro servers is Ubuntu.

Additional requirements include:

- JavaFX requires some libraries to run in a headless environment. Installing GTK and X11 is usually enough to run JavaFX.
- For production, it is highly recommended to use SSL. This is important as proxies sometimes manipulate the traffic stream, which may interfere with websockets functioning as intended.

### `1` Prepare your server

To run JPro on linux, the server must be configured correctly:

- Ensure you have all necessary dependencies installed. The simplest way to do this is to use one of our docker templates.
- Set up SSL using nginx (our recommendation) or apache. You can get free guides & SSL certificates from [Let's encrypt / Certbot](https://certbot.eff.org/).

Use the guides in this section to put together the environment that suites your needs.

### `2` Create the binary

From your terminal, create a release ZIP containing your application. You can then copy the file to your server and unzip it.

| Command                 | Release File Path                         |
|-------------------------|-------------------------------------------|
| `./gradlew jproRelease` | `build/distributions/<app-name>-jpro.zip` |
| `mvn jpro:release`      | `target/<app-name>-jpro.zip`              |

### `3` Run JPro

In the unzipped folder you can find a start-script: `bin/start.sh`. Run this to start your JPro server.

## Software Bill of Materials (SBOM)

Every JPro release ships a [CycloneDX](https://cyclonedx.org/) 1.6 SBOM, in JSON and XML, as classifier
artifacts of the `one.jpro:jpro` POM:

| Format | Coordinates | Download |
|--------|-------------|----------|
| JSON | `one.jpro:jpro:2026.5.0:cyclonedx-bom@json` | [jpro-2026.5.0-cyclonedx-bom.json](https://sandec.jfrog.io/artifactory/repo/one/jpro/jpro/2026.5.0/jpro-2026.5.0-cyclonedx-bom.json) |
| XML | `one.jpro:jpro:2026.5.0:cyclonedx-bom@xml` | [jpro-2026.5.0-cyclonedx-bom.xml](https://sandec.jfrog.io/artifactory/repo/one/jpro/jpro/2026.5.0/jpro-2026.5.0-cyclonedx-bom.xml) |

One document covers everything JPro delivers:

- All JPro modules and their runtime dependencies, including the JPro Loadbalancer.
- The JavaScript libraries bundled into the JPro jars (for example three.js).
- The JPro JavaFX forks (`org.openjfx:javafx-*:<version>-jpro[+<n>]`) of every supported JavaFX version.
  An application runs against exactly one of them, so findings for the other versions do not apply to you.

Not covered: your application's own dependencies, and the Gradle/Maven plugins (build-time only).
Generate the SBOM of your application with the usual tooling
([cyclonedx-gradle-plugin](https://github.com/CycloneDX/cyclonedx-gradle-plugin),
[cyclonedx-maven-plugin](https://github.com/CycloneDX/cyclonedx-maven-plugin)); it lists the JPro modules as
ordinary dependencies, so both SBOMs can be tracked side by side in a tool such as
[Dependency-Track](https://dependencytrack.org/).

## Docker templates

The following templates can be used as a reference and adjusted to your needs.

They assume you have a linux server with the appropriate Java version installed; we recommend using [Temurin](https://adoptium.net/temurin/releases/). Most other linux distributions can be configured in a similar way. All Linux distributions also work with ARM64.

### Ubuntu 24.04

(22.04 and 20.04 also work)

```docker
FROM amd64/ubuntu:24.04

RUN apt-get update
RUN apt-get install -y xorg libgtk-3-0
RUN apt-get install -y wget software-properties-common

# Add the Adoptium (Eclipse Temurin) APT repository and import the GPG key
RUN wget -O - https://packages.adoptium.net/artifactory/api/gpg/key/public | apt-key add - && \
add-apt-repository --yes https://packages.adoptium.net/artifactory/deb/

# Install Temurin 21 JDK
RUN apt-get update && \
apt-get install -y temurin-21-jdk && \
apt-get clean && \
rm -rf /var/lib/apt/lists/*
```

### Debian Bookworm

```docker
FROM amd64/debian:bookworm

RUN apt-get update

RUN apt-get install -y xorg libgtk-3-0
RUN apt-get install -y wget software-properties-common

# Add the Adoptium (Eclipse Temurin) APT repository and import the GPG key
RUN apt-get install -y wget apt-transport-https gnupg
RUN wget -O - https://packages.adoptium.net/artifactory/api/gpg/key/public | apt-key add -
RUN echo "deb https://packages.adoptium.net/artifactory/deb $(awk -F= '/^VERSION_CODENAME/{print$2}' /etc/os-release) main" | tee /etc/apt/sources.list.d/adoptium.list
# RUN wget -O - https://packages.adoptium.net/artifactory/api/gpg/key/public | apt-key add - && \
#     add-apt-repository --yes https://packages.adoptium.net/artifactory/deb/

# Install Temurin 21 JDK
RUN apt-get update && \
    apt-get install -y temurin-21-jdk

RUN apt-get clean
```

### Fedora 39

```docker
FROM amd64/fedora:39

RUN dnf -y update
RUN dnf -y install gtk3 xorg-x11-server-Xvfb
RUN dnf -y install @base-x

RUN echo "[BellSoft]" > /etc/yum.repos.d/bellsoft.repo \
    && echo "name=BellSoft Repository" >> /etc/yum.repos.d/bellsoft.repo \
    && echo "baseurl=https://yum.bell-sw.com" >> /etc/yum.repos.d/bellsoft.repo \
    && echo "enabled=1" >> /etc/yum.repos.d/bellsoft.repo \
    && echo "gpgcheck=1" >> /etc/yum.repos.d/bellsoft.repo \
    && echo "gpgkey=https://download.bell-sw.com/pki/GPG-KEY-bellsoft" >> /etc/yum.repos.d/bellsoft.repo

RUN cat /etc/yum.repos.d/bellsoft.repo

RUN dnf -y update
RUN dnf -y install bellsoft-java21
```

## Nginx

In order to configure nginx for JPro, create & add the following content to `/etc/nginx/sites-enabled/jproconf.nginx.conf`:

```jsx
proxy_buffering    off;
proxy_set_header   X-Real-IP $remote_addr;
proxy_set_header   X-Forwarded-Proto $scheme;
proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header   Host $http_host;
proxy_set_header   Upgrade $http_upgrade;
proxy_set_header   Connection "upgrade";
proxy_read_timeout 86400;
proxy_http_version 1.1;
```

Configure the domain for your JPro server by creating the following file and replacing `yourdomain` with your domain: `/etc/nginx/sites-enabled/yourdomain_com.nginx.conf`

```jsx
upstream jpro {
 server 127.0.0.1:8080;
}
server {
 listen 80;
 server_name yourdomain.com;  # List all domain names for this server #
 return 301 https://$host$request_uri;
}
server {
 listen 443;
 server_name yourdomain.com;
 tcp_nodelay on;

 ssl on;
 ssl_certificate     /path/ssl/yourdomain_com.chained.crt;
 ssl_certificate_key /path/ssl/yourdomain_com.key;

 location / {
   proxy_pass http://jpro;
 }
}
```

You can verify your configuration using the `sudo nginx -t` command from your terminal.

### Mounting JPro under a path prefix

JPro can also be served under a path prefix (e.g. `https://yourdomain.com/myapp/`) instead of
the domain root — no JPro configuration is needed, the proxy just strips the prefix:

```jsx
 location /myapp/ {
   proxy_pass http://jpro/;
 }
```

The trailing slashes matter: they make nginx strip `/myapp` before forwarding, and redirect
`/myapp` to `/myapp/`.

For this to work, any custom HTML template must reference JPro's files through the
`${JPRO_ROOT}` placeholder instead of root-absolute URLs, and use a relative `href`
on the `<jpro-app>` tag. JPro replaces `${JPRO_ROOT}` per request with the relative path
to the server root, so the same template works at any path depth:

```html
<link rel="stylesheet" type="text/css" href="${JPRO_ROOT}/jpro/css/jpro.css">
<script src="${JPRO_ROOT}/jpro/js/jpro.js" type="text/javascript"></script>
...
<jpro-app href="jpro/app/myApp" fullscreen="true"></jpro-app>
```

URLs the application itself puts into the page (links, `WebAPI.openURL`, the routing
module) are not rewritten by JPro. Use `WebAPI.getBasePath()` (e.g. `/myapp`) for
root-relative URLs, or `WebAPI.getServerRootURL()` (e.g. `https://yourdomain.com/myapp`)
for absolute ones.

### SSL certificates & guides

You can get free guides & SSL certificates from [Let's encrypt / Certbot](https://certbot.eff.org/).

## Apache2

While we typically recommend using nginx, JPro can also be used with Apache. In this case, Apache is used as a reverse proxy in order to forward the request from port 80/443 to the port used by your JPro server.

In order to use Apache with JPro you will need to install the following plugins:

```bash
sudo a2enmod proxy proxy_http rewrite ssl proxy_wstunnel
```

Once you've done this, you can configure your webpage in the file: `/etc/apache2/sites-enabled/000-default.conf`

```jsx
<VirtualHost *:80>

ServerAdmin webmaster@localhost
DocumentRoot /var/www/html

ErrorLog ${APACHE_LOG_DIR}/error.log
CustomLog ${APACHE_LOG_DIR}/access.log combined
        
RewriteEngine On
ProxyPreserveHost On
ProxyRequests Off
SSLProxyEngine on

  # allow for upgrading to websockets
  RewriteEngine On
  RewriteCond %{HTTP:Upgrade} =websocket [NC]
  RewriteRule /(.*)           ws://localhost:8080/$1 [P,L]
  RewriteCond %{HTTP:Upgrade} !=websocket [NC]
  RewriteRule /(.*)           http://localhost:8080/$1 [P,L]

ProxyPass / http://localhost:8080/
ProxyPassReverse / http://localhost:8080/

</VirtualHost>
```

### SSL certificates & guides

You can get free guides & SSL certificates from [Let's encrypt / Certbot](https://certbot.eff.org/).

# JPro Loadbalancer

## Overview & usage

The JPro Loadbalancer allows you to run multiple JPro Servers in parallel.

You can configure the ***maximum number of JPro Servers to automatically be started and stopped on demand*** by setting
the property `one.jpro.loadbalancer.localServerCount` inside the file named `application.properties` to your required
value. This provides you with a server landscape, which dynamically up and down scales according to current demand, but
still respects an overall system size limit.

You can configure the ***maximum number of sessions to be accepted per JPro Server*** by setting the property
`one.jpro.loadbalancer.instancesPerServer` inside the file named `application.properties` to your required value.
This sets the rule for when additional JPro Servers should be available.

### Prerequisites

Make sure you already have a JPro project and a zip file, created with
the JProRelease command (either `./gradlew jproRelease`
or `./mvnw jpro:release`).

### Configure external servers

When configuring the `external servers` setup, ensure to set the `one.jpro.loadbalancer.localServerCount` property to 0.

To define additional external servers, utilize the prefix `one.jpro.loadbalancer.externalServer` followed by an index starting from 1.

This allows you to add as many external servers as required. There is no need to configure other non required properties, as the JPro Loadbalancer will automatically load the default values.

Use the following configuration as an example:

```
# Set the count of local servers to 0
one.jpro.loadbalancer.localServerCount=0
# Configure external servers
one.jpro.loadbalancer.externalServer1=http://server1.example.com:9101
one.jpro.loadbalancer.externalServer2=http://server2.example.com:9102
one.jpro.loadbalancer.externalServer3=http://server3.example.com:9103
one.jpro.loadbalancer.externalServer4=http://server4.example.com:9104
...
```

### Nested loadbalancers

A loadbalancer can use other loadbalancers as its external servers, for example one fronting
loadbalancer in front of one loadbalancer per machine. The fronting loadbalancer needs no zip.
Configure it with:

```
one.jpro.loadbalancer.localServerCount=0
# The nested loadbalancers limit their sessions themselves
one.jpro.loadbalancer.instancesPerServer=-1
# Must match one.jpro.loadbalancer.apiKey of the nested loadbalancers
one.jpro.loadbalancer.jproServerApiKey=<secret>
one.jpro.loadbalancer.externalServer1=http://machine1.example.com:8080
one.jpro.loadbalancer.externalServer2=http://machine2.example.com:8080
```

Each nested loadbalancer runs its own local servers with its own `localServerCount`,
`instancesPerServer` and `warmedUpServers`, and sets `one.jpro.loadbalancer.apiKey=<secret>`.
When a nested loadbalancer stops, the sessions on the others keep running and new sessions go to the
remaining ones.

### Running your app with the loadbalancer

1. Create a new folder F and download the [JPro Loadbalancer](https://sandec.jfrog.io/artifactory/repo/one/jpro/jpro-loadbalancer/2026.5.0/jpro-loadbalancer-2026.5.0.jar) into it:
    ```shell
    curl -LO https://sandec.jfrog.io/artifactory/repo/one/jpro/jpro-loadbalancer/2026.5.0/jpro-loadbalancer-2026.5.0.jar
    ```
2. Create, or download from a template, a file named `application.properties` in the folder F. This file will be used to configure the JPro Loadbalancer.
3. Put the zip file created by the [JPro Release command](https://www.jpro.one/docs/current/2.1/JPRO_COMMANDS) into the folder F.
4. Start the JPro Loadbalancer:

```bash
java -jar <jpro-loadbalancer.jar>
```

### Enforce single Instance per JVM

With the JPro Loadbalancer you have the choice to set the ***maximum sessions to be accepted per JPro Server*** to 1. This ensures that your JPro Server never runs parallel sessions inside the same JVM.

Many apps, especially those initially built without web scaling in mind, may require this.

You can set this with the property `one.jpro.loadbalancer.instancesPerServer = 1` in the [`application.properties`](http://application.properties) file.

## Configuration

### An application.properties example

The file `application.properties` might look like the following:

```
server.port=8080
one.jpro.loadbalancer.localServerCount=4
one.jpro.loadbalancer.instancesPerServer=1
one.jpro.loadbalancer.warmedUpServers=1
one.jpro.loadbalancer.vmArguments=-Xmx500m
```

Use the following command to start the JPro Loadbalancer with the custom `application.properties`:

```bash
java -Dspring.config.location=file:/path/to/your/custom/application.properties -jar jpro-loadbalancer.jar
```

### Configuring via jpro.conf

Instead of `application.properties`, the loadbalancer can be configured with a `jpro.loadbalancer` block in `jpro.conf`, the same file and language the JPro server uses. It is read from two places (higher first):

1. A `jpro.conf` file next to the loadbalancer jar (working directory), for machine-specific overrides.
2. The `jpro.conf` at the root of the app release zip. `jproRelease` / `mvn jpro:release` copies the application's `jpro.conf` there automatically, so the loadbalancer can be configured inside the app project.

System properties and `application.properties` take precedence over both. Keys match the property names below without the `one.jpro.loadbalancer` prefix; additionally `port` sets the loadbalancer port. Any Spring Boot property (SSL, logging, ...) can be set through the `spring` sub-block, using its regular Spring name:

```hocon
jpro.loadbalancer {
  port = 8080
  localServerCount = 4
  instancesPerServer = 1
  spring {
    server.ssl.key-store = "keystore.p12"
    server.ssl.key-store-password = "secret"
    logging.level.root = INFO
  }
}
```

#### Where the `jpro.loadbalancer` block is read from

When the loadbalancer ships inside the app release (`useLoadbalancer`), `jproRelease` / `mvn jpro:release` copies the `jpro.loadbalancer` block from **the application module's own `jpro.conf`** to the release root. The loadbalancer topology is treated as a deployment concern, so, unlike the rest of the app's config, it is **not** merged from dependencies: a library on the classpath cannot contribute or change `jpro.loadbalancer` settings.

To restore the classpath-wide merge (every `jpro.conf` on the classpath merged, with the app module winning on conflicts), set `jpro.loadbalancer.mergeDependencies = true`. This flag is always read from the application module's own `jpro.conf`; a dependency cannot enable the merge on its own.

### Available Properties

The following parameters can be set in the `application.properties` file:

| Property | Default value | Description |
| --- | --- | --- |
| server.port | 8080 | The port used by the JPro Loadbalancer. |
| one.jpro.loadbalancer.zip | auto | The zip file containing the JPro Server. |
| one.jpro.loadbalancer.appFolder |  | An exploded release folder to run the JPro Servers from directly (no zip; servers start via `bin/start-server.sh`). Used automatically when the loadbalancer ships inside the release (`useLoadbalancer`). |
| one.jpro.loadbalancer.zipFolderName | auto | The folder of the zip file. |
| one.jpro.loadbalancer.vmFolder | vms | The folder which will contain the unzipped JPro Servers. |
| one.jpro.loadbalancer.localServerCount | 4 | The maximum amount of JPro Local servers to run in parallel. |
| one.jpro.loadbalancer.instancesPerServer | 1 | The maximum amount of JPro sessions to run in parallel inside of one JPro Server. If `-1` is set, then virtually an unlimited number of sessions per server is allowed, limited only by the server CPU and memory resources. |
| one.jpro.loadbalancer.warmedUpServers | 1 | The number of JPro Servers to always be kept running, up and ready, before they are demanded. |
| one.jpro.loadbalancer.vmArguments | "" | A list of arguments provided to the JPro Server. They are split by " " and support escaping with "\" |
| one.jpro.loadbalancer.serverTimeoutTime | 60 | The server timeout is the time we wait to receive a response after sending a request |
| one.jpro.loadbalancer.maxMessageSize | 1000000 | The maximum size of a message in bytes. |
| one.jpro.loadbalancer.serverJavaHome | "" | The path to the Java home directory that will be used during the start of each local JPro Server. |
| one.jpro.loadbalancer.reuseUnzippedFolder | true | Control whether the JPro Loadbalancer should reuse the unzipped folder of the JPro Server. |
| one.jpro.loadbalancer.userHome | shared | The system user's home directory is shared between JPro server instances. |
| one.jpro.loadbalancer.workingDir | isolated | The working directory the app runs in. `isolated` = each server runs in its own slot dir; `shared` = all servers run in the loadbalancer's working dir; `shared:~/some/folder` = all servers run in that folder. Servers always keep their `RUNNING_PID` and logs in their isolated slot dir. |
| one.jpro.loadbalancer.printEnvironment | false | Prints the environment values available for JPro Loadbalancer during startup. |
| one.jpro.loadbalancer.printConfig | false | Prints the configuration of the JPro Loadbalancer during startup. |
| one.jpro.loadbalancer.logToJsonFormat | false | Logs the structured messages in JSON format. |
| one.jpro.loadbalancer.parent.pid | "" | The PID of the parent process. When the parent process is stopped, the JPro Loadbalancer stops as well. |
| one.jpro.loadbalancer.apiKey | "" | API key for the loadbalancer's admin endpoints (`/jpro/loadbalancer/status`, `/jpro/api/instances`). When set, access requires the `X-JPro-API-Key: <value>` request header. Takes precedence over `adminUsername`/`adminPassword` if both are configured. |
| one.jpro.loadbalancer.adminUsername | "" | Basic Auth username for the loadbalancer's admin endpoints. Set together with `adminPassword` to enable browser-friendly access. Ignored when `apiKey` is set. |
| one.jpro.loadbalancer.adminPassword | "" | Basic Auth password for the loadbalancer's admin endpoints. Set together with `adminUsername`. When `apiKey`, `adminUsername`, and `adminPassword` are all empty and `devMode` is off, admin endpoints return 403. |
| one.jpro.loadbalancer.jproServerApiKey | auto | The API key passed to child JPro server instances (`jpro.apiKey`), used by the loadbalancer to query their `/jpro/api/instances` endpoint. When set to `auto` (default), a secure random key is auto-generated at startup. Set to a custom value to use a specific key. In dev mode with `auto` or empty, the key is not passed to child servers. |
| one.jpro.loadbalancer.devMode | false | When true, security features are relaxed for local development: admin endpoints are accessible without an API key, and `jproServerApiKey` is not passed to child servers unless explicitly configured. Do not use in production. |
| one.jpro.loadbalancer.serverAccessToken | "" (auto-generate) | Controls the server access token for secure loadbalancer-to-instance communication. When empty (default), a random token is auto-generated at startup. Set to `disabled` to turn off the feature. Set to a custom value to use a specific token. |
| one.jpro.loadbalancer.localServerTLS | true | Enables TLS encryption for communication between the loadbalancer and local JPro server instances. A self-signed certificate is auto-generated at startup. Set to `false` to disable. External servers are not affected; they can use HTTPS independently via their URL configuration. |

### Configure `one.jpro.loadbalancer.userHome` property

The `one.jpro.loadbalancer.userHome` property controls how the user's home directory is managed across JPro server instances. Below are the possible values and their descriptions:

| Value | Description |
| --- | --- |
| shared | The system user's home directory is shared between JPro server instances. |
| shared:~/some/folder | The provided directory is shared between JPro server instances. The `~` can be used to reference the system user's home directory. |
| isolated | The user's home directory is isolated between JPro server instances. This is useful when each instance needs an empty user's directory. |
| isolated:/some/file.zip | The user's home directory is isolated between JPro server instances. The provided zip file content is extracted and used as an user's home directory. |
| isolated:./some/folder | The user's home directory is isolated between JPro server instances. The provided directory content is copied and used as an user's home directory. |
| persistent | Each server slot gets its own user's home directory, which is kept when the slot's server restarts and cleared on the slot's first start after the loadbalancer restarts. This is useful for caches that only one JVM may use at a time. |
| persistent:/some/file.zip | Like `persistent`. Whenever the user's home directory is cleared, the provided zip file content is extracted into it. |
| persistent:./some/folder | Like `persistent`. Whenever the user's home directory is cleared, the provided directory content is copied into it. |

Some example values for `one.jpro.loadbalancer.userHome` property;

```
one.jpro.loadbalancer.userHome = shared
one.jpro.loadbalancer.userHome = shared:~/some/folder
one.jpro.loadbalancer.userHome = shared:./some/folder
one.jpro.loadbalancer.userHome = isolated
one.jpro.loadbalancer.userHome = isolated:/some/file.zip
one.jpro.loadbalancer.userHome = isolated:./some/folder
one.jpro.loadbalancer.userHome = persistent
one.jpro.loadbalancer.userHome = persistent:/some/file.zip
one.jpro.loadbalancer.userHome = persistent:./some/folder
```

### Logging properties

It is also possible to configure certain logging properties in the `application.properties`. For example:

```
logging.level.one.jpro.loadbalancer=debug
logging.level.root=debug
```

Because the JPro Loadbalancer is technically a simple [Spring Boot server](https://spring.io/projects/spring-boot), all the [configurations possible in Spring Boot](https://docs.spring.io/spring-boot/docs/3.2.x/reference/html/features.html#features.logging) can also be applied.

## Windows service

Set the Gradle/Maven plugin option `includeWindowsService = true` (see Build configuration) to bundle an
[NSSM](https://nssm.cc)-based installer in the release's `bin/` folder. Run `install.bat` as Administrator to register it as a Windows service;
`uninstall.bat`, `start-service.bat`, `stop-service.bat`, `restart-service.bat` manage it afterwards.

NSSM itself is not bundled. Download it from [nssm.cc](https://nssm.cc/download), copy its `win64/nssm.exe` into your project (e.g. as `nssm/nssm.exe`),
and add it to the release as `bin/win64/nssm.exe` (use `bin/win32/nssm.exe` for 32-bit Windows):

```groovy
jpro {
    includeWindowsService = true
    jproReleaseFiles << jpro.JProReleaseFile(new File(projectDir, "nssm/nssm.exe"), "/bin/win64/nssm.exe")
}
```

```xml
<includeWindowsService>true</includeWindowsService>
<jproReleaseFiles>
    <JProReleaseFile>
        <inputFile>${project.basedir}/nssm/nssm.exe</inputFile>
        <outputFile>/bin/win64/nssm.exe</outputFile>
    </JProReleaseFile>
</jproReleaseFiles>
```

Alternatively, use the [Windows service wrapper](https://github.com/winsw/winsw) directly. It needs two setup steps,
both in the folder that holds `application.properties` (or `jpro.conf`) and the jpro-loadbalancer jar.

First, download the WindowsServiceWrapper exe, and rename it to the name you want your service to have.
You can find the releases on its [GitHub Release page](https://github.com/winsw/winsw/releases).

```bash
curl -L --output myapp.exe https://github.com/winsw/winsw/releases/download/v2.12.0/WinSW-x64.exe
```

Second, create a configuration file and adapt it to your application.
Here is a template that you can use.

```
<service>
  <!--  ID of the service. It should be unique across the Windows system -->
  <id>myapp</id>
  <!--  Display name of the service  -->
  <name>MyApp Service (powered by WinSW)</name>
  <!--  Service description  -->
  <description>This service is a service created from a minimal configuration</description>
  <!--  Path to the executable, which should be started  -->
  <executable>java</executable>
  <arguments>-jar "%BASE%\jpro-loadbalancer<version>.jar"
  </arguments>
</service>
```

After you have created the configuration file and adapted it,
you can install the service:
`myapp.exe install`

Some other available commands are:
`myapp.exe uninstall`, `myapp.exe start`, `myapp.exe stop`, `myapp.exe restart`

For more details, take a look at the project homepage of [WinSW](https://github.com/winsw/winsw).

# QF-Test Integration
##  The JPro Integration Library - jpro-utils.qft

The **jpro-utils.qft** library enables QF-Test to run automated tests directly
against **JPro applications**, similar to testing standard desktop JavaFX apps.

It automatically:
- starts your JPro server,
- launches a browser containing your JPro UI,
- exposes it to QF-Test for automated testing.

---

### API Documentation

Full API documentation:  
**→ [[API Documentation](../../docs/jpro-utils_pkgdoc.html)]**

You can also read the package/procedure annotations directly in the `jpro-utils.qft` file.

---

### High-Level Overview

#### 1. `jpro.server` – Starting the JPro Server
QF-Test launches the JPro server (your JavaFX backend) and waits until it is ready.

- QF-Test calls this the **jproServer client**.
- Procedures are located under the **`jpro.server`** package.

#### 2. `jpro.client` – Launching the Browser
QF-Test starts a browser and loads your JPro application URL.

- QF-Test calls this the **jproClient client**.
- Procedures are located under the **`jpro.client`** package.

---

### Quickstart Guide

#### 1. Include the Library
Add `jpro-utils.qft` as an *Included file* (just like `qfs.qft`).

#### 2. (Optional) Add Conditional Execution
If your suite also tests non-JPro apps, wrap the JPro setup in a condition.

#### 3. Add the `jpro.running` Dependency
Attach the dependency to your Testcase or TestcaseSet and configure:

- **dir**  
  Folder from which the JPro run command is executed  
  (absolute or relative to your `.qft` file)

- **command**  
  Command that starts your JPro application  
  Example: `./gradlew jproRun`

- **serverAddress**  
  Address where the JPro server will run  
  Example: `http://localhost:8080`

- **browser**  
  Browser to open the JPro UI in  
  Example: `chrome`

---

### Writing Tests

Once the JPro server and browser client are running, write your tests as usual:
QF-Test will recognize windows, components, and UI structures of your JPro
application just like a normal JavaFX or web interface.