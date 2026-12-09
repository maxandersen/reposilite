---
id: jar
title: JAR
---

You can download standalone (JAR) version of Reposilite from GitHub releases page:

- [GitHub / Reposilite :: Releases](https://github.com/dzikoysk/reposilite/releases)

Requirements: `System: Windows, Linux AMD/ARM`, `JVM: 11-18`, `Memory: 20MB+`

Recommended memory ranges:

|  Amount  | Description                                      |
|:--------:|--------------------------------------------------|
|  _20MB_  | Minimal requirements for basic setup             |
|  _32MB_  | Repository for personal projects + CI + Proxy    |
|  _64MB_  | General use public repository                    |
| _128MB+_ | Huge repositories with high traffic & throughput |                                    

Our **safe recommendation is to use 32MB-64MB** if you don't care that much about those few MBs. 
You can handle millions of requests per month with it and use various plugins at once and you will always have resources in reserve.

If you'd like to make the most of Reposilite, feel free to use values between 20MB - 32MB, 
but keep in mind that reducing memory may lead to more frequent gc calls that can increase usage of CPU.

### Running

To launch Reposilite with defined amount of RAM, use `-Xmx` parameter, for instance:

```bash
$ java -Xmx32M -jar reposilite.jar
```

### Running with JBang

With [JBang](https://www.jbang.dev) you do not have to download the JAR or install Java yourself.
JBang downloads the Reposilite JAR and starts it with any Java 21 or newer that you have installed.
If you do not have one, JBang downloads a JDK for you:

```bash
$ jbang reposilite@dzikoysk/reposilite
```

This runs the latest release. To run a specific version, put it after the alias name:

```bash
$ jbang reposilite:3.6.9@dzikoysk/reposilite
```

Pinning a version requires JBang 0.143 or newer.
Arguments after the alias go to Reposilite, so all [parameters](general#parameters) work:

```bash
$ jbang reposilite:3.6.9@dzikoysk/reposilite --working-directory ./data --port 8080
```

To set a memory limit (see the recommended ranges above), use `--java-options` before the alias:

```bash
$ jbang --java-options -Xmx64M reposilite@dzikoysk/reposilite
```

To run Reposilite as a normal `reposilite` command, without the `jbang` prefix, install it as an app:

```bash
$ jbang app install reposilite@dzikoysk/reposilite
$ reposilite --port 8080
```

To install a specific version, give the command name with `--name`:

```bash
$ jbang app install --name reposilite reposilite:3.6.9@dzikoysk/reposilite
```

The options you give to `jbang app install`, such as `--java-options -Xmx64M`, apply each time the command runs.

### Interactive CLI

Reposilite exposes interactive console directly in a terminal and it awaits for an input.
Type `help` and learn more about available commands.

![Interactive CLI](/images/guides/interactive-cli.gif)

`Note` Your first access token has to be generated through the terminal or provided as a command line argument.  
Read more about tokens and token management commands in [Guide / Tokens](/guide/tokens).

### Web interface

If Reposilite has been launched properly,
you should be able to see its frontend located under the default http://localhost:8080/#/ address.

![Web Interface Preview](/images/guides/web-interface-preview.png)

### Data structure

Reposilite stores data in working directory,
by default it is a place where you've launched it.

```shell-session
user@host ~/workspace: java -jar reposilite.jar
```

```bash
~workspace/
+--logs/              List of 10 latest log files
+--plugins/           Directory with all external plugins to load
+--repositories/      The root directory for all declared repositories
   +--private/        Default private repository
   +--releases/       Default repository for releases
   +--snapshots/      Default repository for snapshot releases
+--static/            Static website content
+--configuration.cdn  Configuration file
+--latest.log         Log from the latest launch of Reposilite instance
+--reposilite.jar     Application file
+--reposilite.db      Data file containing stats and tokens (only if embedded database enabled)
```

To separate data files and configuration from application, use [parameters](general#parameters).
